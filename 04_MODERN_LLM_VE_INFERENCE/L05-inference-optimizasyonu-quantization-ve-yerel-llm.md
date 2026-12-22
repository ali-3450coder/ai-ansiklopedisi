---
id: "LLM-L05"
baslik: "Inference Optimizasyonu, Quantization ve Yerel LLM Servisleme"
aliases:
  - "LLM Inference Optimization, Quantization and Local Serving"
  - "KV Cache, PagedAttention, vLLM, SGLang, llama.cpp ve Speculative Decoding"
katman: "LLM"
seviye: 3
tur: "modul"
durum: "aktif"
kritiklik: "cekirdek"
onkosul:
  - "L01-tokenization-pretraining-ve-scaling-laws"
  - "L04-reasoning-modelleri-ve-test-time-compute"
cerceve: "genel"
kaynak:
  - "Kwon et al. (2023) — Efficient Memory Management for LLM Serving with PagedAttention (vLLM)"
  - "Leviathan et al. (2023) — Fast Inference from Transformers via Speculative Decoding"
  - "Frantar et al. (2022) — GPTQ & Lin et al. (2023) — AWQ"
  - "Zheng et al. (2024) — SGLang / RadixAttention"
son_dogrulama: "2026-12-22"
tags:
  - "ai/llm"
  - "ai/inference"
  - "ai/quantization"
  - "ai/vllm"
---

# Inference Optimizasyonu, Quantization ve Yerel LLM Servisleme

**Önceki Modül:** [[L04-reasoning-modelleri-ve-test-time-compute|L04: Reasoning Modelleri ve Test-Time Compute]]  
**Sonraki Modül:** [[L06-acik-agirlikli-ve-coklu-model-ekosistemi|L06: Açık Ağırlıklı ve Çoklu Model Ekosistemi]]  
**İlişkili Riskler:** OWASP **LLM03** (*Supply Chain* — güvensiz ağırlık dosyaları), **LLM10** (*Unbounded Consumption*), kimlik doğrulamasız yerel servis portları!

---

## 1. Sezgi: Prefill vs Decode ve Roofline Fiziği

Bir LLM'de metin üretimi (`R01` §1.5 autoregressive döngü) donanım açısından birbirinden **tamamen zıt** iki fazdan oluşur:

```mermaid
flowchart LR
    P["Faz 1: PREFILL (Prompt İşleme) — Paralel GEMM — COMPUTE-BOUND — TTFT'yi belirler"] --> KV["KV Cache (K, V tensörlerini VRAM'e yaz)"]
    KV --> D["Faz 2: DECODE (Token Üretimi) — Adım adım GEMV — MEMORY-BANDWIDTH-BOUND — TPOT / tok/s'yi belirler"]
    D -->|"EOS veya max_tokens gelene kadar"| D
```

| Özellik | Prefill (İstem İşleme) | Decode (Token Üretimi) |
| --- | --- | --- |
| **Matematiksel işlem** | Büyük matris × matris (**GEMM**) | Küçük batch'te matris × vektör (**GEMV**) |
| **Darboğaz** | **Compute-bound** (Tensor Core FLOP/s) | **Memory-bandwidth-bound** (HBM/VRAM GB/s!) |
| **Kritik UX metriği** | **TTFT** (*Time to First Token*) | **TPOT / ITL** (*Time per Output Token* / *Inter-Token Latency*) |
| **Batching etkisi** | Zaten paralel; çok büyük prompt TTFT'yi uzatır | **Dev kazanım!** Ağırlıklar VRAM'den **bir kez** okunur, tüm batch için paylaşılır |

### 1.1. Aritmetik Yoğunluk (Arithmetic Intensity) ve Roofline Modeli

Donanımın **sırt noktasını (*ridge point*)** hesaplayın:

$$I_{\text{ridge}} = \frac{\text{Tepe Hesaplama (FLOP/s)}}{\text{Bellek Bant Genişliği (Byte/s)}}$$

Örnek bir veri merkezi sınıfı 80 GiB GPU için *(ders kitabı örnek parametresi: 989 TFLOP/s BF16 tepe hız, 3,35 TB/s bellek bant genişliği)*:

$$I_{\text{ridge}} = \frac{989 \times 10^{12}}{3{,}35 \times 10^{12}} \approx \mathbf{295{,}2\text{ FLOP/byte}}$$

Şimdi tekil (`B = 1`) **BF16** (2 byte/parametre) decode adımının aritmetik yoğunluğuna bakalım:
- Her parametre başına 2 FLOP (1 çarpma + 1 toplama) yapılır ama **2 byte** VRAM'den okunur!
- $I_{\text{decode}}(B=1) \approx \frac{2N}{2N} = \mathbf{1{,}0\text{ FLOP/byte}}$!

$1{,}0 \ll 295{,}2$ olduğu için **GPU Tensor Core'larının %99'undan fazlası boşta bekler!** Modelin hızı işlemci gücüne değil, ağırlıkların VRAM'den çekilme hızına bağlıdır.

- **Neden W4A16 (INT4 ağırlık) decode'u ~3–3,5× hızlandırır?** Ağırlık 2 byte yerine ~0,56–0,60 byte okunur (`I ≈ 3,0–3,5 FLOP/byte`); bant genişliği yükü doğrudan ~3,5× azalır!
- **Neden batching (`B = 32`) toplam throughput'u uçurur?** Ağırlıklar 1 kez okunur, 32 farklı kullanıcı için kullanılır (`I ≈ 20+ FLOP/byte`); kullanıcı başı hız hafif düşerken **toplam tok/s onlarca kat** artar!

---

## 2. KV Cache Matematiği (Kesin Formül ve Boyut Analizi)

Öz-bağlanımlı üretimde her yeni token için önceki tüm token'ların **Key ($K$)** ve **Value ($V$)** vektörlerini baştan hesaplamak $O(S^2)$ iş olur. **KV Cache**, geçmiş `K` ve `V` tensörlerini VRAM'de saklayarak her decode adımını yalnızca yeni token'ın $Q$'su ile önbelleğe bakmaya indirger.

### 2.1. Kesin KV Cache VRAM Formülü

$$\text{KV}_{\text{bytes}} = 2 \times L \times n_{kv} \times d_{\text{head}} \times S \times B \times b_{\text{elem}}$$

| Sembol | Anlamı |
| :---: | --- |
| `2` | Hem **Key ($K$)** hem **Value ($V$)** matrisleri saklanır |
| $L$ | Transformer katman (*layer*) sayısı |
| $n_{kv}$ | **KV başlık sayısı** (**MHA**: $n_{kv}=n_q$, **GQA**: $1 < n_{kv} < n_q$, **MQA**: $n_{kv}=1$) |
| $d_{\text{head}}$ | Tek bir dikkat başlığının boyutu ($d_{\text{model}} / n_q$, genelde `64` veya `128`) |
| $S$ | Toplam dizi uzunluğu (`prompt_len + gen_len`) |
| $B$ | Eşzamanlı istek / batch boyutu |
| $b_{\text{elem}}$ | Eleman başına byte (`BF16/FP16 = 2`, `FP8/INT8 = 1`, `INT4 = 0.5`) |

### 2.2. Doğrulanmış Sayısal KV Cache Tablosu (Python 3.11)

| Mimari Örneği ($L$, $n_{kv}$, $d_{\text{head}}$) | $S$ | $B$ | Tip | Token Başına KV | **Toplam KV VRAM** |
| --- | :---: | :---: | :---: | :---: | :---: |
| 8B-sınıfı **MHA** (`32, 32, 128`) | 4K (4.096) | 1 | BF16 | 512 KiB/tok | **2,00 GiB** |
| 8B-sınıfı **GQA** (`32, 8, 128`) | 4K (4.096) | 1 | BF16 | 128 KiB/tok | **0,50 GiB** *(4× tasarruf!)* |
| 70B-sınıfı **GQA** (`80, 8, 128`) | 4K (4.096) | 1 | BF16 | 320 KiB/tok | **1,25 GiB** |
| 70B-sınıfı **GQA** (`80, 8, 128`) | 32K (32.768) | 1 | BF16 | 320 KiB/tok | **10,00 GiB** |
| 70B-sınıfı **GQA** (`80, 8, 128`) | **128K** (131.072) | 1 | BF16 | 320 KiB/tok | **40,00 GiB** |
| 70B-sınıfı **GQA** (`80, 8, 128`) | 32K | **8** | BF16 | 320 KiB/tok | **80,00 GiB** *(Tek kartı tek başına doldurur!)* |
| 70B-sınıfı **GQA** (`80, 8, 128`) | 32K | **8** | **FP8** | 160 KiB/tok | **40,00 GiB** *(2× tasarruf!)* |

> **İki Modern Ek KV İyileştirmesi:**
> 1. **MLA (Multi-head Latent Attention):** DeepSeek ailesiyle öne çıkan bu yaklaşım, `K` ve `V`'yi doğrudan saklamak yerine düşük boyutlu bir **gizli vektöre (*latent*)** sıkıştırıp dikkat anında açar; uzun bağlamda KV önbelleğini dramatik küçültür.
> 2. **FlashAttention (IO-Aware Tiling):** $S \times S$ dikkat matrisini HBM'ye hiç yazmadan hızlı GPU **SRAM** içinde blok blok hesaplayarak attention ara belleğini $O(S^2)$'den $O(S)$'ye indirir (tam/kayıpsız matematiksel eşdeğerdir!).

---

## 3. Kuantalama (Quantization) Derinlemesine

Kuantalama, yüksek hassasiyetli kayan nokta ağırlıklarını (veya aktivasyon/KV cache'i) daha az bitli temsillere eşlemektir.

### 3.1. Sayı Formatları Karşılaştırması

| Format | Bit | Byte / Param | Yapı / Aralık | Donanım Desteği | Tipik Kalite Kaybı |
| --- | :---: | :---: | --- | --- | --- |
| **FP32** | 32 | 4,00 | 1 işaret + 8 üs + 23 mantis | Evrensel | Referans (eğitim master) |
| **FP16** | 16 | 2,00 | 1 işaret + 5 üs + 10 mantis (taşma riski!) | Yaygın GPU | İhmal edilebilir |
| **BF16** | 16 | 2,00 | 1 işaret + **8 üs** + 7 mantis (FP32 aralığı!) | Modern GPU | Standart eğitim/çıkarım |
| **FP8** (`E4M3` / `E5M2`) | 8 | 1,00 | Düşük dinamik aralık / yüksek hız | Yeni nesil Tensor Core | Çok düşük (W8A8 & KV için ideal) |
| **INT8** | 8 | 1,00 | Tam sayı (`-128..127`) + ölçek faktörü | Geniş (GPU/CPU) | Çok düşük (doğru ölçeklemeyle) |
| **INT4 / NF4** | 4 | **~0,52–0,60** *(scale dahil)* | 16 seviye + grup ölçeği (`group=64/128`) | GPU/CPU (dequant kernel) | Düşük–Orta (AWQ/GPTQ/Q4_K_M ile) |

**Afin Kuantalama Formülü:**

$$q = \text{clip}\!\left(\text{round}\!\left(\frac{x}{s}\right) + z,\; q_{\min},\; q_{\max}\right), \qquad \hat{x} = s \cdot (q - z)$$

*(Simetrik kuantalamada sıfır noktası $z = 0$ alınır.)*

### 3.2. Outlier Kanalları ve Modern PTQ Yöntemleri

Naif `round-to-nearest` INT4, LLM'lerde kaliteyi ağır bozar çünkü aktivasyonların çok küçük bir yüzdesinde (~%0,1–%1) dev **aykırı değer kanalları (*outlier channels*)** bulunur; tek bir büyük değer ölçek `s`'yi şişirip diğer tüm ağırlıkların hassasiyetini ezer.

| Yöntem | Tür | Çekirdek Teknik | Tipik Platform |
| --- | --- | --- | --- |
| **GPTQ** | W4A16 PTQ | Küçük bir kalibrasyon verisiyle **ikinci dereceden Hessian** bilgisini kullanarak kuantalama hatasını kalan sütunlara telafi eder | vLLM, ExLlamaV2, Transformers |
| **AWQ** | W4A16 PTQ | *Activation-Aware:* Aktivasyon büyüklüğüne bakarak en kritik **~%1 belirgin ağırlığı** (*salient weights*) korur/ölçekler; genelde kalibrasyon aşırı uyumuna GPTQ'dan dirençlidir | vLLM, SGLang, TensorRT-LLM |
| **SmoothQuant** | W8A8 PTQ | Aktivasyonlardaki zor outlier'ları matematiksel eşdeğer ölçekleme ile **ağırlıklara aktarır**; hem ağırlık hem aktivasyon INT8 olur | TensorRT-LLM, vLLM |
| **GGUF / k-quants** (`Q4_K_M`, `Q5_K_M`, `Q8_0`) | Karışık bit PTQ | Hassas katmanlara (attention/output) 5–6 bit, daha dayanıklı katmanlara 4 bit veren blok-süperblok şeması | **llama.cpp**, **Ollama** (CPU + Apple Silicon + CUDA hibrit!) |
| **EXL2** | Karışık bit PTQ | Hedef `bits/weight` (ör. `4.25 bpw`) için Hessian duyarlılığına göre katman başına bit atar | ExLlamaV2 |
| **QAT** | Eğitim içi | Kuantalama gürültüsünü (*fake quantization*) eğitim/FT sırasında simüle eder; en yüksek kalite ama pahalı | Büyük dağıtımlar |

> **Kural:** Mümkünse **Türkçe/kod** eval seti üzerinde kuantalama kaybını ölçmeden `Q4` veya `Q2`'ye düşmeyin — agresif kuantalama özellikle nadir dillerde, kod sözdiziminde ve uzun akıl yürütmede ilk önce **hassas muhakemeyi** bozar!

---

## 4. Servis Motorları ve Sistem Mimarisi

### 4.1. PagedAttention (vLLM) ve RadixAttention (SGLang)

- **PagedAttention (vLLM):** Klasik servislerde her isteğe `max_seq_len` kadar bitişik VRAM ayrılır ve **%60–80'e varan bellek israfı** (iç/dış parçalanma) oluşur. PagedAttention, işletim sistemlerinin **sanal bellek sayfalama (*paging*)** fikrini KV cache'e uygular: KV blokları sabit boyutlu (ör. 16 token) sayfalara bölünür ve mantıksal → fiziksel blok tablosu ile bitişik olmayan VRAM'de tutulur. **Copy-on-Write** ile aynı sistem promptunu paylaşan istekler tek fiziksel KV bloğunu okur!
- **Continuous Batching (*Iteration-Level Scheduling*):** Eski statik batch'te en kısa istek bitse bile en uzun isteği beklerdi. Continuous batching her decode adımında biten isteği çıkarıp bekleyen yeni isteği **anında** batch'e alır.
- **Chunked Prefill & Disaggregation:** Dev bir prompt'un (32K token) prefill'i, aynı GPU'daki diğer kullanıcıların decode'unu dondurmasın diye prompt küçük parçalara (*chunks*) bölünür; ileri kurulumlarda prefill ve decode tamamen **ayrı GPU havuzlarına** ayrılır (*prefill-decode disaggregation*).
- **RadixAttention (SGLang):** KV bloklarını bir **radix ağacında (prefix tree)** yönetir; çok turlu sohbetlerde, ajan döngülerinde ve few-shot öneklerinde önbellek isabet oranını en üst düzeye çıkarır ve hızlı yapısal çıktı (*constrained decoding*) sağlar.

### 4.2. Servis Motorları Karşılaştırma Matrisi

| Motor | Hedef Ortam | Öne Çıkan Özellik | Tipik Kuantalama | Ödünleşim (Trade-off) |
| --- | --- | --- | --- | --- |
| **vLLM** | Üretim Linux GPU sunucuları | PagedAttention, Continuous Batching, OpenAI-uyumlu API, geniş model desteği | FP8, AWQ, GPTQ, Marlin | Yüksek concurrency standardı; kurulum orta |
| **SGLang** | Çok turlu ajan / yapısal çıktı sunucuları | **RadixAttention** prefix cache, hızlı JSON/regex decoding | FP8, AWQ, GPTQ | Karmaşık ajan/prefix yüklerinde güçlü |
| **TensorRT-LLM** | NVIDIA yüksek hacimli veri merkezi | Agresif kernel fusion, derlenmiş motor, maksimum tepe verim | FP8, INT4/FP4 *(donanıma göre)* | Motor derleme süresi ve donanım bağımlılığı yüksek |
| **llama.cpp** | CPU, Apple Silicon, hibrit GPU/RAM | Hafif C/C++, sıfır Python yükü, GGUF katman offload | **GGUF** (`Q4_K_M`, `Q8_0`...) | Çok kullanıcılı veri merkezinde vLLM/SGLang kadar ölçeklenmez |
| **Ollama** | Yerel geliştirici makinesi / prototip | `llama.cpp` sarmalayıcı; kolay model çekme ve yerel UX | GGUF | Üretim SLA/multi-tenant güvenlik için ek katman şart |
| **ONNX Runtime** | Edge, CPU, çapraz platform | Grafik optimizasyonu; küçük encoder/embedding/LLM | INT8, INT4 | Dev generative LLM'lerden çok gömülü/embedding işlerde ideal |

> **KRİTİK GÜVENLİK UYARISI (Yerel LLM Ağ Hijyeni):**
> `ollama`, `vllm` veya `llama-server` varsayılan/yanlış ayarlarda **`0.0.0.0` (tüm ağ arayüzleri)** üzerinde **kimlik doğrulamasız** dinlemeye açılmamalıdır! Ağdaki herhangi biri API kotanızı/GPU'nuzu sömürebilir, kurumsal prompt'lara ve ağ içi servislere sıçrayabilir.
> - Yerel kullanımda her zaman **`127.0.0.1`** (loopback) adresine bağlayın (ör. `vllm serve ... --host 127.0.0.1 --api-key "$LOCAL_API_KEY"` veya Ollama'da `OLLAMA_HOST=127.0.0.1:11434`).
> - Ekip içi / üretim erişimde mutlaka **TLS + reverse proxy + kimlik doğrulama + hız sınırı** koyun.

---

## 5. Speculative Decoding ve Knowledge Distillation

### 5.1. Speculative Decoding (Kayıpsız Hızlandırma!)

Decode memory-bandwidth-bound olduğu için hedef model (**$p$**, büyük) tek token doğrulamakla **5 token'ı paralel doğrulamak** arasında neredeyse aynı sürede çalışır!

1. Küçük ve çok hızlı bir **taslak model (*draft*, $q$)** sırayla $\gamma$ adet aday token üretir (ör. $\gamma = 5$).
2. Büyük **hedef model ($p$)** bu $\gamma$ token'ı **tek bir paralel forward geçişinde** doğrular!
3. **Reddetme örneklemesi (*Rejection Sampling*):** Her aday $x$ için $\min\!\left(1, \frac{p(x)}{q(x)}\right)$ olasılığıyla kabul edilir; ilk reddedilen pozisyonda artık dağılımdan $\text{norm}(\max(0, p(x) - q(x)))$ yeniden örneklenir.

**Teorem:** Çıktı dağılımı **matematiksel olarak birebir hedef modelin ($p$) dağılımıyla aynıdır** (*sıfır kalite kaybı*!).

Ortalama kabul oranı $\alpha$ için bir doğrulama turunda üretilen beklenen token sayısı:

$$\mathbb{E}[N_{\text{acc}}] = \frac{1 - \alpha^{\gamma + 1}}{1 - \alpha}$$

Taslak adım maliyeti hedef doğrulamanın $c = 0{,}05$'i ise yaklaşık hızlanma $\frac{\mathbb{E}[N_{\text{acc}}]}{1 + \gamma c}$ olur:

| Kabul Oranı $\alpha$ | $\gamma = 3$ Beklenen Token | $\gamma = 3$ Hızlanma | $\gamma = 5$ Beklenen Token | $\gamma = 5$ Hızlanma |
| :---: | :---: | :---: | :---: | :---: |
| **`0.60`** | 2,18 tok | **1,89×** | 2,38 tok | **1,91×** |
| **`0.75`** | 2,73 tok | **2,38×** | 3,29 tok | **2,63×** |
| **`0.85`** | 3,19 tok | **2,77×** | 4,15 tok | **3,32×** |

*(Uygulama: **EAGLE** / **Medusa** gibi taslak başlıklar ayrı bir draft model yüklemeden doğrudan hedef modelin gizli durumlarından taslak üretir!)*

### 5.2. Knowledge Distillation (Bilgi Damıtma)

Büyük bir öğretmen modelin ($T$, *teacher*) yumuşak olasılık dağılımını (*soft logits*, sıcaklık parametresi $\tau > 1$ ile yumuşatılmış) daha küçük bir öğrenci modele ($S$, *student*) aktarmak:

$$\mathcal{L}_{\text{KD}} = (1 - \lambda)\,\mathcal{L}_{\text{CE}}(y, q_S) + \lambda\,\tau^2\, D_{\text{KL}}\bigl(p_T^{(\tau)} \,\|\, q_S^{(\tau)}\bigr)$$

*Sequence-level / rationale distillation* yaklaşımında ise öğretmenin adım adım akıl yürütme izleri öğrenciye SFT verisi olarak öğretilir (lisans/ToS uyumluluğunu kontrol etmek şartıyla — bkz. [[L06-acik-agirlikli-ve-coklu-model-ekosistemi|L06]]!).

---

## 6. Doğrulanmış Python VRAM ve Throughput Hesaplayıcı

*(Sıfır dış bağımlılık, Python 3.11 — doğrudan çalıştırıp kendi donanım ve model parametrelerinizi deneyebilirsiniz!)*

```python
from __future__ import annotations
from dataclasses import dataclass
from typing import Dict

@dataclass(frozen=True)
class ModelConfig:
    name: str
    params_b: float       # Milyar parametre
    layers: int           # L
    n_q_heads: int        # n_q
    n_kv_heads: int       # n_kv (MHA=n_q, GQA<n_q, MQA=1)
    d_head: int           # Başlık boyutu
    weight_bytes: float   # Örn. BF16=2.0, FP8=1.0, INT4+scale=0.5625, GGUF Q4_K_M~0.60
    kv_bytes: float = 2.0 # BF16=2.0, FP8/INT8=1.0

@dataclass(frozen=True)
class HardwareConfig:
    name: str
    vram_gb: float        # GiB (örnek kart kapasitesi)
    mem_bw_tbps: float    # TB/s (10^12 B/s)
    compute_tflops: float # TFLOP/s (BF16/FP8 Tensor Core)
    mfu_prefill: float = 0.55
    bw_eff: float = 0.80

def estimate_serving(
    model: ModelConfig,
    hw: HardwareConfig,
    prompt_len: int,
    gen_len: int,
    batch_size: int = 1,
    activation_overhead_gb: float = 1.5,  # Büyük batch/chunk için artırın!
    cuda_context_gb: float = 1.0,
) -> Dict[str, object]:
    """VRAM, max batch, Roofline rejimi, TTFT, TPOT ve tok/s tahmini."""
    gib = 1024 ** 3
    params = model.params_b * 1e9
    total_seq = prompt_len + gen_len

    # 1. Ağırlıklar (GiB)
    weights_bytes = params * model.weight_bytes
    weights_gb = weights_bytes / gib

    # 2. KV Cache (GiB): 2 * L * n_kv * d_head * S * B * bytes
    kv_per_token_bytes = 2 * model.layers * model.n_kv_heads * model.d_head * model.kv_bytes
    kv_total_bytes = kv_per_token_bytes * total_seq * batch_size
    kv_total_gb = kv_total_bytes / gib

    # 3. Toplam VRAM & maksimum batch
    total_vram_gb = weights_gb + kv_total_gb + activation_overhead_gb + cuda_context_gb
    available_kv_bytes = max(0.0, (hw.vram_gb - weights_gb - activation_overhead_gb - cuda_context_gb) * gib)
    max_batch = int(available_kv_bytes // (kv_per_token_bytes * total_seq))

    # 4. Roofline sırt noktası (FLOPs/byte)
    ridge_point = (hw.compute_tflops * 1e12) / (hw.mem_bw_tbps * 1e12)

    # 5. Prefill (paralel GEMM)
    prefill_tokens = batch_size * prompt_len
    prefill_flops = 2.0 * params * prefill_tokens
    prefill_bytes = weights_bytes + prefill_tokens * kv_per_token_bytes
    prefill_ai = prefill_flops / prefill_bytes
    ttft_ms = max(
        prefill_flops / (hw.compute_tflops * 1e12 * hw.mfu_prefill),
        prefill_bytes / (hw.mem_bw_tbps * 1e12 * hw.bw_eff),
    ) * 1000.0

    # 6. Decode (1 token / istek; ağırlık bir kez, KV cache tüm batch okunur)
    decode_flops = 2.0 * params * batch_size
    avg_seq = prompt_len + gen_len / 2.0
    decode_bytes = weights_bytes + (kv_per_token_bytes * avg_seq * batch_size)
    decode_ai = decode_flops / decode_bytes
    tpot_ms = max(
        decode_flops / (hw.compute_tflops * 1e12 * hw.mfu_prefill),
        decode_bytes / (hw.mem_bw_tbps * 1e12 * hw.bw_eff),
    ) * 1000.0

    tok_s_stream = 1000.0 / tpot_ms
    return {
        "weights_gb": round(weights_gb, 2),
        "kv_per_tok_kb": round(kv_per_token_bytes / 1024, 1),
        "kv_total_gb": round(kv_total_gb, 2),
        "total_vram_gb": round(total_vram_gb, 2),
        "fits": total_vram_gb <= hw.vram_gb,
        "max_batch": max_batch,
        "ridge": round(ridge_point, 1),
        "prefill_ai": round(prefill_ai, 1),
        "prefill_regime": "COMPUTE" if prefill_ai >= ridge_point else "MEM",
        "ttft_ms": round(ttft_ms, 1),
        "decode_ai": round(decode_ai, 1),
        "decode_regime": "COMPUTE" if decode_ai >= ridge_point else "MEM",
        "tpot_ms": round(tpot_ms, 2),
        "tok_s_user": round(tok_s_stream, 1),
        "tok_s_total": round(tok_s_stream * batch_size, 1),
    }

if __name__ == "__main__":
    gpu_24 = HardwareConfig("24GiB Örnek GPU", 24.0, 1.0, 165.0)
    gpu_80 = HardwareConfig("80GiB Örnek GPU", 80.0, 3.35, 989.0)
    cases = [
        (ModelConfig("8B BF16", 8.0, 32, 32, 8, 128, 2.0, 2.0), gpu_24, 2048, 512, 1),
        (ModelConfig("8B INT4", 8.0, 32, 32, 8, 128, 0.6, 2.0), gpu_24, 4096, 512, 1),
        (ModelConfig("8B BF16", 8.0, 32, 32, 8, 128, 2.0, 2.0), gpu_80, 2048, 512, 32),
        (ModelConfig("70B BF16", 70.0, 80, 64, 8, 128, 2.0, 2.0), gpu_80, 2048, 512, 1),
        (ModelConfig("70B INT4+FP8KV", 70.0, 80, 64, 8, 128, 0.5625, 1.0), gpu_80, 4096, 512, 1),
        (ModelConfig("70B INT4+FP8KV", 70.0, 80, 64, 8, 128, 0.5625, 1.0), gpu_80, 4096, 512, 16),
    ]
    for m, hw, p, g, b in cases:
        print(f"{m.name:15s} | {hw.vram_gb:2.0f}G | B={b:2d} | {estimate_serving(m, hw, p, g, b)}")
```

### 6.1. Doğrulanmış Hesaplayıcı Çıktı Tablosu

*(Örnek donanım profilleri — belirli bir ticari kart garantisi değildir; yalnızca mühendislik ölçek sezgisi içindir. W4A16'da prefill BF16 tensor hızı üzerinden yaklaşıklandırılmıştır.)*

| Senaryo | GPU (Örnek) | $B$ | Ağırlık | KV VRAM | Toplam | Sığar mı? | Max $B$ | Prefill TTFT | Decode TPOT | **tok/s (Kullanıcı)** | **tok/s (Toplam)** |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 8B BF16 (`S=2560`) | 24 GiB | 1 | 14,90 GiB | 0,31 GiB | 17,71 GiB | Evet | 21 | 361 ms | 20,38 ms | 49,1 | 49,1 |
| 8B INT4 (`S=4608`) | 24 GiB | 1 | 4,47 GiB | 0,56 GiB | 7,53 GiB | Evet | 30 | 722 ms | 6,71 ms | **149,0** | 149,0 |
| 8B BF16 (`S=2560`) | 80 GiB | **32** | 14,90 GiB | 10,00 GiB | 27,40 GiB | Evet | 200* | 1.928 ms | 9,58 ms | 104,4 | **3.341,7** |
| 70B BF16 (`S=2560`) | 80 GiB | 1 | 130,39 GiB | 0,78 GiB | 133,67 GiB | **HAYIR** | 0 | — | — | — | — |
| 70B INT4 + FP8 KV (`S=4608`) | 80 GiB | 1 | 36,67 GiB | 0,70 GiB | 39,87 GiB | Evet | 58 | 1.054 ms | 14,96 ms | 66,9 | 66,9 |
| 70B INT4 + FP8 KV (`S=4608`) | 80 GiB | **16** | 36,67 GiB | 11,25 GiB | 50,42 GiB | Evet | 58 | **16.867 ms** | 18,95 ms | 52,8 | **844,4** |

*\*Uyarı: Sabit `1,5 GiB` aktivasyon varsayımıyla hesaplanan üst sınırdır; büyük batch'te **chunked prefill** kapatılırsa aktivasyonlar büyür. Ayrıca son satırdaki **16.867 ms TTFT**, 16 dev prompt'un aynı anda işlenmesinin tehlikesini ve **chunked prefill / prefill-decode disaggregation** ihtiyacını doğrudan kanıtlar!*

---

## 7. Servisleme Güvenliği ve Operasyonel Hijyen

1. **Ağ izolasyonu:** `127.0.0.1` varsayılan; harici erişimde TLS + JWT/API anahtarı + ağ duvarı.
2. **Tedarik zinciri (**OWASP LLM03**):** Bilinmeyen kaynaklardan `pickle`/`.pt` indirmeyin; **`safetensors` / doğrulanmış GGUF** tercih edin ve SHA-256 checksum doğrulayın.
3. **Çok kiracılı (multi-tenant) KV/Prefix izolasyonu:** Paylaşımlı prefix cache'lerde farklı müşterilerin gizli verileri için **cache namespace ayrımı** yapın; aksi hâlde **zamanlama yan kanalı (*timing side-channel*)** ile önbellekteki hassas öneklerin varlığı sızdırılabilir!
4. **DoS / Bütçe Koruması (**OWASP LLM10**):** `max_model_len`, `max_tokens`, kuyruk derinliği ve istek zaman aşımı zorunludur.

---

## 8. Alıştırmalar

**A1 — KV Cache (Sayısal):** `L=40, n_kv=8, d_head=128` olan bir model `S=16.384` bağlam ve `B=4` eşzamanlı istekte **BF16** (`2 byte`) vs **FP8** (`1 byte`) KV cache için kaç GiB VRAM tüketir?

**A2 — Roofline Teşhisi:** Örnek GPU `ridge_point = 295,2 FLOP/byte`. `B=1` BF16 decode neden `COMPUTE-BOUND` değil de `MEMORY-BOUND`'dur? İki mühendislik yöntemiyle aritmetik yoğunluğu yukarı çekin.

**A3 — Speculative Decoding (Sayısal):** Taslak model kabul oranı $\alpha = 0{,}80$, adım sayısı $\gamma = 4$, taslak maliyet oranı $c = 0{,}04$ olsun. Tur başına beklenen token sayısını ($\mathbb{E}[N_{\text{acc}}]$) ve tahmini hızlanmayı hesaplayın.

**A4 — Prefill Blokajı (Mimari):** Tablodaki `70B INT4 | B=16` senaryosunda TTFT neden `16,9 saniyeye` fırladı? Gerçek üretimde sohbet kullanıcılarının donmamasını sağlayan **iki** servis mimarisi tekniği yazın.

**A5 — Güvenlik:** Bir geliştirici ekipten diğerleri de kullansın diye yerelde `OLLAMA_HOST=0.0.0.0:11434` açıyor. Oluşan 3 riski ve güvenli alternatifi yazın.

---

## 9. Eksiksiz Cevap Anahtarı

- **A1:** Token başına KV (BF16): `2 × 40 × 8 × 128 × 2 = 163.840 byte = 160 KiB/tok`. Toplam `S × B = 16.384 × 4 = 65.536` token. BF16: `65.536 × 163.840 / 1024^3 =` **`10,00 GiB`**. FP8 (`1 byte`): yarısı, yani **`5,00 GiB`**.
- **A2:** `B=1` BF16 decode'da her parametre başına 2 FLOP hesap yapılır ama VRAM'den 2 byte ağırlık okunur (`I ≈ 1,0 FLOP/byte ≪ 295,2`). Yükseltme yolları: (1) **Continuous batching** ile $B$'yi artırmak (ağırlıklar bir kez okunup $B$ isteğe bölünür); (2) **Ağırlık kuantalaması (INT4/FP8)** ile okunan byte sayısını düşürmek; (3) **Speculative decoding** ile bir ağırlık okumasında birden fazla token doğrulamak.
- **A3:** $\mathbb{E}[N_{\text{acc}}] = \frac{1 - 0{,}80^5}{1 - 0{,}80} = \frac{1 - 0{,}32768}{0{,}20} = \frac{0{,}67232}{0{,}20} = \mathbf{3{,}3616\text{ token}}$. Maliyet paydası: $1 + 4 \times 0{,}04 = 1{,}16$. Tahmini hızlanma: $3{,}3616 / 1{,}16 \approx \mathbf{2{,}90\times}$ (kayıpsız!).
- **A4:** 16 adet 4.096 token'lık prompt aynı anda geldiğinde toplam `65.536` prefill token'ı tek hamlede Tensor Core'ları kilitledi (hesaplamayla doğrulanmış `16.867 ms`). Çözüm: (1) **Chunked Prefill** (uzun prompt'ları 512–1024 token'lık parçalara bölüp decode adımlarıyla serpiştirmek); (2) **Prefill-Decode Disaggregation** (prefill ve decode'u ayrı GPU düğümlerine ayırmak).
- **A5:** Riskler: (1) Kimlik doğrulamasız ağ erişimi → GPU/bütçe sömürüsü (**LLM10**), (2) Yetkisiz model çekme/değiştirme veya zehirli model yükleme (**LLM03**), (3) Ağ içi SSRF/lateral hareket ve paylaşılan yerel servis istismarı. Güvenli alternatif: Servisi **`127.0.0.1`**'e bağla; ekip erişimi gerekiyorsa önüne **reverse proxy + TLS + güçlü kimlik doğrulama + hız sınırı + güvenlik duvarı** yerleştir.

---

**İleri Okuma ve Devam:** [[L06-acik-agirlikli-ve-coklu-model-ekosistemi|L06: Açık Ağırlıklı ve Çoklu Model Ekosistemi]]

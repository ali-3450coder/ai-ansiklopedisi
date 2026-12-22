---
id: "LLM-L02"
baslik: "Fine-Tuning, PEFT, LoRA ve QLoRA"
aliases:
  - "Supervised Fine-Tuning, LoRA and QLoRA"
  - "Prompt vs RAG vs Fine-Tuning"
katman: "LLM"
seviye: 2
tur: "modul"
durum: "aktif"
kritiklik: "cekirdek"
onkosul:
  - "L01-tokenization-pretraining-ve-scaling-laws"
cerceve: "genel"
kaynak:
  - "Hu et al. (2021) — LoRA: Low-Rank Adaptation of Large Language Models"
  - "Dettmers et al. (2023) — QLoRA: Efficient Finetuning of Quantized LLMs"
  - "Zhou et al. (2023) — LIMA: Less Is More for Alignment"
son_dogrulama: "2026-12-22"
tags:
  - "ai/llm"
  - "ai/fine-tuning"
  - "ai/lora"
  - "ai/qlora"
---

# Fine-Tuning, PEFT, LoRA ve QLoRA

**Önceki Modül:** [[L01-tokenization-pretraining-ve-scaling-laws|L01: Tokenizasyon, Ön-Eğitim ve Ölçekleme Yasaları]]  
**Sonraki Modül:** [[L03-hizalama-rlhf-dpo-grpo-ve-guvenli-egitim|L03: Hizalama (RLHF, DPO, GRPO) ve Güvenli Eğitim]]  
**İlişkili Risk:** [[G13-egitim-zamani-saldirilari|G13: Eğitim-Zamanı Saldırıları]] · OWASP **LLM02**, **LLM03**, **LLM04**  
**Göç Kaynakları:** `K12` §3 (bilgi kesimi, prompt/RAG/fine-tuning karar kuralı), `K12` §5 (ezberleme & hizalama aşınması) ve `R01` §4.4.

---

## 1. Sezgi: Önce "Gerçekten Fine-Tuning Lazım mı?"

Yazılım mühendisliğinde en pahalı mimari hata, **RAG veya prompt ile çözülecek bir bilgi problemine fine-tuning uygulamaktır**. Ön-eğitim sonrası ağırlıklar dondurulduğu için model yeni gerçekleri veya kurum içi haftalık güncellenen dokümanları bilmez (`K12` aktarımı).

> **Altın Kural (`K12` / `R01` §4.4):** Önce **Prompt** (+ Prompt Caching / Context Engineering). Yetmezse **RAG**. İkisi de yetmezse **Fine-Tuning**. Çoğu üretim sistemi **Prompt + RAG** ile çözülür.

### 1.1. Prompt vs RAG vs Fine-Tuning Kapsamlı Karar Matrisi

| Boyut | Prompt (+ Few-Shot / Caching) | RAG (Retrieval-Augmented Generation) | Fine-Tuning (SFT / LoRA / QLoRA) |
| --- | --- | --- | --- |
| **En güçlü olduğu alan** | Format, görev mantığı, hızlı prototip, tekil stil yönlendirme | **Güncel, özel, denetlenebilir** olgusal bilgi & alıntı (*citation*) | Tutarlı çıktı biçimi, dar/niş uzmanlık, **kısa prompt ile düşük gecikme**, özel kod/sınıflandırma stili |
| **Bilgi güncelliği** | Anlık (bağlama koyduğun an) | Yüksek (indeksi yeniden oluştur / güncelle) | **Düşük** — ağırlıklara donar, her değişiklikte yeniden eğitim gerekir |
| **Kaynak / Alıntı (Citation)** | Bağlam verilirse yüksek | **En yüksek** (doküman parçası ID'si ile doğrulanabilir) | **Düşük** — ağırlıklar kaynak URL/satır tutmaz |
| **Halüsinasyon kontrolü** | Orta (bağlam dışı uydurma sürebilir) | Yüksek (groundedness eval ile ölçülür) | Düşük–Orta (olgusal bilgi öğretilirse uydurma artabilir) |
| **İlk maliyet & GPU** | En düşük, GPU yok | Orta (embedding + vektör/hibrit arama altyapısı) | **Yüksek** (veri kürasyonu, GPU, eval, güvenlik regresyon testi) |
| **Çalışma zamanı (Token) maliyeti** | Uzun system/few-shot ise yüksek (prompt caching azaltır) | Ek bağlam token'ı ekler | Sistem promptu kısaldığı veya daha küçük modele damıtıldığı için **düşebilir** |
| **Mahremiyet & Sızıntı Riski** | Bağlama giren veri sağlayıcı ZDR politikasına tabi | Erişim kontrolü (RBAC/ACL) belge düzeyinde uygulanabilir | **Yüksek risk** — PII/sır ağırlıklara ezberlenebilir (OWASP **LLM02**) |
| **Hizalama regresyon riski** | Düşük | Düşük (dolaylı injection hariç!) | **Yüksek** — RLHF güvenlik eğilimini istemeden aşındırabilir |

**Klasik Vaka (`K12` C / `R01` 4.1):** *Bir hukuk firması, haftalık güncellenen 10.000 sözleşmesi üzerinden soru-cevap botu istiyor.*  
**Doğru mimari: RAG (+ iyi system prompt + madde atfı)**. Fine-tuning tek başına seçilirse: (1) sözleşme her güncellendiğinde yeniden eğitim gerekir, (2) model madde numarasını uydurabilir, (3) bir müvekkile ait sır başka bir müvekkilin yanıtına sızabilir (**LLM02**). RAG'de ise belge-düzeyi erişim denetimi (ACL) sorgu zamanında uygulanır.

---

## 2. SFT (Supervised Fine-Tuning) Mekaniği

Bir *base model* yalnızca metin devam ettirmeyi bilir. **SFT (Gözetimli İnce Ayar)**, modele *"soru-cevap / talimat-çıktı"* yapısını ve sohbet şablonunu (*chat template*, ör. `<|im_start|>user...<|im_end|>`) öğretir.

### 2.1. Kayıp Maskeleme (Completion-Only Loss Masking)

Standart ön-eğitimde kayıp dizideki her token üzerinden hesaplanır. SFT'de ise amaç kullanıcı sorusunu ezberlemek değil, **asistan yanıtını** üretmeyi öğrenmektir. Bu yüzden sistem ve kullanıcı token'larının etiketleri (`labels`) `-100` (*ignore_index*) yapılır:

```text
Tokenlar : [SYS] [talimat...] [USER] [soru...] [ASST] [yanıt_1] [yanıt_2] [EOS]
Etiketler:  -100     -100      -100    -100     -100   yanıt_1   yanıt_2   EOS
                                                       ▲ Kayıp SADECE burada! ▲
```

> **Sık Yapılan Hata:** `[EOS]` (durdurma) token'ını yanlışlıkla maskelemek veya şablondan düşürmek, ince ayar sonrası modelin **hiç susmamasına** (*infinite rambling*) yol açar!

### 2.2. Packing vs Padding

Kısa örnekleri aynı `max_seq_len` boyutuna `[PAD]` ile doldurmak GPU compute'unun %50–70'ini çöpe atar. **Sequence packing**, birden çok kısa örneği blok-diyagonal attention maskesi (örnekler birbirini görmeyecek şekilde!) ile tek satırda birleştirerek donanım kullanımını maksimize eder.

---

## 3. Tam Fine-Tuning (FFT) Bellek Ekonomisi

Neden 70B veya 7B bir modeli bile sıradan bir GPU'da tam fine-tuning (*Full Fine-Tuning*) yapamayız? Çünkü parametreler belleğin yalnızca küçük bir kısmıdır!

Karışık hassasiyetli (*mixed-precision*) **AdamW** eğitimi için parametre başına tipik bellek tüketimi:

| Bileşen | Hassasiyet | Byte / Parametre |
| --- | :---: | :---: |
| Model ağırlıkları ($W$) | BF16 | **2** |
| Gradyanlar ($\nabla W$) | BF16 *(FP32 biriktirilirse 4)* | **2** *(veya 4)* |
| Master ağırlık kopyası ($W_{\text{fp32}}$) | FP32 | **4** |
| AdamW 1. moment ($m$, ortalama) | FP32 | **4** |
| AdamW 2. moment ($v$, varyans) | FP32 | **4** |
| **Toplam (aktivasyonlar hariç!)** | — | **16 B/param** *(FP32 grad ile **18 B/param**)* |

*(Not: Saf FP32 eğitimde de $4 + 4 + 4 + 4 = 16\text{ B/param}$ olur. Aktivasyonlar, KV bellek ve CUDA bağlamı bu sayının **üstüne** eklenir; uzun dizilerde gradient checkpointing yoksa aktivasyonlar ağırlıklardan bile büyük olabilir!)*

**Sonuç:** 7B parametreli bir modelin yalnızca statik eğitim durumu:
$$\frac{7\times 10^9 \times 16}{1024^3} \approx \mathbf{104{,}3\text{ GiB}}$$
Tek bir 80 GiB veri merkezi GPU'suna bile **sığmaz**! (16-bit ZeRO/FSDP ile çoklu GPU'ya bölünmelidir.)

---

## 4. PEFT ve LoRA (Low-Rank Adaptation)

**PEFT** (*Parameter-Efficient Fine-Tuning*), ana modelin milyarlarca ağırlığını dondurup yalnızca çok küçük bir alt kümeyi (%0,1–%2) eğitme ailesidir. **LoRA** (Hu et al., 2021) bu ailenin en yaygın standardıdır.

### 4.1. Temel Hipotez ve Kesin Matematik

Hipotez: İnce ayar sırasında oluşan ağırlık değişim matrisi $\Delta W$, yüksek boyutlu ($d_{\text{out}} \times d_{\text{in}}$) görünse de aslında düşük bir **içsel rank'a (intrinsic rank)** sahiptir.

```mermaid
flowchart LR
    X["Girdi x (d_in)"] --> W0["Donmuş Ağırlık W_0 (d_out x d_in)"]
    X --> A["A (r x d_in) — Gauss/Kaiming Başlatma"]
    A --> B["B (d_out x r) — Sıfır Başlatma"]
    B --> S["Ölçekleme (alpha / r)"]
    W0 --> ADD(("+"))
    S --> ADD
    ADD --> Y["Çıktı h (d_out)"]
```

$$h = W_0 x + \Delta W x = W_0 x + \frac{\alpha}{r}\, B A\, x$$

- $W_0 \in \mathbb{R}^{d_{\text{out}} \times d_{\text{in}}}$: **Donmuş** (gradyan hesaplanmaz, optimizer durumu tutulmaz!).
- $A \in \mathbb{R}^{r \times d_{\text{in}}}$: Kaiming/Gauss rastgele başlatma.
- $B \in \mathbb{R}^{d_{\text{out}} \times r}$: **Sıfır matrisi** ile başlatılır. Böylece eğitim başında (`step = 0`), $\Delta W = BA = 0$ olur ve model bozulmamış önceden eğitilmiş hâliyle başlar!
- **Rank $r$:** Genellikle `8, 16, 32, 64` ($r \ll \min(d_{\text{in}}, d_{\text{out}})$).
- **Ölçekleme $\alpha / r$:** `r` değiştirildiğinde adaptör güncellemesinin büyüklüğünü stabilize eder (tipik olarak $\alpha = 2r$ veya $\alpha = r$). *rsLoRA* varyantı $\alpha / \sqrt{r}$ kullanarak çok yüksek rank'larda daha kararlı davranır.

### 4.2. Parametre Tasarrufu ve Sıfır Ek Gecikme (Merging)

Tek bir $4096 \times 4096$ lineer katmanda ($r = 16$):
- Orijinal $W_0$: $4096 \times 4096 = \mathbf{16.777.216}$ parametre
- LoRA ($A + B$): $16 \times (4096 + 4096) = \mathbf{131.072}$ parametre (**%0,781!** — **128× azalma**)

**8B-sınıfı (32 katman, `d=4096, d_kv=1024, d_ff=14336`, $r=16$) gerçekçi karşılaştırma:**
- Sadece Attention (`q, k, v, o`): $13.631.488$ eğitilebilir parametre (**27,3 MB** BF16 adaptör!)
- **Tüm lineer katmanlar** (`q, k, v, o, gate, up, down` — pratikte genelde daha iyi!): $41.943.040$ eğitilebilir parametre (**83,9 MB** BF16 adaptör!)

**Dağıtım Avantajları:**
1. **Merge (*birleştirme*):** Tek görev varsa eğitim sonrası $W_{\text{merged}} = W_0 + \frac{\alpha}{r} B A$ hesaplanır; **çıkarımda sıfır ek gecikme** vardır!
2. **Multi-tenant adaptör servisi:** Yüzlerce müşteri için yüzlerce 130 GB model kopyalamak yerine **tek donmuş baz model + yüzlerce 84 MB LoRA adaptörü** tutulur.

### 4.3. Hiperparametre Pratiği

- **Target modules:** Yalnızca `q_proj, v_proj` yerine **tüm lineer katmanlara** (`q,k,v,o,gate,up,down`) LoRA eklemek genellikle Full FT kalitesine çok daha yakındır.
- **Öğrenme oranı (`lr`):** LoRA parametre sayısı az olduğu için tipik olarak Full FT'den **5×–10× daha yüksek** `lr` (ör. $1\times 10^{-4}$ – $2\times 10^{-4}$ vs FFT'de $1\times 10^{-5}$ – $2\times 10^{-5}$) ister.
- **LoRA Dropout:** Küçük veri setlerinde aşırı uyumu (*overfitting*) azaltmak için `0.05`–`0.1`.

### 4.4. Çalışan Saf Python/NumPy Benzeri LoRA Katmanı ve VRAM Hesaplayıcı

*(Bağımlılıksız Python 3.11 — doğrudan çalıştırılabilir!)*

```python
from __future__ import annotations
import math
import random
from typing import List

class LoRALinearDemo:
    """Sıfır bağımlılıklı eğitimsel LoRA lineer katmanı: y = (W0 + (alpha/r)*B@A) @ x."""

    def __init__(self, d_in: int, d_out: int, rank: int, alpha: float, seed: int = 42) -> None:
        self.d_in, self.d_out, self.rank = d_in, d_out, rank
        self.scale = alpha / rank
        rng = random.Random(seed)
        # Donmuş W0 (örnek değerler)
        self.w0: List[List[float]] = [
            [rng.gauss(0.0, 1.0 / math.sqrt(d_in)) for _ in range(d_in)]
            for _ in range(d_out)
        ]
        # A: Gauss başlatma, B: SIFIR başlatma -> başlangıçta delta_W = 0
        self.A: List[List[float]] = [
            [rng.gauss(0.0, 1.0 / math.sqrt(d_in)) for _ in range(d_in)]
            for _ in range(rank)
        ]
        self.B: List[List[float]] = [[0.0] * rank for _ in range(d_out)]

    @staticmethod
    def _matvec(M: List[List[float]], v: List[float]) -> List[float]:
        return [sum(row[j] * v[j] for j in range(len(v))) for row in M]

    def forward(self, x: List[float]) -> List[float]:
        base = self._matvec(self.w0, x)
        low = self._matvec(self.A, x)
        delta = self._matvec(self.B, low)
        return [base[i] + self.scale * delta[i] for i in range(self.d_out)]

    def param_summary(self) -> tuple[int, int, float]:
        w_cnt = self.d_in * self.d_out
        lora_cnt = self.rank * (self.d_in + self.d_out)
        return w_cnt, lora_cnt, 100.0 * lora_cnt / w_cnt

def compare_training_vram(params_b: float, trainable_ratio: float = 0.005) -> dict[str, float]:
    """Ağırlık + gradyan + AdamW optimizer VRAM tahmini (GiB; aktivasyon/CUDA hariç)."""
    gib = 1024 ** 3
    N = params_b * 1e9
    n_train = N * trainable_ratio
    dq_bits_per_param = 4.0 + (8.0 / 64.0) + (32.0 / (64.0 * 256.0))  # 4.127 bit/param
    return {
        "FFT_16B_GiB": round(N * 16 / gib, 2),
        "FFT_18B_GiB": round(N * 18 / gib, 2),
        "LoRA_BF16_GiB": round((N * 2 + n_train * 16) / gib, 2),
        "QLoRA_NF4_DQ_GiB": round((N * dq_bits_per_param / 8.0 + n_train * 16) / gib, 2),
    }

if __name__ == "__main__":
    layer = LoRALinearDemo(d_in=4, d_out=3, rank=2, alpha=4.0)
    x = [1.0, -0.5, 0.2, 0.8]
    y_init = layer.forward(x)
    # B sıfır olduğu için başlangıçta LoRA katkısı tam sıfırdır!
    layer.B[0][0] = 0.25
    y_after = layer.forward(x)
    print("Başlangıç (delta=0):", [round(v, 4) for v in y_init])
    print("B[0][0]=0.25 sonrası:", [round(v, 4) for v in y_after])
    for size in (7, 8, 14, 70):
        print(f"{size:2d}B ->", compare_training_vram(size))
```

---

## 5. QLoRA: NF4, Double Quantization ve Paged Optimizers

**QLoRA** (Dettmers et al., 2023), dondurulmuş temel ağırlıkları **4-bit NormalFloat (NF4)** formatında tutar, ancak geri yayılım ve LoRA matris çarpımlarını yüksek hassasiyette (**BF16** compute dtype) anlık dequantize ederek gerçekleştirir.

Üç temel mühendislik yeniliği:

1. **NF4 (NormalFloat 4-bit):** Standart INT4 kuantalama sayıları eşit aralıklı kutulara böler. Oysa eğitilmiş sinir ağı ağırlıkları yaklaşık **sıfır ortalamalı Normal (Gauss) dağılımı** $\mathcal{N}(0, \sigma^2)$ izler! NF4, 16 kuantalama seviyesini ($2^4=16$) Normal dağılımın **eşit olasılık kütlesine sahip kantillerine** yerleştirir; bilgi-teorik olarak optimaldir.
2. **Double Quantization (DQ):** Kuantalama sabitlerini de kuantalize etmek!
   - Naif blok kuantalamada (`blocksize = 64`), her 64 ağırlık için bir **FP32 scale** ($32$ bit) gerekir $\Rightarrow \frac{32}{64} = \mathbf{0{,}5000\text{ bit/param}}$ ek yük.
   - Double Quantization, bu FP32 scale değerlerini **256'lı bloklar** hâlinde FP8'e (8 bit) indirger ve üst düzeyde yalnızca bir FP32 scale saklar:
     $$\frac{8}{64} + \frac{32}{64 \times 256} = 0{,}125 + 0{,}00195 = \mathbf{0{,}1270\text{ bit/param}}$$
   - **Tasarruf:** Parametre başına **0,373 bit** (70B modelde ~3 GiB+ VRAM tasarrufu!).
3. **Paged Optimizers:** Uzun dizilerin oluşturduğu anlık bellek sıçramalarında (*gradient checkpointing* sırasında bile) NVIDIA unified memory ile AdamW optimizer durum sayfalarını otomatik olarak CPU RAM ↔ GPU VRAM arasında taşır ve OOM çökmelerini önler.

### 5.1. Doğrulanmış Eğitim VRAM Karşılaştırması (Aktivasyonlar ve CUDA Bağlamı Hariç)

| Model Boyutu | Full FT (16 B/p) | Full FT (18 B/p) | LoRA (BF16 baz, %0,5 eğitilebilir) | QLoRA (NF4 + DQ, %0,5 eğitilebilir) |
| :---: | :---: | :---: | :---: | :---: |
| **7B** | 104,3 GiB | 117,3 GiB | 13,6 GiB | **3,88 GiB** |
| **8B** | 119,2 GiB | 134,1 GiB | 15,5 GiB | **4,44 GiB** |
| **14B** | 208,6 GiB | 234,7 GiB | 27,1 GiB | **7,77 GiB** |
| **70B** | 1.043,1 GiB | 1.173,5 GiB | 135,6 GiB | **38,85 GiB** |

> **Gerçeklik Kontrolü:** Bu tablo **yalnızca ağırlık + gradyan + optimizer durumudur**. Gerçek eğitimde aktivasyonlar, gradient buffer'ları ve CUDA çekirdekleri nedeniyle pratik GPU ihtiyacı (ör. `batch=1`, `seq_len=2048–4096`, `gradient_checkpointing=True` ile) genellikle tablo değerinin üstüne **+3 ila +15 GiB** ekler. Örneğin 7B QLoRA pratikte 12–16 GiB tek kartta rahat çalışır; 70B QLoRA tek 80 GiB kartta sığar ama dequantizasyon maliyeti nedeniyle BF16 LoRA'ya göre adım süresi yavaşlar.

---

## 6. Sentetik Veri Üretimi ve Kalite Mühendisliği

Gerçek, temiz ve etiketli veri kıttır. **Sentetik veri**, güçlü bir öğretmen (*teacher*) model veya doğrulayıcı (*verifier*) ile eğitim örnekleri üretmektir:

- **Rejection Sampling (Best-of-N Filtreleme):** Bir soru için $N$ çözüm üret, **birim test / derleyici / kural doğrulayıcı** geçenleri sakla. Matematik ve kodda çok etkilidir (bkz. [[L03-hizalama-rlhf-dpo-grpo-ve-guvenli-egitim|L03]] RLVR).
- **LIMA İlkesi (*Less Is More for Alignment*):** Bilgi ön-eğitimden gelir; format ve üslup için 100.000 gürültülü örnek yerine **1.000–10.000 çok yüksek kaliteli, çeşitli ve tutarlı** örnek sıklıkla daha iyi sonuç verir.
- **Model Çöküşü (*Model Collapse*) Riski:** Sentetik veriyi denetimsiz ve nesiller boyu kendi çıktılarıyla tekrar eğitmek dağılım kuyruklarını (*tail diversity*) yok eder. Her zaman gerçek veri + otomatik doğrulayıcı + tekilleştirme ile karıştırılmalıdır.
- **Lisans / ToS Uyarısı:** Ticari kapalı API çıktılarının rakip model eğitiminde (*distillation*) kullanımı çoğu sağlayıcının Hizmet Şartları (*ToS*) ile kısıtlanmıştır; eğitim öncesi sözleşme kontrolü zorunludur (`doğrulama gerekli`: sağlayıcı bazlı güncel ToS maddeleri).

---

## 7. Catastrophic Forgetting, Hizalama Aşınması ve Güvenlik (`K12` Aktarımı)

### 7.1. Yıkıcı Unutma (Catastrophic Forgetting)

Sadece dar bir görev verisiyle (ör. yalnızca SQL üretimi) yüksek `lr` veya uzun epoch ile fine-tuning yapıldığında, ağırlıklar eski görevlerin minimum vadisinden uzaklaşır: model SQL'i iyi yazar ama genel muhakemeyi, Türkçe akıcılığını veya JSON uyumluluğunu kaybeder.

**Azaltma Teknikleri:**
- **Data Replay / Karıştırma:** Eğitim setine %5–%15 genel yetenek ve **güvenlik/reddetme örnekleri** eklemek.
- **Düşük `lr` & Erken Durdurma:** Doğrulama kaybı (*val loss*) yükselmeden durmak (1–3 epoch çoğunlukla yeterlidir).
- **Ağırlık Birleştirme / Interpolasyon (Weight Averaging / Task Arithmetic / SLERP):** İnce ayarlı ağırlığı baz modelle oranlı karıştırmak ($\theta' = (1-\lambda)\theta_{\text{base}} + \lambda\theta_{\text{ft}}$).
- **KL Düzenlileştirme:** Referans politikadan aşırı sapmayı cezalandırmak (bkz. [[L03-hizalama-rlhf-dpo-grpo-ve-guvenli-egitim|L03]]).

### 7.2. Güvenlik Zafiyetleri ve Başarısızlık Senaryosu (`K12` §5 Tam Aktarımı)

1. **Fine-tuning hizalamayı zayıflatabilir:** Veri seti zararsız görünse bile güvenlik örnekleri içermediğinde RLHF ile işlenmiş reddetme eğilimleri belirgin biçimde aşınabilir (yetenek eklerken savunma çıkarmak!).
2. **Ezberleme → mahremiyet sızıntısı (`K12` Vakası):** *Bir ekip, iç dokümanlarıyla fine-tuning yapar. Aylar sonra modelin, dokümanlarda geçen bir müşteri kimlik bilgisini belli promptlarda **kelimesi kelimesine** ürettiği fark edilir. Kimse zararlı bir şey yapmadı: model loss'u düşürmek için ezberledi.* → **Membership inference** & **model inversion** (**OWASP LLM02**).
3. **Zehirli veri ve arka kapı:** Üçüncü taraf veri setlerine sızan tetikleyiciler görünmez arka kapı bırakır (**OWASP LLM04** → [[G13-egitim-zamani-saldirilari|G13]]).
4. **Güvensiz ağırlık dosyası:** İndirilen ince ayarlı model dosyalarını `pickle` (`.bin`/`.pt`) ile yüklemek **rastgele kod yürütme (RCE)** riski taşır (**OWASP LLM03**). Her zaman **`safetensors`** kullanın ve SHA-256 doğrulayın!

**Savunma Kontrol Listesi:**
- Eğitime giren veriden tüm PII / sırlar / API anahtarları önceden temizlenir.
- Veri kaynağı köken doğrulaması (*provenance*) tutulur.
- Fine-tuning sonrası **hem yetenek hem güvenlik regresyon eval'i** koşulur ([[E01-degerlendirme-eval-tasarimi|E01]]).
- Uygulama katmanında bağımsız girdi/çıktı kontrolleri korunur (`hizalama tek savunma olamaz`).

---

## 8. Sık Yapılan Hatalar (Anti-Patterns)

- Güncel bilgi eklemek için RAG yerine LoRA eğitmek.
- `[EOS]` token'ını unutmak veya eğitim ile çıkarımda farklı chat template kullanmak (gizli doğruluk çöküşünün #1 sebebi!).
- Prompt baseline + RAG ölçümü yapmadan doğrudan GPU kiralayıp eğitim başlatmak.
- Yalnızca `train_loss` grafiğine bakıp ezberleyen modeli üretime almak.

---

## 9. Alıştırmalar

**A1 — LoRA Parametre Matematiği (Sayısal):** `d_in = 8192`, `d_out = 28672` boyutlu bir FFN katmanına `r = 32` LoRA uygulanıyor. Orijinal $W_0$ ve LoRA ($A+B$) parametre sayıları ile tasarruf oranını hesaplayın.

**A2 — Double Quantization (Sayısal):** `blocksize = 128`, birinci aşama scale FP32, ikinci aşama FP8 (`256` scale başına bir FP32 scale) kullanılsaydı, parametre başına toplam bit yükü (4-bit ağırlık + metadata) ne olurdu?

**A3 — Mimari Karar (Vaka):** Bir e-ticaret platformu, (a) her gün değişen 50.000 ürünün fiyat/stok bilgisini yanıtlayan, (b) iade politikasını yalnızca şirket içi çok katı bir XML/JSON şemasıyla döndüren bir asistan istiyor. Her iki gereksinime ayrı ayrı Prompt / RAG / Fine-tuning önerin.

**A4 — QLoRA Bellek Kontrolü (Sayısal):** 14B bir modeli tek bir **24 GiB** GPU'da eğitmek istiyorsunuz. Tabloya göre `QLoRA NF4+DQ` statik maliyeti `7,77 GiB`. Eğitim yine de neden OOM verebilir? Hangi 3 ayar bunu önler?

**A5 — Güvenlik (Uygulama):** İnce ayarlı bir LoRA adaptörünü dış bir kaynaktan indirdiniz. Üretime bağlamadan önce uygulamanız gereken 3 zorunlu güvenlik kontrolünü yazın.

---

## 10. Eksiksiz Cevap Anahtarı

- **A1:** $W_0 = 8192 \times 28672 = \mathbf{234.881.024}$ parametre. LoRA $= r(d_{\text{in}} + d_{\text{out}}) = 32 \times (8192 + 28672) = 32 \times 36864 = \mathbf{1.179.648}$ parametre. Oran: $\frac{1.179.648}{234.881.024} \approx \mathbf{\%0{,}502}$ (**~199× daha az parametre**).
- **A2:** Ağırlık: `4,0000` bit. Birinci aşama FP8 scale: `8 / 128 = 0,0625` bit. İkinci aşama FP32 scale: `32 / (128 × 256) = 0,000977` bit. Toplam: **`4,0635 bit/param`** (ek yük yalnızca `0,0635 b/p`; ama büyük blok boyutu kuantalama hatasını biraz artırır).
- **A3:** **(a) Fiyat/stok:** Kesinlikle **RAG / Tool Use (API/DB sorgusu)** — anlık veri ve kesin doğruluk gerekir, ağırlıklara gömülemez. **(b) Katı şema/format:** Önce **Structured Output + Prompt** (modern API'ler şema garantisi verir!); yalnızca çok yüksek hacimli yerel küçük bir model kullanılacaksa düşük maliyet için **SFT/LoRA** ile format pekiştirilir.
- **A4:** `7,77 GiB` yalnızca ağırlık+gradyan+optimizer'dır. Uzun `max_seq_len` (ör. 8K–16K) ve büyük `micro_batch_size`, **aktivasyon belleğini** hızla 20+ GiB'ye taşır ve CUDA çalışma alanı eklenir. Önlemler: (1) **`gradient_checkpointing=True`**, (2) **`micro_batch_size=1` + `gradient_accumulation`**, (3) **`paged_adamw_8bit` veya sequence length sınırı / packing**.
- **A5:** (1) Yalnızca **`safetensors`** formatını kabul etmek (`pickle` `.bin`/`.pt` yasak — **LLM03**) ve SHA-256 doğrulamak; (2) İzole sandbox'ta yetenek + **güvenlik/red-team regresyon eval'i** (arka kapı / tetikleyici ve reddetme aşınması testi); (3) Eğitim verisi köken/lisans ve PII sızıntısı incelemesi (**LLM02**, **LLM04**).

---

**İleri Okuma ve Devam:** [[L03-hizalama-rlhf-dpo-grpo-ve-guvenli-egitim|L03: Hizalama (RLHF, DPO, GRPO) ve Güvenli Eğitim]] · [[L05-inference-optimizasyonu-quantization-ve-yerel-llm|L05: Inference Optimizasyonu ve Quantization]]

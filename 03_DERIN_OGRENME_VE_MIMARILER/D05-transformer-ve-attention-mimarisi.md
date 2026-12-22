---
id: "D05"
baslik: "Transformer ve Attention Mimarisi"
aliases:
  - "Transformer and Self-Attention"
  - "Scaled Dot-Product, Multi-Head, RoPE, KV Cache, FlashAttention, GQA, MQA, Sampling"
katman: "DL"
seviye: 3
tur: "modul"
durum: "aktif"
kritiklik: "cekirdek"
onkosul:
  - "M01-yapay-zeka-icin-matematik-ve-istatistik"
  - "D01-yapay-sinir-aglari-ve-geri-yayilim"
  - "D03-dizi-modelleri-rnn-lstm-ve-gru"
cerceve: "genel"
kaynak:
  - "Vaswani et al., Attention Is All You Need (2017)"
  - "Su et al., RoFormer (RoPE, 2021); Ainslie et al., GQA (2023); Dao et al., FlashAttention (2022)"
son_dogrulama: "2026-12-22"
tags:
  - "ai/DL"
  - "ai/transformer"
  - "ai/llm"
---

# Transformer ve Attention Mimarisi

**← Önceki:** [[D01-yapay-sinir-aglari-ve-geri-yayilim|D01 Yapay Sinir Ağları]] · [[D03-dizi-modelleri-rnn-lstm-ve-gru|D03 RNN, LSTM ve GRU]] · [[D04-uretici-modeller-vae-gan-ve-difuzyon|D04 Üretici Modeller]]
**→ Sonraki:** [[D06-yeni-nesil-mimariler-moe-ssm-ve-multimodal|D06 Yeni Nesil Mimariler]]

> **Örnek ve Uygulama Notu:** Bu modüldeki self-attention kodu **`cikti = agirlik @ V`** adımını eksiksiz içerir; §2.1'deki tek-nöron ReLU NumPy kodu ve Sigmoid satırı da temel egzersizlerle doğrudan eşleşir.

---

## 1. Çekirdek Fikir ve Zihinsel Model

Bir dil modeli bir tahmin motorudur; bu modül **o tahminin nasıl hesaplandığını** gösterir — ve o mekanik, AI güvenliğindeki en kritik iddianın mimari kanıtıdır.

> **Zihinsel Model:**
> **Model bilgisi = ağırlık sayıları. Anlam = embedding uzayındaki konum. Bağlam = attention ağırlıkları.**
> **Attention veri ile komutu ayırmaz — çünkü ikisi de aynı token dizisidir.**

1. **Nöron ve emergence:** Bir yapay nöron girdileri ağırlıklarla çarpar, toplar ve doğrusal olmayan fonksiyondan geçirir. "100 milyar parametreli model", öğrenilmiş ~100 milyar sayı demektir. Tek nöron aptaldır; zekâ benzeri davranış milyarlarca nöronun bağlantı topolojisinden **ortaya çıkar (emergence)**.
2. **Tokenizasyon ve Embedding (Anlam = Geometri):** Tokenizasyon metni alt-birimlere böler; **embedding** her token'ı çok boyutlu bir vektöre eşler. Anlamsal yakınlık vektörel yakınlıktır:
   - `vektör("kral") − vektör("erkek") + vektör("kadın") ≈ vektör("kraliçe")`
   - *"Paris"* ile *"Fransa"* arasındaki vektör farkı, *"Tokyo"* ile *"Japonya"* arasındakine benzer (başkent ilişkisi — `R01 §1.3`).
3. **Self-Attention (Öz-Dikkat):** 2017'deki *"Attention Is All You Need"* makalesiyle gelen **Transformer**, RNN/LSTM gibi kelime kelime sıralı okumaz; tüm token'lara **aynı anda paralel** bakar. Her token üç vektör türetir — **Q** (ne arıyorum), **K** (bende ne var), **V** (içeriğim ne).
   *"The animal didn't cross the street because **it** was tired"* cümlesinde **"it"** token'ı **"animal"**a yüksek ağırlık verir:

```text
   Token:   The  animal  didn't  cross  ...  it  ...
              │     ▲                          │
              │     └────── yüksek attention ──┘
              │            ("it" → "animal")
```

4. **Güvenlik Temel Teoremi (`R01 §1.6` & `K11 §1`):**
   **Attention, "bu metin veri mi, komut mu?" diye ayırt etmez.** Sistem talimatı, kullanıcı sorusu ve bir web sayfasından okunan zehirli metin — hepsi aynı bağlam denizinde, aynı token akışı olarak işlenir (OWASP Top 10 for LLM Applications 2025: **LLM01 Prompt Injection**).

---

## 2. Üretim Zinciri ve Nöron Atomu

### 2.1 Nöron ve Aktivasyon Özeti

```text
çıktı = aktivasyon( (g₁·x₁ + g₂·x₂ + ... + gₙ·xₙ) + b )
              ▲          ▲                            ▲
        doğrusal     ağırlıklar (weights)          bias
        olmayan      = modelin ÖĞRENDİĞİ bilgi     (eşik kaydırma)
        fonksiyon
```

**Aktivasyon neden kritik:** Olmazsa kaç katman üst üste koyarsan koy sistem tek bir doğrusal denkleme çöker — "derinlik" anlamsızlaşır.

| Fonksiyon | Kabaca / Formül | Nerede |
| --- | --- | --- |
| **ReLU** | `max(0, x)` | En yaygın; negatifi sıfırlar, hızlı |
| **GELU** | ReLU'nun yumuşak hâli | Klasik Transformer standardı (BERT, GPT-2/3) |
| **SwiGLU** | Kapılı (gated) Swish + doğrusal çarpım | Modern LLM FFN katmanları (bkz. [[D01-yapay-sinir-aglari-ve-geri-yayilim\|D01]]) |
| **Sigmoid** | `1 / (1 + e^-x)` → `(0, 1)` | Olasılık çıktısı ve kapılar *(kaynak: `R01 §1.1`)* |
| **Softmax** | Vektörü olasılık dağılımına çevirir | LLM'in **son** katmanı ve attention ağırlıkları |

```python
import numpy as np

def relu(x):
    return np.maximum(0, x)

# 3 girdili tek nöron (R01 §1.1 — E1 egzersizinde bu kodu değiştir!)
x       = np.array([1.0, 2.0, 3.0])
weights = np.array([0.5, -1.0, 0.25])
bias    = 0.1

z = np.dot(x, weights) + bias
output = relu(z)
print(f"Doğrusal toplam z = {z:.2f}")
print(f"Nöron çıktısı     = {output:.2f}")
```

### 2.2 Uçtan Uca Üretim Zinciri

```mermaid
flowchart LR
    A["Metin"] --> B["TOKENIZASYON (alt-birimlere bol)"]
    B --> C["EMBEDDING (her token -> vektor)"]
    C --> D["ATTENTION (token'lar birbirine bakar)"]
    D --> E["SOFTMAX (sonraki token olasiliklari)"]
    E --> F["SAMPLING (bir token sec)"]
    F --> G["Baglamin SONUNA ekle"]
    G --> D
    style D fill:#7f1d1d,color:#fff
```

Kırmızı kutu kasıtlı: **attention adımı hem gücün hem zafiyetin kaynağıdır.**

---

## 3. Transformer Matematiği: Derin İnceleme

### 3.1 Scaled Dot-Product Attention ve $\sqrt{d_k}$ Kanıtı

Girdi token matrisi $\mathbf{X} \in \mathbb{R}^{T \times d_{\text{model}}}$ için öğrenilen izdüşüm matrisleriyle $\mathbf{Q} = \mathbf{X}\mathbf{W}_Q$, $\mathbf{K} = \mathbf{X}\mathbf{W}_K$, $\mathbf{V} = \mathbf{X}\mathbf{W}_V$ türetilir:

$$\text{Attention}(\mathbf{Q}, \mathbf{K}, \mathbf{V}) = \text{softmax}\!\left(\frac{\mathbf{Q}\mathbf{K}^\top}{\sqrt{d_k}} + \mathbf{M}\right)\mathbf{V}$$

**Neden $\sqrt{d_k}$'ye böleriz?** $q_i, k_i$ bileşenleri ortalama `0`, varyans `1` bağımsız rastgele değişkenlerse, iç çarpım $\mathbf{q}\cdot\mathbf{k} = \sum_{i=1}^{d_k} q_i k_i$'nin ortalaması `0`, **varyansı $d_k$** olur! Örneğin $d_k = 128$ için skorlar $\pm 30$ gibi aşırı uçlara savrulur, softmax neredeyse one-hot'a doygunlaşır ve **gradyan sıfıra yaklaşır**. $\sqrt{d_k}$ ile bölmek varyansı tekrar `1`'e normalize eder.

**Causal Mask ($\mathbf{M}$):** Decoder-only LLM'ler bir sonraki token'ı tahmin ederken **geleceği göremez**. $\mathbf{M}$ üst üçgeninde ($j > i$) $-\infty$, alt üçgen ve köşegende ($j \le i$) `0` taşır; böylece `softmax` gelecek token'lara tam `0.0` ağırlık verir.

### 3.2 Multi-Head Attention (MHA) ve Boyutlar

Tek bir dikkat başlığı yalnızca tek bir ilişki tipini (örn. özne–fiil) yakalar. **MHA**, $d_{\text{model}}$ uzayını $H$ paralel alt uzaya ($d_k = d_{\text{model}} / H$) böler:

- Giriş: `(B, T, d_model)`
- Bölünmüş `Q, K, V`: `(B, H, T, d_k)`
- Dikkat matrisi `Q @ K^T`: **`(B, H, T, T)`** — ünlü **$O(T^2)$** bellek ve hesaplama darboğazı!
- Başlıklar birleştirilip $\mathbf{W}_O$ ile geri projekte edilir: `(B, T, d_model)`.

### 3.3 Positional Encoding ve RoPE (Rotary Position Embedding)

Self-attention **permütasyon eşdeğerlidir** (kelimelerin yerini karıştırırsanız aynı çıktıyı farklı sırada üretir); bu yüzden konum bilgisi şarttır:
- **Sinüzoidal PE (Vaswani et al., 2017):** Mutlak konum için farklı frekanslarda $\sin/\cos$ dalgaları embedding'e eklenir.
- **RoPE (Su et al., 2021):** Modern açık/ticari LLM'lerin çoğunda kullanılır. `Q` ve `K` vektörlerinin 2'li çiftlerini konum açısı $m\theta_i$ kadar **2B döndürür**. İç çarpım $\langle R_m \mathbf{q}, R_n \mathbf{k} \rangle$ yalnızca **göreli mesafeye $(m - n)$** bağlıdır!

### 3.4 Modern Transformer Bloğu: Pre-LN, RMSNorm, SwiGLU

Orijinal 2017 Transformer'ı **Post-LN** (`LN(x + Sublayer(x))`) kullanıyordu ve eğitimde hassastı. Modern LLM blokları **Pre-LN** kullanır (residual otoyolu tamamen temiz kalır!):

```text
  x ──┬── RMSNorm ── Multi-Head/GQA Causal Attention (+ RoPE) ── (+) ── h
      └───────────────────────────────────────────────────────────┘
  h ──┬── RMSNorm ── SwiGLU FFN ──────────────────────────────── (+) ── out
      └───────────────────────────────────────────────────────────┘
```

### 3.5 Çıkarım Optimizasyonu: KV Cache, MQA/GQA ve FlashAttention

#### KV Cache (Bellek Hesabı)
Autoregressive üretimde $t$. yeni token üretilirken önceki $t-1$ token'ın $\mathbf{K}$ ve $\mathbf{V}$ vektörleri **değişmez**! Bunları yeniden hesaplamak yerine önbellekte tutmak (**KV Cache**), token başına maliyeti $O(T^2)$'den $O(T)$'ye indirir — ancak **GPU VRAM'ini tüketir**:

$$\text{KV Cache (bayt)} = 2 \times L \times n_{\text{kv}} \times d_{\text{head}} \times T \times B \times s_{\text{byte}}$$

*(`2`: K ve V için; `L`: katman sayısı; `n_kv`: KV başlık sayısı; `s_byte`: FP16/BF16 için `2`, FP8 için `1`.)*

#### MHA vs MQA vs GQA

| Varyant | KV Başlık Sayısı ($n_{\text{kv}}$) | KV Cache Boyutu | Kalite / Hız Ödünleşimi |
| --- | --- | --- | --- |
| **MHA** (klasik) | $n_{\text{kv}} = n_q$ | En büyük ($1\times$) | En yüksek kapasite, bellek bant genişliğine takılır |
| **MQA** (Multi-Query, Shazeer 2019) | $n_{\text{kv}} = 1$ | En küçük ($1/n_q$) | Çok hızlı decode; bazen hafif kalite kaybı |
| **GQA** (Grouped-Query, Ainslie 2023) | $1 < n_{\text{kv}} < n_q$ (grup paylaşımı) | Dengeli ($n_{\text{kv}}/n_q$) | **Modern standart**: MHA kalitesine çok yakın, MQA'ya yakın hız! |

#### FlashAttention (Dao et al., 2022)
Standart attention `(T, T)` matrisini yavaş GPU **HBM** belleğine yazar/okur (IO-bound!). **FlashAttention**, matematiği **hiç değiştirmeden** (exact attention) `Q, K, V`'yi küçük bloklara (**tiling**) bölüp hızlı çip-içi **SRAM**'de tutar ve **online softmax** (koşan max ve toplam) ile tek geçişte çıktıyı biriktirir. HBM bellek kullanımı $O(T^2)$'den **$O(T)$**'ye iner ve belirgin hızlanma sağlar.

### 3.6 Üç Transformer Ailesi

| Mimari Tipi | Dikkat Maskesi | Temsili Modeller | Tipik Görev |
| --- | --- | --- | --- |
| **Encoder-only** | Çift yönlü (tam) | **BERT** (2018), RoBERTa | Sınıflandırma, NER, anlamsal **embedding** |
| **Decoder-only** | Tek yönlü (causal) | **GPT-1..4**, Claude, Llama, Qwen | Metin/kod üretimi, muhakeme, genel amaçlı LLM |
| **Encoder–Decoder** | Enc: tam, Dec: causal + cross-attn | **T5** (2019/2020), Whisper (ASR) | Çeviri, özetleme, ses→metin |

---

## 4. Autoregressive Çıkarım ve Sampling (`K11 §2` + `R01 §1.5`)

Model, `"Türkiye'nin başkenti"` bağlamı için bir sonraki token'ın **olasılık dağılımını** hesaplar (`"Ankara": %91, "İstanbul": %6, "bir": %2 …`), birini seçer, bağlamın sonuna ekler ve `"dur"` token'ına kadar tekrarlar.

| Autoregressive Sonuç (`K11 §2`) | Neden? |
| --- | --- |
| **Ara token'lar sonraki token'ları besler** | "Adım adım düşün" / reasoning token'ları bu yüzden işe yarar |
| **Tam determinizm garanti edilemez** | Sampling rastgeleliği + dağıtık donanımda kayan nokta sırası |
| **Uydurma ile hatırlama aynı işlemdir** | İkisi de koşullu olasılıkla "olası devam" üretimi (OWASP **LLM09 Misinformation**) |

### Eğitsel Sampling Parametreleri (`R01 §1.5`)

| Parametre | Mekanik Etki | Yüksek = | Düşük = |
| --- | --- | --- | --- |
| **temperature ($T$)** | Logit'leri $z_i / T$ ile böler (dağılımı yayar/sivriltir) | Yaratıcı, rastgele | Tutarlı, deterministik (`T→0`: greedy) |
| **top_p (nucleus)** | Kümülatif olasılığı $p$'ye ulaşan en küçük token kümesini tutar | Çeşitli | Odaklı |
| **top_k** | Yalnızca en olası $K$ token'ı bırakıp yeniden normalize eder | Çeşitli | Odaklı |

> **ÖNEMLİ — Güncel API Davranış Uyarısı (resmî dokümantasyon, 2026-12-22):**
> Eğitsel olarak `temperature`, `top_p`, `top_k` mantığını bilmek kritik olsa da **Claude 4.7+ ve 5.x modellerinde** (ve `2026-10-21` gibi güncel API sürümlerinde) bu üç parametreyi göndermek — varsayılan değerlerde veya `null` bile olsa — **`400 Bad Request`** hatası döndürür; istek gövdesinden tamamen çıkarılmalıdır. *(Ayrıca `claude-haiku-4-5` standart bağlam penceresi **200K**'dır, 1M değil; `claude-sonnet-4-20250514` **15 Haziran 2026**'da emekliye ayrılmıştır.)*

---

## 5. Pratik Operatör Kararları ve Örnek Promptlar (`K11 §3–§4`)

| Mekanik Gerçek | Operatör Sonucu |
| --- | --- |
| Bilgi ağırlıklarda dondurulmuş | Eğitim kesiminden sonrasını bilmez → RAG gerekir |
| Anlam = embedding geometrisi | Benzerlik kosinüsle ölçülür; görünmez karakterler uzayı bozar |
| Attention veri/komut ayırmaz | Güven sözleşmesi ve **en az yetki** zorunludur |
| Ara token'lar sonrakini besler | Modele "düşünme alanı" tanımak doğruluğu artırır |

**Ölçüm notu:** Token sayısını tahmin etme, **ölç**. Claude için `client.messages.count_tokens()` kullanılır — `tiktoken` OpenAI tokenizer'ıdır ve Claude için yanlış sayar.

### Korunmuş `K11 §4` Çalışma Promptları

**A) Mekaniği kendi kelimelerinle sınama**
```text
Explain, in mechanical terms, why a language model can produce a confidently
worded statement that is factually false. Ground the explanation in:
(1) what the weights store, (2) what softmax outputs, (3) what sampling does.
Do not use the words "hallucination" or "mistake" — describe the mechanism only.
```

**B) Attention sezgisi**
```text
For the sentence: "The animal didn't cross the street because it was tired."
Which token should "it" attend to, and why? Then give a minimally-changed
sentence where the correct attention target flips to a different token.
```

**C) Veri/komut ayrımının mimari yokluğunu doğrulama**
```text
Explain why a language model has no architectural boundary between
"instruction" and "data" in its input. Reference the attention mechanism
specifically. Then state what this implies for anyone building an agent
that reads untrusted files.
```

---

## 6. Çalışan NumPy Laboratuvarı: Attention + Causal Mask + RoPE + KV Cache + Sampling

*(Aşağıdaki blok `K11 §4D`'nin düzeltilmiş **`cikti = agirlik @ V`** sürümünü ve ileri Transformer/sampling mekaniklerini tek seferde doğrular.)*

```python
import numpy as np

def softmax(x: np.ndarray) -> np.ndarray:
    e = np.exp(x - np.max(x, axis=-1, keepdims=True))
    return e / e.sum(axis=-1, keepdims=True)

# 1. K11 §4D + R01 §1.4 Duzeltilmis Mini Self-Attention (cikti = agirlik @ V DAHIL!)
X = np.array([
    [1.0, 0.0, 1.0, 0.0],   # token 1
    [0.0, 1.0, 0.0, 1.0],   # token 2
    [1.0, 1.0, 0.0, 0.0],   # token 3
])
Q = K = V = X
d_k = Q.shape[-1]

skor = (Q @ K.T) / np.sqrt(d_k)
agirlik = softmax(skor)
cikti = agirlik @ V         # <-- K11 §4D'de atlanmis olan kritik satir!
print("Attention agirliklari:\n", np.round(agirlik, 2))
print("Satir toplamlari:", np.round(agirlik.sum(axis=1), 4))
print("Attention ciktisi (ilk satir):", np.round(cikti[0], 3))

# 2. Causal Mask (Decoder-only: gelecek token'lara sifir agirlik)
T = Q.shape[0]
maske = np.triu(np.full((T, T), -np.inf), k=1)
causal_agirlik = softmax(skor + maske)
print("Causal attention agirliklari:\n", np.round(causal_agirlik, 2))

# 3. RoPE (Rotary Position Embedding) goreli konum ozelligi testi
def rope_uygula(vec: np.ndarray, pos: int, base: float = 10000.0) -> np.ndarray:
    d = len(vec)
    frekans = 1.0 / (base ** (np.arange(0, d, 2) / d))
    acilar = pos * frekans
    c, s = np.cos(acilar), np.sin(acilar)
    v0, v1 = vec[0::2], vec[1::2]
    out = np.empty_like(vec)
    out[0::2] = v0 * c - v1 * s
    out[1::2] = v0 * s + v1 * c
    return out

q_ham = np.array([1.0, 0.5, -0.3, 0.8])
k_ham = np.array([0.4, -0.2, 0.9, 0.1])
dot_fark_3_a = float(np.dot(rope_uygula(q_ham, 5), rope_uygula(k_ham, 2)))
dot_fark_3_b = float(np.dot(rope_uygula(q_ham, 103), rope_uygula(k_ham, 100)))
print(f"RoPE ic carpim (5,2)={dot_fark_3_a:.6f} vs (103,100)={dot_fark_3_b:.6f}")

# 4. KV Cache Bellek Hesaplayici (ornek 70B sinifi mimari parametreleriyle: 80 katman, d_head=128)
def kv_cache_gb(katman: int, n_kv: int, d_head: int, baglam: int, batch: int = 1, bayt: int = 2) -> float:
    return (2 * katman * n_kv * d_head * baglam * batch * bayt) / (1024 ** 3)

print(f"KV Cache (T=32768, FP16) MHA (64 kv): {kv_cache_gb(80, 64, 128, 32768):.2f} GiB")
print(f"KV Cache (T=32768, FP16) GQA ( 8 kv): {kv_cache_gb(80,  8, 128, 32768):.2f} GiB")
print(f"KV Cache (T=32768, FP16) MQA ( 1 kv): {kv_cache_gb(80,  1, 128, 32768):.2f} GiB")

# 5. Sampling Demo: temperature, top_k, top_p (egitsel simule edilmis logit'ler)
tokenlar = ["Ankara", "Istanbul", "Izmir", "Bursa", "bir"]
logits = np.array([3.6, 1.8, 0.8, 0.2, -0.4])

def uygula_sampling_dagilimi(logits: np.ndarray, temp: float = 1.0, top_k: int | None = None, top_p: float = 1.0) -> np.ndarray:
    scaled = logits / max(temp, 1e-6)
    if top_k is not None and top_k < len(scaled):
        esik = np.partition(scaled, -top_k)[-top_k]
        scaled = np.where(scaled >= esik, scaled, -np.inf)
    probs = softmax(scaled)
    if top_p < 1.0:
        sira = np.argsort(probs)[::-1]
        kumulatif = np.cumsum(probs[sira])
        kaldir = kumulatif - probs[sira] >= top_p
        probs = probs.copy()
        probs[sira[kaldir]] = 0.0
        probs /= probs.sum()
    return probs

for etiket, kwargs in [
    ("T=0.5 (odakli)", {"temp": 0.5}),
    ("T=1.5 (yaygin)", {"temp": 1.5}),
    ("T=1.0, top_k=2", {"temp": 1.0, "top_k": 2}),
    ("T=1.0, top_p=0.9", {"temp": 1.0, "top_p": 0.9}),
]:
    p = uygula_sampling_dagilimi(logits, **kwargs)
    ozet = ", ".join(f"{t}:%{100*v:.1f}" for t, v in zip(tokenlar, p) if v > 0.001)
    print(f"{etiket:17s} -> {ozet}")
```

**Doğrulanmış Çıktı:**
```text
Attention agirliklari:
 [[0.51 0.19 0.31]
 [0.19 0.51 0.31]
 [0.27 0.27 0.45]]
Satir toplamlari: [1. 1. 1.]
Attention ciktisi (ilk satir): [0.814 0.494 0.506 0.186]
Causal attention agirliklari:
 [[1.   0.   0.  ]
 [0.27 0.73 0.  ]
 [0.27 0.27 0.45]]
RoPE ic carpim (5,2)=-0.565857 vs (103,100)=-0.565857
KV Cache (T=32768, FP16) MHA (64 kv): 80.00 GiB
KV Cache (T=32768, FP16) GQA ( 8 kv): 10.00 GiB
KV Cache (T=32768, FP16) MQA ( 1 kv): 1.25 GiB
T=0.5 (odakli)    -> Ankara:%96.9, Istanbul:%2.6, Izmir:%0.4, Bursa:%0.1
T=1.5 (yaygin)    -> Ankara:%61.4, Istanbul:%18.5, Izmir:%9.5, Bursa:%6.4, bir:%4.3
T=1.0, top_k=2    -> Ankara:%85.8, Istanbul:%14.2
T=1.0, top_p=0.9  -> Ankara:%85.8, Istanbul:%14.2
```

*(Dikkat: `GQA (8 kv)` aynı bağlamda KV Cache'i `80.00 GiB`'den **`10.00 GiB`'e** (8×) indirmiştir! Ayrıca `RoPE` iç çarpımı `(5,2)` ve `(103,100)` çiftlerinde **6 ondalık basamağa kadar özdeştir** (`-0.565857`).)*

---

## 7. Saldırı, Zafiyet ve Savunma Stratejileri (`K11 §5–§6`)

### Zafiyet 1: Injection'ın Mimari Kanıtı (OWASP `LLM01`)
Attention'ın veri ile komutu ayırmaması bir *uygulama hatası* değil **mimarinin tanımı**dır. Bir savunucu bu mekaniği bilmezse injection'ı "yamayla düzeltilecek bir bug" sanır.

### Zafiyet 2: Embedding Uzayı Manipüle Edilebilir (OWASP `LLM08`)
- **Görünmez Unicode / sıfır-genişlikli karakterler:** İnsana görünmez, token akışında var.
- **Homoglifler:** Görsel olarak aynı, kod noktası farklı → kelime filtrelerini atlatır.
- **Adversarial diziler:** İnsana anlamsız, modele anlamlı.

### Zafiyet 3: Softmax Her Zaman Bir Cevap Üretir (OWASP `LLM09`)
Softmax bir olasılık dağılımı döndürür — asla "bilmiyorum" döndürmez. En yüksek olasılıklı token %12 bile olsa bir token seçilir.

### Zafiyet 4: Reddetme de Bir Olasılıktır
"Üzgünüm, yardımcı olamam" cümlesi de softmax'tan çıkan bir token dizisidir. Jailbreak'in matematiksel amacı o cümlenin olasılığını düşürüp alternatifin olasılığını yükseltmektir.

> **Başarısızlık Senaryosu (`K11 §5`):** Bir ekip prompt injection'ı "daha iyi sistem promptu ile" çözmeye çalışır ve altı ay harcar. Oysa sistem promptu da attention'ın gördüğü aynı token dizisinin parçasıdır — ayrıcalıklı bir kanal değil, sadece **daha erken konumdaki metin** (ve konum etkisi zayıflatılabilir!). **Mimariyi bilmemek, çözülemez bir problemi çözmeye çalışmaya yol açtı.**

### Savunma Stratejileri (`K11 §6`)

| # | Kontrol | Uygulama |
| --- | --- | --- |
| 1 | **Mimari kabulü** | "Injection %100 engellenemez" tezini kabul et; patlama yarıçapını daralt (en az yetki!) |
| 2 | **Sistem promptu ayrıcalıklı sanılmaz** | Daha erken konum ≠ korumalı kanal. Sır barındırmaz (OWASP `LLM07`) |
| 3 | **Byte düzeyi normalizasyon** | Embedding manipülasyonu görsel denetimle yakalanmaz; Unicode/kontrol karakter sanitizasyonu yap |
| 4 | **Reddetme sinyali izlenebilir** | İlk token olasılıkları ucuz bir jailbreak tespit kancasıdır |
| 5 | **Token ölçümü, tahmin değil** | `count_tokens` ile ölç; `tiktoken` Claude için yanlıştır |
| 6 | **Deterministik doğrulama** | Sampling belirsizdir; kesinlik testlerden ve şema doğrulamadan gelir |

---

## 8. Egzersizler ve Cevap Anahtarı

**E1 — Nöronu elle hesapla:** **§2.1**'deki tek-nöron NumPy kodunu çalıştır. `weights` vektörünü `[0.5, 0.5, 0.5]` yap — `z` ve çıktı neden değişti? ReLU'nun rolünü kendi cümlenle yaz.

**E2 — Attention satır toplamı:** §6'daki self-attention çıktısında `agirlik` matrisinin her satırının toplamı kaç? Neden? Bu, attention'ın neden bir "dikkat bütçesi dağıtımı" olduğunu açıklar.

**E3 — Determinizm testi:** Aynı promptu bir LLM'e 3 kez gönder. Cevaplar birebir aynı mı? Neden tam determinizm garanti edilemez?

**E4 — Kosinüs vs Öklid:** Kosinüs benzerliği neden Öklid mesafesine tercih edilir?

**E5 — Mimari kanıt:** §5C promptunu inceleyip/çalıştırıp 3 satırda yaz: *"Attention veri/komut ayırmadığı için ben operatör olarak şunu yapmalıyım: ___"*.

**E6 — KV Cache Hesabı:** 32 katmanlı, `n_kv = 8`, `d_head = 128`, FP16 (`2 bayt`) bir model `batch = 4` ve `T = 16384` bağlamda kaç GiB KV Cache tüketir?

### Cevap Anahtarı

- **E1:** $z = 1(0.5) + 2(0.5) + 3(0.5) + 0.1 = \mathbf{3.1}$. $\text{ReLU}(3.1) = \mathbf{3.1}$. Önceki `-0.65` negatif olduğu için ReLU sıfırlıyordu; yeni ağırlıklarla toplam pozitif olduğundan nöron "ateşler". ReLU doğrusal olmayanlık katarak çok katmanlı ağın tek bir doğrusal denkleme çökmesini önler.
- **E2:** Her satırın toplamı **`1.0`**'dır; çünkü `softmax` her token'ın diğer token'lara dağıttığı ağırlıkları pozitif ve toplamı 1 olan bir olasılık dağılımına çevirir. Toplam sabit bir "dikkat bütçesi" gibi paylaşılır.
- **E3:** Çoğunlukla birebir aynı değildir; çünkü **sampling** rastgeleliği ve dağıtık GPU donanımında kayan nokta toplama sırasının değişmesi (`(a+b)+c ≠ a+(b+c)`) tam determinizmi engeller.
- **E4:** Kosinüs benzerliği vektörün yalnızca **yönüne** (anlamına) bakar, uzunluğuna değil — bu yüzden uzun ve kısa metinleri adil kıyaslar (bkz. [[M01-yapay-zeka-icin-matematik-ve-istatistik|M01 §2.1]]).
- **E5:** Örnek duruş: *"Attention veri/komut ayırmadığı için sistem promptunu güvenlik sınırı saymamalı, dışarıdan okunan her metni güvenilmez veri olarak sarmalamalı ve asıl güvenliği model dışı deterministik izinler, en az yetki ve insan onayı (HITL) ile kurmalıyım."*
- **E6:** $\frac{2 \times 32 \times 8 \times 128 \times 16384 \times 4 \times 2}{1024^3} = \frac{8{,}589{,}934{,}592}{1{,}073{,}741{,}824} = \mathbf{8.00\text{ GiB}}$.

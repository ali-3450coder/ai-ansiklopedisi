---
id: "LLM-L01"
baslik: "Tokenizasyon, Ön-Eğitim (Pre-Training) ve Ölçekleme Yasaları"
aliases:
  - "Tokenization, Pretraining and Scaling Laws"
  - "BPE ve Chinchilla Scaling Laws"
katman: "LLM"
seviye: 2
tur: "modul"
durum: "aktif"
kritiklik: "cekirdek"
onkosul:
  - "K11-transformer-ve-attention-mekanigi"
cerceve: "genel"
kaynak:
  - "Sennrich et al. (2016) — Neural Machine Translation of Rare Words with Subword Units"
  - "Hoffmann et al. (2022) — Training Compute-Optimal Large Language Models (Chinchilla)"
  - "Kaplan et al. (2020) — Scaling Laws for Neural Language Models"
son_dogrulama: "2026-12-22"
tags:
  - "ai/llm"
  - "ai/tokenization"
  - "ai/pretraining"
  - "ai/scaling-laws"
---

# Tokenizasyon, Ön-Eğitim (Pre-Training) ve Ölçekleme Yasaları

**Önceki Katman:** [[D05-transformer-ve-attention-mimarisi|K11: Transformer ve Attention Mekaniği]]  
**Sonraki Modül:** [[L02-fine-tuning-peft-lora-ve-qlora|L02: Fine-Tuning, PEFT, LoRA ve QLoRA]]  
**İlişkili Risk:** [[G13-egitim-zamani-saldirilari|G13: Eğitim-Zamanı Saldırıları]] · OWASP **LLM02**, **LLM04**  
**Göç Kaynakları:** `K12` ön-eğitim/gradyan inişi/donmuş ağırlıklar içeriğinin ve `R01` §1.2–§1.3, §2.2 bölümlerinin tam aktarımı ve teknik genişletmesi.

---

## 1. Sezgi: Bir LLM Doğmadan Önce Neler Olur?

Bir Büyük Dil Modeli (LLM) hiçbir kelimeyi "anlamaz"; sayılarla çalışır. Ham internet metninden çalışan bir temel modele (*base model*) giden yol üç ana mühendislik katmanından oluşur:

1. **Tokenizasyon:** Ham Unicode metni, modelin sabit boyutlu sözlüğündeki tam sayı kimliklerine (`token_id`) bölmek. Yanlış tasarlanmış bir tokenizer, özellikle Türkçe gibi sondan eklemeli dillerde hem bağlam penceresini hem API faturasını katlayabilir.
2. **Ön-Eğitim (Pre-Training):** Trilyonlarca token'lık filtrelenmiş ve tekilleştirilmiş korpus üzerinde tek bir öz-denetimli (*self-supervised*) hedefi optimize etmek: **bir sonraki token'ı tahmin etmek**. Bu aşamanın sonunda model güçlü dil, kod ve dünya temsili kazanır — ama henüz **filtresizdir** ve talimat takip etmeyi bilmez.
3. **Ölçekleme Yasaları (Scaling Laws):** Sabit bir hesaplama bütçesini (`FLOPs`) model boyutuna ($N$) mı yoksa veri miktarına ($D$) mı yatırmak gerektiğini deneysel güç yasalarıyla (*power laws*) hesaplamak.

```mermaid
flowchart LR
    A["Ham Korpus (Web, Kod, Kitap)"] --> B["Filtreleme ve Tekilleştirme (MinHash + LSH)"]
    B --> C["Tokenizer (BPE / SentencePiece / BBPE)"]
    C --> D["Token Dizileri (input_ids)"]
    D --> E["Ön-Eğitim: Next-Token Prediction (C ≈ 6ND)"]
    E --> F["Base Model (Donmuş Ağırlıklar, Filtresiz)"]
    F --> G["Sonraki Aşama: SFT ve Hizalama (L02 / L03)"]
```

---

## 2. Tokenizasyon Algoritmaları

Neden karakter düzeyinde değil? Dizi uzunluğu patlar ve attention maliyeti $O(T^2)$ olarak büyür. Neden kelime düzeyinde değil? Açık uçlu dillerde ve kodda sözlük sonsuza gider; her yazım hatası veya yeni değişken adı `<UNK>` (*unknown*) token'ına çöker. **Alt-kelime (subword)** tokenizasyonu bu iki ucun dengesidir.

### 2.1. Dört Ana Yöntem Karşılaştırması

| Algoritma | Temel Birim | Birleştirme / Seçim Ölçütü | Boşluk İşleme | `<UNK>` Riski | Tipik Kullanım |
| --- | --- | --- | --- | --- | --- |
| **BPE** (Byte-Pair Encoding) | Karakter / alt-kelime | En **yüksek frekanslı** bitişik çifti açgözlü (*greedy*) birleştir | Ön-tokenizasyon (regex) gerekir | Karakter alfabesi tam değilse var | Klasik NMT, ilk GPT ailesi |
| **Byte-level BPE (BBPE)** | **UTF-8 byte (0–255)** | UTF-8 byte dizilerinde en sık bitişik çifti birleştir | Regex ön-tokenizasyon (boşluk byte olarak korunur) | **Yok (0)** — her byte dizisi kodlanır | GPT-2/3/4 sınıfı, çoğu modern LLM |
| **WordPiece** | Karakter / alt-kelime | Çiftin **olabilirlik artışı** (*likelihood* / PMI benzeri skor): $\frac{f(ab)}{f(a)\cdot f(b)}$ | `##` devam eki (ör. `##lik`) | Bilinmeyen karakterlerde var | BERT, DistilBERT, encoder modelleri |
| **SentencePiece (Unigram LM)** | Ham Unicode / byte | Büyük aday sözlükten başlayıp toplam korpus kaybını en az artıran token'ları **EM algoritması** ile budama | Boşluğu `▁` (U+2581) olarak korur; dil bağımsız | `byte_fallback=True` ile **Yok** | T5, eski Llama/Mistral sürümleri, çok dilli sistemler |

### 2.2. BPE Birleştirme Skorları: BPE vs WordPiece

Aynı `("e", "s")` çifti, `"e"` ve `"s"` ayrı ayrı zaten çok sık geçiyorsa BPE tarafından hemen birleştirilir. WordPiece ise çiftin bağımsız oluşma olasılığına oranına bakar:

$$\text{Score}_{\text{WordPiece}}(a, b) = \frac{\text{freq}(ab)}{\text{freq}(a) \cdot \text{freq}(b)}$$

Bu nedenle WordPiece, *"rastgele yan yana gelen sık harfler"* yerine *"birlikte anlamlı alt-birim oluşturan nadir çiftleri"* birleştirme eğilimindedir.

### 2.3. Çalışan Saf Python Mini-BPE Eğiticisi ve Kodlayıcısı

```python
from __future__ import annotations
from typing import Dict, List, Tuple

def get_pair_counts(vocab: Dict[Tuple[str, ...], int]) -> Dict[Tuple[str, str], int]:
    """Korpus frekanslarına göre bitişik sembol çiftlerini sayar."""
    counts: Dict[Tuple[str, str], int] = {}
    for symbols, freq in vocab.items():
        for i in range(len(symbols) - 1):
            pair = (symbols[i], symbols[i + 1])
            counts[pair] = counts.get(pair, 0) + freq
    return counts

def merge_pair(
    pair: Tuple[str, str], vocab: Dict[Tuple[str, ...], int]
) -> Dict[Tuple[str, ...], int]:
    """Seçilen çifti tüm sözlükte tek sembol olarak birleştirir."""
    merged_sym = pair[0] + pair[1]
    updated: Dict[Tuple[str, ...], int] = {}
    for symbols, freq in vocab.items():
        out: List[str] = []
        i = 0
        while i < len(symbols):
            if i < len(symbols) - 1 and symbols[i] == pair[0] and symbols[i + 1] == pair[1]:
                out.append(merged_sym)
                i += 2
            else:
                out.append(symbols[i])
                i += 1
        updated[tuple(out)] = freq
    return updated

def train_bpe(word_freqs: Dict[str, int], num_merges: int) -> List[Tuple[str, str]]:
    """Verilen kelime frekanslarından num_merges adet BPE kuralı öğrenir."""
    vocab: Dict[Tuple[str, ...], int] = {
        tuple(word) + ("</w>",): freq for word, freq in word_freqs.items()
    }
    merges: List[Tuple[str, str]] = []
    for _ in range(num_merges):
        pairs = get_pair_counts(vocab)
        if not pairs:
            break
        best_pair = max(pairs.items(), key=lambda kv: kv[1])[0]
        merges.append(best_pair)
        vocab = merge_pair(best_pair, vocab)
    return merges

def encode_word(word: str, merges: List[Tuple[str, str]]) -> List[str]:
    """Öğrenilen BPE kurallarını sırayla uygulayarak kelimeyi parçalar."""
    symbols = list(word) + ["</w>"]
    for a, b in merges:
        out: List[str] = []
        i = 0
        while i < len(symbols):
            if i < len(symbols) - 1 and symbols[i] == a and symbols[i + 1] == b:
                out.append(a + b)
                i += 2
            else:
                out.append(symbols[i])
                i += 1
        symbols = out
    return symbols

if __name__ == "__main__":
    corpus = {"low": 5, "lowest": 2, "newer": 6, "wider": 3}
    learned_merges = train_bpe(corpus, num_merges=5)
    print("Birleştirmeler:", learned_merges)
    print("Kodlama ('lower'):", encode_word("lower", learned_merges))
```

Doğrulanan birleştirme çıktısı:
`[('e', 'r'), ('er', '</w>'), ('l', 'o'), ('lo', 'w'), ('n', 'e')]`  
`final vocab`: `{('low', '</w>'): 5, ('low', 'e', 's', 't', '</w>'): 2, ('ne', 'w', 'er</w>'): 6, ('w', 'i', 'd', 'er</w>'): 3}`.  
Dikkat: `"lower"` eğitimde hiç geçmese bile `['low', 'er</w>']` olarak temiz biçimde parçalanır!

### 2.4. Türkçe ve Kod Token Maliyeti (Fertility ve UTF-8 Etkisi)

Bir tokenizer'ın verimliliği **fertility** (kelime başına ortalama token sayısı) veya **byte/token** oranıyla ölçülür. Türkçe gibi **sondan eklemeli (agglutinative)** dillerde ve kaynak kodda iki ayrı maliyet mekanizması devreye girer:

1. **Morfolojik parçalanma:** Tek bir Türkçe sözcük (`"yapılandırılamayanlardanmışsınız"`), İngilizce'de 5–7 ayrı kelimenin taşıdığı anlamı taşır. Eğitim korpusunda İngilizce ağırlıklı olan bir tokenizer, Türkçe ekleri tekil karakter veya 2–3 harflik parçalara böler.
2. **UTF-8 çok-byte maliyeti:** Standart ASCII karakterleri 1 byte iken Türkçe özel harfleri (`ç, ğ, ı, İ, ö, ş, ü`) UTF-8'de **2 byte** yer kaplar. Byte-level BPE'de nadir bir birleşim oluşmadığında her özel karakter birden çok byte token'ına ayrılabilir!
3. **Kod girintileme ve sözdizimi:** Python'da 4 boşluklu girintileme, noktalama dizileri (`->`, `===`, `!=`), `camelCase`/`snake_case` tanımlayıcılar ve sayılar (her rakamı tek tek bölen vs 3'lü gruplayan tokenizer'lar) token sayısını ciddi etkiler.

**Ölçülmüş UTF-8 Byte Karşılaştırması (Python 3.11):**

| Örnek Metin Türü | Karakter | UTF-8 Byte | Byte / Karakter |
| --- | :---: | :---: | :---: |
| İngilizce cümle (`"The software engineer configured..."`) | 71 | 71 | **1.00** |
| Türkçe cümle (`"Yazılım mühendisi dağıtık veritabanını..."`) | 62 | 75 | **1.21** |
| Sondan eklemeli Türkçe (`"yapılandırılamayanlardanmışsınız"`) | 32 | 39 | **1.22** |
| Python kod parçası | 89 | 89 | **1.00** |

> **Önemli Ölçüm Uyarısı (`R01` §2.2 Aktarımı):** Belirli bir modelin gerçek token sayısı modele özgü tokenizer sözlüğüne bağlıdır; kesin fertility oranı tahmin edilmez, ölçülür (`doğrulama gerekli`: modele göre değişir). **Anthropic Claude modelleri için asla `tiktoken` kullanma** — `tiktoken` OpenAI tokenizer'ıdır ve Claude'da yanlış sayı üretir. Doğrusu resmî API sayacıdır:

```python
import anthropic

client = anthropic.Anthropic()  # ANTHROPIC_API_KEY ortam değişkeninden okunur
with open("uzun_belge.txt", encoding="utf-8") as fh:
    metin = fh.read()

sonuc = client.messages.count_tokens(
    model="claude-sonnet-5-6",
    messages=[{"role": "user", "content": metin}],
)
print("Gerçek token sayısı:", sonuc.input_tokens)
```

*(API Notu: Resmî dokümantasyona göre `claude-sonnet-4-20250514` 15 Haziran 2026'da emekliye ayrılmıştır; güncel örneklerde `claude-sonnet-5-6` veya `claude-opus-5-6` gibi aktif ID'ler kullanılmalıdır.)*

**Embedding ve Güvenlik Köprüsü (`R01` §1.3):** Her `token_id`, çok boyutlu bir embedding vektörüne ($e \in \mathbb{R}^d$) eşlenir. Anlamsal yakınlık geometrik yakınlığa dönüşür (`vektör("kral") - vektör("erkek") + vektör("kadın") ≈ vektör("kraliçe")`). Ancak bu uzay **görünmez Unicode karakterleri** (sıfır genişlikli boşluklar, bidi kontrol karakterleri) ve **adversarial token dizileri** ile manipüle edilebilir; üretim girdi katmanında Unicode normalizasyonu (NFC/NFKC bağlama göre) ve kontrol karakteri temizliği gerekir.

---

## 3. Ön-Eğitim Veri Boru Hattı (Data Curation & Deduplication)

Modern LLM performansının belirleyicisi yalnızca mimari değil, **veri kalitesi ve çeşitliliğidir**. Kirli veya tekrarlı veri, modelin aynı hesaplama bütçesiyle daha az genelleme yapmasına ve hassas içeriği kelimesi kelimesine ezberlemesine (*verbatim memorization*) yol açar.

```text
[Ham Web/Kod/Belge]
   │
   ├─► 1. Dil Tespiti & URL/Domain Filtreleme (zararlı/spam eleme)
   ├─► 2. Sezgisel Kalite Kuralları (uzunluk, sembol/kelime oranı, tekrarlı n-gram)
   ├─► 3. Tekilleştirme (Tam SHA-256 + Yaklaşık MinHash/LSH — doküman & paragraf)
   ├─► 4. Model Tabanlı Kalite Sınıflandırıcısı & Perplexity Filtrelemesi
   ├─► 5. PII Temizleme (e-posta, TC/SSN, telefon, API anahtarları)
   ├─► 6. Dekontaminasyon (eval/benchmark sızıntısını çıkarma!)
   └─► 7. Alan Karışımı (web, kod, matematik, çok dilli) ve Müfredat Sıralaması
```

### 3.1. Tekilleştirme (Deduplication): Neden Kritik?

Aynı boilerplate metin veya haber ajansı yazısı korpusta 100 kez geçerse, model onu genellemek yerine **ezberler** ve eval kaybı yapay biçimde iyi görünür.

- **Tam tekilleştirme (Exact Dedup):** Doküman/satır üzerinde SHA-256 hash eşleşmesi. Hızlıdır ama tek bir virgül farkını kaçırır.
- **Yaklaşık tekilleştirme (Near-Dedup — MinHash + LSH):** Dokümanlar $k$-shingle (ör. 5 kelimelik kayan pencereler) kümelerine ayrılır. İki kümenin benzerliği **Jaccard indeksi** ile ölçülür:

$$J(A, B) = \frac{|A \cap B|}{|A \cup B|}$$

$N$ doküman için $O(N^2)$ ikili karşılaştırma imkânsız olduğundan **MinHash** imzaları çıkarılır ($m$ bağımsız hash fonksiyonunun minimum değerleri; $\Pr[h_{\min}(A)=h_{\min}(B)] = J(A,B)$) ve **LSH (Locality-Sensitive Hashing)** bantlarına yerleştirilerek yalnızca aynı kovaya düşen aday çiftler kontrol edilir.

### 3.2. Çalışan Mini MinHash Benzerlik Örneği

```python
import hashlib
from typing import List, Set

def word_shingles(text: str, k: int = 3) -> Set[str]:
    tokens = text.lower().split()
    return {" ".join(tokens[i : i + k]) for i in range(max(0, len(tokens) - k + 1))}

def minhash_signature(shingles: Set[str], num_hashes: int = 32) -> List[int]:
    sig: List[int] = []
    for seed in range(num_hashes):
        min_val = 2**64 - 1
        for sh in shingles:
            digest = hashlib.blake2b(f"{seed}:{sh}".encode("utf-8"), digest_size=8).digest()
            val = int.from_bytes(digest, "big")
            if val < min_val:
                min_val = val
        sig.append(min_val)
    return sig

def jaccard_exact(a: Set[str], b: Set[str]) -> float:
    return len(a & b) / len(a | b) if (a | b) else 0.0

def jaccard_est(sig_a: List[int], sig_b: List[int]) -> float:
    return sum(1 for x, y in zip(sig_a, sig_b) if x == y) / len(sig_a)

if __name__ == "__main__":
    d1 = "buyuk dil modelleri token tahmini ile egitilir ve olceklenir"
    d2 = "buyuk dil modelleri token tahmini ile egitilir ve genellenir"
    s1, s2 = word_shingles(d1, k=3), word_shingles(d2, k=3)
    print(f"Gerçek Jaccard: {jaccard_exact(s1, s2):.3f}")
    print(f"MinHash Tahmini: {jaccard_est(minhash_signature(s1), minhash_signature(s2)):.3f}")
```

### 3.3. Dekontaminasyon ve Güvenlik Hijyeni

Eval setindeki soruların (ör. yazılım testleri, matematik problemleri) ön-eğitim verisine sızması sahte yüksek skor üretir. Bu nedenle yayın öncesi n-gram örtüşmesi veya embedding benzerliğiyle **dekontaminasyon** uygulanır. Güvenlik açısından **PII maskeleme** ve **veri kökeni (provenance) kaydı** OWASP **LLM02** (*Sensitive Information Disclosure*) ve **LLM04** (*Data and Model Poisoning*) risklerini azaltan ilk hattır.

---

## 4. Next-Token Prediction ve Eğitim Döngüsü (`K12` Tam Aktarımı)

### 4.1. Olasılıksal Formülasyon

Bir token dizisi $x = (x_1, x_2, \dots, x_T)$ için öz-bağlanımlı (*autoregressive*) dil modellemesi, zincir kuralı ile ortak olasılığı koşullu dağılımların çarpımına ayırır:

$$P_\theta(x_1, \dots, x_T) = \prod_{t=1}^{T} P_\theta(x_t \mid x_{<t})$$

Modelin amacı **Negatif Log-Olabilirlik / Çapraz Entropi (Cross-Entropy) Kaybını** minimize etmektir:

$$\mathcal{L}(\theta) = -\frac{1}{T} \sum_{t=1}^{T} \log P_\theta(x_t \mid x_{<t})$$

Uygulamada başarı ölçütü olarak sıkça **Perplexity (PPL)** kullanılır:

$$\text{PPL} = \exp\bigl(\mathcal{L}(\theta)\bigr)$$

Sezgi: $\text{PPL} = 10$, modelin her adımda ortalama olarak **10 eşit olasılıklı aday token** arasından seçim yapıyormuş kadar şaşırdığı anlamına gelir. Dikkat: PPL yalnızca aynı tokenizer üzerinde karşılaştırılabilir!

### 4.2. Çekirdek Eğitim Döngüsü (`K12` Aktarımı)

> **"Öğrenme" bir optimizasyon problemidir:** ağırlıkları öyle ayarla ki modelin tahmini doğru cevaba yaklaşsın. Tüm AI eğitimi, milyarlarca boyutta tekrarlanan tek bir 4-adımlı döngüdür.

```mermaid
flowchart LR
    A["1. İleri Geçiş (Forward Pass): girdi -> ağ -> tahmin"] --> B["2. Kayıp (Loss): tahmin ne kadar yanlış? (tek sayı)"]
    B --> C["3. Geri Yayılım (Backprop): her ağırlığın suç payı = gradyan"]
    C --> D["4. Gradyan İnişi: w_yeni = w_eski - lr * grad"]
    D --> A
```

| Kavram | Mühendislik Karşılığı |
| --- | --- |
| **Loss (Kayıp)** | "Ne kadar yanlış" sayısı (LLM ön-eğitiminde Cross-Entropy, regresyonda MSE) |
| **Gradyan ($\nabla_\theta \mathcal{L}$)** | Kaybın her ağırlığa göre kısmi türevi: "bunu artırırsam hata artar mı azalır mı?" |
| **Öğrenme Oranı (`lr`)** | Adım boyu. Büyükse ıskalar (*overshoot* / ıraksama), küçükse eğitimi kilitler |
| **AdamW + Warmup/Cosine** | Momentum ve adaptif varyans ölçeklemesi + ağırlık çürümesi (*weight decay*); başta kısa *warmup*, ardından kosinüs sönümleme |
| **Karışık Hassasiyet (BF16)** | İleri/geri hesaplama hızlı BF16 tensor core'larında, hassas ağırlık güncellemesi FP32 *master copy* üzerinde yapılır |

### 4.3. Gradyan İnişini Elle Görmek ve Iraksama (`K12` & `R01` §1.2)

```python
# Hedef: f(g) = (g - 4)^2 fonksiyonunu minimize eden g'yi bul (cevap: 4.0)
def run_gd(lr: float, steps: int = 30) -> None:
    g = 0.0
    print(f"--- lr = {lr} ---")
    for adim in range(steps):
        loss = (g - 4) ** 2
        grad = 2 * (g - 4)      # d(loss)/dg
        g = g - lr * grad       # gradyan inişi adımı
        if adim % 5 == 0 or adim == steps - 1 or lr > 1.0:
            print(f"adım {adim:2d} | g={g:8.4f} | loss={loss:10.4f}")

run_gd(lr=0.1, steps=30)
run_gd(lr=1.5, steps=5)
```

Doğrulanan çıktılar:
- **`lr = 0.1`:** `adım 0: g=0.8000, loss=16.0000` → `adım 5: g=2.9514, loss=1.7180` → `adım 10: g=3.6564, loss=0.1845` → `adım 29: g=3.9950, loss=0.0000`.
- **`lr = 1.5`:** `g` sırasıyla `12.00 → -12.00 → 36.00 → -60.00 → 132.00`, `loss` ise `16 → 64 → 256 → 1024 → 4096` şeklinde **katlanarak ıraksar**! (Bu tek boyutlu kuadratik fonksiyonda kararlılık sınırı $0 < \text{lr} < 1.0$'dır.)

### 4.4. Kritik Güvenlik Sonucu ve Bilgi Kesim Tarihi (`K12` Aktarımı)

> **Model ne öğrendiğini bilmez.** Sadece kaybı düşüren istatistiksel örüntüleri ağırlıklara kazır.

1. **Arka kapı (backdoor) riski:** Eğitim verisine sızan bir saldırgan nadir bir tetikleyici desenle kalıcı zararlı davranış gömebilir → [[G13-egitim-zamani-saldirilari|G13: Eğitim-Zamanı Saldırıları]].
2. **Ezberleme (memorization) riski:** Kaybı düşürmenin en kısa yolu bazen veriyi birebir ezberlemektir → **membership inference** ve **model inversion** riskleri (ayrıntı: [[L02-fine-tuning-peft-lora-ve-qlora|L02]] ve [[L03-hizalama-rlhf-dpo-grpo-ve-guvenli-egitim|L03]]).
3. **Donmuş ağırlıklar ve bilgi kesim tarihi:** Ön-eğitim bittiğinde ağırlıklar **dondurulur**. Model o tarihten sonraki olayları ve senin özel şirket verini *"erişimi olmadığı için"* değil, **ağırlıklarında kodlanmadığı için** bilmez. Bu sınırı aşmanın üç yolu (Prompt / RAG / Fine-tuning) [[L02-fine-tuning-peft-lora-ve-qlora|L02]]'de karşılaştırılmıştır.

---

## 5. Ölçekleme Yasaları (Scaling Laws) ve Hesaplama Matematiği

### 5.1. $C \approx 6ND$ Formülünün Türetilmesi

Bir yoğun (*dense*) Transformer modelinde $N$ parametre ve $D$ eğitim token'ı olsun. Tek bir token'ın her bir ağırlıkla etkileşimi yaklaşık bir çarpma ve bir toplama (**2 FLOPs**) gerektirir:

- **İleri geçiş (Forward Pass):** $C_{\text{fwd}} \approx 2 N D$
- **Geri yayılım (Backward Pass):** Aktivasyonlara göre gradyan ($2ND$) + ağırlıklara göre gradyan ($2ND$) $\Rightarrow C_{\text{bwd}} \approx 4 N D$
- **Toplam eğitim hesaplaması:**

$$C \approx C_{\text{fwd}} + C_{\text{bwd}} \approx 6 N D$$

*(Not: Çok uzun bağlam uzunluklarında self-attention'ın $O(L \cdot d \cdot S^2)$ terimi baskınlaşmaya başlar; ancak orta bağlamlarda $6ND$ mükemmel bir birinci dereceden mühendislik tahminidir. *Gradient checkpointing* açıldığında ileri aktivasyonlar yeniden hesaplandığı için katsayı $\approx 8ND$'ye yaklaşır.)*

### 5.2. Kaplan vs Chinchilla Compute-Optimal Yasası

Ön-eğitim kaybı, indirgenemez doğal dil entropisi $E$, parametre hatası ve veri hatasının toplamı olarak modellenir (Hoffmann et al., 2022 — **Chinchilla**):

$$L(N, D) = E + \frac{A}{N^\alpha} + \frac{B}{D^\beta}$$

Kaplan et al. (2020) sınırlı analizle hesaplama artışının çoğunun parametre sayısına ($N$) gitmesi gerektiğini öne sürmüştü (büyük ama *yetersiz eğitilmiş / undertrained* modeller). Chinchilla ise öğrenme oranı takvimini bütçeye uyarlayarak şunu gösterdi: **hesaplama bütçesi $C$ ikiye katlandığında hem $N$ hem $D$ yaklaşık eşit oranda ($\propto C^{0.5}$) büyütülmelidir.**

Pratik **Chinchilla kuralı (compute-optimal):**

$$D^* \approx 20 N \quad \Longrightarrow \quad C \approx 6 N (20 N) = 120 N^2$$

Örneğin $C = 10^{23}$ FLOPs sabit eğitim bütçesi için:

$$N^* = \sqrt{\frac{10^{23}}{120}} \approx 28{,}87\text{ milyar parametre}, \qquad D^* = 20 N^* \approx 577{,}4\text{ milyar token}$$

### 5.3. Modern Pratik: Inference-Optimal Overtraining

Chinchilla **yalnızca eğitim maliyetini** minimize eder; milyarlarca kullanıcı sorgusunun oluşturduğu **çıkarım (inference) maliyetini** hesaba katmaz! Üretimde küçük bir modeli **Chinchilla oranının çok üzerinde** ($100N$–$1800N+$ token!) eğitmek eğitimde daha pahalıdır ama dağıtım ömrü boyunca VRAM ve gecikme maliyetini dramatik biçimde düşürür.

**Doğrulanmış Sayısal Hesaplama Tablosu** *(Örnek küme varsayımı: 989 TFLOP/s BF16 tepe hızı ve %40 **MFU** [Model FLOPs Utilization] $\Rightarrow 395{,}6\text{ TFLOP/s}$ efektif hız; tekil GPU-gün cinsindendir — belirli bir ticari ürün benchmark'ı değildir)*:

| Senaryo | $N$ | $D$ | $D/N$ Oranı | $C \approx 6ND$ (FLOPs) | Efektif GPU-Gün (Örnek) |
| --- | :---: | :---: | :---: | :---: | :---: |
| Chinchilla 7B | $7\times 10^9$ | $140\text{B}$ | $20\times$ | $5{,}88\times 10^{21}$ | **172,0** |
| Overtrained 8B (15T) | $8\times 10^9$ | $15\text{T}$ | $1.875\times$ | $7{,}20\times 10^{23}$ | **21.065,0** |
| Chinchilla 70B | $70\times 10^9$ | $1{,}4\text{T}$ | $20\times$ | $5{,}88\times 10^{23}$ | **17.203,1** |
| Overtrained 70B (15T) | $70\times 10^9$ | $15\text{T}$ | $214\times$ | $6{,}30\times 10^{24}$ | **184.319,2** |
| Büyük Model 405B (15T) | $405\times 10^9$ | $15\text{T}$ | $37\times$ | $3{,}645\times 10^{25}$ | **1.066.418,1** |

> **Mühendislik Sezgisi:** 8B parametreli bir modeli 15T token ile aşırı eğitmek ($7{,}2\times 10^{23}$ FLOPs), Chinchilla-optimal 70B modelden ($5{,}88\times 10^{23}$ FLOPs) bile **daha fazla eğitim hesaplaması** harcar — ancak ortaya çıkan 8B model tek bir 24 GiB tüketici kartına sığar ve 70B'den kat kat hızlı çalışır!

*(Not: **Mixture-of-Experts (MoE)** mimarilerinde token başına yalnızca **aktif parametreler** $N_{\text{active}}$ devreye girdiği için $C \approx 6 N_{\text{active}} D$ kullanılır; bellek kapasitesi ise toplam $N_{\text{total}}$'e bağlıdır.)*

---

## 6. Sık Yapılan Mühendislik Hataları (Anti-Patterns)

1. **Yanlış tokenizer ile maliyet bütçeleme:** İngilizce token/sayfa katsayısını Türkçe veya kod dokümanlarına uygulamak veya Claude için `tiktoken` kullanmak bütçeyi ve bağlam sınırını patlatır.
2. **Tekilleştirme ve dekontaminasyonu atlamak:** Eval skorlarını şişirir, modelin eğitim verisinden PII veya lisanslı metin ezberlemesine yol açar.
3. **Sadece Chinchilla oranına bakmak:** Uzun ömürlü yüksek trafikli ürünlerde çıkarım maliyeti eğitimi hızla aşar; inference-optimal küçük modeller daha ekonomiktir.
4. **Öğrenme oranını kontrolsüz büyütmek / warmup koymamak:** Erken eğitimde gradyan patlaması ve loss spike (*ıraksama*) doğurur.

---

## 7. Alıştırmalar

**A1 — BPE Birleştirme (Kavramsal):** `{"ab": 4, "abc": 3, "bc": 5}` korpusunda `</w>` ekledikten sonra ilk **iki** BPE birleştirme kuralını ve frekanslarını bulun.

**A2 — Türkçe API Maliyet Etkisi (Sayısal):** Aynı anlamı taşıyan bir doküman İngilizce'de 10.000 token tutarken, kullanılan eski tokenizer Türkçe çeviriyi 1,8× daha fazla token'a bölüyor olsun. Aylık 50.000 istek gönderen bir sistemde bu fark toplam giriş maliyetini ve bağlam penceresi kullanımını nasıl etkiler?

**A3 — Chinchilla Bütçe Tasarımı (Sayısal):** Eğitim bütçeniz $C = 3\times 10^{22}$ FLOPs. Chinchilla-optimal ($D^* = 20N$) model boyutu $N^*$ ve veri miktarı $D^*$ nedir? $395{,}6\text{ TFLOP/s}$ efektif hızla tek GPU-gün karşılığı nedir?

**A4 — Overtraining Trade-Off (Mühendislik):** Neden 8B parametreli bir modeli $D=15\text{T}$ token ile eğitmek, aynı eğitim bütçesiyle Chinchilla-optimal 70B eğitmekten üretimde daha mantıklı olabilir? Hangi durumda 70B tercih edilir?

**A5 — Güvenlik ve Donmuş Ağırlık (`K12` Aktarımı):** Bir şirket içi sözleşme verisinin ön-eğitime veya fine-tuning'e dahil edilmesi neden "model sadece istatistik öğrenir" denilerek güvenli kabul edilemez? `lr = 1.5` deneyiyle gradyan inişi kararlılığını tek cümleyle özetleyin.

---

## 8. Eksiksiz Cevap Anahtarı

- **A1:** Başlangıç sözlüğü: `{('a','b','</w>'): 4, ('a','b','c','</w>'): 3, ('b','c','</w>'): 5}`.
  - 1. adım çift sayımları: `('a','b'): 4+3=7`, `('b','</w>'): 4`, `('b','c'): 3+5=8`, `('c','</w>'): 3+5=8`. Maksimum **8** ile `('b','c')` (veya eşitlik kuralına göre `('c','</w>')`) birleşir.
  - Eğer `('b','c')` seçilirse yeni sözlük: `{('a','b','</w>'): 4, ('a','bc','</w>'): 3, ('bc','</w>'): 5}`.
  - 2. adım çift sayımları: `('bc','</w>'): 3+5=8`, `('a','b'): 4`, `('b','</w>'): 4`, `('a','bc'): 3`. İkinci birleştirme `('bc','</w>')` (frekans **8**) olur.
- **A2:** Giriş token sayısı `10.000 × 1,8 = 18.000 token/istek` olur. Aylık toplam giriş `500M` yerine **`900M` token** (+%80 maliyet!) olur. Ayrıca 200K bağlam penceresi olan bir modelde İngilizce 20 belge sığarken Türkçe yalnızca `200.000 / 18.000 ≈ 11` belge sığar ve *prefill* gecikmesi (TTFT) uzar.
- **A3:** $120 N^2 = 3 \times 10^{22} \Rightarrow N^2 = 2{,}5 \times 10^{20} \Rightarrow N^* \approx 15{,}81\text{B}$ parametre. $D^* = 20 N^* \approx 316{,}2\text{B}$ token. Doğrulama: $6 \times 15{,}81\text{B} \times 316{,}2\text{B} \approx 3{,}00 \times 10^{22}$ FLOPs. Efektif GPU-gün: $3\times 10^{22} / (395{,}6\times 10^{12} \times 86400) \approx 877{,}7\text{ GPU-gün}$.
- **A4:** 8B modelin VRAM ayak izi ve decode bellek bant genişliği ihtiyacı ~8,7× daha küçüktür; yüksek sorgu hacminde (ör. günlük milyonlarca istek) çıkarım tasarrufu eğitimdeki ek maliyeti hızla amorti eder. Buna karşın **bilgi kapasitesi yoğun görevler, çok düşük sorgu hacmi veya öğretmen (teacher) model damıtma** için daha büyük model (70B) tercih edilir.
- **A5:** Loss'u düşürmenin bir yolu nadir/tekrarlı örnekleri birebir ezberlemektir; bu da **model inversion**, **membership inference** ve PII sızıntısı (OWASP **LLM02**) riski doğurur. Ayrıca zehirli örnekler görünmez arka kapı bırakabilir (**LLM04**). `lr = 1.5` deneyinde adım boyu optimumu aşıp her adımda $|g-4|$ değerini 2 katına çıkarır (`|1 - 2·1.5| = 2`); loss kuadratik olarak 4'er kat patlar (*overshoot* / ıraksama).

---

**İleri Okuma ve Devam:** [[L02-fine-tuning-peft-lora-ve-qlora|L02: Fine-Tuning, PEFT, LoRA ve QLoRA]] · [[L05-inference-optimizasyonu-quantization-ve-yerel-llm|L05: Inference Optimizasyonu ve Quantization]]

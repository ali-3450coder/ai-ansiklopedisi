---
id: "M01"
baslik: "Yapay Zekâ İçin Matematik ve İstatistik"
aliases:
  - "Mathematics for AI"
  - "Linear Algebra, Calculus, Probability and Optimization for ML"
katman: "KLASIK_AI"
seviye: 1
tur: "modul"
durum: "aktif"
kritiklik: "cekirdek"
onkosul: []
cerceve: "genel"
kaynak:
  - "Goodfellow, Bengio & Courville, Deep Learning (2016), Bölüm 2–5"
  - "Deisenroth, Faisal & Ong, Mathematics for Machine Learning (2020)"
son_dogrulama: "2026-12-22"
tags:
  - "ai/KLASIK_AI"
  - "ai/matematik"
---

# Yapay Zekâ İçin Matematik ve İstatistik

**→ Sonraki:** [[M02-arama-algoritmalari-ve-oyun-agaclari|M02 Arama Algoritmaları]] · [[M04-klasik-makine-ogrenmesi-gozetimli|M04 Gözetimli Öğrenme]] · [[D01-yapay-sinir-aglari-ve-geri-yayilim|D01 Yapay Sinir Ağları]] · [[D05-transformer-ve-attention-mimarisi|D05 Transformer ve Attention]]

---

## 1. Sezgi ve Büyük Resim

Yazılım mühendisliğinde deterministik kod `if/else` dallarıyla yazılır; yapay zekâda ise kurallar veriden **geometrik ve olasılıksal bir optimizasyon problemi** olarak çıkarılır. Modern derin öğrenme sistemlerinin neredeyse tamamı dört matematiksel sütun üzerinde yükselir:

```mermaid
flowchart LR
    LA["Lineer Cebir\n(Veri ve agirlik temsili)"] --> OPT["Optimizasyon ve Kalkulus\n(Hatayi kucultme)"]
    PR["Olasilik ve Bilgi Teorisi\n(Belirsizlik ve kayip)"] --> OPT
    OPT --> GEN["Istatistiksel Genelleme\n(Gorulmemis veride basari)"]
    GEN --> DL["Sinir Aglari ve LLM\n(D01 - D06)"]
```

| Sütun | Mühendislik Sorusu | LLM / ML Karşılığı |
| --- | --- | --- |
| **Lineer Cebir** | Bilgiyi bellekte ve GPU'da nasıl temsil edip paralel çarparız? | Token embedding matrisleri, $Q K^\top$, ağırlık katmanları |
| **Kalkülüs** | 100 milyar sayıyı hangi yöne ne kadar kaydırmalıyız? | Gradyan inişi, zincir kuralı, geri yayılım (backpropagation) |
| **Olasılık ve Bilgi Teorisi** | Belirsizliği nasıl ölçer ve "ne kadar yanıldık" sayısını üretiriz? | Softmax olasılıkları, Bayes kuralı, Cross-Entropy, KL divergence |
| **İstatistik ve Düzenlileştirme** | Model ezberlemek yerine nasıl geneller? | Bias-variance dengesi, L1/L2, dropout, LayerNorm/RMSNorm |

---

## 2. Lineer Cebir: Verinin Geometrisi

### 2.1 Vektörler, Matrisler ve İç Çarpım (Dot Product)

Bir **vektör** $\mathbf{x} \in \mathbb{R}^d$, $d$ boyutlu uzayda bir noktayı veya yönü temsil eder. Bir yazılım sisteminde tek bir kullanıcının özellikleri ya da bir token'ın embedding'i vektördür. Bir **matris** $\mathbf{W} \in \mathbb{R}^{m \times n}$ ise bir uzaydan diğerine yapılan **doğrusal dönüşümdür**: döndürme, ölçekleme, kesme (shear) veya projeksiyon.

İki vektörün **iç çarpımı (dot product)**, yönlerinin ne kadar hizalandığını ölçer:

$$\mathbf{a} \cdot \mathbf{b} = \mathbf{a}^\top \mathbf{b} = \sum_{i=1}^{n} a_i b_i = \|\mathbf{a}\|_2 \|\mathbf{b}\|_2 \cos\theta$$

Buradan **kosinüs benzerliği (cosine similarity)** elde edilir:

$$\cos(\mathbf{a}, \mathbf{b}) = \frac{\mathbf{a}^\top \mathbf{b}}{\|\mathbf{a}\|_2 \|\mathbf{b}\|_2} \in [-1, 1]$$

> **Mühendislik Sezgisi (Kosinüs vs Öklid Mesafesi):** Öklid mesafesi $\|\mathbf{a}-\mathbf{b}\|_2$ vektörlerin hem yönüne hem **uzunluğuna (büyüklüğüne)** duyarlıdır. Kısa bir özet ile aynı konudaki uzun bir makalenin terim sayım vektörleri farklı uzunlukta ama aynı yönde olabilir. Kosinüs benzerliği yalnızca **yöne** baktığı için metin ve RAG aramalarında uzun/kısa belgeleri adil kıyaslar. *(Kaynak not: `R01 §1.3` "kral − erkek + kadın ≈ kraliçe" ve "Paris − Fransa ≈ Tokyo − Japonya" analojisi bu vektör geometrisine dayanır.)*

### 2.2 Normlar ve Matris Çarpımı Maliyeti

- **$L_1$ (Manhattan) normu:** $\|\mathbf{x}\|_1 = \sum_i |x_i|$ — seyrek (sparse) çözümleri teşvik eder.
- **$L_2$ (Öklid) normu:** $\|\mathbf{x}\|_2 = \sqrt{\sum_i x_i^2}$ — büyük değerleri karesel cezalandırır.
- **$L_\infty$ (Maksimum) normu:** $\|\mathbf{x}\|_\infty = \max_i |x_i|$ — en kötü tekil sapmayı ölçer (adversarial perturbation sınırlarında sık kullanılır).
- **Frobenius normu:** $\|\mathbf{A}\|_F = \sqrt{\sum_{i,j} A_{ij}^2}$ — matrisler için $L_2$ karşılığı.

İki matrisin çarpımı $\mathbf{A} \in \mathbb{R}^{m \times k}$ ve $\mathbf{B} \in \mathbb{R}^{k \times n}$ yaklaşık $2mkn$ kayan noktalı işlem (FLOP) gerektirir. GPU'lar (Tensor Core'lar) bu işlemi küçük alt-matrislere bölerek yüksek aritmetik yoğunlukla yürütür; bu nedenle Python `for` döngüleri yerine vektörleştirilmiş `A @ B` kullanmak katlarca hızlıdır.

### 2.3 Özdeğerler, Özvektörler ve SVD

Bir kare matris $\mathbf{A} \in \mathbb{R}^{n \times n}$ için $\mathbf{A}\mathbf{v} = \lambda \mathbf{v}$ ($\mathbf{v} \neq \mathbf{0}$) eşitliğini sağlayan $\mathbf{v}$ vektörüne **özvektör (eigenvector)**, $\lambda$ skalerine **özdeğer (eigenvalue)** denir. Dönüşüm bu eksende yalnızca uzatma/kısaltma yapar, yön değiştirmez. Simetrik pozitif yarı-tanımlı kovaryans matrisleri $\mathbf{\Sigma} = \frac{1}{N}\mathbf{X}^\top \mathbf{X}$ her zaman reel ve negatif olmayan özdeğerlere, ayrıca birbirine dik özvektörlere sahiptir; [[M05-gozetimsiz-ogrenme-ve-pekistirmeli-temeller|M05 PCA]] tam olarak buna dayanır.

Kare olmayan herhangi bir matris $\mathbf{A} \in \mathbb{R}^{m \times n}$ için genelleştirilmiş ayrışım **Tekil Değer Ayrışımıdır (SVD — Singular Value Decomposition)**:

$$\mathbf{A} = \mathbf{U} \mathbf{\Sigma} \mathbf{V}^\top$$

- $\mathbf{U} \in \mathbb{R}^{m \times m}$: sol tekil vektörler (ortogonal),
- $\mathbf{\Sigma} \in \mathbb{R}^{m \times n}$: köşegeninde azalan sırada tekil değerler $\sigma_1 \ge \sigma_2 \ge \dots \ge 0$,
- $\mathbf{V} \in \mathbb{R}^{n \times n}$: sağ tekil vektörler (ortogonal).

**Mühendislik karşılığı:** En büyük $r$ tekil değeri tutarak elde edilen $\mathbf{A}_r = \sum_{i=1}^r \sigma_i \mathbf{u}_i \mathbf{v}_i^\top$, Eckart–Young teoremine göre Frobenius normu altında **en iyi $r$-ranklı yaklaşıklığıdır**. Görüntü sıkıştırma, öneri sistemleri (matris çarpanlara ayırma) ve LLM'lerdeki **LoRA** (düşük ranklı adaptasyon: $\Delta \mathbf{W} = \mathbf{B}\mathbf{A}$) doğrudan düşük-rank yapısını kullanır.

---

## 3. Kalkülüs: Gradyan, Zincir Kuralı ve Otomatik Türev

### 3.1 Kısmi Türev, Gradyan ve Jacobian

Skaler kayıp fonksiyonu $L(\boldsymbol{\theta})$'nın her parametreye göre değişim hızını tutan vektör **gradyandır**:

$$\nabla_{\boldsymbol{\theta}} L = \left[\frac{\partial L}{\partial \theta_1}, \frac{\partial L}{\partial \theta_2}, \dots, \frac{\partial L}{\partial \theta_p}\right]^\top$$

Gradyan, $L$'nin **en hızlı arttığı** yönü gösterir; dolayısıyla kaybı azaltmak için $-\nabla_{\boldsymbol{\theta}} L$ yönünde küçük bir adım atılır.

- **Jacobian ($\mathbf{J}$):** Vektör çıktılı $\mathbf{f}: \mathbb{R}^n \to \mathbb{R}^m$ için $J_{ij} = \frac{\partial f_i}{\partial x_j}$ matrisidir ($m \times n$).
- **Hessian ($\mathbf{H}$):** İkinci dereceden türev matrisi $H_{ij} = \frac{\partial^2 L}{\partial \theta_i \partial \theta_j}$. Eğriliği (curvature) tarif eder; yüksek boyutlu sinir ağlarında tam Hessian depolamak $O(p^2)$ bellek gerektirdiğinden pratikte birinci dereceden (AdamW) veya yaklaşık yöntemler tercih edilir.

### 3.2 Zincir Kuralı ve Otomatik Türev (Autograd)

Bileşik fonksiyon $y = f(g(x))$ için:

$$\frac{dy}{dx} = \frac{dy}{dg} \cdot \frac{dg}{dx}$$

Yazılım mühendisliğinde türev almanın üç yolu vardır:

| Yöntem | Nasıl Çalışır | Dezavantaj / Kullanım |
| --- | --- | --- |
| **Sembolik** | İfadeyi cebirsel kurallarla çözer | İfade patlaması (expression swell) |
| **Sayısal (Sonlu Farklar)** | $\frac{f(x+h) - f(x-h)}{2h}$ | $p$ parametre için $2p$ ileri geçiş; kayan nokta hatası. **Yalnızca gradient check** testinde kullanılır! |
| **Otomatik Türev (Autograd — Reverse Mode)** | Hesaplama grafı (DAG) üzerinden zincir kuralını geriye yürütür | PyTorch/JAX standardı. Tek ileri + tek geri geçişte **tüm $p$ gradyanı** $O(1)$ çarpanıyla verir |

> **Önemli Ayrım:** Sayısal türev üretimde eğitim için kullanılamaz (1 milyar parametre = 2 milyar ileri geçiş), ama kendi yazdığınız geri yayılım kodunun doğru olduğunu kanıtlayan **birim test** olarak altın değerindedir.

---

## 4. Olasılık, Bayes Teoremi ve Bilgi Teorisi

### 4.1 Temel Dağılımlar ve Koşullu Olasılık

- **Bernoulli($p$):** İkili olay (yazı-tura, spam/değil). $P(X=1)=p$, $E[X]=p$, $\text{Var}(X)=p(1-p)$.
- **Kategorik($\mathbf{p}$):** $K$ sınıftan biri (LLM'de bir sonraki token dağılımı). $\sum_{k=1}^K p_k = 1$.
- **Normal / Gauss $\mathcal{N}(\mu, \sigma^2)$:** $p(x) = \frac{1}{\sqrt{2\pi\sigma^2}}\exp\left(-\frac{(x-\mu)^2}{2\sigma^2}\right)$. Ağırlık başlatma ve difüzyon gürültüsünün temelidir.
- **Koşullu olasılık ve zincir kuralı:** LLM'ler bir cümlenin olasılığını koşullu olasılık çarpımı olarak modeller:

$$P(w_1, w_2, \dots, w_T) = \prod_{t=1}^{T} P(w_t \mid w_1, \dots, w_{t-1})$$

Sayısal taşmayı (underflow) önlemek için çarpım yerine **log-olasılıkların toplamı** kullanılır: $\log P = \sum_t \log P(w_t \mid w_{<t})$.

### 4.2 Bayes Teoremi

$$P(H \mid E) = \frac{P(E \mid H) \, P(H)}{P(E)}$$

- $P(H)$: **Öncül (prior)** — kanıt öncesi inanç.
- $P(E \mid H)$: **Olabilirlik (likelihood)** — hipotez doğruysa kanıtı görme olasılığı.
- $P(E)$: **Kanıt (evidence)** — normalizasyon sabiti.
- $P(H \mid E)$: **Sonsal (posterior)** — güncellenmiş inanç.

**Klasik Yazılım/Tıp Tuzağı (Baz Oran İhmal Hatası):** Bir güvenlik alarmının duyarlılığı %99, yanlış alarm oranı %1 olsun. Gerçek saldırı oranı (prior) yalnızca binde 1 (%0.1) ise alarm çaldığında bunun gerçek saldırı olma olasılığı %99 değildir; Bayes'e göre yaklaşık **%9** çıkar! (Aşağıdaki Python kodu bunu doğrular.)

### 4.3 Entropi, Cross-Entropy ve KL Divergence

- **Shannon Entropisi:** Bir dağılımın ortalama belirsizliğini (sürpriz miktarını) ölçer (doğal log ile **nat**, $\log_2$ ile **bit**):
  $$H(P) = -\sum_{x} P(x) \log P(x)$$
- **Çapraz Entropi (Cross-Entropy):** Gerçek dağılım $P$ iken modelin tahmin ettiği $Q$ dağılımıyla kodlama maliyeti:
  $$H(P, Q) = -\sum_{x} P(x) \log Q(x)$$
  Tek-sıcak (one-hot) doğru etiket $y$ için bu ifade $-\log Q(y)$'ye indirgenir — yani LLM eğitim kaybı (next-token prediction loss) ve sınıflandırma kaybının ta kendisidir. **Perplexity** ise $\text{PPL} = \exp\left(\frac{1}{T}\sum_t -\log P(w_t \mid w_{<t})\right)$ şeklindedir.
- **Kullback–Leibler (KL) Divergence:** $Q$'nun $P$'den ne kadar saptığını ölçer (her zaman $\ge 0$, ancak **simetrik değildir**: $D_{\text{KL}}(P \| Q) \neq D_{\text{KL}}(Q \| P)$):
  $$D_{\text{KL}}(P \| Q) = \sum_{x} P(x) \log \frac{P(x)}{Q(x)} = H(P, Q) - H(P)$$
  $H(P)$ sabit olduğundan $H(P, Q)$'yu minimize etmek ile $D_{\text{KL}}(P \| Q)$'yu minimize etmek aynıdır. RLHF/DPO gibi hizalama yöntemleri ise modelin referans politikadan çok uzaklaşmaması için KL cezasını kullanır.

---

## 5. Genelleme, Düzenlileştirme, Optimizasyon ve Normalizasyon

### 5.1 Bias–Variance Dengesi ve Overfitting

Bir regresyon tahmincisinin beklenen karesel hatası üç bileşene ayrılır:

$$\mathbb{E}\left[(y - \hat{f}(x))^2\right] = \underbrace{\left(\mathbb{E}[\hat{f}(x)] - f(x)\right)^2}_{\text{Bias}^2 \text{ (eksik öğrenme)}} + \underbrace{\text{Var}(\hat{f}(x))}_{\text{Variance (aşırı öğrenme)}} + \underbrace{\sigma^2}_{\text{Giderilemez gürültü}}$$

- **Yüksek Bias (Underfitting):** Model veriyi yakalayamayacak kadar basittir; hem eğitim hem doğrulama hatası yüksektir.
- **Yüksek Variance (Overfitting):** Model eğitim verisindeki gürültüyü ezberler; eğitim hatası çok düşük, doğrulama hatası yüksektir.

### 5.2 L1, L2 Regularization ve Dropout

| Teknik | Mekanik | Etkisi |
| --- | --- | --- |
| **L1 (Lasso)** | $L_{\text{toplam}} = L + \lambda \sum_i \|w_i\|$ | Sabit itme gücü ($-\lambda\,\text{sign}(w)$); küçük ağırlıkları tam **sıfırlar** (özellik seçimi / seyreltiklik) |
| **L2 (Ridge / Weight Decay)** | $L_{\text{toplam}} = L + \frac{\lambda}{2} \sum_i w_i^2$ | Ağırlıkla orantılı büzülme ($-\lambda w$); büyük ağırlıkları bastırır |
| **Dropout** | Eğitimde her nöron çıktısını $p$ olasılıkla sıfırla, kalanları $1/(1-p)$ ile ölçekle (inverted dropout) | Tek bir nöron kombinasyonuna aşırı bağımlılığı (co-adaptation) kırar; **çıkarımda kapalıdır** |

### 5.3 SGD, Momentum ve AdamW

1. **SGD (Stochastic Gradient Descent):** $\theta_{t+1} = \theta_t - \eta g_t$. Dar vadilerde (yüksek condition number) zikzak çizer.
2. **Momentum:** $v_{t+1} = \beta v_t + g_t$, $\theta_{t+1} = \theta_t - \eta v_{t+1}$. Geçmiş gradyanların üstel hareketli ortalamasıyla salınımı söndürür.
3. **AdamW (Decoupled Weight Decay):** Gradyanın 1. ve 2. momentini takip edip **ağırlık çürümesini (weight decay) adaptif bölmenin dışında** uygular:
   $$m_t = \beta_1 m_{t-1} + (1 - \beta_1) g_t, \quad v_t = \beta_2 v_{t-1} + (1 - \beta_2) g_t^2$$
   $$\hat{m}_t = \frac{m_t}{1 - \beta_1^t}, \quad \hat{v}_t = \frac{v_t}{1 - \beta_2^t}$$
   $$\theta_t = (1 - \eta \lambda)\theta_{t-1} - \eta \frac{\hat{m}_t}{\sqrt{\hat{v}_t} + \varepsilon}$$
   *(Neden klasik Adam + L2 değil? Çünkü L2 gradyanı $\sqrt{\hat{v}_t}$'ye bölündüğünde büyük gradyanlı ağırlıklar daha zayıf cezalandırılır. AdamW bu bağımlılığı koparır; modern LLM eğitiminin fiilî standardıdır.)*

### 5.4 LayerNorm ve RMSNorm

Derin ağlarda katman çıktılarının dağılımı kaydığında optimizasyon zorlaşır.

- **LayerNorm (Ba et al., 2016):** Bir örneğin (token vektörünün) özellik ekseni boyunca ortalamasını çıkarıp standart sapmasına böler:
  $$\text{LN}(\mathbf{x}) = \gamma \odot \frac{\mathbf{x} - \mu}{\sqrt{\sigma^2 + \varepsilon}} + \beta$$
  BatchNorm'dan farkı, **batch boyutundan bağımsız** olmasıdır; değişken uzunluklu dizilerde ve küçük batch'li LLM çıkarımında vazgeçilmezdir.
- **RMSNorm (Zhang & Sennrich, 2019):** Ortalama çıkarmayı (re-centering) atlayarak yalnızca karekök-ortalama-kare (RMS) ile ölçekler:
  $$\text{RMSNorm}(\mathbf{x}) = \gamma \odot \frac{\mathbf{x}}{\sqrt{\frac{1}{d}\sum_{i=1}^{d} x_i^2 + \varepsilon}}$$
  Modern LLM ailelerinin büyük çoğunluğunda daha az hesaplama/bellek trafiği gerektirdiği için LayerNorm'un yerini almıştır.

---

## 6. Çalışan Python / NumPy Laboratuvarı

Aşağıdaki betik yalnızca Python standart kütüphanesi ve NumPy kullanır; çalıştırıldığında çıktı değerleri doğrudan doğrulanmıştır.

```python
import numpy as np

# 1. Lineer Cebir: Kosinus benzerligi ve SVD dusuk-rank yaklasikligi
def kosinus(a: np.ndarray, b: np.ndarray) -> float:
    return float(np.dot(a, b) / (np.linalg.norm(a) * np.linalg.norm(b)))

emb = {
    "kral":    np.array([0.9, 0.7, 0.1]),
    "kralice": np.array([0.9, 0.1, 0.8]),
    "erkek":   np.array([0.8, 0.9, 0.0]),
    "kadin":   np.array([0.8, 0.2, 0.9]),
}
tahmin = emb["kral"] - emb["erkek"] + emb["kadin"]
print(f"kral - erkek + kadin vs kralice kosinus: {kosinus(tahmin, emb['kralice']):.4f}")

rng = np.random.default_rng(42)
# Rank-2 yapi + kucuk gurultu iceren 6x5 matris
A = rng.normal(size=(6, 2)) @ rng.normal(size=(2, 5)) + 0.02 * rng.normal(size=(6, 5))
U, S, Vt = np.linalg.svd(A, full_matrices=False)
A_r2 = (U[:, :2] * S[:2]) @ Vt[:2, :]
bagil_hata = np.linalg.norm(A - A_r2, ord="fro") / np.linalg.norm(A, ord="fro")
print("SVD tekil degerler:", np.round(S, 3))
print(f"Rank-2 Frobenius bagil hata: {bagil_hata:.4f}")

# 2. Gradyan Inisi vs Iraksama (R01 §1.2) + Sayisal Gradient Check
def gradyan_inisi(lr: float, adim_sayisi: int = 20) -> tuple[float, float]:
    g = 0.0
    for _ in range(adim_sayisi):
        grad = 2.0 * (g - 4.0)
        g = g - lr * grad
    return g, (g - 4.0) ** 2

g_iyi, loss_iyi = gradyan_inisi(lr=0.1, adim_sayisi=30)
g_kotu, loss_kotu = gradyan_inisi(lr=1.5, adim_sayisi=5)
print(f"lr=0.1 (30 adim): g={g_iyi:.4f}, loss={loss_iyi:.6f}")
print(f"lr=1.5 (5 adim overshoot!): g={g_kotu:.1f}, loss={loss_kotu:.1f}")

# Sayisal turev (sonlu farklar) ile analitik gradyan dogrulama
def f_ornek(w: np.ndarray) -> float:
    return float(np.sum(w ** 3 - 2.0 * w))

w_test = np.array([1.5, -0.5, 2.0])
grad_analitik = 3.0 * w_test ** 2 - 2.0
eps = 1e-6
grad_sayisal = np.zeros_like(w_test)
for i in range(len(w_test)):
    dw = np.zeros_like(w_test)
    dw[i] = eps
    grad_sayisal[i] = (f_ornek(w_test + dw) - f_ornek(w_test - dw)) / (2.0 * eps)
print(f"Gradient check max fark: {np.max(np.abs(grad_analitik - grad_sayisal)):.2e}")

# 3. Bayes Teoremi: Baz oran tuzagi
prior_saldiri = 0.001
duyarlilik = 0.99          # P(alarm | saldiri)
yanlis_alarm = 0.01        # P(alarm | normal)
p_alarm = duyarlilik * prior_saldiri + yanlis_alarm * (1.0 - prior_saldiri)
posterior = (duyarlilik * prior_saldiri) / p_alarm
print(f"Alarm caldiginda gercek saldiri olasiligi: %{posterior * 100:.2f}")

# 4. Entropi, Cross-Entropy ve KL Divergence
def kl_ve_ce(p: np.ndarray, q: np.ndarray) -> tuple[float, float, float]:
    p_s = np.clip(p, 1e-12, 1.0)
    q_s = np.clip(q, 1e-12, 1.0)
    h_p = -float(np.sum(p * np.log(p_s)))
    ce = -float(np.sum(p * np.log(q_s)))
    kl = float(np.sum(p * np.log(p_s / q_s)))
    return h_p, ce, kl

P = np.array([0.7, 0.2, 0.1])
Q = np.array([0.5, 0.3, 0.2])
h_p, ce_pq, kl_pq = kl_ve_ce(P, Q)
_, _, kl_qp = kl_ve_ce(Q, P)
print(f"H(P)={h_p:.4f}, H(P,Q)={ce_pq:.4f}, KL(P||Q)={kl_pq:.4f}, KL(Q||P)={kl_qp:.4f}")

# 5. AdamW vs SGD + LayerNorm vs RMSNorm
def rosenbrock_benzeri_grad(x: np.ndarray) -> np.ndarray:
    # f(x) = 0.5 * (100 * x0^2 + x1^2) -> cok farkli egrilikler
    return np.array([100.0 * x[0], 1.0 * x[1]])

x_sgd = np.array([1.0, 1.0])
x_adamw = np.array([1.0, 1.0])
m = np.zeros(2)
v = np.zeros(2)
lr_s, lr_a, wd = 0.015, 0.15, 0.01
b1, b2, eps_a = 0.9, 0.999, 1e-8

for t in range(1, 51):
    x_sgd = x_sgd - lr_s * rosenbrock_benzeri_grad(x_sgd)
    g = rosenbrock_benzeri_grad(x_adamw)
    m = b1 * m + (1.0 - b1) * g
    v = b2 * v + (1.0 - b2) * (g ** 2)
    m_hat = m / (1.0 - b1 ** t)
    v_hat = v / (1.0 - b2 ** t)
    x_adamw = (1.0 - lr_a * wd) * x_adamw - lr_a * m_hat / (np.sqrt(v_hat) + eps_a)

print("50 adim sonra SGD   :", np.round(x_sgd, 4))
print("50 adim sonra AdamW :", np.round(x_adamw, 4))

def layernorm(x: np.ndarray, eps: float = 1e-5) -> np.ndarray:
    mu = np.mean(x, axis=-1, keepdims=True)
    var = np.var(x, axis=-1, keepdims=True)
    return (x - mu) / np.sqrt(var + eps)

def rmsnorm(x: np.ndarray, eps: float = 1e-5) -> np.ndarray:
    rms = np.sqrt(np.mean(x ** 2, axis=-1, keepdims=True) + eps)
    return x / rms

vec = np.array([2.0, 4.0, 6.0, 8.0])
ln_v = layernorm(vec)
rms_v = rmsnorm(vec)
print(f"LayerNorm: ort={ln_v.mean():.2e}, std={ln_v.std():.4f}, cikti={np.round(ln_v, 3)}")
print(f"RMSNorm  : rms={np.sqrt(np.mean(rms_v**2)):.4f}, cikti={np.round(rms_v, 3)}")
```

**Doğrulanmış Çıktı:**
```text
kral - erkek + kadin vs kralice kosinus: 0.9904
SVD tekil degerler: [5.218 1.547 0.048 0.032 0.012]
Rank-2 Frobenius bagil hata: 0.0108
lr=0.1 (30 adim): g=3.9950, loss=0.000025
lr=1.5 (5 adim overshoot!): g=132.0, loss=16384.0
Gradient check max fark: 5.10e-10
Alarm caldiginda gercek saldiri olasiligi: %9.02
H(P)=0.8018, H(P,Q)=0.8869, KL(P||Q)=0.0851, KL(Q||P)=0.0920
50 adim sonra SGD   : [0.     0.4697]
50 adim sonra AdamW : [-0.0163 -0.0163]
LayerNorm: ort=0.00e+00, std=1.0000, cikti=[-1.342 -0.447  0.447  1.342]
RMSNorm  : rms=1.0000, cikti=[0.365 0.73  1.095 1.461]
```

> **Çıktı Notu:** `SGD` yüksek eğrilikli eksende (`x0`) hemen sıfıra inse de düz eksende (`x1`) 0.47'de takılı kalmıştır (büyütülen `lr`, `x0`'da patlamaya yol açar). `AdamW` ise her ekseni kendi gradyan geçmişiyle ölçeklediği için iki eksende de minimuma çok yaklaşmıştır.

---

## 7. Mühendislik Ödünleşimleri ve Anti-Desenler

| Anti-Desen | Neden Tehlikeli? | Doğru Yaklaşım |
| --- | --- | --- |
| Naive `np.exp(x)` ile Softmax | Büyük `x` değerlerinde `inf`/`nan` taşması | Her zaman `np.exp(x - np.max(x, axis=-1, keepdims=True))` (log-sum-exp hilesi) |
| Kayan nokta eşitliği `a == b` | `0.1 + 0.2 != 0.3`; GPU'da indirgeme sırası deterministik değil | `np.allclose(a, b, rtol=1e-5, atol=1e-6)` |
| Veri bölmeden önce normalize etmek | Test verisinin ortalama/varyansı eğitime sızar (**data leakage**) | `mu/sigma`'yı yalnızca eğitim setinde hesapla, doğrulama/testte uygula |
| Eğitimde L2 + Adam'ı birleştirmek | Adaptif adım boyu L2 cezasını bozar | Decoupled weight decay (**AdamW**) kullan |
| Eğitim/doğrulama ayrımında baz oranı yok saymak | %99.9 dengesiz veride "her şeye normal de" %99.9 doğruluk verir | Confusion matrix, Precision-Recall, PR-AUC (bkz. [[M04-klasik-makine-ogrenmesi-gozetimli\|M04]]) |
| Büyük öğrenme oranını warmup olmadan vermek | Adam'ın ilk adımlarında $v_t$ gürültülüdür; loss patlar | Linear warmup + cosine decay takvimi |

---

## 8. Alıştırmalar ve Cevap Anahtarı

**Soru 1 (`R01 §1.2` bağlantılı):** Yukarıdaki `gradyan_inisi` fonksiyonunda `f(g) = (g - 4)^2` için `lr = 1.0` seçilirse ne olur? Matematiksel olarak açıklayın.

**Soru 2:** İki doküman vektörü $\mathbf{a} = [1, 2, 0]$ ve $\mathbf{b} = [10, 20, 0]$ olsun. Kosinüs benzerliği ve Öklid mesafesi kaçtır? RAG aramasında hangisi tercih edilir ve neden?

**Soru 3:** Bir veri setinde $P = [0.5, 0.5]$ ve model $Q = [0.9, 0.1]$ ise $H(P)$, $H(P,Q)$ ve $D_{\text{KL}}(P \| Q)$'yu hesaplayın (doğal logaritma).

**Soru 4:** Baz oranı %2 olan bir arıza tespit sisteminde duyarlılık %95 ve yanlış pozitif oranı %5 ise alarm çaldığında gerçek arıza olma olasılığı nedir?

**Soru 5:** `LayerNorm` ile `RMSNorm` arasındaki temel fark nedir? $d = 4096$ boyutunda RMSNorm neden daha hızlıdır?

### Cevap Anahtarı

1. **Cevap 1:** Güncelleme kuralı $g_{t+1} = g_t - \eta \cdot 2(g_t - 4)$ şeklindedir. $\eta = 1.0$ için $g_{t+1} - 4 = (1 - 2)(g_t - 4) = -(g_t - 4)$ olur. Yani $g=0$'dan başlarsa değer sonsuza dek $0 \leftrightarrow 8$ arasında salınır, **hiç yakınsamaz**. Yakınsama koşulu $|1 - 2\eta| < 1 \iff 0 < \eta < 1$'dir. ($\eta = 1.5$'te ise $1-2\eta = -2$ olduğundan hata her adımda büyür ve ıraksar.)
2. **Cevap 2:** $\mathbf{b} = 10\mathbf{a}$ olduğundan açı $0^\circ$'dır → **kosinüs benzerliği $= 1.0$**. Öklid mesafesi ise $\sqrt{9^2 + 18^2} = \sqrt{405} \approx 20.12$'dir. RAG aramasında **kosinüs benzerliği** (veya L2-normalize vektörlerde iç çarpım) tercih edilir; çünkü aynı konudaki uzun ve kısa belgelerin yalnızca yönüne (anlamına) bakar.
3. **Cevap 3:** $H(P) = -\ln(0.5) = \ln 2 \approx 0.6931$ nat. $H(P,Q) = -0.5(\ln 0.9 + \ln 0.1) = -0.5\ln(0.09) \approx 1.2040$ nat. $D_{\text{KL}}(P \| Q) = 1.2040 - 0.6931 = 0.5108$ nat.
4. **Cevap 4:** $P(\text{alarm}) = 0.95 \times 0.02 + 0.05 \times 0.98 = 0.019 + 0.049 = 0.068$. $P(\text{arıza} \mid \text{alarm}) = \frac{0.019}{0.068} \approx \mathbf{0.279}$ (**%27.9**). Yani her 4 alarmın neredeyse 3'ü yanlış alarmdır.
5. **Cevap 5:** `LayerNorm` hem ortalama çıkarıp (mean-centering) hem standart sapmaya bölerken, `RMSNorm` ortalama çıkarmayı atlar ve yalnızca karekök-ortalama-kare ($\sqrt{\frac{1}{d}\sum x_i^2 + \varepsilon}$) ile ölçekler. Ayrıca genellikle öğrenilen $\beta$ (bias) parametresi içermez. $d=4096$'da tek bir indirgeme (sum of squares) yaptığı ve bellek okuma/yazma trafiği daha düşük olduğu için bellek-bant-genişliği kısıtlı GPU'larda belirgin hızlanma sağlar.

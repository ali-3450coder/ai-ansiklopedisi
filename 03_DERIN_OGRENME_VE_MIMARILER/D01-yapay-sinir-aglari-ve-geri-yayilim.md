---
id: "D01"
baslik: "Yapay Sinir Ağları ve Geri Yayılım"
aliases:
  - "Neural Networks and Backpropagation"
  - "Perceptron, MLP, ReLU, GELU, SwiGLU, Sigmoid"
katman: "DL"
seviye: 2
tur: "modul"
durum: "aktif"
kritiklik: "cekirdek"
onkosul:
  - "M01-yapay-zeka-icin-matematik-ve-istatistik"
  - "M04-klasik-makine-ogrenmesi-gozetimli"
cerceve: "genel"
kaynak:
  - "Rumelhart, Hinton & Williams, Learning representations by back-propagating errors (1986)"
son_dogrulama: "2026-12-22"
tags:
  - "ai/DL"
  - "ai/sinir-aglari"
---

# Yapay Sinir Ağları ve Geri Yayılım

**← Önceki:** [[M01-yapay-zeka-icin-matematik-ve-istatistik|M01 Matematik ve İstatistik]] · [[M04-klasik-makine-ogrenmesi-gozetimli|M04 Gözetimli Öğrenme]]
**→ Sonraki:** [[D02-cnn-ve-bilgisayarli-goru-mimarileri|D02 CNN ve Bilgisayarlı Görü]] · [[D03-dizi-modelleri-rnn-lstm-ve-gru|D03 RNN, LSTM ve GRU]] · [[D05-transformer-ve-attention-mimarisi|D05 Transformer ve Attention]]

> **Not:** Tek-nöron ReLU NumPy kodu ve Sigmoid örneği doğrudan bu modülde yer alır; self-attention karşılığı için bkz. [[D05-transformer-ve-attention-mimarisi|D05]].

---

## 1. Sezgi: Tek Nöron Aptaldır, Topoloji Zekâ Üretir

Biyolojik nörondan **ilham alır** ama onun birebir kopyası değildir. Bir yapay nöron girdileri ağırlıklarla çarpar, toplar, bir eşik kaydırıcı (bias) ekler ve doğrusal olmayan bir aktivasyon fonksiyonundan geçirir:

```text
çıktı = aktivasyon( (g₁·x₁ + g₂·x₂ + ... + gₙ·xₙ) + b )
              ▲          ▲                            ▲
        doğrusal     ağırlıklar (weights)          bias
        olmayan      = modelin "öğrendiği" bilgi     (eşik kaydırma)
        fonksiyon
```

- **Modelin tüm bilgisi ağırlıklarda yaşar:** "100 milyar parametreli model", öğrenilmiş ~100 milyar adet `g` ve `b` kayan noktalı sayısı demektir.
- **Ortaya çıkış (Emergence):** Tek nöron yalnızca düz bir çizgi/hiper-düzlem çizebilir; milyarlarca nöronun katmanlı bağlantı topolojisi karmaşık örüntüleri temsil eder.

### Tek Nöron NumPy Örneği (`R01 §1.1` — Doğrulanmış)

```python
import numpy as np

def relu(x):
    return np.maximum(0, x)

# 3 girdili tek nöron
x       = np.array([1.0, 2.0, 3.0])      # girdiler
weights = np.array([0.5, -1.0, 0.25])    # ağırlıklar (eğitimle "öğrenilmiş" varsay)
bias    = 0.1

z = np.dot(x, weights) + bias            # doğrusal kısım: 1*0.5 + 2*(-1) + 3*0.25 + 0.1
output = relu(z)
print(f"Doğrusal toplam z = {z:.2f}")    # -0.65
print(f"Nöron çıktısı     = {output:.2f}")  # 0.00 (ReLU negatifi sıfırladı)
```

---

## 2. Perceptron'dan MLP'ye ve XOR Krizi

**Perceptron** (Rosenblatt, 1958) basamak aktivasyonu kullanan tek nörondu. **Minsky & Papert (1969)**, tek katmanlı perceptron'un doğrusal olarak ayrılamayan **`XOR`** (`(0,0)→0, (0,1)→1, (1,0)→1, (1,1)→0`) problemini **matematiksel olarak çözemeyeceğini** gösterdi.

**Çözüm:** En az bir **gizli katman (hidden layer)** + **doğrusal olmayan aktivasyon** = **MLP (Multi-Layer Perceptron)**. Evrensel Yaklaşıklık Teoremi'ne (*Universal Approximation Theorem*) göre yeterince geniş tek gizli katmanlı bir ağ sürekli herhangi bir fonksiyonu keyfi doğrulukla yaklaşık olarak temsil edebilir — ancak pratikte **derinlik**, üstel sayıda daha az nöronla hiyerarşik temsil kurmayı sağlar.

> **Aktivasyon Neden Zorunlu?** Aktivasyon fonksiyonu olmazsa iki doğrusal katman $\mathbf{W}_2(\mathbf{W}_1 \mathbf{x} + \mathbf{b}_1) + \mathbf{b}_2 = (\mathbf{W}_2 \mathbf{W}_1)\mathbf{x} + (\mathbf{W}_2 \mathbf{b}_1 + \mathbf{b}_2) = \mathbf{W}'\mathbf{x} + \mathbf{b}'$ tek bir doğrusal denkleme **çöker**; "derinlik" tamamen anlamsızlaşır.

---

## 3. Aktivasyon Fonksiyonları: Sigmoid'den SwiGLU'ya

| Fonksiyon | Formül | Aralık / Türev Özelliği | Nerede Kullanılır / Not |
| --- | --- | --- | --- |
| **Sigmoid** | $\sigma(x) = \frac{1}{1 + e^{-x}}$ | $(0, 1)$; max türev $0.25$ | İkili olasılık çıktısı ve LSTM/GRU kapıları (**gizli katmanda gradyan söner!**) |
| **Tanh** | $\frac{e^x - e^{-x}}{e^x + e^{-x}}$ | $(-1, 1)$; sıfır-merkezli | RNN/LSTM gizli durum adayları (yine uçlarda doygunlaşır) |
| **ReLU** | $\max(0, x)$ | $[0, \infty)$; pozitifte türev $1$ | Hızlı, gradyan sönmesini azaltır. Risk: **Dead ReLU** ($x<0$'da sürekli 0 gradyan) |
| **GELU** | $x \cdot \Phi(x)$ ($\approx 0.5x(1+\tanh[\sqrt{\frac{2}{\pi}}(x+0.044715x^3)])$) | Yumuşak, negatifte hafif izin verir | BERT, GPT-2/3 gibi klasik Transformer standartları |
| **SwiGLU** | $\text{Swish}_\beta(\mathbf{x}\mathbf{W}_1) \odot (\mathbf{x}\mathbf{W}_3)$ | Kapılı (gated) doğrusal birim; `Swish(x) = x·σ(x)` | Modern LLM FFN katmanlarında (Llama/Qwen/PaLM tarzı) çok yaygın; genelde 3. matris nedeniyle ara boyut $\frac{2}{3}\cdot 4d$ ayarlanır |
| **Softmax** | $\frac{e^{z_i}}{\sum_j e^{z_j}}$ | $(0,1)$, toplam $= 1$ | Çok sınıflı çıktı, LLM son katmanı ve attention ağırlıkları |

---

## 4. Eğitim Döngüsü ve Geri Yayılım (Backpropagation)

```mermaid
flowchart TD
    F["1. FORWARD PASS (Ileri Gecis)\nGirdi -> katmanlar -> tahmin"] --> L["2. LOSS (Kayip Hesabi)\nTahmin ile gercek arasi tek sayi"]
    L --> B["3. BACKPROPAGATION (Geri Yayilim)\nZincir kuralıyla her agirligin sucu (gradyan)"]
    B --> G["4. GRADIENT DESCENT / AdamW\ng_yeni = g_eski - lr * grad"]
    G --> F
```

*(Kaynak `R01 §1.2`: **Kritik Güvenlik Sonucu** — Model "ne öğrendiğini" bilmez; yalnızca kaybı düşüren istatistiksel örüntüleri ağırlıklara kazır. Bu nedenle eğitim verisine sızan bir saldırgan kalıcı bir **arka kapı (backdoor / data poisoning)** bırakabilir ve model eğitimdeki gizli bilgileri farkında olmadan ezberleyip sızdırabilir — membership inference / model inversion riski.)*

### 2 Katmanlı MLP Geri Yayılım Türetmesi (Tam Matematik)

Girdi $\mathbf{X} \in \mathbb{R}^{B \times d_{\text{in}}}$, hedef $\mathbf{Y} \in \mathbb{R}^{B \times d_{\text{out}}}$ olsun:

1. **İleri Geçiş:**
   $$\mathbf{Z}_1 = \mathbf{X}\mathbf{W}_1 + \mathbf{b}_1, \quad \mathbf{A}_1 = \phi(\mathbf{Z}_1)$$
   $$\mathbf{Z}_2 = \mathbf{A}_1\mathbf{W}_2 + \mathbf{b}_2, \quad \hat{\mathbf{Y}} = \sigma(\mathbf{Z}_2)$$
2. **Kayıp (Binary Cross-Entropy):**
   $$L = -\frac{1}{B}\sum_{i=1}^{B}\Big[y_i \log \hat{y}_i + (1-y_i)\log(1-\hat{y}_i)\Big]$$
3. **Geri Geçiş (Zincir Kuralı):**
   Sigmoid + BCE birleşiminin mucizesi — paydadaki terimler sadeleşir:
   $$\mathbf{dZ}_2 = \frac{\partial L}{\partial \mathbf{Z}_2} = \frac{1}{B}(\hat{\mathbf{Y}} - \mathbf{Y})$$
   $$\mathbf{dW}_2 = \mathbf{A}_1^\top \mathbf{dZ}_2, \quad \mathbf{db}_2 = \sum_{i=1}^{B} \mathbf{dZ}_{2,i}$$
   $$\mathbf{dA}_1 = \mathbf{dZ}_2 \mathbf{W}_2^\top, \quad \mathbf{dZ}_1 = \mathbf{dA}_1 \odot \phi'(\mathbf{Z}_1)$$
   $$\mathbf{dW}_1 = \mathbf{X}^\top \mathbf{dZ}_1, \quad \mathbf{db}_1 = \sum_{i=1}^{B} \mathbf{dZ}_{1,i}$$

*(Boyut denetimi her zaman hayat kurtarır: `dW` her zaman `W` ile **birebir aynı** şekildedir!)*

### Ağırlık Başlatma Neden Kritiktir?

- **Tüm ağırlıklar `0`:** **Simetri kırılamaz** — tüm gizli nöronlar aynı gradyanı alır ve tek bir nöron gibi davranır.
- **He (Kaiming) başlatma (ReLU için):** $W \sim \mathcal{N}(0, 2/d_{\text{in}})$ — varyansın katmanlar boyunca sönmesini/patlamasını önler.
- **Xavier / Glorot başlatma (Tanh/Sigmoid için):** $W \sim \mathcal{N}(0, 2/(d_{\text{in}} + d_{\text{out}}))$.

---

## 5. Çalışan Sıfırdan NumPy MLP (XOR Çözücü + Gradient Check)

```python
import numpy as np

rng = np.random.default_rng(42)

def sigmoid(z: np.ndarray) -> np.ndarray:
    z = np.clip(z, -50.0, 50.0)
    return 1.0 / (1.0 + np.exp(-z))

def relu(z: np.ndarray) -> np.ndarray:
    return np.maximum(0.0, z)

def gelu(x: np.ndarray) -> np.ndarray:
    return 0.5 * x * (1.0 + np.tanh(np.sqrt(2.0 / np.pi) * (x + 0.044715 * x ** 3)))

# XOR veri seti: tek katmanli perceptron COZEMEZ, 2 katmanli MLP cozer!
X = np.array([[0.0, 0.0],
              [0.0, 1.0],
              [1.0, 0.0],
              [1.0, 1.0]])
Y = np.array([[0.0], [1.0], [1.0], [0.0]])

# He baslatma (ReLU gizli katman: 2 -> 8 -> 1)
W1 = rng.normal(0.0, np.sqrt(2.0 / 2), size=(2, 8))
b1 = np.zeros((1, 8))
W2 = rng.normal(0.0, np.sqrt(2.0 / 8), size=(8, 1))
b2 = np.zeros((1, 1))

def ileri_ve_kayip(X, Y, W1, b1, W2, b2):
    Z1 = X @ W1 + b1
    A1 = np.tanh(Z1)            # kucuk XOR'da dead-ReLU riski olmadan puruzsuz egitim
    Z2 = A1 @ W2 + b2
    Y_hat = sigmoid(Z2)
    eps = 1e-12
    loss = -float(np.mean(Y * np.log(Y_hat + eps) + (1.0 - Y) * np.log(1.0 - Y_hat + eps)))
    return loss, (Z1, A1, Z2, Y_hat)

def geri_gecis(X, Y, W1, W2, cache):
    Z1, A1, Z2, Y_hat = cache
    B = X.shape[0]
    dZ2 = (Y_hat - Y) / B
    dW2 = A1.T @ dZ2
    db2 = np.sum(dZ2, axis=0, keepdims=True)
    dA1 = dZ2 @ W2.T
    dZ1 = dA1 * (1.0 - A1 ** 2)   # d/dz tanh(z) = 1 - tanh(z)^2
    dW1 = X.T @ dZ1
    db1 = np.sum(dZ1, axis=0, keepdims=True)
    return dW1, db1, dW2, db2

# Sayisal gradient check (backprop dogrulama birim testi!)
_, cache0 = ileri_ve_kayip(X, Y, W1, b1, W2, b2)
dW1_a, db1_a, dW2_a, db2_a = geri_gecis(X, Y, W1, W2, cache0)
h = 1e-6
dW1_s = np.zeros_like(W1)
for i in range(W1.shape[0]):
    for j in range(W1.shape[1]):
        W1_p = W1.copy(); W1_p[i, j] += h
        W1_m = W1.copy(); W1_m[i, j] -= h
        dW1_s[i, j] = (ileri_ve_kayip(X, Y, W1_p, b1, W2, b2)[0] - ileri_ve_kayip(X, Y, W1_m, b1, W2, b2)[0]) / (2 * h)
print(f"Backprop W1 gradient check max fark: {np.max(np.abs(dW1_a - dW1_s)):.2e}")

# Egitim dongusu
lr = 0.5
for adim in range(1, 1001):
    loss, cache = ileri_ve_kayip(X, Y, W1, b1, W2, b2)
    dW1, db1, dW2, db2 = geri_gecis(X, Y, W1, W2, cache)
    W1 -= lr * dW1; b1 -= lr * db1
    W2 -= lr * dW2; b2 -= lr * db2
    if adim in (1, 200, 1000):
        print(f"Adim {adim:4d} | loss={loss:.5f}")

_, (_, _, _, tahmin) = ileri_ve_kayip(X, Y, W1, b1, W2, b2)
print("XOR tahmin olasiliklari:", np.round(tahmin.ravel(), 4))
print("Yuvarlanmis siniflar   :", (tahmin.ravel() >= 0.5).astype(int).tolist())
print("GELU([-1, 0, 1])       :", np.round(gelu(np.array([-1.0, 0.0, 1.0])), 4))
```

**Doğrulanmış Çıktı:**
```text
Backprop W1 gradient check max fark: 1.42e-10
Adim    1 | loss=0.75603
Adim  200 | loss=0.03237
Adim 1000 | loss=0.00418
XOR tahmin olasiliklari: [0.0011 0.9956 0.9953 0.0065]
Yuvarlanmis siniflar   : [0, 1, 1, 0]
GELU([-1, 0, 1])       : [-0.1588  0.      0.8412]
```

---

## 6. Mühendislik Ödünleşimleri ve Anti-Desenler

| Anti-Desen | Neden Başarısız Olur? | Doğru Yaklaşım |
| --- | --- | --- |
| Ağırlıkları `np.zeros` ile başlatmak | Simetri kırılmaz; tüm nöronlar aynı çıktıyı üretir | ReLU için He, Tanh/Sigmoid için Xavier başlatma |
| Gizli katmanlarda derin ağda Sigmoid kullanmak | $\max \sigma'(z) = 0.25$ olduğundan 10 katmanda $0.25^{10} < 10^{-6}$ (gradyan sönmesi) | ReLU / GELU / SwiGLU + residual bağlantılar + norm |
| Çıkarımda `dropout`'u açık bırakmak veya `LayerNorm`/`BatchNorm` modunu karıştırmak | Tahminler gürültülü ve tutarsız olur | PyTorch'ta `model.eval()` ve `torch.no_grad()` |
| Kendi yazdığın backprop'u gradient check ile doğrulamadan eğitmek | Küçük işaret hatası modeli rastgele bir yöne sürükler | Sonlu farklarla `max|analitik - sayısal| < 1e-7` testi |

---

## 7. Alıştırmalar ve Cevap Anahtarı

**Soru 1 (`R01 E1.1` / `K11 E1` düzeltilmiş):** §1'deki tek-nöron NumPy kodunda `weights = [0.5, 0.5, 0.5]` yaparsanız doğrusal toplam `z` ve `ReLU(z)` çıktısı ne olur? Nöron artık neden "ateşliyor"?

**Soru 2:** Aktivasyon fonksiyonları tamamen kaldırılıp 50 katmanlı bir ağ kurulursa ifade gücü neden 1 katmanlı doğrusal regresyondan farklı değildir?

**Soru 3:** Bir sınıflandırma ağında 5 gizli katmanın ardından `Sigmoid` kullanıldığında neden ilk katmanların ağırlıkları neredeyse hiç güncellenmez?

**Soru 4:** XOR tablosunda tek bir `ReLU` nöronu neden başarısızdır, 2 gizli nöronlu MLP geometrik olarak ne yapar?

### Cevap Anahtarı

1. **Cevap 1:** $z = (1.0 \cdot 0.5) + (2.0 \cdot 0.5) + (3.0 \cdot 0.5) + 0.1 = 0.5 + 1.0 + 1.5 + 0.1 = \mathbf{3.1}$. $\text{ReLU}(3.1) = \max(0, 3.1) = \mathbf{3.1}$. Toplam artık pozitif olduğu için ReLU değeri sıfırlamadan geçirir ve nöron "ateşler".
2. **Cevap 2:** Matris çarpımı birleşmelidir: $\mathbf{W}_{50} \cdots \mathbf{W}_2 \mathbf{W}_1 \mathbf{x} = \mathbf{W}_{\text{tek}} \mathbf{x}$ (bias terimleri de tek bir $\mathbf{b}_{\text{tek}}$ vektöründe toplanır). 50 katmanlı doğrusal ağ matematiksel olarak tek katmanlı doğrusal modele **özdeştir**.
3. **Cevap 3:** Sigmoid türevi $\sigma'(z) = \sigma(z)(1-\sigma(z))$ her zaman $\le 0.25$'tir (uçlarda $0$'a çok yakın). Geri yayılımda bu çarpanlar katmanlar boyunca birbirleriyle çarpılır (**gradyan sönmesi / vanishing gradient**): $0.25^5 \approx 0.00097$ veya doygunlukta neredeyse tam `0`. İlk katmanlara neredeyse hiç hata sinyali ulaşmaz.
4. **Cevap 4:** Tek nöron girdi düzlemini **tek bir düz çizgiyle** ikiye ayırır; `(0,0),(1,1)` çaprazı ile `(0,1),(1,0)` çaprazını tek çizgi ayıramaz. Gizli katman ise uzayı bükerek/katlayarak (iki yarı-düzlem sınırı: biri `OR`, biri `NAND` gibi) noktaları doğrusal olarak ayrılabilir yeni bir uzaya taşır; çıkış katmanı da bu uzayda tek çizgiyle `AND` yaparak `XOR` üretir.

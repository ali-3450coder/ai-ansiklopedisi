---
id: "D02"
baslik: "CNN ve Bilgisayarlı Görü Mimarileri"
aliases:
  - "Convolutional Neural Networks"
  - "LeNet, AlexNet, VGG, ResNet, Transfer Learning, ViT Bridge"
katman: "DL"
seviye: 2
tur: "modul"
durum: "aktif"
kritiklik: "standart"
onkosul:
  - "D01-yapay-sinir-aglari-ve-geri-yayilim"
cerceve: "genel"
kaynak:
  - "LeCun et al., Gradient-Based Learning Applied to Document Recognition (1998)"
  - "He et al., Deep Residual Learning for Image Recognition (2015)"
  - "Dosovitskiy et al., An Image is Worth 16x16 Words (ViT, 2020/2021)"
son_dogrulama: "2026-12-22"
tags:
  - "ai/DL"
  - "ai/bilgisayarli-goru"
---

# CNN ve Bilgisayarlı Görü Mimarileri

**← Önceki:** [[D01-yapay-sinir-aglari-ve-geri-yayilim|D01 Yapay Sinir Ağları]]
**→ Sonraki:** [[D03-dizi-modelleri-rnn-lstm-ve-gru|D03 RNN, LSTM ve GRU]] · [[D06-yeni-nesil-mimariler-moe-ssm-ve-multimodal|D06 Yeni Nesil Mimariler ve Multimodal]]

---

## 1. Sezgi: Neden MLP Görüntülerde Çöker?

$224 \times 224 \times 3$ boyutlu sıradan bir RGB görüntüde **150.528** piksel değeri vardır. Bunu 1.000 nöronlu tek bir tam bağlantılı (dense/MLP) katmana bağlarsanız yalnızca **ilk katman 150 milyon parametre** ister — üstelik görüntünün sol üstünde duran bir kediyle sağ altındaki kediyi **tamamen farklı örüntüler** sanır.

**Evrişimli Sinir Ağı (CNN)** iki güçlü **tümevarımsal önyargı (inductive bias)** getirir:
1. **Yerellik (Locality):** Yakın pikseller anlamlı kenar, doku ve köşe oluşturur; filtreler küçük ($3\times 3$) tutulur.
2. **Ağırlık Paylaşımı (Translation Equivariance):** Aynı $3\times 3$ kenar filtresi tüm görüntü üzerinde kaydırılır; kedi nereye giderse gitsin aynı filtre ateşlenir ve parametre sayısı dramatik biçimde düşer!

---

## 2. Konvolüsyon, Stride, Padding ve Pooling

*(Teknik not: Derin öğrenme kütüphanelerindeki "convolution" aslında çekirdeği $180^\circ$ çevirmeyen **cross-correlation** işlemidir; ağırlıklar zaten öğrenildiği için pratikte fark etmez.)*

Girdi yüksekliği $H_{\text{in}}$, çekirdek boyutu $K$, dolgu (padding) $P$, adım (stride) $S$ ve seyreltme (dilation) $D$ için çıktı boyutu:

$$H_{\text{out}} = \left\lfloor \frac{H_{\text{in}} + 2P - D(K - 1) - 1}{S} \right\rfloor + 1$$

Standart ($D=1$) hâlde: $H_{\text{out}} = \left\lfloor \frac{H_{\text{in}} + 2P - K}{S} \right\rfloor + 1$.

- **Padding (`same` vs `valid`):** `valid` ($P=0$) kenar bilgisini küçültür. $K=3, S=1$ için $P=1$ ("same") uzamsal boyutu korur.
- **Stride ($S$):** $S=2$ boyutu yarıya indirir; modern ağlarda Pooling yerine strided convolution sıkça kullanılır.
- **Pooling:**
  - **Max Pooling ($2\times 2, S=2$):** En güçlü aktivasyonu korur (küçük kaymalara dayanıklılık).
  - **Global Average Pooling (GAP):** Her özellik haritasını tek sayıya indirger; ResNet'te dev FC katmanını kaldırarak overfitting'i önler.
- **Parametre hesabı ($C_{\text{in}} \to C_{\text{out}}$):** Bias dahil $C_{\text{out}} \cdot (C_{\text{in}} \cdot K^2 + 1)$.

### Reseptif Alan (Receptive Field) Hesabı

Derinleştikçe üst katmandaki tek bir nöron, ham görüntüde daha geniş bir bölgeyi "görür". Katman $l$'deki reseptif alan $R_l$ ve etkin atlama (jump) $J_l$:

$$R_l = R_{l-1} + (K_l - 1) \cdot J_{l-1}, \qquad J_l = J_{l-1} \cdot S_l$$

*(Başlangıç: $R_0 = 1, J_0 = 1$.)* Örneğin arka arkaya **iki $3\times 3$** konvolüsyon ($S=1$) $R = 5$ görür (tek bir $5\times 5$ ile aynı!), ama **daha az parametre** ($2 \times 9C^2 = 18C^2 < 25C^2$) ve **iki doğrusal olmayan aktivasyon** içerir! **VGG** tasarımının sırrı budur.

---

## 3. Tarihsel Mimari Evrim: LeNet → AlexNet → VGG → ResNet

```mermaid
flowchart LR
    L["LeNet-5 (1998)\nEl yazisi rakamlar, 5x5"] --> A["AlexNet (2012)\nReLU, Dropout, GPU"]
    A --> V["VGG (2014)\nYigili 3x3 filtreler"]
    V --> R["ResNet (2015)\nSkip Connection (F(x)+x)"]
    R --> VIT["ViT (2020/2021)\nPatch Embedding + Attention"]
```

| Mimari | Yıl | Temel Yenilik | Çözdüğü Sorun / Sınır |
| --- | --- | --- | --- |
| **LeNet-5** | 1998 | Konvolüsyon + pooling + FC uçtan uca geri yayılım | Küçük gri görüntüler (posta kodu/MNIST) için devrim; GPU/veri yoktu |
| **AlexNet** | 2012 | **ReLU**, Dropout, veri artırma ve **GPU** eğitimi (ImageNet kırılması) | Derin öğrenme çağını başlattı; büyük $11\times 11$ ilk filtre |
| **VGG-16/19** | 2014 | Tek tip $3\times 3$ çekirdek yığınları | Düzenli tasarım; ancak son FC katmanları çok ağır (yüz milyonlarca parametre) |
| **ResNet** | 2015 | **Residual / Skip Connection:** $\mathbf{y} = \mathcal{F}(\mathbf{x}) + \mathbf{x}$ | Derin ağlarda **bozulma (degradation)** ve gradyan sönmesini çözdü (50–152+ katman!) |

### ResNet Skip Connection Matematiği

Doğrudan $\mathcal{H}(\mathbf{x})$ öğrenmek yerine artık fark $\mathcal{F}(\mathbf{x}) = \mathcal{H}(\mathbf{x}) - \mathbf{x}$ öğrenilir. Geri yayılımda:

$$\frac{\partial L}{\partial \mathbf{x}} = \frac{\partial L}{\partial \mathbf{y}} \left(\frac{\partial \mathcal{F}}{\partial \mathbf{x}} + \mathbf{I}\right)$$

Parantez içindeki **`+ I` (birim matris otoyolu)** sayesinde gradyan derin katmanlardan ilk katmanlara hiç sönmeden doğrudan akar! *(Boyut değiştiğinde skip hattında $1\times 1$ projeksiyon konvolüsyonu kullanılır.)*

---

## 4. Transfer Learning ve Fine-Tuning Stratejisi

Milyonlarca görüntüyü sıfırdan eğitmek yerine ImageNet veya CLIP üzerinde ön-eğitilmiş bir omurga (backbone) kullanılır:
- **İlk katmanlar:** Evrensel özellikler (kenar, yön, renk geçişi).
- **Orta/son katmanlar:** Göreve özgü kavramlar (tekerlek, yüz, tümör dokusu).

| Veri Boyutu | Benzerlik | Strateji |
| --- | --- | --- |
| **Küçük veri** | Yüksek | Omurgayı **dondur** (feature extraction), yalnızca yeni sınıflandırma başlığını eğit |
| **Orta veri** | Orta/Yüksek | Son blokların kilidini aç, **düşük learning rate** ile fine-tune et |
| **Büyük veri** | Düşük (tıbbi/uydu) | Tüm ağı düşük/katmanlı learning rate (discriminative lr) ile fine-tune et |

---

## 5. ViT (Vision Transformer) Köprüsü

**Dosovitskiy et al. (2020/2021)** şu soruyu sordu: *"Görüntüyü konvolüsyonsuz doğrudan Transformer'a verebilir miyiz?"*

1. Görüntü $(H, W, C)$ örtüşmeyen **$P \times P$ yamalara (patches)** bölünür (örn. $224\times 224 \to 14\times 14 = 196$ adet $16\times 16$ yama).
2. Her yama düzleştirilip doğrusal projeksiyonla $d$ boyutlu "görsel token" embedding'ine çevrilir.
3. Konumsal embedding eklenir ve standart **Transformer Encoder**'a ([[D05-transformer-ve-attention-mimarisi|D05]]) verilir.

**Ödünleşim:** CNN'ler güçlü yerellik önyargısıyla **küçük/orta veri setlerinde** çok verimlidir. ViT ise küresel (global) öz-dikkat sayesinde görüntünün zıt köşelerini ilk katmandan itibaren bağlar ve **devasa veriyle** CNN'leri geçer. Modern görsel omurgalar (ConvNeXt, Swin, hibrit mimariler) iki dünyanın avantajını birleştirir.

---

## 6. Çalışan NumPy Laboratuvarı: 2D Conv, MaxPool ve Reseptif Alan

```python
import numpy as np

# 1. Sifirdan 2D Konvolusyon (Tek kanal, padding + stride) ve MaxPool
def conv2d(girdi: np.ndarray, cekirdek: np.ndarray, stride: int = 1, padding: int = 0) -> np.ndarray:
    if padding > 0:
        x = np.pad(girdi, ((padding, padding), (padding, padding)), mode="constant")
    else:
        x = girdi
    H, W = x.shape
    kh, kw = cekirdek.shape
    H_out = (H - kh) // stride + 1
    W_out = (W - kw) // stride + 1
    cikti = np.zeros((H_out, W_out))
    for i in range(H_out):
        for j in range(W_out):
            yama = x[i * stride : i * stride + kh, j * stride : j * stride + kw]
            cikti[i, j] = np.sum(yama * cekirdek)
    return cikti

def maxpool2d(girdi: np.ndarray, boyut: int = 2, stride: int = 2) -> np.ndarray:
    H, W = girdi.shape
    H_out = (H - boyut) // stride + 1
    W_out = (W - boyut) // stride + 1
    cikti = np.zeros((H_out, W_out))
    for i in range(H_out):
        for j in range(W_out):
            yama = girdi[i * stride : i * stride + boyut, j * stride : j * stride + boyut]
            cikti[i, j] = np.max(yama)
    return cikti

# Dikey kenar iceren 6x6 sentetik goruntu (sol koyu 0, sag parlak 10)
goruntu = np.array([
    [0, 0, 0, 10, 10, 10],
    [0, 0, 0, 10, 10, 10],
    [0, 0, 0, 10, 10, 10],
    [0, 0, 0, 10, 10, 10],
    [0, 0, 0, 10, 10, 10],
    [0, 0, 0, 10, 10, 10],
], dtype=float)

# Dikey kenar tespiti cekirdegi (Sobel benzeri)
dikey_cekirdek = np.array([
    [-1, 0, 1],
    [-2, 0, 2],
    [-1, 0, 1],
], dtype=float)

kenar_haritasi = conv2d(goruntu, dikey_cekirdek, stride=1, padding=1)
havuzlanmis = maxpool2d(np.maximum(0, kenar_haritasi), boyut=2, stride=2)
print("Dikey kenar haritasi (6x6, satir 2):", kenar_haritasi[2].tolist())
print("ReLU + 2x2 MaxPool cikti sekli:", havuzlanmis.shape, "| satir 1:", havuzlanmis[1].tolist())

# 2. Reseptif Alan ve Parametre Karsilastirma Hesaplayicisi
def reseptif_alan(katmanlar: list[tuple[int, int]]) -> tuple[int, int]:
    """katmanlar: [(cekirdek_k, stride_s), ...]"""
    R, J = 1, 1
    for k, s in katmanlar:
        R = R + (k - 1) * J
        J = J * s
    return R, J

print("3 adet 3x3 (s=1) RF ve jump:", reseptif_alan([(3, 1), (3, 1), (3, 1)]))
print("1 adet 7x7 (s=1) RF ve jump:", reseptif_alan([(7, 1)]))
print("Mini blok [(3,1),(2,2),(3,1)] RF ve jump:", reseptif_alan([(3, 1), (2, 2), (3, 1)]))

C = 64
param_3x_3x3 = 3 * (C * C * 3 * 3)
param_1x_7x7 = 1 * (C * C * 7 * 7)
print(f"C={C} icin parametre: 3x(3x3)={param_3x_3x3:,} vs 1x(7x7)={param_1x_7x7:,}")

# 3. CNN vs ViT token sayisi hesabi (224x224 goruntu)
patch = 16
num_patches = (224 // patch) ** 2
print(f"ViT-16 (224x224) yama/token sayisi: {num_patches} (+1 CLS = {num_patches + 1})")
```

**Doğrulanmış Çıktı:**
```text
Dikey kenar haritasi (6x6, satir 2): [0.0, 0.0, 40.0, 40.0, 0.0, -40.0]
ReLU + 2x2 MaxPool cikti sekli: (3, 3) | satir 1: [0.0, 40.0, 0.0]
3 adet 3x3 (s=1) RF ve jump: (7, 1)
1 adet 7x7 (s=1) RF ve jump: (7, 1)
Mini blok [(3,1),(2,2),(3,1)] RF ve jump: (8, 2)
C=64 icin parametre: 3x(3x3)=110,592 vs 1x(7x7)=200,704
ViT-16 (224x224) yama/token sayisi: 196 (+1 CLS = 197)
```

*(Dikkat: Sağ kenarda `-40` çıkması sıfır-padding kaynaklı sınır artefaktıdır!)*

---

## 7. Mühendislik Ödünleşimleri ve Anti-Desenler

| Anti-Desen | Neden Hatalı? | Doğru Çözüm |
| --- | --- | --- |
| Görüntü verisini `reshape` ile düzleştirip MLP'ye vermek | Uzamsal komşuluk kaybolur, parametre patlar | CNN, ViT veya ön-eğitilmiş görsel omurga |
| Transfer learning'de başlangıçta yüksek `lr` ile tüm omurgayı açmak | Ön-eğitilmiş hassas kenar/doku ağırlıklarını yıkar (**catastrophic forgetting**) | Önce başlığı ısıt (freeze), sonra düşük `lr` ile çöz |
| Veri artırmayı (augmentation) doğrulama/test setine uygulamak | Test metriklerini gürültülü ve kıyaslanamaz kılar | Augmentation yalnızca eğitim hattında; testte deterministik crop/resize |
| Yalnızca sıfır-padding artefaktlarını veya kestirme özellikleri (shortcut learning) kontrol etmemek | Model nesneyi değil arka plan/etiket metnini ezberleyebilir | Grad-CAM / saliency haritası ve dağılım-dışı test |

---

## 8. Alıştırmalar ve Cevap Anahtarı

**Soru 1:** Girdi tensörü $64 \times 64$, çekirdek $K=3$, $P=1$, $S=2$ ise çıktı uzamsal boyutu nedir?

**Soru 2:** Arka arkaya **üç** adet $3\times 3$ konvolüsyon ($S=1$) ile tek bir $7\times 7$ konvolüsyon aynı reseptif alana (`7×7`) sahiptir. $C_{\text{in}} = C_{\text{out}} = C$ (bias hariç) için parametre oranları nedir?

**Soru 3:** ResNet'te neden skip bağlantısı ($\mathcal{F}(\mathbf{x}) + \mathbf{x}$) düz 50 katmanlı ağa göre çok daha kolay eğitilir?

**Soru 4:** $384 \times 384$ boyutunda bir görüntüyü $16 \times 16$ yamalara bölen ViT kaç adet yama token'ı üretir? Self-attention maliyeti $224 \times 224$'e göre yaklaşık kaç kat artar?

### Cevap Anahtarı

1. **Cevap 1:** $\left\lfloor \frac{64 + 2(1) - 3}{2} \right\rfloor + 1 = \left\lfloor \frac{63}{2} \right\rfloor + 1 = 31 + 1 = \mathbf{32 \times 32}$.
2. **Cevap 2:** Üç $3\times 3$: $3 \times (3 \cdot 3 \cdot C^2) = 27C^2$. Tek $7\times 7$: $49C^2$. Yani üçlü $3\times 3$ **%44.9 daha az** parametre kullanır ve 3 doğrusal olmayan aktivasyon içerir!
3. **Cevap 3:** İlk olarak bir katmana ihtiyaç yoksa ağırlıkları sıfıra itip **birim fonksiyonu** ($\mathbf{y} = \mathbf{x}$) öğrenmek çok kolaydır; ikinci olarak geri yayılımdaki $+ \mathbf{I}$ terimi gradyanın erken katmanlara doğrudan akmasını sağlar (gradyan sönmesini önler).
4. **Cevap 4:** $(384 / 16)^2 = 24^2 = \mathbf{576}$ token ($224\times 224$'te $14^2 = 196$). Self-attention $O(n^2)$ olduğundan $(576 / 196)^2 \approx 2.94^2 \approx \mathbf{8.6\times}$ daha fazla dikkat matrisi hesabı/belleği gerekir!

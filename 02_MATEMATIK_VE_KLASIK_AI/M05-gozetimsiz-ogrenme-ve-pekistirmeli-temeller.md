---
id: "M05"
baslik: "Gözetimsiz Öğrenme ve Pekiştirmeli Öğrenme Temelleri"
aliases:
  - "Unsupervised Learning and RL Foundations"
  - "K-Means, Hierarchical, DBSCAN, PCA, Anomaly Detection, Naive Bayes, MDP, Bellman, Q-Learning"
katman: "KLASIK_AI"
seviye: 2
tur: "modul"
durum: "aktif"
kritiklik: "standart"
onkosul:
  - "M01-yapay-zeka-icin-matematik-ve-istatistik"
  - "M04-klasik-makine-ogrenmesi-gozetimli"
cerceve: "genel"
kaynak:
  - "Sutton & Barto, Reinforcement Learning: An Introduction (2. Baskı), Bölüm 3 & 6"
  - "Hastie, Tibshirani & Friedman, The Elements of Statistical Learning (2009), Bölüm 14"
son_dogrulama: "2026-12-22"
tags:
  - "ai/KLASIK_AI"
  - "ai/pekistirmeli-ogrenme"
---

# Gözetimsiz Öğrenme ve Pekiştirmeli Öğrenme Temelleri

**← Önceki:** [[M04-klasik-makine-ogrenmesi-gozetimli|M04 Gözetimli Öğrenme]]
**→ Sonraki:** [[D01-yapay-sinir-aglari-ve-geri-yayilim|D01 Yapay Sinir Ağları]] · [[D04-uretici-modeller-vae-gan-ve-difuzyon|D04 Üretici Modeller]]

---

## 1. Sezgi: Etiket Olmadığında Ne Yaparız?

Gözetimli öğrenmede öğretmen ($y$ etiketi) her örnek için doğru cevabı söyler. Gerçek dünyada iki yaygın senaryo daha vardır:

1. **Gözetimsiz Öğrenme (Unsupervised):** Hiç etiket yoktur; verinin **gizli yapısını** (kümeler, düşük boyutlu eksenler, normal dışı anomaliler) keşfederiz. *(Not: Hızlı ve güçlü bir olasılıksal sınıflandırıcı olan **Naive Bayes**'i de bölüm arası köprü olarak burada özetliyoruz.)*
2. **Pekiştirmeli Öğrenme (RL — Reinforcement Learning):** Doğru adım söylenmez; ajan bir ortamda eylem alır, **gecikmeli ödül/ceza** sinyali gözlemler ve uzun vadeli toplam ödülü maksimize etmeyi öğrenir (oyun yapay zekâsı, robotik, ve LLM'lerde **RLHF / GRPO** hizalamasının temeli!).

```mermaid
flowchart LR
    A["Ajan (Policy)"] -->|"Eylem a_t"| E["Ortam (MDP)"]
    E -->|"Yeni durum s_t+1"| A
    E -->|"Odul r_t+1"| A
```

---

## 2. Kümeleme (Clustering): k-Means, Hiyerarşik, DBSCAN

| Algoritma | Küme Şekli | $k$ Bilinmeli mi? | Gürültü / Aykırı Değer | Karmaşıklık (yaklaşık) |
| --- | --- | --- | --- | --- |
| **k-Means** | Küresel / dışbükey | Evet | Duyarlı (merkezi çeker) | $O(t \cdot N \cdot K \cdot d)$ |
| **Hiyerarşik (Agglomerative)** | Bağlantı tipine bağlı (single/complete/Ward) | Hayır (dendrogram kesilir) | Single-linkage zincirleme yapar | $O(N^2 \log N)$–$O(N^3)$ |
| **DBSCAN** | **Keyfi şekil** (hilal, halka) | Hayır (`eps`, `min_samples`) | **Doğal olarak ayırır (`-1`)** | İndeksle $O(N \log N)$, naive $O(N^2)$ |

- **k-Means Amaç Fonksiyonu (WCSS / Inertia):**
  $$\min_{C_1,\dots,C_K, \, \mu_k} \sum_{k=1}^{K} \sum_{\mathbf{x}_i \in C_k} \|\mathbf{x}_i - \mu_k\|_2^2$$
  Başlangıç merkezleri kötüyse yerel minimumda takılır → **k-means++** başlatması (uzak noktaları yüksek olasılıkla seç) kullanılır. $K$ seçimi için dirsek (elbow) yöntemi ve **Silhouette skoru** ($\in [-1, 1]$, büyük = iyi ayrılmış) kullanılır.
- **DBSCAN:** Yoğunluk tabanlıdır; bir noktanın $\varepsilon$ yarıçapında en az `min_samples` komşusu varsa **çekirdek (core)** noktadır. Farklı yoğunluktaki kümelerde tek bir global $\varepsilon$ zorlanır (çözüm: **HDBSCAN**).

---

## 3. Boyut İndirgeme: PCA (Temel Bileşenler Analizi)

PCA, veriyi **ortalaması sıfırlanmış** ($\tilde{\mathbf{X}} = \mathbf{X} - \bar{\mathbf{x}}$) hâlde en fazla **varyansı koruyan** birbirine dik $k$ eksene iz düşürür ([[M01-yapay-zeka-icin-matematik-ve-istatistik|M01 §2.3 SVD]] ile doğrudan özdeştir!).

1. Kovaryans matrisini hesapla: $\mathbf{\Sigma} = \frac{1}{N - 1}\tilde{\mathbf{X}}^\top \tilde{\mathbf{X}}$ (veya sayısal kararlılık için doğrudan $\tilde{\mathbf{X}} = \mathbf{U}\mathbf{S}\mathbf{V}^\top$).
2. En büyük $k$ tekil değere karşılık gelen sağ tekil vektörleri $\mathbf{V}_k$ seç.
3. İzdüşüm: $\mathbf{Z} = \tilde{\mathbf{X}}\mathbf{V}_k$.
4. **Açıklanan varyans oranı:** $\frac{\sigma_i^2}{\sum_j \sigma_j^2}$ (ör. %95 varyansı koruyan en küçük $k$).

> **Sınır:** PCA yalnızca **doğrusal** bir projeksiyondur. Karmaşık manifoldları görselleştirmek için t-SNE/UMAP (dikkat: küresel mesafe ve küme büyüklükleri t-SNE'de bozulur!) veya [[D04-uretici-modeller-vae-gan-ve-difuzyon|D04 Autoencoder/VAE]] kullanılır.

---

## 4. Anomali Tespiti ve Naive Bayes Özeti

### 4.1 Anomali Tespiti (Outlier / Novelty Detection)

Gerçek üretim sistemlerinde (siber saldırı/UEBA, sunucu metrik sıçraması, üretim hattı hatası) anomali etiketleri ya çok azdır ya da sürekli yeni biçim alır:
- **İstatistiksel / Z-skoru & Mahalanobis:** Normal verinin çok-değişkenli Gauss'tan sapması ($(\mathbf{x}-\mu)^\top \Sigma^{-1} (\mathbf{x}-\mu)$).
- **Isolation Forest:** Rastgele ağaç bölmeleriyle izole etmesi **en kısa ortalama yol uzunluğu** isteyen noktalar anomalidir (aykırı noktalar seyrektir ve çabuk ayrılır!).
- **Autoencoder rekonstrüksiyon hatası:** Yalnızca normal veriyle eğitilen ağ, anomaliyi kötü yeniden üretir (bkz. [[D04-uretici-modeller-vae-gan-ve-difuzyon|D04]]).

### 4.2 Naive Bayes Özeti (Hızlı Olasılıksal Baseline)

Sınıfa koşullu bağımsızlık varsayımı ("naive") yaparak Bayes kuralını aşırı basitleştirir:

$$\hat{y} = \arg\max_c \left[ \log P(c) + \sum_{j=1}^{d} \log P(x_j \mid c) \right]$$

Gerçekte kelimeler birbirinden bağımsız olmasa da **spam filtresi**, log sınıflandırma ve çok düşük gecikmeli metin yönlendirme için hâlâ şaşırtıcı derecede güçlü ve eğitim süresi $O(Nd)$ olan bir başlangıç modelidir. **Laplace smoothing** ($\alpha = 1$) eğitimde hiç görülmeyen bir kelimenin tüm çarpımı sıfırlamasını engeller.

---

## 5. Pekiştirmeli Öğrenme: MDP, Bellman Denklemi ve Q-Learning

### 5.1 Markov Karar Süreci (MDP)

Bir MDP beşliyle tanımlanır: $(\mathcal{S}, \mathcal{A}, P, R, \gamma)$:
- $\mathcal{S}$: Durum uzayı, $\mathcal{A}$: Eylem uzayı.
- $P(s' \mid s, a)$: Geçiş olasılığı (**Markov özelliği**: gelecek yalnızca şimdiki duruma ve eyleme bağlıdır, tüm geçmişe değil).
- $R(s, a, s')$: Ödül fonksiyonu.
- $\gamma \in [0, 1)$: İskonto (discount) faktörü — gelecekteki ödüllerin bugünkü değeri; toplam beklenen getiri: $G_t = \sum_{k=0}^{\infty} \gamma^k r_{t+k+1}$.

### 5.2 Bellman Denklemi

Değer fonksiyonu $V^\pi(s)$ ($\pi$ politikasıyla $s$'den beklenen getiri) ve aksiyon-değer fonksiyonu $Q^\pi(s, a)$ ($s$'de $a$ yapıp sonra $\pi$'yi izlemek) özyinelemeli bir denge sağlar:

$$V^*(s) = \max_{a \in \mathcal{A}} \sum_{s'} P(s' \mid s, a) \Big[ R(s, a, s') + \gamma V^*(s') \Big]$$

$$Q^*(s, a) = \sum_{s'} P(s' \mid s, a) \Big[ R(s, a, s') + \gamma \max_{a'} Q^*(s', a') \Big]$$

*(Not: "Optimal bir yolun her alt yolu da optimaldir" ilkesi — dinamik programlamanın ta kendisi!)*

### 5.3 Q-Learning (Model-Free, Off-Policy TD Kontrolü)

Geçiş olasılıkları $P$ ve ödül modeli $R$ **bilinmediğinde**, ajan çevreyle etkileşip her $(s, a, r, s')$ adımında **TD (Temporal Difference)** hedefiyle $Q$-tablosunu günceller:

$$Q(s, a) \leftarrow Q(s, a) + \alpha \Big[ \underbrace{r + \gamma \max_{a'} Q(s', a')}_{\text{TD hedefi}} - Q(s, a) \Big]$$

- **Keşif vs Sömürü ($\varepsilon$-greedy):** $\varepsilon$ olasılıkla rastgele eylem (keşif), $1-\varepsilon$ olasılıkla $\arg\max_a Q(s, a)$ (sömürü). Zamanla $\varepsilon$ azaltılır.
- **Derin RL Köprüsü:** Durum uzayı devasa (ör. piksel görüntüsü) olduğunda $Q$-tablosu sığmaz; yerine $Q_\theta(s, a)$ bir sinir ağıyla yaklaşıklanır (**DQN** — experience replay + target network). LLM hizalamasında ise **PPO** ve `DeepSeek-R1` (20 Ocak 2025) ile yaygınlaşan, critic modelini kaldıran **GRPO** (Group Relative Policy Optimization) politika gradyanı yöntemleri kullanılır (bkz. [[S03-model-surum-ve-protokol-referansi|S03]]).

---

## 6. Çalışan Python / NumPy Laboratuvarı

```python
import numpy as np

rng = np.random.default_rng(12)

# --- 1. Sifirdan k-Means + k-means++ ve PCA ---
kume_a = rng.normal([0.0, 0.0], 0.5, size=(40, 2))
kume_b = rng.normal([4.0, 3.5], 0.6, size=(40, 2))
kume_c = rng.normal([0.5, 4.5], 0.5, size=(40, 2))
X = np.vstack([kume_a, kume_b, kume_c])

def kmeans_plus_plus_init(X: np.ndarray, k: int, rng: np.random.Generator) -> np.ndarray:
    merkezler = [X[rng.integers(len(X))]]
    for _ in range(1, k):
        d2 = np.min([np.sum((X - m) ** 2, axis=1) for m in merkezler], axis=0)
        olasilik = d2 / d2.sum()
        merkezler.append(X[rng.choice(len(X), p=olasilik)])
    return np.array(merkezler)

def kmeans(X: np.ndarray, k: int = 3, iter_sayisi: int = 20) -> tuple[np.ndarray, np.ndarray, float]:
    C = kmeans_plus_plus_init(X, k, rng)
    for _ in range(iter_sayisi):
        d2 = np.sum((X[:, None, :] - C[None, :, :]) ** 2, axis=-1)
        etiket = np.argmin(d2, axis=1)
        yeni_C = np.array([X[etiket == j].mean(axis=0) if np.any(etiket == j) else C[j] for j in range(k)])
        if np.allclose(yeni_C, C):
            break
        C = yeni_C
    inertia = float(np.sum(np.min(np.sum((X[:, None, :] - C[None, :, :]) ** 2, axis=-1), axis=1)))
    return C, etiket, inertia

merkezler, etiketler, inertia = kmeans(X, k=3)
print("k-Means merkezleri:\n", np.round(merkezler, 2))
print(f"Inertia (WCSS): {inertia:.2f}")

# PCA (SVD ile)
X_merkez = X - X.mean(axis=0)
_, S, Vt = np.linalg.svd(X_merkez, full_matrices=False)
var_orani = (S ** 2) / np.sum(S ** 2)
print("PCA aciklanan varyans orani:", np.round(var_orani, 4))

# --- 2. Sifirdan Multinomial Naive Bayes (Laplace smoothing) ---
belgeler = [
    ("ucretsiz odul kazandin hemen tikla", 1),
    ("acil para odulu tikla ucretsiz", 1),
    ("toplanti saati degisti sunum dosyasi", 0),
    ("proje raporu toplanti notlari ektedir", 0),
]
sozluk = sorted({k for metin, _ in belgeler for k in metin.split()})
V = len(sozluk)
sayac = {0: {w: 0 for w in sozluk}, 1: {w: 0 for w in sozluk}}
toplam_kelime = {0: 0, 1: 0}
sinif_say = {0: 0, 1: 0}

for metin, sinif in belgeler:
    sinif_say[sinif] += 1
    for w in metin.split():
        sayac[sinif][w] += 1
        toplam_kelime[sinif] += 1

def nb_tahmin(metin: str) -> tuple[int, dict[int, float]]:
    skor = {}
    for c in (0, 1):
        lp = np.log(sinif_say[c] / len(belgeler))
        for w in metin.split():
            if w in sayac[c]:
                lp += np.log((sayac[c][w] + 1) / (toplam_kelime[c] + V))  # Laplace alpha=1
        skor[c] = float(lp)
    return max(skor, key=skor.get), skor

sinif_t, skorlar = nb_tahmin("ucretsiz toplanti odul")
print(f"Naive Bayes tahmin={sinif_t} (0=normal, 1=spam), log-skorlar={{0:{skorlar[0]:.2f}, 1:{skorlar[1]:.2f}}}")

# --- 3. Tabular Q-Learning: 4x4 Cliff-Benzeri Izgara ---
# Baslangic (0,0), Hedef (3,3) (+10), Tuzak (1,1) ve (2,2) (-10), her adim -0.2
R, C_IZ = 4, 4
EYLEMLER = [(-1, 0), (1, 0), (0, -1), (0, 1)]  # Yukari, Asagi, Sol, Sag
TUZAK = {(1, 1), (2, 2)}
HEDEF = (3, 3)

Q = np.zeros((R, C_IZ, 4))
alfa, gamma, eps = 0.2, 0.9, 0.25

for ep in range(600):
    r, c = 0, 0
    for _ in range(40):
        if rng.random() < eps:
            a = int(rng.integers(4))
        else:
            a = int(np.argmax(Q[r, c]))
        dr, dc = EYLEMLER[a]
        nr, nc = max(0, min(R - 1, r + dr)), max(0, min(C_IZ - 1, c + dc))
        if (nr, nc) == HEDEF:
            odul, bitti = 10.0, True
        elif (nr, nc) in TUZAK:
            odul, bitti = -10.0, True
        else:
            odul, bitti = -0.2, False
        hedef_q = odul if bitti else odul + gamma * float(np.max(Q[nr, nc]))
        Q[r, c, a] += alfa * (hedef_q - Q[r, c, a])
        r, c = nr, nc
        if bitti:
            break
    eps = max(0.05, eps * 0.995)

# Ogrenilen acgozlu (greedy) politikayi takip et
yol = [(0, 0)]
r, c = 0, 0
for _ in range(15):
    if (r, c) == HEDEF:
        break
    dr, dc = EYLEMLER[int(np.argmax(Q[r, c]))]
    r, c = max(0, min(R - 1, r + dr)), max(0, min(C_IZ - 1, c + dc))
    yol.append((r, c))

print(f"Q-Learning ogrenilen yol ({len(yol)-1} adim): {yol}")
print(f"Baslangic Q-degerleri (Y,A,S,Sag): {np.round(Q[0, 0], 2)}")
```

**Doğrulanmış Çıktı:**
```text
k-Means merkezleri:
 [[0.05 0.  ]
 [4.   3.47]
 [0.51 4.51]]
Inertia (WCSS): 60.79
PCA aciklanan varyans orani: [0.693 0.307]
Naive Bayes tahmin=1 (0=normal, 1=spam), log-skorlar={0:-9.48, 1:-8.79}
Q-Learning ogrenilen yol (6 adim): [(0, 0), (0, 1), (0, 2), (0, 3), (1, 3), (2, 3), (3, 3)]
Baslangic Q-degerleri (Y,A,S,Sag): [3.96 2.72 3.5  5.09]
```

*(Tuzakları `(1,1)` ve `(2,2)` atlayarak en kısa 6 adımlık güvenli yolu öğrendi!)*

---

## 7. Mühendislik Ödünleşimleri ve Anti-Desenler

| Anti-Desen | Neden Tehlikeli? | Doğru Çözüm |
| --- | --- | --- |
| Ölçekleme yapmadan `k-Means`, `DBSCAN` veya `PCA` çalıştırmak | Büyük birimli sütun varyansı ve mesafeyi tek başına ele geçirir | Önce `StandardScaler` uygula |
| RL'de **reward hacking** riskini ihmal etmek | Ajan istenen amacı değil ödül fonksiyonundaki açığı sömürür (ör. adımı bitirmemek veya sonsuz döngüde bonus toplamak) | Ödülü sade tut, negatif adım maliyeti ve insan/eval doğrulaması ekle |
| `Naive Bayes`'te Laplace smoothing unutmak | Tek bir görünmeyen kelime çarpımı `0` yapar ($\log 0 = -\infty$) | `alpha=1` (veya tuned `alpha`) ekle ve log-olasılık topla |
| `t-SNE` grafiğindeki kümeler arası mesafeyi gerçek benzerlik sanmak | t-SNE yalnızca yerel komşuluğu korur; küresel geometri bozulabilir | Nicel ölçüm için Silhouette / PCA / orijinal uzay mesafesi |

---

## 8. Alıştırmalar ve Cevap Anahtarı

**Soru 1:** İki eş-merkezli halka (concentric circles) şeklindeki bir veri setinde `k-Means` ($k=2$) neden başarısız olur? Hangi kümeleme algoritması başarılıdır?

**Soru 2:** Q-learning güncellemesinde $\gamma = 0$ ve $\gamma = 0.99$ seçmek ajanın davranışını nasıl değiştirir?

**Soru 3:** Bir PCA sonucunda 100 özellikli verinin ilk 12 bileşeni toplam varyansın %96'sını açıklıyorsa bu bize mühendislik açısından ne söyler?

**Soru 4:** Bir durumdan sağa gidince $r=-0.2$ ödülü alınıp $s'$ durumuna geçiliyor. $\max_{a'} Q(s', a') = 5.0$, mevcut $Q(s, \text{sağ}) = 3.0$, $\alpha = 0.5$, $\gamma = 0.9$ ise yeni $Q(s, \text{sağ})$ nedir?

### Cevap Anahtarı

1. **Cevap 1:** `k-Means` yalnızca en yakın merkeze (Voronoi hücreleri — doğrusal sınırlar) göre böler; iki halkanın da merkezi aynı noktada olduğu için halkaları üstten/alttan yanlışça ortadan keser. **DBSCAN** (veya Spectral Clustering) yoğunluk bağlantısını takip ettiği için iç ve dış halkayı kusursuz ayırır.
2. **Cevap 2:** $\gamma = 0$ **miyop (kısa görüşlü)** ajan yaratır; yalnızca anlık ödül $r$'yi maksimize eder, gelecekteki ödülleri tamamen yok sayar. $\gamma = 0.99$ ise uzun vadeli düşünen ajandır; uzak hedef için kısa vadeli negatif adım cezalarına katlanır (ancak yakınsama yavaşlayabilir).
3. **Cevap 3:** Özellikler arasında yüksek korelasyon (gereksizlik) vardır; boyut 100'den 12'ye düşürülerek yalnızca %4 bilgi kaybıyla bellek, gürültü ve eğitim süresi büyük ölçüde azaltılabilir.
4. **Cevap 4:** TD hedefi $= -0.2 + 0.9 \times 5.0 = 4.3$. Yeni değer $= 3.0 + 0.5 \times (4.3 - 3.0) = 3.0 + 0.65 = \mathbf{3.65}$.

---
id: "M04"
baslik: "Klasik Makine Öğrenmesi: Gözetimli Öğrenme"
aliases:
  - "Supervised Learning"
  - "Linear/Logistic Regression, KNN, Decision Trees, Random Forest, Gradient Boosting, SVM"
katman: "KLASIK_AI"
seviye: 2
tur: "modul"
durum: "aktif"
kritiklik: "cekirdek"
onkosul:
  - "M01-yapay-zeka-icin-matematik-ve-istatistik"
cerceve: "genel"
kaynak:
  - "Hastie, Tibshirani & Friedman, The Elements of Statistical Learning (2009)"
  - "James et al., An Introduction to Statistical Learning (ISLR, 2. Baskı)"
son_dogrulama: "2026-12-22"
tags:
  - "ai/KLASIK_AI"
  - "ai/ml"
---

# Klasik Makine Öğrenmesi: Gözetimli Öğrenme

**← Önceki:** [[M01-yapay-zeka-icin-matematik-ve-istatistik|M01 Matematik ve İstatistik]] · [[M03-mantik-bilgi-temsili-ve-olasiliksal-modeller|M03 Mantık ve Bilgi Temsili]]
**→ Sonraki:** [[M05-gozetimsiz-ogrenme-ve-pekistirmeli-temeller|M05 Gözetimsiz Öğrenme ve RL]] · [[D01-yapay-sinir-aglari-ve-geri-yayilim|D01 Yapay Sinir Ağları]]

---

## 1. Sezgi: Tablosal Veride Hâlâ Neden Klasik ML Kazanır?

Derin öğrenme ve LLM'ler metin, görüntü ve seste tartışmasız liderdir; ancak SQL veritabanlarından çıkan **yapılandırılmış / tablosal verilerde** (kredi riski, dolandırıcılık tespiti, müşteri kaybı, talep tahmini) iyi ayarlanmış **Gradient Boosting (XGBoost/LightGBM/CatBoost)** ve **Lojistik Regresyon** modelleri çoğunlukla derin ağlardan **daha isabetli, daha ucuz, daha hızlı ve daha yorumlanabilir** sonuç verir.

Gözetimli öğrenmede elimizde etiketli çiftler $\{(\mathbf{x}_i, y_i)\}_{i=1}^{N}$ vardır:
- $y_i \in \mathbb{R}$ ise **Regresyon** (fiyat, gecikme süresi tahmini).
- $y_i \in \{0, 1, \dots, K-1\}$ ise **Sınıflandırma** (spam, arıza sınıfı tahmini).

```mermaid
flowchart LR
    DATA["Etiketli Veri\n(X, y)"] --> SPLIT["Egitim / Dogrulama / Test\n(Sizinti yok!)"]
    SPLIT --> PIPE["On Isleme\n(Impute, Scale, Encode)"]
    PIPE --> MOD["Model Ailesi\n(Lineer, Agac, Boosting, SVM)"]
    MOD --> EVAL["Metrikler\n(PR-AUC, ROC-AUC, F1, RMSE)"]
```

---

## 2. Doğrusal Modeller: Lineer ve Lojistik Regresyon

### 2.1 Lineer Regresyon

Tahmin $\hat{y} = \mathbf{w}^\top \mathbf{x} + b$ ve amaç **Ortalama Karesel Hatayı (MSE)** minimize etmektir:

$$L(\mathbf{w}, b) = \frac{1}{N} \sum_{i=1}^{N} (\hat{y}_i - y_i)^2$$

Kapalı form çözümü (**Normal Equation**): $\mathbf{w}^* = (\mathbf{X}^\top \mathbf{X} + \lambda \mathbf{I})^{-1} \mathbf{X}^\top \mathbf{y}$ (L2 eklenmiş hâli Ridge). Özellik sayısı $d$ çok büyükse ters alma $O(d^3)$ pahalılaşır; bunun yerine gradyan inişi veya `lstsq` (QR/SVD tabanlı, sayısal kararlı!) kullanılır.

### 2.2 Lojistik Regresyon

İsmine rağmen bir **sınıflandırma** modelidir. Doğrusal skoru $z = \mathbf{w}^\top \mathbf{x} + b$, **sigmoid** fonksiyonu $\sigma(z) = \frac{1}{1 + e^{-z}}$ ile $(0, 1)$ olasılığına dönüştürür ve **Binary Cross-Entropy (Log Loss)** minimize eder:

$$L = -\frac{1}{N} \sum_{i=1}^{N} \Big[ y_i \log \hat{p}_i + (1 - y_i)\log(1 - \hat{p}_i) \Big]$$

Gradyanının zarif sadeliği: $\frac{\partial L}{\partial \mathbf{w}} = \frac{1}{N} \mathbf{X}^\top (\hat{\mathbf{p}} - \mathbf{y})$. (Lineer regresyonla neredeyse aynı yapı — yalnızca $\hat{y}$ yerine $\sigma(z)$ var!)

---

## 3. KNN (k-Nearest Neighbors)

Eğitim aşaması olmayan (**lazy learner**) örnek tabanlı yöntemdir: yeni bir $\mathbf{x}$ geldiğinde eğitim setindeki en yakın $k$ komşuya bakar ve çoğunluk oyu (sınıflandırma) veya ortalama (regresyon) döndürür.

- **Kritik şart:** Özellik ölçekleme (**StandardScaler**). Aksi hâlde `maaş` (100.000) özelliği `yaş` (30) özelliğini mesafe hesabında tamamen ezer.
- **Boyut laneti (Curse of Dimensionality):** Boyut $d$ büyüdükçe tüm noktalar birbirine neredeyse eşit uzaklıkta görünmeye başlar; KNN yüksek boyutta bozulur.
- **Karmaşıklık:** Naive sorgu $O(Nd)$; üretimde KD-Tree/Ball-Tree veya yaklaşık en yakın komşu (ANN: HNSW/IVF — vektör veritabanlarının temeli) gerekir.

---

## 4. Karar Ağaçları ve Topluluk (Ensemble) Yöntemleri

### 4.1 Karar Ağaçları (CART)

Uzayı eksenlere paralel hiperdikdörtgenlere bölen `if/else` ağacı kurar. Her bölünmede **safsızlığı (impurity)** en çok azaltan özellik/eşik seçilir:

- **Gini safsızlığı:** $G(S) = 1 - \sum_{k=1}^{K} p_k^2$
- **Entropi:** $H(S) = -\sum_{k=1}^{K} p_k \log_2 p_k$ (bilgi kazancı = üst entropi − ağırlıklı alt entropi)
- **Regresyon:** Alt düğümlerdeki MSE düşüşü.

Ölçekleme **gerektirmez**, ama sınırsız derinlikteki tek bir ağaç eğitim verisini neredeyse %100 ezberler (yüksek variance!).

### 4.2 Random Forest (Bagging) vs Gradient Boosting (XGBoost / LightGBM)

| Boyut | Random Forest (Bagging) | Gradient Boosting (XGBoost / LightGBM) |
| --- | --- | --- |
| **İnşa biçimi** | **Paralel**, birbirinden bağımsız derin ağaçlar | **Sıralı**, her yeni sığ ağaç önceki modelin **hatasını (residual / negatif gradyan)** düzeltir |
| **Örnekleme** | Satır bootstrap + her bölünmede rastgele özellik alt kümesi ($\sqrt{d}$) | Satır/sütun alt örnekleme + learning rate ($\eta$, shrinkage) |
| **Hedeflenen hata** | **Variance** (varyans) azaltma | **Bias** (yanlılık) azaltma (ve regularization ile variance kontrolü) |
| **Aşırı öğrenme riski** | Ağaç sayısı arttıkça genelde aşırı öğrenmez | Çok fazla iterasyon / büyük `lr` aşırı öğrenir → **early stopping** şart! |
| **Hız/mühendislik** | Kolay paralelleştirme, az hiperparametre | Histogram tabanlı bölme (**LightGBM** leaf-wise, **XGBoost** depth-wise + 2. derece Hessian kazancı) |

---

## 5. SVM (Support Vector Machine) ve Kernel Trick

SVM, iki sınıf arasındaki **marjı (en yakın noktalara olan boşluğu)** maksimize eden hiperdüzlemi arar:

$$\min_{\mathbf{w}, b, \xi} \; \frac{1}{2}\|\mathbf{w}\|^2 + C \sum_{i=1}^{N} \xi_i \quad \text{kısıt:} \; y_i(\mathbf{w}^\top \mathbf{x}_i + b) \ge 1 - \xi_i, \; \xi_i \ge 0$$

- **Destek vektörleri:** Marj sınırında veya ihlal bölgesinde kalan az sayıdaki kritik nokta (diğer noktalar silinse sınır değişmez!).
- **$C$ hiperparametresi:** Büyük $C$ = marj ihlaline sert ceza (daha dar marj, overfitting riski); küçük $C$ = daha geniş marj (underfitting riski).
- **Kernel Trick:** Veri doğrusal ayrılamıyorsa $\phi(\mathbf{x})$ ile yüksek boyutlu uzaya açıkça taşımak yerine yalnızca iç çarpımı hesaplayan bir çekirdek fonksiyonu kullanılır:
  - **RBF (Gauss) çekirdeği:** $K(\mathbf{x}, \mathbf{z}) = \exp(-\gamma \|\mathbf{x} - \mathbf{z}\|^2)$ (sonsuz boyutlu uzaya karşılık gelir!).
  - **Polinom çekirdeği:** $K(\mathbf{x}, \mathbf{z}) = (\mathbf{x}^\top \mathbf{z} + c)^d$.
- **Ölçek notu:** Kernel SVM eğitim maliyeti yaklaşık $O(N^2)$–$O(N^3)$'tür; $N > 100\text{K}$ için doğrusal SVM (`LinearSVC`), SGD veya ağaç toplulukları tercih edilir.

---

## 6. Değerlendirme Metrikleri: Accuracy Neden Tek Başına Yalandır?

İkili sınıflandırmada **Karmaşıklık Matrisi (Confusion Matrix)**:
- **TP** (Doğru Pozitif), **FP** (Yanlış Pozitif / Yanlış Alarm), **FN** (Yanlış Negatif / Kaçırılan), **TN** (Doğru Negatif).

| Metrik | Formül | Ne Zaman Kritik? |
| --- | --- | --- |
| **Accuracy** | $\frac{TP+TN}{TP+TN+FP+FN}$ | Yalnızca sınıflar dengeliyse! (%99 negatifte sabit `0` %99 verir) |
| **Precision (Kesinlik)** | $\frac{TP}{TP+FP}$ | Yanlış alarm pahalıysa (spam filtresi, üretimde otomatik engelleme) |
| **Recall (Duyarlılık)** | $\frac{TP}{TP+FN}$ | Kaçırmak pahalıysa (kanser taraması, siber saldırı/dolandırıcılık) |
| **$F_1$ Skoru** | $2 \cdot \frac{\text{Precision} \cdot \text{Recall}}{\text{Precision} + \text{Recall}}$ | İkisi arasında harmonik ortalama (dengesiz veride accuracy'den çok iyi) |
| **ROC-AUC** | TPR vs FPR eğrisi altı alan | Tüm eşiklerde sıralama kalitesi (dengeli/orta dengesiz veride) |
| **PR-AUC** | Precision vs Recall eğrisi altı alan | **Çok dengesiz** veride (örn. %0.5 dolandırıcılık) ROC-AUC aşırı iyimser kalır; **PR-AUC** kullan! |

Regresyonda: **MAE** (aykırı değerlere dayanıklı), **RMSE** (büyük hataları sert cezalandırır), **$R^2$** (açıklanan varyans oranı).

---

## 7. Çalışan Saf NumPy Implementasyonu (Doğrulanmış)

```python
import numpy as np

rng = np.random.default_rng(7)

# Sentetik ikili siniflandirma verisi (2 ozellik, ayrik 2 kume)
n_sinif = 120
X0 = rng.normal(loc=[-1.2, -0.8], scale=1.0, size=(n_sinif, 2))
X1 = rng.normal(loc=[1.2, 0.9], scale=1.0, size=(n_sinif, 2))
X = np.vstack([X0, X1])
y = np.array([0] * n_sinif + [1] * n_sinif, dtype=float)

# Karistir ve %75 egitim / %25 test bol (ozellik olcekleme YALNIZCA egitimde fit!)
perm = rng.permutation(len(X))
bol = int(0.75 * len(X))
tr, te = perm[:bol], perm[bol:]
mu = X[tr].mean(axis=0)
std = X[tr].std(axis=0) + 1e-8
X_tr = (X[tr] - mu) / std
X_te = (X[te] - mu) / std
y_tr, y_te = y[tr], y[te]

# 1. Lojistik Regresyon (NumPy gradyan inisi + L2)
def sigmoid(z: np.ndarray) -> np.ndarray:
    z = np.clip(z, -50.0, 50.0)
    return 1.0 / (1.0 + np.exp(-z))

w = np.zeros(2)
b = 0.0
lr, lam = 0.2, 0.01
for _ in range(300):
    p = sigmoid(X_tr @ w + b)
    grad_w = (X_tr.T @ (p - y_tr)) / len(y_tr) + lam * w
    grad_b = float(np.mean(p - y_tr))
    w -= lr * grad_w
    b -= lr * grad_b

prob_lr = sigmoid(X_te @ w + b)

# 2. KNN (k=5, vektorlestirilmis Oklid mesafesi)
def knn_olasilik(X_egitim, y_egitim, X_sorgu, k: int = 5) -> np.ndarray:
    fark = X_sorgu[:, None, :] - X_egitim[None, :, :]
    mesafe = np.sqrt(np.sum(fark ** 2, axis=-1))
    komsu_idx = np.argsort(mesafe, axis=1)[:, :k]
    return np.mean(y_egitim[komsu_idx], axis=1)

prob_knn = knn_olasilik(X_tr, y_tr, X_te, k=5)

# 3. Tek Seviye Gini Karar Kutugu (Decision Stump)
def gini(etiketler: np.ndarray) -> float:
    if len(etiketler) == 0:
        return 0.0
    p1 = float(np.mean(etiketler))
    return 1.0 - (p1 ** 2 + (1.0 - p1) ** 2)

en_iyi_gini, en_iyi_oz, en_iyi_esik = 1.0, 0, 0.0
for oz in range(X_tr.shape[1]):
    for esik in np.quantile(X_tr[:, oz], np.linspace(0.1, 0.9, 17)):
        sol = y_tr[X_tr[:, oz] <= esik]
        sag = y_tr[X_tr[:, oz] > esik]
        skor = (len(sol) * gini(sol) + len(sag) * gini(sag)) / len(y_tr)
        if skor < en_iyi_gini:
            en_iyi_gini, en_iyi_oz, en_iyi_esik = skor, oz, float(esik)

prob_stump = (X_te[:, en_iyi_oz] > en_iyi_esik).astype(float)

# 4. Metrikler: Precision, Recall, F1 ve ROC-AUC (siralamali Wilcoxon-Mann-Whitney)
def metrikler(y_gercek: np.ndarray, y_prob: np.ndarray, esik: float = 0.5) -> dict[str, float]:
    y_tah = (y_prob >= esik).astype(float)
    tp = float(np.sum((y_tah == 1) & (y_gercek == 1)))
    fp = float(np.sum((y_tah == 1) & (y_gercek == 0)))
    fn = float(np.sum((y_tah == 0) & (y_gercek == 1)))
    prec = tp / (tp + fp) if (tp + fp) > 0 else 0.0
    rec = tp / (tp + fn) if (tp + fn) > 0 else 0.0
    f1 = 2 * prec * rec / (prec + rec) if (prec + rec) > 0 else 0.0
    # ROC-AUC: pozitif orneklerin negatifleri gecme olasiligi
    poz = y_prob[y_gercek == 1]
    neg = y_prob[y_gercek == 0]
    auc = float(np.mean(poz[:, None] > neg[None, :]) + 0.5 * np.mean(poz[:, None] == neg[None, :]))
    return {"precision": prec, "recall": rec, "f1": f1, "roc_auc": auc}

for ad, probs in [
    ("Lojistik Reg.", prob_lr),
    ("KNN (k=5)", prob_knn),
    ("Gini Stump", prob_stump),
]:
    m = metrikler(y_te, probs)
    print(f"{ad:14s} | P={m['precision']:.3f} R={m['recall']:.3f} F1={m['f1']:.3f} ROC-AUC={m['roc_auc']:.3f}")
```

**Doğrulanmış Çıktı:**
```text
Lojistik Reg.  | P=1.000 R=0.919 F1=0.958 ROC-AUC=1.000
KNN (k=5)      | P=1.000 R=0.892 F1=0.943 ROC-AUC=0.976
Gini Stump     | P=0.968 R=0.811 F1=0.882 ROC-AUC=0.884
```

### Opsiyonel: Temiz `scikit-learn` Üretim Şablonu (Pipeline + Stratified CV)

*(Kurulum için önce sanal ortam oluşturun: `python -m venv .venv` ve ardından `pip install scikit-learn`. Bu ortamda `scikit-learn` kurulu olmadığından yalnızca sözdizimi `ast.parse` ile doğrulanmıştır.)*

```python
# Opsiyonel ornek: scikit-learn gerektirir (sanal ortam icinde kurun)
from sklearn.datasets import make_classification
from sklearn.ensemble import HistGradientBoostingClassifier, RandomForestClassifier
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import classification_report, roc_auc_score
from sklearn.model_selection import StratifiedKFold, cross_val_score, train_test_split
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.svm import SVC

X, y = make_classification(
    n_samples=1000, n_features=12, n_informative=6,
    weights=[0.85, 0.15], random_state=42,
)
X_tr, X_te, y_tr, y_te = train_test_split(
    X, y, test_size=0.2, stratify=y, random_state=42,
)

modeller = {
    "LogReg": make_pipeline(StandardScaler(), LogisticRegression(class_weight="balanced")),
    "SVM_RBF": make_pipeline(StandardScaler(), SVC(kernel="rbf", probability=True, class_weight="balanced")),
    "RandomForest": RandomForestClassifier(n_estimators=200, class_weight="balanced", random_state=42),
    "HistGBM": HistGradientBoostingClassifier(max_depth=5, learning_rate=0.05, random_state=42),
}

cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
for ad, pipe in modeller.items():
    skorlar = cross_val_score(pipe, X_tr, y_tr, cv=cv, scoring="roc_auc")
    pipe.fit(X_tr, y_tr)
    test_auc = roc_auc_score(y_te, pipe.predict_proba(X_te)[:, 1])
    print(f"{ad:14s} | CV AUC={skorlar.mean():.3f}±{skorlar.std():.3f} | Test AUC={test_auc:.3f}")

en_iyi = modeller["HistGBM"]
print(classification_report(y_te, en_iyi.predict(X_te), digits=3))
```

---

## 8. Mühendislik Ödünleşimleri ve Anti-Desenler

| Anti-Desen | Neden Tehlikeli? | Doğru Yaklaşım |
| --- | --- | --- |
| `StandardScaler`'ı `train_test_split` öncesinde çağırmak | **Veri sızıntısı (data leakage)** — şişirilmiş sahte CV skoru | Her zaman `Pipeline` içinde `fit` işlemini yalnızca eğitim katmanına uygula |
| Zaman serisi verisinde rastgele K-Fold kullanmak | Gelecekteki satırlarla geçmişi tahmin edersin! | `TimeSeriesSplit` / kronolojik bölme |
| Dengesiz veride accuracy optimizasyonu | Model azınlık sınıfını tamamen yok sayar | `stratify=y`, eşik ayarı, PR-AUC, F1, sınıf ağırlıkları |
| Özellik mühendisliği/temel model kurmadan doğrudan dev ağ eğitmek | Yüksek maliyet, yavaş iterasyon | Önce Lojistik Regresyon / LightGBM **baseline** kur, sonra karmaşıklaş |
| Yüksek olasılık eşiğinin `0.5` olmak zorunda olduğunu sanmak | Yanlış alarm ve kaçırma maliyetleri eşit değildir | İş maliyetine göre karar eşiğini doğrulama setinde optimize et |

---

## 9. Alıştırmalar ve Cevap Anahtarı

**Soru 1:** Bir dolandırıcılık tespit modelinin test setinde 9.900 meşru işlem ve 100 dolandırıcılık vardır. Sonuç: $TP=80, FN=20, FP=40, TN=9860$. Accuracy, Precision, Recall ve $F_1$'i hesaplayın. "Hiç dolandırıcılık yok" diyen aptal modelin Accuracy'si kaç olurdu?

**Soru 2:** `Random Forest` ve `Gradient Boosting` arasında "bias–variance" açısından hangisi esasen neyi düşürür?

**Soru 3:** `KNN` ve `SVM` ölçekleme isterken `Karar Ağaçları` neden istemez?

**Soru 4:** Bir **RBF-SVM**'de $\gamma$ (gamma) parametresi aşırı büyük seçilirse karar sınırı nasıl değişir?

### Cevap Anahtarı

1. **Cevap 1:**
   - $\text{Accuracy} = \frac{80+9860}{10000} = \mathbf{0.994}$ (%99.4).
   - $\text{Precision} = \frac{80}{80+40} = \frac{80}{120} \approx \mathbf{0.667}$ (%66.7).
   - $\text{Recall} = \frac{80}{80+20} = \mathbf{0.800}$ (%80.0).
   - $F_1 = 2 \cdot \frac{0.667 \times 0.800}{0.667 + 0.800} \approx \mathbf{0.727}$.
   - Sabit `0` (hiç dolandırıcılık yok) diyen aptal modelin Accuracy'si $\frac{9900}{10000} = \mathbf{0.990}$ (%99.0) olurdu! (Recall = 0!)
2. **Cevap 2:** **Random Forest** bağımsız derin ağaçların ortalamasını alarak esasen **variance**'ı düşürür. **Gradient Boosting** ise sıralı olarak önceki hatalara uyan sığ ağaçlar ekleyip esasen **bias**'ı düşürür (ve learning rate/regularization ile variance'ı kontrol eder).
3. **Cevap 3:** `KNN` ve `SVM` doğrudan **Öklid mesafesine / iç çarpıma** dayanır; büyük ölçekli özellikler mesafeyi domine eder. Karar ağaçları ise her özellik üzerinde yalnızca **sıralamaya ve tek-eksen eşik kıyaslamasına** ($x_j \le t$) bakar; monoton dönüşümlerden/ölçeklemeden etkilenmez.
4. **Cevap 4:** $K(\mathbf{x}, \mathbf{z}) = e^{-\gamma \|\mathbf{x}-\mathbf{z}\|^2}$ çok hızlı sıfıra düştüğü için her eğitim noktası yalnızca çok yakın çevresini etkiler. Karar sınırı eğitim noktalarının etrafında küçük "adalar" oluşturur → **aşırı öğrenme (high variance)**.

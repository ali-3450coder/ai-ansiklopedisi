---
id: "INT01"
baslik: "Yorumlanabilirlik: SHAP, LIME, Attention Sınırları ve Mechanistic Interpretability"
aliases:
  - "Explainable AI (XAI)"
  - "SHAP and LIME"
  - "Mechanistic Interpretability and Sparse Autoencoders"
katman: "GUVENLIK"
seviye: 4
tur: "modul"
durum: "aktif"
kritiklik: "ileri"
onkosul:
  - "[[M04-klasik-makine-ogrenmesi-gozetimli]]"
  - "[[D05-transformer-ve-attention-mimarisi]]"
cerceve: "genel"
kaynak: []
son_dogrulama: "2026-12-22"
tags:
  - "ai/xai"
  - "ai/yorumlanabilirlik"
  - "ai/shap-lime"
  - "ai/mechanistic"
---

# INT01 — Yorumlanabilirlik: SHAP, LIME ve Mechanistic Interpretability

**← Geri:** [[M04-klasik-makine-ogrenmesi-gozetimli|Gözetimli Makine Öğrenmesi]] · [[D05-transformer-ve-attention-mimarisi|Transformer ve Attention Mimarisi]] · [[G14-tespit-muhendisligi|G14 Tespit Mühendisliği]]
**→ İleri:** [[HUK01-ai-etik-hukuk-ve-yonetisim|HUK01 Etik, Hukuk ve Yönetişim]] · [[BM01-degerlendirme-benchmarklari-ve-llm-as-a-judge|BM01 Benchmarklar ve Eval]]

---

## 1. Sezgi: Kara Kutu Problemi Neden Önemli?

Klasik bir yazılım hatası (`if credit_score < 600: reject()`) satır satır okunabilir. Milyarlarca kayan noktalı ağırlıktan oluşan bir derin sinir ağı veya gradient boosting modeli ise bir **kara kutudur (*black box*)**: girdiyi alır, yüksek doğruluklu bir tahmin üretir, ama *"neden bu kararı verdi?"* sorusuna doğrudan cevap vermez.

Bir yazılım mühendisi için yorumlanabilirlik (XAI — *eXplainable AI*) üç somut nedenle gereklidir:
1. **Hata ayıklama (*Debugging*):** Model yanlış öğrenmiş kestirmeleri (*shortcut learning* — örn. röntgen görüntüsünde tümör yerine hastane etiketi okumayı) ortaya çıkarmak.
2. **Güvenlik ve Hizalama:** Gizli arka kapıları, önyargıları ve [[G14-tespit-muhendisligi|G14]]'te gördüğümüz *"reddetme yönü"* gibi iç mekanizmaları anlamak.
3. **Hukuk ve Regülasyon:** [[HUK01-ai-etik-hukuk-ve-yonetisim|EU AI Act ve KVKK/GDPR]] bağlamında kredi, sağlık veya işe alım kararlarını insana gerekçelendirmek.

### XAI Taksonomisi

```mermaid
graph TD
    X["Yorumlanabilirlik Yöntemleri"] --> I["İntrinsik (Doğal Şeffaf): Doğrusal regresyon, küçük karar ağacı"]
    X --> P["Post-hoc (Eğitim Sonrası)"]
    P --> G["Küresel (Global): Permutation importance, PDP, ortalama SHAP"]
    P --> L["Yerel (Local): LIME, SHAP (tek tahmin), Grad-CAM"]
    P --> M["Mekanistik (Mechanistic): Circuits, Induction Heads, Sparse Autoencoders (SAE)"]
```

---

## 2. LIME (*Local Interpretable Model-agnostic Explanations*)

**Sezgi:** Karmaşık bir eğri (*non-linear* karar sınırı) küresel olarak anlaşılmaz olabilir; ama tek bir noktanın hemen **çevresinde** düz bir doğruyla (*lineer model*) yakınsanabilir — tıpkı Dünya'nın yuvarlak olmasına rağmen durduğumuz sokağın düz görünmesi gibi.

### Nasıl Çalışır?
1. Açıklanacak örnek $x$'in etrafında rastgele **perturbasyonlar** (küçük bozulmalar / kelime gizleme / pikselleri maskeleme) $z'$ üretilir.
2. Kara kutu model $f$, bu bozulmuş örnekleri tahmin eder.
3. $x$'e yakın olanlara yüksek ağırlık veren bir yakınlık çekirdeği $\pi_x(z)$ kullanılır.
4. Bu ağırlıklı komşulukta basit, yorumlanabilir bir vekil model $g$ (örn. Ridge regresyon) eğitilir:

$$\xi(x) = \arg\min_{g \in \mathcal{G}} \; \mathcal{L}(f, g, \pi_x) + \Omega(g)$$

Burada $\mathcal{L}(f, g, \pi_x)$ sadakat kaybı (*fidelity*), $\Omega(g)$ ise karmaşıklık cezasıdır (az sayıda özellik seçilir).

### Güçlü Yönleri ve Sınırları
- **Güçlü:** Modelden bağımsızdır (*model-agnostic*); tablo, metin ve görüntüde çalışır; anlaşılması kolaydır.
- **Sınır:** **Kararsızlık (*instability*)** — farklı rastgele tohumlar veya çekirdek genişlikleri aynı örnek için farklı açıklamalar üretebilir. Ayrıca perturbasyon gerçekçi olmayan (*off-manifold*) örnekler yaratabilir.

---

## 3. SHAP (*SHapley Additive exPlanations*)

**Sezgi:** Oyun teorisindeki *Shapley değerleri*: Bir takım (özellikler kümesi $F$) birlikte bir ödül ($f(x)$ tahmini) kazanıyor. Her oyuncunun (özelliğin $i$) bu ödüle **adil katkısı**, oyuncunun dahil olduğu **tüm olası alt takımlara ($S$)** eklenmesinin yarattığı marjinal artışın ortalamasıdır.

### Tam Formül

$$\phi_i(f, x) = \sum_{S \subseteq F \setminus \{i\}} \frac{|S|!\,(|F| - |S| - 1)!}{|F|!} \Big[ f_x(S \cup \{i\}) - f_x(S) \Big]$$

Model tahmini, temel değer (*expected value*) $\phi_0 = \mathbb{E}[f(X)]$ ile Shapley katkılarının toplamı olarak ayrıştırılır:

$$f(x) = \phi_0 + \sum_{i=1}^{|F|} \phi_i$$

### Dört Aksiyomatik Garanti (SHAP'i LIME'dan ayıran)
1. **Yerel Doğruluk / Verimlilik (*Efficiency*):** $\sum_i \phi_i = f(x) - \phi_0$.
2. **Simetri (*Symmetry*):** Her alt kümede aynı marjinal katkıyı veren iki özellik eşit $\phi$ alır.
3. **Kukla (*Dummy*):** Tahmini hiç değiştirmeyen özelliğin katkısı $\phi_i = 0$'dır.
4. **Toplanabilirlik (*Additivity*):** Topluluk (*ensemble*) modellerinde katkılar tutarlı toplanır.

### Pratik Hesaplama Varyantları
- **Exact Shapley:** $2^{|F|}$ alt küme gerekir → üstel maliyet ($|F| > 15$ için pratik değildir).
- **TreeSHAP:** Karar ağaçları ve XGBoost/LightGBM için polinom zamanda **kesin** ve çok hızlı hesaplar.
- **KernelSHAP:** Modelden bağımsızdır; ağırlıklı doğrusal regresyonla Shapley değerlerini yakınsar.
- **DeepSHAP:** Derin ağlar için katman tabanlı hızlı yaklaşım.

---

## 4. Attention Görselleştirme Sınırları (*"Attention Is Not Explanation"*)

Yeni başlayan mühendislerin en yaygın yanılgısı, bir Transformer'daki *attention* ısı haritalarına bakıp *"model bu cevabı verirken şu kelimeye odaklandı, demek ki sebep o!"* demektir.

Literatürdeki kritik uyarılar (*Jain & Wallace, 2019* vb.):
1. **Önemli korelasyon ≠ nedensellik:** Yüksek attention ağırlığına sahip bir token, her zaman gradyan tabanlı etkiyle örtüşmez; attention ağırlıkları büyük ölçüde değiştirildiğinde (*adversarial attention*) bile model aynı tahmini üretebilir.
2. **Value ($V$) ve katman karıştırma:** $\text{Attention}(Q,K,V)$ sadece ağırlık değil, $V$ vektörlerinin büyüklüğüyle çarpılır. Derin katmanlarda (*residual stream* nedeniyle) token pozisyonu artık yalnızca o kelimeyi değil, önceki katmanların tümünden biriken bilgiyi taşır!
3. **Daha iyi alternatifler:** *Integrated Gradients*, *Attention Rollout / Flow* (çok katmanlı yol birleştirme) veya **nedensel müdahale** (*activation patching / causal tracing*).

---

## 5. Mechanistic Interpretability ve Sparse Autoencoders (SAE)

Klasik post-hoc yöntemler modeli dışarıdan dürtükler (*input → output*). **Mechanistic Interpretability** ise bir tersine mühendislik yaklaşımıdır: **derin sinir ağının içindeki algoritmaları ve devreleri (*circuits*) insan tarafından okunabilir şekilde deşifre etmek.**

### Temel Kavramlar
- **Çok-Anlamlı Nöronlar (*Polysemanticity*) & Süperpozisyon (*Superposition*):** Bir LLM, nöron sayısından (örn. $d_{\text{model}} = 4096$) **çok daha fazla** kavramı temsil etmek zorundadır. Çözüm olarak kavramları tek tek eksenlere değil, birbirine neredeyse dik (*almost orthogonal*) **yönlere** sıkıştırır (*superposition*). Sonuçta tek bir nöron hem "altın fiyatlarını", hem "HTML etiketlerini", hem "bir şiir kafiyesini" kodlayabilir!
- **Devreler (*Circuits*) & Induction Heads:** Transformer katmanlarında `[A][B] ... [A] → [B]` biçimindeki bağlam içi kopyalama/öğrenme davranışını üreten özel dikkat başlıkları çiftleridir (*in-context learning* motoru).

### Sparse Autoencoders (SAE): Süperpozisyonu Çözmek

Bir aktivasyon vektörü $h \in \mathbb{R}^{d}$ içine sıkışmış insan-anlaşılır kavramları ayrıştırmak için SAE, onu **çok daha geniş** ($m \gg d$, *overcomplete*) ama **seyrek** (*sparse*) bir gizli uzaya yansıtır:

```mermaid
graph LR
    H["Aktivasyon h ∈ R^d (süperpozisyonlu / yoğun)"] --> E["Encoder: z = ReLU(W_enc (h - b_dec) + b_enc) ∈ R^m (m >> d)"]
    E --> S["Seyreklik Kısıtı (L1 / TopK): yalnızca birkaç özellik aktif!"]
    S --> D["Decoder: h_hat = W_dec z + b_dec ∈ R^d"]
```

Kayıp fonksiyonu iki hedefi dengeler:
$$\mathcal{L}_{\text{SAE}} = \underbrace{\| h - \hat{h} \|_2^2}_{\text{Yeniden inşa hatası}} + \underbrace{\lambda \| z \|_1}_{\text{Seyreklik cezası (monosemantic özellikler)}}$$

*(Modern varyantlar L1 yerine doğrudan en büyük $k$ aktivasyonu tutan **TopK SAE** veya **Gated/JumpReLU SAE** kullanır.)*

### Güvenlik Uygulamaları
- **Monosemantic Özellik Keşfi:** Örneğin "güvenlik açığı kodu", "aldırmaya çalışma / injection", "reddetme (*refusal*)" gibi tekil kavramları izlemek (→ [[G14-tespit-muhendisligi|G14]]).
- **Feature Steering / Ablation:** Çıkarım sırasında belirli bir kavramın aktivasyonunu güçlendirmek veya bastırmak (örn. *sycophancy* — dalkavukluk özelliğini azaltma).
- **Sınırları:** SAE'ler yeniden inşa hatası (*reconstruction error*) bırakır, eğitilmeleri pahalıdır ve bulunan her özelliğin gerçekten nedensel rolü ayrıca *ablation* ile doğrulanmalıdır.

---

## 6. Doğrulanmış Python Örneği: Kesin Shapley Değeri ve Minimal SAE İleri Geçişi

```python
import itertools
import math
from typing import Callable, List, Sequence, Tuple
import numpy as np

def exact_shapley_values(
    model_fn: Callable[[Tuple[int, ...]], float],
    num_features: int,
) -> List[float]:
    """
    Küçük özellik sayısı için kesin Shapley değerlerini hesaplar.
    model_fn(mask): 1=özellik mevcut, 0=baseline/yok -> tahmin değeri.
    """
    phi = [0.0] * num_features
    n_fact = math.factorial(num_features)

    for i in range(num_features):
        others = [j for j in range(num_features) if j != i]
        for r in range(len(others) + 1):
            weight = math.factorial(r) * math.factorial(num_features - r - 1) / n_fact
            for subset in itertools.combinations(others, r):
                mask_without = [0] * num_features
                for j in subset:
                    mask_without[j] = 1
                mask_with = list(mask_without)
                mask_with[i] = 1
                marginal = model_fn(tuple(mask_with)) - model_fn(tuple(mask_without))
                phi[i] += weight * marginal
    return phi

def sae_forward_loss(
    h: np.ndarray,
    w_enc: np.ndarray,
    b_enc: np.ndarray,
    w_dec: np.ndarray,
    b_dec: np.ndarray,
    lam: float = 1e-2,
) -> Tuple[np.ndarray, np.ndarray, float]:
    """Tek katmanlı ReLU Sparse Autoencoder ileri geçişi ve kayıp hesabı."""
    h_centered = h - b_dec
    z = np.maximum(0.0, h_centered @ w_enc + b_enc)  # (batch, m), m >> d
    h_hat = z @ w_dec + b_dec                        # (batch, d)
    recon_loss = float(np.mean(np.sum((h - h_hat) ** 2, axis=-1)))
    l1_loss = float(lam * np.mean(np.sum(np.abs(z), axis=-1)))
    return z, h_hat, recon_loss + l1_loss

# Örnek doğrulama: f(x0, x1, x2) = 2*x0 + 3*x1 + 10*x0*x1 (x2 kukla özellik)
def toy_fn(mask: Tuple[int, ...]) -> float:
    x0, x1, _x2 = mask
    return 2.0 * x0 + 3.0 * x1 + 10.0 * x0 * x1

shap_vals = exact_shapley_values(toy_fn, 3)
# Beklenen: sum(shap_vals) == toy_fn((1,1,1)) - toy_fn((0,0,0)) == 15.0 ve shap_vals[2] == 0.0
```

---

## 7. Anti-Desenler ve Mühendislik Ödünleşimleri

- **Açıklama ≠ Doğruluk Garantisi:** Bir SHAP grafiğinin güzel görünmesi modelin gerçek dünyada nedensel olarak doğru olduğunu göstermez; yalnızca **modelin** hangi korelasyonu kullandığını gösterir.
- **LIME ile tek çalıştırmaya güvenmek:** Mutlaka birden çok rastgele tohumda kararlılık (*stability*) kontrolü yap.
- **Yalnızca attention haritasına güvenmek:** Açıklama olarak sunmadan önce gradyan veya nedensel müdahale (*patching*) ile doğrula.

---

## 8. Kavrama Egzersizleri (Cevaplı)

1. **Soru:** Yukarıdaki `toy_fn(x0, x1, x2) = 2*x0 + 3*x1 + 10*x0*x1` fonksiyonunda kesin Shapley değerleri nedir?
   - **Cevap:** $\phi_0 = 2 + 5 = 7{,}0$, $\phi_1 = 3 + 5 = 8{,}0$, $\phi_2 = 0{,}0$ (kukla özellik aksiyomu!). Toplam $7 + 8 + 0 = 15 = f(1,1,1) - f(0,0,0)$ (verimlilik aksiyomu!).
2. **Soru:** Neden tek bir LLM nöronuna bakıp "bu nöron sadece X kavramını temsil eder" demek genellikle yanlıştır?
   - **Cevap:** *Superposition* (süperpozisyon) nedeniyle model, nöron sayısından daha fazla kavramı neredeyse dik yönlere sıkıştırır; tek nöron birden fazla ilgisiz kavramda ateşlenir (*polysemanticity*).
3. **Soru:** Sparse Autoencoder'ın gizli katman boyutu $m$, neden girdi aktivasyon boyutu $d$'den **çok daha büyük** ($m \gg d$) seçilir?
   - **Cevap:** Geleneksel darboğaz autoencoder'lar bilgiyi sıkıştırır. SAE'nin amacı sıkıştırmak değil, sıkışmış (*superposed*) kavramları açarak her bir kavramı ayrı, seyrek ve tek-anlamlı (*monosemantic*) bir gizli birime yerleştirmektir (*overcomplete dictionary*).
4. **Soru:** Attention ağırlıklarına doğrudan "açıklama" denmesinin başlıca sınırı nedir?
   - **Cevap:** Attention sadece $V$ vektörlerinin karıştırma katsayısıdır; alternatif attention dağılımları benzer çıktılar üretebilir ve derin katmanlarda residual stream bilgiyi karıştırdığı için tek bir token pozisyonuna yapılan dikkat nedensel katkı anlamına gelmez.

---

## 9. Bağlantılar

- **Önkoşul:** [[M04-klasik-makine-ogrenmesi-gozetimli|Gözetimli ML]] · [[D05-transformer-ve-attention-mimarisi|Transformer ve Attention]]
- **İlgili:** [[G14-tespit-muhendisligi|G14 Tespit Mühendisliği]] · [[HUK01-ai-etik-hukuk-ve-yonetisim|HUK01 Etik, Hukuk ve Yönetişim]] · [[L03-hizalama-rlhf-dpo-grpo-ve-guvenli-egitim|Hizalama]]

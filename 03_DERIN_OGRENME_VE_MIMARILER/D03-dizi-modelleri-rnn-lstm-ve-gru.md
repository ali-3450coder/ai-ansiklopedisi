---
id: "D03"
baslik: "Dizi Modelleri: RNN, LSTM ve GRU"
aliases:
  - "Sequence Models"
  - "RNN, LSTM, GRU, Vanishing Gradient, Seq2Seq, Bahdanau Attention"
katman: "DL"
seviye: 2
tur: "modul"
durum: "aktif"
kritiklik: "standart"
onkosul:
  - "D01-yapay-sinir-aglari-ve-geri-yayilim"
cerceve: "genel"
kaynak:
  - "Hochreiter & Schmidhuber, Long Short-Term Memory (1997)"
  - "Cho et al., Learning Phrase Representations using RNN Encoder-Decoder (GRU, 2014)"
  - "Bahdanau, Cho & Bengio, Neural Machine Translation by Jointly Learning to Align and Translate (2014/2015)"
son_dogrulama: "2026-12-22"
tags:
  - "ai/DL"
  - "ai/dizi-modelleri"
---

# Dizi Modelleri: RNN, LSTM ve GRU

**← Önceki:** [[D01-yapay-sinir-aglari-ve-geri-yayilim|D01 Yapay Sinir Ağları]] · [[D02-cnn-ve-bilgisayarli-goru-mimarileri|D02 CNN]]
**→ Sonraki:** [[D05-transformer-ve-attention-mimarisi|D05 Transformer ve Attention]] · [[D06-yeni-nesil-mimariler-moe-ssm-ve-multimodal|D06 Mamba/SSM ve Yeni Nesil Mimariler]]

---

## 1. Sezgi: Sıra (Order) Önemli Olduğunda

*"Köpek adamı ısırdı"* ile *"Adam köpeği ısırdı"* aynı kelimeleri içerir ama anlamları zıttır. Sabit boyutlu MLP ve konvolüsyon ağları **değişken uzunluklu** ve **zaman/sıra bağımlı** verileri (metin, ses, sunucu log dizisi, sensör/borsa verisi) doğal olarak işleyemez.

**Tekrarlayan Sinir Ağı (RNN)** bir "gizli durum" ($\mathbf{h}_t$) belleği taşır ve her zaman adımında aynı ağırlık matrislerini paylaşarak günceller:

$$\mathbf{h}_t = \tanh(\mathbf{W}_{xh}\mathbf{x}_t + \mathbf{W}_{hh}\mathbf{h}_{t-1} + \mathbf{b}_h), \qquad \mathbf{y}_t = \mathbf{W}_{hy}\mathbf{h}_t + \mathbf{b}_y$$

```mermaid
flowchart LR
    X1["x_1"] --> H1["h_1"]
    X2["x_2"] --> H2["h_2"]
    X3["x_3"] --> H3["h_3"]
    H1 -->|"W_hh"| H2
    H2 -->|"W_hh"| H3
    H1 --> Y1["y_1"]
    H2 --> Y2["y_2"]
    H3 --> Y3["y_3"]
```

---

## 2. Temel Kriz: BPTT'de Gradyan Sönmesi ve Patlaması

RNN'i eğitmek için ağ zaman ekseninde açılır (**BPTT — Backpropagation Through Time**). $T$. adımdaki kaybın $1$. adımdaki gizli duruma göre gradyanı, aradaki Jacobian matrislerinin çarpımına dönüşür:

$$\frac{\partial \mathbf{h}_T}{\partial \mathbf{h}_1} = \prod_{t=2}^{T} \frac{\partial \mathbf{h}_t}{\partial \mathbf{h}_{t-1}} = \prod_{t=2}^{T} \text{diag}\!\big(1 - \mathbf{h}_t^2\big) \, \mathbf{W}_{hh}^\top$$

- **Gradyan Sönmesi (Vanishing):** En büyük tekil değer $< 1$ ise (ve `tanh'` $\le 1$ çarpanıyla!) 50–100 adım sonunda gradyan $0$'a yapışır. Ağ **uzun menzilli bağımlılığı unutur** (*"İstanbul'da doğdum... [40 kelime]... bu yüzden çok iyi ___ konuşuyorum."*).
- **Gradyan Patlaması (Exploding):** En büyük tekil değer $> 1$ ise gradyan $10^{20}$ gibi `NaN`'a fırlar.
  - **Pratik çözüm (Exploding için):** **Gradient Clipping** — `if ||g|| > threshold: g = g * (threshold / ||g||)`. (Vanishing için yetersizdir; mimari değişim gerekir!)

---

## 3. LSTM ve GRU: Kapılı Bellek Mimarisi

### 3.1 LSTM (Long Short-Term Memory — 1997)

LSTM, normal gizli durum $\mathbf{h}_t$ yanına **hücre durumu (cell state) $\mathbf{c}_t$** adlı **toplamsal (additive) bir bilgi otoyolu** ekler. Bu sayede gradyan çarpılmak yerine neredeyse kesintisiz akabilir! Üç kapı (`sigmoid` $\in (0,1)$) bilgi trafiğini denetler:

$$\begin{aligned}
\mathbf{f}_t &= \sigma(\mathbf{W}_f [\mathbf{h}_{t-1}, \mathbf{x}_t] + \mathbf{b}_f) & &\text{(Unutma kapısı: geçmişten neyi sil?)} \\
\mathbf{i}_t &= \sigma(\mathbf{W}_i [\mathbf{h}_{t-1}, \mathbf{x}_t] + \mathbf{b}_i) & &\text{(Giriş kapısı: hangi yeni bilgiyi yaz?)} \\
\tilde{\mathbf{c}}_t &= \tanh(\mathbf{W}_c [\mathbf{h}_{t-1}, \mathbf{x}_t] + \mathbf{b}_c) & &\text{(Aday bilgi)} \\
\mathbf{c}_t &= \mathbf{f}_t \odot \mathbf{c}_{t-1} + \mathbf{i}_t \odot \tilde{\mathbf{c}}_t & &\text{(Hücre durumu: TOPLAMSAL otoyol!)} \\
\mathbf{o}_t &= \sigma(\mathbf{W}_o [\mathbf{h}_{t-1}, \mathbf{x}_t] + \mathbf{b}_o) & &\text{(Çıkış kapısı: dışarı neyi aç?)} \\
\mathbf{h}_t &= \mathbf{o}_t \odot \tanh(\mathbf{c}_t) & &\text{(Gizli çıktı)}
\end{aligned}$$

### 3.2 GRU (Gated Recurrent Unit — 2014)

**GRU**, LSTM'i sadeleştirir: ayrı $\mathbf{c}_t$ yoktur, **2 kapı** kullanır — **Update kapısı** ($\mathbf{z}_t$, unutma ve girişi birleştirir) ve **Reset kapısı** ($\mathbf{r}_t$).

$$\begin{aligned}
\mathbf{z}_t &= \sigma(\mathbf{W}_z [\mathbf{h}_{t-1}, \mathbf{x}_t]), \qquad \mathbf{r}_t = \sigma(\mathbf{W}_r [\mathbf{h}_{t-1}, \mathbf{x}_t]) \\
\tilde{\mathbf{h}}_t &= \tanh(\mathbf{W}[\mathbf{r}_t \odot \mathbf{h}_{t-1}, \mathbf{x}_t]) \\
\mathbf{h}_t &= (1 - \mathbf{z}_t) \odot \mathbf{h}_{t-1} + \mathbf{z}_t \odot \tilde{\mathbf{h}}_t
\end{aligned}$$

**Pratik fark:** GRU yaklaşık **%25 daha az parametre** kullanır ve küçük/orta veri setlerinde sıklıkla LSTM kadar iyi veya daha hızlı eğitilir.

---

## 4. RNN/LSTM vs Transformer (`R01 §1.4` Genişletilmiş)

`R01 §1.4`'ün vurguladığı temel tarihsel dönüm noktası: 2017'deki *"Attention is All You Need"* makalesi öncesinde RNN/LSTM metni **sırayla, kelime kelime** okurdu — bu hem **yavaştı** (GPU'yu tam kullanamıyordu) hem de **uzun bağlamı unutkandı**. Transformer ise **tüm token'lara aynı anda paralel** bakar ve ilişkileri `attention` ile doğrudan kurar.

| Boyut | RNN / LSTM / GRU | Transformer ([[D05-transformer-ve-attention-mimarisi\|D05]]) |
| --- | --- | --- |
| **Eğitim paralelliği** | **Zayıf:** $h_t$, $h_{t-1}$'i bekler ($O(T)$ sıralı adım) | **Mükemmel:** Eğitimde tüm dizi paralel işlenir ($O(1)$ derinlik) |
| **Maks. bilgi yolu uzunluğu** | $O(T)$ (uzun mesafede bilgi sıkışıp kaybolur) | $O(1)$ (her token her token'a doğrudan bakar) |
| **Eğitim karmaşıklığı (katman)** | $O(T \cdot d^2)$ | $O(T^2 \cdot d + T \cdot d^2)$ (kısa/orta $T$'de GPU'da çok hızlı!) |
| **Çıkarım bellek durumu** | **$O(1)$** sabit gizli durum (akış verisinde dev avantaj!) | **$O(T)$** KV Cache (bağlam uzadıkça büyür!) |
| **Doğal kullanım yeri** | Gömülü/IoT akış, çok düşük bellekli zaman serisi | LLM'ler, çeviri, kod, modern multimodal sistemler |

*(Modern dönüş: [[D06-yeni-nesil-mimariler-moe-ssm-ve-multimodal|D06 Mamba / SSM]] mimarileri, RNN'in $O(1)$ bellekli akış hızını ve Transformer'ın paralel eğitimini birleştirmeye çalışır!)*

---

## 5. Seq2Seq ve Bahdanau Attention Köprüsü

Klasik makine çevirisinde **Encoder–Decoder (Seq2Seq)** mimarisi tüm kaynak cümleyi **tek bir sabit boyutlu bağlam vektörüne ($\mathbf{c} = \mathbf{h}_T$)** sıkıştırmaya çalışıyordu. 5 kelimelik cümlede çalışan bu **bilgi darboğazı**, 40 kelimelik cümlede çöktü.

**Bahdanau Attention (2014/2015)** çözüm fikri tarihsel olarak Transformer'a doğrudan kapı açtı:
- Decoder her çıktı kelimesi $t$'yi üretirken yalnızca son $\mathbf{h}_T$'ye değil, **encoder'ın tüm ara durumlarına** ($\mathbf{h}_1, \dots, \mathbf{h}_S$) bakıp dinamik bir ağırlıklı ortalama $\mathbf{c}_t = \sum_{j=1}^S \alpha_{tj} \mathbf{h}_j$ hesaplar!
- Burada $\alpha_{tj} = \text{softmax}(e_{tj})$ hizalama skorlarıdır — yani modern `Q/K/V` mekanizmasının doğrudan atasıdır!

---

## 6. Çalışan NumPy Laboratuvarı: RNN Gradyan Sönmesi vs LSTM Otoyolu

Aşağıdaki deney, 30 zaman adımlı bir dizide `h_30`'un `h_1`'e göre gradyan normunu **Vanilla RNN** ile **LSTM hücre durumu ($\mathbf{c}_t$)** arasında ölçer ve Gradient Clipping'i gösterir.

```python
import numpy as np

rng = np.random.default_rng(7)
T = 30
d = 8

# 1. Vanilla RNN BPTT gradyan normu
# (tanh'li W_hh spektral norm < 1 -> sonme; doygunlasmayan/lineer-ReLU rejimde > 1 -> patlama)
def rnn_grad_orani(olcek: float, adim: int = T, lineer: bool = False) -> float:
    r_yerel = np.random.default_rng(7)
    W_hh = r_yerel.normal(0.0, 1.0, size=(d, d))
    # Spektral normu (en buyuk tekil degeri) kontrollu ayarla
    en_buyuk_s = np.linalg.svd(W_hh, compute_uv=False)[0]
    W_hh = W_hh * (olcek / en_buyuk_s)
    h = np.zeros(d)
    hs = []
    for _ in range(adim):
        x = r_yerel.normal(0.0, 0.4, size=d)
        h = (W_hh @ h + x) if lineer else np.tanh(W_hh @ h + x)
        hs.append(h)
    # Geri gecis: dh_T / dh_0
    grad = np.ones(d)
    grad_0_norm = float(np.linalg.norm(grad))
    for t in reversed(range(adim)):
        if lineer:
            grad = W_hh.T @ grad
        else:
            grad = W_hh.T @ (grad * (1.0 - hs[t] ** 2))
    return float(np.linalg.norm(grad)) / grad_0_norm

print(f"Vanilla RNN tanh (olcek=0.8)   grad orani (T={T}): {rnn_grad_orani(0.8):.2e}  (sonme!)")
print(f"Vanilla RNN lineer (olcek=1.5) grad orani (T={T}): {rnn_grad_orani(1.5, lineer=True):.2e}  (patlama!)")

# 2. LSTM Hucre Durumu (c_t) Otoyolu: unutma kapisi acik (f_t ≈ 0.95)
def sigmoid(z: np.ndarray) -> np.ndarray:
    return 1.0 / (1.0 + np.exp(-np.clip(z, -50.0, 50.0)))

f_kapi = np.full(d, 0.95)  # b_f pozitif baslatildiginda unutma kapisi acik kalir
grad_c = np.ones(d)
c_bas_norm = float(np.linalg.norm(grad_c))
for _ in range(T):
    grad_c = grad_c * f_kapi
print(f"LSTM cell (f=0.95)       grad orani (T={T}): {float(np.linalg.norm(grad_c)) / c_bas_norm:.4f}  (canli!)")

# 3. Gradient Clipping yardimcisi
def clip_grad_norm(grad: np.ndarray, max_norm: float = 1.0) -> np.ndarray:
    norm = float(np.linalg.norm(grad))
    if norm > max_norm:
        return grad * (max_norm / (norm + 1e-12))
    return grad

patlayan = np.array([300.0, 400.0])
kirpilmis = clip_grad_norm(patlayan, max_norm=1.0)
print(f"Clipping oncesi norm={np.linalg.norm(patlayan):.1f} -> sonrasi norm={np.linalg.norm(kirpilmis):.2f}, yon={np.round(kirpilmis, 2)}")

# 4. Bahdanau Attention benzeri basit hizalama (4 encoder adimi, d=3)
H_enc = np.array([
    [1.0, 0.0, 0.2],  # "The"
    [0.1, 1.0, 0.9],  # "cat"
    [0.8, 0.1, 0.0],  # "ate"
    [0.0, 0.2, 1.0],  # "fish"
])
s_dec = np.array([0.0, 0.9, 0.8])  # decoder "kedi" benzeri bir ozne ariyor
skorlar = H_enc @ s_dec
e = np.exp(skorlar - np.max(skorlar))
alfa = e / e.sum()
baglam = alfa @ H_enc
print("Bahdanau agirliklari:", np.round(alfa, 3), "| baglam vektoru:", np.round(baglam, 3))
```

**Doğrulanmış Çıktı:**
```text
Vanilla RNN tanh (olcek=0.8)   grad orani (T=30): 1.51e-08  (sonme!)
Vanilla RNN lineer (olcek=1.5) grad orani (T=30): 3.61e+02  (patlama!)
LSTM cell (f=0.95)       grad orani (T=30): 0.2146  (canli!)
Clipping oncesi norm=500.0 -> sonrasi norm=1.00, yon=[0.6 0.8]
Bahdanau agirliklari: [0.118 0.506 0.11  0.267] | baglam vektoru: [0.256 0.57  0.746]
```

*(Fark çarpıcı: 30 adımda `tanh`'lı Vanilla RNN gradyanı `1.51e-08`'e çökerken ve doygunlaşmayan/ReLU-aktif rejimde `361×` patlarken, LSTM hücre otoyolu `0.2146` seviyesinde canlı kalmıştır!)*

---

## 7. Mühendislik Ödünleşimleri ve Anti-Desenler

| Anti-Desen | Neden Hatalı? | Doğru Yaklaşım |
| --- | --- | --- |
| LSTM unutma kapısı bias'ını `0` ile başlatmak | Başlangıçta $\sigma(0)=0.5$ → her adımda belleğin yarısı silinir | `b_f = 1.0` (veya `+1..+2`) başlat; başlangıçta bilgiyi koru |
| Gradient clipping'in vanishing gradient'i çözeceğini sanmak | Clipping yalnızca büyük gradyanı keser, küçüğünü büyütmez | LSTM/GRU, residual bağlantılar veya Transformer kullan |
| Değişken uzunluklu batch'te padding token'larını maskelemeden işlemek | Padding sıfırları gizli durumu ve kaybı kirletir | `pack_padded_sequence` / attention maskesi uygula |
| Geleceği görmemesi gereken zaman serisinde Bidirectional RNN kullanmak | Gelecekten geçmişe **veri sızıntısı (data leakage)**! | Gerçek zamanlı/tahmin görevlerinde yalnızca tek yönlü (causal) model |

---

## 8. Alıştırmalar ve Cevap Anahtarı

**Soru 1:** `GRU` ile `LSTM` arasındaki temel mimari fark nedir? Hangi durumda `GRU` tercih edilebilir?

**Soru 2:** `R01 §1.4` perspektifinden: RNN eğitimi neden GPU'larda Transformer'a kıyasla verimsizdir?

**Soru 3:** LSTM unutma kapısının ($\mathbf{f}_t$) tüm değerleri `1.0` ve giriş kapısının ($\mathbf{i}_t$) tüm değerleri `0.0` olursa hücre durumu $\mathbf{c}_t$ nasıl davranır?

**Soru 4:** Bahdanau Attention, klasik Seq2Seq'in hangi yapısal darboğazını çözer?

### Cevap Anahtarı

1. **Cevap 1:** LSTM ayrı bir hücre durumu $\mathbf{c}_t$ ve **3 kapı** (forget, input, output) kullanır. GRU ise $\mathbf{c}_t$ ile $\mathbf{h}_t$'yi birleştirir ve **2 kapı** (update, reset) kullanır. Daha az parametresi (~%25) olduğu için küçük/orta veri setlerinde, düşük gecikme kısıtında veya aşırı öğrenme riskinde GRU iyi bir ilk tercihtir.
2. **Cevap 2:** RNN'de $t$. adımın gizli durumu $\mathbf{h}_t$, $(t-1)$. adımın çıktısı $\mathbf{h}_{t-1}$'e **sıralı bağımlıdır**. Bu nedenle dizi uzunluğu boyunca paralelleştirme yapılamaz; GPU çekirdekleri atıl kalır. Transformer'da eğitim sırasında tüm token'ların dikkat skorları tek matris çarpımıyla paralel hesaplanır.
3. **Cevap 3:** $\mathbf{c}_t = 1 \cdot \mathbf{c}_{t-1} + 0 \cdot \tilde{\mathbf{c}}_t = \mathbf{c}_{t-1}$. Hücre durumu **hiç kayıp olmadan** geçmiş bilgiyi bir sonraki adıma taşır ve gradyan `1.0` çarpanıyla geri akar!
4. **Cevap 4:** Kaynak cümlenin uzunluğu ne olursa olsun tüm anlamını **tek bir sabit boyutlu vektöre ($\mathbf{h}_T$)** sıkıştırma darboğazını çözer; decoder her adımda tüm kaynak adımlarına dinamik ağırlıklarla erişir.

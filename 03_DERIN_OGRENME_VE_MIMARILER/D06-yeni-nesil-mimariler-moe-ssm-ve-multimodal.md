---
id: "D06"
baslik: "Yeni Nesil Mimariler: MoE, SSM ve Multimodal"
aliases:
  - "Next-Gen Architectures"
  - "Mixture of Experts, Mamba, SSM, ViT, CLIP, VLM, Whisper, ASR, TTS, Computer Use, World Models"
katman: "DL"
seviye: 4
tur: "modul"
durum: "aktif"
kritiklik: "ileri"
onkosul:
  - "D02-cnn-ve-bilgisayarli-goru-mimarileri"
  - "D04-uretici-modeller-vae-gan-ve-difuzyon"
  - "D05-transformer-ve-attention-mimarisi"
cerceve: "genel"
kaynak:
  - "Shazeer et al., Outrageously Large Neural Networks (MoE, 2017); Fedus et al., Switch Transformer (2021)"
  - "Gu & Dao, Mamba: Linear-Time Sequence Modeling with Selective State Spaces (2023)"
  - "Radford et al., CLIP (2021); Radford et al., Whisper (2022)"
son_dogrulama: "2026-12-22"
tags:
  - "ai/DL"
  - "ai/yeni-nesil-mimariler"
  - "ai/multimodal"
---

# Yeni Nesil Mimariler: MoE, SSM ve Multimodal

**← Önceki:** [[D02-cnn-ve-bilgisayarli-goru-mimarileri|D02 CNN ve ViT]] · [[D04-uretici-modeller-vae-gan-ve-difuzyon|D04 Üretici Modeller]] · [[D05-transformer-ve-attention-mimarisi|D05 Transformer ve Attention]]

---

## 1. Sezgi: Yoğun (Dense) Transformer'ın İki Duvarını Aşmak

Standart yoğun Transformer iki yapısal duvara çarpar:
1. **Parametre = Hesaplama Bağımlılığı:** Modeli büyütüp daha fazla bilgi depolamak istediğinizde **her token için her parametreyi** çalıştırmak zorunda kalırsınız → **Çözüm: MoE (Mixture of Experts)** — dev kapasite, düşük aktif FLOP!
2. **$O(T^2)$ Bağlam ve Büyüyen KV Cache:** 1M+ token uzunluğunda ses, video veya kod deposu işlemek çok pahalılaşır → **Çözüm: SSM / Mamba** ve hibrit mimariler — eğitimde paralel, çıkarımda $O(1)$ sabit durum!
3. **Tek Modlu Sınır:** Gerçek dünya yalnızca metin değil; görüntü, ses, video ve GUI eylemidir → **Çözüm: ViT, CLIP, VLM, Whisper/TTS, Computer Use ve World Models**.

```mermaid
flowchart TD
    T["Yogun Transformer\n(O(T^2), tum parametre aktif)"] --> MOE["MoE (Seyrek Uzmanlar)\nBuyuk bilgi, kucuk aktif FLOP"]
    T --> SSM["SSM / Mamba\nO(T) zaman, O(1) bellek"]
    T --> MM["Multimodal Birlestirme\nMetin + Goruntu + Ses + Eylem"]
    MOE --> HYB["2025-2026 Hibrit Sistemler\n(Orn. early-fusion MoE, SSM+Attn)"]
    SSM --> HYB
    MM --> HYB
```

---

## 2. Mixture of Experts (MoE)

### 2.1 Seyrek Yönlendirme (Sparse Routing)

Bir Transformer bloğunun en ağır kısmı olan FFN (MLP) katmanı, $E$ adet bağımsız **uzman (expert)** FFN ile değiştirilir. Her token için hafif bir **yönlendirici (router / gating)** ağ en yüksek skorlu **$k$ uzmanı** (genelde $k=1$ veya $k=2$) seçer:

$$\mathbf{y} = \sum_{i \in \text{Top-}k(G(\mathbf{x}))} \tilde{G}_i(\mathbf{x}) \, E_i(\mathbf{x}), \qquad G(\mathbf{x}) = \text{softmax}(\mathbf{x}\mathbf{W}_g)$$

- **Çekirdek kazanç:** Toplam parametre sayısı ör. `400B` olsa da her token için yalnızca ör. `17B–40B` parametre aktif olur → çıkarım maliyeti küçük yoğun modele yakın, bilgi kapasitesi dev modele yakındır!
- **Shared Experts (Paylaşılan Uzmanlar):** Modern MoE'lerde her token'ın zorunlu olarak geçtiği 1–2 "genel bilgi" uzmanı + yönlendirilen uzmanlar birleştirilir (gereksiz bilgi tekrarını önler).

### 2.2 Yük Dengeleme (Load Balancing) Sorunu

Hiç kısıt yoksa yönlendirici **zengin daha zengin olur** çökmesine (**routing collapse**) girer: tüm token'lar 1–2 uzmana yığılır, diğer uzmanlar hiç eğitilmez ve GPU'lar dengesiz bekler.

**Auxiliary Load Balancing Loss** (Switch Transformer tarzı): Her uzman için token atama kesri $f_i$ ile ortalama yönlendirici olasılığı $P_i$'nin iç çarpımı cezalandırılır:

$$\mathcal{L}_{\text{aux}} = \alpha \cdot E \sum_{i=1}^{E} f_i \cdot P_i$$

Bu terim tüm uzmanlar eşit kullanıldığında ($\forall i, f_i = P_i = 1/E$) minimum değeri $\alpha$'ya ulaşır! *(Not: **Auxiliary-loss-free** dinamik bias dengeleme stratejileri de modern MoE'lerde gradyan kirliliğini azaltmak için kullanılmaktadır.)*

> **Doğrulanmış Güncel Örnekler (bkz. [[S03-model-surum-ve-protokol-referansi|S03]]):**
> - **Meta Llama 4** (Scout & Maverick, **5 Nisan 2025**): Doğal çok modlu (**early-fusion**) **MoE** mimarisi, yüksek bağlam penceresi.
> - **Alibaba Qwen 3** (**28–29 Nisan 2025**): Hem yoğun (dense) hem **MoE** varyantlarında tek modelde "düşünen / düşünmeyen" hibrit mod.
> - **Ödünleşim:** MoE düşük FLOP ister ama **tüm uzman ağırlıkları VRAM'de tutulmalıdır**! Dolayısıyla küçük VRAM'li tek GPU'da bellek darboğazı yaratır.

---

## 3. State Space Models (SSM) ve Mamba

### 3.1 Klasik Durum Uzayı Modeli ve Ayrıklaştırma

Kontrol teorisinden gelen doğrusal SSM, bir $x(t)$ girdisini gizli durum $h(t)$ üzerinden $y(t)$ çıktısına eşler:

$$h'(t) = \mathbf{A}h(t) + \mathbf{B}x(t), \qquad y(t) = \mathbf{C}h(t)$$

Adım boyutu $\Delta$ ile ayrıklaştırıldığında (**ZOH — Zero-Order Hold**) iki eşdeğer görünüm elde edilir:
- **Tekrarlayan (RNN) görünümü (Çıkarım):** $h_t = \bar{\mathbf{A}} h_{t-1} + \bar{\mathbf{B}} x_t$, $y_t = \mathbf{C} h_t$ → **token başına $O(1)$ bellek ve $O(1)$ zaman!**
- **Konvolüsyon görünümü (Eğitim):** Sabit $\bar{\mathbf{A}}, \bar{\mathbf{B}}, \mathbf{C}$ ile tüm dizi paralel konvolüsyon (FFT) olarak eğitilebilir!

### 3.2 Mamba (S6): Seçici (Selective) SSM

Klasik SSM'lerin sorunu $\mathbf{A}, \mathbf{B}, \mathbf{C}$'nin **girdiden bağımsız (zamana göre sabit)** olmasıydı; bu yüzden önemli bir anahtar kelimeyi saklayıp gereksiz dolgu token'ını yok sayma ("copying / selective recall") konusunda zayıftı.

**Mamba (Gu & Dao, 2023)** çığır açan değişikliği yaptı: $\mathbf{B}_t, \mathbf{C}_t, \Delta_t$ matrislerini **doğrudan anlık girdi $x_t$'nin fonksiyonu** hâline getirdi! Paralel FFT konvolüsyonu artık kullanılamasa da **donanım-duyarlı paralel tarama (hardware-aware parallel scan — SRAM'de)** sayesinde eğitim yine hızlı ve bellek kullanımı doğrusal kaldı.

| Özellik | Transformer (Attention) | Mamba / SSM |
| --- | --- | --- |
| **Eğitim karmaşıklığı** | $O(T^2 d)$ | **$O(T d)$** |
| **Decode bellek (durum)** | **$O(T)$** KV Cache (büyür!) | **$O(1)$** sabit durum |
| **Birebir kopyalama / tam hatırlama** | **Mükemmel** (her eski token'a tam erişim) | Sınırlı (sabit durum sıkıştırması!) |
| **Pratik çözüm** | Uzun bağlam için FlashAttn/GQA | **Hibrit mimariler:** Ör. çoğu katman SSM + aralarda birkaç Attention katmanı! |

---

## 4. Çok Modlu Mimariler: ViT, CLIP, VLM

### 4.1 CLIP (Kontrastif Görsel–Metin Öğrenme, 2021)

**CLIP**, 400 milyon civarı `(görüntü, açıklama)` çiftiyle bir **görüntü kodlayıcı (ViT/ResNet)** ve bir **metin kodlayıcıyı (Transformer)** **ortak bir embedding uzayına** hizalar. Batch içindeki $N$ çift için $N \times N$ kosinüs benzerliği matrisi kurulur:
- **Köşegen ($i = j$):** Eşleşen doğru çiftler → benzerlik **büyütülür**.
- **Köşegen dışı ($i \neq j$):** Yanlış çiftler → benzerlik **küçültülür**.
- Kayıp: **Simetrik Cross-Entropy (InfoNCE)** = $\frac{1}{2}\big(\text{CE}_{\text{img}\to\text{txt}} + \text{CE}_{\text{txt}\to\text{img}}\big)$.
- **Sonuç:** Hiç yeniden eğitilmeden sıfır-atış (**zero-shot**) sınıflandırma ve metinle görsel arama!

### 4.2 VLM (Vision-Language Models)

İki ana entegrasyon yolu vardır:
1. **Modüler / Late-Fusion (Adaptör):** Ön-eğitilmiş ViT görsel yamaları çıkarır → küçük bir MLP/Q-Former projektörü bunları LLM token uzayına eşler → LLM birlikte okur.
2. **Early-Fusion (Doğal Çok Modlu):** Metin, görsel yamalar ve ses token'ları **ilk günden** aynı Transformer/MoE omurgasında birlikte eğitilir (ör. Meta Llama 4 ailesi).

> **Güvenlik Uyarısı:** Görseller de bağlama token olarak girdiği için **görsel prompt injection** mümkündür! Örneğin bir ekran görüntüsü veya PDF sayfasına düşük kontrastlı/minik yazıyla gizlenmiş kötü niyetli talimatlar VLM'in attention'ı tarafından normal komut gibi işlenebilir.

---

## 5. Ses Modelleri: ASR / Whisper, TTS ve STT

- **STT / ASR (Automatic Speech Recognition):** Ham ses dalgası 16 kHz örneklenir → STFT ile **log-Mel spektrogramına** (2B zaman-frekans görüntüsü!) çevrilir → **Whisper** gibi Encoder–Decoder Transformer'lar bu spektrogramı doğrudan alt-kelime token'larına dönüştürür (çok dilli eğitimle gürültü ve aksan dayanıklılığı).
- **TTS (Text-to-Speech):** Modern nöral TTS sistemleri metni akustik/semantik codec token'larına çevirip (autoregressive Transformer veya difüzyon/flow-matching) bir vocoder ile ses dalgasına sentezler.
- **Gerçek Zamanlı Çift Yönlü Ses:** Eski boru hattı (`STT → LLM → TTS`) yüksek gecikme (1–3 sn) ve tonlama kaybı yaratır. Yeni nesil yerel ses modelleri sesi doğrudan token/akış olarak alıp ton, kesilme (barge-in) ve çeviriyi düşük gecikmeyle yürütür.

---

## 6. Computer Use ve World Models

- **Computer Use (Bilgisayar Kullanımı Ajanları):** Model, API yerine insan gibi **ekran görüntüsü** görür (VLM) ve düşük seviyeli **fare tıklaması `(x, y)`, klavye yazımı, kaydırma** eylemleri döndürür.
  - **Kritik güvenlik sınırı:** GUI üzerinden çalışan ajanlar, klasik API/RBAC izinlerini baypas edip tarayıcı/masaüstündeki her şeye erişebilir. Mutlaka **izole sandbox/VM**, en az yetkili hesap ve hassas adımlarda **insan onayı (HITL)** zorunludur!
- **World Models (Dünya Modelleri):** Yalnızca metin tahmin etmek yerine bir ortamın **fiziksel ve nedensel geçiş dinamiğini** $P(s_{t+1} \mid s_t, a_t)$ latent uzayda veya sürekli video/3B simülasyon olarak öğrenir. Robotik planlama, otonom sürüş simülasyonu ve etkileşimli ortam üretiminde kullanılır.

---

## 7. Çalışan NumPy Laboratuvarı: MoE Router + Mamba SSM vs Attention Ölçek + CLIP InfoNCE

```python
import numpy as np

rng = np.random.default_rng(2026)

def softmax(x: np.ndarray) -> np.ndarray:
    e = np.exp(x - np.max(x, axis=-1, keepdims=True))
    return e / e.sum(axis=-1, keepdims=True)

# --- 1. MoE Top-2 Routing ve Load Balancing Loss ---
N_token, d, E, top_k = 64, 16, 4, 2
X_tok = rng.normal(size=(N_token, d))
W_gate = rng.normal(0.0, 0.3, size=(d, E))

logits = X_tok @ W_gate
probs = softmax(logits)
# Her token icin en yuksek k=2 uzmani sec
secim_idx = np.argsort(probs, axis=-1)[:, -top_k:]
kullanim_sayaci = np.bincount(secim_idx.ravel(), minlength=E)
f = kullanim_sayaci / (N_token * top_k)   # gercek atama orani (toplami 1)
P = probs.mean(axis=0)                   # ortalama router olasiligi
aux_loss = float(E * np.sum(f * P))      # dengeli dagilimda ideal alt sinir ~ 1.0
print("MoE uzman yuk dagilimi (adet):", kullanim_sayaci.tolist())
print(f"MoE f={np.round(f, 3)} | aux_loss={aux_loss:.4f} (ideal dengeli=1.0000)")

# --- 2. Mamba/SSM O(1) Durumlu Adimlama ve Attention O(T^2) Olcek Karsilastirmasi ---
T, d_state = 8, 4
A_bar = np.diag(np.array([0.9, 0.8, 0.5, 0.95]))  # kararli (|eig| < 1)
B_bar = np.array([[0.2], [0.5], [1.0], [0.1]])
C_vec = np.array([0.3, 0.7, 0.2, 0.9])
x_seq = np.array([1.0, 0.0, 0.0, 0.5, 0.0, 0.0, 0.0, 0.2])

h = np.zeros((d_state, 1))
y_cikti = []
for xt in x_seq:
    h = A_bar @ h + B_bar * xt
    y_cikti.append(float((C_vec @ h).item()))
print("SSM ciktisi (T=8):", np.round(y_cikti, 3))

# Teorik goreli katman FLOP / skor matrisi orani (d_model=4096, d_state=16)
d_model = 4096
for seq_len in [2048, 32768, 131072]:
    attn_matris_eleman = seq_len ** 2           # tek baslik icin T^2
    ssm_durum_eleman = seq_len * 16             # O(T * d_state)
    print(f"T={seq_len:6d} | Attention T^2={attn_matris_eleman:>14,} | SSM T*16={ssm_durum_eleman:>10,}")

# --- 3. CLIP Simetrik InfoNCE (Kontrastif) Kayip ---
def clip_kaybi(img_emb: np.ndarray, txt_emb: np.ndarray, sicaklik: float = 0.07) -> float:
    img_n = img_emb / np.linalg.norm(img_emb, axis=-1, keepdims=True)
    txt_n = txt_emb / np.linalg.norm(txt_emb, axis=-1, keepdims=True)
    logits = (img_n @ txt_n.T) / sicaklik
    hedef = np.arange(len(img_emb))
    p_i2t = softmax(logits)
    p_t2i = softmax(logits.T)
    loss_i2t = -float(np.mean(np.log(p_i2t[hedef, hedef] + 1e-12)))
    loss_t2i = -float(np.mean(np.log(p_t2i[hedef, hedef] + 1e-12)))
    return 0.5 * (loss_i2t + loss_t2i)

img_iyi = np.array([[1.0, 0.0, 0.0], [0.0, 1.0, 0.0], [0.0, 0.0, 1.0]])
txt_iyi = np.array([[0.98, 0.1, 0.0], [0.05, 0.99, 0.05], [0.0, 0.1, 0.99]])
txt_rastgele = np.roll(txt_iyi, shift=1, axis=0)
print(f"CLIP loss (hizali)={clip_kaybi(img_iyi, txt_iyi):.4f} vs (yanlis)={clip_kaybi(img_iyi, txt_rastgele):.4f}")
```

**Doğrulanmış Çıktı:**
```text
MoE uzman yuk dagilimi (adet): [27, 32, 37, 32]
MoE f=[0.211 0.25  0.289 0.25 ] | aux_loss=1.0065 (ideal dengeli=1.0000)
SSM ciktisi (T=8): [0.7   0.52  0.404 0.675 0.528 0.428 0.355 0.441]
T=  2048 | Attention T^2=     4,194,304 | SSM T*16=    32,768
T= 32768 | Attention T^2= 1,073,741,824 | SSM T*16=   524,288
T=131072 | Attention T^2=17,179,869,184 | SSM T*16= 2,097,152
CLIP loss (hizali)=0.0000 vs (yanlis)=13.5016
```

---

## 8. Mühendislik Ödünleşimleri ve Anti-Desenler

| Anti-Desen | Neden Hatalı? | Doğru Yaklaşım |
| --- | --- | --- |
| "MoE modeli 20B aktif parametreymiş, 20B yoğun modelle aynı VRAM'e sığar" sanmak | **Tüm** uzmanların ağırlıkları bellekte kalmalıdır! | Toplam parametre sayısına göre VRAM planla (veya quantization/offload kullan) |
| Saf SSM'den çok uzun belgede birebir anahtar-değer (needle-in-a-haystack) kopyalama beklemek | Sabit $O(1)$ gizli durum kayıplı sıkıştırma yapar | Hibrit mimari (SSM + aralıklı Attention katmanları) veya RAG |
| Computer Use ajanını ana makinede/admin hesabıyla çalıştırmak | Tek bir görsel prompt injection tüm dosyaları/oturumları ele geçirir | Ephemeral container/VM sandbox, kısıtlı ağ, HITL onayı |
| CLIP benzerliğini büyük batch olmadan eğitmeyi beklemek | Negatif örnek çeşitliliği çöker | Büyük batch (veya queue / SigLIP sigmoid kaybı) |

---

## 9. Alıştırmalar ve Cevap Anahtarı

**Soru 1:** Bir MoE modelinde 8 uzman ($E=8$) varsa ve yönlendirici **tüm** token'ları yalnızca 1. uzmana gönderirse ($f = [1,0,0,0,0,0,0,0]$, $P = [1,0,0,0,0,0,0,0]$), $\mathcal{L}_{\text{aux}} = E \sum f_i P_i$ ($\alpha=1$) kaç çıkar? Tam dengeli durumda kaç çıkar?

**Soru 2:** Neden modern uzun-bağlamlı sistemlerde "saf SSM" yerine **SSM + Attention hibrit** mimarileri popülerdir?

**Soru 3:** `CLIP` eğitiminde $N=1024$ boyutlu bir batch içinde kaç adet pozitif ve kaç adet negatif `(görüntü, metin)` çifti bulunur?

**Soru 4:** Bir **Computer Use** ajanı neden salt-metin sohbet asistanından çok daha yüksek bir güvenlik riski taşır?

### Cevap Anahtarı

1. **Cevap 1:** Çökmüş durum: $8 \times (1 \cdot 1) = \mathbf{8.0}$ (en kötü ceza!). Tam dengeli durum ($f_i = P_i = 1/8$): $8 \times 8 \times (1/64) = \mathbf{1.0}$. Dengeleme kaybı yönlendiriciyi `8.0` yerine `1.0`'a doğru iter.
2. **Cevap 2:** Saf SSM $O(T)$ eğitim ve $O(1)$ çıkarım belleği ile çok verimlidir; ancak geçmişi sabit boyutlu duruma sıkıştırdığı için birebir hatırlamada (exact copying / lookup) tam Attention'ın gerisinde kalabilir. Araya yerleştirilen birkaç Attention katmanı hassas hatırlama yeteneğini geri kazandırırken bellek/hız kazancının çoğunu korur.
3. **Cevap 3:** $N \times N = 1.048.576$ çiftin **`1.024`'ü pozitif** (köşegen), **`1.047.552`'si negatif** (köşegen dışı) çifttir! Büyük batch boyutu bu nedenle daha zor ve öğretici negatifler sağlar.
4. **Cevap 4:** Hem **görsel dolaylı injection** saldırı yüzeyine açıktır (ekrandaki PDF/web sayfasındaki gizli metinler) hem de doğrudan klavye/fare kontrolüyle yüksek yetkili araçları çalıştırabilir. Bu yüzden izole sandbox ve en az yetki kritik önem taşır.

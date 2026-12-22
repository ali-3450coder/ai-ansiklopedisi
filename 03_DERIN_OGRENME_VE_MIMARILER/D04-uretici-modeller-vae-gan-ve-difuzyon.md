---
id: "D04"
baslik: "Üretici Modeller: VAE, GAN ve Difüzyon"
aliases:
  - "Generative Models"
  - "Autoencoder, VAE, Reparameterization Trick, GAN, Mode Collapse, DDPM, Latent Diffusion, U-Net, DiT"
katman: "DL"
seviye: 3
tur: "modul"
durum: "aktif"
kritiklik: "standart"
onkosul:
  - "M01-yapay-zeka-icin-matematik-ve-istatistik"
  - "D01-yapay-sinir-aglari-ve-geri-yayilim"
  - "D02-cnn-ve-bilgisayarli-goru-mimarileri"
cerceve: "genel"
kaynak:
  - "Kingma & Welling, Auto-Encoding Variational Bayes (VAE, 2013/2014)"
  - "Goodfellow et al., Generative Adversarial Nets (GAN, 2014)"
  - "Ho, Jain & Abbeel, Denoising Diffusion Probabilistic Models (DDPM, 2020)"
  - "Rombach et al., High-Resolution Image Synthesis with Latent Diffusion Models (2022)"
  - "Peebles & Xie, Scalable Diffusion Models with Transformers (DiT, 2023)"
son_dogrulama: "2026-12-22"
tags:
  - "ai/DL"
  - "ai/uretici-modeller"
---

# Üretici Modeller: VAE, GAN ve Difüzyon

**← Önceki:** [[D02-cnn-ve-bilgisayarli-goru-mimarileri|D02 CNN]] · [[D03-dizi-modelleri-rnn-lstm-ve-gru|D03 RNN, LSTM ve GRU]]
**→ Sonraki:** [[D05-transformer-ve-attention-mimarisi|D05 Transformer ve Attention]] · [[D06-yeni-nesil-mimariler-moe-ssm-ve-multimodal|D06 Multimodal ve Yeni Nesil Mimariler]]

---

## 1. Üretken Model Aileleri Haritası (`R01 §2.1`)

Ayırt edici (discriminative) modeller $P(y \mid x)$ öğrenir (*"bu kedi mi, köpek mi?"*); üretici (generative) modeller ise verinin dağılımını $P(x)$ veya koşullu dağılımını $P(x \mid \text{prompt})$ öğrenip **yeni** örnekler üretir.

| Tür | Ne Üretir | Mekanik Özü | Örnek Kullanım |
| --- | --- | --- | --- |
| **LLM** (dil modeli) | Metin | Autoregressive token tahmini ([[D05-transformer-ve-attention-mimarisi\|D05]]) | Sohbet, kod, özet |
| **Difüzyon modeli** | Görsel / ses / video | Saf gürültüden başlayıp adım adım "gürültü temizleme" | Yüksek kaliteli görsel/video üretimi |
| **GAN** | Görsel / sentetik veri | Üretici vs Ayırt edici rekabeti | Deepfake, hızlı süper-çözünürlük, sentetik veri |
| **Embedding modeli** | Vektör | Metni/veriyi anlamsal vektöre çevirir | Arama, RAG, benzerlik |
| **Multimodal** | Karışık | Metin + görsel + ses aynı uzayda | Görselden soru cevaplama ([[D06-yeni-nesil-mimariler-moe-ssm-ve-multimodal\|D06]]) |

> **`R01 §2.1` Kısa Mekanik Özeti:**
> - **Difüzyon:** Eğitimde görsele kademeli gürültü eklenir; model "geri alma"yı öğrenir. Üretimde saf gürültüden başlayıp adım adım istenen görseli "ortaya çıkarır".
> - **GAN:** İki ağ yarışır. **Üretici (Generator)** sahte üretir, **Ayırt edici (Discriminator)** gerçek/sahte ayırmaya çalışır. İkisi birbirini eğiterek sahteyi kusursuzlaştırır (deepfake'in tarihsel motoru).

---

## 2. Autoencoder ve VAE (Variational Autoencoder)

### 2.1 Klasik Autoencoder (AE)

Encoder girdiyi düşük boyutlu bir darboğaza ($\mathbf{z} = E(\mathbf{x})$) sıkıştırır; Decoder geri kurar ($\hat{\mathbf{x}} = D(\mathbf{z})$). Kayıp rekonstrüksiyon hatasıdır: $\|\mathbf{x} - \hat{\mathbf{x}}\|^2$.

**Sorun:** AE'nin gizli uzayı (latent space) **düzensiz ve boşlukludur**. Rastgele bir $\mathbf{z}$ seçip decoder'a verirseniz büyük olasılıkla anlamsız parazit alırsınız — yani klasik AE sıkıştırma ve anomali tespiti için iyidir, **üretim** için kötüdür.

### 2.2 VAE: Latent Uzayı Olasılıksal Yapmak

VAE, her girdiyi tek bir nokta yerine bir **Gauss dağılımına** ($\mu(\mathbf{x}), \sigma^2(\mathbf{x})$) eşler ve bu dağılımın standart normale $\mathcal{N}(0, \mathbf{I})$ yakın kalmasını zorlar.

**ELBO (Evidence Lower Bound) Kaybı:**

$$\mathcal{L}_{\text{VAE}} = \underbrace{\mathbb{E}_{q_\phi(\mathbf{z}|\mathbf{x})}\big[-\log p_\theta(\mathbf{x} \mid \mathbf{z})\big]}_{\text{Rekonstrüksiyon kaybı}} + \underbrace{\beta \, D_{\text{KL}}\!\big(q_\phi(\mathbf{z} \mid \mathbf{x}) \,\|\, \mathcal{N}(0, \mathbf{I})\big)}_{\text{Latent düzenlileştirme (KL)}}$$

Diagonal Gauss için kapalı-form KL:
$$D_{\text{KL}} = -\frac{1}{2}\sum_{j=1}^{d}\Big(1 + \log \sigma_j^2 - \mu_j^2 - \sigma_j^2\Big)$$

### 2.3 Reparameterization Trick (Neden Şart?)

$\mathbf{z} \sim \mathcal{N}(\mu, \sigma^2)$ rastgele örnekleme düğümü **türevlenemez**; geri yayılım $\mu$ ve $\sigma$'ya ulaşamaz! Çözüm, rastgeleliği ağın dışındaki sabit bir gürültü kaynağına $\boldsymbol{\varepsilon} \sim \mathcal{N}(0, \mathbf{I})$ taşımaktır:

$$\mathbf{z} = \mu(\mathbf{x}) + \sigma(\mathbf{x}) \odot \boldsymbol{\varepsilon}$$

Artık $\frac{\partial \mathbf{z}}{\partial \mu} = 1$ ve $\frac{\partial \mathbf{z}}{\partial \sigma} = \boldsymbol{\varepsilon}$ deterministik ve türevlenebilirdir!

- **VAE'nin ödünleşimi:** Eğitim kararlıdır, latent uzay pürüzsüzdür (ara değer üretimi/interpolasyon kolaydır); ancak pikselsel MSE/Gaussian varsayımı yüzünden üretilen görseller genellikle **hafif bulanık** çıkar. *(Bu nedenle modern difüzyon modelleri VAE'yi pikselsel üretimde değil, görüntüyü sıkıştırmak için kullanır!)*

---

## 3. GAN (Generative Adversarial Networks)

İki oyuncu sıfır toplamlı bir **minimax oyunu** oynar (Goodfellow et al., 2014):

$$\min_{G} \max_{D} \; \mathbb{E}_{\mathbf{x} \sim p_{\text{data}}}\big[\log D(\mathbf{x})\big] + \mathbb{E}_{\mathbf{z} \sim p_z}\big[\log(1 - D(G(\mathbf{z})))\big]$$

- **Ayırt edici ($D$):** Gerçeğe `1`, sahteye `0` vermeye çalışır.
- **Üretici ($G$):** $D(G(\mathbf{z}))$'yi `1`'e yaklaştırarak $D$'yi kandırmaya çalışır.
- Teorik Nash dengesinde $p_G = p_{\text{data}}$ ve $D(\mathbf{x}) = 0.5$'tir.

**GAN'ların 3 Ünlü Hastalığı:**
1. **Mode Collapse (Mod Çökmesi):** $G$, tüm veri dağılımını (0–9 tüm rakamları) öğrenmek yerine $D$'yi en kolay kandıran tek bir örneği (ör. hep kusursuz "3") üretmeye saplanır!
2. **Eğitim Kararsızlığı:** $D$ çok hızlı güçlenirse $G$'ye giden gradyan söner; iki ağ sürekli salınım (non-convergence) yapabilir.
3. **Değerlendirme Zorluğu:** Açık bir olasılık/log-likelihood skoru yoktur (FID/IS gibi dolaylı metrikler gerekir). *(Çözüm girişimleri: WGAN-GP, Spectral Normalization, StyleGAN.)*

---

## 4. Difüzyon Modelleri: DDPM, Latent Diffusion, U-Net ve DiT

Difüzyon modelleri GAN'ın keskin görsel kalitesi ile VAE'nin kararlı eğitimini birleştirerek 2020 sonrası görsel/video üretiminin baskın paradigması hâline geldi.

```mermaid
flowchart LR
    X0["x_0\n(Temiz Goruntu)"] -->|"Ileri Surec: q(x_t | x_0)\nKademeli Gauss Gurultusu"| XT["x_T\n(Saf Gurultu ~ N(0,I))"]
    XT -->|"Geri Surec: p_theta(x_{t-1} | x_t)\nU-Net / DiT gurultu tahmini"| XHAT["Uretilen Goruntu"]
    TXT["Metin Promptu"] -->|"Cross-Attention / AdaLN"| XT
```

### 4.1 İleri (Forward) ve Geri (Reverse) Süreç

- **İleri süreç (sabit, öğrenilmez):** $\beta_1 < \beta_2 < \dots < \beta_T$ varyans takvimiyle her adımda biraz Gauss gürültüsü eklenir. Güzel matematiksel kestirme ($\alpha_t = 1 - \beta_t$, $\bar{\alpha}_t = \prod_{s=1}^t \alpha_s$):
  $$\mathbf{x}_t = \sqrt{\bar{\alpha}_t}\,\mathbf{x}_0 + \sqrt{1 - \bar{\alpha}_t}\,\boldsymbol{\varepsilon}, \qquad \boldsymbol{\varepsilon} \sim \mathcal{N}(0, \mathbf{I})$$
  Yani $t=500$. adımı üretmek için 500 adım döngü kurmaya gerek yoktur; tek formülle atlanır!
- **Eğitim hedefi (DDPM basitleştirilmiş kayıp):** Sinir ağı $\boldsymbol{\varepsilon}_\theta(\mathbf{x}_t, t, c)$ yalnızca **eklenen gürültüyü $\boldsymbol{\varepsilon}$** tahmin etmeyi öğrenir:
  $$\mathcal{L}_{\text{simple}} = \mathbb{E}_{\mathbf{x}_0, t, \boldsymbol{\varepsilon}}\Big[\|\boldsymbol{\varepsilon} - \boldsymbol{\varepsilon}_\theta(\mathbf{x}_t, t, c)\|_2^2\Big]$$
- **Geri süreç (Çıkarım):** Saf gürültü $\mathbf{x}_T \sim \mathcal{N}(0, \mathbf{I})$'den başlayıp her adımda tahmin edilen gürültü çıkarılarak $t = T \to 0$ yürünür. **Classifier-Free Guidance (CFG)** koşullu ve koşulsuz tahminleri karıştırarak prompt uyumunu keskinleştirir: $\tilde{\boldsymbol{\varepsilon}} = \boldsymbol{\varepsilon}_{\varnothing} + s(\boldsymbol{\varepsilon}_{c} - \boldsymbol{\varepsilon}_{\varnothing})$.

### 4.2 Latent Diffusion (LDM), U-Net ve DiT

- **Neden Latent Diffusion (Stable Diffusion yaklaşımı)?** $1024 \times 1024 \times 3$ piksel uzayında yüzlerce adım difüzyon yürütmek çok pahalıdır. Bunun yerine önceden eğitilmiş bir **VAE** görüntüyü örn. $128 \times 128 \times 4$ **latent** uzayına sıkıştırır (uzamsal olarak $64\times$ küçülme!) ve difüzyon burada yapılır; sonunda VAE Decoder piksele geri çevirir.
- **U-Net omurgası:** Kodlayıcı–çözücü + skip bağlantılar + metin koşullandırma için **Cross-Attention** katmanları.
- **DiT (Diffusion Transformer, Peebles & Xie 2023):** U-Net'in yerini patch'lenmiş Transformer blokları + zaman/koşul enjeksiyonu (`adaLN-Zero`) alır; ölçekleme yasalarında (scaling laws) görüntü ve video üretiminde büyük başarı yakalamıştır. *(Not: Güncel sistemlerde **Flow Matching / Rectified Flow**, daha düz yörüngelerle örnekleme adım sayısını düşürür.)*

---

## 5. Karşılaştırma: Üretici Üçlü (VAE vs GAN vs Difüzyon)

| Boyut | VAE | GAN | Difüzyon (LDM / DiT) |
| --- | --- | --- | --- |
| **Eğitim kararlılığı** | Yüksek | **Zor** (mode collapse, salınım) | Yüksek |
| **Örnek kalitesi / keskinlik** | Orta (hafif bulanık) | Çok yüksek | **Çok yüksek** |
| **Mod kapsaması (çeşitlilik)** | Yüksek | Düşük/orta (mode collapse riski) | **Yüksek** |
| **Çıkarım hızı** | **Tek adım** (çok hızlı) | **Tek adım** (çok hızlı) | Yavaş (10–50+ adım; distilasyonla hızlanır) |

---

## 6. Çalışan NumPy Laboratuvarı: VAE Reparameterization + Difüzyon İleri/Geri Süreci

```python
import numpy as np

rng = np.random.default_rng(123)

# --- 1. VAE Kapali-Form KL ve Reparameterization Trick ---
mu = np.array([0.8, -0.5, 0.1, 1.2])
log_var = np.array([-0.2, 0.3, -1.0, 0.0])  # log(sigma^2)
sigma = np.exp(0.5 * log_var)
eps = rng.normal(size=mu.shape)
z = mu + sigma * eps  # Gradyan mu ve log_var'a kesintisiz akar!

kl_kaybi = -0.5 * float(np.sum(1.0 + log_var - mu ** 2 - np.exp(log_var)))
print(f"VAE z={np.round(z, 3)} | KL(q||N(0,I))={kl_kaybi:.4f}")

# --- 2. DDPM Lineer Beta Takvimi ve Ileri Difuzyon Kapali Formu ---
T = 100
betas = np.linspace(1e-4, 0.04, T)
alphas = 1.0 - betas
alpha_bar = np.cumprod(alphas)

# Temiz 1D sinyal x0 (ornegin normalize piksel yamasi)
x0 = np.array([1.0, 0.8, -0.9, -1.0, 0.5])
gurultu = rng.normal(size=x0.shape)

print("t   | sqrt(a_bar) | sqrt(1-a_bar) | x_t (ilk 3)")
for t in [0, 24, 49, 99]:
    sa = np.sqrt(alpha_bar[t])
    s1a = np.sqrt(1.0 - alpha_bar[t])
    xt = sa * x0 + s1a * gurultu
    print(f"{t+1:3d} |   {sa:.4f}    |    {s1a:.4f}     | {np.round(xt[:3], 3)}")

# --- 3. Oyuncak 2-Modlu Dagilimda "Mode Collapse" Sezgisi ---
# Gercek veri: -3 ve +3 civarinda iki esit tepe.
# Mukemmel uretici her iki tepeden uretir; mode-collapsed uretici yalnizca +3'ten!
gercek = np.concatenate([rng.normal(-3.0, 0.3, 500), rng.normal(3.0, 0.3, 500)])
cokmus = rng.normal(3.0, 0.3, 1000)
print(f"Gercek ort={gercek.mean():.2f}, std={gercek.std():.2f} | Negatif mod orani=%{100*(gercek < 0).mean():.1f}")
print(f"Cokmus ort={cokmus.mean():.2f}, std={cokmus.std():.2f} | Negatif mod orani=%{100*(cokmus < 0).mean():.1f}")
```

**Doğrulanmış Çıktı:**
```text
VAE z=[-0.095 -0.927  0.881  1.394] | KL(q||N(0,I))=1.3882
t   | sqrt(a_bar) | sqrt(1-a_bar) | x_t (ilk 3)
  1 |   0.9999    |    0.0100     | [ 1.009  0.806 -0.906]
 25 |   0.9400    |    0.3413     | [ 1.254  0.949 -1.063]
 50 |   0.7780    |    0.6283     | [ 1.356  0.985 -1.1  ]
100 |   0.3620    |    0.9322     | [ 1.22   0.828 -0.919]
Gercek ort=0.01, std=3.02 | Negatif mod orani=%50.0
Cokmus ort=3.00, std=0.31 | Negatif mod orani=%0.0
```

*(Dikkat: `t=100`'de sinyal katsayısı `0.3620`'ye düşüp gürültü katsayısı `0.9322`'ye çıkmıştır; `T=1000` gibi gerçek takvimlerde `sqrt(a_bar) ≈ 0` olarak tam saf Gauss gürültüsüne ulaşılır.)*

---

## 7. Mühendislik Ödünleşimleri ve Anti-Desenler

| Anti-Desen | Neden Hatalı? | Doğru Yaklaşım |
| --- | --- | --- |
| VAE'de KL ağırlığını ($\beta$) sıfır bırakmak | VAE sıradan AE'ye çöker, latent uzayda boşluklar oluşur | KL ağırlığı ayarla + **KL annealing (warmup)** |
| VAE'de **posterior collapse** görmezden gelmek | Güçlü decoder $\mathbf{z}$'yi yok sayar, KL = `0` olur | Free bits, KL warmup, decoder kapasite dengesi |
| Difüzyonda güvenlik/telif risklerini yok saymak | Eğitim verisindeki yüz/eser ezberleme ve **deepfake** kötüye kullanımı | İçerik filigranı/C2PA işaretleme, AB AI Yasası şeffaflık yükümlülüğü (resmî takvim: 2 Ağustos 2026 Madde 50 ve 2 Aralık 2026 rızasız deepfake yasakları) |
| Yüksek çözünürlükte piksel-uzayı difüzyon eğitmeye kalkmak | Hesaplama ve VRAM patlaması | Latent Diffusion (VAE sıkıştırması + DiT/U-Net) |

---

## 8. Alıştırmalar ve Cevap Anahtarı

**Soru 1:** VAE'de neden $\mathbf{z} \sim \mathcal{N}(\mu, \sigma^2)$ yerine $\mathbf{z} = \mu + \sigma \odot \boldsymbol{\varepsilon}$ yazılır?

**Soru 2:** GAN eğitiminde **mode collapse** nedir ve nasıl fark edilir?

**Soru 3:** `1024×1024×3` bir görüntüyü 8× uzamsal sıkıştırma yapan (`128×128×4`) bir VAE latent uzayına taşıdığınızda eleman sayısı kaç kat azalır?

**Soru 4:** DDPM forward sürecinde $\bar{\alpha}_t$ `1.0`'dan `0.0`'a doğru azalırken $\mathbf{x}_t$ hangi dağılıma yaklaşır?

### Cevap Anahtarı

1. **Cevap 1:** Rastgele örnekleme işlemi türevlenemediği için geri yayılım $\mu$ ve $\sigma$ üreten encoder katmanlarına geçemez. **Reparameterization trick** ile rastgelelik parametresiz dış girdi $\boldsymbol{\varepsilon} \sim \mathcal{N}(0, \mathbf{I})$'e ayrılır; artık $\mathbf{z}$'nin $\mu$ ve $\sigma$'ya göre gradyanı doğrudan hesaplanabilir.
2. **Cevap 2:** Üretici ağın ($G$) gerçek dağılımdaki çeşitliliği kapsamak yerine yalnızca ayırt ediciyi ($D$) en kolay kandıran tek/birkaç örneği tekrar tekrar üretmesidir. Görsel incelemede neredeyse aynı çıktıların yinelenmesiyle ve yüksek/kötü Recall-FID değerleriyle fark edilir.
3. **Cevap 3:** Piksel sayısı $= 1024 \times 1024 \times 3 = 3.145.728$. Latent eleman sayısı $= 128 \times 128 \times 4 = 65.536$. Oran $= \frac{3.145.728}{65.536} = \mathbf{48\times}$ azalma! (Dikkat: uzamsal çözünürlük $8\times8=64\times$ azalır, kanal $3 \to 4$ olduğu için net sıkıştırma $48\times$'tir.)
4. **Cevap 4:** $\mathbf{x}_t = \sqrt{\bar{\alpha}_t}\mathbf{x}_0 + \sqrt{1-\bar{\alpha}_t}\boldsymbol{\varepsilon} \to 0 \cdot \mathbf{x}_0 + 1 \cdot \boldsymbol{\varepsilon} = \boldsymbol{\varepsilon} \sim \mathbf{\mathcal{N}(0, \mathbf{I})}$, yani saf standart Gauss gürültüsüne yaklaşır.

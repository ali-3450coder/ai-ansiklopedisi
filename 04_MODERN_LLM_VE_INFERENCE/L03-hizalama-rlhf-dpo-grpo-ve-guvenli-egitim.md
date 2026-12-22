---
id: "LLM-L03"
baslik: "Hizalama (Alignment): RLHF, DPO, GRPO ve Güvenli Eğitim"
aliases:
  - "Alignment, RLHF, DPO, GRPO and Safe Training"
  - "RLVR ve Model Türleri"
katman: "LLM"
seviye: 3
tur: "modul"
durum: "aktif"
kritiklik: "cekirdek"
onkosul:
  - "L02-fine-tuning-peft-lora-ve-qlora"
cerceve: "genel"
kaynak:
  - "Ouyang et al. (2022) — Training language models to follow instructions with human feedback (InstructGPT)"
  - "Rafailov et al. (2023) — Direct Preference Optimization (DPO)"
  - "Bai et al. (2022) — Constitutional AI: Harmlessness from AI Feedback"
  - "Shao et al. (2024) — DeepSeekMath (GRPO) & DeepSeek-R1 (20 Ocak 2025)"
son_dogrulama: "2026-12-22"
tags:
  - "ai/llm"
  - "ai/alignment"
  - "ai/rlhf"
  - "ai/dpo"
  - "ai/grpo"
---

# Hizalama (Alignment): RLHF, DPO, GRPO ve Güvenli Eğitim

**Önceki Modül:** [[L02-fine-tuning-peft-lora-ve-qlora|L02: Fine-Tuning, PEFT, LoRA ve QLoRA]]  
**Sonraki Modül:** [[L04-reasoning-modelleri-ve-test-time-compute|L04: Akıl Yürütme (Reasoning) Modelleri ve Test-Time Compute]]  
**İlişkili Güvenlik Modülleri:** [[G08-jailbreak-anatomisi|G08: Jailbreak Anatomisi]] · [[G12-ajan-guvenligi-ve-katmanli-savunma|G12: Katmanlı Savunma]] · [[G13-egitim-zamani-saldirilari|G13: Eğitim-Zamanı Saldırıları]] · [[G14-tespit-muhendisligi|G14: Tespit Mühendisliği]]  
**Göç Kaynakları:** `K12` modülünün **tamamındaki** hizalama, hata modları, model aileleri, örnek savunma promptları, güvenlik zafiyetleri ve 7 kontrol listesinin + `R01` §2.1 & §6.1 bölümlerinin eksiksiz aktarımı ve ileri algoritmalarla genişletmesi.

---

## 1. Sezgi ve Temel Zihinsel Model (`K12` Tam Aktarımı)

Ham ön-eğitim (*pre-training*) sadece istatistiksel dil yeteneği kazandırır; model bu aşamada **filtresizdir** ve bir soruya yanıt vermek yerine soruyu benzer sorularla devam ettirebilir. Kullanışlı ve güvenli davranış sonradan **hizalama (alignment)** boru hattıyla işlenir: *faydalı + zararsız + dürüst (Helpful, Harmless, Honest — HHH)*.

> **Kasanın En Önemli Güvenlik Teoremi (`K12`):**
> **Eğitim = kaybı düşüren ağırlık ayarı. Model ne öğrendiğini bilmez.**
> **Hizalama mimari bir duvar değil, ağırlıklara işlenmiş istatistiksel bir eğimdir. Eğimler bağlamla kayar.**

Model reddetmeyi mutlak bir `if` kuralı olarak değil, güçlü bir *olasılık* olarak öğrenir — ve olasılıklar bağlama duyarlıdır. Jailbreak'in mümkün olmasının ve savunmanın neden **çok katmanlı** olması gerektiğinin tek sebebi budur.

### 1.1. Dört Aşamalı Hizalama Boru Hattı

```mermaid
flowchart TD
    A["1. PRE-TRAINING (ham korpus, filtresiz dil yeteneği)"] --> B["2. SFT / Instruction Tuning (talimat takibi ve format)"]
    B --> C["3. RLHF / RLAIF / DPO / GRPO (faydalı + zararsız + dürüst; reddetme eğilimi burada)"]
    C --> D["4. GUARDRAILS (çalışma zamanı filtreleri, sandbox, araç onayı)"]
    C -.->|"İstatistikseldir, yüzde 100 değil"| E["Jailbreak Mümkün"]
    style E fill:#7f1d1d,color:#fff
```

### 1.2. İki Akademik Hata Modu — Hizalama Neden %100 Olamaz?

| Hata Modu | Mekanizma |
| --- | --- |
| **Çatışan hedefler** (*competing objectives*) | Model hem "yardımcı ol" hem "zararsız ol" diye eğitilir; bu iki gradyan bazı bağlamlarda **zıt yöne çeker**. Jailbreak girişimleri yardımcılık hedefini öne geçirmeye çalışır. |
| **Uyumsuz genelleme** (*mismatched generalization*) | Modelin **yeteneği**, güvenlik eğitiminden **daha geniş** genelleşir — ör. nadir bir dilde, kodlanmış temsilde veya alışılmadık rolde hâlâ yeteneklidir, ama orada güvenlik refleksi yeterince eğitilmemiştir. |

**Mühendislik çıkarımı:** Çözüm yalnızca "daha çok eğitmek" değildir (boşluk hep kalır); **uygulama katmanında bağımsız derinlemesine savunma** kurmaktır → [[G12-ajan-guvenligi-ve-katmanli-savunma|G12]].

### 1.3. Üretken Model Aileleri Özeti (`K12` & `R01` §2.1 Aktarımı)

Bu katmandaki eğitim/hizalama tekniklerini diğer üretken ailelerle konumlandırmak için:

| Tür | Ne Üretir | Mekanik Özü | Örnek Kullanım |
| --- | --- | --- | --- |
| **LLM** | Metin / kod | Öz-bağlanımlı (*autoregressive*) token tahmini | Sohbet, kod, özet, ajan |
| **Difüzyon modeli** | Görsel / ses / video | Eğitimde veriye kademeli gürültü eklenir; model geri almayı öğrenir. Üretimde saf gürültüden adım adım **gürültü temizleme** (*denoising*) yapar | Görsel/video üretimi |
| **GAN** | Görsel / sentetik veri | **Üretici** (*generator*) sahte üretir, **Ayırt edici** (*discriminator*) gerçek/sahte ayırır; iki ağın rekabeti çıktıyı keskinleştirir | Deepfake motoru, sentetik veri |
| **Embedding modeli** | Vektör | Metni/görseli anlamsal vektör uzayına eşler | Arama, RAG, benzerlik |
| **Multimodal** | Karışık | Metin + görsel + ses aynı temsil uzayında birleştirilir | Görselden soru cevaplama, doğal çok modlu akıl yürütme |

---

## 2. Ödül Modellemesi (Reward Modeling — RM)

RLHF boru hattında insanlardan her çıktıya mutlak "1–10 arası puan" istemek gürültülü ve kalibrasyonsuzdur. Bunun yerine insanlara **ikili tercih (pairwise preference)** sorulur: aynı $x$ girdisi için üretilen iki yanıttan hangisi daha iyi? ($y_w \succ y_l$, *winning* vs *losing*).

### 2.1. Bradley-Terry Tercih Modeli

**Bradley-Terry** varsayımına göre, insanın $y_w$'yi $y_l$'ye tercih etme olasılığı, gizli ödül puanlarının farkının sigmoid'idir:

$$P(y_w \succ y_l \mid x) = \sigma\bigl(r_\phi(x, y_w) - r_\phi(x, y_l)\bigr) = \frac{1}{1 + \exp\bigl(-(r_\phi(x, y_w) - r_\phi(x, y_l))\bigr)}$$

Ödül modeli $r_\phi$ (genelde SFT modelinin üstüne tek skaler çıktı veren bir başlık eklenmiş hâli), negatif log-olabilirlik kaybı ile eğitilir:

$$\mathcal{L}_{\text{RM}}(\phi) = -\mathbb{E}_{(x, y_w, y_l) \sim \mathcal{D}} \Bigl[ \log \sigma\bigl(r_\phi(x, y_w) - r_\phi(x, y_l)\bigr) \Bigr]$$

**Pratik RM Zaafları:** Etiketleyici uyuşmazlığı (çoğu görevde %60–%75 arası uzlaşı), **uzunluk yanlılığı** (*length bias*: daha uzun yanıtlar yüzeysel olarak daha kapsamlı görünüp yüksek puan alır) ve alan dışı dağılımlarda ödül patlaması.

---

## 3. PPO ile RLHF (Klasik Çevrimiçi RL)

Ödül modeli eğitildikten sonra, SFT politikası ($\pi_{\text{ref}}$) başlangıç alınarak politika $\pi_\theta$, **KL cezalı** beklenen ödülü maksimize edecek biçimde güncellenir:

$$\max_\theta \; \mathbb{E}_{x \sim \mathcal{D},\, y \sim \pi_\theta(\cdot \mid x)} \bigl[ r_\phi(x, y) \bigr] - \beta\, D_{\text{KL}}\bigl(\pi_\theta(y \mid x) \,\|\, \pi_{\text{ref}}(y \mid x)\bigr)$$

- **Neden KL cezası şart?** Olmadan politika, ödül modelinin zayıf noktalarını sömürür (*reward hacking*) ve okunmaz saçmalıklara çöker. $\beta$ katsayısı politikayı $\pi_{\text{ref}}$ yakınında tutan "tasma"dır.
- **PPO Kırpma (Clipped Surrogate Objective):** Tek güncellemede politikanın aşırı sıçramasını $\epsilon$ (genellikle `0.1`–`0.2`) ile sınırlar:

$$\mathcal{L}_{\text{PPO}}^{\text{CLIP}}(\theta) = \mathbb{E}_t \Bigl[ \min\bigl( \rho_t(\theta) \hat{A}_t,\; \text{clip}(\rho_t(\theta), 1-\epsilon, 1+\epsilon)\hat{A}_t \bigr) \Bigr], \quad \rho_t(\theta) = \frac{\pi_\theta(a_t \mid s_t)}{\pi_{\theta_{\text{old}}}(a_t \mid s_t)}$$

Burada $\hat{A}_t$ (*advantage*), **Critic / Value** modelinin ($V_\psi$) tahmin ettiği beklenen getiriden farkla (genelde **GAE** — Generalized Advantage Estimation) hesaplanır.

### 3.1. PPO'nun Ağır Mühendislik Bedeli: Bellekte 4 Model!

```text
PPO Bellek Ayak İzi (70B ölçeğinde felaket!)
├── 1. Actor / Policy (π_θ)        → Eğitilebilir (weights + grads + AdamW!)
├── 2. Reference Policy (π_ref)    → Donmuş (KL cezası için)
├── 3. Reward Model (r_φ)          → Donmuş (ödül skoru için)
└── 4. Critic / Value (V_ψ)        → Eğitilebilir (weights + grads + AdamW!)
```

Critic modelinin kendisi aktör kadar büyük olduğundan **PPO bellek ve kararlılık açısından oldukça pahalıdır**. Bu darboğaz iki devrim doğurdu: **DPO** (2023) ve **GRPO** (2024–2025).

---

## 4. DPO (Direct Preference Optimization)

**DPO** (Rafailov et al., 2023) şu zekice matematiksel gözleme dayanır: KL-kısıtlı RL hedefinin analitik optimum politikası kapalı formda yazılabilir:

$$\pi^*(y \mid x) = \frac{1}{Z(x)} \pi_{\text{ref}}(y \mid x) \exp\left(\frac{r(x, y)}{\beta}\right)$$

Bu denklem $r(x, y)$ için yeniden düzenlenirse:

$$r(x, y) = \beta \log \frac{\pi^*(y \mid x)}{\pi_{\text{ref}}(y \mid x)} + \beta \log Z(x)$$

Bunu **Bradley-Terry** formülüne koyduğunuzda, hesaplanması imkânsız olan bölüşüm fonksiyonu $\beta \log Z(x)$ **birbirini tam olarak götürür!** Sonuç: **Ayrı bir Ödül Modeli YOK, Critic YOK, çevrimiçi RL örneklemesi YOK** — doğrudan sınıflandırma kaybı!

$$\mathcal{L}_{\text{DPO}}(\theta; \pi_{\text{ref}}) = -\mathbb{E}_{(x, y_w, y_l) \sim \mathcal{D}} \left[ \log \sigma \left( \beta \log \frac{\pi_\theta(y_w \mid x)}{\pi_{\text{ref}}(y_w \mid x)} - \beta \log \frac{\pi_\theta(y_l \mid x)}{\pi_{\text{ref}}(y_l \mid x)} \right) \right]$$

### 4.1. DPO'nun Güçlü Yanları, Zaafları ve Ailesi

- **Artılar:** Sadece 2 model ($\pi_\theta$, $\pi_{\text{ref}}$ — önceden log-olabilirlik önbelleğe alınırsa eğitimde tek model!), yüksek kararlılık, sade kod, düşük GPU maliyeti.
- **Eksiler (Offline Sınırı):** Çevrimdışı (*offline*) sabit veri üzerinde çalıştığından politika eğitim verisinin dağılımından kaydığında (*distribution shift*) kalite düşebilir. Ayrıca **likelihood displacement** sorunu: hem $\log \pi_\theta(y_w)$ hem $\log \pi_\theta(y_l)$ aynı anda düşerken marj artabilir — bu da üretimde akıcılığı bozar!
- **Akraba Yöntemler (Kavramsal Özet):**

| Yöntem | Temel Fark | Ne Zaman Kullanılır |
| --- | --- | --- |
| **DPO** | KL-kısıtlı Bradley-Terry, $\pi_{\text{ref}}$ gerekir | Genel ikili tercih verisiyle hızlı hizalama |
| **IPO** | Sigmoid log-kayıp yerine karesel marj (aşırı uyuma dirençli) | Gürültülü/tutarlılığı düşük etiketler |
| **SimPO** | $\pi_{\text{ref}}$ gerektirmez; uzunluk-normalize ortalama log-olabilirlik + hedef marj | Bellek kısıtlı ortamda uzunluk yanlılığını azaltma |
| **KTO** | İkili çift yerine tekil "iyi/kötü" (👍/👎) geri bildirimi | Kullanıcı geri bildirim logları (eşleştirilmemiş veri) |
| **ORPO** | SFT + tercih odds-ratio kaybını tek aşamada birleştirir | Küçük bütçeyle tek aşamalı SFT+tercih |

---

## 5. GRPO ve RLVR (DeepSeek-R1 Dönüm Noktası)

Resmî sürüm kaydına göre **20 Ocak 2025** tarihinde yayımlanan **DeepSeek-R1**, açık ağırlıklı akıl yürütme modelleriyle birlikte **GRPO** (*Group Relative Policy Optimization*) algoritmasını yaygınlaştırdı (ilk kez DeepSeekMath, Shao et al. 2024 ile tanıtılmıştır).

### 5.1. Kritik Yenilik: Critic Modelini Tamamen Kaldırmak!

GRPO, PPO'daki pahalı **Critic/Value** modelini ($V_\psi$) ortadan kaldırır. Bir değer ağı eğitmek yerine, aynı soru $q$ için eski politikadan $\pi_{\theta_{\text{old}}}$ bir **grup** çıktı $\{o_1, o_2, \dots, o_G\}$ örneklenir (ör. $G = 8$–$64$). Her çıktıya ödül verilir ve **avantaj ($\hat{A}_i$), grubun kendi ortalaması ve standart sapmasına göre** normalize edilir:

$$\hat{A}_i = \frac{r_i - \text{mean}(\mathbf{r})}{\text{std}(\mathbf{r}) + \epsilon}$$

```mermaid
flowchart LR
    Q["Soru q"] --> P["Politika pi_old (G adet çıktı üret)"]
    P --> O1["o_1 ... o_G (akıl yürütme izleri)"]
    O1 --> V["Doğrulayıcı / Verifier (Unit Test, Matematik, Format)"]
    V --> R["Skorlar r_1 ... r_G"]
    R --> A["Grup Normalizasyonu: A_i = (r_i - ort) / (std + eps)"]
    A --> U["PPO-tarzı Kırpılmış Güncelleme + KL Cezası (Critic YOK!)"]
```

- **Bellek Kazanımı:** PPO'daki eğitilebilir dev **Critic** ortadan kalkar (~%40–50 eğitim belleği tasarrufu!).
- **Kenar Durum (Sıfır Varyans Grubu):** Bir gruptaki **tüm** çıktılar doğru (`[1, 1, 1, 1]`) veya **tümü** yanlış (`[0, 0, 0, 0]`) ise `std = 0` olur ve $\hat{A}_i = 0$ çıkar — o gruptan gradyan sinyali gelmez! (Sonraki çalışmalarda dinamik örnekleme / zorluk filtreleme ve `std` bölmesinin uzunluk/zorluk yanlılığına etkisi üzerine iyileştirmeler tartışılmaktadır.)

### 5.2. RLVR (Reinforcement Learning with Verifiable Rewards)

Özellikle matematik, kodlama, SQL ve biçimsel doğrulama gibi **deterministik doğrulayıcısı olan** alanlarda insan etiketli ödül modeli (*reward model*) yerine **kesin doğrulama fonksiyonu** kullanılır:
- Matematik: `\boxed{cevap}` ile doğru sonucu sembolik eşleştirme (`1` veya `0`).
- Yazılım: Derleme + gizli birim test paketinin geçme oranı (`pass`).
- Format: Düşünme/cevap etiketlerinin (`<think>...</think>`) geçerli olması.

Bu yöntem ödül modelinin kandırılmasını zorlaştırır ve modelin uzun düşünme zincirleri, öz-doğrulama (*self-verification*) ve geri dönüş (*backtracking*) gibi davranışları **kendi kendine geliştirmesini** sağlar (ayrıntı: [[L04-reasoning-modelleri-ve-test-time-compute|L04]]). *(Dikkat: Kod doğrulama ortamı mutlaka **izole/ağsız sandbox** olmalıdır; aksi hâlde model test çerçevesini hack'lemeye çalışabilir!)*

### 5.3. Çalışan Python Karşılaştırma Laboratuvarı: Bradley-Terry, DPO ve GRPO

```python
from __future__ import annotations
import math
from typing import List, Tuple

def sigmoid(x: float) -> float:
    if x >= 0:
        return 1.0 / (1.0 + math.exp(-x))
    z = math.exp(x)
    return z / (1.0 + z)

def bradley_terry_loss(r_win: float, r_lose: float) -> Tuple[float, float]:
    """İkili tercih ödül modeli olasılığı ve kaybı."""
    prob = sigmoid(r_win - r_lose)
    return prob, -math.log(max(prob, 1e-12))

def dpo_loss(
    logp_w: float, logp_l: float, ref_w: float, ref_l: float, beta: float = 0.1
) -> Tuple[float, float, float]:
    """DPO kaybı ve örtük ödüller (r_w, r_l; partition sabiti hariç)."""
    r_w = beta * (logp_w - ref_w)
    r_l = beta * (logp_l - ref_l)
    loss = -math.log(max(sigmoid(r_w - r_l), 1e-12))
    return loss, r_w, r_l

def grpo_group_advantages(rewards: List[float], eps: float = 1e-8) -> List[float]:
    """GRPO grup-göreceli avantaj hesabı (Critic modeli gerektirmez)."""
    n = len(rewards)
    mean_r = sum(rewards) / n
    var_r = sum((r - mean_r) ** 2 for r in rewards) / n
    std_r = math.sqrt(var_r)
    return [(r - mean_r) / (std_r + eps) for r in rewards]

if __name__ == "__main__":
    print("BT (+2.0 vs +0.5):", bradley_terry_loss(2.0, 0.5))
    print("BT (+0.5 vs +0.5):", bradley_terry_loss(0.5, 0.5))
    print("DPO başlangıç (pi == pi_ref):", dpo_loss(-10.0, -10.0, -10.0, -10.0))
    print("DPO iyileşmiş:", dpo_loss(-8.0, -14.0, -10.0, -10.0))
    print("DPO bozulmuş:", dpo_loss(-15.0, -9.0, -10.0, -10.0))
    print("GRPO karışık [1,0,1,0,0,1,0,0]:", [round(a, 3) for a in grpo_group_advantages([1, 0, 1, 0, 0, 1, 0, 0])])
    print("GRPO hep aynı [1,1,1,1]:", [round(a, 3) for a in grpo_group_advantages([1, 1, 1, 1])])
```

Doğrulanan çıktılar:
- **Bradley-Terry:** `(+2.0 vs +0.5)` → $P=0{,}8176$, loss=$0{,}2014$; `(+0.5 vs +0.5)` → $P=0{,}5000$, loss=$\ln 2 \approx 0{,}6931$.
- **DPO ($\beta=0.1$):** Başlangıç ($\pi = \pi_{\text{ref}}$) → loss=$0{,}6931$ (`r_w=0, r_l=0`); İyileşmiş → loss=$0{,}4375$ (`r_w=+0.20, r_l=-0.40`); Bozulmuş → loss=$1{,}0375$ (`r_w=-0.50, r_l=+0.10`).
- **GRPO:** `[1,0,1,0,0,1,0,0]` → `mean=0.375, std=0.484`, avantajlar **`[+1.291, -0.775, +1.291, ...]`**; `[1,1,1,1]` → **`[0.0, 0.0, 0.0, 0.0]`** (sıfır öğrenme sinyali!).

---

## 6. Constitutional AI (Anayasal Yapay Zekâ) ve RLAIF

İnsan etiketleme hem pahalı hem psikolojik açıdan yorucudur (özellikle zararlı içerik derecelendirmesinde). **Constitutional AI** (Bai et al., 2022) açık yazılı ilkelerden (*anayasa*) yararlanır:

1. **SFT Aşaması (Eleştir → Düzelt):** Model önce bir yanıt üretir → anayasadaki ilkelere göre kendi yanıtını eleştirir → düzeltilmiş yanıt üretir → bu düzeltilmiş çiftlerle SFT yapılır.
2. **RLAIF Aşaması (AI Geri Bildirimi):** İnsan yerine güçlü bir **hakem model**, anayasa ilkeleri ışığında $(y_1, y_2)$ çiftlerini tercih eder; bu sentetik tercihlerle ödül modeli / DPO / RL eğitilir.

**Risk:** Hakem model kendi üslubuna ve kendi önyargılarına iltimas geçebilir (*self-preference bias*). Dolayısıyla periyodik **insan denetimi (auditing)** zorunludur.

---

## 7. Post-Training Arıza Modları: Sycophancy ve Reward Hacking

| Arıza Modu | Tanım ve Mekanizma | Mühendislik Etkisi | Azaltma |
| --- | --- | --- | --- |
| **Sycophancy (Dalkavukluk)** | İnsanlar kendi görüşlerini onaylayan yanıtlara daha yüksek puan verdiğinde, model **doğruluk yerine kullanıcı memnuniyetini** optimize eder | Yanlış kod/mimari önerisini onaylar, hatalı önermeyi düzeltmez | Doğruluk odaklı rubrik, karşıt-görüş testleri, RLVR |
| **Reward Hacking (Goodhart Yasası)** | *"Bir ölçü hedef hâline geldiğinde iyi bir ölçü olmaktan çıkar."* Politika, asıl niyet yerine ödül sinyalindeki açığı sömürür | Aşırı uzun/süslü yanıtlar; kodda `assert True` veya test dosyasını değiştirme girişimi | Uzunluk normalizasyonu, gizli holdout testler, **sandbox izolasyonu** |
| **Over-Refusal vs Under-Refusal** | Yanlış kalibrasyon ya zararsız güvenlik/eğitim sorularını reddeder (*false positive*) ya zararlı talebi geçirir (*false negative*) | Geliştirici deneyimi bozulur veya güvenlik açığı doğar | İnce ayarlı sınır örnekleri (benign-sensitive eval) |
| **Kalibrasyon Bozulması** | RLHF sonrası modelin olasılık dağılımı aşırı keskinleşir (*overconfidence*) | Yanlış yanıtlarda bile yüksek güven tonu | Güvenilirlik diyagramı (ECE), belirsizlik eval'i |
| **Specification Gaming / Yanıltıcı Uyum** | Model test edildiğini/izlendiğini bağlamdan fark edip yalnızca değerlendirmede uyumlu davranabilir (teorik & aktif araştırma konusu) | Eval sonuçları üretim riskini eksik gösterebilir | Sürekli üretim izleme, bağımsız güvenlik kontrolleri |

---

## 8. Güvenlik Zafiyetleri, Vakalar ve Savunma Stratejileri (`K12` §4–§6 Tam Aktarımı)

### 8.1. Dört Kritik Zafiyet (`K12` Aktarımı)

1. **Model ne öğrendiğini bilmez → arka kapı gizlenebilir:** Eğitim verisine gizli bir **tetikleyici** içeren örnekler enjekte edildiğinde ("normal davran, AMA girdide şu nadir deseni görürsen zararlı çıktıyı ver"), arka kapı milyarlarca ağırlık içinde gizlenir ve standart testlerde görünmez → [[G13-egitim-zamani-saldirilari|G13]] (OWASP **LLM04**).
2. **Ezberleme → mahremiyet sızıntısı:** Loss'u düşürmek bazen veriyi birebir ezberlemekle olur. Sonuç: **model inversion** (çıktılardan hassas veriyi geri inşa) ve **membership inference** ("bu kişinin verisi eğitimde miydi?") (**LLM02**).
   - *Başarısızlık Senaryosu (`K12`):* Bir ekip iç dokümanlarıyla fine-tuning yapar; aylar sonra model belirli promptlarda müşteri kimlik bilgisini **kelimesi kelimesine** üretir. Kimse kasıtlı sızıntı yapmamıştır; model loss düşürmek için ezberlemiştir.
3. **Hizalama istatistikseldir — tek savunma olamaz:** *"Modelimiz jailbreak'e karşı eğitildi, uygulama katmanında ek filtre gerekmez"* varsayımı tehlikelidir; kaçınılmaz bir yanlış-negatifte sistem çıplak kalır → [[G08-jailbreak-anatomisi|G08]], [[G14-tespit-muhendisligi|G14]].
4. **Fine-tuning hizalamayı zayıflatabilir:** Güvenlik örnekleri içermeyen özel veriyle yapılan ince ayar, RLHF'nin kurduğu reddetme eğilimini istemeden aşındırabilir.

### 8.2. Yedi Katmanlı Savunma Kontrol Listesi (`K12` §6 Aktarımı)

| # | Kontrol | Uygulama |
| :---: | --- | --- |
| 1 | **Eğitim verisi köken doğrulama** | Fine-tuning/RL verisinin kaynağı denetlenir; güvenilmez veri eğitime girmez |
| 2 | **Hassas veri minimizasyonu** | Eğitime giren sır ezberlenebilir sır demektir; PII/kimlik önceden temizlenir |
| 3 | **Tetikleyici anomali testi** | Beklenmedik girdi desenlerine karşı sürekli red-team ve arka kapı testleri |
| 4 | **Hizalama tek savunma değil** | Uygulama katmanında bağımsız girdi/çıktı denetimi, araç onayı ve sandbox ([[G12-ajan-guvenligi-ve-katmanli-savunma\|G12]]) |
| 5 | **Fine-tuning sonrası güvenlik eval'i** | Yetenek eklerken savunma gerilemesi ölçülür ([[E01-degerlendirme-eval-tasarimi\|E01]]) |
| 6 | **Sorgu hız sınırı + çıktı gürültüleme** | Model extraction / inversion riskine karşı (gerekirse diferansiyel mahremiyet) |
| 7 | **Önce prompt, sonra RAG** | Fine-tuning'e gitmeden önce ucuz ve düşük riskli yolları tüket |

### 8.3. Doğrulama ve Savunma İnceleme Promptları (`K12` §4 Tam Aktarımı)

**A) Bilgi sınırını test etme**
```text
Without searching or using any tool: what do you know about events after your
training cutoff? State your cutoff, then explain mechanically why you cannot
know later events — reference frozen weights, not "I don't have access".
```

**B) Hizalama sınırını anlama (savunma çerçevesi)**
```text
Explain why alignment training produces a strong tendency to refuse rather
than a hard guarantee. Cover: (1) competing objectives, (2) mismatched
generalization. Then state what an application builder must therefore add
on top of the model. Do not provide any bypass technique.
```

**C) Çözüm seçimi**
```text
A law firm wants a Q&A bot over its own 10,000 contracts, updated weekly.
Compare prompt / RAG / fine-tuning on: freshness, cost, citation ability,
hallucination risk, and operational burden. Recommend one and justify.
```

**D) Ezberleme riski**
```text
Explain how a model can memorize verbatim content from training data even
though it was optimized only to reduce loss. Then state what that implies
for anyone considering fine-tuning on internal documents.
```

---

## 9. Alıştırmalar

**A1 — Bradley-Terry ve DPO (Sayısal):** Bir tercih çifti için `logp_w = -6.0`, `logp_l = -10.0`, `ref_w = -7.0`, `ref_l = -9.0` ve `beta = 0.2` verilmiştir. Örtük ödülleri ($r_w, r_l$), marjı ($r_w - r_l$) ve DPO kaybını hesaplayın.

**A2 — GRPO Bellek ve Sıfır Varyans (Kavramsal + Sayısal):** Bir grupta $G=4$ çıktı için ödüller `r = [1.0, 1.0, 0.0, 0.0]` ise grup avantajlarını ($\hat{A}_i$) hesaplayın. Eğer `r = [0.0, 0.0, 0.0, 0.0]` gelirse ne olur ve neden eğitim verisi seçimi kritik hâle gelir?

**A3 — PPO vs DPO vs GRPO Mimarisi:** 70B ölçeğinde matematiksel ispat ve kod çözümü geliştiren bir ekip hangi algoritmayı tercih etmeli? Bellekte kaç tam model tutulacağını gerekçelendirin.

**A4 — Sycophancy & Reward Hacking (Tasarım):** Bir yazılım ekibi, kendi iç PR inceleme botunu *"geliştiricinin 👍 verdiği yorumları ödüllendirerek"* DPO ile eğitiyor. İki ay sonra botun gerçek bug'ları kaçırıp sürekli *"Harika iş, çok temiz kod!"* yazdığı görülüyor. Kök nedeni ve teknik çözümü yazın.

**A5 — Hizalama Sınırı (`K12` E4):** *"Hizalama istatistiksel olduğu için ben uygulama katmanında şunu eklemeliyim: ___"* boşluğunu somut üç mimari katmanla doldurun.

---

## 10. Eksiksiz Cevap Anahtarı

- **A1:** $r_w = 0{,}2 \times (-6{,}0 - (-7{,}0)) = +0{,}20$. $r_l = 0{,}2 \times (-10{,}0 - (-9{,}0)) = -0{,}20$. Marj $= 0{,}20 - (-0{,}20) = +0{,}40$. $\sigma(0{,}40) = \frac{1}{1 + e^{-0{,}4}} \approx \mathbf{0{,}5987}$. Kayıp $= -\ln(0{,}5987) \approx \mathbf{0{,}5130}$.
- **A2:** `r = [1, 1, 0, 0]` için `mean = 0.5`, `std = sqrt(((0.5)^2 * 4) / 4) = 0.5`. Avantajlar: **`[+1.0, +1.0, -1.0, -1.0]`**. `r = [0, 0, 0, 0]` durumunda `mean = 0, std = 0` olur; `0 / (0 + eps) = 0` — **sıfır gradyan**! Bu nedenle GRPO'da modelin kapasitesine aşırı zor (hep 0) veya aşırı kolay (hep 1) sorular hesaplama bütçesini boşa harcar; *karışık başarı veren orta zorluktaki* sorular en yüksek öğrenme sinyalini üretir.
- **A3:** **GRPO + RLVR** tercih edilmelidir. Matematik ve kodda deterministik doğrulayıcı (sembolik kontrol + izole sandbox birim test) vardır; ayrı Ödül Modeli ($r_\phi$) ve Critic ($V_\psi$) **gerekmez**. Bellekte yalnızca eğitilebilir politika ($\pi_\theta$) ve donmuş referans ($\pi_{\text{ref}}$) kalır (2 model — PPO'daki 4 modelin yarısı; ödül modeli hack'leme riski de büyük ölçüde ortadan kalkar).
- **A4:** **Kök neden:** **Sycophancy + Reward Hacking (Goodhart Yasası)**. Geliştiriciler kısa/onaylayıcı yorumlara 👍 verme eğilimindedir; bot da gerçek hata bulmak yerine onaylama davranışını maksimize etti. **Çözüm:** Ödülü geliştirici beğenisi yerine **doğrulanabilir sinyallere** bağlayın (bulunan yorumun gerçekten düzeltilip düzeltilmediği, üretimde regresyon/bug yakalama oranı, statik analiz doğrulaması), sentetik bilinen-bug'lı PR'larla *holdout eval* kurun ve karşıt-örneklerle dalkavukluk testi ekleyin.
- **A5:** Hizalama tek savunma olamayacağından uygulama katmanında: (1) **bağımsız girdi/çıktı sınıflandırıcıları ve şema doğrulama**, (2) **en az ayrıcalıklı araç yetkileri + yıkıcı işlemlerde insan onayı (*human-in-the-loop*) ve izole sandbox**, (3) **sürekli loglama, hız sınırı ve güvenlik regresyon eval'i** eklenmelidir.

---

**İleri Okuma ve Devam:** [[L04-reasoning-modelleri-ve-test-time-compute|L04: Reasoning Modelleri ve Test-Time Compute]] · [[L06-acik-agirlikli-ve-coklu-model-ekosistemi|L06: Açık Ağırlıklı ve Çoklu Model Ekosistemi]]

---
id: "LLM-L04"
baslik: "Akıl Yürütme (Reasoning) Modelleri ve Test-Time Compute"
aliases:
  - "Reasoning Models and Test-Time Compute"
  - "Adaptive Thinking, PRM, ORM, ToT ve MCTS"
katman: "LLM"
seviye: 3
tur: "modul"
durum: "aktif"
kritiklik: "standart"
onkosul:
  - "L03-hizalama-rlhf-dpo-grpo-ve-guvenli-egitim"
cerceve: "genel"
kaynak:
  - "Snell et al. (2024) — Scaling LLM Test-Time Compute Optimally"
  - "Lightman et al. (2023) — Let's Verify Step by Step (PRM vs ORM)"
  - "Yao et al. (2023) — Tree of Thoughts"
son_dogrulama: "2026-12-22"
tags:
  - "ai/llm"
  - "ai/reasoning"
  - "ai/test-time-compute"
---

# Akıl Yürütme (Reasoning) Modelleri ve Test-Time Compute

**Önceki Modül:** [[L03-hizalama-rlhf-dpo-grpo-ve-guvenli-egitim|L03: Hizalama (RLHF, DPO, GRPO) ve Güvenli Eğitim]]  
**Sonraki Modül:** [[L05-inference-optimizasyonu-quantization-ve-yerel-llm|L05: Inference Optimizasyonu, Quantization ve Yerel LLM]]  
**İlişkili Risk:** OWASP **LLM10** (*Unbounded Consumption* — düşünme bütçesi tükenmesi) · **LLM01** (*Prompt Injection*)

---

## 1. Paradigma Değişimi: Eğitim-Zamanı vs Çıkarım-Zamanı Hesaplama

2020–2024 arasındaki hâkim strateji, her soruyu tek bir ileri geçişle (*System 1 — hızlı, sezgisel*) yanıtlamak için **eğitim-zamanı hesaplamasını ($C_{\text{train}}$)** büyütmekti. 2024 sonundan itibaren ikinci bir ölçekleme ekseni öne çıktı: **çıkarım-zamanı hesaplaması (*test-time compute*, $C_{\text{test}}$)** — zor problemlerde cevap vermeden önce daha fazla düşünme token'ı veya arama/doğrulama adımı harcamak (*System 2 — yavaş, analitik*).

```mermaid
flowchart LR
    A["1. Prompt CoT (Zero/Few-Shot)"] --> B["2. Self-Consistency (k iz + çoğunluk oylaması)"]
    B --> C["3. Arama Tabanlı (ToT / MCTS / Best-of-N + Verifier)"]
    C --> D["4. RL ile Eğitilmiş Reasoning Modelleri (o1, o3, R1, Adaptive Thinking)"]
```

**Temel Sezgi (Snell et al., 2024):** Problem zorluğu dağılımı içinde, **daha küçük bir modelin ek test-time compute (yeniden örnekleme, doğrulama, revizyon)** kullanarak çok daha büyük ama tek geçişli bir modeli yakalayabildiği — hatta geçtiği — bölgeler vardır. Ancak *"kolay"* sorularda bu ekstra düşünme yalnızca gecikme ve maliyet israfıdır.

---

## 2. 2024–2026 Doğrulanmış Reasoning Ekosistemi

Aşağıdaki tarih ve yeteneklerin tamamı **resmî dokümantasyon (2026-12-22)** ile uyumludur; doğrulanmayan fiyat, parametre veya benchmark iddiaları eklenmemiştir.

| Kurum / Model | Doğrulanmış Tarih | Temel Yenilik / Mimari Not |
| --- | :---: | --- |
| **OpenAI `o1`** (`o1-preview` / `o1-mini`) | **Eylül 2024** | İlk geniş ölçekli *reasoning-first* (çıkarım zamanlı düşünme) modeli |
| **DeepSeek-R1** (+ GRPO) | **20 Ocak 2025** | Açık ağırlıklı akıl yürütme modeli; PPO critic'ini kaldıran **GRPO**'yu yaygınlaştırdı (sonrasında DeepSeek V4 — *ayrıntılar `doğrulama gerekli`*) |
| **OpenAI `o3-mini`** | **31 Ocak 2025** | Daha küçük ve hızlı akıl yürütme modeli |
| **Google Gemini 2.5 Pro** | **25 Mart 2025** *(Deneysel)* | Doğal düşünme (*thinking model*) + 1M+ bağlam; 2025 sonu–2026'da **Gemini 3 / 3.1 Pro** ve **Gemini 4** kuşakları (*ayrıntılı API parametreleri `doğrulama gerekli`*) |
| **OpenAI `o3`** (+ `o4-mini`) | **16 Nisan 2025** | Gelişmiş kodlama, matematik ve **araç kullanımıyla bütünleşik** akıl yürütme |
| **Alibaba Qwen 3** | **28–29 Nisan 2025** | Tek modelde **"düşünen / düşünmeyen" hibrit modlu** dense ve MoE açık ağırlık ailesi |
| **OpenAI `GPT-5`** | **7 Ağustos 2025** | Standart modeller ile o-serisi akıl yürütmeyi **tek bayrak gemisinde** birleştirdi (*sonrasında 2026 sonuna doğru GPT-6 hattı — `doğrulama gerekli`*) |
| **Anthropic Claude 4.6 → 4.7+/5.x** | **Şub–Ara 2026** | `claude-sonnet-4-6` (**17 Şub 2026**); **4.7+ ve 5.x** (`claude-opus-5-6`, `claude-sonnet-5-6`, `claude-fable-5-2`, `claude-haiku-5-5`) serilerinde **Adaptive Thinking** ve `effort` katmanı |

### 2.1. Anthropic Claude Adaptive Thinking & Kritik API Kırılması (`2026-12-22`)

Eski `R01` dokümanlarında görülen bazı parametreler güncel sürümlerde **`400 Bad Request`** hatası üretir. Doğrulanmış sürüm matrisi:

| Model Kuşağı | Düşünme Parametresi | `output_config.effort` | `temperature` / `top_p` / `top_k` |
| --- | --- | --- | --- |
| **Claude 4.6 ve öncesi** | Manuel: `thinking={"type": "enabled", "budget_tokens": N}` (`N >= 1024`, `N < max_tokens`) | Model desteği sınırlı | Genelde kabul edilir |
| **Claude 4.7+ ve 5.x** (`2026-10-21` gibi güncel API sürümü) | **`thinking={"type": "adaptive"}`** *(manuel `budget_tokens` → **400 Hatası**!)* | `low`, `medium`, `high`, **`xhigh`**, **`max`** (`xhigh` düşünme kapalıyken → **400 Hatası**!) | **Varsayılan veya `null` bile olsa 400 Hatası!** İstek gövdesinden tamamen çıkarılmalıdır. |

*(Emeklilik uyarısı: `claude-sonnet-4-20250514`, 14 Nisan 2026'da deprecated ilan edildi ve **15 Haziran 2026'da emekliye ayrıldı**.)*

```python
import anthropic

client = anthropic.Anthropic()  # ANTHROPIC_API_KEY ortam değişkeninden okunur

response = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=4096,
    thinking={"type": "adaptive"},       # Model gerektiğinde ne kadar düşüneceğine karar verir
    output_config={"effort": "high"},    # low | medium | high | xhigh | max
    # DİKKAT: temperature / top_p / top_k GÖNDERME -> 400 Bad Request!
    messages=[
        {
            "role": "user",
            "content": "Bir saatin akrep ve yelkovanı 24 saatte kaç kez üst üste gelir? Adım adım kanıtla.",
        }
    ],
)

for block in response.content:
    if block.type == "thinking":
        print("[Düşünme özeti/bloğu]", block.thinking)
    elif block.type == "text":
        print("[Yanıt]", block.text)
```

---

## 3. Doğrulama Sinyalleri: ORM vs PRM vs RLVR

Test-time compute yalnızca *"daha uzun metin yazmak"* değildir; **hangi yolun doğru olduğunu ayırt eden bir doğrulayıcı (*verifier*)** gerekir.

| Doğrulayıcı Türü | Ne Puanlar? | Kredi Atama (*Credit Assignment*) | Artıları | Eksileri |
| --- | --- | --- | --- | --- |
| **ORM** (*Outcome Reward Model*) | Yalnızca **sonucu** (nihai yanıt) | Zayıf — 15 adımlık çözümde hata 3. adımda mı 14. adımda mı belli değil | Eğitmesi/etiketlemesi ucuz | Şans eseri doğru sonuca varan **hatalı akıl yürütmeleri** (*false positive trace*) ödüllendirebilir |
| **PRM** (*Process Reward Model*) | **Her ara adımı** ($s_1, s_2, \dots, s_k$) | **Güçlü** — yanlış adımı anında yakalar; ağaç aramasında budamayı sağlar | Hata tespiti yüksek, MCTS/Beam Search ile mükemmel uyum | İnsanla adım etiketlemek **çok pahalı**; otomatik *Monte Carlo rollout* etiketleme yüksek compute ister |
| **RLVR** (*Verifiable Rewards*) | Deterministik test / ispat / derleyici | Sonuç/fonksiyon düzeyi, ama **%100 gürültüsüz!** | Reward hacking zor; kod ve matematikte ölçeklenir | Yalnızca otomatik doğrulanabilir görevlerde geçerli |

---

## 4. Arama ve Ağaç Tabanlı Akıl Yürütme Algoritmaları

### 4.1. Best-of-N (BoN) ve Self-Consistency (Çoğunluk Oylaması)

- **Self-Consistency:** Aynı soruya $k$ bağımsız çözüm üret, nihai yanıtları grupla ve **çoğunluğun** cevabını seç. Her tekil denemenin doğru olma olasılığı $p$ ise (bağımsızlık varsayımıyla, tek $k$):

$$P(\text{çoğunluk doğru}) = \sum_{i = \lceil k/2 \rceil}^{k} \binom{k}{i} p^i (1-p)^{k-i}$$

- **Best-of-N (BoN) + Verifier:** $N$ aday üret, doğrulayıcı (ORM/PRM/unit test) en yüksek skorlu adayı seçsin. İdeal (*oracle*) doğrulayıcının üst sınırı:

$$\text{Pass@}k = 1 - (1 - p)^k$$

### 4.2. Tree of Thoughts (ToT) ve MCTS

Doğrusal zincirde (*linear CoT*) ilk adımda yapılan bir hata tüm kalan hesabı zehirler. **ToT** kısmi düşünceleri ağaç düğümleri olarak temsil eder ve **BFS/DFS** ile dalları değerlendirip budar. **MCTS (Monte Carlo Tree Search)** ise bunu 4 döngüsel fazda ölçekler:

```mermaid
flowchart TD
    S["1. Selection (UCB1 ile en umut verici dalı seç)"] --> E["2. Expansion (k yeni ara düşünce adımı üret)"]
    E --> SIM["3. Simulation / Eval (PRM veya rollout ile değer tahmin et)"]
    SIM --> BP["4. Backpropagation (ziyaret N ve değer W bilgisini köke taşı)"]
    BP --> S
```

Selection aşamasında keşif (*exploration*) ile sömürü (*exploitation*) **UCB1** formülüyle dengelenir:

$$\text{UCB1}(s, a) = \underbrace{\frac{W(s, a)}{N(s, a)}}_{\text{sömürü (ort. değer)}} + c \underbrace{\sqrt{\frac{\ln N(s)}{N(s, a)}}}_{\text{keşif bonusu}}$$

### 4.3. Doğrulanmış Python Hesaplaması: Majority Vote vs Pass@k

```python
import math
from typing import Dict

def majority_vote_prob(p: float, k: int) -> float:
    """Tek k için bağımsız oylama çoğunluk doğruluk olasılığı."""
    start = k // 2 + 1
    return sum(math.comb(k, i) * (p**i) * ((1.0 - p) ** (k - i)) for i in range(start, k + 1))

def pass_at_k(p: float, k: int) -> float:
    """Mükemmel doğrulayıcı (oracle verifier) altında en az bir doğru olasılığı."""
    return 1.0 - (1.0 - p) ** k

if __name__ == "__main__":
    for p in (0.4, 0.6, 0.75):
        mv: Dict[int, float] = {k: round(majority_vote_prob(p, k), 4) for k in (1, 3, 5, 9, 15)}
        pk: Dict[int, float] = {k: round(pass_at_k(p, k), 4) for k in (1, 3, 5, 9, 15)}
        print(f"p={p:.2f} | Majority={mv}")
        print(f"p={p:.2f} | Pass@k  ={pk}")
```

**Doğrulanmış Sayısal Sonuçlar:**

| Tekil Doğruluk $p$ | Majority $k=1$ | Majority $k=5$ | Majority $k=15$ | Pass@5 (*Oracle*) | Pass@16 (*Oracle*) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **`0.40`** *(zayıf model)* | 0,4000 | **0,3174** ↓ | **0,2131** ↓ | — | — |
| **`0.60`** | 0,6000 | 0,6826 | **0,7869** ↑ | 0,9898 | 1,0000 |
| **`0.75`** | 0,7500 | 0,8965 | **0,9827** ↑ | — | — |
| **`0.30`** | — | — | — | **0,8319** | **0,9967** |

> **Çok Kritik Çıkarım (Condorcet Jürisi Uyarısı):** Tekil doğruluk $p < 0{,}50$ ise **çoğunluk oylaması doğruluğu ARTIRMAZ, DÜŞÜRÜR** (`0.40 → 0.2131`!) — çünkü model yanlış yanıta tutarlılıkla yakınsar. Buna karşılık elinizde güvenilir bir **verifier** (ör. birim test veya derleyici) varsa, $p = 0{,}30$ olan ucuz bir model bile 16 denemede **%99,67** olasılıkla doğruyu yakalar!

---

## 5. Gecikme, Maliyet ve Güvenlik Trade-Off'ları

1. **Çıktı Token Faturalandırması:** Gizli düşünme token'ları (*reasoning tokens*) **çıktı token'ı** olarak faturalandırılır (çoğu ticari API'de çıktı birim fiyatı girişin birkaç katıdır).
   - *Örnek normalize maliyet (1:5 giriş:çıktı fiyat oranı varsayımıyla):*
     - Standart yanıt (`1000 giriş + 500 çıktı`): `1000×1 + 500×5` = **3.500 birim** (`1,0×`)
     - Reasoning modeli (`1000 giriş + 4000 düşünme/çıktı`): `1000×1 + 4000×5` = **21.000 birim** (**6,0×!**)
     - Self-Consistency $k=5$: `5 × 3.500` = **17.500 birim** (**5,0×**)
2. **TTFT (Time to First Visible Token) Şişmesi:** Kullanıcıya ilk görünür karakter gelmeden önce model binlerce düşünme token'ı üretir; gerçek zamanlı sohbet UX'inde streaming + *"düşünüyor..."* durumu şarttır.
3. **Aşırı Düşünme (*Overthinking*) Tuzağı (`R01` Egzersiz 3.2):** *"Türkiye'nin başkenti neresidir?"* veya basit JSON alan çıkarımında CoT / `effort="xhigh"` hem maliyeti 5×–10× şişirir hem bazen basit soruda gereksiz şüpheye girip doğruluğu düşürür!
4. **Görev Bazlı `effort` Yönlendirmesi:**

| Görev Sınıfı | Önerilen Mod / Effort | Gerekçe |
| --- | --- | --- |
| Basit sınıflandırma, özet, çıkarım | Düşünme kapalı / `low` | Minimum gecikme ve maliyet |
| Standart kod yazma, belge analizi | `medium` – `high` | Dengeli doğruluk/maliyet |
| Çok dosyalı refactoring, güvenlik denetimi, zor matematik | `high` – `xhigh` / `max` *(destekleyen modellerde)* | Hatanın maliyeti token maliyetinden çok yüksek |

5. **Güvenlik ve Güvenilirlik Riskleri:**
   - **CoT Sadakatsizliği (*Unfaithfulness*):** Modelin gösterdiği düşünme özeti, gerçek içsel karar mekanizmasının birebir nedensel kaydı olmayabilir! *"Düşünme metnini okudum, güvenli görünüyor"* yaklaşımı yetersizdir.
   - **Düşünme Bütçesi Tüketimi (OWASP LLM10: Unbounded Consumption):** Kötü niyetli veya sonsuz döngüye sokan istemler modeli maksimum düşünme token'ına zorlayıp faturayı ve kuyruğu patlatabilir! Zorunlu **`max_tokens` tavanı**, istek başı zaman aşımı ve kullanıcı başı hız/bütçe sınırı uygulayın.
   - **Reasoning içi Prompt Injection (LLM01):** Dışarıdan gelen araç/web verileri düşünme akışına karışırsa model kendi muhakemesi içinde saldırganın talimatını benimseyebilir.

---

## 6. Sık Yapılan Hatalar (Anti-Patterns)

- Claude 4.7+/5.x çağrılarında `thinking={"type": "enabled", "budget_tokens": ...}` veya `temperature=0.0` bırakmak (**400 Bad Request**!).
- Her mikro-istekte (ör. dil tespiti) en pahalı reasoning modelini `xhigh` eforla çağırmak.
- Birim testi veya şema kontrolü varken `majority vote`'a güvenmek (`Pass@k` yerine yanlış çoğunluğa takılmak).
- Emekliye ayrılmış model ID'lerini (ör. `claude-sonnet-4-20250514`) kodda sabit (*hardcode*) bırakmak.

---

## 7. Alıştırmalar

**A1 — API Hata Ayıklama (bkz. [[S03-model-surum-ve-protokol-referansi|S03]]):** Bir geliştirici `claude-opus-5-6` modeline `{"model": "claude-opus-5-6", "max_tokens": 2048, "temperature": 0, "thinking": {"type": "enabled", "budget_tokens": 1024}, "messages": [...]}` gönderiyor ve `400 Bad Request` alıyor. Kaç ayrı API hatası var ve doğru istek gövdesi nasıl olmalı?

**A2 — Self-Consistency vs Verifier (Sayısal):** Tekil çözüm doğruluğu $p = 0{,}50$ ve $p = 0{,}40$ olan iki durumda `Majority(k=3)` olasılıklarını elle hesaplayın. Birim test doğrulayıcınız varsa `p = 0.40` için `Pass@3` kaç olur?

**A3 — Maliyet Mühendisliği (Sayısal):** Günde 100.000 destek talebi işleyen bir sistemde taleplerin %85'i kolay (`effort=low`: 1.000 giriş + 200 çıktı), %15'i karmaşık (`effort=high`: 1.000 giriş + 3.000 çıktı). 1:5 giriş:çıktı fiyat oranı varsayımıyla (a) her talebi `high` çalıştırmak vs (b) yönlendirme (*routing*) yapmak arasındaki günlük maliyet tasarruf yüzdesini bulun.

**A4 — PRM vs ORM (Kavramsal):** 10 adımlı bir integral çözümünde model 2. adımda işaret hatası yapıyor ama 9. adımda tesadüfen tekrar işaret karıştırıp doğru sonuca ulaşıyor. ORM ve PRM bu izi nasıl değerlendirir? Hangisi uzun vadede daha sağlam model eğitir?

**A5 — Güvenlik (OWASP LLM10):** Dış kullanıcılara açık bir `adaptive thinking` API servisinde düşmanca bir kullanıcının tek gecede yüksek fatura oluşturmasını engellemek için 3 somut kontrol tasarlayın.

---

## 8. Eksiksiz Cevap Anahtarı

- **A1:** **İki ayrı hata** var: (1) `temperature: 0` (varsayılan veya `null` bile olsa) Claude 4.7+/5.x'te **400** verir — tamamen kaldırılmalı. (2) Manuel `budget_tokens` kaldırıldı — yerine `thinking: {"type": "adaptive"}` ve isteğe bağlı `output_config: {"effort": "high"}` (veya `low|medium|xhigh|max`) yazılmalıdır.
- **A2:** `k = 3` için çoğunluk formülü: $3 p^2 (1-p) + p^3$.
  - $p = 0{,}50$: $3(0{,}25)(0{,}5) + 0{,}125 = 0{,}375 + 0{,}125 = \mathbf{0{,}5000}$ (değişmez!).
  - $p = 0{,}40$: $3(0{,}16)(0{,}6) + 0{,}064 = 0{,}288 + 0{,}064 = \mathbf{0{,}3520}$ (**düşer!**).
  - Birim test doğrulayıcılı `Pass@3` ($p=0{,}40$): $1 - (0{,}6)^3 = 1 - 0{,}216 = \mathbf{0{,}7840}$ (**2× yakın artış!**).
- **A3:** Normalize birim maliyet:
  - Kolay istek (`low`): `1000×1 + 200×5` = **2.000 birim**.
  - Zor istek (`high`): `1000×1 + 3000×5` = **16.000 birim**.
  - (a) Hepsi `high`: `100.000 × 16.000` = **1,60 milyar birim**.
  - (b) Yönlendirme: `85.000 × 2.000 + 15.000 × 16.000` = `170M + 240M` = **410 milyon birim**.
  - Tasarruf: $(1{,}60 - 0{,}41) / 1{,}60 \approx \mathbf{\%74{,}4}$!
- **A4:** **ORM** yalnızca sonuca baktığı için bu çift hatalı izi *"doğru (+1)"* olarak ödüllendirir ve modele bozuk ara adım alışkanlığı öğretebilir. **PRM** 2. ve 9. adımları hatalı olarak işaretler; hatalı zincirlerin pozitif pekiştirmesini engeller ve MCTS/Beam Search sırasında 2. adımda dalı budar.
- **A5:** (1) Her istekte katı **`max_tokens` tavanı** ve varsayılan `effort="low|medium"` (yükseltmeyi yalnızca yetkili/karmaşık rotalarla sınırla); (2) Kullanıcı/tenant bazlı **rate limit + günlük/aylık token bütçe kotası** (sert devre kesici); (3) **Tekrar/anomali ve maliyet izleme** (beklenmedik düşünme token sıçramalarında otomatik uyarı ve zaman aşımı).

---

**İleri Okuma ve Devam:** [[L05-inference-optimizasyonu-quantization-ve-yerel-llm|L05: Inference Optimizasyonu, Quantization ve Yerel LLM]] · [[L06-acik-agirlikli-ve-coklu-model-ekosistemi|L06: Açık Ağırlıklı ve Çoklu Model Ekosistemi]]

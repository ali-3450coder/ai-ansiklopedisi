---
id: "T04"
baslik: "Transformer Çağı ve Büyük Dil Modelleri (2017–2026)"
aliases:
  - "Transformer Çağı"
  - "LLM Tarihi"
  - "AI ML DL GenAI LLM Şeması"
  - "T04 Tarih"
katman: "TARIH"
seviye: 1
tur: "modul"
durum: "aktif"
kritiklik: "cekirdek"
onkosul:
  - "T03"
cerceve: "genel"
kaynak:
  - "Vaswani et al. (2017), Devlin et al. (2018), Brown et al. (2020), Hoffmann et al. (2022), Ouyang et al. (2022), Wei et al. (2022)"
son_dogrulama: "2026-12-22"
tags:
  - "ai/tarih"
  - "ai/transformer"
  - "ai/llm"
  - "ai/ajanlar"
---

# T04 — Transformer Çağı ve Büyük Dil Modelleri (2017–2026)

> **2017**'de yayımlanan sekiz sayfalık bir makale (*Attention Is All You Need*), RNN'lerin ardışık zincirini kırıp **tüm metnin paralel işlendiği** Transformer mimarisini doğurdu.
> Takip eden dokuz yılda yapay zekâ; ölçeklenme yasalarından insan geri bildirimiyle hizalamaya (RLHF), oradan çıkarım zamanında düşünen (reasoning) modellere, çok modlu sistemlere ve **açık protokollerle haberleşen otonom ajanlara** evrildi.

Tüm 2024–2026 doğrulanmış model ID'leri, API parametreleri ve protokol tarihlerinin tek doğruluk kaynağı: [[S03-model-surum-ve-protokol-referansi|S03 — Model, Sürüm ve Protokol Referansı]].

---

## 1. Kavram Haritası: `AI ⊃ ML ⊃ DL ⊃ GenAI ⊃ LLM` (`R01 §0.1`)

Tarihsel yolculuğu tamamlamadan önce, en yaygın başlangıç hatasını kapatalım. Bu beş terim eş anlamlı değil, **iç içe geçmiş kümelerdir**:

```text
+------------------------------------------------------------------+
| YAPAY ZEKA (AI) -- "akilli gorunen" her sistem                   |
|  +------------------------------------------------------------+  |
|  | MAKINE OGRENMESI (ML) -- veriden oruntu ogrenen            |  |
|  |  +------------------------------------------------------+  |  |
|  |  | DERIN OGRENME (DL) -- cok katmanli sinir agi         |  |  |
|  |  |  +------------------------------------------------+  |  |  |
|  |  |  | URETKEN AI (GenAI) -- yeni icerik ureten       |  |  |  |
|  |  |  |  +------------------------------------------+  |  |  |  |
|  |  |  |  | LLM -- buyuk dil modeli (Claude, GPT,    |  |  |  |  |
|  |  |  |  | Gemini, DeepSeek, Llama, Qwen ...)       |  |  |  |  |
|  |  |  |  +------------------------------------------+  |  |  |  |
|  |  |  +------------------------------------------------+  |  |  |
|  |  +------------------------------------------------------+  |  |
|  +------------------------------------------------------------+  |
+------------------------------------------------------------------+
```

- **AI:** Şemsiye terim. Kural tabanlı bir satranç motoru (Deep Blue — [[T02-uzman-sistemler-ikinci-kis-ve-istatistiksel-donus|T02]]) öğrenmese de AI'dır.
- **ML:** Kuralı insan yazmaz; sistem **veriden** çıkarır (ör. spam filtresi, SVM, Random Forest).
- **DL:** ML'in çok katmanlı **yapay sinir ağı** kullanan alt dalıdır (AlexNet, ResNet, LSTM, Transformer).
- **GenAI:** Sınıflandırmaktan öte **yeni** veri üreten derin öğrenme (metin, görsel, ses, video, kod).
- **LLM:** Metin ve token dizileri üreten büyük GenAI modelidir. *Doğru zihinsel model:* bir LLM "bilgi deposu" veya "düşünen özne" değil, bağlama göre **en olası bir sonraki token'ı tahmin eden koşullu olasılık motorudur** ([[K01-yapay-zeka-gercekte-nedir|K01]]).

---

## 2. 2017–2026 Zaman Çizelgesi

```mermaid
flowchart LR
    T2017["2017: Transformer (Attention Is All You Need)"] --> B2018["2018-2019: BERT, GPT-1/2, T5"]
    B2018 --> G2020["2020: GPT-3 (ICL) ve RAG Makalesi"]
    G2020 --> S2022["2022: Chinchilla Scaling, CoT, InstructGPT/RLHF, ChatGPT"]
    S2022 --> M2024["Eylul 2024: OpenAI o1 (Reasoning-First)"]
    M2024 --> R2025["2025: DeepSeek-R1/GRPO, Gemini 2.5, Llama 4, o3, Qwen 3, GPT-5"]
    R2025 --> A2025["Nisan-Aralik 2025: A2A ve AAIF (MCP, AGENTS.md, goose)"]
    A2025 --> C2026["2026: Claude 4.6/5.x, Adaptive Thinking, Gemini 3/4, Ajan Cagı"]
```

---

## 3. 2017 — *Attention Is All You Need* ve Mimari Aileler

Vaswani ve ark. (Google, 2017), yinelemeli bağlantıları (RNN) tamamen kaldırıp her token'ın dizideki **diğer tüm token'lara doğrudan dikkat vermesini** sağlayan **Scaled Dot-Product Self-Attention** mekanizmasını önerdi:

$$
\text{Attention}(Q, K, V) = \text{softmax}\!\left(\frac{QK^T}{\sqrt{d_k}}\right) V
$$

Ayrıntılı matematik ve kod: [[D05-transformer-ve-attention-mimarisi|D05 — Transformer ve Attention Mimarisi]].

Transformer üç ana mimari dala ayrıldı:

| Dal | Temsilci Modeller | Çalışma Biçimi | Baskın Kullanım Alanı |
|---|---|---|---|
| **Encoder-only** | **BERT** (2018), RoBERTa | Çift yönlü (*bidirectional*) maskeli dil modeli | Sınıflandırma, arama embedding'leri, varlık tanıma |
| **Encoder–Decoder** | **T5** (2019), BART | Girdiyi çift yönlü kodla, çıktıyı özbağlanımlı üret | Çeviri, özetleme, metinden-metne dönüşüm |
| **Decoder-only** | **GPT-1/2/3** (2018–2020), modern LLM'ler | Tek yönlü nedensel (*causal*) sonraki token tahmini | Genel amaçlı üretim, kodlama, akıl yürütme ve ajanlar |

---

## 4. 2020–2023: Ölçeklenme Yasaları, ICL, RLHF ve ChatGPT

1. **GPT-3 ve Bağlam İçi Öğrenme (Brown ve ark., 2020):** Model parametreleri ve veri ölçeği büyüdüğünde, ağırlıkları hiç güncellemeden yalnızca prompt'a birkaç örnek koyarak (**few-shot / in-context learning**) yeni görevlerin çözülebildiği görüldü.
2. **Ölçeklenme Yasaları (Kaplan 2020; Chinchilla — Hoffmann ve ark., 2022):** Test kaybının parametre sayısı ($N$), eğitim token sayısı ($D$) ve hesaplama bütçesi ($C$) ile öngörülebilir güç yasalarına uyduğu gösterildi. Chinchilla bulgusu, önceki modellerin **aşırı büyük ama yetersiz eğitilmiş** olduğunu ortaya koydu ve veri verimliliğini öne çıkardı ([[L01-tokenization-pretraining-ve-scaling-laws|L01]]).
3. **CoT (Wei ve ark., 2022):** Modelden doğrudan cevap yerine ara muhakeme adımlarını yazmasını istemek (*Chain-of-Thought*), çok adımlı matematik ve mantık görevlerinde doğruluğu keskin biçimde yükseltti.
4. **InstructGPT ve RLHF (Ouyang ve ark., 2022):** İnternet metnini tahmin eden ham bir *base* model iyi bir asistan değildir. **SFT (Supervised Fine-Tuning)** ve **RLHF (İnsan Geri Bildiriminden Pekiştirmeli Öğrenme)** boru hattı, modeli talimat izleyen, faydalı ve daha güvenli bir asistana dönüştürdü ([[L03-hizalama-rlhf-dpo-grpo-ve-guvenli-egitim|L03]]).
5. **ChatGPT Kırılması (Kasım 2022 sonu):** RLHF ile hizalanmış sohbet arayüzü, derin öğrenme araştırma çıktısını haftalar içinde yüz milyonlarca kullanıcının günlük yazılım ve bilgi aracına dönüştürdü.

---

## 5. 2024–2026: Akıl Yürütme, Çok Modluluk ve Ajan Protokolleri

Eğitim zamanı ölçeklemesi tek başına doymaya yaklaşırken 2024–2026 dönemi **dört yeni eksende** sıçrama yaptı (doğrulanmış tarihlerin tamamı [[S03-model-surum-ve-protokol-referansi|S03]]):

### 5.1. Çıkarım Zamanı Düşünme (*Test-Time Compute / Reasoning Models*)
- **OpenAI o1** (`Eylül 2024`): Cevap öncesi uzun iç düşünme üreten ilk geniş ölçekli *reasoning-first* model ailesi.
- **DeepSeek-R1 & GRPO** (`20 Ocak 2025`): Açık ağırlıklı akıl yürütme modeli; PPO'daki ayrı critic modelini kaldıran **GRPO** algoritmasını ve doğrulanabilir ödüllerle RL (**RLVR**) yaklaşımını yaygınlaştırdı (ardından DeepSeek V4 hattı).
- **OpenAI o3-mini** (`31 Ocak 2025`), **o3** & `o4-mini` (`16 Nisan 2025`) ve **GPT-5** (`7 Ağustos 2025`): Standart üretim ile akıl yürütme ve araç kullanımı tek bayrak gemisinde birleşti (sonrasında 2026 sonuna doğru GPT-6 hattı).
- **Adaptive Thinking:** Claude 4.6 (`claude-sonnet-4-6` — `17 Şubat 2026`) manuel `budget_tokens` modunu desteklerken; **Claude 4.7+ ve 5.x** serilerinde (`claude-opus-5-6` / `claude-sonnet-5-6` — `21 Aralık 2026`) sabit `budget_tokens` yerine görevin zorluğuna göre derinliğini ayarlayan uyarlanabilir düşünme modu ve `output_config.effort` (`low..xhigh..max`) standartlaştı.

### 5.2. Çok Modluluk ve Uzun Bağlam
- **Google Gemini 2.5 Pro** (`25 Mart 2025` deneysel; 2025 sonu–2026'da **Gemini 3 / 3.1 Pro** ve **Gemini 4** kuşakları): Doğal düşünme ve 1M+ bağlam penceresi.
- **Meta Llama 4** (Scout & Maverick, `5 Nisan 2025`): Doğal çok modlu (*early-fusion*) **Mixture-of-Experts (MoE)** mimarisi ve yüksek bağlam penceresi.

### 5.3. Açık Ağırlık vs Kapalı Modeller
Mühendisler artık tek bir kutba bağımlı değildir:

| Boyut | Kapalı (API) Modeller (Claude 5.x, GPT-5/6, Gemini 3/4) | Açık Ağırlık Modeller (DeepSeek-R1/V4, Llama 4, Qwen 3, Mistral*) |
|---|---|---|
| **Yetenek & Entegrasyon** | En üst düzey akıl yürütme ve hazır yönetilen altyapı | **Qwen 3** (`28–29 Nisan 2025`) hibrit düşünen/düşünmeyen dense+MoE; kurumsal özelleştirme ve ince ayar |
| **Veri Gizliliği & Kontrol** | Verinin üçüncü taraf API'ye çıkışı; regülasyon/sözleşme şart | Kendi sunucunda (on-prem / VPC) barındırma, ağırlık kontrolü |
| **İşletim Maliyeti & Güvenlik** | Token başına ödeme; sıfır GPU operasyon yükü | GPU/VRAM + LLMOps maliyeti (vLLM/SGLang); ağırlık biçim güvenliği (`safetensors` vs `pickle` — [[G13-egitim-zamani-saldirilari\|G13]]) |

*\*Not: Mistral Large/Devstral, Meta Llama 3 ve Alibaba Qwen 2.5'in kesin çıkış günleri bu doğrulama oturumunda teyit edilmediğinden `doğrulama gerekli` durumundadır.*

### 5.4. Ajan Çağı ve Açık Protokol Standardizasyonu
Modellerin salt metin üreticiden **dosya okuyan, kod çalıştıran, API çağıran ajanlara** dönüşmesiyle birlikte "her araca özel entegrasyon" ($N \times M$ bağlantı kaosu) yerini açık standartlara bıraktı:
- **MCP (Model Context Protocol — Anthropic):** Ajanların araçlara ve veri kaynaklarına bağlanmasını standartlaştıran *agent-to-tool* protokolü ([[Y14-mcp-ve-dis-dunya-baglantisi|Y14]]).
- **A2A (Agent2Agent — Google, Nisan 2025):** Farklı satıcıların ajanları arasında görev devri ve iletişim sağlayan *agent-to-agent* protokolü (Linux Foundation yönetişiminde).
- **AAIF (Agentic AI Foundation — 9 Aralık 2025):** Linux Foundation bünyesinde kurulan; MCP, `AGENTS.md` (OpenAI) ve `goose` (Block) projelerini tarafsız yönetişim altında birleştiren vakıf ([[AJ01-ajan-protokolleri-ve-framework-karsilastirmasi|AJ01]]).

---

## 6. Mühendislik Dersi / Bugüne Etkisi

1. **Veri ile komutun ayrılamaması yapısal bir mirastır:** Transformer Self-Attention katmanında sistem prompt'u, kullanıcı sorusu ve RAG'dan gelen güvenilmez belge aynı token dizisi içinde aynı mekanizmayla işlenir. Bu nedenle **prompt injection** ([[G02-prompt-injection-nedir|G02]]) "yama ile tamamen kapanacak bir hata" değil, **mimari bir gerçektir**; savunma deterministik yetki sınırlarında kurulmalıdır ([[G11-guven-sinirlari-ve-en-az-yetki|G11]]).
2. **Ölçekten verimliliğe ve doğru katmana geçiş:** Her iş için en büyük reasoning modelini açmak (ör. `xhigh`) maliyet ve gecikmeyi şişirir. Bazen klasik ML, bazen küçük/hızlı model, bazen de deterministik bir Python betiği doğru mühendislik seçimidir ([[E06-maliyet-ve-performans|E06]]).
3. **Standartlara yaslan, sağlayıcı kilidini azalt:** MCP, A2A ve `AGENTS.md` gibi açık protokoller ve sağlayıcıdan bağımsız eval kümeleri ([[E01-degerlendirme-eval-tasarimi|E01]]) kurarak model değişim maliyetini düşük tut.
4. **Tarihsel döngüyü unutma:** 1943–2026 boyunca değişmeyen tek kural şudur: **ölçüm, doğrulama ve gerçek dünya kısıtlarını atlayan her AI dalgası kendi krizini üretir.**

---

## 7. Kendini Sına

1. `AI ⊃ ML ⊃ DL ⊃ GenAI ⊃ LLM` hiyerarşisinde Deep Blue ve spam filtresi (Naive Bayes) hangi kümelere girer?
2. Transformer'ın RNN/LSTM'ye kıyasla büyük dil modellerini mümkün kılan iki temel avantajı nedir?
3. **MCP** ile **A2A** protokollerinin sorumluluk sınırını tek bir cümleyle ayır.
4. Transformer'ın Self-Attention mekanizması neden prompt injection'ı "yapısal" bir risk haline getirir?

### Cevap Anahtarı
1. **Deep Blue** yalnızca **AI** kümesindedir (öğrenme yoktur, arama ve elle kurallar vardır). **Naive Bayes spam filtresi** **AI** ve **ML** kümelerindedir (veriden öğrenir ama çok katmanlı sinir ağı veya üretken model değildir).
2. **(a) Paralelleştirme:** Tüm token'lar eğitimde GPU üzerinde aynı anda işlenebilir. **(b) Doğrudan uzak mesafe bağlantısı:** Self-Attention dizideki herhangi iki token arasında mesafeden bağımsız tek adımlık dikkat bağı kurar.
3. **MCP** bir ajanın dış **araçlara ve veri kaynaklarına** (*agent-to-tool*) bağlanma standardıdır; **A2A** ise farklı **ajanların birbirleriyle** (*agent-to-agent*) görev devri ve iletişim standardıdır.
4. Çünkü model düzeyinde "güvenilir talimat" ile "güvenilmez veri" için ayrı bir CPU/bellek ayrımı yoktur; ikisi de aynı token akışında ve aynı Q/K/V dikkat matrislerinde işlenir.

---

## İlişkili Modüller

- [[T03-derin-ogrenme-devrimi-ve-imagenet-cagi|T03 — Derin Öğrenme Devrimi ve ImageNet Çağı]] *(ÖNKOŞUL)*
- [[S03-model-surum-ve-protokol-referansi|S03 — Model, Sürüm ve Protokol Referansı]] *(UYGULAMA: güncel canlı tarihler)*
- [[D05-transformer-ve-attention-mimarisi|D05 — Transformer ve Attention Mimarisi]] *(UYGULAMA: Q/K/V ve kod)*
- [[L04-reasoning-modelleri-ve-test-time-compute|L04 — Reasoning Modelleri ve Test-Time Compute]] *(UYGULAMA: o1/o3/R1/GRPO)*
- [[K01-yapay-zeka-gercekte-nedir|K01 — Yapay Zekâ Gerçekte Nedir?]] *(UYGULAMA: doğru zihinsel model)*
- [[AJ01-ajan-protokolleri-ve-framework-karsilastirmasi|AJ01 — Ajan Protokolleri: MCP, A2A ve AAIF]] *(UYGULAMA)*
- [[G02-prompt-injection-nedir|G02 — Prompt Injection Nedir?]] *(RİSK: mimari güvenlik sonucu)*

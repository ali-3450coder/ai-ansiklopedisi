---
id: "S05"
baslik: "Yol Haritası ve Temel Kaynak İndeksi"
aliases:
  - "Kaynak İndeksi"
  - "Okuma Listesi"
  - "S05 Kaynaklar"
katman: "SISTEM"
seviye: 1
tur: "referans"
durum: "aktif"
kritiklik: "standart"
onkosul:
  - "S00"
cerceve: "genel"
kaynak: []
son_dogrulama: "2026-12-22"
tags:
  - "ai/sistem"
  - "ai/kaynaklar"
  - "ai/yol-haritasi"
---

# S05 — Yol Haritası ve Temel Kaynak İndeksi

> Bu modül, ansiklopediyi okumanın ötesinde **gerçek sistem kurmak** isteyen yazılım mühendisliği öğrencisi için 5 adımlı pratik yol haritasını (`R01 §7.4`) ve 1943 → 2026 arası temel akademik makaleleri, kitapları ve endüstri standartlarını tek yerde toplar.

---

## 1. Beş Adımlı Pratik Yol Haritası (`R01 §7.4`)

Sırayla tamamla; bir adımı gerçek kod/çıktı kanıtı olmadan atlama:

1. **İlk API Uygulamasını Kur ve Çalıştır:** `Y18` ve `LAB02`'deki 6 aşamalı uygulama akışını kendi ortamında çalıştır (sunucu tarafı API anahtarı, `count_tokens`, şemalı JSON çıktı, streaming).
2. **Gerçek Bir RAG Sistemi İnşa Et:** Bir embedding modeli ve vektör veritabanıyla (ör. FAISS veya Chroma) belge parçalama, kosinüs benzerliği/hibrit arama ve `<documents>` güven sarmalamalı üretim hattı kur ([[Y19-rag-mimarisi|Y19]], [[RAG01-ileri-rag-ve-vektor-veritabanlari|RAG01]]).
3. **Çok Araçlı Bir Ajan Yaz:** `ast` tabanlı güvenli hesaplama gibi en az 2–3 kısıtlı araç, açık durma koşulu, `stop_reason` kontrolü ve `is_error: True` hata yoluyla kendi ajan döngünü kodla ([[Y15-gorev-ayristirma-ve-ajan-dusuncesi|Y15]], [[LAB02-eksiksiz-egzersiz-ve-cevap-anahtari|LAB02]]).
4. **Kendi Sistemine Yetkili Red-Team Yap:** Doğrudan ve dolaylı prompt injection, RAG belge zehirleme ve jailbreak senaryolarını izole laboratuvarda dene; savunmanın `ASR` değerini ölç ([[G02-prompt-injection-nedir|G02]], [[G08-jailbreak-anatomisi|G08]], [[G14-tespit-muhendisligi|G14]]).
5. **OWASP LLM Top 10 (2025) Tehdit Modeli Çıkar:** Güncel 10 maddenin tamamını ([[S03-model-surum-ve-protokol-referansi|S03]], [[SEC01-owasp-llm-top-10-2025-ve-savunmada-ai|SEC01]]) kendi projenin veri akışına ve yetki sınırlarına eşle; en az bir deterministik savunma katmanı ekle.

---

## 2. Kronolojik Temel Akademik Makaleler (1943 → 2025)

Aşağıdaki eserler modern AI mühendisliğinin kavramsal omurgasını oluşturur. Ansiklopedideki modüller bu birincil fikirlere dayanır.

### 2.1. Klasik Dönem ve Sinir Ağlarının Temelleri (1943–1997)

| Yıl | Yazarlar | Eser / Makale | Temel Katkı | Ansiklopedi Bağı |
|---:|---|---|---|---|
| 1943 | W. McCulloch & W. Pitts | *A Logical Calculus of the Ideas Immanent in Nervous Activity* | İlk matematiksel yapay nöron modeli | [[T01-yapay-zekanin-dogusu-ve-klasik-donem\|T01]] |
| 1950 | A. M. Turing | *Computing Machinery and Intelligence* | Taklit Oyunu (Turing Testi) ve öğrenen makine fikri | [[T01-yapay-zekanin-dogusu-ve-klasik-donem\|T01]] |
| 1958 | F. Rosenblatt | *The Perceptron: A Probabilistic Model for Information Storage and Organization in the Brain* | Ağırlık güncelleyen ilk öğrenen doğrusal sınıflandırıcı | [[T01-yapay-zekanin-dogusu-ve-klasik-donem\|T01]] |
| 1966 | J. Weizenbaum | *ELIZA — A Computer Program for the Study of Natural Language Communication* | Kalıp eşleştirmeyle ilk sohbet botu ve insanlaştırma yanılsaması | [[T01-yapay-zekanin-dogusu-ve-klasik-donem\|T01]] |
| 1969 | M. Minsky & S. Papert | *Perceptrons* | Tek katmanlı perceptron'un XOR sınırının matematiksel ispatı | [[T01-yapay-zekanin-dogusu-ve-klasik-donem\|T01]] |
| 1980 | J. R. Searle | *Minds, Brains, and Programs* | Çin Odası argümanı (sözdizim ≠ anlambilim) | [[T01-yapay-zekanin-dogusu-ve-klasik-donem\|T01]] |
| 1986 | D. Rumelhart, G. Hinton & R. Williams | *Learning Representations by Back-Propagating Errors* | Çok katmanlı sinir ağlarında backprop'un popülerleşmesi | [[T03-derin-ogrenme-devrimi-ve-imagenet-cagi\|T03]], [[D01-yapay-sinir-aglari-ve-geri-yayilim\|D01]] |
| 1995 | C. Cortes & V. Vapnik | *Support-Vector Networks* | Modern SVM ve çekirdek tabanlı marj maksimizasyonu | [[T02-uzman-sistemler-ikinci-kis-ve-istatistiksel-donus\|T02]], [[M04-klasik-makine-ogrenmesi-gozetimli\|M04]] |
| 1997 | S. Hochreiter & J. Schmidhuber | *Long Short-Term Memory* | Kaybolan gradyana karşı kapılı bellek (LSTM) | [[T03-derin-ogrenme-devrimi-ve-imagenet-cagi\|T03]], [[D03-dizi-modelleri-rnn-lstm-ve-gru\|D03]] |

### 2.2. Derin Öğrenme Devrimi (2012–2016)

| Yıl | Yazarlar | Eser / Makale | Temel Katkı | Ansiklopedi Bağı |
|---:|---|---|---|---|
| 2012 | A. Krizhevsky, I. Sutskever & G. Hinton | *ImageNet Classification with Deep Convolutional Neural Networks* (AlexNet) | GPU + ReLU + Dropout + büyük veriyle derin öğrenme patlaması | [[T03-derin-ogrenme-devrimi-ve-imagenet-cagi\|T03]], [[D02-cnn-ve-bilgisayarli-goru-mimarileri\|D02]] |
| 2013 | T. Mikolov ve ark. | *Efficient Estimation of Word Representations in Vector Space* (Word2Vec) | Anlamsal kelime vektörleri | [[T03-derin-ogrenme-devrimi-ve-imagenet-cagi\|T03]] |
| 2013 | D. Kingma & M. Welling | *Auto-Encoding Variational Bayes* (VAE) | Olasılıksal örtük uzay ve varyasyonel çıkarım | [[D04-uretici-modeller-vae-gan-ve-difuzyon\|D04]] |
| 2014 | I. Goodfellow ve ark. | *Generative Adversarial Nets* (GAN) | Çekişmeli eğitimle gerçekçi veri üretimi | [[T03-derin-ogrenme-devrimi-ve-imagenet-cagi\|T03]], [[D04-uretici-modeller-vae-gan-ve-difuzyon\|D04]] |
| 2015/2016 | K. He ve ark. | *Deep Residual Learning for Image Recognition* (ResNet) | Artık (skip) bağlantılarla çok derin ağ eğitimi | [[T03-derin-ogrenme-devrimi-ve-imagenet-cagi\|T03]], [[D02-cnn-ve-bilgisayarli-goru-mimarileri\|D02]] |
| 2016 | D. Silver ve ark. | *Mastering the Game of Go with Deep Neural Networks and Tree Search* (AlphaGo) | Derin sinir ağları + RL + MCTS ile Go zaferi | [[T03-derin-ogrenme-devrimi-ve-imagenet-cagi\|T03]], [[M02-arama-algoritmalari-ve-oyun-agaclari\|M02]] |

### 2.3. Transformer, Büyük Dil Modelleri ve Akıl Yürütme Çağı (2017–2025)

| Yıl | Yazarlar | Eser / Makale | Temel Katkı | Ansiklopedi Bağı |
|---:|---|---|---|---|
| 2017 | A. Vaswani ve ark. | *Attention Is All You Need* | Transformer mimarisi ve Multi-Head Self-Attention | [[T04-transformer-cagi-ve-buyuk-dil-modelleri\|T04]], [[D05-transformer-ve-attention-mimarisi\|D05]] |
| 2018 | J. Devlin ve ark. | *BERT: Pre-training of Deep Bidirectional Transformers* | Çift yönlü maskeli dil modeli ön eğitimi | [[T04-transformer-cagi-ve-buyuk-dil-modelleri\|T04]] |
| 2020 | T. Brown ve ark. | *Language Models are Few-Shot Learners* (GPT-3) | Bağlam içi öğrenme (ICL) ve dev ölçekli autoregressive dil modeli | [[T04-transformer-cagi-ve-buyuk-dil-modelleri\|T04]], [[L01-tokenization-pretraining-ve-scaling-laws\|L01]] |
| 2020 | P. Lewis ve ark. | *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks* | RAG çerçevesinin akademik formülasyonu | [[Y19-rag-mimarisi\|Y19]] |
| 2022 | J. Hoffmann ve ark. | *Training Compute-Optimal Large Language Models* (Chinchilla) | Parametre ve eğitim verisi arasında hesaplama-optimal ölçeklenme | [[T04-transformer-cagi-ve-buyuk-dil-modelleri\|T04]], [[L01-tokenization-pretraining-ve-scaling-laws\|L01]] |
| 2022 | L. Ouyang ve ark. | *Training Language Models to Follow Instructions with Human Feedback* (InstructGPT) | SFT + RLHF ile talimat takibi ve hizalama | [[T04-transformer-cagi-ve-buyuk-dil-modelleri\|T04]], [[L03-hizalama-rlhf-dpo-grpo-ve-guvenli-egitim\|L03]] |
| 2022 | J. Wei ve ark. | *Chain-of-Thought Prompting Elicits Reasoning in Large Language Models* | Ara muhakeme adımlarıyla çok adımlı akıl yürütme | [[T04-transformer-cagi-ve-buyuk-dil-modelleri\|T04]], [[Y02-prompt-muhendisligi-desenleri\|Y02]] |
| 2022/2023 | S. Yao ve ark. | *ReAct: Synergizing Reasoning and Acting in Language Models* | Akıl yürütme ve araç çağrısını döngüde birleştiren ajan deseni | [[Y15-gorev-ayristirma-ve-ajan-dusuncesi\|Y15]] |
| 2023 *(doğrulama gerekli: yayın yeri/yıl)* | A. Wei ve ark. | *Jailbroken: How Does LLM Safety Training Fail?* | Çatışan hedefler ve uyumsuz genelleme hata modları *(eski `R01` atfı — kesin konferans/yıl için `doğrulama gerekli`)* | [[G08-jailbreak-anatomisi\|G08]], [[L03-hizalama-rlhf-dpo-grpo-ve-guvenli-egitim\|L03]] |
| 2025 | DeepSeek-AI | *DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning* | Açık ağırlıklı akıl yürütme ve GRPO yaklaşımı (duyuru: 20 Ocak 2025) | [[T04-transformer-cagi-ve-buyuk-dil-modelleri\|T04]], [[L04-reasoning-modelleri-ve-test-time-compute\|L04]] |

---

## 3. Önerilen Ders Kitapları

- **Russell & Norvig** — *Artificial Intelligence: A Modern Approach* (Klasik AI, arama, mantık, olasılık ve modern sentez).
- **Goodfellow, Bengio & Courville** — *Deep Learning* (Matematiksel derin öğrenme temeli).
- **Hastie, Tibshirani & Friedman** — *The Elements of Statistical Learning* (İstatistiksel ML, bias–variance, SVM ve topluluk yöntemleri).
- **Chip Huyen** — *Designing Machine Learning Systems* / *AI Engineering* *(güncel baskı ayrıntısı doğrulama gerekli)* (Üretim sistemleri, eval ve LLMOps bakışı).
- **Sutton & Barto** — *Reinforcement Learning: An Introduction* (Pekiştirmeli öğrenmenin temel kaynağı).

---

## 4. Resmî Standartlar ve Endüstri Dokümantasyonu

*(Doğrulanan güncel çerçeveler — özetler [[S03-model-surum-ve-protokol-referansi|S03]] içindedir.)*

- **OWASP GenAI Security Project** — Top 10 for LLM Applications (2025): `LLM01`–`LLM10`.
- **Agentic AI Foundation (AAIF / Linux Foundation)** — MCP (Model Context Protocol), A2A (Agent2Agent Protocol), `AGENTS.md`, `goose`.
- **EU AI Act** (`Regulation (EU) 2024/1689`) & **Digital Omnibus on AI** (`Regulation (EU) 2026/1744`).
- **NIST AI RMF 1.0** — Govern, Map, Measure, Manage.
- **ISO/IEC 42001** — Yapay Zekâ Yönetim Sistemi (AIMS).
- **Anthropic Claude Platform & OpenCode V2** resmî geliştirici dokümantasyonu (model ID'leri ve API sürüm kuralları için daima canlı dokümandan doğrula).

---

## İlişkili Modüller

- [[S00-ansiklopedi-moc|S00 — Master MOC]] *(ÖNKOŞUL)*
- [[S02-teknik-dogruluk-ve-kaynak-disiplini|S02 — Teknik Doğruluk ve Kaynak Disiplini]] *(ÖNKOŞUL)*
- [[S03-model-surum-ve-protokol-referansi|S03 — Model, Sürüm ve Protokol Referansı]] *(UYGULAMA)*
- [[T01-yapay-zekanin-dogusu-ve-klasik-donem|T01 — Yapay Zekânın Doğuşu ve Klasik Dönem]] *(UYGULAMA: okuma başlangıcı)*

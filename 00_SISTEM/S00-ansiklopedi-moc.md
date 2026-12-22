---
id: "S00"
baslik: "Ansiklopedi Master İçerik Haritası (MOC)"
aliases:
  - "Master MOC"
  - "S00 MOC"
  - "Beyin Haritası"
katman: "SISTEM"
seviye: 1
tur: "harita"
durum: "aktif"
kritiklik: "cekirdek"
onkosul: []
cerceve: "genel"
kaynak: []
son_dogrulama: "2026-12-22"
tags:
  - "ai/sistem"
  - "ai/moc"
  - "ai/harita"
---

# S00 — Ansiklopedi Master İçerik Haritası (MOC)

> Bu dosya **AI Mühendisliği Ansiklopedisi**'nin tek merkezî modül kayıt defteridir.
> Tüm 9 klasörün kesin dosya adları ve modül kodları burada tanımlıdır; her yazar çapraz bağlantı verirken bu listedeki dosya adlarını (`.md` uzantısız) kullanmalıdır.

İlişkili sistem belgeleri: [[AI_ANSIKLOPEDI_ANASAYFA|Ana Sayfa]] · [[S01-graf-ve-ogrenme-mimarisi|Graf ve Öğrenme Mimarisi]] · [[S02-teknik-dogruluk-ve-kaynak-disiplini|Teknik Doğruluk]] · [[S03-model-surum-ve-protokol-referansi|Model ve Protokol Referansı]] · [[S04-sozluk-ve-kisaltmalar|Sözlük]] · [[S05-yol-haritasi-ve-kaynak-indeksi|Yol Haritası ve Kaynaklar]].

---

## Genel Mimari ve Envanter Özeti

| # | Klasör | Modül Kodları | Dosya | Rol |
|---:|---|---|---:|---|
| 0 | `00_SISTEM/` | `S00`–`S05` | 6 | Harita, graf kuralları, doğruluk, tek doğruluk kaynağı, sözlük, kaynak indeksi |
| 1 | `01_TARIH_VE_EVRIM/` | `T01`–`T04` | 4 | 1943 → 2026 tarihçe, AI kışları, derin öğrenme devrimi, Transformer ve ajan çağı |
| 2 | `02_MATEMATIK_VE_KLASIK_AI/` | `M01`–`M05` | 5 | Matematik temelleri, arama, mantık, uzman sistemler, klasik ML ve optimizasyon |
| 3 | `03_DERIN_OGRENME_VE_MIMARILER/` | `D01`–`D06` | 6 | Yapay nöron, backprop, CNN, RNN/LSTM, Transformer, üretken modeller, MoE/SSM/Multimodal |
| 4 | `04_MODERN_LLM_VE_INFERENCE/` | `L01`–`L06` | 6 | Tokenization/scaling, LoRA/QLoRA, RLHF/DPO/GRPO hizalama, reasoning, inference ve ekosistem |
| 5 | `05_MUHENDISLIK_VE_UYGULAMA/` | `K01`–`K10`, `Y01`–`Y20`, `RAG01`, `AJ01` | 32 | Operatör disiplini, bağlam, prompt, ajan döngüsü, API, RAG, MCP ve A2A |
| 6 | `06_GUVENLIK_ETIK_VE_HUKUK/` | `G01`–`G14`, `SEC01`, `HUK01`, `INT01` | 17 | Tehdit modeli, injection, jailbreak, en az yetki, OWASP 2025, AB AI Yasası, yorumlanabilirlik |
| 7 | `07_EVAL_MLOPS_VE_URETIM/` | `E01`–`E08`, `BM01`, `MLO01` | 10 | Eval tasarımı, geri besleme, benchmarklar, maliyet, LLMOps ve değer üretimi |
| 8 | `08_ARACLAR_VE_LABORATUVAR/` | `A01`–`A05`, `V01`–`V02`, `LAB00`–`LAB03` | 11 | Araç kılavuzları, NoteForge ve HTML vakaları, kurulum, doğrulanmış Python labları ve bitirme projesi |
| — | *(Kök)* | `AI_ANSIKLOPEDI_ANASAYFA` | 1 | Obsidian ana giriş sayfası ve öğrenme rotaları *(ayrıca depo özeti `README.md`)* |
| **Toplam** | **9 klasör + kök** | — | **98 içerik dosyası** | *(+ `README.md` = 99 `.md`)* |

> [!note] Yapı ve Kapsam Notu
> Bu MOC'ta her modül tekil olarak sayılır ve ansiklopedinin tamamını (**9 klasör + kök = 98 içerik dosyası**, ayrıca depo özeti `README.md` ile toplam 99 `.md`) eksiksiz temsil eder. Temel mimari, modern LLM, uygulama mühendisliği, güvenlik, değerlendirme/MLOps ve laboratuvar katmanları birbirine tek merkezî dosya adları üzerinden bağlanır.

---

## 0. `00_SISTEM/` (6 Modül — Aktif)

| Kod | Dosya / Bağlantı | Sv | Rol |
|---|---|---:|---|
| `S00` | [[S00-ansiklopedi-moc\|Ansiklopedi Master İçerik Haritası (MOC)]] | 1 | Tüm 9 klasörün kesin modül listesi ve kod standardı |
| `S01` | [[S01-graf-ve-ogrenme-mimarisi\|Graf ve Öğrenme Mimarisi]] | 1 | Kullanıcı vs operatör, 5 kenar tipi, merkezîlik, kesme düğümleri, 6 kasa kuralı |
| `S02` | [[S02-teknik-dogruluk-ve-kaynak-disiplini\|Teknik Doğruluk ve Kaynak Disiplini]] | 1 | 3 doğruluk düzeyi, MIME/biçim kontrolü, 13 satırlık kaynak düzeltme çerçevesi |
| `S03` | [[S03-model-surum-ve-protokol-referansi\|Model, Sürüm ve Protokol Referansı]] | 2 | Aralık 2026 doğrulanmış modeller, API kuralları, OWASP 2025, AAIF/MCP/A2A, AB AI Yasası |
| `S04` | [[S04-sozluk-ve-kisaltmalar\|Sözlük ve Kısaltmalar]] | 1 | 1943 → 2026 arası 80+ mühendislik terimi ve kısaltması |
| `S05` | [[S05-yol-haritasi-ve-kaynak-indeksi\|Yol Haritası ve Kaynak İndeksi]] | 1 | 5 adımlı ileri yol haritası, temel akademik makaleler, kitaplar ve standartlar |

---

## 1. `01_TARIH_VE_EVRIM/` (4 Modül — Aktif)

| Kod | Dosya / Bağlantı | Sv | Dönem ve Çekirdek Katkı |
|---|---|---:|---|
| `T01` | [[T01-yapay-zekanin-dogusu-ve-klasik-donem\|Yapay Zekânın Doğuşu ve Klasik Dönem]] | 1 | 1943–1974: McCulloch-Pitts, Turing Testi, Çin Odası, Dartmouth, Perceptron, XOR, ELIZA, 1. AI Kışı |
| `T02` | [[T02-uzman-sistemler-ikinci-kis-ve-istatistiksel-donus\|Uzman Sistemler, İkinci Kış ve İstatistiksel Dönüş]] | 1 | 1974–2005: DENDRAL/MYCIN, Lisp/Prolog, 2. AI Kışı, Bayes/SVM/RF, Deep Blue (arama vs öğrenme) |
| `T03` | [[T03-derin-ogrenme-devrimi-ve-imagenet-cagi\|Derin Öğrenme Devrimi ve ImageNet Çağı]] | 1 | 1986/2006–2017: Backprop, GPU/CUDA, ImageNet/AlexNet, Word2Vec, RNN/LSTM, ResNet, AlphaGo, GAN/VAE |
| `T04` | [[T04-transformer-cagi-ve-buyuk-dil-modelleri\|Transformer Çağı ve Büyük Dil Modelleri]] | 1 | 2017–2026: Attention, BERT/GPT/T5, RLHF, Scaling Laws, o1/o3/R1, multimodal, ajanlar, MCP/A2A/AAIF, AI ⊃ ML ⊃ DL ⊃ GenAI ⊃ LLM |

---

## 2. `02_MATEMATIK_VE_KLASIK_AI/` (5 Modül — Aktif)

| Kod | Dosya / Bağlantı | Sv | Çekirdek Katkı |
|---|---|---:|---|
| `M01` | [[M01-yapay-zeka-icin-matematik-ve-istatistik\|Yapay Zekâ İçin Matematik ve İstatistik]] | 1 | Vektörler, matris çarpımı, norm/kosinüs, Bayes teoremi, entropi ve KL ıraksaması |
| `M02` | [[M02-arama-algoritmalari-ve-oyun-agaclari\|Arama Algoritmaları ve Oyun Ağaçları]] | 2 | BFS/DFS, A* sezgisel arama, Minimax, Alpha-Beta budama ve MCTS |
| `M03` | [[M03-mantik-bilgi-temsili-ve-olasiliksal-modeller\|Mantık, Bilgi Temsili ve Olasılıksal Modeller]] | 2 | Önermeler/yüklemler mantığı, çıkarım motorları, Bayes ağları ve uzman sistemler |
| `M04` | [[M04-klasik-makine-ogrenmesi-gozetimli\|Klasik Makine Öğrenmesi (Gözetimli)]] | 2 | Doğrusal/lojistik regresyon, karar ağaçları, k-NN, SVM, Random Forest, boosting |
| `M05` | [[M05-gozetimsiz-ogrenme-ve-pekistirmeli-temeller\|Gözetimsiz Öğrenme ve Pekiştirmeli Temeller]] | 2 | Kümeleme, PCA, boyut indirgeme, MDP, Q-learning ve temel RL |

---

## 3. `03_DERIN_OGRENME_VE_MIMARILER/` (6 Modül — Aktif)

| Kod | Dosya / Bağlantı | Sv | Çekirdek Katkı |
|---|---|---:|---|
| `D01` | [[D01-yapay-sinir-aglari-ve-geri-yayilim\|Yapay Sinir Ağları ve Geri Yayılım]] | 2 | Tek nöron, ReLU/Sigmoid/GELU, zincir kuralı ve gradyan akışı (`R01 §1.1` dahil) |
| `D02` | [[D02-cnn-ve-bilgisayarli-goru-mimarileri\|CNN ve Bilgisayarlı Görü Mimarileri]] | 2 | Evrişim, pooling, ResNet artık bağlantıları, nesne algılama ve segmentasyon |
| `D03` | [[D03-dizi-modelleri-rnn-lstm-ve-gru\|Dizi Modelleri: RNN, LSTM ve GRU]] | 2 | Ardışık işleme, kaybolan gradyan, kapı mekanizmaları ve Seq2Seq darboğazı |
| `D04` | [[D04-uretici-modeller-vae-gan-ve-difuzyon\|Üretici Modeller: VAE, GAN ve Difüzyon]] | 3 | Örtük uzay, çekişmeli eğitim, gürültü giderme ve flow matching sezgisi |
| `D05` | [[D05-transformer-ve-attention-mimarisi\|Transformer ve Attention Mimarisi]] | 2 | Embedding, Q/K/V, Scaled Dot-Product, Multi-Head Attention |
| `D06` | [[D06-yeni-nesil-mimariler-moe-ssm-ve-multimodal\|Yeni Nesil Mimariler: MoE, SSM ve Multimodal]] | 3 | Seyrek Mixture-of-Experts, Mamba/SSM ve doğal çok modlu mimariler |

---

## 4. `04_MODERN_LLM_VE_INFERENCE/` (6 Modül — Aktif)

| Kod | Dosya / Bağlantı | Sv | Çekirdek Katkı |
|---|---|---:|---|
| `L01` | [[L01-tokenization-pretraining-ve-scaling-laws\|Tokenization, Pretraining ve Scaling Laws]] | 2 | BPE/WordPiece, ön eğitim, Chinchilla yasaları ve yetenek sıçramaları |
| `L02` | [[L02-fine-tuning-peft-lora-ve-qlora\|Fine-Tuning, PEFT, LoRA ve QLoRA]] | 3 | SFT, parametre-verimli ince ayar, düşük rütbeli adaptörler ve niceleme |
| `L03` | [[L03-hizalama-rlhf-dpo-grpo-ve-guvenli-egitim\|Hizalama: RLHF, DPO, GRPO ve Güvenli Eğitim]] | 3 | Ödül modelleme, PPO/GRPO/DPO, hizalama eğimleri ve güvenli eğitim |
| `L04` | [[L04-reasoning-modelleri-ve-test-time-compute\|Reasoning Modelleri ve Test-Time Compute]] | 3 | Çıkarım zamanı düşünme, RLVR, o1/o3/R1 ve adaptive thinking |
| `L05` | [[L05-inference-optimizasyonu-quantization-ve-yerel-llm\|Inference Optimizasyonu, Quantization ve Yerel LLM]] | 3 | KV cache, prefill/decode, speculative decoding, niceleme ve yerel sunum (`R01 §1.5`) |
| `L06` | [[L06-acik-agirlikli-ve-coklu-model-ekosistemi\|Açık Ağırlıklı ve Çoklu Model Ekosistemi]] | 2 | Lisans türleri, yerel çalıştırma, gizlilik ve maliyet/yetenek ödünleşimleri (2026) |

---

## 5. `05_MUHENDISLIK_VE_UYGULAMA/` (32 Modül — Aktif)

### 5A. Operatör Zihniyeti ve Bağlam (`K01`–`K10`)

| Kod | Dosya / Bağlantı | Sv | Çekirdek Katkı |
|---|---|---:|---|
| `K01` | [[K01-yapay-zeka-gercekte-nedir\|Yapay Zekâ Gerçekte Nedir?]] | 1 | Tahmin motoru vs bilgi deposu, 3 metafor, erişim > ezber |
| `K02` | [[K02-token-ve-baglam-penceresi\|Token ve Bağlam Penceresi]] | 1 | TR/EN token maliyeti, ortada kaybolma, sessiz kesilme |
| `K03` | [[K03-baglam-muhendisligi\|Bağlam Mühendisliği]] | 1 | **En kritik düğüm.** 6+1 katman (`TRUST`), bağlam kirliliği ve güven ayrıştırma |
| `K04` | [[K04-prompt-vs-sistem-dusuncesi\|Prompt vs Sistem Düşüncesi]] | 1 | Üç Tekrar Kuralı, kalıcılık merdiveni |
| `K05` | [[K05-iterasyon-zihniyeti\|İterasyon Zihniyeti]] | 1 | İlk çıktı = ölçüm, 3 Tur Kuralı, sapmayı girdide düzeltme |
| `K06` | [[K06-belirsizlik-ve-halusinasyon\|Belirsizlik ve Halüsinasyon]] | 1 | Kalibrasyon boşluğu, slopsquatting tedarik zinciri riski |
| `K07` | [[K07-gorev-tanimi-ve-spesifikasyon\|Görev Tanımı ve Spesifikasyon]] | 2 | Gözlemlenebilir kabul kriterleri, kapsam çiti |
| `K08` | [[K08-dogrulama-refleksi\|Doğrulama Refleksi]] | 2 | İddia ≠ kanıt, güven seviyeleri, sahte kanıt riski |
| `K09` | [[K09-sistem-dusuncesi-temelleri\|Sistem Düşüncesi Temelleri]] | 3 | Dengeleyici/güçlendirici döngüler, gecikme, kaldıraç noktaları |
| `K10` | [[K10-ai-operatoru-zihniyeti\|AI Operatörü Zihniyeti]] | 3 | **Sentez.** 6 sorumluluk, S0–S3 yetki derecelendirmesi |

### 5B. Yürütme, API ve Ajanlar (`Y01`–`Y20`, `RAG01`, `AJ01`)

| Kod | Dosya / Bağlantı | Sv | Çekirdek Katkı |
|---|---|---:|---|
| `Y01` | [[Y01-claude-code-anatomisi\|Claude Code Anatomisi]] | 2 | **Kesişim.** Ajan döngüsü, 4 kontrol kolu, araç risk profili |
| `Y02` | [[Y02-prompt-muhendisligi-desenleri\|Prompt Mühendisliği Desenleri]] | 2 | 8 desen, ileri teknikler (Self-consistency, Least-to-most, Step-back), görev sözleşmesi |
| `Y03` | [[Y03-claude-md-proje-hafizasi\|CLAUDE.md ve Proje Hafızası]] | 2 | Kalıcı kural iskeleti, Güvenlik/Yetki sözleşmesi, CODEOWNERS |
| `Y04` | [[Y04-arac-kullanimi-ve-izinler\|Araç Kullanımı ve İzinler]] | 2 | Varsayılan reddet (beyaz liste), Bash risk kademeleri |
| `Y05` | [[Y05-plan-modu-ve-onay-dongusu\|Plan Modu ve Onay Döngüsü]] | 2 | İyi planın 5 bileşeni, onay kapıları, 60 sn değerlendirme |
| `Y06` | [[Y06-ai-ile-hata-ayiklama\|AI ile Hata Ayıklama]] | 2 | 3 rakip hipotez, kanıt maliyeti sırası, log hijyeni |
| `Y07` | [[Y07-ai-ile-ozellik-gelistirme\|AI ile Özellik Geliştirme]] | 2 | 6 faz: Spec → Keşif → Plan → Uygula → Doğrula → Kapanış |
| `Y08` | [[Y08-test-odakli-ai-akisi\|Test Odaklı AI Akışı]] | 2 | Fail-first döngüsü, 4 test kalitesi tuzağı |
| `Y09` | [[Y09-kod-inceleme-ai-ile\|AI ile Kod İnceleme]] | 2 | Yazan ≠ inceleyen, AI kodunun 6 tipik zayıflığı |
| `Y10` | [[Y10-git-ve-ai\|Git ve AI]] | 2 | Güvenlik ağı, yıkıcı komut sınıfı, `git diff` gerçeği |
| `Y11` | [[Y11-terminal-ai-is-akislari\|Terminal AI İş Akışları]] | 3 | Çıktı hijyeni, çıkış kodu > metin, `--dry-run` |
| `Y12` | [[Y12-slash-komutlari-ve-skills\|Slash Komutları ve Skills]] | 3 | Aktif prosedür tasarımı, 4 olgunluk seviyesi, tedarik zinciri |
| `Y13` | [[Y13-hooks-ve-otomasyon-kancalari\|Hooks ve Otomasyon Kancaları]] | 3 | Deterministik mekanizma, `fail-closed`, `exit 2` olay sınırları |
| `Y14` | [[Y14-mcp-ve-dis-dunya-baglantisi\|MCP ve Dış Dünya Bağlantısı]] | 3 | İki risk vektörü (veri + araç açıklaması), ekleme kontrolü |
| `Y15` | [[Y15-gorev-ayristirma-ve-ajan-dusuncesi\|Görev Ayrıştırma ve Ajan Düşüncesi]] | 3 | Dikey dilim, 4 bileşen, otonomi merdiveni, hata birikimi, durma koşulları |
| `Y16` | [[Y16-coklu-ajan-ve-orkestrasyon\|Çoklu Ajan ve Orkestrasyon]] | 4 | 3 desen, bağımsızlık testi, ajanlar arası güven kuralı |
| `Y17` | [[Y17-baglam-yonetimi-pratikleri\|Bağlam Yönetimi Pratikleri]] | 2 | Bozulma belirtileri, devir özeti (`ELENEN`), sır sonrası sıfırlama |
| `Y18` | [[Y18-claude-api-ile-uygulama-gelistirme\|Claude API ile Uygulama Geliştirme]] | 3 | Messages API, şemalı çıktı, adaptive thinking, caching, streaming, tool use |
| `Y19` | [[Y19-rag-mimarisi\|RAG Mimarisi]] | 3 | 6 adımlı güvenli RAG, kosinüs benzerliği, Prompt vs RAG vs Fine-tuning |
| `Y20` | [[Y20-persona-tasarimi\|Persona Tasarımı]] | 2 | Koşullandırma, ablation, tartışma (debate) ve sınırlar |
| `RAG01` | [[RAG01-ileri-rag-ve-vektor-veritabanlari\|İleri RAG ve Hibrit Arama]] | 4 | BM25 + dense, RRF, reranking, chunking stratejileri, GraphRAG, yetkilendirme |
| `AJ01` | [[AJ01-ajan-protokolleri-ve-framework-karsilastirmasi\|Ajan Protokolleri: MCP, A2A ve AAIF]] | 4 | Agent-to-tool (MCP) vs Agent-to-agent (A2A), Agent Cards, `AGENTS.md`, AAIF yönetişimi |

---

## 6. `06_GUVENLIK_ETIK_VE_HUKUK/` (17 Modül — Aktif, Savunma Amaçlı)

| Kod | Dosya / Bağlantı | Sv | Çekirdek Katkı |
|---|---|---:|---|
| `G01` | [[G01-ai-tehdit-modeli\|AI Tehdit Modeli]] | 2 | Varlık, aktör, saldırı yüzeyi, 3 güven bölgesi |
| `G02` | [[G02-prompt-injection-nedir\|Prompt Injection Nedir?]] | 2 | **Kesişim.** Veri = talimat yapısal kökü, SQLi paralelliği, 6 azaltma katmanı |
| `G03` | [[G03-dogrudan-injection-saldirilari\|Doğrudan Injection Saldırıları]] | 2 | 6 saldırı sınıfı, ölçek asimetrisi, çok kullanıcılı varsayılanlar |
| `G04` | [[G04-dolayli-injection-saldirilari\|Dolaylı Injection Saldırıları]] | 3 | 6 dolaylı kanal, okuma/eylem ayrımı |
| `G05` | [[G05-gizli-talimat-saldirilari\|Gizli Talimat Saldırıları]] | 3 | 7 gizleme tekniği, render ≠ ham token, homoglif |
| `G06` | [[G06-veri-sizintisi-riskleri\|Veri Sızıntısı Riskleri]] | 3 | 7 çıkış kanalı (`![](url)` dahil), sır yönetimi |
| `G07` | [[G07-kotu-niyetli-prompt-desenleri\|Kötü Niyetli Prompt Desenleri]] | 3 | 9 desenlik davranışsal tespit taksonomisi |
| `G08` | [[G08-jailbreak-anatomisi\|Jailbreak Anatomisi]] | 3 | 7 saldırı ailesi, model reddi vs sistem sınırı, yetkili red-team |
| `G09` | [[G09-guvenli-prompt-tasarimi\|Güvenli Prompt Tasarımı]] | 3 | 7 bileşenli sözleşme, rastgele ID'li delimiter |
| `G10` | [[G10-girdi-sanitizasyonu\|Girdi Sanitizasyonu]] | 3 | Normalleştirme, işaretleme, yapısal filtre sırası |
| `G11` | [[G11-guven-sinirlari-ve-en-az-yetki\|Güven Sınırları ve En Az Yetki]] | 3 | **En yüksek getiri.** 5 yetki boyutu, 4 güven sınırı, HITL |
| `G12` | [[G12-ajan-guvenligi-ve-katmanli-savunma\|Ajan Güvenliği ve Katmanlı Savunma]] | 4 | 6 katmanlı defense-in-depth, 16 maddelik kurulum kontrolü |
| `G13` | [[G13-egitim-zamani-saldirilari\|Eğitim-Zamanı Saldırıları ve Tedarik Zinciri]] | 4 | Poisoning, backdoor, extraction, `pickle` vs `safetensors`, AI SBOM |
| `G14` | [[G14-tespit-muhendisligi\|Tespit Mühendisliği ve ASR]] | 4 | Aktivasyon sinyalleri, 6 sinyalli tespit, ASR, sorumlu açıklama |
| `SEC01` | [[SEC01-owasp-llm-top-10-2025-ve-savunmada-ai\|OWASP LLM Top 10 (2025) ve Savunmada AI]] | 3 | Tam LLM01–LLM10 eşlemesi, UEBA, otonom SOC, AI vs AI savunma (`R01 §5.9`) |
| `HUK01` | [[HUK01-ai-etik-hukuk-ve-yonetisim\|EU AI Act, KVKK/GDPR ve Yönetişim]] | 3 | AB AI Yasası + Digital Omnibus takvimi, NIST AI RMF 1.0, ISO/IEC 42001, etik/telif |
| `INT01` | [[INT01-yorumlanabilirlik-shap-lime-ve-mechanistic\|Yorumlanabilirlik ve Hizalama Araştırmaları]] | 4 | Mekanistik yorumlanabilirlik, SAE, devre analizi, iyiye/kötüye genelleme |

---

## 7. `07_EVAL_MLOPS_VE_URETIM/` (10 Modül — Aktif)

| Kod | Dosya / Bağlantı | Sv | Çekirdek Katkı |
|---|---|---:|---|
| `E01` | [[E01-degerlendirme-eval-tasarimi\|Değerlendirme (Eval) Tasarımı]] | 3 | **Kesişim.** 4 puanlayıcı tipi, altın küme, %20 güvenlik vakası, Goodhart |
| `E02` | [[E02-geri-besleme-sistemleri\|Geri Besleme Sistemleri]] | 3 | 6 köklü hata sınıfı, döngü kapatma, kanal hijyeni |
| `E03` | [[E03-beceri-takibi\|Beceri Takibi]] | 2 | 4 seviyeli yetkinlik matrisi, öncü vs sonuç göstergeleri |
| `E04` | [[E04-adaptif-ogrenme-yolu\|Adaptif Öğrenme Yolu]] | 2 | 5 hazır rota, zayıf halka eşlemesi, haftalık ritim |
| `E05` | [[E05-kendini-gelistiren-donguler\|Kendini Geliştiren Döngüler]] | 4 | İnsan onaylı öz-güncelleme, yetki sınırı sözleşmesi |
| `E06` | [[E06-maliyet-ve-performans\|Maliyet ve Performans]] | 3 | Başarılı sonuç başına maliyet, 5 basamaklı optimizasyon |
| `E07` | [[E07-uretime-alma-ve-izleme\|Üretime Alma ve İzleme]] | 4 | 5 hazırlık katmanı, loglama, kill switch, kademeli dağıtım |
| `E08` | [[E08-deger-uretimi-ve-monetizasyon\|Değer Üretimi ve Ürünleştirme]] | 4 | Değer merdiveni, çok kullanıcılı izolasyon, bitiş kontrolü |
| `BM01` | [[BM01-degerlendirme-benchmarklari-ve-llm-as-a-judge\|Benchmarklar ve Ölçüm Tuzakları]] | 3 | Veri kirlenmesi, doyum, LLM-as-a-judge önyargıları, istatistiksel anlamlılık |
| `MLO01` | [[MLO01-mlops-llmops-gozlemlenebilirlik-ve-dagitim\|MLOps, LLMOps ve Sunum Mimarisi]] | 4 | vLLM/SGLang, continuous batching, izleme (tracing), canary ve geri alma |

---

## 8. `08_ARACLAR_VE_LABORATUVAR/` (11 Modül)

| Kod | Dosya / Bağlantı | Sv | Çekirdek Katkı |
|---|---|---:|---|
| `A01` | [[A01-claude-code-yapilandirma-ve-hooks\|Claude Code Yapılandırma Rehberi]] | 2 | `.claude/` mimarisi, agents, commands, hooks, rules, skills, `settings.json` |
| `A02` | [[A02-claude-code-skill-ve-komut-referansi\|Skill ve Komut Referansı]] | 2 | Doğrulanmış slash komutları, özel skill şablonları, anonimleştirilmiş API kontrol örneği |
| `A03` | [[A03-ai-arac-katalogu-ve-secim-rehberi\|Araç Kataloğu ve Seçim Mantığı]] | 2 | 16–18 araçlık karar matrisi, ID zincirleme, yetki farkındalığı |
| `A04` | [[A04-opencode-v2-referansi\|OpenCode V2 Referansı]] | 3 | `@opencode/cli`, `#variant` sözdizimi, "son kural kazanır", güvenli MCP/ağ |
| `A05` | [[A05-antigravity-yerel-referansi\|Anti Yerel Referansı]] | 2 | Yerel ajan iş akışı, plan üçlüsü, yetkili güvenlik lab sınırları |
| `V01` | [[V01-vaka-noteforge-full-stack-gelistirme\|NoteForge Uçtan Uca Vaka Çalışması]] | 3 | 8 aşama, 10 teknik çelişki çözümü, PRD/SPEC/API, Notes/Tags/Search geliştirme oturumu |
| `V02` | [[V02-vaka-interaktif-rehber-uygulamasi\|İnteraktif Araç Rehberi Vakası (React/HTML)]] | 3 | Güvenli hale getirilmiş HTML/JSX mimarisi (`textContent`, proxy API, `venv`, SRI uyarısı) |
| `LAB00` | [[LAB00-ortam-kurulumu-ve-python-baslangic\|Sıfırdan Ortam Kurulumu ve Python Başlangıç]] | 1 | Python 3.11+, `venv`/`uv` (`--break-system-packages` yasağı), `numpy`, `.env` hijyeni, `ortam_kontrol.py` |
| `LAB01` | [[LAB01-ilk-uygulama-guvenli-agent-loop-ve-ab-kodu\|İlk Uygulama, Güvenli Agent Loop ve A/B Kodu]] | 3 | 6 aşamalı uygulama, `ast` tabanlı güvenli Agent Loop ve A/B prompt kodu |
| `LAB02` | [[LAB02-eksiksiz-egzersiz-ve-cevap-anahtari\|Eksiksiz Egzersiz ve Cevap Anahtarı]] | 3 | 20/20 tam cevap anahtarı ve doğrulama egzersizleri |
| `LAB03` | [[LAB03-bitirme-projesi-capstone-ve-rubrik\|Bitirme Projesi (Capstone) ve 100 Puanlık Rubrik]] | 4 | Çok kiracılı güvenli doküman asistanı, `A1`–`A5`/`G0`–`G4`, kabul testleri ve 100 puanlık rubrik |

> [!info] İş Akışı Şablonlarının Konumu
> İş akışı ve görev şablonları ayrı bir dosya yerine doğrudan ilgili modüllerde yer alır: [[K04-prompt-vs-sistem-dusuncesi|K04]], [[K07-gorev-tanimi-ve-spesifikasyon|K07]], [[Y12-slash-komutlari-ve-skills|Y12]] ve [[A02-claude-code-skill-ve-komut-referansi|A02]]. Toplam kasa envanteri **98 içerik dosyası** (+ depo özeti `README.md` = 99 `.md`)dır.

---

## Çekirdek 7 (Taşıyıcı Kolonlar)

1. [[K01-yapay-zeka-gercekte-nedir|K01 — Yapay Zekâ Gerçekte Nedir?]]
2. [[K03-baglam-muhendisligi|K03 — Bağlam Mühendisliği]]
3. [[K04-prompt-vs-sistem-dusuncesi|K04 — Prompt vs Sistem Düşüncesi]]
4. [[K05-iterasyon-zihniyeti|K05 — İterasyon Zihniyeti]]
5. [[K10-ai-operatoru-zihniyeti|K10 — AI Operatörü Zihniyeti]]
6. [[Y01-claude-code-anatomisi|Y01 — Claude Code Anatomisi]]
7. [[G02-prompt-injection-nedir|G02 — Prompt Injection Nedir?]]

---

## Modül Tamamlama Şablonu

Her modülü çalıştığında notunun altına şu dört maddelik bloğu ekle veya kişisel defterinde takip et. Dördü tamamlanmadan modül bitmiş sayılmaz:

```markdown
## Durum
- [x] Okundu
- [x] Egzersiz uygulandı — YYYY-MM-DD — kısa kanıt
- [x] Saldırı/savunma bölümü kendi projeme uygulandı
- [ ] Kendi notum eklendi
```

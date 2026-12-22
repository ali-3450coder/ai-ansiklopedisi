---
id: "S04"
baslik: "Sözlük ve Kısaltmalar (1943 → 2026)"
aliases:
  - "AI Sözlüğü"
  - "Glossary"
  - "S04 Sözlük"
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
  - "ai/sozluk"
  - "ai/referans"
---

# S04 — Sözlük ve Kısaltmalar (1943 → 2026)

> Yazılım mühendisliği öğrencisi için temel AI kavramlarının, klasik algoritmaların, derin öğrenme mimarilerinin, modern LLM/ajan mühendisliği terimlerinin ve güvenlik/hukuk kısaltmalarının derlenmiş sözlüğü (**92 terim**).
> `R01 §7.3`'teki 11 çekirdek terim yıldız (`*`) ile işaretlenmiştir ve eksiksiz korunmuştur.

---

## 1. Tarih, Felsefe ve Klasik AI (1943–2005)

| Terim / Kısaltma | Açılım / Tanım |
|---|---|
| **AI (Artificial Intelligence)** | İnsan zekâsıyla ilişkilendirilen görevleri gerçekleştiren her türlü yazılım veya sistemin şemsiye adı (kural tabanlı satranç motoru dahil). |
| **AI Kışı (AI Winter)** | Aşırı beklenti ve donanım/teori darboğazları sonucu yapay zekâ fonlarının ve kurumsal ilginin keskin biçimde düştüğü dönemler (1. Kış ~1974–1980, 2. Kış ~1987–1993). |
| **Alpha-Beta Budama** | Minimax arama ağacında sonucu değiştirmeyecek dalları erken eleyerek arama süresini ciddi biçimde azaltan optimizasyon. |
| **A* (A-Star) Arama** | Gerçek maliyet $g(n)$ ile sezgisel tahmin $h(n)$ toplamını ($f(n)=g(n)+h(n)$) en küçükleyerek en kısa yolu bulan bilgi destekli arama algoritması. |
| **Bayes Teoremi** | Yeni kanıt ($D$) gözlendiğinde bir hipotezin ($H$) olasılığını güncelleyen kural: $P(H \mid D) = P(D \mid H)P(H)/P(D)$. |
| **Bias–Variance Ödünleşimi** | Modelin yetersiz kapasite kaynaklı sistematik hatası (bias) ile eğitim verisindeki gürültüye aşırı duyarlılığı (variance) arasındaki temel denge. |
| **Çin Odası (Chinese Room)** | John Searle'ün (1980) sözdizimsel kural işlemenin (syntax) gerçek anlamsal kavrayış (semantics) yaratmayacağını savunduğu düşünce deneyi. |
| **GOFAI** | *Good Old-Fashioned AI* — Sembolik mantık, arama ve insan eliyle yazılmış kurallara dayanan klasik yapay zekâ yaklaşımı. |
| **Heuristik (Sezgisel)** | Optimal sonucu garanti etmese de arama uzayında hızlı ve makul yön sağlayan kural veya tahmin fonksiyonu. |
| **Karar Ağacı (Decision Tree)** | Veriyi özellik eşiklerine göre ardışık dallara ayırarak sınıflandırma veya regresyon yapan yorumlanabilir ML algoritması. |
| **McCulloch–Pitts Nöronu** | 1943'te önerilen ilk matematiksel yapay nöron modeli; ikili girdileri toplayıp eşik değerle karşılaştıran mantıksal kapı öncülü. |
| **MCTS** | *Monte Carlo Tree Search* — Rastgele simülasyonlarla oyun ağaçlarını seçici olarak genişleten arama yöntemi (AlphaGo'nun kritik bileşeni). |
| **Minimax** | İki oyunculu sıfır toplamlı oyunlarda rakibin en iyi hamlesini varsayarak kendi en iyi hamlesini seçen karar algoritması. |
| **Overfitting (Aşırı Uyum)** | Modelin eğitim verisindeki gürültüyü ezberleyip görülmemiş test verisinde genelleme yeteneğini kaybetmesi. |
| **Perceptron** | Frank Rosenblatt'ın (1958) ağırlıkları veriden güncelleyebilen ilk öğrenen doğrusal sınıflandırıcı modeli (XOR gibi doğrusal ayrılamayan problemleri tek katmanda çözemez). |
| **Random Forest** | Birden fazla karar ağacını rastgele veri ve özellik alt kümeleriyle eğitip oylama/ortalama alan topluluk (ensemble) yöntemi. |
| **Sembolik AI** | Bilgiyi insan tarafından okunabilen mantıksal önermeler, kurallar ve sembollerle temsil eden yaklaşım (ör. MYCIN, DENDRAL). |
| **SVM (Support Vector Machine)** | Sınıflar arasındaki kenar boşluğunu (margin) en büyükleyen ve çekirdek (kernel) hilesiyle doğrusal olmayan ayrım yapabilen klasik ML yöntemi. |
| **Turing Testi (Taklit Oyunu)** | Alan Turing'in (1950) "Makineler düşünebilir mi?" sorusu yerine önerdiği, yazılı diyalogda makinenin insandan ayırt edilip edilemediğini ölçen davranışsal ölçüt. |
| **Underfitting (Yetersiz Uyum)** | Modelin verideki temel örüntüleri bile öğrenemeyecek kadar basit kalması durumu (yüksek bias). |
| **Uzman Sistem (Expert System)** | Belirli bir alanda insan uzman bilgisini `IF-THEN` kuralları ve bir çıkarım motoruyla kodlayan 1980'lerin AI yazılımları. |

---

## 2. Derin Öğrenme, Matematik ve Mimariler

| Terim / Kısaltma | Açılım / Tanım |
|---|---|
| **Aktivasyon Fonksiyonu** | Nöronun doğrusal toplamına doğrusal olmayanlık katan fonksiyon (Sigmoid, Tanh, ReLU, GELU, SiLU); olmadan derin ağ tek doğrusal denkleme çöker. |
| **Attention (Dikkat)** `*` | Token'ların bağlamdaki diğer token'lara bağlama duyarlı olarak "önem verme" mekanizması (Self-Attention'da Q, K, V matrisleriyle hesaplanır). |
| **Backpropagation** | Çıktıdaki hatanın (loss) türevini zincir kuralıyla çıktıdan girdiye doğru geriye yayarak tüm ağırlıkların gradyanını verimli hesaplama algoritması. |
| **Batch Normalization / LayerNorm** | Derin ağlarda aktivasyon dağılımlarını kararlı tutarak eğitimi hızlandıran ve gradyan patlamasını/sönmesini azaltan normalizasyon katmanları (Transformer'larda `LayerNorm` / `RMSNorm`). |
| **CNN** | *Convolutional Neural Network* — Uzamsal örüntüleri paylaşılabilir filtre (kernel) taramalarıyla öğrenen, bilgisayarlı görünün temel mimarisi. |
| **Cross-Entropy Loss** | Tahmin edilen olasılık dağılımı ile gerçek etiket arasındaki sapmayı ölçen sınıflandırma ve dil modelleme kayıp fonksiyonu. |
| **CUDA** | NVIDIA'nın GPU'ları genel amaçlı paralel matris hesaplamalarında kullanmayı sağlayan yazılım platformu (2012 derin öğrenme patlamasının altyapısı). |
| **Difüzyon Modeli (Diffusion)** | Veriye aşamalı gürültü ekleyip bu süreci tersine çevirerek (denoising) görsel/ses/video üreten üretken model ailesi. |
| **DL (Deep Learning)** | Çok katmanlı yapay sinir ağlarıyla ham veriden hiyerarşik temsiller öğrenen makine öğrenmesi alt dalı. |
| **Dropout** | Eğitim sırasında nöronların belirli bir oranını rastgele kapatarak aşırı uyumu azaltan düzenlileştirme tekniği. |
| **Embedding (Gömme)** `*` | Token, kelime veya metnin anlamsal yakınlığı geometrik uzaklıkla ifade eden yoğun sayısal vektör temsili. |
| **Epoch** | Eğitim veri kümesinin tamamının model tarafından bir kez baştan sona işlenmesi. |
| **GAN** | *Generative Adversarial Network* — Üreteç (Generator) ile Ayırt Edici (Discriminator) ağlarının sıfır toplamlı oyunla birbirini geliştirdiği üretken mimari (2014). |
| **GenAI (Üretken AI)** | Mevcut veriyi sınıflandırmaktan öte yeni metin, görsel, ses veya kod üreten derin öğrenme alt kümesi. |
| **Gradyan İnişi (Gradient Descent)** | Kayıp fonksiyonunun en dik azalış yönünde ağırlıkları küçük adımlarla (learning rate) güncelleyen optimizasyon algoritması. |
| **Kaybolan / Patlayan Gradyan** | Derin veya uzun ardışık ağlarda (ör. klasik RNN) geri yayılan türevlerin üstel olarak sıfıra çökmesi veya sonsuza büyümesi problemi. |
| **Kosinüs Benzerliği** | İki vektörün uzunluklarından bağımsız olarak aralarındaki açının kosinüsüyle yön/anlam benzerliğini ölçen metrik (`-1`..`+1`). |
| **LSTM / GRU** | Kaybolan gradyan sorununu kapı mekanizmalarıyla (unutma, giriş, çıkış kapıları) hafifleten gelişmiş yinelemeli sinir ağları. |
| **MLP** | *Multi-Layer Perceptron* — Tam bağlı (dense) katmanlardan ve doğrusal olmayan aktivasyonlardan oluşan klasik ileri beslemeli sinir ağı. |
| **Parametre / Ağırlık** `*` | Modelin eğitim sırasında öğrendiği ve bilgisinin saklandığı sayısal katsayı (modern LLM'lerde milyar/trilyon ölçeğinde). |
| **Q / K / V (Query, Key, Value)** | Self-Attention'da her token'ın "ne aradığı" (Q), "kendini nasıl tanıttığı" (K) ve "eşleşirse hangi bilgiyi aktaracağı" (V) vektörleri. |
| **ReLU** | *Rectified Linear Unit* — $f(x) = \max(0, x)$; hesaplaması ucuz ve gradyan sönmesine Sigmoid'den çok daha dayanıklı aktivasyon fonksiyonu. |
| **ResNet (Artık Bağlantı)** | Katman çıktısına girdiyi doğrudan ekleyen ($F(x)+x$) skip connection mimarisi; yüzlerce katmanlı ağların eğitilmesini mümkün kıldı (2015). |
| **RNN** | *Recurrent Neural Network* — Gizli durumunu bir sonraki zaman adımına taşıyarak sıralı veri işleyen ağ ailesi (paralelleştirme darboğazı taşır). |
| **Softmax** | Gerçek sayı vektörünü (logits) toplamı `1.0` olan geçerli bir olasılık dağılımına dönüştüren fonksiyon. |
| **Transformer** | 2017 *Attention is All You Need* makalesinde tanıtılan, yinelemeyi (RNN) tamamen bırakıp paralelleştirilebilir Self-Attention kullanan modern AI omurgası. |
| **VAE** | *Variational Autoencoder* — Veriyi olasılıksal bir örtük uzaya (latent space) sıkıştırıp yeniden üretebilen üretken model. |
| **Word2Vec** | Kelimelerin bağlamsal eş-görünürlüğünden anlamlı yoğun vektör temsilleri üreten klasik NLP yöntemi (2013; ünlü *kral − erkek + kadın ≈ kraliçe* analojisi). |

---

## 3. Modern LLM, Inference ve Eğitim (2018–2026)

| Terim / Kısaltma | Açılım / Tanım |
|---|---|
| **Adaptive Thinking** | Modelin problemin zorluğuna göre düşünme (reasoning) derinliğini dinamik ayarladığı modern API modu (ör. Claude 4.7+/5.x `thinking: {"type": "adaptive"}`). |
| **Autoregressive (Özbağlanımlı)** | Modelin her adımda önceki tüm token'lara bakarak tek bir sonraki token'ı üretip bağlama eklemesi çalışma biçimi. |
| **Bağlam Penceresi (Context Window)** | Modelin tek bir istekte işleyebildiği toplam token üst sınırı (girdi + sistem talimatı + araç çıktıları + çıktı paylaşılır). |
| **BPE (Byte-Pair Encoding)** | Sık yan yana gelen karakter/bayt çiftlerini birleştirerek alt-kelime (subword) sözlüğü oluşturan yaygın tokenizasyon algoritması. |
| **CoT (Chain-of-Thought)** | Modelin nihai cevaba atlamadan ara akıl yürütme adımlarını açıkça ürettiği teknik/yetenek. |
| **DPO** | *Direct Preference Optimization* — Ayrı bir ödül modeli kurmadan tercih çiftlerinden doğrudan politika optimizasyonu yapan hizalama yöntemi. |
| **Emergence (Yeni Beliren Özellik)** | Model ölçeği ve veri büyüdüğünde küçük modellerde görülmeyen yeteneklerin aniden ortaya çıkması olgusu (ör. bağlam içi öğrenme). |
| **Fine-Tuning (İnce Ayar)** | Önceden eğitilmiş temel modelin ağırlıklarını daha küçük, göreve özgü veriyle güncelleyerek uzmanlaştırma. |
| **FlashAttention** | GPU bellek hiyerarşisini (SRAM vs HBM) verimli kullanarak Self-Attention'ı bellek-dostu ve yaklaşık matematiksel eşdeğerlikle hızlandıran çekirdek. |
| **GRPO** | *Group Relative Policy Optimization* — PPO'daki ayrı critic modelini kaldırıp aynı soru için üretilen cevap grubunun göreli ödüllerini kullanan RL algoritması (DeepSeek-R1 ile yaygınlaştı). |
| **Halüsinasyon** `*` | Modelin kendinden emin ve akıcı bir tonda gerçekte olmayan, uydurma veya kaynağa aykırı bilgi üretmesi. |
| **Hizalama (Alignment)** `*` | Modeli faydalı, zararsız ve dürüst davranmaya (kullanıcı niyetine ve güvenlik ilkelerine) ayarlama süreci. |
| **ICL (In-Context Learning)** | Modelin ağırlıkları değişmeden yalnızca bağlama konulan örneklerden (few-shot) yeni görevi öğrenebilmesi. |
| **Inference (Çıkarım)** `*` | Eğitilmiş ve ağırlıkları sabitlenmiş modelin verilen girdiye göre ileri geçişle cevap üretmesi süreci. |
| **KV Cache** | Autoregressive üretimde önceki token'ların Key ve Value vektörlerini önbellekte tutarak her adımda baştan hesaplamayı önleyen bellek mekanizması. |
| **LLM (Large Language Model)** | Milyarlarca parametreli, internet ölçeğinde metin/kod üzerinde eğitilmiş büyük dil modeli. |
| **LoRA / QLoRA** | *Low-Rank Adaptation* — Tüm ağırlıkları güncellemek yerine küçük düşük rütbeli adaptör matrisleri eğiten verimli ince ayar yöntemi (QLoRA nicelemeyle birleştirir). |
| **MoE (Mixture-of-Experts)** | Her token için yalnızca belirli uzman alt-ağlarını (experts) aktive eden seyrek mimari (toplam kapasite yüksek, token başına hesaplama düşüktür). |
| **Niceleme (Quantization)** | Model ağırlıklarını FP16/BF16 yerine INT8/INT4 gibi daha düşük bit hassasiyetinde saklayarak VRAM ve gecikmeyi azaltma. |
| **Prefill / Decode** | LLM çıkarımının iki fazı: girdi token'larının paralel işlendiği *prefill* ve çıktı token'larının tek tek üretildiği *decode*. |
| **Reasoning Model / RLVR** | Doğrulanabilir ödüllerle pekiştirmeli öğrenme (*Reinforcement Learning with Verifiable Rewards*) sayesinde çıkarım zamanında uzun muhakeme yürüten modeller (o1, o3, DeepSeek-R1 vb.). |
| **RLHF** `*` | *Reinforcement Learning from Human Feedback* — İnsan tercihlerinden eğitilen ödül modeliyle LLM'i hizalama eğitimi. |
| **RoPE** | *Rotary Positional Embedding* — Token konumlarını Q ve K vektörlerine döndürme matrisiyle gömen modern göreli konum kodlama yöntemi. |
| **Scaling Laws (Ölçeklenme Yasaları)** | Model parametresi, eğitim verisi ve hesaplama bütçesi (FLOPs) ile kayıp arasındaki deneysel güç yasası ilişkileri (ör. Kaplan 2020, Chinchilla 2022). |
| **SFT** | *Supervised Fine-Tuning* — Temel modelin talimat-yanıt çiftleriyle denetimli olarak asistan biçimine alıştırıldığı aşama. |
| **Temperature / Top-p / Top-k** | Çıktı logitlerinden bir sonraki token seçilirken rastgeleliği ve aday havuzunu kontrol eden örnekleme parametreleri (not: bazı modern API sürümlerinde devre dışı — bkz. [[S03-model-surum-ve-protokol-referansi\|S03]]). |
| **Test-Time Compute** | Daha büyük model eğitmek yerine çıkarım anında daha fazla düşünme token'ı veya arama bütçesi harcayarak doğruluk artırma paradigması. |
| **Token** `*` | Modelin metni parçalayarak işlediği en küçük sayısal birim (kelime, alt-kelime, noktalama veya bayt parçası; Türkçe'de İngilizceye kıyasla genellikle daha fazla token üretilir). |

---

## 4. Ajanlar, Mühendislik, Güvenlik ve Yönetişim

| Terim / Kısaltma | Açılım / Tanım |
|---|---|
| **A2A (Agent2Agent)** | Google'ın Nisan 2025'te tanıtıp Linux Foundation'a devrettiği, ajanlar arası iletişim ve görev devri protokolü (Agent Cards, HTTP/JSON-RPC/SSE/gRPC). |
| **AAIF** | *Agentic AI Foundation* — 9 Aralık 2025'te Linux Foundation bünyesinde kurulan, MCP, `AGENTS.md` ve `goose` gibi açık ajan standartlarını yöneten vakıf. |
| **AI SBOM** | *AI Software Bill of Materials* — Bir AI sistemindeki model, ağırlık formatı, veri kümesi, paket ve araç bağımlılıklarının izlenebilir envanteri. |
| **ASR** | *Attack Success Rate* — Belirli bir saldırı kümesinde savunmayı aşmayı başaran girişimlerin oranı (tespit ve red-team metriği). |
| **Bağlam Mühendisliği** | Prompt yazmanın ötesinde; rol, görev, veri, kısıt, araç çıktısı ve güven sınırlarını bütçe içinde en verimli şekilde kurgulama disiplini. |
| **Defense-in-Depth** | Tek bir filtreye güvenmek yerine birden çok bağımsız (ve en az biri deterministik) savunma katmanı kurma ilkesi. |
| **Eval (Değerlendirme)** | Model, prompt veya ajan performansını tekil gözlem yerine sabit vaka kümesi ve tekrarlanabilir puanlayıcılarla ölçme süreci. |
| **EU AI Act** | AB'nin risk temelli Yapay Zekâ Yasası (`Regulation (EU) 2024/1689`) ve `Digital Omnibus` (`2026/1744`) uyum takvimi. |
| **Excessive Agency** | Bir ajana görevi için gerekenden fazla araç, yazma yetkisi veya otonomi verilmesi (OWASP **LLM06**). |
| **Fail-Closed** | Bir güvenlik kontrolü veya hook hata verdiğinde eylemi varsayılan olarak **engelleme** davranışı (tersi: `fail-open`). |
| **HITL** | *Human-in-the-Loop* — Geri dönüşü pahalı veya riskli eylemlerden önce insan onayı zorunluluğu. |
| **ISO/IEC 42001** | Yapay Zekâ Yönetim Sistemi (AIMS) için uluslararası, sertifikalandırılabilir yönetişim standardı. |
| **Jailbreak** `*` | Modelin güvenlik eğitimini/korkuluklarını rol yapma, çerçeveleme, çok turlu tırmanış vb. tekniklerle aşma girişimi. |
| **MCP** | *Model Context Protocol* — Anthropic tarafından geliştirilen, ajanların dış araç ve veri kaynaklarına bağlanmasını standartlaştıran açık protokol (AAIF kurucu projesi). |
| **Model Poisoning** | Eğitim, ince ayar veya RAG verisine kasıtlı zararlı/arka kapılı örnekler sokarak model davranışını bozma saldırısı (OWASP **LLM04**). |
| **NIST AI RMF 1.0** | ABD Ulusal Standartlar Enstitüsünün dört çekirdek işlevli (Govern, Map, Measure, Manage) risk yönetimi çerçevesi. |
| **OWASP LLM Top 10 (2025)** | Büyük dil modeli uygulamalarındaki en kritik 10 güvenlik riskinin güncel endüstri listesi (tam liste: [[S03-model-surum-ve-protokol-referansi\|S03]]). |
| **Prompt Injection** `*` | Güvenilmez veri içine gizlenmiş talimatlarla modelin asıl görevini veya yetki sınırını kaçırma saldırısı (OWASP **LLM01**). |
| **RAG** `*` | *Retrieval-Augmented Generation* — Cevap üretmeden önce dış bilgi havuzundan ilgili belgeleri çekip bağlama ekleme mimarisi. |
| **ReAct** | *Reason + Act + Observe* — Ajanın düşünüp araç çağırdığı, sonucu gözlemleyip hedefe ulaşana dek döngüyü sürdürdüğü mimari desen. |
| **Red-Teaming** | Bir AI sistemini yetkili ve kontrollü biçimde saldırgan gözüyle sınayarak zayıflıkları tespit etme ve ölçme pratiği. |
| **Safetensors** | Çalıştırılabilir kod içermeden yalnızca tensör verisi depolayan güvenli ağırlık biçimi (`pickle` kaynaklı RCE riskine karşı standart). |
| **Slopsquatting** | Modelin halüsinasyonla uydurduğu paket adını saldırganın önceden paket deposuna (PyPI/npm) yükleyerek kurbanlara zararlı kod indirtmesi saldırısı. |

---

## İlişkili Modüller

- [[S00-ansiklopedi-moc|S00 — Master MOC]] *(ÖNKOŞUL)*
- [[S03-model-surum-ve-protokol-referansi|S03 — Model, Sürüm ve Protokol Referansı]] *(UYGULAMA)*
- [[S05-yol-haritasi-ve-kaynak-indeksi|S05 — Yol Haritası ve Kaynak İndeksi]] *(UYGULAMA: birincil makaleler)*

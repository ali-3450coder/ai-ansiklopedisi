---
id: "T02"
baslik: "Uzman Sistemler, İkinci Kış ve İstatistiksel Dönüş (1974–2005)"
aliases:
  - "Uzman Sistemler ve İkinci AI Kışı"
  - "Deep Blue ve İstatistiksel ML"
  - "T02 Tarih"
katman: "TARIH"
seviye: 1
tur: "modul"
durum: "aktif"
kritiklik: "standart"
onkosul:
  - "T01"
cerceve: "genel"
kaynak:
  - "Cortes & Vapnik (1995), Russell & Norvig, klasik AI literatürü"
son_dogrulama: "2026-12-22"
tags:
  - "ai/tarih"
  - "ai/uzman-sistemler"
  - "ai/klasik-ml"
---

# T02 — Uzman Sistemler, İkinci Kış ve İstatistiksel Dönüş (1974–2005)

> İlk AI Kışı'ndan çıkan araştırmacılar "her şeyi çözen genel zekâ" hayalini bir kenara bırakıp **dar bir alandaki insan uzmanlığını kural olarak kodlamaya** yöneldi.
> Bu karar 1980'lerde milyarlarca dolarlık uzman sistem patlamasını, ardından bakım çöküşüyle **İkinci AI Kışı**'nı, nihayetinde ise **veriden istatistiksel öğrenme** devrimini doğurdu.

---

## 1. Sezgi ve Zaman Çizelgesi

Bu 30 yıllık dönemin ana ekseni şudur: **"Kuralları insan mı yazsın, yoksa makine veriden olasılık olarak mı çıkarsın?"**

```mermaid
flowchart LR
    D["1965-1975: DENDRAL ve MYCIN (Kural Tabanlı Uzman Sistemler)"] --> E["1980-1987: Ticari Patlama (XCON, Lisp Makineleri, Prolog)"]
    E --> W["1987-1993: 2. AI Kışı (Bakım Krizi ve Donanım Kırılması)"]
    W --> S["1990'lar: İstatistiksel ML (Bayes, SVM, Random Forest)"]
    W --> DB["1997: Deep Blue (Kasparov'a Karşı Arama Zaferi)"]
    S --> DL["2006+: Derin Öğrenme Hazırlığı (T03)"]
```

---

## 2. Uzman Sistemler Çağı: DENDRAL, MYCIN, Lisp ve Prolog

1970'lerin sonunda "güçlü yöntem" yerine **bilgiye dayalı sistemler** öne çıktı. Fikir sadeydi: uzmanlığı iki ayrı bileşene böl:

```text
+-----------------------+       +-------------------------+
|    BİLGİ TABANI       | ----> |     ÇIKARIM MOTORU      | ----> Karar + Açıklama
| (IF-THEN Kuralları)   | <---- | (İleri / Geri Zincir)   |
+-----------------------+       +-------------------------+
```

- **DENDRAL (Stanford):** Kütle spektrometresi verilerinden kimyasal molekül yapısını tahmin eden ilk etkili uzman sistem.
- **MYCIN (Stanford):** Bakteriyel kan enfeksiyonlarını teşhis edip antibiyotik öneren kural tabanlı sistem (~yüzlerce `IF-THEN` kuralı ve kesinlik katsayıları / *certainty factors*).
  - Bugünkü AI tartışmalarıyla çarpıcı paralelliği: MYCIN klinik olarak başarılı sonuçlar üretmesine rağmen hukuki sorumluluk, entegrasyon ve veri girişi sürtünmesi yüzünden hastanelerde yaygınlaşmadı.
- **XCON (R1 — DEC):** Bilgisayar donanım yapılandırmalarını otomatikleştirerek şirketlere milyonlarca dolarlık yıllık tasarruf sağlayan ticari dönüm noktası.
- **Lisp ve Prolog:**
  - **Lisp:** Liste işleme, sembolik manipülasyon ve dinamik yapı nedeniyle ABD'deki AI araştırmalarının ana dili oldu; özel **Lisp makineleri** üretildi.
  - **Prolog:** Bildirimsel (declarative) mantık programlama dili olarak Avrupa ve Japonya'nın *Beşinci Nesil Bilgisayar Sistemi* projesinin omurgasını oluşturdu.

---

## 3. İkinci AI Kışı (1987–1993): Bakım Kırılması ve Kural Darboğazı

Uzman sistemler neden çöktü? Yazılım mühendisliği açısından ders niteliğinde 4 neden vardır:

1. **Bilgi Edinme Darboğazı (Knowledge Acquisition Bottleneck):** Uzmanlar sezgisel olarak kullandıkları bilgiyi açık `IF-THEN` kurallarına dökmekte zorlanıyordu.
2. **Kırılganlık (Brittleness):** Kural kapsamının dışına bir santim çıkıldığında sistem zarifçe düşmek (graceful degradation) yerine saçma veya felaket sonuçlar veriyordu.
3. **Bakım Patlaması:** Kural sayısı yüzlerden binlere çıktıkça yeni bir kuralın eski kurallarla çelişip çelişmediğini denetlemek imkânsızlaştı; sistem karmaşıklığı $O(N^2)$ etkileşim maliyeti üretti.
4. **Donanım Kırılması:** Özel amaçlı ve pahalı Lisp makineleri, genel amaçlı ve hızla ucuzlayan iş istasyonları/PC'ler karşısında rekabet gücünü kaybetti (1987 pazarı çöktü).

---

## 4. İstatistiksel Dönüş (1990'lar): Kuraldan Veriye Geçiş

İkinci Kış'tan sonra yapay zekâ sessizce yeniden adlandırıldı ve matematiksel temele oturdu: *veri madenciliği, istatistiksel öğrenme, makine öğrenmesi*. Araştırmacılar belirsizliği yok saymak yerine **olasılık teorisini** merkeze aldı.

| Yaklaşım | Temel Fikir | Neden Önemliydi? | Ansiklopedi Bağı |
|---|---|---|---|
| **Naive Bayes ve Bayes Ağları** | Koşullu olasılık ve yeni kanıtla inanç güncelleme ($P(H\mid D)$) | Spam filtreleme ve tıbbi teşhiste belirsizliği doğrudan modelledi | [[M01-yapay-zeka-icin-matematik-ve-istatistik\|M01]] |
| **Support Vector Machines (SVM, 1995)** | Sınıflar arası marjı en büyükleyen düzlem + *kernel trick* | Cortes & Vapnik: yüksek boyutlu veride (ör. metin sınıflandırma) güçlü ve teorik garantili genelleme | [[M04-klasik-makine-ogrenmesi-gozetimli\|M04]] |
| **Karar Ağaçları, Bagging ve Random Forest** | Ağaçları topluluk (ensemble) hâlinde oylatarak varyansı düşürme | Tablolu (tabular) iş verilerinde hâlâ derin ağlara karşı son derece rekabetçi | [[M04-klasik-makine-ogrenmesi-gozetimli\|M04]] |
| **HMM (Gizli Markov Modelleri)** | Gözlemlenemeyen durum geçişlerini olasılıksal modelleme | 1990'ların ve 2000'lerin konuşma tanıma (ASR) ve biyoinformatik standardı | [[D03-dizi-modelleri-rnn-lstm-ve-gru\|D03]] |

### Örnek: Bayes Güncellemesi ile Basit Uzman Sistemi Karşılaştırması
Kural tabanlı sistem *"ateş VE öksürük ⇒ grip"* gibi keskin bir eşik kurarken; istatistiksel yaklaşım *"verilen semptomlarda her hipotezin olasılığı nedir?"* sorusunu sorar ve yeni veri geldikçe dağılımı günceller:

```text
Kural Tabanlı (1980'ler) : Veri -> Elle yazılmış IF-THEN -> Keskin karar (kırılgan)
İstatistiksel ML (1990'lar): Veri -> Matematiksel optimizasyon -> Olasılık dağılımı (kalibre)
```

---

## 5. 1997 — Deep Blue vs Kasparov: Arama ve Öğrenme Kırılması

Mayıs 1997'de IBM'in **Deep Blue** süper bilgisayarı, dünya satranç şampiyonu Garry Kasparov'u yendi. Bu zafer tarihsel bir eşikti; ancak **nasıl** kazanıldığını doğru okumak gerekir:

- **Deep Blue öğrenmedi.** Özel tasarlanmış satranç işlemcileriyle saniyede yüz milyonlarca pozisyonu tarayan, büyükustaların yazdığı değerlendirme fonksiyonlarını ve **Alpha-Beta budamalı Minimax** aramasını kullanan bir **kaba kuvvet + sezgisel arama** mühendisliği şaheseriydi ([[M02-arama-algoritmalari-ve-oyun-agaclari|M02]]).
- Satranç gibi **kapalı, tam gözlemlenebilir ve deterministik** bir oyunda donanım + arama insanı geçebiliyordu.
- Fakat Go gibi dallanma faktörü çok daha büyük oyunlarda, ya da görüntü/dil gibi **kuralları yazılamayan** açık dünya problemlerinde Deep Blue'nun yaklaşımı çalışmadı. Bu sınırın aşılması için 2012 derin öğrenme ve 2016 AlphaGo devrimlerini ([[T03-derin-ogrenme-devrimi-ve-imagenet-cagi|T03]]) beklemek gerekti.

| Özellik | Deep Blue (1997) | AlphaGo (2016 — ön bakış) |
|---|---|---|
| Temel mekanizma | Alpha-Beta arama + elle yazılmış değerlendirme | Derin sinir ağları + RL + MCTS |
| Oyun uzayı | Satranç (görece dar dallanma) | Go (çok geniş dallanma — sezgisel politika şart) |
| Bilginin kaynağı | İnsan uzman + açılış kitabı | Oyun verisi + kendi kendine oynama (self-play) |
| Genel aktarılabilirlik | Sadece satranç | Genel RL + arama mimarisi |

---

## 6. Mühendislik Dersi / Bugüne Etkisi

1. **Karmaşık kural motorları bakım borcudur:** Bir sorunu yüzlerce `if/elif/else` ve regex ile çözmeye çalışırken 1980'lerin uzman sistem tuzağına düşebilirsin. Deterministik olması gereken **iş kuralları ve güvenlik kapıları** kodda kalmalı ([[G11-guven-sinirlari-ve-en-az-yetki|G11]]), belirsiz örüntü tanıma ise öğrenen modellere bırakılmalıdır.
2. **En iyi çözüm her zaman derin öğrenme değildir:** Tablolu veride (tabular data), az veriyle ve yorumlanabilirlik gerektiğinde 1990'ların mirası olan **Random Forest / Gradient Boosting / SVM / Lojistik Regresyon** hâlâ modern LLM'lerden daha ucuz, hızlı ve doğrudur.
3. **Arama ve öğrenme rakip değil ortaktır:** Deep Blue yalnızca aramaydı; AlphaGo aramayı öğrenmeyle birleştirdi; bugünkü **o1/o3/R1** akıl yürütme modelleri ([[L04-reasoning-modelleri-ve-test-time-compute|L04]]) yine çıkarım zamanı aramasını/düşünmesini öğrenilmiş temsillerle birleştirir.
4. **Açıklanabilirlik ve sorumluluk ürünleşmenin ön koşuludur:** MYCIN dersi bugün AB AI Yasası ve sağlık/finans denetimlerinde ([[HUK01-ai-etik-hukuk-ve-yonetisim|HUK01]]) aynen geçerlidir.

---

## 7. Kendini Sına

1. Uzman sistemlerin 1980'lerin sonunda çökmesine neden olan dört ana faktörden ikisini yazılım mühendisliği açısından açıkla.
2. Deep Blue'nun Garry Kasparov'u yenmesi neden "makine öğrenmesinin zaferi" değil de "arama ve donanım mühendisliğinin zaferi" olarak adlandırılır?
3. Bugünkü bir bankacılık kredi onay veya spam sınıflandırma probleminde neden kural tabanlı sistem + klasik ML hibrit yaklaşımı düşünülmelidir?

### Cevap Anahtarı
1. Örneğin **(a) Bakım patlaması:** Kural sayısı arttıkça çelişki ve yan etki denetimi yönetilemez hâle gelir; **(b) Kırılganlık:** Kuralların dışında kalan uç vakalarda sistem zarif bozulma yerine tamamen hatalı davranır (ayrıca bilgi edinme darboğazı ve Lisp donanım kırılması).
2. Deep Blue kendi oyun deneyiminden ağırlık öğrenmedi; insan uzmanların tanımladığı pozisyon değerlendirme kurallarını yüksek hızlı özel donanım ve Alpha-Beta budamalı arama ağaçlarıyla çalıştırdı.
3. Yasal sınırlar, yetki kontrolleri ve kesin eşikler deterministik kurallarla güvenceye alınır (denetlenebilirlik ve güvenlik); yüksek boyutlu, belirsiz davranış örüntüleri ise klasik istatistiksel ML modelleriyle (ör. gradyan artırılmış ağaçlar, lojistik regresyon) olasılıksal olarak değerlendirilir.

---

## İlişkili Modüller

- [[T01-yapay-zekanin-dogusu-ve-klasik-donem|T01 — Yapay Zekânın Doğuşu ve Klasik Dönem]] *(ÖNKOŞUL)*
- [[T03-derin-ogrenme-devrimi-ve-imagenet-cagi|T03 — Derin Öğrenme Devrimi ve ImageNet Çağı]] *(ÖNKOŞUL → Devam)*
- [[M02-arama-algoritmalari-ve-oyun-agaclari|M02 — Arama Algoritmaları ve Oyun Ağaçları]] *(UYGULAMA: Minimax, Alpha-Beta, MCTS)*
- [[M03-mantik-bilgi-temsili-ve-olasiliksal-modeller|M03 — Mantık, Bilgi Temsili ve Olasılıksal Modeller]] *(UYGULAMA)*
- [[M04-klasik-makine-ogrenmesi-gozetimli|M04 — Klasik Makine Öğrenmesi (Gözetimli)]] *(UYGULAMA)*
- [[HUK01-ai-etik-hukuk-ve-yonetisim|HUK01 — EU AI Act, KVKK/GDPR ve Yönetişim]] *(RİSK: yüksek riskli karar ve açıklanabilirlik)*

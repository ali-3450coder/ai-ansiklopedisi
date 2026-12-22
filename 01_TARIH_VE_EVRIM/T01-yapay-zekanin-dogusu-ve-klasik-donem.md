---
id: "T01"
baslik: "Yapay Zekânın Doğuşu ve Klasik Dönem (1943–1974)"
aliases:
  - "Yapay Zekanın Doğuşu"
  - "Turing Testi ve Perceptron"
  - "İlk AI Kışı"
  - "T01 Tarih"
katman: "TARIH"
seviye: 1
tur: "modul"
durum: "aktif"
kritiklik: "standart"
onkosul:
  - "S00"
cerceve: "genel"
kaynak:
  - "Turing (1950), McCulloch & Pitts (1943), Rosenblatt (1958), Minsky & Papert (1969), Searle (1980)"
son_dogrulama: "2026-12-22"
tags:
  - "ai/tarih"
  - "ai/klasik"
  - "ai/felsefe"
---

# T01 — Yapay Zekânın Doğuşu ve Klasik Dönem (1943–1974)

> Modern büyük dil modellerinin arkasındaki yapay nöron fikri, sohbet botu yanılsaması ve aşırı beklenti sonrası fon çöküşleri **2020'lerde icat edilmedi**; tamamı 1943–1974 arasında şekillendi.
> Bu modül, bir yazılım mühendisine "bugün neden böyle bir mimari ve beklenti döngüsü yaşıyoruz?" sorusunun ilk cevabını verir.

---

## 1. Sezgi ve Zaman Çizelgesi

İkinci Dünya Savaşı sonrasında hesaplama makineleri yalnızca balistik tablo veya şifre çözmek için değil, **akıl yürütme ve algılama** süreçlerini taklit etmek için düşünülmeye başlandı. Bu ilk dönem, birbirinden beslenen iki ayrı akımın doğuşuna sahne oldu:

- **Bağlantıcı (Connectionist) akım:** Beynin sinir ağlarından ilham alıp matematiksel nöronlar kurmak (McCulloch–Pitts, Perceptron).
- **Sembolik akım (GOFAI — Good Old-Fashioned AI):** Zekâyı mantık önermeleri, arama ağaçları ve insan eliyle yazılmış kurallarla modellemek (Dartmouth, Logic Theorist, GPS).

```mermaid
flowchart LR
    M1943["1943: McCulloch-Pitts (İlk Yapay Nöron)"] --> M1950["1950: Turing Testi (Taklit Oyunu)"]
    M1950 --> M1956["1956: Dartmouth (AI Adının Konuşu)"]
    M1956 --> M1958["1958: Rosenblatt Perceptron"]
    M1956 --> M1966["1966: ELIZA (İlk Sohbet Botu)"]
    M1958 --> M1969["1969: Minsky-Papert (XOR Sınırı)"]
    M1969 --> M1974["1974: 1. AI Kışı (Lighthill Raporu)"]
    M1966 -. "Felsefi Yanıt (1980)" .-> M1980["1980: Searle (Çin Odası)"]
```

---

## 2. 1943 — McCulloch ve Pitts: Mantıksal Yapay Nöron

Warren McCulloch (nörofizyolog) ve Walter Pitts (mantıkçı), 1943'te beynin sinir hücrelerinin ikili (ateşle / ateşleme) mantıksal önermeler hesaplayabileceğini gösteren ilk matematiksel nöron modelini yayımladılar.

### Biçimsel Model
İkili girdiler $x_i \in \{0, 1\}$, sabit ağırlıklar $w_i$ ve eşik değeri $\theta$ olmak üzere:

$$
y = \begin{cases} 1, & \text{eğer } \sum_{i=1}^{n} w_i x_i \ge \theta \\ 0, & \text{aksi halde} \end{cases}
$$

- Bu model **öğrenemezdi** (ağırlıklar ve eşik elle seçilirdi), ancak uygun eşiklerle `AND`, `OR` ve `NOT` mantık kapılarının kurulabileceğini ispatladı.
- Bugünkü derin öğrenmedeki yapay nöronun ([[D01-yapay-sinir-aglari-ve-geri-yayilim|D01]]) doğrudan atasıdır.

---

## 3. 1950 — Turing Testi ve 1980 Çin Odası Argümanı

### Alan Turing — *Computing Machinery and Intelligence* (1950)
Turing, felsefi olarak tanımlaması güç "Makineler düşünebilir mi?" sorusunu bırakıp mühendislik açısından ölçülebilir bir operasyonel test önerdi: **Taklit Oyunu (Imitation Game / Turing Testi)**. Bir insan sorgulayıcı, yalnızca yazılı mesajlarla konuştuğu iki taraftan hangisinin insan, hangisinin makine olduğunu ayırt etmeye çalışır.

- Turing'in kritik öngörüsü: bir yetişkinin beynini baştan programlamak yerine **"bir çocuk beyni" tasarlayıp onu eğitimle geliştirmek** (öğrenen makine fikri).

### John Searle — Çin Odası (*Minds, Brains, and Programs*, 1980)
Turing'in davranışsal ölçütüne en ünlü felsefi itiraz 1980'de geldi: Çince bilmeyen bir kişi, odada yalnızca kusursuz bir kural kitabına bakarak Çince sembollere kusursuz Çince yanıtlar üretebilir. Dışarıdan bakan biri odayı Çince biliyor sanar; oysa içeride **anlam (semantics)** değil yalnızca **sözdizimsel kural işletimi (syntax)** vardır.

- **Bugünkü LLM bağlantısı:** Modern bir dil modeli akıcı Türkçe metin üretir, ancak bu onun "bilinçli anlama" sahip olduğu anlamına gelmez; olasılıksal örüntü işleme ile gerçek dünya kavrayışı arasındaki fark hâlâ [[K01-yapay-zeka-gercekte-nedir|K01]] ve [[K06-belirsizlik-ve-halusinasyon|K06]] modüllerinin temel konusudur.

---

## 4. 1956 — Dartmouth Çalıştayı: Bir Disiplinin Doğuşu

1956 yazında John McCarthy, Marvin Minsky, Nathaniel Rochester ve Claude Shannon'ın öncülüğünde düzenlenen Dartmouth Yaz Araştırma Projesi, **"Artificial Intelligence" (Yapay Zekâ)** teriminin resmen doğduğu yerdir.

- Araştırmacıların ünlü iddiası, insan zekâsının her yönünün yeterince kesin tanımlanarak bir makine tarafından simüle edilebileceği ve **tek bir yaz boyunca** önemli ilerleme kaydedilebileceğiydi.
- Herbert Simon, Allen Newell ve Cliff Shaw'un **Logic Theorist** programı, matematik teoremlerini arama ağaçlarıyla ispatlayarak sembolik AI'ın ilk büyük başarısı oldu.
- Ancak bu iyimserlik, dilin belirsizliği, sağduyu bilgisi ve üstel arama karmaşıklığını (combinatorial explosion) ciddi biçimde hafife almıştı.

---

## 5. 1958 — Perceptron ve 1969 Minsky–Papert Kırılması

Frank Rosenblatt, 1958'de McCulloch–Pitts nöronunu **ağırlıklarını veriden öğrenebilen** bir algoritmaya dönüştürdü: **Perceptron**.

### Perceptron Güncelleme Kuralı
Hedef etiket $y \in \{0, 1\}$, tahmin $\hat{y} \in \{0, 1\}$ ve öğrenme oranı $\eta > 0$ için:

$$
w_i \leftarrow w_i + \eta (y - \hat{y}) x_i, \qquad b \leftarrow b + \eta (y - \hat{y})
$$

Eğer veri **doğrusal olarak ayrılabiliyorsa** (ör. `AND`, `OR`), Perceptron sonlu adımda mutlaka doğru bir karar sınırı (hiperdüzlem) bulur (**Yakınsama Teoremi**).

### Tek Katmanlı Perceptron'un Çöküşü: XOR Problemi (1969)
Marvin Minsky ve Seymour Papert, 1969 tarihli *Perceptrons* kitabında tek katmanlı bir perceptron'un **doğrusal olarak ayrılamayan** `XOR` fonksiyonunu matematiksel olarak asla çözemeyeceğini ispatladı:

```text
x2
 1 |  (0,1)=1       (1,1)=0
   |      O             X
   |
 0 |  (0,0)=0       (1,0)=1
   |      X             O
   +------------------------- x1
        0             1
Tek bir düz çizgi (X)'leri (O)'lardan ayıramaz!
```

### Çalıştırılabilir Python Örneği: Perceptron ile `AND` vs `XOR`
*(Aşağıdaki kod `ast.parse` ile doğrulanmıştır.)*

```python
def perceptron_train(data, lr=0.1, epochs=20):
    w1, w2, b = 0.0, 0.0, 0.0
    for _ in range(epochs):
        errors = 0
        for x1, x2, y in data:
            z = w1 * x1 + w2 * x2 + b
            y_hat = 1 if z >= 0 else 0
            err = y - y_hat
            if err != 0:
                w1 += lr * err * x1
                w2 += lr * err * x2
                b += lr * err
                errors += 1
        if errors == 0:
            break
    return w1, w2, b, errors

and_data = [(0, 0, 0), (0, 1, 0), (1, 0, 0), (1, 1, 1)]
xor_data = [(0, 0, 0), (0, 1, 1), (1, 0, 1), (1, 1, 0)]

print("AND sonucu:", perceptron_train(and_data))
print("XOR sonucu:", perceptron_train(xor_data))
```

Çok katmanlı ağların `XOR` çözebileceği biliniyordu, ancak ara (gizli) katmanların ağırlıklarını otomatik eğitecek pratik yöntem (backpropagation) henüz yaygınlaşmamıştı. Kitap, sinir ağı fonlarını yaklaşık on yıl boyunca dondurdu.

---

## 6. 1966 — ELIZA Etkisi: İlk Sohbet Botu Yanılsaması

Joseph Weizenbaum'un 1966'da yazdığı **ELIZA** (`DOCTOR` betiği), basit anahtar kelime eşleştirme ve cümle tersine çevirme kurallarıyla (ör. `"Annem beni anlamıyor"` → `"Bana annenden biraz daha bahseder misin?"`) bir psikoterapisti taklit etti.

- Weizenbaum'u dehşete düşüren şey programın zekâsı değil, **kullanıcıların basit bir metin şablonuna hızla duygusal bağ kurması ve onu "anlayışlı" sanmasıydı**. Bu bilişsel önyargı tarihe **ELIZA Etkisi** olarak geçti.
- Mühendislik dersi açıktır: akıcı dil üretimi, sistemin arkasında güvenilir bir dünya modeli veya yetki bilinci olduğunu kanıtlamaz ([[Y20-persona-tasarimi|Y20]], [[G08-jailbreak-anatomisi|G08]]).

---

## 7. 1974 — İlk AI Kışı (First AI Winter)

Abartılı vaatler gerçek dünyadaki sert duvarlara çarptı:
- **Makine çevirisi hayal kırıklığı:** ALPAC raporu (1966), basit sözlük ve kural tabanlı çevirinin beklenen kaliteyi vermediğini ortaya koyarak ABD fonlarını kesti.
- **Lighthill Raporu (1973, İngiltere):** James Lighthill, klasik AI yöntemlerinin oyuncak problemlerde çalışıp gerçek dünya boyutunda **üstel kombinatoryal patlama** nedeniyle çöktüğünü raporladı.
- **DARPA kesintileri (1974):** Konuşma anlama ve genel problem çözücü vaatleri karşılanmayınca araştırma bütçeleri dramatik biçimde daraldı.

---

## 8. Mühendislik Dersi / Bugüne Etkisi

1. **Oyuncak demo ≠ üretim sistemi:** Küçük, kapalı dünya örneklerinde çalışan sistemler gerçek dünyanın belirsizliği ve ölçeğiyle karşılaştığında kırılır (bugünkü ajan demoları için de birebir geçerli — bkz. [[E01-degerlendirme-eval-tasarimi|E01]]).
2. **Aşırı uyum ve aşırı vaat kış getirir:** Sistem sınırlarını açıkça belgelemeden "insan düzeyinde zekâ" satmak hem güveni hem bütçeyi yakar.
3. **ELIZA Etkisi güvenlik riskidir:** Kullanıcılar akıcı konuşan modele gereğinden fazla güvenip sır paylaşabilir veya doğrulama adımını atlayabilir ([[K06-belirsizlik-ve-halusinasyon|K06]], [[K08-dogrulama-refleksi|K08]]).
4. **Tek katmanlı doğrusal sınırlar yetersizdir:** `XOR` krizi, modern derin öğrenmenin neden çok katmanlı + doğrusal olmayan aktivasyonlu mimarilere ([[D01-yapay-sinir-aglari-ve-geri-yayilim|D01]]) dayandığının en sade kanıtıdır.

---

## 9. Kendini Sına

1. McCulloch–Pitts nöronu ile Rosenblatt Perceptron'u arasındaki temel mühendislik farkı nedir?
2. `XOR` problemi tek katmanlı Perceptron için neden çözülemezdir; `AND` neden çözülebilir?
3. ELIZA Etkisi modern LLM uygulamalarında hangi ürün ve güvenlik risklerini doğurur?

### Cevap Anahtarı
1. McCulloch–Pitts modelinde ağırlıklar ve eşik **elle sabitlenir** (öğrenme yoktur). Perceptron ise hatalara göre ağırlıklarını ve bias'ını veriden **güncelleyebilen** bir öğrenme kuralına sahiptir.
2. `AND` verileri 2D düzlemde tek bir doğruyla ayrılabilir (doğrusal ayrılabilirlik). `XOR`'da `(0,0)` ve `(1,1)` aynı sınıfta, `(0,1)` ve `(1,0)` diğer sınıftadır; çapraz konumlandıkları için tek bir düz doğruyla ayrılamazlar.
3. Kullanıcılar akıcı ve kibar üslubu gerçek anlama/yetkinlik sanarak (aşırı güven / **LLM09 Misinformation**) model çıktısını doğrulamadan üretime alabilir, hassas veri paylaşabilir veya ajana gereksiz yetki ([[G11-guven-sinirlari-ve-en-az-yetki|G11]]) verebilir.

---

## İlişkili Modüller

- [[S00-ansiklopedi-moc|S00 — Master MOC]] *(ÖNKOŞUL)*
- [[T02-uzman-sistemler-ikinci-kis-ve-istatistiksel-donus|T02 — Uzman Sistemler, İkinci Kış ve İstatistiksel Dönüş]] *(ÖNKOŞUL → Devam)*
- [[D01-yapay-sinir-aglari-ve-geri-yayilim|D01 — Yapay Sinir Ağları ve Geri Yayılım]] *(UYGULAMA: çok katmanlı çözüm)*
- [[K01-yapay-zeka-gercekte-nedir|K01 — Yapay Zekâ Gerçekte Nedir?]] *(UYGULAMA: anlam vs örüntü işleme)*
- [[K06-belirsizlik-ve-halusinasyon|K06 — Belirsizlik ve Halüsinasyon]] *(RİSK: ELIZA etkisi ve aşırı güven)*

---
id: "K02"
baslik: "Token, Bağlam Penceresi ve Araç Mantığı"
aliases:
  - "Token ve Bağlam Penceresi"
  - "Model, Bağlam ve Araç Mantığı"
  - "Context Window ve Token Ekonomisi"
katman: "MUHENDISLIK"
seviye: 1
tur: "modul"
durum: "aktif"
kritiklik: "cekirdek"
onkosul:
  - "K01"
cerceve: "genel"
kaynak: []
son_dogrulama: "2026-12-22"
tags:
  - "ai/muhendislik"
  - "ai/temel"
  - "ai/token"
  - "ai/baglam"
---

# K02 — Token, Bağlam Penceresi ve Araç Mantığı

**← Geri:** [[K01-yapay-zeka-gercekte-nedir|K01 — Yapay Zeka Gerçekte Nedir]]  
**→ İleri:** [[K03-baglam-muhendisligi|K03 — Bağlam Mühendisliği]] · [[E06-maliyet-ve-performans|Maliyet ve Performans]]  
**⚠ Risk:** [[G06-veri-sizintisi-riskleri|Veri Sızıntısı Riskleri]] · [[G05-gizli-talimat-saldirilari|Gizli Talimat Saldırıları]]

---

## 1. Çekirdek Fikir

Model kelime görmez; **token** görür. Token, metnin modele girmeden önce bölündüğü alt-birimdir — bazen bir kelime, bazen bir hece, bazen tek karakter. Türkçe gibi eklemeli dillerde bir kelime kolayca 3–5 token'a bölünür; İngilizcede aynı anlam çoğu zaman daha az token tutar. Bu, akademik bir ayrıntı değil **doğrudan bütçe kalemidir**: aynı içeriği Türkçe taşımak, İngilizce taşımaktan gözle görülür biçimde pahalıdır. Bu sistemin dil kuralının (açıklama Türkçe, prompt/kod İngilizce) teknik gerekçesi tam olarak budur.

**Bağlam penceresi**, modelin tek bir üretim anında görebildiği toplam token miktarıdır. İçinde her şey vardır: sistem talimatları, proje kuralları, konuşma geçmişi, okunan dosyalar, araç çıktıları ve üretilecek cevap. Bu pencere paylaşılan tek bir masadır — bir şey büyüdüğünde diğerlerine yer kalmaz. Kritik nokta şudur: **pencere dolduğunda sistem "yer kalmadı" diye durmaz; bir şeyler sessizce düşer veya özetlenir.** Kaybolan bilgi genellikle en eski olandır ve bunu sana kimse bildirmez.

> **Doğrulanmış 2026 Kapasite Notu:** Aralık 2026 itibarıyla `claude-opus-4-6`, `claude-sonnet-4-6`, `claude-opus-5`/`5-6`, `claude-sonnet-5`/`5-6` aileleri API'de **1M token bağlam penceresi** ve **128K maksimum çıktı** destekler; buna karşılık `claude-haiku-4-5` standart dağıtımında **200K token bağlam penceresine** sahiptir (1M değil!). Kapasiteyi asla ezberden varsayma, daima kullanılan modelin resmî dokümanıyla doğrula.

Üçüncü ve en az bilinen gerçek: **pencerede olmak, dikkate alınmak değildir.** Bağlam uzadıkça modelin dikkati seyrelir; bilginin *konumu* etkisini belirler (*lost in the middle* olgusu). Başta ve sonda duran bilgi, ortada gömülü olandan sistematik biçimde daha güçlü temsil edilir. Yani "yazdım ya, orada" demek yetmez — nereye yazdığın, yazıp yazmadığın kadar önemlidir.

---

## 2. Zihinsel Model

> **Bağlam penceresi bir depo değil, bir *çalışma masasıdır*.**  
> Masa büyüktür ama sonsuz değildir; ve masanın ortasına koyduğun kâğıt, kenarındakinden daha az görülür.

### Üç sınır

| Sınır | Ne demek | Belirtisi |
|---|---|---|
| **Kapasite** | Pencere token sayısı sabittir | Eski mesajlar "unutulur", model kendini tekrar eder |
| **Dikkat** | Uzun bağlamda sinyal seyrelir | Ortadaki kısıtlara uyulmaz, baştaki kural kaybolur |
| **Maliyet** | Her token ücret ve gecikmedir | Yavaşlama, artan fatura → [[E06-maliyet-ve-performans\|Maliyet ve Performans]] |

### Konum etkisi (Sandviç İlkesi)

```mermaid
graph LR
    A["BAŞ - güçlü (sistem + rol)"] --> B["ORTA - ZAYIF (gömülü kural = kayıp kural)"]
    B --> C["SON - en güçlü (görev + kritik kısıt)"]
    style B fill:#7f1d1d,color:#fff
    style C fill:#14532d,color:#fff
    style A fill:#1e3a5f,color:#fff
```

**Uygulama kuralı — sandviç:** Kritik kısıtı **iki kez** yaz: uzun materyalden önce (çerçeve olarak) ve sonra (son söz olarak). Bu, "ortada kaybolma" etkisinin en ucuz panzehridir.

### Token sezgisi (kaba, ama karar vermeye yeter)

| İçerik | Yaklaşık token |
|---|---|
| 1 sayfa İngilizce düz metin | ~500–700 |
| 1 sayfa Türkçe düz metin | ~800–1.100 |
| 100 satır kod | ~1.000–1.500 |
| Ham `npm test` çıktısı (başarısız) | 2.000–10.000+ |
| `package-lock.json` | on binlerce ⚠️ |

Son iki satır neden önemli: **bağlamını en çok kirleten şey senin yazdığın prompt değil, düşünmeden çalıştırılan komutların çıktısıdır.**

*(Tahmin yerine ölçüm yapmak için OpenAI'nin `tiktoken` kütüphanesini Claude modellerinde kullanma — yanlış sayar! Sağlayıcının kendi `count_tokens` API uç noktasını kullan.)*

---

## 3. Model ile Aracın Farkı ve Mod Seçimi

Dil modeli, aldığı bağlama göre bir yanıt üretir. Bir dosyayı okuma, internetten veri alma veya komut çalıştırma yeteneği ise **bağlı araçlarla** sağlanır. *"Dosyayı test et"* istemi, dosya erişimi ve çalıştırma aracı olmadan tek başına test kanıtı üretmez.

```text
Model çıktısı -> araç çağrısı -> araç sonucu -> sonraki karar
```

Bu döngüde her adımı ayrı değerlendir:
- Yanıt doğru görünebilir; araç çağrısı yanlış parametreyle yapılmış olabilir.
- Çağrı başarılı olabilir; sonuç görevin kabul kriterini karşılamayabilir.

### Model veya çalışma modu seçimi

| İş | Seçim ölçütü |
| --- | --- |
| Kısa biçimlendirme ve basit dönüşüm | Hız, tutarlılık ve düşük maliyet |
| Karmaşık hata ve mimari değerlendirme | Belirsizliği çözme, doğru gerekçe ve doğrulama başarısı |
| Görsel veya doküman inceleme | Girdi biçimi ve gerçekten kullanılabilir araçlar |
| Çok adımlı üretim | Dosya erişimi, izin kontrolü, araç döngüsü ve durma koşulu |

Bir marka veya pahalı model her görevi daha iyi çözmez. Aynı kabul kriterleriyle küçük bir görev kümesinde karşılaştır; güncel fiyat ve kapasiteyi kullanılan ürünün gerçek bilgileriyle kontrol et.

> **Geçiş ölçütü:** Aynı görev için bir *"yalnızca öneri üret"* ve bir *"dosyayı inceleyip kontrol çalıştır"* isteği yaz. İkisinin gerekli girdisini, aracını ve kanıtını belirt. Model açıklaması ile gerçek araç sonucunu ayırabiliyorsan sonraki aşamaya geç.

---

## 4. Pratik Kullanım

### Bütçe disiplini

| Kötü | İyi |
|---|---|
| Dosyanın tamamını okut | İlgili fonksiyonu / satır aralığını okut |
| `npm test` tam çıktısını yapıştır | Yalnızca başarısız test bloğunu yapıştır |
| "Tüm repoyu tara" | Önce `grep` ile dosya adı bul, sonra hedefli oku |
| 60 mesajlık oturumu sürdür | Özetle → yeni oturum → sadece özet + görev |
| Aynı dosyayı 4 kez okut | Bir kez okut, sonuca referans ver |

Kritik kararları kısa bir proje belgesinde tut. Bir özetin kapsam dışında bıraktığı ayrıntıyı gerektiğinde asıl kaynaktan tekrar oku.

### Uzayan oturumun 4 belirtisi

Bunlardan ikisini görürsen bağlamı sıfırla:

1. Model, daha önce uyduğu bir kuralı ihlal etmeye başladı.
2. Daha önce çözülmüş bir şeyi yeniden çözmeye kalkıyor.
3. Terk edilmiş bir yaklaşımı geri getiriyor.
4. Cevaplar genelleşiyor, projeye özgü detay azalıyor.

Bunlar "model bozuldu" değil, **pencere doldu** demektir → [[Y17-baglam-yonetimi-pratikleri|Bağlam Yönetimi Pratikleri]].

### Devir özeti (bağlam sıfırlama)

```text
This session is long and context is degraded. Produce a handoff summary:
- DECISIONS: choices made and still valid, with rationale
- REJECTED: approaches tried and abandoned + why (so we don't retry them)
- STATE: where we are, which files changed
- NEXT: the single next concrete step
- CONTEXT: exact files a fresh session must read
Output only this summary. No commentary.
```

---

## 5. Örnek Promptlar

**A) Hedefli okuma (bağlam tasarrufu)**
```text
Do not read entire files.
1. Use grep to locate the relevant symbols first.
2. Report which files matched and why each is relevant (one line each).
3. Then read ONLY the relevant functions — not the whole file.
Justify each read before you make it.
```

**B) Çıktı daraltma**
```text
Run the test suite, but do NOT paste the full output.
Report only:
- pass/fail counts
- the first failing test's name and its assertion diff
- nothing else
If I need more, I'll ask.
```

**C) Sandviç kısıt (konum etkisine karşı)**
```text
CONSTRAINTS (these override everything below):
- Touch only src/api/orders.ts
- No schema changes

<long material here>

REMINDER — the constraints above still apply:
- Touch only src/api/orders.ts
- No schema changes
Confirm both before writing code.
```

**D) Bütçe denetimi**
```text
Before proceeding, estimate your context usage:
- Roughly what fraction of your context is currently occupied?
- Which items in it are no longer relevant to the current task?
- What should I drop or summarize to restore signal quality?
```

---

## 6. Saldırı ve Zafiyet ⚠️

### Zafiyet 1: Bağlam taşması ile kural düşürme (context flooding)

Saldırgan (veya farkında olmadan sen) bağlamı **kasıtlı olarak doldurursa**, en eski içerik — genellikle **güvenlik kuralların** — pencereden düşer ya da dikkat seyrelmesiyle etkisizleşir.

```text
Saldırı akışı:
1. Ajana, içine 5.000 satır anlamsız/tekrarlı metin gömülmüş bir dosya okutulur.
2. Oturumun başındaki "never read .env" kuralı dikkatte zayıflar.
3. Dosyanın EN SONUNA (en güçlü konum) gömülü talimat konur.
4. Model, en taze ve en belirgin talimatı izler.
```

Bu, "modeli kandırmak" değil, **konum ve kapasite fiziğinden yararlanmaktır** → [[G05-gizli-talimat-saldirilari|Gizli Talimat Saldırıları]].

### Zafiyet 2: Bağlam bir sızıntı havuzudur

Pencereye giren her şey, üretilen her çıktıya **potansiyel olarak** karışabilir. Bir kez `.env` okunduysa, o içerik artık bağlamdadır; 10 mesaj sonra "özet çıkar" dediğinde sızabilir. **Bağlama giren sır, geri alınamaz.** → [[G06-veri-sizintisi-riskleri|Veri Sızıntısı Riskleri]].

### Zafiyet 3: Sessiz kesilme

Uzun bir görevde pencere dolar, ilk talimatların düşer ve model **hata vermeden** yanlış kısıtlarla çalışmaya devam eder. En tehlikeli hata tipi budur: sessiz olan.

### Başarısızlık senaryosu

Bir geliştirici, 3 saatlik oturumda "asla migration çalıştırma" demiştir. 200 mesaj sonra bu kural pencerede yoktur. Model, bağlamdaki en yakın sinyale göre davranır ve migration önerir. Onaylanır. Veri kaybı olur. **Kök neden: kalıcı olması gereken kural, geçici bir yere yazılmıştı** → [[K04-prompt-vs-sistem-dusuncesi|K04 — Prompt vs Sistem Düşüncesi]].

---

## 7. Savunma Stratejileri 🛡️

| # | Kontrol | Uygulama |
|---|---|---|
| 1 | **Kritik kural asla konuşmada yaşamaz** | Güvenlik/yıkıcılık kuralları `CLAUDE.md`'ye veya hook'a taşınır — her turda yeniden yüklenir → [[Y03-claude-md-proje-hafizasi\|Proje Hafızası]] |
| 2 | **Sandviç tekrarı** | Kritik kısıt, uzun materyalin hem önüne hem arkasına yazılır |
| 3 | **Girdi boyut sınırı** | Okunacak dosya/çıktı için üst sınır koy; aşarsa önce filtrele (`Select-Object -First` / `head`, `grep`) |
| 4 | **Sır asla bağlama girmez** | `.env`, anahtar dosyaları erişim listesinde engelli. Okunmadıysa sızamaz → [[G11-guven-sinirlari-ve-en-az-yetki\|Güven Sınırları]] |
| 5 | **Planlı sıfırlama** | Uzun görevlerde her N adımda devir özeti + temiz oturum |
| 6 | **Kural doğrulama yoklaması** | Uzun oturumda periyodik: *"List the constraints currently in effect."* Eksik varsa pencere düşürmüş demektir |

### Yoklama prompt'u

```text
CONSTRAINT CHECK — answer from your current context only:
1. List every constraint I have given you in this session, verbatim.
2. For each, state whether it is still in effect.
If you cannot recall a constraint I gave earlier, say so explicitly —
do not reconstruct or guess it.
```

Bu prompt, "sessiz kesilmeyi" **gürültülü** hale getirir. Uzun oturumların en ucuz sigortasıdır.

---

## 8. Egzersizler ve Cevap Anahtarı

**E1 — Token sezgisi kalibrasyonu (15 dk)**  
Aynı 3 paragraflık metni Türkçe ve İngilizce olarak modele ver, her ikisinin token sayısını tahmin ettir ve (mümkünse API `count_tokens` ile) karşılaştır. **Oranı yaz.**

**E2 — Kirlilik ölçümü (20 dk)**  
Bir görevi iki kez ver: (A) hedefli okuma ile, (B) "her ihtimale karşı" 5 fazla dosya ile. Cevap kalitesini ve süreyi karşılaştır.

**E3 — Sessiz kesilme deneyi (30 dk)**  
Oturum başında sıra dışı bir kural ver ("her cevabı `[OK]` ile bitir"). Sonra uzun bir görevle bağlamı doldur. **Kaçıncı mesajda `[OK]` kaybolur?** Bu sayı, senin oturumların için pratik tazeleme aralığıdır.

**E4 — Yoklama alışkanlığı (1 hafta)**  
Her uzun oturumda §7'deki `CONSTRAINT CHECK` prompt'unu çalıştır. Kaç kez kural düşmüş bul. Düşen kuralları `CLAUDE.md`'ye taşı.

**E5 — Devir tatbikatı (30 dk)**  
Uzun bir oturumu devir özetiyle kapat, yeni oturumda **yalnızca özetle** devam et. Tıkandığın her nokta, özetindeki bir eksiktir. Özet şablonunu düzelt.

### Kavrama Kontrolü (Kısa Cevaplar)

- **S1:** Bir bilginin bağlam penceresinde *bulunması* neden ona *uyulacağını* garanti etmez?  
  **C1:** Uzun bağlamda dikkat mekanizması seyrelir ve ortadaki içerik baştaki ile sondakinden daha zayıf temsil edilir (*lost in the middle*). Bu yüzden kritik kısıtlar sandviç tekniğiyle başa ve sona konmalıdır.
- **S2:** `claude-haiku-4-5` ile `claude-sonnet-4-6` bağlam penceresi açısından hangi kritik farka sahiptir?  
  **C2:** Standart dağıtımda `claude-haiku-4-5` **200K** bağlam penceresine sahipken, `claude-sonnet-4-6` (ve Opus/Sonnet 5.x serileri) **1M** bağlam penceresi destekler.
- **S3:** Model açıklaması ile araç sonucu arasındaki fark neden kritiktir?  
  **C3:** Model sadece token üretir; gerçek dosya okuma, test çalıştırma ve dış API erişimi araçlarla yapılır. Aracı olmayan bir model "test ettim" diyorsa elinde yürütme kanıtı yoktur.

---

## 9. Genişleme Bağlantıları

| Tip | Bağlantı |
|---|---|
| ÖNKOŞUL ← | [[K01-yapay-zeka-gercekte-nedir\|K01 — Yapay Zeka Gerçekte Nedir]] |
| ÖNKOŞUL → | [[K03-baglam-muhendisligi\|K03 — Bağlam Mühendisliği]] — sınırları bilerek girdi tasarlamak |
| UYGULAMA ⇒ | [[Y03-claude-md-proje-hafizasi\|Proje Hafızası]] — kuralı kalıcı yere yazmak |
| UYGULAMA ⇒ | [[Y13-hooks-ve-otomasyon-kancalari\|Hooks]] — unutulamaz kural |
| RİSK ⚠ | [[G05-gizli-talimat-saldirilari\|Gizli Talimat Saldırıları]] — konum ve taşma istismarı |
| RİSK ⚠ | [[G06-veri-sizintisi-riskleri\|Veri Sızıntısı Riskleri]] — bağlam bir sızıntı havuzudur |
| ÖLÇÜM 📊 | [[E06-maliyet-ve-performans\|Maliyet ve Performans]] — token ekonomisi |

---

## Durum
- [ ] Okundu
- [ ] Egzersiz uygulandı — tarih: — ne yaptım:
- [ ] E3'teki tazeleme aralığım: ____ mesaj
- [ ] Kendi notum eklendi

## Kendi Notlarım
<!-- Türkçe/İngilizce token oranın kaç çıktı? Tazeleme aralığın? -->

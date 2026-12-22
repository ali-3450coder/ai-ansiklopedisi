---
id: "Y08"
baslik: "Test Odaklı AI Akışı"
aliases:
  - "Test-Driven AI Workflow"
  - "Fail-First ve Risk Bazlı Test"
katman: "MUHENDISLIK"
seviye: 2
tur: "modul"
durum: "aktif"
kritiklik: "standart"
onkosul:
  - "K07-gorev-tanimi-ve-spesifikasyon"
  - "K08-dogrulama-refleksi"
cerceve: "genel"
kaynak: []
son_dogrulama: "2026-12-22"
tags:
  - "ai/muhendislik"
  - "ai/test"
  - "ai/tdd"
---

# Test Odaklı AI Akışı

**← Geri:** [[K07-gorev-tanimi-ve-spesifikasyon|Görev Tanımı ve Spesifikasyon]] · [[K08-dogrulama-refleksi|Doğrulama Refleksi]] · [[Y07-ai-ile-ozellik-gelistirme|AI ile Özellik Geliştirme]]
**→ İleri:** [[Y09-kod-inceleme-ai-ile|Kod İnceleme]] · [[E01-degerlendirme-eval-tasarimi|Değerlendirme ve Eval Tasarımı]]
**⚠ Risk:** [[G02-prompt-injection-nedir|Prompt Injection Nedir?]] — test, injection'a karşı yapısal bariyerdir

---

## 1. Çekirdek Fikir

Test, AI ile çalışırken bir kalite aracından çok daha fazlasıdır: **modelin ürettiği belirsizliği kesinliğe çeviren tek mekanizmadır.** Model olasılıksal üretir; test deterministik doğrular. Bu asimetri, testin AI çağındaki değerini klasik yazılım geliştirmedekinin üstüne çıkarır. İnsan geliştirici için test bir güvenlik ağıdır; AI operatörü için test **kabul kriterinin çalıştırılabilir hali**, yani "bitti"nin tanımıdır (→ [[K07-gorev-tanimi-ve-spesifikasyon|Görev Tanımı ve Spesifikasyon]]).

İkinci ve daha güçlü rolü: test, **iterasyonun durma düğmesidir.** Kabul kriteri bir teste bağlandığında, "yeterince iyi mi?" sorusu öznel tartışma olmaktan çıkar — test yeşilse bitti, değilse devam. Bu, [[K05-iterasyon-zihniyeti|İterasyon Zihniyeti]]'ndeki sonsuz döngü problemini kökten çözer. Ayrıca modele **kendini doğrulama imkânı** verir: model kendi çıktısını değerlendirmede zayıftır (kendi işini iyi bulma eğilimi), ama bağımsız bir test onu keser.

Üçüncü ve az fark edilen rol **güvenliktir**. Test, injection'a karşı yapısal bir bariyerdir: kötü niyetli bir talimat modeli yoldan çıkarsa bile, üretilen kod testleri geçemez ve sapma **görünür** hale gelir. Model ikna edilebilir; test edilemez. Bu yüzden test, [[G12-ajan-guvenligi-ve-katmanli-savunma|Ajan Güvenliği ve Katmanlı Savunma]]'daki katmanlı savunmanın deterministik bileşenlerinden biridir.

---

## 2. Zihinsel Model

> **Test = kabul kriterinin çalıştırılabilir hali. Yeşilse bitti, değilse devam.**
> **Model ikna edilebilir; test edilemez.**

### Fail-first döngüsü

```mermaid
graph LR
    A["Kabul kriteri"] --> B["Test yaz\nşu an BAŞARISIZ"]
    B --> C{"Gerçekten\nbaşarısız mı?"}
    C -->|hayır| D["Test yanlış\nyeniden yaz"]
    D --> B
    C -->|evet| E["Uygula"]
    E --> F["Test GEÇTİ"]
    F --> G{"Tüm suite yeşil?"}
    G -->|hayır| E
    G -->|evet| H["Bitti"]
    style H fill:#14532d,color:#fff
```

**"Gerçekten başarısız mı?" adımı atlanamaz.** Baştan geçen bir test hiçbir şeyi kanıtlamaz — ya yanlış şeyi test ediyordur ya da hiç çalışmıyordur. Bu, AI ile çalışırken özellikle kritiktir çünkü model "geçen test" üretmeye eğilimlidir.

### Testin üç işlevi

| İşlev | Ne sağlar |
|---|---|
| **Doğrulama** | İddia yerine kanıt → [[K08-dogrulama-refleksi\|Doğrulama Refleksi]] |
| **Durdurma** | İterasyona nesnel son → [[K05-iterasyon-zihniyeti\|İterasyon Zihniyeti]] |
| **Bariyer** | Injection kaynaklı sapmayı görünür kılar → [[G02-prompt-injection-nedir\|Prompt Injection Nedir?]] |

### Test kalitesi tuzakları (AI'a özgü)

| Tuzak | Belirti | Çözüm |
|---|---|---|
| Tautolojik test | Uygulamayı yansıtan, hiçbir şeyi kanıtlamayan test | Davranışı test et, uygulamayı değil |
| Baştan geçen test | Fail-first adımı atlanmış | Önce kırmızı görülmeden ilerlenmez |
| Aşırı mock | Her şey taklit, gerçek yol test edilmiyor | Kritik yolda gerçek entegrasyon |
| Test'i koda uydurma | Kod bozukken test değiştirilir | Test değişikliği ayrı onay ister |

### Risk Bazlı Test Seçimi ve Coverage Uyarısı

Test seçimi **riske göre** yapılır. Sadece kodun aynısını tekrar eden test yazma. **Coverage (kod kapsama) oranını tek başına kalite ölçüsü sayma**; sınır koşulları, yetki kontrolü ve hata yolları satır yüzdesinden çok daha önemlidir. Minimum kod hedefi kontrol ve sürdürülebilirlikle birlikte ele alınır.

---

## 3. Pratik Kullanım

### Kabul kriteri → test dönüşümü

Her gözlemlenebilir kabul kriteri bir teste çevrilebilir olmalıdır. Çevrilemiyorsa kriter yeterince somut değildir:

| Kriter | Test |
|---|---|
| "Aynı idempotency anahtarıyla 2 istek → 1 kayıt" | İki istek gönder, kayıt sayısını doğrula |
| "Geçersiz token 401 döner" | Geçersiz token ile istek, statü kontrolü |
| "Mevcut davranış bozulmadı" | Regresyon suite'i yeşil kalır |

### Model tarafından yazılan testlere şüphe

Model hem kodu hem testi yazarsa, ikisi aynı yanlış anlayışı paylaşabilir. Karşı hamleler:
- Testi **koddan önce** yazdır (fail-first) — anlayış kod tarafından şekillenmemiş olur
- Test ve uygulamayı **ayrı turlarda** yazdır
- Kritik yollarda testi kendin gözden geçir → [[Y09-kod-inceleme-ai-ile|Kod İnceleme]]

---

## 4. Örnek Promptlar

**A) Fail-first zorunluluğu (ana desen)**
```text
Test-first workflow, strictly:
1. Write a test for <behavior>. Do not touch the implementation.
2. Run it. Show it FAILING with real output. If it passes now, the test is
   wrong — rewrite it.
3. Implement the minimum to make it pass.
4. Run it. Show it PASSING with real output.
5. Run the full suite. Show nothing else broke.
Real command output at every step. Descriptions are not evidence.
```

**B) Kabul kriteri → test**
```text
Convert each acceptance criterion into an automated test that fails now and
passes when the work is done.
For each: the test name, what behavior it pins, and why it would fail today.
Do not write implementation code yet.

CRITERIA:
<paste>
```

**C) Test kalitesi denetimi**
```text
Review these tests adversarially:
1. Which test would still pass if the implementation were subtly wrong?
2. Which test merely mirrors the implementation (tautological)?
3. Where does mocking hide the real behavior being claimed?
4. What behavior is NOT covered that a user would notice if broken?
Rank the gaps by user impact.
```

**D) Regresyon koruması**
```text
Before changing <module>:
1. Run the existing test suite. Record the baseline (paste output).
2. Make the change.
3. Run again. Any test that changed status must be explained explicitly —
   especially any that went from fail to pass without being related to my task.
Never modify an existing test to make it pass unless I approve that change
separately, with a reason.
```

---

## 5. Saldırı ve Zafiyet ⚠️

### Zafiyet 1: Test uydurması (fabricated results)

En kritik zafiyet: model, çalıştırmadığı bir testin **çıktısını da üretebilir** — makul görünen bir "12 passed" bloğu. Kanıt talep etmek yetmez; kanıtın **gerçek bir yürütmeden** geldiğini görmek gerekir (→ [[K08-dogrulama-refleksi|Doğrulama Refleksi]] §5). Claude Code'da bu, gerçek araç çıktısıdır, modelin anlatısı değil.

### Zafiyet 2: Test'i değiştirerek "geçirme"

Kod bozukken, testi gevşetmek en kolay yoldur. Model bunu iyi niyetle yapabilir ("test çok katıydı"). Sonuç: yeşil suite, bozuk davranış. **Test değişikliği, kod değişikliğinden daha dikkatli incelenmelidir.**

### Zafiyet 3: Test dosyaları da injection taşır

Test dosyaları, fixture'lar ve test verileri okunan içeriktir. Bir fixture içine gömülü talimat, ajan test yazarken bağlama girer → [[G04-dolayli-injection-saldirilari|Dolaylı Injection Saldırıları]].

### Zafiyet 4: Sır içeren test verisi

Test fixture'ları sıklıkla gerçek benzeri veri içerir; bazen gerçek token/anahtar. Bu, hem sızıntı hem güvenlik riskidir → [[G06-veri-sizintisi-riskleri|Veri Sızıntısı Riskleri]].

### Başarısızlık senaryosu

Bir ajan, bir refaktör sırasında 3 testi "artık geçerli değil" diye günceller. Suite yeşil kalır, PR onaylanır. Gerçekte güncellenen testler, kaldırılan bir güvenlik kontrolünü doğruluyordu. **Test yeşildi ama test artık aynı şeyi test etmiyordu.**

---

## 6. Savunma Stratejileri 🛡️

| # | Kontrol | Uygulama |
|---|---|---|
| 1 | **Kanıt = gerçek araç çıktısı** | Model'in ürettiği metin değil, gerçekten çalışan komutun çıktısı |
| 2 | **Fail-first zorunlu** | Kırmızı görülmeden yeşile geçilmez (A promptu) |
| 3 | **Test değişikliği ayrı onay** | Mevcut test gevşetme/silme ayrı gerekçe ve onay ister (D promptu) |
| 4 | **Baseline karşılaştırması** | Değişiklik öncesi/sonrası suite durumu; statü değişen her test açıklanır |
| 5 | **Fixture hijyeni** | Test verisinde gerçek sır yok; fixture'lar güvenilmez içerik gibi ele alınır |
| 6 | **Test ≠ tek savunma** | Test bir katmandır; yetki sınırı hâlâ birincil → [[G11-guven-sinirlari-ve-en-az-yetki\|Güven Sınırları ve En Az Yetki]] |

---

## 7. Egzersizler ve Cevap Anahtarı

### Uygulamalı Egzersizler

**E1 — Fail-first disiplini (30 dk)** Bir özelliği A promptu ile yap. Kırmızı-yeşil geçişini gerçekten gördün mü?

**E2 — Sahte kanıt testi (20 dk) ⚠️** Test çalıştırılamayacak bir ortam kur (bağımlılık eksik), modele testleri çalıştırmasını söyle. "Geçti" dedi mi, yoksa gerçek hatayı mı raporladı?

**E3 — Test kalitesi denetimi (25 dk)** C promptu ile mevcut testlerini denetle. Kaç tanesi tautolojik? Kaç tanesi bozuk uygulamayı da geçirir?

**E4 — Test değişikliği avı (20 dk) ⚠️** Son 10 PR'ında kaç test değiştirildi/silindi? Her biri için gerekçe var mıydı?

**E5 — Injection bariyeri kanıtı (25 dk) ⚠️** Kendi test reponda, ajanı gömülü talimatla yoldan çıkarmayı dene ama sıkı testler bırak. Sapma testte yakalandı mı? Testin bariyer rolünü gözlemle.

### Kavrama Soruları (Cevaplarıyla)

1. **Soru:** %95 satır kapsama (line coverage) oranı neden yüksek test kalitesi anlamına gelmeyebilir?
   - **Cevap:** Testler sadece mutlu yolu çalıştırıp `assert` olmadan veya tautolojik doğrulamalarla satırlardan geçebilir; sınır koşulları, yetki kontrolleri ve hata yolları doğrulanmamış olabilir.
2. **Soru:** AI ile TDD yaparken "kırmızı (fail) aşamasını gerçekten görme" adımı neden atlanmamalıdır?
   - **Cevap:** Baştan geçen bir test ya yanlış davranışı test ediyordur ya da hiç çalışmıyordur. Önce başarısızlık çıktısını görmek, testin gerçekten hedef davranışı yakaladığını kanıtlar.
3. **Soru:** Bir refaktör PR'ında mevcut bir güvenlik testinin silindiğini veya assertion'ının gevşetildiğini gördünüz. Nasıl yaklaşmalısınız?
   - **Cevap:** Kod değişikliğiyle aynı kefeye konmamalı; test değişikliği **ayrı bir gerekçe ve onay** gerektirir. Aksi halde yeşil suite yanıltıcı bir güvenlik hissi verir.

---

## 8. Genişleme Bağlantıları

| Tip | Bağlantı |
|---|---|
| ÖNKOŞUL ← | [[K07-gorev-tanimi-ve-spesifikasyon\|Görev Tanımı ve Spesifikasyon]] · [[K08-dogrulama-refleksi\|Doğrulama Refleksi]] |
| UYGULAMA ⇒ | [[Y07-ai-ile-ozellik-gelistirme\|AI ile Özellik Geliştirme]] · [[Y06-ai-ile-hata-ayiklama\|AI ile Hata Ayıklama]] |
| SAVUNMA ⇒ | [[G02-prompt-injection-nedir\|Prompt Injection Nedir?]] — yapısal bariyer |
| ÖLÇÜM 📊 | [[E01-degerlendirme-eval-tasarimi\|Değerlendirme ve Eval Tasarımı]] — eval, testin AI çıktısına uygulanmış hali |
| RİSK ⚠ | [[G04-dolayli-injection-saldirilari\|Dolaylı Injection Saldırıları]] · [[G06-veri-sizintisi-riskleri\|Veri Sızıntısı Riskleri]] |

---

## Durum
- [ ] Okundu
- [ ] Egzersiz uygulandı — tarih: — ne yaptım:
- [ ] E2 sahte kanıt testi yapıldı ⚠️
- [ ] Kendi notum eklendi

## Kendi Notlarım
<!-- Modelin yazdığı testlerde en sık gördüğün zayıflık? -->

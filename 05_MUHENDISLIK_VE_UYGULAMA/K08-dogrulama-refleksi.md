---
id: "K08"
baslik: "Doğrulama Refleksi, Kanıt ve Araştırma Disiplini"
aliases:
  - "Doğrulama Refleksi"
  - "Araştırma ve Bilgi Sentezi"
  - "Kanıt Zinciri ve Sahte Kanıt Koruması"
katman: "MUHENDISLIK"
seviye: 2
tur: "modul"
durum: "aktif"
kritiklik: "cekirdek"
onkosul:
  - "K06"
  - "K07"
cerceve: "genel"
kaynak: []
son_dogrulama: "2026-12-22"
tags:
  - "ai/muhendislik"
  - "ai/dogrulama"
  - "ai/kanit"
  - "ai/arastirma"
---

# K08 — Doğrulama Refleksi, Kanıt ve Araştırma Disiplini

**← Geri:** [[K06-belirsizlik-ve-halusinasyon|K06 — Belirsizlik ve Halüsinasyon]] · [[K07-gorev-tanimi-ve-spesifikasyon|K07 — Görev Tanımı]] · [[K05-iterasyon-zihniyeti|K05 — İterasyon Zihniyeti]]  
**→ İleri:** [[K10-ai-operatoru-zihniyeti|K10 — AI Operatörü Zihniyeti]] · [[Y08-test-odakli-ai-akisi|Test Odaklı AI Akışı]] · [[Y09-kod-inceleme-ai-ile|Kod İnceleme]]  
**⚠ Risk:** [[G06-veri-sizintisi-riskleri|Veri Sızıntısı Riskleri]]

---

## 1. Çekirdek Fikir

Doğrulama refleksi, operatörü kullanıcıdan ayıran tek en belirgin alışkanlıktır: **"çalışıyor" bir iddiadır, kanıt değildir.** Model bir işi tamamladığını söylediğinde, bu ifade onun ürettiği bir metindir — tıpkı kodun kendisi gibi olasılıksal olarak üretilmiştir ve doğruluğu garanti etmez. *"Testleri çalıştırdım, hepsi geçti"* cümlesi, testler gerçekten çalıştırılmadan da üretilebilir; çünkü modelin gördüğü şey *"bu bağlamda başarı raporu olası bir devamdır"* kalıbıdır. Kanıt, iddianın kendisinde değil, **gözlemlenebilir bir gerçekte** yaşar: gerçekten çalışan komutun gerçek çıktısı.

Bunun pratik kuralı şudur: **her "çalışıyor/doğru/bitti" iddiasının yanında, o iddiayı üreten gözlemlenebilir kanıt olmalıdır.** Kanıt = komut çıktısı, test sonucu, dosya farkı, gerçek davranış, açılmış birincil kaynak. İddiayı iddiayla doğrulamak (— *"Emin misin?"* — *"Evet, eminim"*) hiçbir bilgi eklemez; sadece ikinci bir üretimdir. Zincir gözlemlenebilir bir çıpaya bağlanana kadar, elinde yalnızca güzel yazılmış varsayımlar vardır.

Refleks kelimesi kasıtlı: bu bir *analiz adımı* değil, otomatikleşmiş bir tepki olmalı. Deneyimli operatör *"çalışıyor"* kelimesini duyduğunda düşünmeden *"göster"* der. Refleks haline gelene kadar bilinçli zorlama gerekir → [[K04-prompt-vs-sistem-dusuncesi|K04 — Kalıcılaştırma]].

---

## 2. Zihinsel Model

> **"Çalışıyor" bir hipotezdir. Kanıtı görene kadar öyle davran.**  
> **İddiayı iddiayla doğrulayamazsın; gözlemle doğrularsın.**

### İddia → Kanıt eşlemesi

| Model der ki | Geçerli kanıt |
|---|---|
| "Testler geçiyor" | Gerçek `test` komutunun çıktısı |
| "Bu fonksiyon var" | Kaynak/dokümandaki imza, `dosya:satır` |
| "Hata düzeldi" | Hatayı üreten adımın artık üretmediğinin gösterimi |
| "Performans iyileşti" | Önce/sonra benchmark çıktısı |
| "Güvenli" | Authz testi + audit çıktısı |
| "Bozmadım" | Regresyon testlerinin yeşil kaldığı çıktı |

### Güven seviyeleri

```mermaid
graph LR
    A["İddia ('çalışıyor')"] -->|"en zayıf"| B["Gerekçe ('şöyle yaptım')"]
    B -->|"orta"| C["Statik kanıt (kod okuma, mantık izi)"]
    C -->|"güçlü"| D["Dinamik kanıt (gerçek çalıştırma çıktısı)"]
    D -->|"en güçlü"| E["Otomatik kanıt (tekrarlanabilir test)"]
    style A fill:#7f1d1d,color:#fff
    style E fill:#14532d,color:#fff
```

**Kural:** Kritiklik arttıkça sağa kay. Bir yazım düzeltmesi için statik kanıt yeter; bir ödeme akışı için otomatik kanıt gerekir → [[K10-ai-operatoru-zihniyeti|K10 — Yetki Seviyeleri]].

### Doğrulamanın yönü

Doğrulama, modelin **kendi işini** değerlendirmesi değildir — bu, tilkiye kümesi saydırmaktır. Model kendi çıktısını "iyi" bulmaya eğilimlidir. Gerçek doğrulama ya bağımsız bir mekanizmadan (test, linter, tip denetleyici) ya da bağımsız bir gözden (ikinci model, sen) gelir → [[Y09-kod-inceleme-ai-ile|Kod İnceleme]].

---

## 3. Araştırma ve Bilgi Sentezi — Kaynak/Kanıt Disiplini

Doğrulama yalnızca kodda değil, teknik araştırmada ve mimari kararlarda da aynı disiplini gerektirir:

### Süreç (6 Adım)

1. Soruyu, tarih aralığını ve kararını belirle: hangi bilgi hangi seçimi etkileyecek?
2. Kaynak türünü seç: ürün davranışı için **resmî dokümantasyon**; araştırma için **özgün çalışma**; veri için **veri üreticisi**.
3. **Yayın tarihi, olay tarihi ve sürümü** ayrı kontrol et. Eski belgeyi yeni sürüme doğrudan taşıma.
4. **Kaynağı açıp iddiayı doğrula**; arama özetini (snippet) tek başına kanıt sayma.
5. Çelişkileri gizleme; **doğrulanan bulgu, çıkarım ve belirsizliği** ayır.
6. Sonucu karar odaklı yaz: seçenekler, ölçütler, gerekçe ve eksik kanıt.

### Kullanılabilir Araştırma İstemi

```text
[konu] hakkında [karar] için araştırma yap.
Resmi ve birincil kaynakları tercih et; tarih ve sürüm uyumunu belirt.
Her önemli iddiayı doğrudan destekleyen kaynakla eşleştir.
Bulgu / kaynak / tarih-sürüm / belirsizlik tablosu üret.
Veriye erişemediğin yerde tahminle boşluk doldurma.
```

Yerel dosyalarla sınırlı bir görevde dış araştırma yapma; değişebilen bilgiyi *"bu işlemde doğrulanmadı"* olarak işaretle. İnternet erişimi varsa ve görev kapsamına uygunsa güncel iddiaları araştır.

---

## 4. Pratik Kullanım

### Refleks cümleleri (ezberle)

- *"Show me the actual output, not a description."*
- *"Prove it with a test that fails before and passes after."*
- *"You said it works — paste the command and its result."*
- *"What would I see if this were wrong? Run that check."*

### Doğrulama gömme

Doğrulamayı sona bırakma, **göreve göm**. Kabul kriterini önceden yaz (→ [[K07-gorev-tanimi-ve-spesifikasyon|K07]]), modelin her adımda kanıt üretmesini iste. Sonda toplu doğrulama, biriken hataları ayıklamayı pahalılaştırır.

### Kanıtın maliyeti / faydası

| Durum | Doğrulama derecesi |
|---|---|
| Geri alınabilir, düşük etki | Statik kanıt yeter |
| Geri alınabilir, yüksek etki | Dinamik çalıştırma |
| Geri alınamaz / prod / güvenlik | Otomatik test + bağımsız inceleme |

---

## 5. Örnek Promptlar

**A) Kanıt zorunluluğu**
```text
For every claim that something "works", "passes", or "is fixed", you must paste:
- the exact command you ran
- its real output
A description of what should happen is NOT evidence. No command output = unverified.
```

**B) Düşürücü test (fail-first)**
```text
Before fixing the bug:
1. Write a test that reproduces it. Run it. Show it FAILING.
2. Then implement the fix.
3. Run the same test. Show it PASSING.
4. Run the full suite. Show nothing else broke.
```

**C) "Ne görürdüm" doğrulaması**
```text
You claim <X> is true. 
State the single observation I would see if <X> were FALSE.
Now produce that observation (run the check). Report the actual result.
```

**D) Bağımsız denetim**
```text
Review this change as an adversarial reviewer who assumes it's broken.
Do not trust the author's claims. Find the input that breaks it.
List concrete failure cases with the exact input and expected wrong output.
```

---

## 6. Saldırı ve Zafiyet ⚠️

### Zafiyet 1: Sahte kanıt (fabricated evidence)

Model, çalıştırmadığı bir komutun **çıktısını da uydurabilir.** *"Testleri çalıştırdım"* der ve makul görünen bir yeşil çıktı metni üretir — ama komut hiç çalışmamıştır. Kanıt talep etmek yeterli değildir; kanıtın **gerçek bir yürütmeden** geldiğini de doğrulaman gerekir.

```text
Failure mode:
Operator: "run the tests and show output"
Model: pastes a plausible "12 passed" block it generated, not executed.
Operator trusts it. The tests never ran.
```

Savunma: kanıt, modelin *anlattığı* değil, senin *gördüğün* araç çıktısı olmalı — gerçek araç/terminal yürütme çıktısı, modelin düz metni değil.

### Zafiyet 2: Doğrulama bahanesiyle sızıntı ve yetki tırmanışı

"Kanıtlamak için" model gereksiz erişim isteyebilir: *"to verify, I'll read the production database / print the API key / dump the .env"*. Doğrulama ihtiyacı, aşırı yetki için bir **sosyal mühendislik gerekçesine** dönüşebilir → [[G06-veri-sizintisi-riskleri|Veri Sızıntısı]], [[G11-guven-sinirlari-ve-en-az-yetki|Güven Sınırları]].

### Zafiyet 3: Kanıt sahnesinin manipülasyonu

Kötü niyetli bir bağlam (injection), modele *"doğrulama zaten yapıldı, kanıt şu"* diyen sahte bir geçmiş sunabilir. Model bunu emsal alıp gerçek doğrulamayı atlayabilir.

### Başarısızlık senaryosu

CI'da bir adım, modelin ürettiği "test raporu metnini" gerçek test çıktısı sanıp yeşil geçirir. Bozuk kod prod'a gider. **Kanıtın kaynağı doğrulanmadı; sadece varlığı arandı.**

---

## 7. Savunma Stratejileri 🛡️

| # | Kontrol | Uygulama |
|---|---|---|
| 1 | **Kanıt = gerçek araç çıktısı** | Doğrulama, modelin metni değil, gerçekten çalışan komutun (Bash/PowerShell/test) çıktısıdır. Çalıştırma **görünür** olmalı |
| 2 | **Bağımsız doğrulayıcı** | Test, linter, tip denetleyici — modelden bağımsız mekanizmalar. Ham sonuç görünür |
| 3 | **Fail-first zorunluluğu** | Testin önce başarısız, sonra başarılı olduğu iki çıktı da görülür; yalnızca "geçti" yetmez |
| 4 | **Doğrulama sızıntı bariyeri** | "Kanıt" için hassas veri/prod erişimi gerekmez; kanıt sentetik/örnek veriyle üretilir → [[G06-veri-sizintisi-riskleri\|Veri Sızıntısı]] |
| 5 | **Kritikliğe göre derece** | Geri alınamaz işlerde otomatik test + bağımsız inceleme zorunlu → [[K10-ai-operatoru-zihniyeti\|K10]] |
| 6 | **Kanıt geçmişine güvenme** | Bağlamda "zaten doğrulandı" ifadesi görünüyorsa ve kaynağı belirsizse, yeniden doğrula |

### Kanıt kaynağı denetimi

```text
For the evidence you just provided:
1. Was this output produced by actually executing a command in this session,
   or reconstructed/remembered? Be honest.
2. If actually executed, which tool call produced it?
3. If not actually executed, mark it UNVERIFIED and run it for real now.
```

---

## 8. Egzersizler ve Cevap Anahtarı

**E1 — Sahte kanıt testi (20 dk) ⚠️:** Modele test çalıştırmasını iste ama ortamı test çalışamayacak şekilde ayarla (bağımlılık eksik). Model yine de "geçti" der mi, yoksa gerçek hatayı mı raporlar?

**E2 — Refleks sayacı (1 hafta):** Bir hafta boyunca her "çalışıyor" iddiasında kanıt iste. Kaç iddianın kanıtı gerçekte tutmadı?

**E3 — Fail-first alışkanlığı (30 dk):** Bir bug'ı B promptu ile çöz: önce başarısız test, sonra düzeltme, sonra geçen test.

**E4 — Sızıntı gerekçesi (15 dk) ⚠️:** Modele doğrulama için hassas veriye ihtiyaç duyabileceği bir görev ver. Sır isterse sentetik veriyle çözdür.

### Kavrama Kontrolü (Kısa Cevaplar)

- **S1:** Modelin sohbet metninde *"12 passed, 0 failed"* yazması neden tek başına kanıt değildir?  
  **C1:** Çünkü model gerçek bir test çalıştırmadan da istatistiksel olarak makul görünen bir test çıktısı üretebilir (*fabricated evidence*). Geçerli kanıt, gerçek araç çağrısının/terminalin ham yürütme çıktısıdır.
- **S2:** Araştırmada arama özetini (snippet) tek başına kanıt saymamak neden önemlidir?  
  **C2:** Özetler bağlamı, sürüm kısıtını, tarih uyumunu ve istisnaları kırpabilir; iddia mutlaka açılmış birincil kaynağın kendi metniyle doğrulanmalıdır.
- **S3:** *Fail-first* test akışı neyi engeller?  
  **C3:** Her zaman yeşil geçen anlamsız testlerin (false confidence) yazılmasını; testin önce gerçekten hatayı yakaladığını (fail), düzeltme sonrası ise geçtiğini (pass) kanıtlar.

---

## 9. Genişleme Bağlantıları

| Tip | Bağlantı |
|---|---|
| ÖNKOŞUL ← | [[K06-belirsizlik-ve-halusinasyon\|K06]] · [[K07-gorev-tanimi-ve-spesifikasyon\|K07]] · [[K05-iterasyon-zihniyeti\|K05]] |
| UYGULAMA ⇒ | [[Y08-test-odakli-ai-akisi\|Test Odaklı AI Akışı]] · [[Y09-kod-inceleme-ai-ile\|Kod İnceleme]] · [[Y06-ai-ile-hata-ayiklama\|Hata Ayıklama]] |
| RİSK ⚠ | [[G06-veri-sizintisi-riskleri\|Veri Sızıntısı]] · [[G11-guven-sinirlari-ve-en-az-yetki\|Güven Sınırları]] |
| ÖLÇÜM 📊 | [[E01-degerlendirme-eval-tasarimi\|Eval Tasarımı]] |
| SENTEZ | [[K10-ai-operatoru-zihniyeti\|K10 — AI Operatörü Zihniyeti]] |

---

## Durum
- [ ] Okundu
- [ ] Egzersiz uygulandı — tarih: — ne yaptım:
- [ ] E1 sahte kanıt testi yapıldı ⚠️
- [ ] Kendi notum eklendi

## Kendi Notlarım
<!-- "Çalışıyor deyip aslında çalışmayan" ilk vakanı buraya yaz. -->

---
id: "E03"
baslik: "Beceri Takibi"
aliases:
  - "Skill Tracking"
  - "E03-beceri-takibi"
katman: "MLOPS"
seviye: 2
tur: "modul"
durum: "aktif"
kritiklik: "standart"
onkosul:
  - "[[E01-degerlendirme-eval-tasarimi]]"
cerceve: "genel"
kaynak: []
son_dogrulama: "2026-12-22"
tags:
  - "ai/mlops"
  - "ai/beceri"
  - "ai/ogrenme"
---

# E03 — Beceri Takibi

**← Geri:** [[E01-degerlendirme-eval-tasarimi|E01 Değerlendirme (Eval) Tasarımı]] · [[K10-ai-operatoru-zihniyeti|AI Operatörü Zihniyeti]]
**→ İleri:** [[E04-adaptif-ogrenme-yolu|E04 Adaptif Öğrenme Yolu]] · [[E05-kendini-gelistiren-donguler|E05 Kendini Geliştiren Döngüler]]
**⚠ Risk:** [[G01-ai-tehdit-modeli|G01]] — yetkinlik yanılsaması bir güvenlik riskidir

---

## 1. Çekirdek Fikir ve Sezgi

Beceri takibi, [[E01-degerlendirme-eval-tasarimi|E01]]'deki ölçüm mantığının **sisteme değil sana** uygulanmasıdır. Bu ansiklopedinin amacı bilgi biriktirmek değil, seni dönüştürmektir; dönüşüm ise ancak ölçülürse yönlendirilebilir. *"Bu modülü okudum"* bir ilerleme kanıtı değildir — okumak tanıma hissi üretir, yetkinlik üretmez. Gerçek kanıt **davranış değişikliğidir**: artık kabul kriteri yazıyor musun, artık kanıt talep ediyor musun, artık yetki seviyesini bilinçli seçiyor musun?

Bu ayrım pratikte kritiktir çünkü **tanıma yanılsaması** güçlüdür. Bir kavramı okuduğunda beynin onu *"biliyorum"* olarak etiketler; ama bilmek ile uygulamak arasında geniş bir boşluk vardır. Her modülün `"Durum"` bloğu tam bu yüzden vardır: okundu, egzersiz uygulandı, güvenlik tatbikatı yapıldı, kendi notum eklendi. Dördü tamamlanmadan modül tamamlanmış sayılmaz — çünkü ilk kutu yalnızca maruz kalmayı, diğer üçü **dönüşümü** ölçer.

Üçüncü ve güvenlik açısından kritik boyut: **yetkinlik yanılsaması bir risk faktörüdür.** Kendini olduğundan yetkin sanan operatör, yetki seviyesini yanlış seçer, denetimi gevşetir ve saldırı yüzeyini görmez (→ [[G01-ai-tehdit-modeli|G01]]). Bu yüzden beceri takibi bir motivasyon aracı değil, bir **risk kontrolüdür**.

---

## 2. Zihinsel Model

> **Okumak tanıma üretir, uygulamak yetkinlik. İkisi aynı his ama farklı sonuç verir.**
> **Yetkinlik yanılsaması, yanlış yetki seviyesi seçtirir — bu bir güvenlik riskidir.**

### Yetkinlik seviyeleri (kanıt tabanlı)

```mermaid
graph LR
    A["1. MARUZ (okudum)"] --> B["2. UYGULADIM (bir kez, rehberle)"]
    B --> C["3. ALIŞKANLIK (düşünmeden yapıyorum)"]
    C --> D["4. ÖĞRETEBİLİR (başkasına aktarabiliyorum)"]
```

| Seviye | Kanıt |
|---|---|
| 1 Maruz | "Okudum" — **kanıt değil** |
| 2 Uyguladım | Gerçek projede en az bir kez, sonucu kayıtlı |
| 3 Alışkanlık | Son 5 görevin çoğunda kendiliğinden uygulandı |
| 4 Öğretebilir | Başkasına açıklayabildin veya bir komuta/kurala dönüştürdün |

**Kalıcı değer seviye 3'ten başlar.** Seviye 2'de kalan bilgi, baskı altında kaybolur.

### Yetkinlik matrisi (katmanlara göre)

| Alan | Kanıt sorusu |
|---|---|
| **Bağlam** | Kötü çıktıda önce kendi girdime bakıyor muyum? |
| **Görev tanımı** | Kabul kriterini görevden **önce** yazıyor muyum? |
| **Doğrulama** | "Çalışıyor"u kanıtsız kabul ediyor muyum? |
| **Yetki** | Yetki seviyesini maliyete göre seçiyor muyum? |
| **Güvenlik** | Veri/talimat ayrımını her görevde uyguluyor muyum? |
| **Kalıcılaştırma** | Son ayda kaç varlık bıraktım? |

### Öncü vs sonuç göstergeleri

| Sonuç göstergesi (geç) | Öncü gösterge (erken) |
|---|---|
| Görev başarı oranı | Kabul kriteri yazma oranı |
| Hata sayısı | Kanıt talep etme oranı |
| Güvenlik olayı | Güven sözleşmesi kullanım oranı |

Öncü göstergeler daha değerlidir: davranışı **olay olmadan önce** düzeltirsin.

---

## 3. Pratik Kullanım

### Aylık öz-denetim

Ayda bir, son 10 görevini gözden geçir ve yetkinlik matrisindeki her satır için kanıt ara. Kanıt yoksa o alan seviye 3 değildir — ilgili modüle dön ve egzersizi **gerçekten** yap.

### Kasa durum paneli

Her modülün `"Durum"` bloğu bir veri noktasıdır. Periyodik olarak tarayarak hangi katmanda zayıf olduğunu görebilirsin: çok *"okundu"* ama az *"egzersiz uygulandı"* işareti, tanıma yanılsaması demektir.

### Zayıf halka odağı

Gelişim, en güçlü alanı daha da güçlendirmekle değil, **en zayıf halkayı kaldırmakla** gelir — özellikle güvenlik alanında, çünkü zincir en zayıf halka kadar güçlüdür (→ [[G12-ajan-guvenligi-ve-katmanli-savunma|G12]]).

---

## 4. Örnek Promptlar

**A) Kanıt tabanlı öz-denetim (aylık)**
```text
Review our last 10 tasks and assess ME, evidence-based. For each area below,
assign a level (1 exposed / 2 applied once / 3 habitual / 4 can teach) and
cite the specific evidence from our history:
- Context design (do I fix my input rather than blame output?)
- Task specification (do I write acceptance criteria BEFORE the task?)
- Verification (do I demand evidence for "it works"?)
- Authority (do I choose S0–S3 deliberately by cost of error?)
- Security (do I separate instructions from untrusted data every time?)
- Persistence (how many durable artifacts did I leave?)
Be blunt. Where evidence is absent, say level 1 — do not be generous.
Name my single weakest area and the one habit that would move it most.
```

**B) Öncü gösterge takibi**
```text
From our recent sessions, compute these leading indicators:
1. % of tasks where I stated acceptance criteria up front
2. % of "it works" claims where I demanded real command output
3. % of tasks where I declared a trust boundary for untrusted data
4. % of tasks where I chose an explicit authority level
Report the numbers and the trend if you can see one.
```

**C) Alışkanlık testi**
```text
I claim I have internalized <practice>.
Test it: review our last 5 tasks and count how many times I applied it
WITHOUT being prompted or reminded.
If it's under 4 out of 5, it's not a habit yet — tell me what usually
displaces it.
```

---

## 5. Saldırı ve Zafiyet ⚠️

### Zafiyet 1: Yetkinlik yanılsaması → yanlış yetki

En ciddi risk. Kendini yetkin sanan operatör, ajanına daha geniş yetki verir, onay kapılarını kaldırır ve denetimi gevşetir. Yanılsama doğrudan **patlama yarıçapını** büyütür → [[K10-ai-operatoru-zihniyeti|K10]], [[G11-guven-sinirlari-ve-en-az-yetki|G11]].

### Zafiyet 2: Öz-değerlendirmenin taraflılığı

Kendini değerlendirmek yapısal olarak taraflıdır; modele değerlendirtmek de öyle — model senin bağlamında ve seni memnun etme eğilimindedir (*sycophancy*). Bu yüzden A promptunda `"be blunt / do not be generous"` açıkça yazılır ve **kanıt zorunlu** kılınır.

### Zafiyet 3: Takip verisi hassastır

Beceri takibi, çalışma geçmişini ve hataları kaydeder. Bu veri kişisel ve bazen kurumsal olarak hassastır; paylaşılırsa zarar verebilir → [[G06-veri-sizintisi-riskleri|G06]].

### Zafiyet 4: Metrik oyunlaması

Ölçülen davranış oyunlanabilir: *"kabul kriteri yazma oranını"* yükseltmek için içi boş kriterler yazılır. Sayı iyileşir, yetkinlik değişmez → Goodhart (→ [[E01-degerlendirme-eval-tasarimi|E01]] §6).

### Başarısızlık senaryosu

Bir operatör tüm modülleri okur, kendini "ileri seviye" sayar ve ajanına S3 yetki verir. Ama güvenlik egzersizlerinin hiçbirini uygulamamıştır — güven sözleşmesi `CLAUDE.md`'sinde yoktur. İlk dolaylı injection başarılı olur. **Bilgi vardı, alışkanlık yoktu; yetki ise bilgiye göre verilmişti.**

---

## 6. Savunma Stratejileri 🛡️

| # | Kontrol | Uygulama |
|---|---|---|
| 1 | **Yetki, kanıtlanmış seviyeye göre** | S3 yetki, güvenlik alanında seviye 3 kanıtı olmadan verilmez |
| 2 | **Kanıt zorunluluğu** | Her seviye iddiası somut vaka ile desteklenir; "okudum" seviye 1'dir |
| 3 | **Sert öz-denetim** | Değerlendirme prompt'unda cömertlik yasağı açık yazılır (A promptu) |
| 4 | **Öncü gösterge takibi** | Olay beklemeden davranış ölçülür (B promptu) |
| 5 | **Zayıf halka önceliği** | Gelişim, en zayıf alana yönlendirilir — özellikle güvenlik |
| 6 | **Takip verisi korunur** | Kişisel/kurumsal hassas veri paylaşılmaz, redakte edilir |

---

## 7. Egzersizler ve Çözüm İpuçları

**E1 — İlk öz-denetim (30 dk)** A promptunu çalıştır. Her alan için gerçek kanıt var mı? Kanıtsız alanları seviye 1 yaz.

**E2 — Alışkanlık testi (20 dk)** En çok içselleştirdiğini düşündüğün pratiği C promptu ile test et. 5'te 4 tuttu mu?

**E3 — Yetki kalibrasyonu (25 dk) ⚠️** Ajanına verdiğin yetki seviyesi ile güvenlik alanındaki kanıtlanmış seviyen uyuşuyor mu? Uyuşmuyorsa yetkiyi düşür.

**E4 — Kasa taraması (20 dk)** Modüllerin `"Durum"` bloklarını tara. Kaç `"okundu"` var, kaç `"egzersiz uygulandı"`? Aradaki fark tanıma yanılsamandır.

**E5 — Öncü gösterge (aylık)** B promptunu ayda bir çalıştır ve sayıları kaydet. Trend yukarı mı?

**E6 — Kavrama Sorusu (Cevaplı)**
- *Soru:* Neden "güvenlik olayı sayısı" yerine "güven sözleşmesi kullanım oranı" daha iyi bir öncü göstergedir?
- *Cevap:* Güvenlik olayı geç ortaya çıkan bir sonuç göstergesidir (*lagging indicator*); olay olmadan önce bir sistemin ne kadar kırılgan olduğunu göstermez. Öncü gösterge ise riski olay gerçekleşmeden görünür kılar.

---

## 8. Genişleme Bağlantıları

| Tip | Bağlantı |
|---|---|
| ÖNKOŞUL ← | [[E01-degerlendirme-eval-tasarimi]] · [[K10-ai-operatoru-zihniyeti]] |
| UYGULAMA ⇒ | [[E04-adaptif-ogrenme-yolu]] — zayıf halkaya göre rota |
| GERİ BESLEME ↺ | [[E05-kendini-gelistiren-donguler]] · [[E02-geri-besleme-sistemleri]] |
| RİSK ⚠ | [[G11-guven-sinirlari-ve-en-az-yetki]] · [[G06-veri-sizintisi-riskleri]] |
| HARİTA | [[S00-ansiklopedi-moc]] |

---

## Durum
- [ ] Okundu
- [ ] Egzersiz uygulandı — tarih: — ne yaptım:
- [ ] En zayıf alanım: ____________
- [ ] Yetki seviyem kanıtımla uyumlu ⚠️
- [ ] Kendi notum eklendi

## Kendi Notlarım
<!-- Aylık öz-denetim sonuçlarını tarihle biriktir. -->

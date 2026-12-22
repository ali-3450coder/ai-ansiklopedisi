---
id: "G01"
baslik: "AI Tehdit Modeli"
aliases:
  - "AI Threat Modeling"
  - "G01-ai-tehdit-modeli"
katman: "GUVENLIK"
seviye: 2
tur: "modul"
durum: "aktif"
kritiklik: "cekirdek"
onkosul:
  - "[[K10-ai-operatoru-zihniyeti]]"
cerceve: "savunma-amacli"
kaynak: []
son_dogrulama: "2026-12-22"
tags:
  - "ai/guvenlik"
  - "ai/tehdit-modeli"
---

# G01 — AI Tehdit Modeli

**← Geri:** [[S00-ansiklopedi-moc|Ansiklopedi Haritası]] · [[K10-ai-operatoru-zihniyeti|AI Operatörü Zihniyeti]] · [[K03-baglam-muhendisligi|Bağlam Mühendisliği]]
**→ İleri:** [[G02-prompt-injection-nedir|Prompt Injection Nedir]] · [[G11-guven-sinirlari-ve-en-az-yetki|Güven Sınırları ve En Az Yetki]] · [[SEC01-owasp-llm-top-10-2025-ve-savunmada-ai|OWASP LLM Top 10 (2025)]]
**⚠ İlgili:** Tüm G-modüllerinin giriş kapısı

> **Çerçeve:** Bu ve tüm G-modülleri **savunma amaçlıdır** — kendi sistemini koruyan veya yetkili red-team yürüten mühendis/operatör için yazılmıştır. Saldırı bilgisi daima savunma ile eşlenir; taksonomi ve tespit öğretilir, hazır silah değil.

---

## 1. Çekirdek Fikir ve Sezgi

Tehdit modeli, *"güvenli mi?"* gibi cevaplanamaz bir soruyu, cevaplanabilir dört soruya bölme disiplinidir: **Neyi koruyorum? Kimden? Nereden girebilirler? Başarırlarsa ne kaybederim?** Bu dört soru cevaplanmadan yapılan hiçbir güvenlik önlemi mühendislik değildir — rastgele serpiştirilmiş refleksten ibarettir. AI sistemleri için bu disiplin daha da kritiktir çünkü klasik yazılımdan farklı, tümüyle yeni bir saldırı yüzeyi eklenmiştir: **doğal dil girdisinin kendisi bir yürütme kanalıdır.**

Klasik uygulamada kod ile veri ayrıdır; SQL injection bir *anomali* olarak görülür ve parametreli sorgu ile kapatılır. AI sisteminde ise talimat ile veri **aynı token akışında akar** ve bu ayrımı garanti eden bir mimari mekanizma yoktur (→ [[D05-transformer-ve-attention-mimarisi|Transformer ve Attention Mimarisi]], [[G02-prompt-injection-nedir|Prompt Injection Nedir]]). Yani "injection" AI'da bir kenar durum değil, **varsayılan çalışma modudur**. Tehdit modelin bu gerçeği merkeze almalı: modelin okuduğu her dosya, çağırdığı her araç çıktısı, ziyaret ettiği her web sayfası potansiyel bir talimat kaynağıdır.

İkinci temel kavram **patlama yarıçapıdır** (*blast radius*): bir saldırı başarılı olursa ne kadar zarar verebilir? Bu, modele verdiğin yetkiyle doğrudan orantılıdır (→ [[K10-ai-operatoru-zihniyeti|AI Operatörü Zihniyeti]] yetki seviyeleri). Salt okuma yapan bir asistanın ele geçirilmesi ile prod veritabanına yazabilen otonom bir ajanın ele geçirilmesi aynı olay değildir. Güvenlik tasarımının kalbi, saldırıyı imkânsız kılmak (çoğu zaman mümkün değil) değil, **başarılı bir saldırının yarıçapını daraltmaktır.**

Biçimsel olarak bir AI sisteminde beklenen risk düzeyi şöyle özetlenir:

$$\text{Risk} \approx P(\text{yüzeyin sömürülmesi}) \times \text{Patlama Yarıçapı}(\text{yetki, erişim, otonomi})$$

İlk çarpan ($P$) hiçbir zaman tam olarak sıfırlanamaz; mühendislik kaldıracı hem $P$'yi katmanlı savunmayla düşürmek hem de ikinci çarpanı (patlama yarıçapını) deterministik olarak daraltmaktır.

---

## 2. Zihinsel Model

> **"Güvenli mi?" sorulamaz. "Neyi, kimden, nereden, ne pahasına?" sorulur.**
> **AI'da injection kenar durum değil, varsayılan moddur.**

### Dört soru çerçevesi

```mermaid
graph TD
    A["VARLIK: Neyi koruyorum? (sırlar, veri, erişim, itibar)"]
    B["AKTÖR: Kimden? (dış saldırgan, kötü içerik, kaza)"]
    C["YÜZEY: Nereden girer? (prompt, dosya, web, araç, MCP)"]
    D["ETKİ: Ne kaybederim? (patlama yarıçapı)"]
    E["Kontroller: yarıçapı daralt"]
    A --> D
    B --> C
    C --> D
    D --> E
```

### AI'a özgü saldırı yüzeyi haritası

| Yüzey | Giriş noktası | İlgili modül |
|---|---|---|
| Doğrudan prompt | Kullanıcının kendisi | [[G03-dogrudan-injection-saldirilari\|G03 Doğrudan Injection]] |
| Dolaylı içerik | Okunan dosya, web, issue, e-posta | [[G04-dolayli-injection-saldirilari\|G04 Dolaylı Injection]] |
| Gizli yük | Görünmez metin, kodlama | [[G05-gizli-talimat-saldirilari\|G05 Gizli Talimat]] |
| Araç/eylem | Model'in çağırdığı komutlar | [[G11-guven-sinirlari-ve-en-az-yetki\|G11 En Az Yetki]] |
| Dış bağlantı | MCP, üçüncü parti servis | [[G12-ajan-guvenligi-ve-katmanli-savunma\|G12 Ajan Güvenliği]] |
| Çıkış | Üretilen metnin sızdırdığı | [[G06-veri-sizintisi-riskleri\|G06 Veri Sızıntısı]] |
| Tedarik zinciri | Paket, skill, agent tanımı, model ağırlığı | [[G12-ajan-guvenligi-ve-katmanli-savunma\|G12]], [[G13-egitim-zamani-saldirilari\|G13]] |

### Korunacak varlıklar (AI bağlamında)

1. **Sırlar** — API anahtarları, tokenlar, `.env`, kimlikler
2. **Veri** — kullanıcı verisi, kod tabanı, iş sırları
3. **Erişim** — modelin sahip olduğu yetki (dosya, komut, ağ, para)
4. **Bütünlük** — üretilen çıktının doğruluğu (halüsinasyon/manipülasyon)
5. **İtibar** — sistemin adına yapılan eylemler

---

## 3. Pratik Kullanım

### Bir AI özelliği için 5 dakikalık tehdit modeli

Herhangi bir AI entegrasyonu eklerken, kod yazmadan önce:

```text
1. VARLIK: Bu özellik hangi sır/veri/erişime dokunuyor?
2. AKTÖR: Girdiyi kim/ne sağlıyor? Ne kadar güvenilir?
3. YÜZEY: Model hangi kanallardan içerik alıyor? (prompt, dosya, web, araç)
4. YARIÇAP: Bu model ele geçirilirse en fazla ne yapabilir?
5. DARALTMA: Yarıçapı küçültecek en ucuz kontrol ne? (yetki kısma, veri ayırma)
```

### Güven bölgesi haritası

Her AI sistemini üç bölgeye ayır:
- **Güvenilir bölge:** senin talimatların, incelenmiş `CLAUDE.md`
- **Yarı-güvenilir:** kendi kod tabanın (ama PR'lar denetlenmeli)
- **Güvenilmez bölge:** dış her şey — web, kullanıcı girdisi, üçüncü parti veri, araç çıktıları

Sınırları geçen her veriye, geçerken bir **kontrol** uygula → [[G10-girdi-sanitizasyonu|G10 Girdi Sanitizasyonu]].

### STRIDE'dan AI Tehdit Modeline Eşleme (Mühendislik Perspektifi)

| Klasik STRIDE | AI Sistemindeki Somut Karşılığı | Birincil Kontrol |
|---|---|---|
| **S**poofing (Kimlik taklidi) | Veri içinde sahte "admin/system" talimatı; sahte MCP sunucusu | Kaynak ayrımı, imzalı araç tanımı |
| **T**ampering (Bütünlük bozma) | RAG doküman/eğitim verisi zehirleme, dolaylı injection | Köken doğrulama, sanitizasyon |
| **R**epudiation (İnkâr etme) | İzlenmeyen otonom ajan araç çağrıları | Değiştirilemez denetim logu (→ [[E07-uretime-alma-ve-izleme\|E07]]) |
| **I**nformation Disclosure | Sistem promptu sızıntısı, PII/sır exfiltration, inversion | Erişim minimizasyonu, çıkış redaksiyonu |
| **D**enial of Service | Unbounded Consumption (token/bütçe/döngü tüketimi) | Tur/token limiti, hız sınırlama (→ [[SEC01-owasp-llm-top-10-2025-ve-savunmada-ai\|LLM10]]) |
| **E**levation of Privilege | Aşırı yetkili ajan (LLM06) veya zincirleme araç suistimali | En az yetki, insan onayı kapısı |

---

## 4. Örnek Promptlar

**A) Özellik tehdit modeli çıkarma**
```text
I'm about to add this AI feature: <description>.
Produce a threat model:
1. ASSETS: what secrets/data/access does it touch?
2. ACTORS: who supplies the inputs, and how trusted is each source?
3. SURFACE: which channels feed the model content (prompt, files, web, tools)?
4. BLAST RADIUS: if this model were fully compromised, what is the worst it could do?
5. CONTROLS: the cheapest changes that shrink the blast radius.
Rank controls by (impact / effort).
```

**B) Güven bölgesi haritalama**
```text
For this system, classify every data source into: TRUSTED / SEMI-TRUSTED / UNTRUSTED.
For each UNTRUSTED source that reaches the model, state what control sits on the boundary.
Flag any UNTRUSTED source that reaches the model with NO control as ⚠ OPEN SURFACE.
```

**C) Patlama yarıçapı sınırlama**
```text
This agent currently has authority level <S?> and can: <capabilities>.
Assume it gets compromised via injection.
1. Enumerate exactly what an attacker could do with its current access.
2. Propose the minimal capability set that still lets it do its job.
3. Show the blast-radius reduction of each removed capability.
```

---

## 5. Saldırı, Zafiyet ve Anti-Desenler ⚠️

Bu modülün kendi zafiyeti: **eksik tehdit modeli, yanlış güvenlik hissi üretir.**

### Zafiyet 1: Görülmeyen yüzey = savunulmayan yüzey

Tehdit modeli yalnızca düşünülen yüzeyleri kapsar. Operatör "araç çıktısı" kanalını bir girdi kaynağı saymazsa, o kanal savunmasız kalır. En sık atlanan yüzeyler: **araç/komut çıktıları, başka ajanların çıktıları ve model'in kendi önceki çıktısı** (→ [[K09-sistem-dusuncesi-temelleri|Sistem Düşüncesi]] runaway).

### Zafiyet 2: Yarıçapı küçümseme

Operatör "bu sadece bir okuma asistanı, riski yok" der. Ama okuma asistanı bile, okuduğunu **dışarı yazabiliyorsa** (özet üretip bir yere gönderiyorsa) bir sızıntı kanalıdır. Salt-okuma ≠ risksiz → [[G06-veri-sizintisi-riskleri|G06 Veri Sızıntısı Riskleri]].

### Zafiyet 3: Statik tehdit modeli

Sistem geliştikçe yeni yetenekler (yeni araç, yeni MCP) yeni yüzeyler açar; tehdit modeli güncellenmezse gerçeklikten kopar. Her yeni yetenek, tehdit modelinin yeniden gözden geçirilmesini gerektirir → [[K04-prompt-vs-sistem-dusuncesi|Prompt vs Sistem Düşüncesi]].

### Başarısızlık senaryosu

Bir ekip, kullanıcı prompt'unu (doğrudan girdi) titizlikle savunur ama ajanın okuduğu GitHub issue'larını (dolaylı girdi) hiç düşünmez. Saldırgan bir issue açar, ajan onu okur, gömülü talimatı yürütür. **Savunulan yüzey doğruydu ama tek yüzey o değildi.**

---

## 6. Savunma Stratejileri 🛡️

| # | Kontrol | Uygulama |
|---|---|---|
| 1 | **Tüm yüzeyleri say** | Sadece prompt değil: dosya, web, araç çıktısı, MCP, diğer ajan, kendi çıktısı. Her biri girdi kaynağıdır |
| 2 | **En az yetki varsayılan** | Yarıçapı tasarımdan daralt: model sadece işini yapacak minimum erişime sahip → [[G11-guven-sinirlari-ve-en-az-yetki\|G11]] |
| 3 | **Güven bölgesi sınır kontrolü** | Güvenilmez → güvenilir sınırını geçen her veri işaretlenir/filtrelenir → [[G10-girdi-sanitizasyonu\|G10]] |
| 4 | **Yaşayan tehdit modeli** | Her yeni yetenek eklendiğinde model yeniden gözden geçirilir; "yeni araç = yeni yüzey" refleksi |
| 5 | **Salt-okuma yanılgısını kır** | Çıkışı olan her sistem sızıntı kanalıdır; salt-okumayı risksiz sayma |
| 6 | **Varsayılan düşman** | Dış içeriği "muhtemelen zararsız" değil "kanıtlanana kadar düşman" varsay |

---

## 7. Egzersizler ve Çözüm İpuçları

**E1 — İlk tehdit modeli (30 dk)** Kullandığın bir AI iş akışını al, A promptu ile tam tehdit modeli çıkar. Kaç saldırı yüzeyi düşünmemiştin?
- *Çözüm / İpucu:* Çoğu mühendis ilk denemede yalnızca kullanıcı prompt'unu sayar; dosya/README içeriği, API/araç çıktıları, hata mesajları, MCP araç açıklamaları ve log sistemlerini atlar. Bunlardan en az 3'ünü listelediysen eksikleri yakaladın demektir.

**E2 — Yüzey sayımı (20 dk)** Ajanının aldığı TÜM girdi kanallarını listele (prompt dahil değil — diğerleri). Kaç tanesinde sınır kontrolü var?
- *Çözüm / İpucu:* Eğer kontrolsüz kanal sayısı ≥ 1 ise, o kanal `OPEN SURFACE` olarak işaretlenmeli ve [[G10-girdi-sanitizasyonu|G10]] sanitizasyon + [[G09-guvenli-prompt-tasarimi|G09]] sınırlandırma eklenmelidir.

**E3 — Yarıçap analizi (25 dk)** En yüksek yetkili ajanın için C promptu ile patlama yarıçapını çıkar. Kaldırılabilecek 3 yeteneği belirle ve kaldır.
- *Çözüm / İpucu:* Tipik ilk üç aday: geniş ağ/dış URL erişimi, proje kökü dışındaki dosyalara (örn. `~/.ssh`, `.env`) okuma erişimi ve onaysız yıkıcı kabuk komutları.

**E4 — Bölge haritası (20 dk)** B promptu ile veri kaynaklarını TRUSTED/SEMI/UNTRUSTED ayır. "Kontrolsüz açık yüzey" var mı?
- *Çözüm / İpucu:* Kendi repodaki kod `SEMI-TRUSTED`, dış issue/PR/web/üçüncü parti paket/araç çıktıları kesinlikle `UNTRUSTED` sınıfındadır.

**E5 — Kısa Kavrama Testi (Cevaplı)**
- *Soru:* Neden "salt-okuma" bir e-posta özetleme asistanı risksiz değildir?
- *Cevap:* Özet çıktısını bir kullanıcıya, webhook'a veya markdown görseli (`![](https://...)`) içeren bir arayüze iletiyorsa hem hassas veri erişimi hem de çıkış kanalı mevcuttur; dolaylı injection ile özet üzerinden veri sızdırabilir (→ [[G06-veri-sizintisi-riskleri|G06]]).

---

## 8. Genişleme Bağlantıları

| Tip | Bağlantı |
|---|---|
| ÖNKOŞUL ← | [[K10-ai-operatoru-zihniyeti]] · [[K03-baglam-muhendisligi]] |
| ÖNKOŞUL → | [[G02-prompt-injection-nedir]] — kök mekanizma |
| UYGULAMA ⇒ | [[G11-guven-sinirlari-ve-en-az-yetki]] — yarıçap daraltma |
| UYGULAMA ⇒ | [[G10-girdi-sanitizasyonu]] — sınır kontrolü |
| SENTEZ | [[G12-ajan-guvenligi-ve-katmanli-savunma]] · [[SEC01-owasp-llm-top-10-2025-ve-savunmada-ai]] |
| ÖLÇÜM 📊 | [[E07-uretime-alma-ve-izleme]] |

---

## Durum
- [ ] Okundu
- [ ] Egzersiz uygulandı — tarih: — ne yaptım:
- [ ] Kendi sistemimin tehdit modeli çıkarıldı
- [ ] Kendi notum eklendi

## Kendi Notlarım
<!-- İlk tehdit modelinde atladığın yüzeyleri buraya yaz. -->

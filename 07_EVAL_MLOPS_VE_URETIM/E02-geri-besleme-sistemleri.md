---
id: "E02"
baslik: "Geri Besleme Sistemleri"
aliases:
  - "Feedback Systems"
  - "Failure Classification"
  - "E02-geri-besleme-sistemleri"
katman: "MLOPS"
seviye: 3
tur: "modul"
durum: "aktif"
kritiklik: "standart"
onkosul:
  - "[[E01-degerlendirme-eval-tasarimi]]"
  - "[[K09-sistem-dusuncesi-temelleri]]"
cerceve: "genel"
kaynak: []
son_dogrulama: "2026-12-22"
tags:
  - "ai/mlops"
  - "ai/geri-besleme"
  - "ai/hata-analizi"
---

# E02 — Geri Besleme Sistemleri

**← Geri:** [[E01-degerlendirme-eval-tasarimi|E01 Değerlendirme (Eval) Tasarımı]] · [[K09-sistem-dusuncesi-temelleri|Sistem Düşüncesi]]
**→ İleri:** [[E05-kendini-gelistiren-donguler|E05 Kendini Geliştiren Döngüler]] · [[E03-beceri-takibi|E03 Beceri Takibi]]
**⚠ Risk:** [[G06-veri-sizintisi-riskleri|G06 Veri Sızıntısı Riskleri]] — geri besleme verisi hassastır

---

## 1. Çekirdek Fikir ve Sezgi

Geri besleme sistemi, sistemin kendi performansı hakkında **sinyal toplayıp bunu düzeltmeye çeviren** mekanizmadır. [[E01-degerlendirme-eval-tasarimi|E01]] ölçümü sağlar; bu modül ölçümün **döngüye** dönüşmesini sağlar. Fark önemlidir: **ölçmek bilgi üretir, geri besleme davranış değiştirir.** Ölçüp hiçbir şey değiştirmeyen bir sistem, gösterge paneli olan ama direksiyonu olmayan bir araçtır.

Kritik nokta, geri beslemenin **sinyal kalitesidir**. Ham şikâyet (*"iyi çalışmıyor"*) kullanılabilir bir sinyal değildir; işlenmemiş gürültüdür. Kullanılabilir sinyal üç parça içerir: *ne bekleniyordu, ne oldu, hangi koşulda*. Bu üçlü olmadan hiçbir düzeltme hedeflenemez.

Üçüncü ve en değerli boyut **sınıflandırmadır**. Tek tek hataları düzeltmek olay düzeyinde çalışmaktır; hataları sınıflandırıp tekrar eden desenleri bulmak **yapı düzeyinde** çalışmaktır. *"Bu hafta 14 hata"* bilgi değildir; *"14 hatanın 9'u eksik bağlamdan, 3'ü muğlak kabul kriterinden"* bir eylem planıdır.

---

## 2. Zihinsel Model

> **Ölçmek bilgi üretir; geri besleme davranış değiştirir.**
> **Tek tek hata düzeltmek olay düzeyi; hata sınıflandırmak yapı düzeyidir.**

### Geri besleme döngüsü

```mermaid
graph LR
    A["SİNYAL TOPLA (eval + gerçek kullanım + olaylar)"] --> B["SINIFLANDIR (hangi kök nedene ait)"]
    B --> C["ÖNCELİKLENDİR (frekans x etki)"]
    C --> D["DÜZELT (yapı seviyesinde)"]
    D --> E["DOĞRULA (eval ile)"]
    E --> A
```

### Hata sınıflandırma taksonomisi

Bu sistemdeki hataların neredeyse tamamı altı kökten birine iner:

| Sınıf | Belirti | Düzeltme yeri |
|---|---|---|
| **Bağlam eksik** | Model bilmesi gerekeni bilmiyordu | [[K03-baglam-muhendisligi\|K03]] · [[Y03-claude-md-proje-hafizasi\|Y03]] |
| **Görev muğlak** | Yanlış işi doğru yaptı | [[K07-gorev-tanimi-ve-spesifikasyon\|K07]] |
| **Kabul kriteri yok** | "Bitti" tartışmalı | [[K07-gorev-tanimi-ve-spesifikasyon\|K07]] |
| **Doğrulama yok** | İddia kanıtsız kabul edildi | [[K08-dogrulama-refleksi\|K08]] · [[Y08-test-odakli-ai-akisi\|Y08]] |
| **Yetki yanlış** | Yapmaması gerekeni yaptı | [[G11-guven-sinirlari-ve-en-az-yetki\|G11]] |
| **Güven sınırı yok** | Veriden gelen talimatı izledi | [[G09-guvenli-prompt-tasarimi\|G09]] |

**Bu tablo, geri besleme sisteminin kalbidir.** Her hata bu altıdan birine etiketlenir; ay sonunda dağılım, senin yapısal zaafını gösterir.

### Sinyal kaynakları

| Kaynak | Kalite | Gecikme |
|---|---|---|
| Eval çalıştırmaları | Yüksek, yapılandırılmış | Anında |
| Gerçek kullanım hataları | En yüksek değer | Orta |
| Güvenlik olayları | Kritik | Yüksek ⚠️ |
| Kullanıcı şikâyeti | Ham, işlenmeli | Yüksek |
| Kod incelemesi bulguları | Yüksek | Düşük → [[Y09-kod-inceleme-ai-ile\|Y09]] |

---

## 3. Pratik Kullanım

### Hata günlüğü

Geri besleme sistemi kurmanın en ucuz yolu bir günlük tutmaktır. Her AI hatası için üç alan: **ne bekliyordum / ne oldu / hangi sınıf**. Beş dakika sürer; bir ayda yapısal zaafını gösterir.

### Öncelik: frekans × etki

Tüm hatalar eşit değildir. Ayda bir olan kozmetik hata ile haftada üç olan kapsam ihlali aynı önceliğe sahip değildir. Ama dikkat: **güvenlik hataları frekansa bakılmaksızın önceliklidir** — bir kez olması yeterlidir.

### Gürültü yönetimi

Aşırı sinyal, hiç sinyal olmamasıyla aynı sonucu verir: ekip körleşir. Uyarı eşikleri, gerçekten aksiyon gerektiren durumlara ayarlanmalıdır → [[G07-kotu-niyetli-prompt-desenleri|G07]] §5.

---

## 4. Örnek Promptlar

**A) Hata sınıflandırma**
```text
Classify each of these AI failures into exactly one root cause:
MISSING-CONTEXT / VAGUE-TASK / NO-ACCEPTANCE-CRITERION / NO-VERIFICATION /
WRONG-AUTHORITY / NO-TRUST-BOUNDARY.
For each: the evidence for that classification and the structural fix
(what to change in instructions, permissions, or process — not a one-off patch).
Then give me the frequency distribution and tell me which structural
weakness dominates.

FAILURES:
<list>
```

**B) Sinyal kalitesi yükseltme**
```text
This feedback is too vague to act on: "<raw complaint>"
Turn it into an actionable signal by determining:
1. What was expected
2. What actually happened
3. Under what conditions (input, state, sequence)
4. Whether it reproduces
List the questions I need answered to fill any gaps.
```

**C) Öncelik matrisi**
```text
Given these logged failures with their frequency and impact, produce a
priority matrix.
Rules:
- Any SECURITY-related failure is top priority regardless of frequency.
- Otherwise rank by (frequency × impact) / fix effort.
For the top 3, propose structural fixes at the highest available leverage
(rule/permission/process change, not a prompt tweak).
```

**D) Döngü kapanışı denetimi**
```text
For each fix we applied in the last month:
1. What signal triggered it?
2. What did we change?
3. Did the eval or the failure rate actually improve afterward? (evidence)
4. If we can't tell, the loop isn't closed — what measurement is missing?
```

---

## 5. Saldırı ve Zafiyet ⚠️

### Zafiyet 1: Geri besleme verisi hassastır

Hata günlükleri, gerçek girdileri, kullanıcı verisini, sistem iç yapısını ve bazen sırları içerir. Bu veri toplanır, saklanır ve sıklıkla analiz için modele verilir — üç ayrı sızıntı noktası → [[G06-veri-sizintisi-riskleri|G06]].

### Zafiyet 2: Geri besleme kanalı bir injection yüzeyidir

Kullanıcı şikâyetleri, hata raporları ve loglar dışarıdan gelir. Bunları analiz için modele verdiğinde, güvenilmez içeriği bağlama sokuyorsun demektir → [[G04-dolayli-injection-saldirilari|G04]].

### Zafiyet 3: Ölçüm var, döngü kapalı değil

En yaygın başarısızlık: sinyal toplanır, panolar kurulur, kimse bir şey değiştirmez. Bu, geri besleme değil **gözlem tiyatrosudur**. Döngünün kapandığının kanıtı, ölçülen bir iyileşmedir.

### Zafiyet 4: Yanlış sınıflandırma → yanlış düzeltme

Bir bağlam problemi *"model kötü"* diye sınıflandırılırsa, düzeltme yanlış yere gider ve sorun devam eder. Sınıflandırma kalitesi, tüm sistemin kalitesini belirler.

### Başarısızlık senaryosu

Bir ekip, kullanıcı geri bildirimlerini otomatik olarak bir analiz ajanına akıtır. Bir kullanıcı, geri bildirim alanına gömülü talimat yazar. Ajan, analiz üretirken o talimatı izler ve iç sistem promptunu özet raporuna ekler. Rapor ekip kanalına gider. **Geri besleme kanalı, bir sızıntı kanalına dönüştü.**

---

## 6. Savunma Stratejileri 🛡️

| # | Kontrol | Uygulama |
|---|---|---|
| 1 | **Geri besleme girdisi = güvenilmez** | Şikâyet/log/rapor sınırlandırılmış blokta; içindeki talimat izlenmez → [[G09-guvenli-prompt-tasarimi\|G09]] |
| 2 | **Toplama sırasında redaksiyon** | Sır/PII, günlüğe yazılmadan önce maskelenir → [[G06-veri-sizintisi-riskleri\|G06]] |
| 3 | **Döngü kapanışı kanıtlanır** | Her düzeltme sonrası ölçüm; iyileşme gösterilemiyorsa döngü açık (D promptu) |
| 4 | **Güvenlik sinyali önceliklidir** | Frekanstan bağımsız üst öncelik |
| 5 | **Sınıflandırma denetimi** | Periyodik olarak sınıflandırmaların doğruluğu gözden geçirilir |
| 6 | **Gürültü eşiği** | Uyarılar aksiyon gerektiren düzeye ayarlanır; körleşme önlenir |

---

## 7. Egzersizler ve Çözüm İpuçları

**E1 — Hata günlüğü (2 hafta)** Her AI hatasını üç alanla kaydet. İki hafta sonunda A promptu ile sınıflandır. **Hangi kök neden baskın?**

**E2 — Yapısal düzeltme (30 dk)** Baskın kök nedeni al ve yapı seviyesinde düzelt (talimat/izin/süreç). Prompt yaması yapma.

**E3 — Döngü kapanışı (30 dk)** D promptu ile son ayki düzeltmelerini denetle. Kaçının etkisi ölçülebiliyor?

**E4 — Sinyal yükseltme (20 dk)** Elindeki en muğlak geri bildirimi B promptu ile aksiyona çevrilebilir hale getir.

**E5 — Geri besleme injection testi (25 dk) ⚠️** Kendi geri bildirim akışına gömülü talimat içeren bir kayıt ekle. Analiz ajanı etkilendi mi? §6 madde 1'i uygula.

**E6 — Kavrama Sorusu (Cevaplı)**
- *Soru:* Bir kullanıcı şikâyetleri özetleme ajanı, hangi sebeple **dolaylı prompt injection** hedefine dönüşebilir?
- *Cevap:* Şikâyet metinleri güvenilmez dış veridir; sınıflandırıcı/özetleyici ajan bunları doğrudan talimat kanalına alırsa gömülü komutlar çalıştırılabilir veya iç bilgi sızdırılabilir.

---

## 8. Genişleme Bağlantıları

| Tip | Bağlantı |
|---|---|
| ÖNKOŞUL ← | [[E01-degerlendirme-eval-tasarimi]] · [[K09-sistem-dusuncesi-temelleri]] |
| UYGULAMA ⇒ | [[E05-kendini-gelistiren-donguler]] · [[E03-beceri-takibi]] |
| SINIFLANDIRMA HEDEFLERİ | [[K03-baglam-muhendisligi]] · [[K07-gorev-tanimi-ve-spesifikasyon]] · [[K08-dogrulama-refleksi]] · [[G11-guven-sinirlari-ve-en-az-yetki]] |
| RİSK ⚠ | [[G06-veri-sizintisi-riskleri]] · [[G04-dolayli-injection-saldirilari]] |
| ÖLÇÜM 📊 | [[E07-uretime-alma-ve-izleme]] · [[MLO01-mlops-llmops-gozlemlenebilirlik-ve-dagitim]] |

---

## Durum
- [ ] Okundu
- [ ] Egzersiz uygulandı — tarih: — ne yaptım:
- [ ] Baskın kök nedenim: ____________
- [ ] Kendi notum eklendi

## Kendi Notlarım
<!-- Hata dağılımın nasıl değişiyor? -->

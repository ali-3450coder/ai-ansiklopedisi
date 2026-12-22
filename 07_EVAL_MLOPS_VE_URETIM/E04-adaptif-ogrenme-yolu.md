---
id: "E04"
baslik: "Adaptif Öğrenme Yolu"
aliases:
  - "Adaptive Learning Path"
  - "E04-adaptif-ogrenme-yolu"
katman: "MLOPS"
seviye: 2
tur: "rehber"
durum: "aktif"
kritiklik: "standart"
onkosul:
  - "[[E03-beceri-takibi]]"
cerceve: "genel"
kaynak: []
son_dogrulama: "2026-12-22"
tags:
  - "ai/mlops"
  - "ai/ogrenme"
  - "ai/rota"
---

# E04 — Adaptif Öğrenme Yolu

**← Geri:** [[E03-beceri-takibi|E03 Beceri Takibi]] · [[S00-ansiklopedi-moc|Ansiklopedi Haritası]]
**→ İleri:** [[E05-kendini-gelistiren-donguler|E05 Kendini Geliştiren Döngüler]]
**⚠ Risk:** [[G01-ai-tehdit-modeli|G01]] — güvenlik modüllerini erteleme riski

---

## 1. Çekirdek Fikir ve Sezgi

Bu ansiklopedi bir graftır, doğrusal bir kurs değil — dolayısıyla **tek bir doğru sıra yoktur.** Doğru sıra, senin şu anki zayıf halkana ve hedefine bağlıdır. Adaptif öğrenme yolu, [[E03-beceri-takibi|E03]]'teki kanıtı alıp bir sonraki adımı seçme mekanizmasıdır: en zayıf alanı bul, o alanın modülüne git, egzersizi uygula, tekrar ölç. Bu, öğrenmenin kendisine uygulanmış bir geri besleme döngüsüdür.

Sabit müfredatın sorunu, herkesin aynı boşluklara sahip olmadığıdır. Deneyimli bir geliştiricinin bağlam mühendisliğinde boşluğu olabilir ama görev tanımında olmayabilir; başka biri tam tersi. Sabit sıra, bilineni tekrar ederken bilinmeyeni geciktirir. Adaptif rota, eforu **en yüksek marjinal getirili** yere yönlendirir.

Ancak bir istisna vardır ve pazarlık konusu değildir: **güvenlik modülleri ertelenemez.** Adaptif rota, ilgi çekmeyen veya *"sonra bakarım"* denen konuları geciktirme eğilimindedir; güvenlik tam olarak bu kategoriye düşer çünkü acil hissettirmez — ta ki bir olay olana kadar. Bu yüzden hangi rota seçilirse seçilsin, **`G02` (prompt injection) ve `G11` (en az yetki) rotanın ilk üçte birinde olmalıdır.**

---

## 2. Zihinsel Model

> **Doğru sıra yoktur; doğru *sonraki adım* vardır.**
> **Adaptiflik güvenliği erteleme bahanesi değildir.**

### Rota seçim mantığı

```mermaid
graph TD
    A["E03: Zayıf halka ölç"] --> B{"Güvenlik temelleri G02 + G11 tamam mı?"}
    B -->|"hayır"| C["ÖNCE ONLAR (pazarlıksız)"]
    B -->|"evet"| D{"En zayıf alan?"}
    D --> E["İlgili modül + egzersiz"]
    E --> F["Yeniden ölç"]
    F --> A
```

### Hazır rotalar

| Rota | Kim için | Sıra |
|---|---|---|
| **A — Sıfırdan operatör** | Yeni başlayan | K01→K02→K03→K04→K05→K06→**G02**→K07→K08→K10→Y01→Y03→Y05→**G11** |
| **B — Güvenlik öncelikli** | Savunma/red-team | K01→K03→G01→G02→G03→G04→G05→G06→G07→G09→G10→G11→G12→G13→G14→**SEC01** |
| **C — Hızlı üretkenlik** | Bugün sonuç isteyen | K03→K05→Y01→Y03→Y05→Y06→Y08→Y10→**G02**→Y12 |
| **D — Ajan mimarı** | Otomasyon kuran | K10→Y01→Y15→**G11**→Y13→Y14→Y16→**G12**→E01→E07→**MLO01** |
| **E — Ölçüm/olgunluk** | Sistemi olgunlaştıran | E01→**BM01**→E02→E03→E06→E07→**MLO01**→E05→E08 |

**Kalın modüller pazarlıksızdır** — rota ne olursa olsun atlanamaz.

### Zayıf halka → modül eşlemesi

| Zayıf alan (E03'ten) | Git |
|---|---|
| Bağlam tasarımı | [[K03-baglam-muhendisligi\|K03]] → [[Y17-baglam-yonetimi-pratikleri\|Y17]] |
| Görev tanımı | [[K07-gorev-tanimi-ve-spesifikasyon\|K07]] → [[Y08-test-odakli-ai-akisi\|Y08]] |
| Doğrulama | [[K08-dogrulama-refleksi\|K08]] → [[Y09-kod-inceleme-ai-ile\|Y09]] |
| Yetki kararı | [[K10-ai-operatoru-zihniyeti\|K10]] → [[G11-guven-sinirlari-ve-en-az-yetki\|G11]] |
| Güvenlik | [[G02-prompt-injection-nedir\|G02]] → [[G04-dolayli-injection-saldirilari\|G04]] → [[G11-guven-sinirlari-ve-en-az-yetki\|G11]] |
| Kalıcılaştırma | [[K04-prompt-vs-sistem-dusuncesi\|K04]] → [[Y12-slash-komutlari-ve-skills\|Y12]] |
| Ölçüm ve MLOps | [[E01-degerlendirme-eval-tasarimi\|E01]] → [[BM01-degerlendirme-benchmarklari-ve-llm-as-a-judge\|BM01]] → [[MLO01-mlops-llmops-gozlemlenebilirlik-ve-dagitim\|MLO01]] |

---

## 3. Pratik Kullanım

### Haftalık ritim

```text
1. Bu hafta hangi alanda takıldım?        (gözlem)
2. E03 matrisinde o alan hangi seviyede?  (ölçüm)
3. İlgili modüle git, egzersizi UYGULA.   (eylem — okumak değil)
4. Gerçek bir görevde kullan.             (transfer)
5. Durum bloğunu işaretle.                (kayıt)
```

Haftada **bir modül**, gerçekten uygulanmış — on modül okunmuşundan değerlidir.

### Derinlik vs genişlik

| Durum | Strateji |
|---|---|
| Temel katmanda boşluk var | **Derinlik** — ilerlemeden önce doldur |
| Temeller sağlam, uygulama zayıf | **Genişlik** — Y katmanında ilerle |
| Her şey seviye 2'de takılı | **Derinlik** — egzersizleri gerçekten yap |
| Güvenlik seviye 1'de | **Dur** — başka hiçbir şey ilerlemeden önce |

---

## 4. Örnek Promptlar

**A) Sonraki adım seçimi**
```text
Based on my skill assessment below, choose my single next module from this vault.
Rules:
- If G02 (prompt injection) or G11 (least privilege) is not at level 3, one of
  those is the answer regardless of anything else.
- Otherwise pick the module addressing my weakest area with the highest
  marginal return.
Give: the module, why it's next, the ONE exercise to do first, and what
observable behavior change would prove I've internalized it.

ASSESSMENT:
<paste from E03>
```

**B) Rota kişiselleştirme**
```text
My goal for the next 8 weeks: <goal>.
My current levels: <from E03>.
Build a personalized route through this vault:
- one module per week, ordered by dependency and marginal return
- mark the security modules that cannot be deferred
- for each week, the single exercise that matters most
- a checkpoint every 4 weeks: what evidence would show I'm on track?
```

**C) Takılma teşhisi**
```text
I keep failing at <specific situation> despite having read the relevant module.
Diagnose:
1. Is this a knowledge gap or a habit gap?
2. Which prerequisite module might actually be the real gap?
3. What is the smallest repeated practice that would fix it?
Knowledge gaps get reading; habit gaps get repetition. Tell me which this is.
```

---

## 5. Saldırı ve Zafiyet ⚠️

### Zafiyet 1: Güvenlik ertelemesi (birincil risk)

Adaptif rota, *"şu an bana lazım olan"* konulara odaklanır. Güvenlik neredeyse hiçbir zaman "şu an lazım" hissettirmez — ta ki bir olay olana kadar. Bu yüzden pazarlıksız modüller vardır.

### Zafiyet 2: Konfor bölgesi döngüsü

Kişi, zaten iyi olduğu alanlarda ilerlemeyi tercih eder (ilerleme hissi verir). Sonuç: güçlü alan daha güçlü, zayıf halka aynı kalır. Zincirin gücü değişmez.

### Zafiyet 3: Öz-değerlendirme hatası → yanlış rota

Rota, E03'teki değerlendirmeye dayanır. Değerlendirme cömertse rota yanlış olur ve kişi hazır olmadığı yerlere ilerler — özellikle yetki gerektiren konularda tehlikeli → [[E03-beceri-takibi|E03]] §5.

### Zafiyet 4: Sürekli rota değiştirme

Her hafta yeni bir alana atlamak, hiçbir alanda seviye 3'e ulaşmamak demektir. Adaptiflik, tutarsızlık değildir.

### Başarısızlık senaryosu

Bir operatör "hızlı üretkenlik" rotasını seçer ve güvenlik modüllerini *"sonra"* der. Üç ay içinde hooks ve MCP otomasyonları kurar. Yetenek yüksek, savunma sıfırdır. İlk dolaylı injection tam yetkili bir ajanı bulur. **Rota mantıklıydı ama pazarlıksız modülleri atladı.**

---

## 6. Savunma Stratejileri 🛡️

| # | Kontrol | Uygulama |
|---|---|---|
| 1 | **Pazarlıksız modüller** | G02 ve G11 rotanın ilk üçte birinde; atlanamaz |
| 2 | **Yetenek–savunma eşleşmesi** | Her yeni yetenek modülü, eşleşen G modülüyle birlikte alınır |
| 3 | **Zayıf halka önceliği** | Konfor bölgesi yerine en düşük seviyeli alan |
| 4 | **Sert öz-değerlendirme** | Rota, cömert olmayan bir ölçüme dayanır → [[E03-beceri-takibi\|E03]] |
| 5 | **Seviye 3'e kadar kal** | Bir alanda alışkanlık oluşmadan diğerine geçme |
| 6 | **4 haftalık kontrol noktası** | Kanıt yoksa rota yanlış — yeniden değerlendir |

---

## 7. Egzersizler ve Çözüm İpuçları

**E1 — Kişisel rota (30 dk)** B promptu ile 8 haftalık rotanı çıkar. Pazarlıksız modüller ilk üçte birde mi?

**E2 — Yetenek–savunma denetimi (20 dk) ⚠️** Şimdiye kadar aldığın yetenek modüllerini listele. Her birinin eşleşen G modülünü aldın mı? Almadıysan önce onları tamamla.

**E3 — Konfor bölgesi testi (15 dk)** Son 5 modülünü incele: zayıf alanlarına mı, güçlü alanlarına mı gittin?

**E4 — Takılma teşhisi (20 dk)** Tekrar tekrar başarısız olduğun bir durumu C promptu ile analiz et. Bilgi boşluğu mu, alışkanlık boşluğu mu?

**E5 — Kontrol noktası (4 haftada bir)** Rotanın 4. haftasında: hangi davranış değişikliğini kanıtlayabiliyorsun? Kanıt yoksa hız düşür, derinleş.

**E6 — Kavrama Sorusu (Cevaplı)**
- *Soru:* Bir mühendis "önce çoklu-ajan orkestrasyonunu bitireyim, güvenliği sonraki çeyreğe bırakayım" diyor. Neden yanlış bir sıralama?
- *Cevap:* Çoklu-ajan yeteneği (yüksek otonomi + araç zinciri), `G02`/`G11`/`G12` bilgisi olmadan kurulduğunda patlama yarıçapını katlayarak büyütür. Yetenek daima eşleşen savunma modülüyle birlikte alınmalıdır.

---

## 8. Genişleme Bağlantıları

| Tip | Bağlantı |
|---|---|
| ÖNKOŞUL ← | [[E03-beceri-takibi]] |
| REFERANS | [[S00-ansiklopedi-moc]] · [[S01-graf-ve-ogrenme-mimarisi]] |
| PAZARLIKSIZ ⚠ | [[G02-prompt-injection-nedir]] · [[G11-guven-sinirlari-ve-en-az-yetki]] |
| GERİ BESLEME ↺ | [[E05-kendini-gelistiren-donguler]] |

---

## Durum
- [ ] Okundu
- [ ] Egzersiz uygulandı — tarih: — ne yaptım:
- [ ] Kişisel rotam çıkarıldı
- [ ] Yetenek–savunma eşleşmem tam ⚠️
- [ ] Kendi notum eklendi

## Kendi Notlarım
<!-- Rotanı buraya yaz ve haftalık işaretle. -->

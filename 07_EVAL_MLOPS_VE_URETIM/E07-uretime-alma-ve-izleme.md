---
id: "E07"
baslik: "Üretime Alma ve İzleme"
aliases:
  - "Production Deployment and Monitoring"
  - "E07-uretime-alma-ve-izleme"
katman: "MLOPS"
seviye: 4
tur: "modul"
durum: "aktif"
kritiklik: "cekirdek"
onkosul:
  - "[[E01-degerlendirme-eval-tasarimi]]"
  - "[[G12-ajan-guvenligi-ve-katmanli-savunma]]"
cerceve: "genel"
kaynak: []
son_dogrulama: "2026-12-22"
tags:
  - "ai/mlops"
  - "ai/uretim"
  - "ai/izleme"
  - "ai/olay-mudahale"
---

# E07 — Üretime Alma ve İzleme

**← Geri:** [[E01-degerlendirme-eval-tasarimi|E01 Değerlendirme (Eval) Tasarımı]] · [[G12-ajan-guvenligi-ve-katmanli-savunma|G12 Ajan Güvenliği]] · [[Y16-coklu-ajan-ve-orkestrasyon|Çoklu Ajan]]
**→ İleri:** [[MLO01-mlops-llmops-gozlemlenebilirlik-ve-dagitim|MLO01 MLOps, LLMOps ve Dağıtım]] · [[E08-deger-uretimi-ve-monetizasyon|E08 Değer Üretimi]] · [[E05-kendini-gelistiren-donguler|E05 Kendini Geliştiren Döngüler]]
**⚠ Risk:** [[G12-ajan-guvenligi-ve-katmanli-savunma|G12]] · [[G06-veri-sizintisi-riskleri|G06]]

> **Uygulama Yığını İçin:** OpenTelemetry, Langfuse/LangSmith, Docker/Kubernetes, drift tespiti (PSI/KS), canary/shadow dağıtım ve SLO bütçesi detayları → [[MLO01-mlops-llmops-gozlemlenebilirlik-ve-dagitim|MLO01]].

---

## 1. Çekirdek Fikir ve Sezgi

Bir AI sistemini üretime almak, onu **kontrolün azaldığı bir ortama** koymaktır: gerçek kullanıcılar, gerçek veri, gerçek sonuçlar ve senin izlemediğin anlarda çalışan kod. Geliştirme sırasında her adımı gördüğün, her çıktıyı okuduğun bir sistem; üretimde binlerce kez, sen uyurken, tahmin etmediğin girdilerle çalışır. Bu geçiş, **gecikme** probleminin en keskin halidir: sapma ile fark ediliş arasındaki süre dramatik biçimde uzar.

Bu yüzden üretimin temel gereksinimi kalite değil **gözlemlenebilirliktir**. Mükemmel çalışan ama ne yaptığı görülmeyen bir sistem, iyi çalışan ama izlenen bir sistemden daha risklidir — çünkü ilkinde bozulmayı ancak zarar oluştuğunda öğrenirsin. Kural şudur: **otonomi arttıkça gözlemlenebilirlik artmalıdır, azalmamalı.** Ajanın ne yaptığını görmüyorsan, ona verdiğin yetki fiilen denetimsizdir → [[G11-guven-sinirlari-ve-en-az-yetki|G11]].

Üçüncü gereksinim **geri alınabilirliktir**. Üretimde her şey er ya da geç ters gider; sorun bu değildir. Sorun, ters gittiğinde geri dönüş yolunun olmamasıdır. Devreye alma kademeli, değişiklikler geri alınabilir, kritik akışlar kapatılabilir olmalıdır. *"Çalışıyor"* bir durum değil, sürekli doğrulanan bir iddiadır.

---

## 2. Zihinsel Model

> **Üretim = kontrolün azaldığı ortam. Gözlemlenebilirlik, kaybettiğin kontrolün yerine geçer.**
> **Otonomi arttıkça izleme artmalı. Görmediğin yetki, denetimsiz yetkidir.**

### Üretim hazırlık katmanları

```mermaid
graph TD
    A["1. GÖZLEMLENEBİLİRLİK (ne yaptığını görüyor muyum?)"] --> B["2. GERİ ALINABİLİRLİK (bozulursa dönebilir miyim?)"]
    B --> C["3. SINIRLAMA (en kötü senaryo ne kadar kötü?)"]
    C --> D["4. UYARI (bozulduğunu nasıl öğrenirim?)"]
    D --> E["5. MÜDAHALE (kim, nasıl durdurur?)"]
```

Beşi de yoksa üretime alma; **prototip olarak kalsın.**

### Ne loglanır

| Kayıt | Neden | Hassasiyet |
|---|---|---|
| Her araç/eylem çağrısı | Ne yaptığını bilmek | Orta |
| Kararların girdisi (özet) | Neden yaptığını anlamak | **Yüksek** ⚠️ |
| Eval/kalite metrikleri | Kayma tespiti | Düşük |
| Reddedilen/bloklanan istekler | **Saldırı tespiti** ⚠️ | Orta |
| Maliyet/gecikme | Bütçe ve performans | Düşük |
| Injection bayrakları | Güvenlik sinyali ⚠️ | Orta |

**Dördüncü ve altıncı satır kritik:** bloklanan istekler ve injection bayrakları, saldırının erken uyarı sistemidir. Bunları loglamayan sistem, saldırı altında olduğunu bilemez.

### Uyarı tasarımı

| Uyarı tipi | Eşik |
|---|---|
| Güvenlik (injection tespiti, yetki ihlali) | **Her olay** ⚠️ |
| Kalite kayması | Eval skoru eşiğin altına |
| Anormal davranış | Beklenmedik araç çağrısı deseni |
| Maliyet | Bütçe aşımı |

Fazla uyarı = uyarı yok (körleşme) → [[E02-geri-besleme-sistemleri|E02]].

---

## 3. Pratik Kullanım ve Teslim Kapısı

### Kademeli devreye alma

| Aşama | Kapsam | Kontrol |
|---|---|---|
| 1 Gölge (*Shadow*) | Çalışır ama çıktısı kullanılmaz | Karşılaştırmalı gözlem |
| 2 Sınırlı (*Canary*) | Küçük kullanıcı/görev dilimi | Yakın izleme |
| 3 Genişletilmiş | Çoğunluk | Otomatik uyarılar |
| 4 Tam | Hepsi | Rutin izleme + periyodik eval |

Her aşamada **geri dönüş (*rollback*)** hazır olmalı. Aşama atlamak, gözlem penceresini kaybetmektir.

### Sürüm Teslim Kapısı (*Release Gate*)

Her üretim sürümünden önce teslim ve kalite kontrol listesini (tam hâli → [[E01-degerlendirme-eval-tasarimi|E01 §3]]) doldur:

```text
Sonuç: [Yayınlanan sürüm / değişen davranış]
Değişiklikler: [Prompt, model ID, araç şeması, config]
Doğrulama: [Çalıştırılan eval/test komutu, skor, güvenlik regresyonu = 0]
Sınırlamalar: [Kalan belirsizlik, bilinçli kapsam dışı bırakılanlar]
```

### Kill switch

Her üretim AI sisteminin **kapatma anahtarı** olmalıdır: tek bir eylemle (ör. *feature flag*, API gateway anahtarı veya container ölçek sıfırlama) devre dışı bırakılabilmeli ve bunu kimin yapabileceği önceden belli olmalı. Olay anında *"nasıl durdururuz?"* sorusunu ilk kez sormak, en pahalı senaryodur.

---

## 4. Örnek Promptlar

**A) Üretim hazırlık denetimi**
```text
Assess production readiness of this AI system: <describe>.
For each layer, report READY / PARTIAL / MISSING with evidence:
1. OBSERVABILITY — can I see what it did and why, after the fact?
2. REVERSIBILITY — can every action it takes be undone? Which cannot?
3. CONTAINMENT — worst case if it misbehaves for an hour unnoticed?
4. ALERTING — how would I learn it broke, and how fast?
5. RESPONSE — who can stop it, how, and how quickly?
Any MISSING layer means this should stay a prototype. Say so plainly.
```

**B) Loglama tasarımı**
```text
Design the logging for this agent in production.
Specify what to record for: tool calls, decision inputs, quality metrics,
blocked/refused requests, injection flags, cost.
For each: the retention period and what must be redacted before storage
(secrets, PII, credentials).
Then: which log lines would let me reconstruct an incident after the fact?
```

**C) Olay müdahale planı**
```text
Write an incident response plan for this AI system.
Cover:
1. DETECT — what signals indicate an incident (quality, security, cost)?
2. STOP — the exact steps to halt the system; who can do it.
3. ASSESS — what to check first: what did it touch, what data was exposed?
4. CONTAIN — how to limit ongoing damage (revoke credentials, block channels).
5. RECOVER — how to restore and verify safe operation.
6. LEARN — what feeds back into eval and rules.
Keep it executable under pressure — short, ordered steps.
```

**D) Kayma tespiti**
```text
Compare current production behavior against our recorded baseline:
- eval scores by category (including security cases)
- rate of blocked/flagged requests
- distribution of tool calls (any new or unusual patterns?)
- cost and latency per successful outcome
Flag anything that drifted, and state whether the cause is likely a model
change, an instruction change, or a change in input distribution.
```

---

## 5. Saldırı ve Zafiyet ⚠️

### Zafiyet 1: Loglar bir sızıntı havuzudur

İyi loglama, kararların girdilerini kaydeder — yani kullanıcı verisi, sistem iç yapısı, bazen sırlar. Loglar genellikle daha geniş erişimli sistemlerde saklanır ve uzun süre tutulur. **İyi gözlemlenebilirlik, kötü yapılırsa iyi bir sızıntı kaynağıdır** → [[G06-veri-sizintisi-riskleri|G06]].

### Zafiyet 2: Gözlemlenebilirlik yokken otonomi

En yaygın üretim hatası: yetenek hızla artar, izleme geride kalır. Ajan 40 adım atar, insan sonucu görür, aradaki 39 adım kayıttır ya da hiç yoktur. Bir olay olduğunda ne olduğu **yeniden kurulamaz**.

### Zafiyet 3: Kill switch'in olmaması veya test edilmemesi

Kapatma anahtarı olmayan sistem, olay anında kesilemez. Daha sinsisi: var ama hiç test edilmemiştir ve çalışmaz.

### Zafiyet 4: Uyarı körleşmesi

Aşırı uyarı, gerçek güvenlik sinyalini gürültüde boğar. Ekip uyarılara bakmayı bırakır ve sistem fiilen izlenmez hale gelir.

### Zafiyet 5: İzleme sistemi de bir saldırı yüzeyi

Loglar bir panoya veya analiz ajanına akıyorsa, log içeriğine gömülü talimat o sisteme ulaşır → [[G04-dolayli-injection-saldirilari|G04]], [[E02-geri-besleme-sistemleri|E02]].

### Başarısızlık senaryosu

Bir ekip, müşteri taleplerini işleyen bir ajanı üretime alır. Loglama vardır ama redaksiyon yoktur; loglar tüm ekibin eriştiği bir panoya akar. Aylar sonra fark edilir: loglar müşteri kimlik bilgilerini içermektedir ve pano üçüncü taraf bir servistedir. **Güvenlik olayı, ajan hiç kötü davranmadan gerçekleşti — izleme altyapısı sızdırdı.**

---

## 6. Savunma Stratejileri 🛡️

| # | Kontrol | Uygulama |
|---|---|---|
| 1 | **Log redaksiyonu** | Sır/PII, yazılmadan önce maskelenir; saklama süresi sınırlı → [[G06-veri-sizintisi-riskleri\|G06]] |
| 2 | **Otonomi ↔ izleme oranı** | Yetki artışı, izleme artışı olmadan yapılmaz |
| 3 | **Test edilmiş kill switch** | Kapatma anahtarı düzenli olarak **denenir**, sadece belgelenmez |
| 4 | **Güvenlik uyarısı ayrı kanal** | Injection/yetki ihlali uyarıları gürültüden ayrı, her olayda |
| 5 | **Log erişimi kısıtlı** | Loglar üretim verisi kadar korunur; geniş paylaşım yok |
| 6 | **Log içeriği = güvenilmez** | Log analiz ajanları için güven sözleşmesi zorunlu → [[E02-geri-besleme-sistemleri\|E02]] |
| 7 | **Kademeli devreye alma** | Gölge → sınırlı → genişletilmiş → tam; her aşamada geri dönüş |
| 8 | **Periyodik eval üretimde** | Kayma sessizdir; düzenli ölçüm şart → [[E01-degerlendirme-eval-tasarimi\|E01]] |

---

## 7. Egzersizler ve Çözüm İpuçları

**E1 — Hazırlık denetimi (35 dk) ⚠️** A promptu ile mevcut (veya planlanan) sistemini değerlendir. Kaç katman `MISSING`? `MISSING` varsa üretime alma.

**E2 — Olay tatbikatı (30 dk) ⚠️** C promptu ile müdahale planı yaz, sonra **gerçekten uygula**: sistemi durdur, süreyi ölç. Ne kadar sürdü?

**E3 — Log redaksiyon denetimi (25 dk) ⚠️** Mevcut loglarından bir örnek al. Kaç adet sır/PII içeriyor? Kimler erişebiliyor?

**E4 — Kill switch testi (15 dk) ⚠️** Kapatma anahtarını dene. Çalıştı mı? Kim yapabiliyor?

**E5 — Kayma takibi (aylık)** D promptu ile baseline karşılaştırması yap. Sessiz kayma var mı?

**E6 — Kavrama Sorusu (Cevaplı)**
- *Soru:* Canary dağıtımı ile Shadow (gölge) dağıtımı arasındaki temel fark nedir?
- *Cevap:* **Shadow** dağıtımda yeni sürüm gerçek trafiğin bir kopyasını işler ama yanıtı kullanıcıya **döndürülmez** (sıfır kullanıcı etkisiyle karşılaştırma). **Canary** dağıtımda ise küçük bir gerçek kullanıcı yüzdesine (örn. %1–5) yeni sürümün çıktısı doğrudan döndürülür.

---

## 8. Genişleme Bağlantıları

| Tip | Bağlantı |
|---|---|
| ÖNKOŞUL ← | [[E01-degerlendirme-eval-tasarimi]] · [[G12-ajan-guvenligi-ve-katmanli-savunma]] |
| UYGULAMA YIĞINI ⇒ | [[MLO01-mlops-llmops-gozlemlenebilirlik-ve-dagitim]] |
| İLGİLİ | [[Y16-coklu-ajan-ve-orkestrasyon]] · [[Y13-hooks-ve-otomasyon-kancalari]] · [[Y10-git-ve-ai]] |
| RİSK ⚠ | [[G06-veri-sizintisi-riskleri]] · [[G04-dolayli-injection-saldirilari]] · [[G11-guven-sinirlari-ve-en-az-yetki]] |
| GERİ BESLEME ↺ | [[E02-geri-besleme-sistemleri]] · [[E05-kendini-gelistiren-donguler]] |
| DEĞER ⇒ | [[E08-deger-uretimi-ve-monetizasyon]] |

---

## Durum
- [ ] Okundu
- [ ] Egzersiz uygulandı — tarih: — ne yaptım:
- [ ] 5 katmanın hepsi READY ⚠️
- [ ] Kill switch test edildi ⚠️
- [ ] Kendi notum eklendi

## Kendi Notlarım
<!-- Olay tatbikatında durdurma süren ne kadardı? -->

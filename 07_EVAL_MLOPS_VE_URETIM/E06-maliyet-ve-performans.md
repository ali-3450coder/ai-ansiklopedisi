---
id: "E06"
baslik: "Maliyet ve Performans"
aliases:
  - "Cost and Performance"
  - "Prompt Caching and Token Economics"
  - "E06-maliyet-ve-performans"
katman: "MLOPS"
seviye: 3
tur: "modul"
durum: "aktif"
kritiklik: "standart"
onkosul:
  - "[[K02-token-ve-baglam-penceresi]]"
  - "[[E01-degerlendirme-eval-tasarimi]]"
cerceve: "genel"
kaynak: []
son_dogrulama: "2026-12-22"
tags:
  - "ai/mlops"
  - "ai/maliyet"
  - "ai/performans"
  - "ai/caching"
---

# E06 — Maliyet ve Performans

**← Geri:** [[K02-token-ve-baglam-penceresi|Token ve Bağlam Penceresi]] · [[E01-degerlendirme-eval-tasarimi|E01 Değerlendirme (Eval) Tasarımı]] · [[Y17-baglam-yonetimi-pratikleri|Bağlam Yönetimi]]
**→ İleri:** [[E07-uretime-alma-ve-izleme|E07 Üretime Alma ve İzleme]] · [[E08-deger-uretimi-ve-monetizasyon|E08 Değer Üretimi ve Monetizasyon]] · [[MLO01-mlops-llmops-gozlemlenebilirlik-ve-dagitim|MLO01 MLOps ve LLMOps]]
**⚠ Risk:** [[G06-veri-sizintisi-riskleri|G06]] · [[SEC01-owasp-llm-top-10-2025-ve-savunmada-ai|LLM10 Unbounded Consumption]]

---

## 1. Çekirdek Fikir ve Sezgi

Maliyet ve performans, AI sistemlerinde **aynı kaynağın iki yüzüdür**: **token.** Her token hem para hem zamandır; bağlamı şişiren her karar aynı anda faturayı ve gecikmeyi büyütür. İyi haber şu: bağlam mühendisliğindeki kalite disiplini ile maliyet disiplini **aynı yöne çeker.** Alakasız içeriği çıkarmak hem sinyali yükseltir hem maliyeti düşürür hem saldırı yüzeyini daraltır.

Ama optimizasyonun sırası önemlidir ve çoğu ekip yanlış uçtan başlar. En yüksek getirili müdahale model seçimi veya parametre ayarı değil, **gereksiz işi hiç yapmamaktır**: okunmayacak dosyayı okumamak, çalıştırılmayacak komutu çalıştırmamak, ajanla yapılmaması gereken deterministik işi script'e vermek. **Yapılmayan iş, en ucuz iştir.**

Üçüncü ilke: **maliyet tek başına bir metrik değildir.** Ucuz ama yanlış çıktı, pahalı ve doğru çıktıdan pahalıdır — çünkü düzeltme turu, insan zamanı ve hata maliyeti eklenir. Doğru metrik *"istek başına maliyet"* değil, **"başarılı sonuç başına toplam maliyettir (*cost per successful outcome*)"**:

$$\text{Başarılı Sonuç Başına Maliyet} = \frac{\text{Toplam Token/Altyapı Maliyeti} + \text{Yeniden Deneme Maliyeti} + \text{İnsan Düzeltme Maliyeti}}{\text{Kabul Edilebilir Başarılı Görev Sayısı}}$$

---

## 2. Zihinsel Model

> **Token = para × zaman. Tek kaldıraç, iki sonuç.**
> **Doğru metrik: istek başına maliyet değil, BAŞARILI SONUÇ başına maliyet.**

### Optimizasyon merdiveni (yukarıdan aşağı getiri)

```mermaid
graph TD
    A["1. İŞİ HİÇ YAPMA (gereksiz okuma/çağrı/ajan)"] --> B["2. BAĞLAMI DARALT (hedefli okuma, filtreli çıktı)"]
    B --> C["3. TEKRARI KES (komut/script/prompt caching)"]
    C --> D["4. MODEL SEÇİMİ (işe uygun kapasite / yönlendirme)"]
    D --> E["5. PARAMETRE AYARI (effort / quantization / en düşük getiri)"]
```

Çoğu ekip 4 ve 5'ten başlar; asıl kazanç 1, 2 ve 3'tedir.

### Maliyet kalemleri

| Kalem | Büyüme | Kontrol |
|---|---|---|
| Gereksiz dosya okuma | Sıçramalı | Arama-önce → [[Y04-arac-kullanimi-ve-izinler\|Y04]] |
| Ham araç çıktısı | **Kontrolsüz** | Filtreleme → [[Y11-terminal-ai-is-akislari\|Y11]] |
| Uzayan oturum | Doğrusal (veya çok turlu ajanlarda karesel!) | Devir + compaction + sıfırlama → [[Y17-baglam-yonetimi-pratikleri\|Y17]] |
| Şişkin `CLAUDE.md` | Her oturumda sabit | Cimrilik → [[Y03-claude-md-proje-hafizasi\|Y03]] |
| Gereksiz iterasyon | Çarpan | Kabul kriteri → [[K07-gorev-tanimi-ve-spesifikasyon\|K07]] |
| Deterministik işi ajana verme | Çarpan | Script/komut → [[Y12-slash-komutlari-ve-skills\|Y12]] |
| Çoklu ajan (gereksizse) | Çarpan | Bağımsızlık testi → [[Y16-coklu-ajan-ve-orkestrasyon\|Y16]] |

### Prompt Caching ile Maliyet Mühendisliği (R01 §10.7)

Aynı büyük öneki (sistem promptu + belgeler + araç şemaları) defalarca gönderiyorsan **prompt caching**, önbellekten okunan girdi token'larında büyük tasarruf sağlar (sağlayıcı fiyatlaması zamanla değişebilir; güncel oranlar için `doğrulama gerekli`).

- **Altın Kural:** Sabit içerik **önde** (cache'lenir), değişen içerik (kullanıcı sorusu, zaman damgası) **sonda** yer almalıdır.
- **Sessiz Önbellek Bozucu (*Cache Buster*):** Önekin içine tek bir baytlık değişen veri (`timestamp`, `UUID`, sırasız JSON anahtarı) koymak tüm önbelleği sıfırlar!

```python
# Kavramsal Claude Messages API ornegi (API anahtari ANTHROPIC_API_KEY env'den okunur)
# Not: Guncel model ID'leri ve sampling kisitlari icin S03'e bakiniz.
def build_cached_request(model_id: str, static_context: str, user_query: str) -> dict:
    return {
        "model": model_id,
        "max_tokens": 1024,
        "system": [
            {
                "type": "text",
                "text": static_context,
                "cache_control": {"type": "ephemeral"},
            }
        ],
        "messages": [
            {"role": "user", "content": user_query},
        ],
    }
```

### Model seçimi mantığı (*Model Routing*)

| Görev | Uygun kapasite |
|---|---|
| Sınıflandırma, format dönüşümü, basit çıkarım | Küçük/hızlı model |
| Kod yazma, hata ayıklama, mimari | Yüksek kapasite |
| Güvenlik denetimi, kritik karar | **Yüksek kapasite** — tasarruf yapılacak yer değil |
| Toplu/tekrarlı işlem | Küçük model + iyi eval |

**Kural:** Yanlışlığın maliyeti yüksek olan yerde model küçültme. Güvenlik ve kritik kararlarda tasarruf, en pahalı tasarruftur. Yerel açık ağırlık optimizasyonu için → [[L05-inference-optimizasyonu-quantization-ve-yerel-llm|Inference Optimizasyonu ve Quantization]].

---

## 3. Pratik Kullanım

### Ölçmeden optimize etme

Optimizasyona başlamadan önce baseline al: tipik bir görev kaç girdi/çıktı token, kaç araç çağrısı, kaç saniye/dakika sürüyor? Ölçüm yoksa "iyileştirme" bir histir.

### Kalite/maliyet dengesi

Her optimizasyon adımından sonra eval çalıştır (→ [[E01-degerlendirme-eval-tasarimi|E01]]). Maliyet düştü ama eval skoru düştüyse, tasarruf değil **kalite satışı** yapmışsın demektir.

---

## 4. Örnek Promptlar

**A) Maliyet profili çıkarma**
```text
Analyze the cost profile of this workflow: <describe>.
Break down where tokens/time actually go:
- file reads (which were necessary? which weren't?)
- tool output volume (what could have been filtered?)
- conversation growth (was a reset needed earlier?)
- iterations (how many were caused by unclear acceptance criteria?)
Rank the waste sources by size, and propose fixes starting from
"don't do the work at all" before "use a smaller model".
```

**B) İş eleme denetimi**
```text
For this task, before optimizing anything:
1. Which steps could be skipped entirely without changing the outcome?
2. Which steps are deterministic and belong in a script rather than an agent?
3. Which repeated work could be cached or turned into a saved command?
Answer these before proposing any model or parameter change.
```

**C) Model seçimi**
```text
For each step in this pipeline, recommend the appropriate model capacity
(small/fast vs high-capacity) based on:
- cost of being wrong at that step
- whether the output is verified downstream
- whether the step is security-relevant
Rule: never downgrade a step whose errors are expensive or security-relevant,
even if it's the biggest cost line.
```

**D) Kalite/maliyet doğrulaması**
```text
I applied this optimization: <describe>.
1. Run the eval set. Compare scores against the recorded baseline.
2. Report cost/latency change alongside quality change.
3. If any quality or security case regressed, the optimization is a
   quality sale, not a saving — flag it and recommend reverting.
```

---

## 5. Saldırı ve Zafiyet ⚠️

### Zafiyet 1: Maliyet optimizasyonu savunmayı keser

En sinsi risk. Güvenlik kontrolleri token maliyetlidir: güven sözleşmeleri, sanitizasyon, ikinci model denetimi, eval güvenlik vakaları. Maliyet baskısı altında bunlar ilk kesilenlerdir — çünkü *"çoğu zaman bir işe yaramıyor"* görünürler. **Görünmez koruma, kesilmesi en kolay maliyettir.**

### Zafiyet 2: Küçük modele indirgeme, güvenlik yargısını zayıflatır

Güvenlik denetimi veya kritik karar veren adımda kapasite düşürmek, tespit oranını düşürür. Tasarruf ölçülebilir, kaybedilen koruma ölçülemez — bu asimetri yanlış karar üretir.

### Zafiyet 3: Bağlam kesme ile kural düşürme

Maliyet için bağlamı agresif kesmek, güvenlik kurallarının pencereden düşmesine yol açabilir → [[K02-token-ve-baglam-penceresi|K02]]. Kesilecek şey gürültü olmalı, kalıcı kısıtlar değil.

### Zafiyet 4: Kaynak tüketimi saldırısı (OWASP LLM10)

Bir saldırgan, ajanı gereksiz uzun/tekrarlı içerik işlemeye zorlayarak maliyet üretebilir (*denial-of-wallet* / ekonomik DoS). Bütçe sınırı ve girdi uzunluk limiti bunun savunmasıdır → [[G10-girdi-sanitizasyonu|G10]], [[SEC01-owasp-llm-top-10-2025-ve-savunmada-ai|SEC01]].

### Başarısızlık senaryosu

Bir ekip fatura baskısıyla `CLAUDE.md`'yi "sadeleştirir" ve 12 satırlık güvenlik sözleşmesini 2 satıra indirir. Token maliyeti %8 düşer, eval skoru değişmez (eval'de güvenlik vakası yoktur). Altı hafta sonra dolaylı injection ile sızıntı olur. **Tasarruf ölçüldü, kayıp ölçülmedi.**

---

## 6. Savunma Stratejileri 🛡️

| # | Kontrol | Uygulama |
|---|---|---|
| 1 | **Güvenlik kontrolleri optimizasyon dışı** | Güven sözleşmesi, sanitizasyon, güvenlik eval'leri maliyet kesintisine kapalı |
| 2 | **Eval güvenlik vakaları zorunlu** | Optimizasyonun güvenliği bozmadığını ölçebilmek için → [[E01-degerlendirme-eval-tasarimi\|E01]] |
| 3 | **Kritik adımda kapasite düşürme yok** | Yanlışlığın pahalı olduğu yerde model küçültülmez (C promptu) |
| 4 | **Başarılı sonuç başına maliyet** | Metrik istek başına değil; kalite satışını görünür kılar |
| 5 | **Bütçe sınırı** | Ajan başına maksimum token/adım; LLM10 saldırısına karşı |
| 6 | **Girdi uzunluk limiti** | Aşırı uzun güvenilmez girdi reddedilir → [[G10-girdi-sanitizasyonu\|G10]] |
| 7 | **Optimizasyon sonrası doğrulama** | Her değişiklikten sonra eval; güvenlik gerilemesi bloklayıcı (D promptu) |

---

## 7. Egzersizler ve Çözüm İpuçları

**E1 — Baseline ölçümü (25 dk)** Tipik bir görevin token/araç çağrısı/süre profilini çıkar. Nereye gidiyor?

**E2 — İş eleme (30 dk)** B promptu ile bir iş akışını denetle. Kaç adım tamamen gereksizdi? Kaçı script olmalıydı?

**E3 — Merdiven testi (30 dk)** Optimizasyonu merdivenin 1. basamağından başlatarak uygula. Model değiştirmeden ne kadar kazandın?

**E4 — Kalite satışı testi (25 dk) ⚠️** Bir optimizasyon uygula, D promptu ile eval karşılaştır. Güvenlik vakalarında gerileme var mı?

**E5 — Bütçe sınırı (20 dk) ⚠️** Ajanına token/adım bütçesi koy. Aşırı uzun bir girdiyle test et — bütçede durdu mu?

**E6 — Kavrama Sorusu (Cevaplı)**
- *Soru:* Prompt caching kullanan bir sistemde `system` mesajının en başına `"Bugünün tarihi ve saati: ..."` eklemek neden maliyeti patlatabilir?
- *Cevap:* Önbellek önek (*prefix*) eşleşmesine göre çalışır. En baştaki tek bir saniye/tarih değişikliği, ardından gelen on binlerce token'lık sabit bağlamın her istekte yeniden işlenmesine (*cache miss*) neden olur. Değişen değerler her zaman en sona koyulmalıdır.

---

## 8. Genişleme Bağlantıları

| Tip | Bağlantı |
|---|---|
| ÖNKOŞUL ← | [[K02-token-ve-baglam-penceresi]] · [[E01-degerlendirme-eval-tasarimi]] |
| UYGULAMA ⇒ | [[Y17-baglam-yonetimi-pratikleri]] · [[L05-inference-optimizasyonu-quantization-ve-yerel-llm]] |
| RİSK ⚠ | [[G06-veri-sizintisi-riskleri]] · [[G10-girdi-sanitizasyonu]] · [[SEC01-owasp-llm-top-10-2025-ve-savunmada-ai]] |
| ÖLÇÜM 📊 | [[E07-uretime-alma-ve-izleme]] · [[MLO01-mlops-llmops-gozlemlenebilirlik-ve-dagitim]] |
| DEĞER ⇒ | [[E08-deger-uretimi-ve-monetizasyon]] |

---

## Durum
- [ ] Okundu
- [ ] Egzersiz uygulandı — tarih: — ne yaptım:
- [ ] Baseline'ım: ____ token / ____ araç çağrısı
- [ ] Güvenlik kontrolleri optimizasyon dışı ⚠️
- [ ] Kendi notum eklendi

## Kendi Notlarım
<!-- En büyük israf kaynağın neydi? -->

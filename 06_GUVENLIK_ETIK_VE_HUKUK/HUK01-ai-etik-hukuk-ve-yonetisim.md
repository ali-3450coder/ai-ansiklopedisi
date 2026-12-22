---
id: "HUK01"
baslik: "AI Etik, Hukuk, Uyum ve Yönetişim"
aliases:
  - "AI Ethics Law and Governance"
  - "EU AI Act NIST AI RMF ISO 42001"
  - "KVKK ve GDPR"
katman: "GUVENLIK"
seviye: 3
tur: "referans"
durum: "aktif"
kritiklik: "cekirdek"
onkosul:
  - "[[G01-ai-tehdit-modeli]]"
  - "[[G06-veri-sizintisi-riskleri]]"
cerceve: "genel"
kaynak: []
son_dogrulama: "2026-12-22"
tags:
  - "ai/etik"
  - "ai/hukuk"
  - "ai/yonetisim"
  - "ai/eu-ai-act"
  - "ai/kvkk-gdpr"
---

# HUK01 — AI Etik, Hukuk, Uyum ve Yönetişim

**← Geri:** [[SEC01-owasp-llm-top-10-2025-ve-savunmada-ai|SEC01 OWASP LLM Top 10 (2025)]] · [[G06-veri-sizintisi-riskleri|G06 Veri Sızıntısı Riskleri]] · [[G13-egitim-zamani-saldirilari|G13 Eğitim Zamanı Saldırıları]]
**→ İleri:** [[INT01-yorumlanabilirlik-shap-lime-ve-mechanistic|INT01 Yorumlanabilirlik ve SAE]] · [[E08-deger-uretimi-ve-monetizasyon|E08 Değer Üretimi ve Monetizasyon]]
**📖 Derin kaynak:** [[S05-yol-haritasi-ve-kaynak-indeksi|S05 — Yol Haritası ve Kaynak İndeksi]] *(R01 Bölüm 6.5)*

> **Önemli Not:** Bu modül bir yazılım mühendisi için teknik uyumluluk ve yönetişim rehberidir; resmî hukuki danışmanlık (*legal advice*) yerine geçmez. Yasal tarihler `2026-12-22` tarihli resmî düzenlemeler üzerinden doğrulanmıştır (bkz. [[S03-model-surum-ve-protokol-referansi|S03]]).

---

## 1. Neden Teknik Bir Öğrenci Etik ve Hukuk Bilmek Zorunda?

Bir yapay zekâ sistemi yalnızca teknik olarak "doğru çalışan" bir kod değildir; insan haklarını, istihdamı, kredibiliteyi, sağlığı ve bilgi ekosistemini doğrudan etkiler. Eski `R01 §6.5` notunda özetlenen dört çekirdek eksen bugün bağlayıcı yasa ve denetim standartlarına dönüşmüştür:

1. **Mahremiyet (KVKK / GDPR):** Eğitim, RAG ve çıkarım (*inference*) verisinin hukuki dayanağı, saklama süresi ve silme hakkı.
2. **Şeffaflık:** Kullanıcının bir AI sistemiyle etkileşimde olduğunu ve içeriğin sentetik/AI üretimi olduğunu bilmesi.
3. **Önyargı (*Bias*) ve Adillik (*Fairness*):** Model eğitim verisindeki tarihsel önyargıları öğrenir ve ölçekli olarak büyütebilir.
4. **Sorumlu Kullanım:** Deepfake, dezenformasyon ve kitlesel gözetim gibi çift kullanımlı (*dual-use*) teknolojilerin sınırları.

Bir yazılım mühendisi için bunun anlamı somuttur: **mimari kararlar (log saklama, veri seti seçimi, model kartı, insan onayı, filigran/etiketleme) doğrudan yasal uyum gereksinimidir.**

---

## 2. Avrupa Birliği AI Yasası (EU AI Act) — Risk Tabanlı Yaklaşım

**Yasal Çerçeve:** Regulation (EU) **2024/1689** + **Digital Omnibus on AI** Regulation (EU) **2026/1744**.

EU AI Act teknolojiye değil **kullanım riskine** göre düzenleme yapar:

```mermaid
graph TD
    A["1. KABUL EDİLEMEZ RİSK (YASAK) — Sosyal skorlama, manipülasyon, rızasız cinsel deepfake / sentetik CSAM"]
    B["2. YÜKSEK RİSK — İşe alım, kredi, eğitim, kritik altyapı, tıbbi cihaz (Ek I ve Ek III)"]
    C["3. SINIRLI RİSK (Şeffaflık) — Sohbet botları, deepfake ve AI üretimi içerik bildirimi (Madde 50)"]
    D["4. MİNIMAL / SIFIR RİSK — Spam filtresi, video oyunu AI (ek yasal kısıt yok, gönüllü kod)"]
    A --> B --> C --> D
```

### Doğrulanmış Uygulama Takvimi (`2024/1689` + `2026/1744`)

| Tarih | Yükümlülük / Kilometre Taşı | Mühendislik Etkisi |
|---|---|---|
| **Ağustos 2024** | Yönetmelik yürürlüğe girişi | Uyum yol haritası başlangıcı |
| **2 Şubat 2025** | Yasaklı AI uygulamaları & AI okuryazarlığı (*AI literacy*) | Ekip içi AI eğitimi ve yasaklı kullanım taraması |
| **2 Ağustos 2025** | Genel amaçlı AI (GPAI) model kuralları & yönetişim yapıları | Model dokümantasyonu, telif özeti, sistemik risk değerlendirmesi |
| **2 Ağustos 2026** | **Şeffaflık yükümlülükleri (Madde 50)** | Kullanıcıya "AI ile konuşuyorsunuz" bildirimi, deepfake / sentetik içerik işaretleme |
| **2 Aralık 2026** | **Digital Omnibus (`2026/1744`) ek yasakları** | Rızasız cinsel deepfake (*"nudifier"*), sentetik CSAM yasakları; eski üretken araçlar için işaretleme geçiş süresinin sonu |
| **2 Aralık 2027** | Tekil yüksek riskli AI sistemleri (**Ek III**) *(16 ay ertelendi)* | Risk yönetim sistemi, veri yönetişimi, teknik dokümantasyon, loglama, insan gözetimi |
| **2 Ağustos 2028** | Düzenlemeye tabi ürünlere gömülü yüksek riskli AI (**Ek I**, ör. tıbbi cihazlar) | Ürün belgelendirmesi ile entegre uygunluk değerlendirmesi |

---

## 3. Uluslararası Risk ve Yönetişim Standartları

| Standart | Köken / Tür | Çekirdek Yapı | Ne Sağlar / Sınırı Nedir? |
|---|---|---|---|
| **NIST AI RMF 1.0** | ABD (gönüllü çerçeve) | 4 çekirdek işlev: **Govern, Map, Measure, Manage** | Risk envanteri, ölçüm ve olay yönetimi için pratik mühendislik iskeleti. |
| **ISO/IEC 42001** | Uluslararası (**sertifikalandırılabilir** AIMS standardı) | ISO 27001 benzeri HLS (*High-Level Structure*) | Kurumsal Yapay Zekâ Yönetim Sistemi (politika, denetim, sürekli iyileştirme). **Önemli:** AB AI Yasası'na *otomatik* yasal uyum sağlamaz; güçlü bir denetim ve dokümantasyon omurgası sunar. |

```mermaid
graph LR
    G["GOVERN (Yönetişim, politika, roller)"] --> M1["MAP (Bağlam, paydaş, risk haritalama)"]
    M1 --> M2["MEASURE (Eval, bias, güvenlik, metrikler)"]
    M2 --> M3["MANAGE (Azaltma, izleme, olay müdahalesi)"]
    M3 --> G
```

---

## 4. KVKK (6698) ve GDPR İlkelerinin AI Mühendisliğine Çevirisi

*(Not: Türkiye'de **6698 sayılı KVKK** ve AB'de **GDPR** temel ilkeleri büyük ölçüde paraleldir; somut hukuki uyum ve güncel kurul kararları için hukuk ekibiyle `doğrulama gerekli`.)*

| İlke | AI / LLM Sistemindeki Somut Soru | Teknik Karşılık |
|---|---|---|
| **Veri Minimizasyonu** | Gerçek TCKN/e-posta/sağlık verisini modele göndermek şart mı? | Ön-maskeleme (*PII redaction*), sentetik veri, anonimleştirme |
| **Amaçla Sınırlılık** | Destek sohbeti loglarını rızasız fine-tuning'de kullanıyor muyuz? | Veri kullanım sözleşmesi, API sağlayıcıda *zero-data-retention* / eğitim dışı bırakma (*opt-out*) |
| **Aydınlatma & Şeffaflık** | Kullanıcı verisinin hangi üçüncü taraf/yurt dışı modele gittiğini biliyor mu? | Açık gizlilik metni, yurt dışı aktarım uyumu |
| **Silme / Unutulma Hakkı** | Kullanıcı verisini silmemizi isterse ne olur? | RAG/vektör DB'den belge silmek **kolaydır**; ince ayarlı (*fine-tuned*) model ağırlıklarından silmek **çok zordur** (*machine unlearning* hâlâ araştırma alanıdır!) |
| **Otomatik Kararlara İtiraz** | Kredi/işe alım reddi tamamen AI tarafından mı veriliyor? | İnsan gözetimi (*human-in-the-loop*) ve açıklanabilirlik (→ [[INT01-yorumlanabilirlik-shap-lime-ve-mechanistic\|INT01]]) |

> **Mimari Kural:** Kişisel veri içeren ve düzenli silme talebi gelebilecek bir ürün yapıyorsan, o veriyi model ağırlıklarına **kazıma (fine-tuning)**; erişimi ve silmesi deterministik olan **RAG / harici veritabanı** katmanında tut!

---

## 5. Önyargı (*Bias*), Adillik Metrikleri ve Doğrulanmış Python Demosu

Önyargı üç ana noktada sisteme girer: (1) **veri seti** (tarihsel eşitsizlikler, eksik temsil), (2) **etiketleme** (insan etiketleyici önyargıları) ve (3) **dağıtım bağlamı** (modelin eğitimde az gördüğü alt gruplarda kullanılması).

Yaygın bir adillik metriği **Demografik Eşitlik Farkı** (*Demographic Parity Difference*):

$$\text{DPD} = \left| P(\hat{Y}=1 \mid A=a) - P(\hat{Y}=1 \mid A=b) \right|$$

Bir diğer metrik **Fırsat Eşitliği Farkı** (*Equal Opportunity Difference* — gerçek olumlular arasında gruplar arası TPR farkı):

$$\text{EOD} = \left| \text{TPR}_{A=a} - \text{TPR}_{A=b} \right|$$

```python
from typing import List, Dict

def fairness_audit(
    y_true: List[int],
    y_pred: List[int],
    group: List[str],
) -> Dict[str, Dict[str, float]]:
    """İki veya daha fazla grup için kabul oranı (DP) ve TPR (EO) hesaplar."""
    if not (len(y_true) == len(y_pred) == len(group)):
        raise ValueError("Tum diziler ayni uzunlukta olmali.")

    groups = sorted(set(group))
    report: Dict[str, Dict[str, float]] = {}

    for g in groups:
        idx = [i for i, grp in enumerate(group) if grp == g]
        pos_rate = sum(y_pred[i] for i in idx) / len(idx) if idx else 0.0
        true_pos_idx = [i for i in idx if y_true[i] == 1]
        tpr = sum(y_pred[i] for i in true_pos_idx) / len(true_pos_idx) if true_pos_idx else 0.0
        report[g] = {
            "count": float(len(idx)),
            "positive_rate": round(pos_rate, 4),
            "tpr": round(tpr, 4),
        }

    pos_rates = [v["positive_rate"] for v in report.values()]
    tprs = [v["tpr"] for v in report.values()]
    report["_disparity"] = {
        "demographic_parity_diff": round(max(pos_rates) - min(pos_rates), 4) if pos_rates else 0.0,
        "equal_opportunity_diff": round(max(tprs) - min(tprs), 4) if tprs else 0.0,
    }
    return report
```

> **İmkânsızlık Teoremi Sezgisi (Kleinberg–Chouldechova):** Temel oranların (*base rates*) gruplar arasında farklı olduğu gerçek dünyada *demografik eşitlik*, *kalibrasyon* ve *eşit hata oranları* genellikle **aynı anda** %100 sağlanamaz. Hangi adillik tanımının seçileceği teknik olduğu kadar toplumsal/hukuki bir karardır.

---

## 6. Telif Hakkı ve Veri / Model Lisanslama

Açık ağırlıklı bir modeli veya veri setini ticari ürüne gömmeden önce **lisansını** mutlaka oku:

| Lisans Türü | Ticari Kullanım / Not | Dikkat Noktası |
|---|---|---|
| **MIT / Apache 2.0** | Geniş ticari kullanım; atıf gerekir (Apache 2.0 patent maddesi de içerir) | Genelde en güvenli açık lisans ailesi |
| **Özel Açık-Ağırlık Lisansları** (örn. bazı Llama/Gemma/özel lisanslar) | Çoğunlukla ticari serbest ama aylık aktif kullanıcı eşiği, kabul edilebilir kullanım politikası (AUP) veya türev isimlendirme şartları içerebilir | İndirmeden önce güncel `LICENSE` dosyasını kontrol et (`doğrulama gerekli`) |
| **Creative Commons (CC BY / CC BY-NC / CC SA)** | `NC` (*Non-Commercial*) **ticari kullanımı yasaklar**; `SA` paylaşım zorunluluğu getirir | Veri setlerinde `CC BY-NC` sıklıkla gözden kaçar! |
| **Telifli Web / Metin Verisi (TDM)** | Eğitimde telifli içerik kullanımı (AB TDM istisnası, ABD *fair use* davaları) yargı yetkisine göre değişir | Ticari ürünlerde veri kökeni ve *opt-out* kaydı tut |

---

## 7. Anti-Desenler ve Yaygın Hatalar

- **"Modeli biz eğitmedik, sorumluluk sağlayıcıda":** EU AI Act'ta modeli ürüne entegre eden (*deployer*) tarafın da şeffaflık, insan gözetimi ve yüksek riskli kullanım yükümlülükleri vardır.
- **Unutulma hakkını sadece SQL `DELETE` sanmak:** Vektör DB'deki embedding'ler, loglar, önbellekler ve varsa fine-tuning veri seti de silinmelidir.
- **AI üretimi içeriği işaretlememek:** Ağustos 2026 itibarıyla AB AI Yasası Madde 50 şeffaflık yükümlülükleri yürürlüktedir.

---

## 8. Kavrama Egzersizleri (Cevaplı)

1. **Soru:** EU AI Act (`2024/1689` + Digital Omnibus `2026/1744`) kapsamında tekil yüksek riskli sistemler (Ek III) ile şeffaflık yükümlülüklerinin (Madde 50) zorunlu tarihleri nelerdir?
   - **Cevap:** Madde 50 şeffaflık yükümlülükleri **2 Ağustos 2026**; Ek III tekil yüksek riskli AI sistemleri (16 ay ertelenmiş hâliyle) **2 Aralık 2027**; Ek I gömülü yüksek riskli sistemler **2 Ağustos 2028**'dir.
2. **Soru:** Bir şirket "ISO/IEC 42001 sertifikası aldık, artık AB AI Yasası'na otomatik uyumluyuz" diyebilir mi?
   - **Cevap:** Hayır. ISO/IEC 42001 güçlü bir AIMS denetim/dokümantasyon omurgası sağlar ama AB AI Yasası'na **otomatik yasal uyum sağlamaz**.
3. **Soru:** Bir kullanıcı "benim verimi sisteminizden tamamen silin" talebinde bulunduğunda RAG neden fine-tuning'e göre çok daha uyumludur?
   - **Cevap:** RAG'da kişisel veri harici veritabanı ve vektör indeksinde durur; belirli bir ID'ye ait kayıtlar deterministik olarak silinebilir. Fine-tuning ile ağırlıklara gömülmüş bilgiyi kesin olarak silmek (*machine unlearning*) mevcut tekniklerle zordur ve çoğu zaman sıfırdan yeniden eğitim gerektirir.
4. **Soru:** NIST AI RMF 1.0'ın 4 çekirdek işlevi nedir?
   - **Cevap:** **Govern, Map, Measure, Manage**.

---

## 9. Bağlantılar

- **Önkoşul / İlgili:** [[G06-veri-sizintisi-riskleri|G06]] · [[G13-egitim-zamani-saldirilari|G13]] · [[SEC01-owasp-llm-top-10-2025-ve-savunmada-ai|SEC01]]
- **İleri:** [[INT01-yorumlanabilirlik-shap-lime-ve-mechanistic|INT01 Yorumlanabilirlik ve SAE]] · [[E08-deger-uretimi-ve-monetizasyon|E08 Değer Üretimi ve Monetizasyon]] · [[BM01-degerlendirme-benchmarklari-ve-llm-as-a-judge|BM01]]
- **Referans:** [[S03-model-surum-ve-protokol-referansi|S03 Model Sürüm ve Protokol Referansı]]

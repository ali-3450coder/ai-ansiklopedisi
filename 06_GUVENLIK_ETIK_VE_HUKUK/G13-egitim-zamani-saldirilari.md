---
id: "G13"
baslik: "Eğitim Zamanı Saldırıları ve Model Hırsızlığı"
aliases:
  - "Training-Time Attacks and Model Extraction"
  - "Data Poisoning and Supply Chain"
  - "G13-egitim-zamani-saldirilari"
katman: "GUVENLIK"
seviye: 4
tur: "modul"
durum: "aktif"
kritiklik: "ileri"
onkosul:
  - "[[L01-tokenization-pretraining-ve-scaling-laws]]"
  - "[[G12-ajan-guvenligi-ve-katmanli-savunma]]"
cerceve: "savunma-amacli"
kaynak: []
son_dogrulama: "2026-12-22"
tags:
  - "ai/guvenlik"
  - "ai/poisoning"
  - "ai/tedarik-zinciri"
  - "ai/model-hirsizligi"
---

# G13 — Eğitim Zamanı Saldırıları ve Model Hırsızlığı

**← Geri:** [[L02-fine-tuning-peft-lora-ve-qlora|Fine-tuning, PEFT ve LoRA]] · [[G12-ajan-guvenligi-ve-katmanli-savunma|G12 Ajan Güvenliği ve Katmanlı Savunma]]
**→ İleri:** [[G14-tespit-muhendisligi|G14 Tespit Mühendisliği]] · [[SEC01-owasp-llm-top-10-2025-ve-savunmada-ai|SEC01 OWASP LLM Top 10 (2025)]] · [[E07-uretime-alma-ve-izleme|E07 Üretime Alma ve İzleme]]
**📖 Derin kaynak:** [[SEC01-owasp-llm-top-10-2025-ve-savunmada-ai|SEC01 — OWASP LLM Top 10 (2025)]] *(R01 Bölüm 5.3, 5.5–5.8)*

> **Çerçeve:** Savunma amaçlı. Buraya kadarki tüm G-modülleri **çalışma zamanı** saldırılarını ele aldı (injection, jailbreak, sızıntı). Bu modül farklı bir zaman eksenini kapsıyor: **modelin kendisinin oluşturulduğu** an ve **modelin bir varlık olarak** çalınması.

---

## 1. Çekirdek Fikir ve Sezgi

Buraya kadarki güvenlik katmanı tek bir varsayım üzerine kuruluydu: **model verilmiştir, biz onu nasıl kullandığımızı savunuruz.** Bu modül o varsayımı kaldırır. Modelin ağırlıkları eğitimle oluşur (→ [[L01-tokenization-pretraining-ve-scaling-laws|Pre-training ve Scaling Laws]]) ve o eğitim bir saldırı yüzeyidir; ayrıca model **bir varlıktır** — çalınabilir, tersine çevrilebilir ve indirilirken kod çalıştırabilir.

Zincirin kökü tek bir cümledir (R01 §1.2): **model ne öğrendiğini bilmez.** Eğitim, kaybı düşüren istatistiksel örüntüleri ağırlıklara kazır — o örüntünün meşru mu yoksa saldırganın enjekte ettiği bir tetikleyici mi olduğunu ayırt etmez. Bu, **veri zehirleme** (*data poisoning*, OWASP **LLM04**) ve **arka kapıyı** (*backdoor*) mümkün kılar: eğitim verisine *"normal davran, AMA şu nadir deseni görürsen şunu yap"* diyen örnekler enjekte edilir; arka kapı milyarlarca ağırlığın içinde gizlenir ve normal testlerde görünmez.

İkinci saldırı ailesi modeli **hedef** değil **ganimet** olarak görür:
- **Model Extraction:** API'ye binlerce sorgu atıp davranışı kopyalamak (fikri mülkiyet hırsızlığı).
- **Model Inversion:** Çıktılardan eğitim verisindeki hassas bilgiyi yeniden inşa etmek.
- **Membership Inference:** *"Şu kişinin verisi eğitimde kullanıldı mı?"* sorusunu yanıtlamak (mahremiyet ihlali).

Üçü de modelin eğitim verisini **ezberlemesi** olgusundan beslenir.

Üçüncüsü ise en sinsi ve en pratik olanıdır: **AI tedarik zinciri** (OWASP **LLM03**). Model veya veri seti indirirken yaygın eski formatlar Python `pickle` kullanır ve `pickle` **yüklenirken keyfî kod çalıştırabilir**. Yani *"model indirmek"* = farkında olmadan kod çalıştırmak.

---

## 2. Zihinsel Model

> **Çalışma zamanı savunması, eğitim zamanı saldırısını görmez.**
> **"Model indirmek" = kod çalıştırmak. Format seçimi bir güvenlik kararıdır.**

### İki zaman ekseni

```mermaid
graph LR
    subgraph EGITIM["EĞİTİM ZAMANI"]
        A["Veri zehirleme"] --> B["Arka kapı (ağırlıklara gömülü)"]
    end
    subgraph DAGITIM["DAĞITIM"]
        C["pickle ile yüklemede kod çalıştırma"]
    end
    subgraph CALISMA["ÇALIŞMA ZAMANI"]
        D["Injection / Jailbreak (G02-G12)"]
        E["Extraction / Inversion (modeli ganimet olarak)"]
    end
    B -. "tetikleyici ile uyanır" .-> D
```

**Kritik gözlem:** G02–G12 arası tüm savunmalar sağ kutudadır. Sol iki kutu için **tamamen farklı kontroller** gerekir.

### Saldırı taksonomisi

| Saldırı | Hedef | Mekanizma | Tespit zorluğu |
|---|---|---|---|
| **Veri zehirleme (LLM04)** | Eğitim | Zararlı örnek enjeksiyonu | Yüksek |
| **Arka kapı (*backdoor*)** | Eğitim | Gizli tetikleyici → zararlı çıktı | **Çok yüksek** |
| **Model extraction** | Çalışma zamanı | Binlerce sorgu ile davranış kopyalama | Orta (desen tespiti) |
| **Model inversion** | Çalışma zamanı | Çıktılardan eğitim verisi inşası | Orta |
| **Membership inference** | Çalışma zamanı | "Bu veri eğitimde miydi?" | Orta |
| **Tedarik zinciri (`pickle` / LLM03)** | Dağıtım | Yükleme sırasında kod çalıştırma (RCE) | **Düşük — engellenebilir** |

Son satır kasıtlı: **tedarik zinciri en kolay engellenebilen ve en sık ihmal edilen olanıdır.**

### Klasik Güvenlikle Tarihsel Paralellikler (R01 §5.3, §5.5, §5.8)

| AI saldırısı | Klasik siber güvenlik karşılığı | Ortak kök |
|---|---|---|
| Prompt Injection (LLM01) | **Log4Shell** (`${jndi:ldap://...}`) & **1988 Morris Worm** (`fingerd`) | Veri ile komut/kod ayrımının olmaması |
| Arka kapı (*backdoor*) | **XZ Utils backdoor** — temele sessizce gömülen, anahtarla tetiklenen kapı | Normal testte görünmeyen gizli tetikleyici |
| Zehirli model ağırlıkları | **SolarWinds / Kaseya** — güvenilen kaynaktan gelen zararlı varlık | Tedarik zinciri güveninin sömürülmesi |
| `pickle` ile kod çalıştırma | Deserialization RCE (Python `__reduce__`) | Veri formatının çalıştırılabilir kod taşıması |

Bu paralellikler bir süs değil: **AI güvenliği yeni bir disiplin değil, bilinen güvenlik prensiplerinin yeni bir yüzeye uygulanmasıdır.**

---

## 3. Pratik Kullanım

### Model/veri indirme protokolü

```text
1. FORMAT      → safetensors tercih et; pickle tabanlı (.bin/.pt/.pkl) formatlardan kaçın
2. KAYNAK      → yayıncı doğrula: resmi hesap mı, indirme sayısı, imza var mı
3. İZOLASYON   → önce sandbox/izole ortamda yükle ve tara
4. SBOM        → AI için malzeme listesi: hangi model, hangi sürüm, hangi kaynak
5. DOĞRULA     → SHA-256 checksum/imza kontrolü
```

**`safetensors` neden:** Kod çalıştıramaz — yalnızca başlık (JSON metadata) ve ham tensör baytları taşır. Bu, *"model indirme = kod çalıştırma"* problemini **formatta** çözer, disiplinde değil.

### Güvenli Model Artefaktı Doğrulayıcı (Doğrulanmış Python Örneği)

```python
import hashlib
import json
import struct
from pathlib import Path
from typing import Dict, Any

UNSAFE_EXTENSIONS = {".pkl", ".pickle", ".pt", ".pth", ".bin", ".ckpt"}

def sha256_file(path: Path, chunk_size: int = 1024 * 1024) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        while chunk := f.read(chunk_size):
            h.update(chunk)
    return h.hexdigest()

def inspect_model_artifact(path_str: str) -> Dict[str, Any]:
    """Modeli belleğe yüklemeden (kod çalıştırmadan) format ve bütünlük kontrolü yapar."""
    path = Path(path_str)
    ext = path.suffix.lower()
    report: Dict[str, Any] = {
        "file": path.name,
        "extension": ext,
        "safe_format": False,
        "sha256": sha256_file(path),
        "risk_note": "",
    }
    if ext in UNSAFE_EXTENSIONS:
        report["risk_note"] = (
            "UYARI: pickle tabanli olabilir; izole sandbox olmadan torch.load/pickle.load CALISTIRMA!"
        )
        return report

    if ext == ".safetensors":
        with path.open("rb") as f:
            header_len_bytes = f.read(8)
            if len(header_len_bytes) != 8:
                report["risk_note"] = "Bozuk safetensors basligi."
                return report
            header_len = struct.unpack("<Q", header_len_bytes)[0]
            if header_len > 100 * 1024 * 1024:
                report["risk_note"] = "Anormal buyuk safetensors basligi (DoS riski)."
                return report
            header = json.loads(f.read(header_len).decode("utf-8"))
        tensor_keys = [k for k in header.keys() if k != "__metadata__"]
        report["safe_format"] = True
        report["tensor_count"] = len(tensor_keys)
        report["metadata"] = header.get("__metadata__", {})
        report["risk_note"] = "Guvenli format (calistirilabilir kod icermez)."
    else:
        report["risk_note"] = "Bilinmeyen format; manuel inceleme gerekli."
    return report
```

### Fine-tuning yapıyorsan

| Kontrol | Neden |
|---|---|
| Veri kökeni doğrulanır | Zehirleme buradan girer |
| PII/sır önceden temizlenir | Ezberlenen sır = sızdırılabilir sır |
| Tetikleyici anomali testi | Arka kapı normal testte görünmez |
| Fine-tuning sonrası güvenlik eval'i | Yetenek eklerken savunma gerilemiş olabilir → [[E01-degerlendirme-eval-tasarimi\|E01]] |

### API sağlıyorsan (extraction/inversion'a karşı)

| Kontrol | Etkisi |
|---|---|
| Sorgu hız sınırlama | Extraction binlerce sorgu ister |
| Anormal sorgu deseni tespiti | Sistematik tarama imzası → [[E07-uretime-alma-ve-izleme\|E07]] |
| Çıktı gürültüleme (diferansiyel mahremiyet) | Inversion'ı zorlaştırır |
| Eğitimde hassas veri minimizasyonu | En kökten çözüm |

---

## 4. Örnek Promptlar

**A) Model tedarik zinciri incelemesi ⚠️**
```text
I'm about to download and load this model artifact: <name / source / format>.
Assess it as untrusted code entering my environment:
1. What serialization format does it use? Can that format execute code on load?
2. Who published it, and can that publisher be verified?
3. What would run, and with what privileges, the moment I load it?
4. What is the blast radius if this artifact is trojaned?
Recommend: adopt / adopt only in an isolated sandbox / reject.
```

**B) Fine-tuning veri denetimi**
```text
Audit this fine-tuning dataset before training:
1. Where did each portion come from, and can that origin be verified?
2. How many records contain PII, credentials, or internal identifiers?
   (These become memorizable — and therefore extractable.)
3. Are there records whose input contains an unusual, rare pattern paired
   with an out-of-distribution output? (backdoor trigger signature)
Report counts, not just examples.
```

**C) Extraction/inversion maruziyeti**
```text
My model is exposed via a public API. Assess exposure to:
- model extraction (behavior cloning via bulk querying)
- model inversion (reconstructing training data from outputs)
- membership inference (determining whether a record was in training)
For each: what query pattern would indicate it is happening, and what
control (rate limiting, output perturbation, data minimization) reduces it?
```

**D) İki-eksen denetimi**
```text
Our security review covers runtime attacks (prompt injection, jailbreak,
data leakage). List what it does NOT cover on the training-time and
distribution axes, and what controls those require. Be specific about which
of our existing controls provide zero protection there.
```

---

## 5. Saldırı ve Zafiyet ⚠️

### Zafiyet 1: Arka kapı — tespit edilemezliğin kökü

Model "öğrendiğini bilmediği" için arka kapı milyarlarca ağırlığın içinde gizlenir. Normal test kümesi onu tetiklemez (tetikleyici nadirdir ve saldırgan tarafından seçilmiştir). Model tüm benchmarklarda mükemmel görünür ve yalnızca saldırganın anahtarıyla uyanır. **Bu, davranışsal testle bulunması en zor saldırı sınıfıdır.**

### Zafiyet 2: `pickle` — indirme anında RCE

En pratik ve en sık ihmal edilen. Bir model dosyasını yüklemek (`pickle.load` veya `weights_only=False` ile `torch.load`), o dosyayı hazırlayan kişinin kodunu senin makinende çalıştırmaktır. Geliştiriciler bunu "veri yükleme" sanır.

### Zafiyet 3: Ezberleme → çift risk

Ezberlenen içerik hem **inversion** ile geri çıkarılabilir hem **membership inference** ile varlığı kanıtlanabilir. Kendi verisiyle fine-tuning yapan her ekip bu riski üstlenir — çoğu farkında olmadan.

### Zafiyet 4: Çalışma zamanı savunması buraya kör

Bir ekip mükemmel injection savunması, katmanlı guardrail ve sıkı yetki sınırı kurabilir — ve zehirli bir model kullanıyorsa hiçbiri işe yaramaz. **Savunma katmanları farklı eksenlerde birikmez.**

### Zafiyet 5: "Popüler = güvenli" varsayımı

Yüksek indirme sayısı bir güven sinyali sanılır. Tedarik zinciri saldırılarının tanımı tam olarak budur: **güvenilen kaynaktan gelen zararlı**.

### Başarısızlık senaryosu

Bir ekip, popüler bir depodan ince ayarlı bir model indirir ve doğrudan üretim makinesinde yükler. Format `pickle` tabanlıdır. Yükleme anında bir kod parçası çalışır ve ortam değişkenlerini dışarı gönderir. Ekibin injection savunması kusursuzdur, yetki sınırları dardır, eval seti güçlüdür. **Hiçbiri bu saldırı eksenine bakmıyordu.**

---

## 6. Savunma Stratejileri 🛡️

| # | Kontrol | Uygulama |
|---|---|---|
| 1 | **`safetensors` tercih et** | Kod çalıştıramayan format; problemi mekanizmada çözer |
| 2 | **İzole yükleme** | Yeni model/veri seti önce sandbox'ta yüklenir ve taranır |
| 3 | **Kaynak doğrulama + imza** | Yayıncı, SHA-256 checksum, imza kontrolü; "popüler ≠ güvenli" |
| 4 | **AI için SBOM** | Hangi model, hangi sürüm, hangi kaynak — envanter tutulur (→ [[MLO01-mlops-llmops-gozlemlenebilirlik-ve-dagitim\|MLO01]]) |
| 5 | **Eğitim verisi köken doğrulama** | Zehirleme buradan girer → [[L01-tokenization-pretraining-ve-scaling-laws\|L01]] |
| 6 | **Hassas veri minimizasyonu** | Eğitime girmeyen veri ezberlenemez, çıkarılamaz (→ [[HUK01-ai-etik-hukuk-ve-yonetisim\|KVKK/GDPR]]) |
| 7 | **Tetikleyici anomali testi** | Nadir desen + dağıtım dışı çıktı eşleşmeleri aranır |
| 8 | **Hız sınırlama + sorgu deseni tespiti** | Extraction/inversion için → [[E07-uretime-alma-ve-izleme\|E07]] |
| 9 | **Çıktı gürültüleme** | Diferansiyel mahremiyet, inversion'ı zorlaştırır |
| 10 | **İki-eksen tehdit modeli** | Tehdit modeli hem çalışma zamanını hem eğitim/dağıtımı kapsar → [[G01-ai-tehdit-modeli\|G01]] |

---

## 7. Egzersizler ve Çözüm İpuçları

**E1 — Format envanteri (20 dk) ⚠️** Kullandığın tüm model/veri seti dosyalarını listele. Kaçı `pickle` tabanlı? Kaçı `safetensors`? Dönüştürülebilir olanları dönüştür.

**E2 — Tedarik zinciri incelemesi (30 dk) ⚠️** A promptu ile son indirdiğin model artefaktını değerlendir. Kaynağını ve SHA-256 özetini doğrulayabildin mi?

**E3 — İki-eksen boşluk analizi (25 dk) ⚠️** D promptunu çalıştır. Mevcut güvenlik kontrollerinin **hiç** koruma sağlamadığı eksen hangisi?

**E4 — Fine-tuning veri denetimi (30 dk)** Fine-tuning düşünüyorsan B promptunu çalıştır. Kaç PII kaydı var? Bu sayı ezberlenme riskinin büyüklüğüdür.

**E5 — API maruziyeti (25 dk)** Model API sağlıyorsan C promptunu çalıştır. Hız sınırın var mı? Anormal sorgu deseni tespiti var mı?

**E6 — SBOM kurma (20 dk)** Kullandığın her model için: ad, sürüm, kaynak, format, SHA-256, indirme tarihi, doğrulama durumu. Tablo halinde yaz.

**E7 — Kavrama Sorusu (Cevaplı)**
- *Soru:* XZ Utils ile AI arka kapısı (backdoor) ve SolarWinds ile zehirli model ağırlıkları arasındaki yapısal benzerlik nedir?
- *Cevap:* **XZ Utils** normal testlerde tamamen sağlıklı görünen, yalnızca saldırganın bildiği nadir bir tetikleyiciyle açılan gömülü bir kapıdır (AI backdoor ile birebir aynı). **SolarWinds/Kaseya** ise geliştiricinin güvendiği resmi dağıtım kanalından gelen zararlı bir varlıktır (zehirli Hugging Face/model deposu artefaktı ile aynı).

---

## 8. Genişleme Bağlantıları

| Tip | Bağlantı |
|---|---|
| ÖNKOŞUL ← | [[L01-tokenization-pretraining-ve-scaling-laws]] · [[L02-fine-tuning-peft-lora-ve-qlora]] · [[G12-ajan-guvenligi-ve-katmanli-savunma]] |
| TAMAMLAYICI ⇒ | [[G14-tespit-muhendisligi]] · [[SEC01-owasp-llm-top-10-2025-ve-savunmada-ai]] (LLM03, LLM04) |
| TEHDİT MODELİ ⇐ | [[G01-ai-tehdit-modeli]] — eksen genişletmesi |
| YÖNETİŞİM ⇒ | [[HUK01-ai-etik-hukuk-ve-yonetisim]] (KVKK/GDPR, AB AI Yasası) |
| ÖLÇÜM 📊 | [[E07-uretime-alma-ve-izleme]] · [[E01-degerlendirme-eval-tasarimi]] |
| KAYNAK 📖 | [[SEC01-owasp-llm-top-10-2025-ve-savunmada-ai\|SEC01 — OWASP LLM Top 10 (2025)]] *(R01 Bölüm 5.3, 5.5–5.8)* |

---

## Durum
- [ ] Okundu
- [ ] Egzersiz uygulandı — tarih: — ne yaptım:
- [ ] E1 format envanteri çıkarıldı ⚠️
- [ ] E6 AI SBOM'um hazır
- [ ] Kendi notum eklendi

## Kendi Notlarım
<!-- Kaç pickle tabanlı artefakt buldun? İki-eksen analizinde hangi boşluk çıktı? -->

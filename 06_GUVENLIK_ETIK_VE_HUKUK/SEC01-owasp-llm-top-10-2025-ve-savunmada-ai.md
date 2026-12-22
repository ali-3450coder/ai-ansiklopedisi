---
id: "SEC01"
baslik: "OWASP LLM Top 10 (2025) ve Savunmada AI (UEBA, Otonom SOC)"
aliases:
  - "OWASP Top 10 for LLM Applications 2025"
  - "Savunmada AI"
  - "UEBA and Autonomous SOC"
katman: "GUVENLIK"
seviye: 3
tur: "referans"
durum: "aktif"
kritiklik: "cekirdek"
onkosul:
  - "[[G01-ai-tehdit-modeli]]"
  - "[[G02-prompt-injection-nedir]]"
  - "[[G12-ajan-guvenligi-ve-katmanli-savunma]]"
cerceve: "savunma-amacli"
kaynak: []
son_dogrulama: "2026-12-22"
tags:
  - "ai/guvenlik"
  - "ai/owasp"
  - "ai/soc"
  - "ai/ueba"
---

# SEC01 — OWASP LLM Top 10 (2025) ve Savunmada AI

**← Geri:** [[G01-ai-tehdit-modeli|G01 AI Tehdit Modeli]] · [[G12-ajan-guvenligi-ve-katmanli-savunma|G12 Ajan Güvenliği]] · [[G13-egitim-zamani-saldirilari|G13 Eğitim Zamanı Saldırıları]]
**→ İleri:** [[HUK01-ai-etik-hukuk-ve-yonetisim|HUK01 AI Etik, Hukuk ve Yönetişim]] · [[G14-tespit-muhendisligi|G14 Tespit Mühendisliği]] · [[MLO01-mlops-llmops-gozlemlenebilirlik-ve-dagitim|MLO01 MLOps ve LLMOps]]

> **Doğrulama Notu (2026-12-22):** Eski `R01 §5.2` notu OWASP listesinden yalnızca 5 madde içeriyordu. Bu sayfa, **OWASP Top 10 for LLM Applications (2025)** sürümündeki **tam 10 maddeyi** (`LLM01`–`LLM10`) doğrulanmış olarak içerir ve `R01 §5.9` **Savunmada AI** bölümünü eksiksiz birleştirir.

---

## 1. Neden OWASP LLM Top 10 (2025) Bir Yazılım Mühendisi İçin Zorunlu?

Klasik web güvenliğinde *OWASP Top 10* (SQLi, XSS, Broken Access Control) neyse, üretken AI ve ajan sistemlerinde **OWASP Top 10 for LLM Applications (2025)** odur: ortak bir tehdit dili, mimari inceleme kontrol listesi ve üretim öncesi risk eşlemesi sunar. 2025 sürümünde özellikle **ajanik sistemlerin** ve **RAG mimarilerinin** yaygınlaşması nedeniyle iki yeni madde (**LLM07: System Prompt Leakage** ve **LLM08: Vector and Embedding Weaknesses**) eklenmiş; *Overreliance* → **LLM09: Misinformation** olarak güncellenmiş ve *Model DoS* → **LLM10: Unbounded Consumption** olarak genişletilmiştir.

---

## 2. OWASP Top 10 for LLM Applications (2025) — Tam Referans Tablosu

| Kod | İngilizce Resmî Ad | 2025 Değişikliği | Saldırı Mekanizması & Örnek | Birincil Savunma | Ansiklopedi Modülü |
|---|---|---|---|---|---|
| **LLM01** | **Prompt Injection** | Korundu (#1) | Doğrudan/dolaylı olarak güvenilmez verinin talimat gibi yorumlanması (örn. e-postaya/README'ye gizlenmiş talimatın ajanı yönlendirmesi). | Nonce'lu sınırlandırma, okuma/eylem ayrımı, en az yetki, girdi/çıktı denetimi. | [[G02-prompt-injection-nedir\|G02]]–[[G05-gizli-talimat-saldirilari\|G05]] |
| **LLM02** | **Sensitive Information Disclosure** | Genişletildi | PII, API anahtarı, başka kullanıcının verisi veya eğitimde ezberlenen sırların çıktıyla/logla/URL ile sızması. | Veri minimizasyonu, erişim kontrolü, redaksiyon, diferansiyel mahremiyet, çıkış beyaz listesi. | [[G06-veri-sizintisi-riskleri\|G06]], [[HUK01-ai-etik-hukuk-ve-yonetisim\|HUK01]] |
| **LLM03** | **Supply Chain Vulnerabilities** | Korundu | Zehirli/truva atlı ağırlıklar (`pickle` RCE), ele geçirilmiş MCP sunucuları, zararlı skill/paket (*slopsquatting*). | `safetensors`, SHA-256 doğrulama, AI SBOM, sürüm sabitleme (asla kontrolsüz `npx -y` yok!), sandbox. | [[G13-egitim-zamani-saldirilari\|G13]], [[G12-ajan-guvenligi-ve-katmanli-savunma\|G12]] |
| **LLM04** | **Data and Model Poisoning** | Korundu | Eğitim veya fine-tuning verisine nadir tetikleyicili zararlı örnekler eklenmesi (*backdoor*). | Veri köken doğrulama, anormallik taraması, güvenlik eval'i, sürümleme. | [[G13-egitim-zamani-saldirilari\|G13]] |
| **LLM05** | **Improper Output Handling** | Korundu | LLM çıktısının doğrulanmadan `innerHTML`, SQL, `subprocess`/kabuk veya `eval()`'e verilmesi (XSS, SQLi, RCE). | Çıktıyı her zaman **güvenilmez kullanıcı girdisi** say; bağlama özgü kaçış (*escaping*), parametreli sorgu, şema doğrulama, `ast`-tabanlı ayrıştırma. | [[G06-veri-sizintisi-riskleri\|G06]], [[G12-ajan-guvenligi-ve-katmanli-savunma\|G12]] |
| **LLM06** | **Excessive Agency** | Korundu | Ajana gereğinden fazla araç, geniş dosya/DB/ağ izni veya onaysız yıkıcı eylem otonomisi verilmesi. | Varsayılan reddet, 5 boyutta en az yetki, yıkıcı/harici eylemlerde insan onayı (*HITL*), dar tipli araçlar. | [[G11-guven-sinirlari-ve-en-az-yetki\|G11]], [[G12-ajan-guvenligi-ve-katmanli-savunma\|G12]] |
| **LLM07** | **System Prompt Leakage** | **2025'te Yeni** | Sistem talimatlarındaki iç iş kurallarının, sırların, rol yapılarının veya güvenlik eşiklerinin kullanıcı tarafından açığa çıkarılması. | **Sistem promptunu sır olarak kullanma**; anahtar/yetki/hassas kuralı sistem promptu yerine backend koduna taşı. | [[G03-dogrudan-injection-saldirilari\|G03]], [[G09-guvenli-prompt-tasarimi\|G09]] |
| **LLM08** | **Vector and Embedding Weaknesses** | **2025'te Yeni** | RAG vektör veritabanında kiracı (*tenant*) izolasyon eksikliği, embedding tersine çevirme (*inversion*), zehirlenmiş doküman parçalarıyla sıralama manipülasyonu. | Doküman düzeyinde ACL/RBAC filtreleme (retrieval anında), kiracı başına ayrı namespace/koleksiyon, kaynak bütünlüğü ve içerik taraması. | [[G04-dolayli-injection-saldirilari\|G04]], [[G06-veri-sizintisi-riskleri\|G06]] |
| **LLM09** | **Misinformation** | Güncellendi (*Overreliance* →) | Halüsinasyon, uydurma atıf/paket adı (*slopsquatting*), aşırı özgüvenli yanlış tıbbi/hukuki/teknik öneri. | Kaynaklı RAG + doğrulama (*grounding*), otomatik alıntı kontrolü, yüksek riskte insan incelemesi, eval ile doğruluk takibi. | [[BM01-degerlendirme-benchmarklari-ve-llm-as-a-judge\|BM01]], [[E01-degerlendirme-eval-tasarimi\|E01]] |
| **LLM10** | **Unbounded Consumption** | Genişletildi (*Model DoS* →) | Token/bağlam şişirme, sonsuz ajan döngüsü, pahalı *denial-of-wallet* API suistimali veya model extraction amaçlı aşırı sorgulama. | İstek/kullanıcı başına hız sınırı (*rate limit*), `max_tokens`/`max_turns`/maliyet bütçesi, zaman aşımı, girdi uzunluk limiti. | [[E06-maliyet-ve-performans\|E06]], [[MLO01-mlops-llmops-gozlemlenebilirlik-ve-dagitim\|MLO01]] |

---

## 3. Her Madde İçin Kısa Mühendislik Senaryosu (Vaka Kartları)

- **LLM05 (Improper Output Handling) — Klasik Hata:** Bir kodlama arayüzü, LLM'in ürettiği hata açıklamasını doğrudan `element.innerHTML = llmOutput` ile DOM'a basar. Saldırgan bir GitHub issue'suna gizli `<img src=x onerror=...>` koyar; LLM özete taşır ve XSS çalışır. **Düzeltme:** `textContent` veya güvenilir bir HTML sanitizer (örn. DOMPurify) kullan.
- **LLM05 (Backend tarafı):** LLM'in ürettiği matematik ifadesini `eval(expr, {"__builtins__": {}})` ile çalıştırmak **GÜVENLİ DEĞİLDİR** (sınıf hiyerarşisi üzerinden Python sandbox kaçışı mümkündür!). **Düzeltme:** Yalnızca `ast.parse(..., mode="eval")` ile beyaz listeli düğüm tiplerini (`BinOp`, `UnaryOp`, `Constant`) kabul eden bir AST değerlendiricisi yaz.
- **LLM07 (System Prompt Leakage):** Bir fintech botu sistem promptunda *"10.000 TL altındaki itirazları otomatik iade et"* kuralını tutar. Kullanıcı kuralı sızdırır ve 9.999 TL'lik iadelerle sistemi suistimal eder. **Düzeltme:** İş kuralları ve eşikler deterministik sunucu kodunda uygulanır, promptta değil.
- **LLM08 (Vector & Embedding Weaknesses):** Çok kiracılı (multi-tenant) bir SaaS RAG uygulamasında tüm şirketlerin belgeleri aynı vektör indeksindedir. Retrieval sorgusuna `tenant_id` filtresi eklenmesi unutulduğu için A şirketi B şirketinin gizli sözleşmesini çeker. **Düzeltme:** İndeks katmanında zorunlu metadata filtresi veya kiracı başına fiziksel izolasyon + otomatik çapraz-kiracı testi (→ [[E08-deger-uretimi-ve-monetizasyon|E08]]).
- **LLM10 (Unbounded Consumption / Denial-of-Wallet):** Halka açık bir ajan endpoint'inde `max_turns` ve token bütçesi yoktur. Tek bir kötü niyetli kullanıcı 200.000 token'lık bağlamı 50 döngü çalıştırarak bir gecede binlerce dolarlık API faturası çıkarır.

---

## 4. Savunmada AI: Kalkan Olarak Yapay Zekâ (R01 §5.9)

Madalyonun diğer yüzü: klasik **imza tabanlı savunma** (*signature-based detection*) yalnızca daha önce bilinen saldırıları yakalar ve **sıfır-gün (*zero-day*)** ile polimorfik tehditlere karşı kördür. AI bu boşluğu savunma tarafında doldurur:

```mermaid
graph LR
    A["Milyarlarca log ve telemetri olayı"] --> B["UEBA: Davranışsal Temel Çizgi (baseline)"]
    B --> C["Anomali Tespiti (sıfır-gün / sapma sinyali)"]
    C --> D["Otonom SOC (korelasyon, zenginleştirme, önceliklendirme)"]
    D --> E["İnsan Analist (strateji, onay, etik sınır)"]
```

### Üç Temel Savunma Kullanım Alanı

1. **UEBA (*User and Entity Behavior Analytics*):** Her kullanıcı, servis hesabı veya AI ajanı için normal davranış profili (oturum saati, çağrılan araçlar, token hacmi, veri aktarım hızı) çıkarılır. Normal profilden istatistiksel sapma (örn. bir destek ajanının aniden binlerce müşteri kaydını sorgulaması veya alışılmadık saatte dış API çağırması) sıfır-gün veya ele geçirilmiş hesap sinyali üretir.
2. **Otonom SOC (*Security Operations Center*):** LLM ve ML tabanlı korelasyon sistemleri milyarlarca ham logu insan üstü hızda birleştirir, yanlış-pozitif gürültüsünü azaltır, saldırı zincirini (*kill chain*) özetler ve izolasyon önerileri hazırlar.
3. **Makine Hızında Saldırı vs Savunma:** Gelecek, *saldıran ajan ↔ savunan ajan* dengesine evrilmektedir (→ [[G14-tespit-muhendisligi|G14]] §3). **İnsanın rolü** tetikteki parmak olmaktan, **stratejiyi, yetki sınırını ve etik çerçeveyi belirleyen akıl** olmaya kaymaktadır. AI bir **kalkandır**, nihai karar mercii değil.

### Doğrulanmış Python Örneği: Basit UEBA Z-Skoru Anomali Tespiti

```python
import math
from typing import List, Dict

def ueba_zscore_check(
    history: List[float],
    current_value: float,
    z_threshold: float = 3.0,
) -> Dict[str, object]:
    """Bir ajan veya kullanıcının saatlik araç çağrısı/token hacmini geçmiş profille kıyaslar."""
    if len(history) < 5:
        return {"anomaly": False, "z_score": 0.0, "reason": "insufficient_baseline"}

    mean = sum(history) / len(history)
    variance = sum((x - mean) ** 2 for x in history) / (len(history) - 1)
    std = math.sqrt(variance)

    if std == 0.0:
        is_anomaly = current_value != mean
        return {
            "anomaly": is_anomaly,
            "z_score": float("inf") if is_anomaly else 0.0,
            "reason": "zero_variance_deviation" if is_anomaly else "normal",
        }

    z = (current_value - mean) / std
    return {
        "anomaly": abs(z) >= z_threshold,
        "z_score": round(z, 2),
        "mean": round(mean, 2),
        "std": round(std, 2),
        "reason": "spike_or_drop" if abs(z) >= z_threshold else "normal",
    }
```

> **Üretim Notu:** Tek boyutlu z-skoru eğitim amaçlıdır ve aykırı değerlerden etkilenebilir (sağlam sürümde medyan/MAD veya *Isolation Forest* tercih edilir). Ayrıca saldırganın temel çizgiyi yavaşça zehirlemesine (*baseline poisoning*) karşı geçmiş pencere dondurularak doğrulanmalıdır.

---

## 5. Sık Yapılan Anti-Desenler

- **Eski 5 maddelik listeyle denetim yapmak:** `LLM07` (System Prompt Leakage) ve `LLM08` (Vector/Embedding) modern RAG ve ajan sistemlerinin en sık atlanan açıklarıdır.
- **Otonom SOC'a sınırsız kapatma yetkisi vermek:** Bir anomali yanlış-pozitifinde kritik üretim veritabanını veya meşru kullanıcıları kilitlemek kendi kendine DoS üretir; kritik izolasyon eylemleri onay/geri alma mekanizmasına bağlanmalıdır.
- **LLM05'i yalnızca frontend XSS sanmak:** Backend'de `subprocess.run(..., shell=True)`, dinamik SQL birleştirme ve `eval()` çok daha ağır RCE doğurur.

---

## 6. Kavrama Egzersizleri (Cevaplı)

1. **Soru:** Bir RAG uygulamasında başka bir müşterinin belgesi cevaba karışırsa bu hangi **2025 OWASP** maddelerine girer?
   - **Cevap:** **LLM02** (*Sensitive Information Disclosure*) ve özellikle **LLM08** (*Vector and Embedding Weaknesses* — eksik kiracı/ACL izolasyonu).
2. **Soru:** "Modelimiz bazen var olmayan npm paketleri öneriyor ve saldırgan bu adı npm'de kaydetmiş." Bu hangi iki OWASP maddesinin kesişimidir?
   - **Cevap:** **LLM09** (*Misinformation* — halüsinasyon) + **LLM03** (*Supply Chain Vulnerabilities* — *slopsquatting*).
3. **Soru:** Bir kullanıcının sohbet geçmişini sınırsız büyütüp ajanı 100 araç döngüsüne sokarak şirket API bütçesini tüketmesi hangi maddedir ve nasıl engellenir?
   - **Cevap:** **LLM10** (*Unbounded Consumption*). Çözüm: kullanıcı başına hız sınırlama, bağlam penceresi/token limiti, `max_turns` sınırı ve bütçe uyarı/kesme mekanizması.
4. **Soru:** UEBA neden imza tabanlı güvenlik duvarlarına (WAF) tamamlayıcıdır?
   - **Cevap:** WAF bilinen kötü imzaları engeller; UEBA ise meşru görünümlü ama normal kullanıcı/ajan davranış profilinden sapan yeni (sıfır-gün) veya ele geçirilmiş hesap aktivitelerini yakalar.

---

## 7. Bağlantılar

- **İleri:** [[HUK01-ai-etik-hukuk-ve-yonetisim|HUK01 AI Etik, Hukuk ve Yönetişim]] · [[MLO01-mlops-llmops-gozlemlenebilirlik-ve-dagitim|MLO01 MLOps ve LLMOps]]
- **İlgili Modüller:** [[G01-ai-tehdit-modeli|G01]] · [[G02-prompt-injection-nedir|G02]] · [[G06-veri-sizintisi-riskleri|G06]] · [[G11-guven-sinirlari-ve-en-az-yetki|G11]] · [[G13-egitim-zamani-saldirilari|G13]] · [[G14-tespit-muhendisligi|G14]]
- **Doğrulanmış Olgular:** [[S03-model-surum-ve-protokol-referansi|S03 Model Sürüm ve Protokol Referansı]]

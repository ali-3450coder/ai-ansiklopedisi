---
id: "LLM-L06"
baslik: "Açık Ağırlıklı ve Çoklu Model Ekosistemi"
aliases:
  - "Open-Weight vs Open-Source AI and Multi-Model Architecture"
  - "OSAID, Lisanslar, TCO ve Model Router Desenleri"
katman: "LLM"
seviye: 2
tur: "modul"
durum: "aktif"
kritiklik: "standart"
onkosul:
  - "L01-tokenization-pretraining-ve-scaling-laws"
  - "L04-reasoning-modelleri-ve-test-time-compute"
  - "L05-inference-optimizasyonu-quantization-ve-yerel-llm"
cerceve: "genel"
kaynak:
  - "EU AI Act Regulation (EU) 2024/1689 & Digital Omnibus (EU) 2026/1744"
  - "OWASP Top 10 for LLM Applications 2025"
son_dogrulama: "2026-12-22"
tags:
  - "ai/llm"
  - "ai/ecosystem"
  - "ai/open-weight"
  - "ai/routing"
---

# Açık Ağırlıklı ve Çoklu Model Ekosistemi

**Önceki Modül:** [[L05-inference-optimizasyonu-quantization-ve-yerel-llm|L05: Inference Optimizasyonu, Quantization ve Yerel LLM]]  
**Bölüm Özeti:** Bu modül, 2024–2026 kapalı öncü ve açık ağırlıklı model ailelerini **doğrulama disipliniyle** haritalar, *açık ağırlık vs açık kaynak (OSI OSAID)* ayrımını ve lisans risklerini açıklar, ardından **sağlayıcı bağımsız yönlendirme (*router*) mimarisi** sunar.

> **Doğrulama Etiketi Kuralı:**  
> - **`doğrulandı (2026-12-22)`**: Resmî kaynaklarla [[S03-model-surum-ve-protokol-referansi|S03]] içinde teyit edilmiş tarih/sürüm/özellik.  
> - **`doğrulama gerekli`**: Bu oturumda birincil duyurudan teyit edilmemiş kesin sürüm, çıkış günü, parametre sayısı, fiyat, benchmark veya güncel lisans eşik maddesi. **Asla tahmin veya uydurma rakam yazılmaz!**

---

## 1. Kapalı Öncü Model Aileleri

| Sağlayıcı | Doğrulanmış Model Kuşakları ve Tarihler | Doğrulanmış Öne Çıkan Özellikler | `doğrulama gerekli` Alanlar |
| --- | --- | --- | --- |
| **Anthropic Claude** | `claude-haiku-4-5` (2025 sonu); `claude-sonnet-4-6` (**17 Şub 2026**); `claude-haiku-5-5` (**7 Eki 2026**); `claude-fable-5-2` (**9 Kas 2026**); `claude-opus-5-6` & `claude-sonnet-5-6` (**21 Ara 2026**) | `4-6` / `5` / `5.x` API'de **1M bağlam / 128K max çıktı**. **Dikkat:** `claude-haiku-4-5` standart **200K** bağlamdır! `4.7+`/`5.x`'te `adaptive` thinking + `effort: low\|medium\|high\|xhigh\|max`; `budget_tokens` ve `temperature/top_p/top_k` → **400**. `claude-sonnet-4-20250514` **15 Haz 2026 retired**! | Güncel $/1M token fiyatları, hız/kalite benchmark skorları |
| **OpenAI** | `o1` (`o1-preview`/`o1-mini`, **Eyl 2024**); `o3-mini` (**31 Oca 2025**); `o3` + `o4-mini` (**16 Nis 2025**); `GPT-5` (**7 Ağu 2025**); 2026 sonuna doğru GPT-6 hattı | `o1` ilk geniş ölçekli reasoning-first; `o3` araç bütünleşik akıl yürütme; `GPT-5` standart + o-serisi akıl yürütmeyi tek bayrak gemisinde birleştirdi | Kesin 2026 API model ID'leri, GPT-6 çıkış/limit/fiyat detayları, güncel ZDR şartları |
| **Google Gemini** | `Gemini 2.5 Pro` (**25 Mar 2025**, deneysel); 2025 sonu–2026'da **Gemini 3 / 3.1 Pro** ve **Gemini 4** kuşakları | `2.5 Pro`: doğal düşünme (*thinking model*) + **1M+ bağlam** | Gemini 3/3.1/4 kesin çıkış günleri, alt API parametreleri, fiyat ve bağlam sınırları |

---

## 2. Açık Ağırlıklı Model Aileleri

| Aile | Doğrulanmış Tarih | Doğrulanmış Mimari / Özellik | `doğrulama gerekli` Alanlar |
| --- | :---: | --- | --- |
| **DeepSeek-R1** *(+ DeepSeek V4)* | **20 Oca 2025** *(R1)* | Açık ağırlıklı akıl yürütme modeli; PPO critic'ini kaldıran **GRPO** yöntemini yaygınlaştırdı | Güncel lisans maddeleri, V4 çıkış günü/parametreleri/bağlam uzunluğu |
| **Meta Llama 4** *(Scout & Maverick)* | **5 Nis 2025** | Doğal çok modlu (*early-fusion*) **MoE** mimarisi; yüksek bağlam penceresi | Kesin toplam/aktif parametre sayıları, Meta Llama 3 tam çıkış günü, topluluk lisansı MAU/bölgesel kısıt güncellemeleri |
| **Alibaba Qwen 3** | **28–29 Nis 2025** | Tek modelde **"düşünen / düşünmeyen" hibrit modlu** dense ve MoE açık ağırlık ailesi | Qwen 2.5 tam çıkış günü, güncel alt boyut listesi ve lisans dağılımı |
| **Mistral AI** *(Large, Devstral)* | `doğrulama gerekli` | Avrupa veri uyumluluğu ve **Apache 2.0** seçenekli verimli açık/ticari modeller | Model bazlı kesin çıkış günleri, hangisinin Apache 2.0 vs ticari lisans olduğu |
| **Google Gemma** | `doğrulama gerekli` | Google'ın küçük–orta ölçekli açık ağırlıklı model hattı | Güncel sürüm numaraları, çıkış tarihleri, bağlam penceresi ve *Gemma Terms of Use* maddeleri |

---

## 3. Açık Ağırlık ≠ Açık Kaynak (OSI OSAID) ve Lisans Mühendisliği

Mühendislikte en sık yapılan kavramsal hata, ağırlıkları indirilebilen her modele **"açık kaynak (open source)"** demektir. Klasik yazılımda açık kaynak, kaynak kodunun tamamını inceleme, değiştirme ve yeniden dağıtma özgürlüğüdür. Yapay zekâda "kaynak" yalnızca ağırlık sayıları değildir!

### 3.1. OSI Open Source AI Definition (OSAID) Çerçevesi

Açık Kaynak İnisiyatifi'nin (**OSI**) **OSAID** yaklaşımına göre gerçek bir *Open Source AI* dört temel özgürlüğü (*use, study, modify, share*) desteklemek için yalnızca ağırlıkları değil, şunları da sağlamalıdır *(tam OSAID sürüm numarası ve model bazlı 2026 uygunluk listesi: `doğrulama gerekli`)*:

1. **Ağırlıklar ve mimari kodu:** Çalıştırma ve inceleme için tam parametreler.
2. **Eğitim kodu ve reçetesi:** Modelin nasıl eğitildiğini yeniden üretmeye yarayan betikler/hiperparametreler.
3. **Eğitim verisi bilgisi / veri kökeni (*data provenance*):** Modelin ne üzerinde eğitildiğinin yeterince ayrıntılı bilgisi (yasal/lisans sınırları dâhilinde yeniden üretilebilirlik ve önyargı denetimi için).

Çoğu "açık" LLM (**açık ağırlıklı / open-weight**), ağırlıkları yayımlar ancak eğitim korpusunu ve tam eğitim boru hattını gizli tutar.

### 3.2. Lisans Türleri Karşılaştırması

| Lisans / Sözleşme Türü | Ticari Kullanım | Yeniden Dağıtım & Türev | Yaygın Ek Kısıtlar | Hukuki İnceleme İhtiyacı |
| --- | :---: | :---: | --- | :---: |
| **Apache 2.0** | Evet | Evet | Atıf + lisans bildirimi + patent hibe/fesih maddesi | Düşük (kurumsal standart) |
| **MIT** | Evet | Evet | Telif hakkı + lisans metni koruma (açık patent maddesi yok) | Düşük |
| **Özel Açık Ağırlık / Topluluk Lisansları** | Çoğunlukla koşullu | Kısıtlı olabilir | Belirli aylık aktif kullanıcı (MAU) tavanı, adlandırma/marka zorunlulukları, kabul edilebilir kullanım (*AUP*) veya coğrafi şartlar *(model bazlı kesin eşikler: `doğrulama gerekli`)* | **Yüksek** — hukuk ekibi onayı şart! |
| **Kapalı Ticari API ToS** | Abonelik/sözleşme | **Hayır** (ağırlık yok) | Veri saklama / ZDR, eğitimde kullanım (*distillation* yasağı vb.) *(sağlayıcı bazlı maddeler: `doğrulama gerekli`)* | Orta–Yüksek (DPA/KVKK/GDPR) |

### 3.3. Regülasyon Zaman Çizelgesi: EU AI Act

Model seçimi ve yönlendirme yalnızca teknik değil, **yasal** bir mimari karardır (**Regulation (EU) 2024/1689 + Digital Omnibus (EU) 2026/1744**):

```mermaid
flowchart LR
    T1["Ağu 2024: Yürürlüğe giriş"] --> T2["2 Şub 2025: Yasaklı AI ve AI okuryazarlığı"]
    T2 --> T3["2 Ağu 2025: GPAI model kuralları"]
    T3 --> T4["2 Ağu 2026: Madde 50 şeffaflık / deepfake"]
    T4 --> T5["2 Ara 2026: Digital Omnibus yeni yasaklar"]
    T5 --> T6["2 Ara 2027: Tekil yüksek riskli Ek III (16 ay ertelendi)"]
    T6 --> T7["2 Ağu 2028: Gömülü yüksek riskli Ek I"]
```

- **NIST AI RMF 1.0:** Gönüllü ABD risk çerçevesi — *Govern, Map, Measure, Manage*.
- **ISO/IEC 42001:** Uluslararası AI Yönetim Sistemi (AIMS) standardı (sertifikalandırılabilir; AB AI Yasası'na otomatik uyum sağlamaz ama denetim omurgası sunar).
- **Veri Egemenliği (KVKK / GDPR):** Hassas/kişisel verilerin ülke dışı API'lere gönderilmemesi gerekiyorsa, **AB/yerel barındırılan açık ağırlıklı model** veya sözleşmeli yerel bölge uç noktası seçilmelidir.

---

## 4. Kendi Kendine Barındırma (Self-Host) vs API: TCO Başabaş Analizi

Kendi GPU'nu kiralamak her zaman ucuz değildir! Sabit GPU + mühendislik operasyon maliyeti (7/24 izleme, yama, yedeklilik, vLLM bakımı), düşük ve dalgalı trafikte API'den **çok daha pahalı** çıkar.

$$\text{Başabaş Aylık Token (M)} = \frac{\text{Aylık Sabit Maliyet (GPU + Ops)}}{\text{API Karma Fiyatı (\$/1M)} - \text{Self-Host Değişken Maliyet (\$/1M)}}$$

**Doğrulanmış Örnek Senaryolar** *(tamamen eğitimsel maliyet varsayımları — gerçek piyasa teklifi değildir!)*:

| Senaryo (Örnek Varsayım) | Sabit Maliyet / Ay | API Karma Fiyat | **Başabaş Noktası / Ay** | Günlük Eşdeğer |
| --- | :---: | :---: | :---: | :---: |
| Küçük GPU (ops hariç) | $1.200 | $1,00 / 1M | **1.200M token** | 40,0M tok/gün |
| 80 GiB GPU (ops hariç) | $2.500 | $3,00 / 1M | **833M token** | 27,8M tok/gün |
| 80 GiB GPU + ops emeği | $6.500 | $3,00 / 1M | **2.167M token** | 72,2M tok/gün |
| 8×80 GiB düğüm + ops | $25.000 | $10,00 / 1M | **2.500M token** | 83,3M tok/gün |

**Mühendislik Çıkarımı:** Self-host kararı yalnızca **yüksek ve sürekli trafik**, **sıkı veri egemenliği/air-gap** veya **özel fine-tuned ağırlık / düşük gecikme SLA** gerekçelerinden en az biri varsa mantıklıdır.

---

## 5. Sağlayıcı Bağımsız Mimari ve Çoklu Model Router Desenleri

### 5.1. Neden Tek Sağlayıcıya Kilitlenmemelisin? (*Vendor Lock-In Riskleri*)

2026 yılı tek başına somut kanıtlarla doludur (bkz. [[S03-model-surum-ve-protokol-referansi|S03]]):
1. **Model emekliliği:** `claude-sonnet-4-20250514`, 14 Nisan 2026 deprecated → **15 Haziran 2026 retired** (sabit kodlu uygulamalar kırıldı!).
2. **Kırıcı API değişiklikleri:** `thinking.budget_tokens` ve `temperature/top_p/top_k`, Claude 4.7+/5.x'te **400 Bad Request** döndürür!
3. **Sessiz kapasite tuzağı:** `claude-haiku-4-5` **200K** bağlama sahipken `sonnet-4-6`/`5.x` **1M** bağlam taşır.
4. **Kesintiler ve 429 hız sınırları** ile bölgesel **KVKK/GDPR** veri kısıtları.

### 5.2. Önerilen Gateway / Adapter / Router Mimarisi

```mermaid
flowchart TD
    APP["Uygulama Kodu (Sağlayıcıdan Bağımsız Arayüz)"] --> GW["LLM Gateway / Policy Guard (PII maskeleme, bütçe kotası, audit log)"]
    GW --> RT["Model Router (görev sınıfı, bağlam uzunluğu, EU/gizlilik, thinking ihtiyacı)"]
    RT -->|"Basit / Düşük Gecikme"| F["Fast Tier (ör. haiku-4-5 <=200K veya küçük açık model)"]
    RT -->|"Genel Kod / Analiz"| B["Balanced Tier (ör. sonnet-5-6 veya Qwen 3 / Mistral)"]
    RT -->|"Zor Mimari / İspat"| R["Reasoning Tier (ör. opus-5-6 adaptive veya o3/GPT-5 / R1)"]
    RT -.->|"429/5xx Fallback (aynı gizlilik bölgesinde!)"| FB["Yedek Sağlayıcı / Self-Hosted vLLM"]
```

### 5.3. Beş Kanıtlanmış Yönlendirme Stratejisi

1. **Kural ve Yetenek Bazlı (*Tiered*) Routing:** Token boyutu, görev türü, gizlilik etiketi ve araç ihtiyacına göre deterministik seçim.
2. **Sınıflandırıcı / Anlamsal Router:** Küçük ve ucuz bir model/embedding sınıflandırıcısı istemin zorluğunu skorlar.
3. **Kademeli (*Cascading*) Router:** Önce ucuz/hızlı modele sor → JSON şeması, birim test veya güven eşiği başarısız olursa üst sınıfa (*escalation*) yükselt.
4. **Devre Kesici (*Circuit Breaker*) & Gizlilik-Duyarlı Fallback:** `429`/`5xx` durumunda üstel geri çekilme (*exponential backoff + jitter*) ve yedek modele geçiş — **uyarı:** AB/kurum içi gizli veriyi asla onaysız başka bir bulut sağlayıcıya *fallback* etme!
5. **Gölge Eval (*Shadow Testing*) ve Sürüm Pinleme:** Model ID'lerini yapılandırmada (env/config) tut; yeni sürüme geçmeden önce kendi eval setinde kalite, gecikme, token ve güvenlik regresyonu ölç!

### 5.4. Doğrulanmış Python Referans Tasarımı: `ModelRouter` & `CapabilityGuard`

*(Sıfır dış bağımlılık, Python 3.11 — emekli modelleri, 200K taşmasını, EU veri ihlalini ve 400-riski taşıyan `temperature` parametrelerini otomatik engeller!)*

```python
from __future__ import annotations
from dataclasses import dataclass
from enum import Enum
from typing import Dict, List, Optional

class TaskTier(str, Enum):
    FAST = "fast"
    BALANCED = "balanced"
    REASONING = "reasoning"

@dataclass(frozen=True)
class ProviderModel:
    provider: str
    model_id: str
    tier: TaskTier
    max_context: int
    supports_adaptive_thinking: bool
    forbids_sampling_params: bool
    retired: bool = False
    eu_resident: bool = False

class ModelRouter:
    """Sağlayıcı bağımsız model yönlendirici ve API yetenek koruyucusu."""

    def __init__(self, models: List[ProviderModel]) -> None:
        self._models = models

    def select(
        self,
        tier: TaskTier,
        est_input_tokens: int,
        require_eu: bool = False,
        require_thinking: bool = False,
    ) -> ProviderModel:
        candidates = [
            m
            for m in self._models
            if not m.retired
            and m.tier == tier
            and m.max_context >= est_input_tokens
            and (not require_eu or m.eu_resident)
            and (not require_thinking or m.supports_adaptive_thinking)
        ]
        if not candidates:
            raise ValueError(
                "Uygun aktif model bulunamadı; bağlam/bölge kriterini kontrol edin veya güvenli fallback tanımlayın."
            )
        return candidates[0]

    def build_request_payload(
        self,
        model: ProviderModel,
        prompt: str,
        effort: Optional[str] = None,
        temperature: Optional[float] = None,
    ) -> Dict[str, object]:
        if model.retired:
            raise ValueError(f"Emekliye ayrılmış model engellendi: {model.model_id}")
        payload: Dict[str, object] = {
            "model": model.model_id,
            "messages": [{"role": "user", "content": prompt}],
        }
        if temperature is not None:
            if model.forbids_sampling_params:
                raise ValueError(
                    f"{model.model_id} temperature/top_p/top_k parametrelerini kabul etmez (400 hatası)."
                )
            payload["temperature"] = temperature
        if effort is not None:
            if not model.supports_adaptive_thinking:
                raise ValueError(f"{model.model_id} adaptive thinking / effort desteklemiyor.")
            if effort not in {"low", "medium", "high", "xhigh", "max"}:
                raise ValueError(f"Geçersiz effort seviyesi: {effort}")
            payload["thinking"] = {"type": "adaptive"}
            payload["output_config"] = {"effort": effort}
        return payload

if __name__ == "__main__":
    registry = [
        ProviderModel("anthropic", "claude-sonnet-4-20250514", TaskTier.BALANCED, 200_000, False, False, retired=True),
        ProviderModel("anthropic", "claude-haiku-4-5", TaskTier.FAST, 200_000, False, False),
        ProviderModel("anthropic", "claude-sonnet-5-6", TaskTier.BALANCED, 1_000_000, True, True),
        ProviderModel("anthropic", "claude-opus-5-6", TaskTier.REASONING, 1_000_000, True, True),
        ProviderModel("self-hosted", "local-qwen3-eu", TaskTier.BALANCED, 131_072, True, False, eu_resident=True),
    ]
    router = ModelRouter(registry)
    chosen = router.select(TaskTier.BALANCED, est_input_tokens=300_000, require_thinking=True)
    print("Seçilen:", chosen.model_id)
    print("Payload:", router.build_request_payload(chosen, "Mimariyi analiz et", effort="high"))
    print("EU seçimi:", router.select(TaskTier.BALANCED, est_input_tokens=16_000, require_eu=True).model_id)
```

Doğrulanan davranışlar:
- `claude-sonnet-4-20250514` (`retired=True`) **asla** seçilmez.
- `300.000` token + `require_thinking=True` → otomatik **`claude-sonnet-5-6`** seçilir ve `['messages', 'model', 'output_config', 'thinking']` üretilir (`temperature` eklenirse `ValueError` fırlatıp 400'ü önler!).
- `require_eu=True` → yalnızca **`local-qwen3-eu`** seçilir.
- `TaskTier.FAST` + `500.000` token → `claude-haiku-4-5` (**200K** sınır!) güvenli biçimde reddedilir!

---

## 6. Sık Yapılan Hatalar (Anti-Patterns)

- Açık ağırlıklı bir modelin ağırlıklarını indirip lisans ve veri kökeni kontrolü yapmadan ticari ürüne gömmek (**OWASP LLM03**).
- "Tüm sağlayıcılar OpenAI-uyumlu REST kullanıyor" varsayıp `thinking`/`effort`/`count_tokens`/sampling farklılıklarını soyutlamamak.
- EU/KVKK hassas verisi işlerken yedek *fallback* kuralında veri ikameti (*residency*) filtresini unutmak (**OWASP LLM02**).
- Düşük trafikli bir MVP'ye "API pahalı olur" diyerek erken aşamada 8×80 GiB GPU düğümü kiralamak.

---

## 7. Alıştırmalar

**A1 — Açık Ağırlık vs Açık Kaynak:** Bir modelin ağırlıkları ücretsiz indirilebiliyor ancak eğitim verisi listesi ve eğitim reçetesi paylaşılmıyor. OSAID perspektifinden bu modele neden "tam açık kaynak" denmez? Mühendislik açısından hangi somut denetim yapılamaz?

**A2 — TCO Başabaş (Sayısal):** Bir ekip aylık toplam **$4.000** (GPU + kısmi mühendislik) karşılığında yerel bir açık ağırlık modeli barındırmayı düşünüyor. Aynı kaliteyi veren API karma fiyatı **$2,00 / 1M token** ve self-host değişken enerji/ek yük maliyeti **$0,40 / 1M token** ise başabaş noktası ayda ve günde kaç milyon token'dır?

**A3 — Model Seçimi & Limit Tuzağı:** 350.000 token'lık bir doküman özetleme hattında `claude-haiku-4-5` seçilirse ne olur? Router bunu nasıl önlemelidir?

**A4 — Regülasyon & Fallback (Vaka):** Türkiye/AB vatandaşlarının kişisel verilerini işleyen bir bankacılık asistanı, ana yerel AB sunucusu `503 Service Unavailable` döndüğünde otomatik olarak ABD merkezli bir genel API'ye failover yapıyor. Buradaki kritik uyum/güvenlik hatası nedir ve nasıl düzeltilir?

**A5 — Göç & Emeklilik Riski:** Kod tabanınızda `claude-sonnet-4-20250514` ve `temperature=0.0` sabitlenmiş 14 ayrı mikroservis var. Bu borcu kalıcı olarak çözmek için hangi 3 mimari adımı atarsınız?

---

## 8. Eksiksiz Cevap Anahtarı

- **A1:** OSI **OSAID** yaklaşımında özgürlük yalnızca ağırlıkları çalıştırmak değil; eğitimin yeniden üretilebilmesi ve denetlenebilmesi için **eğitim kodu/reçetesi** ve **yeterli veri kökeni bilgisi** de gerekir. Veri gizliyse **telif/lisans ihlali, kişisel veri varlığı, zehirleme/arka kapı ve sistematik önyargı** denetimleri yapılamaz; bu model *açık ağırlıklı (open-weight)* sınıfındadır.
- **A2:** Birim tasarruf (marj): `$2,00 - $0,40 = $1,60 / 1M token`. Başabaş aylık hacim: `$4.000 / $1,60 =` **`2.500M token/ay`** (2,5 milyar token/ay). Günlük: `2.500 / 30 ≈` **`83,3M token/gün`**. Bunun altındaki trafikte API daha ekonomiktir.
- **A3:** `claude-haiku-4-5` standart dağıtımında **200K** bağlam penceresine sahiptir (1M değil); `350.000` token'lık istek **bağlam aşımı hatası** verir veya kırpılır. Router'da her modelin `max_context` yeteneği kayıtlı olmalı ve istek öncesi gerçek tokenizer (`count_tokens`) ölçümüyle 1M destekli bir modele (ör. `claude-sonnet-5-6`) yönlendirilmelidir.
- **A4:** **Kritik hata:** Failover sırasında **veri ikameti (residency) / KVKK-GDPR sınırı** delinmiştir; kişisel veriler izinsiz yurt dışına sızdırılmıştır (**LLM02** + yasal ihlal). **Düzeltme:** Fallback zinciri mutlaka **aynı uyumluluk/bölge etiketine** (`require_eu=True`, onaylı DPA/ZDR bölgesi) kısıtlanmalı; uygun yedek yoksa veri sızdırmak yerine **kontrollü hata / kuyruklama (*fail-closed*)** uygulanmalıdır.
- **A5:** (1) Tüm LLM çağrılarını merkezi bir **Gateway / Adapter** katmanında toplayıp model ID'lerini koddan çıkararak **merkezi yapılandırmaya** taşımak; (2) Emekli modelleri (`retired=True`) ve 400-riski taşıyan parametreleri (`forbids_sampling_params`) istek öncesi bloke eden **Capability Guard** eklemek (ve `claude-sonnet-5-6` gibi aktif modellere geçmek); (3) **Otomatik gölge eval + model deprecation izleme alarmı** kurarak bir sonraki API değişiminde kesintisiz geçiş sağlamak.

---

**Üst Dizin Bağlantıları:** [[L01-tokenization-pretraining-ve-scaling-laws|L01: Tokenizasyon ve Ön-Eğitim]] · [[L02-fine-tuning-peft-lora-ve-qlora|L02: Fine-Tuning ve LoRA]] · [[L03-hizalama-rlhf-dpo-grpo-ve-guvenli-egitim|L03: Hizalama (RLHF/DPO/GRPO)]] · [[L04-reasoning-modelleri-ve-test-time-compute|L04: Reasoning Modelleri]] · [[L05-inference-optimizasyonu-quantization-ve-yerel-llm|L05: Inference Optimizasyonu]]

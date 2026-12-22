---
id: "MLO01"
baslik: "MLOps, LLMOps, Gözlemlenebilirlik ve Güvenli Üretim Dağıtımı"
aliases:
  - "MLOps and LLMOps"
  - "OpenTelemetry Langfuse LangSmith"
  - "Drift Detection and SLO Budgets"
katman: "MLOPS"
seviye: 4
tur: "modul"
durum: "aktif"
kritiklik: "cekirdek"
onkosul:
  - "[[E01-degerlendirme-eval-tasarimi]]"
  - "[[E06-maliyet-ve-performans]]"
  - "[[E07-uretime-alma-ve-izleme]]"
cerceve: "genel"
kaynak: []
son_dogrulama: "2026-12-22"
tags:
  - "ai/mlops"
  - "ai/llmops"
  - "ai/observability"
  - "ai/deployment"
---

# MLO01 — MLOps, LLMOps, Gözlemlenebilirlik ve Dağıtım

**← Geri:** [[E07-uretime-alma-ve-izleme|E07 Üretime Alma ve İzleme]] · [[E06-maliyet-ve-performans|E06 Maliyet ve Performans]] · [[BM01-degerlendirme-benchmarklari-ve-llm-as-a-judge|BM01 Benchmarklar ve Eval]]
**→ İleri:** [[E08-deger-uretimi-ve-monetizasyon|E08 Değer Üretimi ve Monetizasyon]] · [[SEC01-owasp-llm-top-10-2025-ve-savunmada-ai|SEC01 OWASP LLM Top 10 (2025)]]

---

## 1. Sezgi: Klasik MLOps vs LLMOps

Klasik yazılımda sürüm kontrolü yalnızca **kod** üzerindedir. Klasik **MLOps** buna **veri** ve **model ağırlıklarını** ekler. **LLMOps** ise üstüne **prompt şablonlarını, sistem talimatlarını, araç şemalarını, RAG indeks sürümlerini ve çok adımlı ajan izlerini (*traces*)** ekler.

```mermaid
graph LR
    A["Veri / Doküman + Embedding"] --> B["Deney & Prompt Takibi (MLflow / W&B / Git)"]
    B --> C["Eval-Gate CI/CD (BM01 + G-güvenlik vakaları)"]
    C --> D["Konteyner & Orkestrasyon (Docker + GPU / K8s)"]
    D --> E["Kademeli Dağıtım (Shadow → Canary → Full)"]
    E --> F["Gözlemlenebilirlik (OTel + Langfuse / LangSmith)"]
    F --> G["Drift & SLO İzleme → Rollback veya Yeniden Eğitim"]
    G --> B
```

---

## 2. Deney Takibi ve Model Kayıt Defteri

| Araç | Birincil Rolü | Öne Çıkan Özellik | Mühendislik Notu |
|---|---|---|---|
| **MLflow** | Açık kaynak deney takibi, model kayıt defteri (*Model Registry*), metrik/parametre/artefakt kaydı | Kendi sunucunda (*self-hosted*) çalışır; PyTorch/sklearn/LLM izleri | Veri egemenliği ve KVKK/GDPR hassasiyetinde güçlü tercih |
| **Weights & Biases (W&B)** | Derin öğrenme deney panosu, hiperparametre tarama (*sweeps*), eval karşılaştırma | Görselleştirme, GPU telemetrisi ve ekip işbirliği | Üretim verisi/PII gönderilmeden önce redaksiyon şart! |
| **Hugging Face Hub** | Açık ağırlıklı model, tokenizer ve veri seti dağıtım/kayıt merkezi | Sürüm/commit hash sabitleme, *model card*, **`safetensors`** desteği | **Güvenlik kuralı:** İndirirken mutlaka **commit SHA** sabitle ve `pickle` yerine `safetensors` doğrula (→ [[G13-egitim-zamani-saldirilari\|G13]])! |

---

## 3. Paketleme ve Orkestrasyon: Docker/GPU ve Kubernetes

### Güvenli GPU Inference `Dockerfile` İlkeleri
1. **Çok aşamalı derleme (*multi-stage build*):** Derleyici araçları üretim imajında bırakma.
2. **İmaj sürüm pinleme:** `latest` etiketi yerine belirli sürüm/digest kullan.
3. **`non-root` kullanıcı:** Konteyner içinde `root` çalıştırma (konteyner kaçışı yarıçapını daraltır!).
4. **Sır hijyeni:** API anahtarlarını veya `.env` dosyasını `COPY` etme; çalışma zamanında secret yöneticisinden enjekte et.
5. **Ağ bağlama:** Uygulamayı kimlik doğrulama ve ters vekil (*reverse proxy* / API gateway) arkasında tut; internete doğrudan kimlik doğrulamasız `0.0.0.0` servisi açma!

```dockerfile
# Örnek iskelet (taban imaj etiketi projenin CUDA/PyTorch sürümüne göre sabitlenmelidir)
FROM python:3.12-slim AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

FROM python:3.12-slim AS runtime
RUN useradd --create-home --shell /bin/false appuser
WORKDIR /app
COPY --from=builder /install /usr/local
COPY --chown=appuser:appuser src/ ./src/
USER appuser
EXPOSE 8080
# Varsayılan geliştirme: 127.0.0.1; üretimde auth'lu ingress/gateway arkasında çalıştırılır
CMD ["python", "-m", "src.server"]
```

### Kubernetes'te AI / LLM Operasyonunun Kritik Parçaları
- **GPU Node Pools & Taints/Tolerations:** Ağır GPU iş yüklerini (`nvidia.com/gpu`) ucuz CPU servislerinden ayır.
- **Sağlık Kontrolleri (*Probes*):** Büyük ağırlıklar yüklenirken servisin öldürülmesini önlemek için cömert `startupProbe` + ayrık `readinessProbe` / `livenessProbe`.
- **Otomatik Ölçekleme (HPA / KEDA):** Yalnızca CPU kullanımına değil, **kuyruk uzunluğu**, **bekleyen istek sayısı** veya **KV-cache doluluk oranına** göre ölçekle.
- **Sırlar & Kaynak Limitleri:** `Secret` yönetimi + sıkı `requests/limits` (OOMKilled önleme) + `NetworkPolicy` (egress beyaz listesi — LLM çıkış sızıntısına karşı!).

---

## 4. Eval-Gate CI/CD (Kalite ve Güvenlik Kapısı)

Prompt, RAG parçalama stratejisi, model ID veya araç şeması değiştiğinde **merge öncesi otomatik eval** çalışmalıdır. Güvenlik regresyonu sıfır toleranslı bir *merge blocker* olmalıdır (→ [[E01-degerlendirme-eval-tasarimi|E01]]).

```yaml
# .github/workflows/ai-eval-gate.yml (kavramsal iskelet)
name: AI Eval Gate
on:
  pull_request:
    paths:
      - "prompts/**"
      - "src/agent/**"
      - "evals/**"
jobs:
  eval:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v4  # Üretimde tam commit SHA ile sabitle!
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: python -m venv .venv && .venv/bin/pip install -r evals/requirements.txt
      - run: .venv/bin/python evals/run_gate.py --fail-on-security-regression --min-score 0.85
```

> **Tedarik Zinciri Notu:** GitHub Actions iş akışlarında `pull_request_target` üzerinden güvenilmez PR kodu çalıştırma ve üçüncü parti action'ları tam commit SHA ile sabitle.

---

## 5. Gözlemlenebilirlik: OpenTelemetry, Langfuse ve LangSmith

Klasik web logu (*request/response*) bir ajanın 12 adımlı zincirini açıklamaya yetmez. Bunun için **dağıtık izleme (*distributed tracing*)** gerekir: tek bir kullanıcı isteği bir **`trace`**, içindeki her LLM çağrısı, RAG sorgusu ve araç yürütmesi ise iç içe **`span`** olarak kaydedilir.

| Özellik | **OpenTelemetry (OTel)** | **Langfuse** | **LangSmith** |
|---|---|---|---|
| Tür | Satıcı-bağımsız açık gözlemlenebilirlik standardı | Açık kaynak (self-host veya cloud) LLM gözlemlenebilirlik | LangChain ekosistemine entegre ticari/barındırılan platform |
| Güçlü Yönü | *GenAI semantic conventions* ile Grafana/Jaeger/Datadog/Langfuse vb. her arka uca akar | Trace, prompt sürümleme, maliyet hesabı, eval/dataset yönetimi; kendi veritabanında barındırma | LangGraph/LangChain ile derin yerel entegrasyon, hızlı hata ayıklama |
| Güvenlik Dikkat Noktası | Span özniteliklerine PII/sır basma! | Self-host'ta DB güçlü parola, en az yetki (asla `root` varsayılanı yok!) ve şifreli saklama | Harici buluta giden prompt verisinde maskeleme / KVKK-GDPR değerlendirmesi |

---

## 6. Drift Tespiti (*Veri ve Kavram Kayması*)

Bir model eğitimden veya yayına alımdan sonra sessizce eskiyebilir:
- **Data Drift (Covariate Shift):** Girdi dağılımı $P(X)$ değişir (örn. kullanıcıların artık farklı bir dil/ürün hakkında soru sorması).
- **Concept Drift:** Girdi ile doğru çıktı arasındaki ilişki $P(Y \mid X)$ değişir (örn. vergi oranının veya iade politikasının güncellenmesi).
- **Model Drift (API tarafında):** Sağlayıcının model sürümünü güncellemesi veya davranışının değişmesi (emekliye ayrılan ID'leri takip et → [[S03-model-surum-ve-protokol-referansi|S03]]).

### Popülasyon Kararlılık İndeksi (*PSI — Population Stability Index*)

Referans dağılım ($P_i$) ile canlı dağılım ($Q_i$) arasındaki kaymayı ölçer:

$$\text{PSI} = \sum_{i=1}^{B} (Q_i - P_i) \ln\left(\frac{Q_i}{P_i}\right)$$

Genel mühendislik yorumlama eşikleri:
- $\text{PSI} < 0{,}10$: Belirgin kayma yok.
- $0{,}10 \le \text{PSI} < 0{,}25$: Orta düzey kayma — inceleme önerilir.
- $\text{PSI} \ge 0{,}25$: Ciddi dağılım kayması — yeniden değerlendirme / yeniden eğitim tetiklenir.

*(Sürekli tek boyutlu özelliklerde ayrıca **Kolmogorov–Smirnov (KS)** testi de sık kullanılır.)*

---

## 7. Canary, Shadow Dağıtım ve LLM SLO / Hata Bütçesi

### Dağıtım Stratejileri
- **Shadow (Gölge) Dağıtım:** Canlı trafiğin kopyası yeni modele gönderilir, çıktı kullanıcıya **döndürülmez**, yalnızca gecikme/hata/eval açısından eskisiyle kıyaslanır (sıfır kullanıcı riski, 2x çıkarım maliyeti!).
- **Canary Dağıtım:** Trafiğin %1 → %5 → %25 → %100'ü kademeli aktarılır. Her aşamada otomatik sağlık kapısı (*error rate*, *p95 latency*, güvenlik uyarısı) geçilmezse otomatik **rollback** yapılır.
- **Blue-Green:** İki tam ortam arasında anlık anahtar çevirme; hızlı geri dönüş ama yüksek donanım maliyeti.

### LLM SLO Metrikleri ve Hata Bütçesi (*Error Budget*)
Klasik API'de yalnızca `availability` ve `p95 latency` ölçülür; LLM sistemlerinde buna ek olarak:
- **TTFT (*Time To First Token*):** İlk token'ın görünme süresi (kullanıcı algısı — *streaming* ile kritik!).
- **TPOT (*Time Per Output Token*):** Token başına üretim gecikmesi (akış akıcılığı).
- **Task Success / Eval Pass Rate:** Anlamsal kalite eşiği.
- **Cost per Successful Outcome:** Token bütçesi / başarılı görev.

$$\text{Hata Bütçesi} = 1 - \text{SLO Hedefi}$$

Örneğin **%99,5** erişilebilirlik SLO'sunda aylık izin verilen kesinti/hata payı **%0,5**'tir (~3,6 saat/ay). Hata bütçesi tükenirse yeni özellik dağıtımı dondurulur ve ekip güvenilirlik işine odaklanır.

---

## 8. Doğrulanmış Python Örneği: PSI Drift Dedektörü ve SLO Hata Bütçesi Hesaplayıcısı

```python
import math
from typing import Sequence, Dict

def compute_psi(
    expected_props: Sequence[float],
    actual_props: Sequence[float],
    eps: float = 1e-6,
) -> Dict[str, object]:
    """
    Referans (expected) ve canli (actual) kova oranlari arasindaki PSI degerini hesaplar.
    """
    if len(expected_props) != len(actual_props) or not expected_props:
        raise ValueError("Iki oran listesi ayni ve sifirdan buyuk uzunlukta olmali.")

    exp_sum = sum(expected_props)
    act_sum = sum(actual_props)
    if exp_sum <= 0 or act_sum <= 0:
        raise ValueError("Oran toplamlari pozitif olmalidir.")

    psi = 0.0
    for e_raw, a_raw in zip(expected_props, actual_props):
        e = max(e_raw / exp_sum, eps)
        a = max(a_raw / act_sum, eps)
        psi += (a - e) * math.log(a / e)

    if psi < 0.10:
        status = "stable"
    elif psi < 0.25:
        status = "moderate_drift"
    else:
        status = "significant_drift"

    return {"psi": round(psi, 4), "status": status}

def slo_error_budget(
    slo_target: float,
    total_requests: int,
    failed_requests: int,
) -> Dict[str, object]:
    """
    Verilen SLO hedefi ve gercek istek sayilarina gore kalan hata butcesini hesaplar.
    """
    if not (0.0 < slo_target < 1.0):
        raise ValueError("slo_target 0 ile 1 arasinda olmalidir (orn. 0.995).")
    if total_requests <= 0 or failed_requests < 0 or failed_requests > total_requests:
        raise ValueError("Gecersiz istek sayilari.")

    allowed_errors = total_requests * (1.0 - slo_target)
    remaining_errors = allowed_errors - failed_requests
    burn_ratio = failed_requests / allowed_errors if allowed_errors > 0 else float("inf")
    return {
        "availability": round(1.0 - failed_requests / total_requests, 6),
        "allowed_errors": round(allowed_errors, 2),
        "remaining_errors": round(remaining_errors, 2),
        "burn_ratio": round(burn_ratio, 4),
        "freeze_releases": remaining_errors <= 0,
    }
```

---

## 9. Anti-Desenler

- **Üretimde API anahtarını/DB şifresini konteyner imajına gömmek:** İmajı çeken herkes sırlara erişir.
- **Kör `root` veritabanı kullanıcısı veya `0.0.0.0` kimlik doğrulamasız endpoint:** Her servis en az yetkili ayrı kullanıcıyla ve kimlik doğrulama/ağ politikasıyla çalışmalıdır.
- **Eval-gate olmadan prompt değiştirmek:** `"Küçük bir kelime değişikliği"` tüm üretim ajanının JSON şemasını veya güvenlik direncini bozabilir.
- **Trace'lerde PII/sır maskelemeyi unutmak:** Gözlemlenebilirlik aracı yeni bir veri sızıntısı hedefine dönüşür (→ [[G06-veri-sizintisi-riskleri|G06]]).

---

## 10. Kavrama Egzersizleri (Cevaplı)

1. **Soru:** Bir modelin eğitim/referans isteklerinde uzunluk dağılımı `[0.50, 0.30, 0.20]`, canlı trafikte ise `[0.20, 0.35, 0.45]` oldu. Bu kayma belirgin midir?
   - **Cevap:** PSI $= (0.20-0.50)\ln(0.4) + (0.35-0.30)\ln(1.167) + (0.45-0.20)\ln(2.25) \approx 0.2749 + 0.0077 + 0.2027 \approx \mathbf{0.485}$. $\text{PSI} \ge 0.25$ olduğundan **ciddi veri kayması (*significant drift*)** vardır.
2. **Soru:** Aylık SLO hedefi **%99,5** olan bir LLM API servisi 100.000 istek aldı ve 600 istek başarısız oldu. Yeni özellik yayını yapılmalı mı?
   - **Cevap:** İzin verilen hata sayısı $100.000 \times 0.005 = 500$'dür. 600 hata ile bütçe aşılmıştır (`remaining_errors = -100`, `burn_ratio = 1.2`). `freeze_releases = True` — yeni özellik yayını durdurulup güvenilirlik sorunları çözülmelidir.
3. **Soru:** Streaming yanıt veren bir sohbet uygulamasında **TTFT** ve **TPOT** neden ayrı ayrı izlenir?
   - **Cevap:** TTFT kullanıcının *"yanıt başladı"* algısını (prefill + kuyruk gecikmesini), TPOT ise metin akarken okuma akıcılığını (decode hızını) ölçer. Kısa TTFT'li ama yavaş TPOT'lu bir sistem akıcı değildir; tersi durumda kullanıcı uzun süre boş ekrana bakar.
4. **Soru:** OpenTelemetry kullanmak tek başına Langfuse veya LangSmith'e göre neden esneklik sağlar?
   - **Cevap:** OpenTelemetry satıcı-bağımsız (*vendor-neutral*) bir standarttır; enstrümantasyonu bir kez yapıp arka ucu (Grafana, Jaeger, self-hosted Langfuse vb.) uygulama kodunu yeniden yazmadan değiştirebilirsin.

---

## 11. Bağlantılar

- **Önkoşul:** [[E01-degerlendirme-eval-tasarimi|E01]] · [[E06-maliyet-ve-performans|E06]] · [[E07-uretime-alma-ve-izleme|E07]]
- **İlgili:** [[BM01-degerlendirme-benchmarklari-ve-llm-as-a-judge|BM01]] · [[G13-egitim-zamani-saldirilari|G13]] · [[SEC01-owasp-llm-top-10-2025-ve-savunmada-ai|SEC01]] · [[HUK01-ai-etik-hukuk-ve-yonetisim|HUK01]]
- **İleri:** [[E08-deger-uretimi-ve-monetizasyon|E08 Değer Üretimi ve Monetizasyon]]

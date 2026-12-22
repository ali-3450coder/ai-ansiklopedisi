---
id: "S03"
baslik: "Model, Sürüm ve Protokol Referansı (Aralık 2026)"
aliases:
  - "Tek Doğruluk Kaynağı"
  - "2026 Model ve Protokol Referansı"
  - "S03 Referans"
katman: "SISTEM"
seviye: 2
tur: "referans"
durum: "aktif"
kritiklik: "cekirdek"
onkosul:
  - "S02"
cerceve: "genel"
kaynak: []
son_dogrulama: "2026-12-22"
tags:
  - "ai/sistem"
  - "ai/referans"
  - "ai/protokol"
  - "ai/modeller"
---

# S03 — Model, Sürüm ve Protokol Referansı (Aralık 2026)

> Bu dosya tüm ansiklopedinin **tek doğruluk kaynağı (Single Source of Truth)** referansıdır.
> Diğer modüller model ID'si, API parametresi, OWASP maddesi veya yasal takvim anarken buraya bağlanır; kopyalayıp sürüm çelişkisi üretmez.
> **Son canlı doğrulama:** `2026-12-22` (doğrulama metodolojisi: [[S02-teknik-dogruluk-ve-kaynak-disiplini|S02]]).

---

## 1. Anthropic Claude Modelleri ve API Sözleşmesi (`2026-12-22`)

### 1.1. Model Aileleri, Tarihler ve Limitler

| Model ID / Aile | Doğrulanan Tarih | Bağlam Penceresi | Maks. Çıktı | Durum / Not |
|---|---|---:|---:|---|
| `claude-opus-5-6` | 21 Aralık 2026 | 1M | 128K | Aktif güncel Opus 5.x sürümü |
| `claude-sonnet-5-6` | 21 Aralık 2026 | 1M | 128K | Aktif güncel Sonnet 5.x sürümü |
| `claude-fable-5-2` | 9 Kasım 2026 | — *(doğrulama gerekli)* | — *(doğrulama gerekli)* | Uzmanlaşmış/ileri seviye Fable 5 hattı |
| `claude-haiku-5-5` | 7 Ekim 2026 | — *(doğrulama gerekli)* | — *(doğrulama gerekli)* | Güncel Haiku 5.x sürümü |
| `claude-sonnet-4-6` | 17 Şubat 2026 | 1M | 128K | Aktif (4.6 serisi; manuel `budget_tokens` destekler) |
| `claude-opus-4-6` | — *(tam gün doğrulama gerekli)* | 1M | 128K | 4.6 serisi |
| `claude-haiku-4-5` | 2025 sonu *(tam gün doğrulama gerekli)* | **200K** *(1M değil!)* | — *(doğrulama gerekli)* | 2026 boyunca aktif kullanım |
| `claude-opus-4-8`, `claude-opus-5`, `claude-sonnet-5`, `claude-fable-5` | 2026 *(alt sürüm öncesi taban adlar)* | 1M | 128K | Gerçek ailelerdir; güncel ID'ler `.6`/`.5`/`.2` alt sürüm numaralıdır |
| `claude-sonnet-4-20250514` | — | — | — | **Emekliye ayrıldı (Retired):** 14 Nisan 2026 deprecated, **15 Haziran 2026 retired** (çağrılar hata verir) |

### 1.2. Kritik API Davranışları ve Sürüm Nüansları

- **Genişletilmiş Düşünme (`thinking`):**
  - **Claude 4.6 ve öncesi:** Manuel mod geçerlidir → `thinking: { "type": "enabled", "budget_tokens": N }` (`N >= 1024` ve `N < max_tokens`).
  - **Claude 4.7+ ve 5.x:** Manuel `budget_tokens` kaldırıldı; gönderilmesi **`400 Bad Request`** döndürür. Yerine **Adaptive Thinking** (`thinking: { "type": "adaptive" }`) + `output_config.effort` kullanılır.
- **`output_config.effort` seviyeleri:** `low`, `medium`, `high`, `xhigh`, `max`.
  - `xhigh` ve `max` yalnızca yeni modellerde (Claude 4.7+, Opus 5.6 vb.) desteklenir.
  - `xhigh` uzun ufuklu ajan/kodlama işleri içindir; düşünme (thinking) kapalıyken gönderilmesi **400 hatası** verir.
- **Örnekleme parametreleri (`temperature`, `top_p`, `top_k`):** Güncel API sürümünde (örn. `2026-10-21`) modern modellerde varsayılan değerlerde veya `null` bile olsa gönderilmeleri **400 hatası** döndürür; istek gövdesinden tamamen çıkarılmalıdır.
- **Kimlik doğrulama:** Doğrudan `api.anthropic.com/v1/messages` çağrısı **API anahtarı zorunlu kılar**. Claude.ai Artifacts yalnızca web arayüzü özelliğidir; tarayıcı tabanlı uygulamalarda sunucu tarafı proxy kullanılmalıdır.
- **Token sayımı:** Model sağlayıcısının kendi sayacı (`count_tokens`) esas alınır; farklı tokenizer kullanan `tiktoken` yalnızca kaba tahmin verir.

---

## 2. Claude Code, CLI ve İlgili Araçlar (`2026-12-22`)

| Araç / Özellik | Doğrulanan Gerçeklik ve Sürüm Nüansı | Durum |
|---|---|---|
| `ant auth login` | Resmî Anthropic CLI (**`ant`** — doğrudan API etkileşimi: `ant messages create`, `ant models list`) tarayıcı OAuth giriş komutudur. Claude Code giriş komutu ayrıdır: `claude auth login`. | **Doğrulandı** |
| **Claude Code Hook `exit 2`** | **Evrensel değildir!** Engelleyen olaylar: `PreToolUse`, `UserPromptSubmit`, `Stop`, `WorktreeCreate`, `WorktreeRemove`, `PreModelSwitch`, `Elicitation` (`stderr` geri bildirim olarak döner). Engellemeyen (bildirim/uyarı) olaylar: `SessionStart`, `SessionEnd`, `PostToolUse`, `FileChanged`, `CwdChanged`, `DirectoryAdded`, `Notification`. Diğer sıfır dışı çıkışlar (`exit 1` vb.) aksi yapılandırılmadıkça (`onFailure: "block"`) engellemez. | **Düzeltildi** |
| **Claude Code `settings.json` kapsamları** | `~/.claude/settings.json` (kullanıcı), `.claude/settings.json` (proje/paylaşımlı), `.claude/settings.local.json` (yerel/özel). | **Doğrulandı** |
| **Claude Code yerleşik slash komutları** | Gerçek: `/deep-research`, `/code-review` (alias `/review`; `--fix`, `--comment`, `ultra` / `/ultrareview`), `/verify`, `/simplify`, `/loop` (alias `/proactive`), `/claude-api`. | **Doğrulandı** |
| `/run` slash komutu | Claude Code'da **`/run` yerleşik slash komutu YOKTUR.** Kabuk için doğal dil, `!` öneki veya özel `.claude/skills/<ad>/SKILL.md` kullanılır. | **Yanlış — Düzeltildi** |
| `/schedule` slash komutu | Zamanlanmış görevler / Routines ve `/loop` belgelenmiştir; ancak `/schedule`'ın tüm CLI sürümlerinde yerleşik slash komutu olduğu kesinleştirilemedi. | **`doğrulama gerekli`** |
| **Claude Cowork** | Anthropic'in Claude Code ajan mimarisini bilgi işçilerine ve genel üretkenliğe taşıyan gerçek ürünüdür. | **Doğrulandı** |
| **OpenCode V2** | Resmî npm paketi **`@opencode/cli`** (eski v1 `opencode-ai` yerine). Model varyant sözdizimi satır içi `#variant` (ör. `anthropic/claude-sonnet-5-5#high`; `anthropic/claude-sonnet-4-5#high` yapısal olarak geçerlidir). İzinler: **"last matching rule wins" (son eşleşen kural kazanır)**. | **Doğrulandı** |
| **Context7 Uzak MCP** | `https://mcp.context7.com/mcp` — Upstash'in resmî uzak MCP uç noktası (`Authorization: Bearer YOUR_API_KEY` veya `npx ctx7 setup`). | **Doğrulandı** |
| **Oracle MySQL 9.6.0** | **20 Ocak 2026** Innovation sürümü (`MD5()`/`SHA1()` opsiyonel `classic_hashing` bileşenine taşındı, JSON duality view tablo düzeyi DML etiketleri, SQL yabancı anahtar yönetimi). | **Doğrulandı** |

---

## 3. Küresel Temel Model Kilometre Taşları (2024–2026)

*(Yalnızca canlı kaynaklarla doğrulanan tarihler yazılmıştır; doğrulanamayanlar açıkça işaretlenmiştir.)*

| Kurum / Model | Doğrulanan Tarih | Öne Çıkan Teknik Yenilik |
|---|---|---|
| **OpenAI o1** (`o1-preview`/`o1-mini`) | Eylül 2024 | İlk geniş ölçekli "reasoning-first" (çıkarım zamanlı düşünme) modeli |
| **DeepSeek-R1 & GRPO** | 20 Ocak 2025 | Açık ağırlıklı akıl yürütme modeli; PPO'daki critic modelini kaldıran **GRPO** (sonrasında DeepSeek V4 hattı) |
| **OpenAI o3-mini** | 31 Ocak 2025 | Daha küçük ve hızlı akıl yürütme modeli |
| **Google Gemini 2.5 Pro** | 25 Mart 2025 (Deneysel) | Doğal düşünme ("thinking model") + 1M+ bağlam; 2025 sonu–2026'da **Gemini 3 / 3.1 Pro** ve **Gemini 4** kuşakları |
| **Meta Llama 4** (Scout & Maverick) | 5 Nisan 2025 | Doğal çok modlu (early-fusion) MoE mimarisi, yüksek bağlam penceresi |
| **OpenAI o3** (+ `o4-mini`) | 16 Nisan 2025 | Kodlama, matematik ve araç kullanımıyla bütünleşik akıl yürütme |
| **Alibaba Qwen 3** | 28–29 Nisan 2025 | Tek modelde "düşünen / düşünmeyen" hibrit modlu dense ve MoE açık ağırlık ailesi |
| **OpenAI GPT-5** | 7 Ağustos 2025 | Standart modeller ile o-serisi akıl yürütmeyi tek bayrak gemisinde birleştirdi (sonrasında 2026 sonuna doğru GPT-6 hattı) |
| **Mistral AI** (Large / Devstral serileri) | **`doğrulama gerekli`** | Avrupa veri uyumluluğu ve Apache 2.0 seçenekli verimli açık/ticari modeller |
| **Meta Llama 3 & Alibaba Qwen 2.5** | **`doğrulama gerekli`** | Kesin duyuru günü yazılmadan önce birincil duyuru sayfalarından teyit edilmelidir |

---

## 4. Açık Ajan Protokolleri ve Yönetişim Vakfı

```mermaid
flowchart TD
    AAIF["AAIF — Agentic AI Foundation (Linux Foundation, 9 Aralık 2025)"]
    AAIF --> MCP["MCP (Model Context Protocol — Anthropic / Agent-to-Tool)"]
    AAIF --> AMD["AGENTS.md (OpenAI / Proje Düzeyi Ajan Talimatı)"]
    AAIF --> GOOSE["goose (Block / Açık Kaynak Ajan Çatısı)"]
    LF["Linux Foundation Yönetişimi"] --> A2A["A2A (Agent2Agent — Google, Nisan 2025 / Agent-to-Agent)"]
```

- **AAIF (Agentic AI Foundation):** **9 Aralık 2025**'te Linux Foundation bünyesinde kuruldu (Anthropic, Block ve OpenAI kurucu katkılarıyla; Google, Microsoft, AWS vb. destekçilerle).
- **MCP:** Anthropic tarafından geliştirilen **agent-to-tool / veri kaynağı** standardı; AAIF kurucu projesidir.
- **A2A:** Google tarafından **Nisan 2025**'te tanıtılan ve Linux Foundation yönetişimine bağışlanan **agent-to-agent** iletişim ve görev devri standardı (HTTP, JSON-RPC, SSE, gRPC, Agent Cards).
- Ayrıntılı mimari karşılaştırma: [[AJ01-ajan-protokolleri-ve-framework-karsilastirmasi|AJ01 — Ajan Protokolleri: MCP, A2A ve AAIF]].

---

## 5. OWASP Top 10 for LLM Applications (2025) — Tam Liste

Yerel eski rapor (`R01`) yalnızca 5 madde içeriyordu; resmî 2025 sürümünün **tam 10 maddesi**:

| Kod | Başlık | Kısa Açıklama / 2025 Notu | İlgili Modül |
|---|---|---|---|
| **LLM01** | Prompt Injection | Doğrudan ve dolaylı talimat kaçırma | [[G02-prompt-injection-nedir\|G02]]–[[G04-dolayli-injection-saldirilari\|G04]] |
| **LLM02** | Sensitive Information Disclosure | Hassas veri / PII / sır sızıntısı | [[G06-veri-sizintisi-riskleri\|G06]] |
| **LLM03** | Supply Chain Vulnerabilities | Model, ağırlık (`pickle`), paket, MCP/skill tedarik zinciri | [[G13-egitim-zamani-saldirilari\|G13]] |
| **LLM04** | Data and Model Poisoning | Eğitim/ince ayar/RAG verisi zehirleme | [[G13-egitim-zamani-saldirilari\|G13]] |
| **LLM05** | Improper Output Handling | Çıktıyı doğrulamadan SQL/HTML/kabuğa geçirme | [[G09-guvenli-prompt-tasarimi\|G09]], [[G10-girdi-sanitizasyonu\|G10]] |
| **LLM06** | Excessive Agency | Gereğinden fazla araç, yetki veya otonomi | [[G11-guven-sinirlari-ve-en-az-yetki\|G11]], [[G12-ajan-guvenligi-ve-katmanli-savunma\|G12]] |
| **LLM07** | System Prompt Leakage | *2025'te yeni!* Sistem talimatının ve iç mantığın sızması | [[G03-dogrudan-injection-saldirilari\|G03]] |
| **LLM08** | Vector and Embedding Weaknesses | *2025'te yeni!* RAG embedding/vektör DB saldırı ve yetki riskleri | [[Y19-rag-mimarisi\|Y19]], [[RAG01-ileri-rag-ve-vektor-veritabanlari\|RAG01]] |
| **LLM09** | Misinformation | *Overreliance'dan güncellendi.* Halüsinasyon ve aşırı güven | [[K06-belirsizlik-ve-halusinasyon\|K06]] |
| **LLM10** | Unbounded Consumption | *Model DoS'tan genişletildi.* Token/maliyet/kaynak tüketim saldırısı | [[E06-maliyet-ve-performans\|E06]] |

Derin analiz için: [[SEC01-owasp-llm-top-10-2025-ve-savunmada-ai|SEC01 — OWASP LLM Top 10 (2025) ve Savunmada AI]].

---

## 6. Regülasyon ve Yönetim Çerçeveleri

### 6.1. EU AI Act Uygulama Takvimi
*(Regulation (EU) 2024/1689 + **Digital Omnibus on AI** Regulation (EU) 2026/1744)*

| Tarih | Aşama / Yükümlülük |
|---|---|
| **Ağustos 2024** | Yürürlüğe giriş |
| **2 Şubat 2025** | Yasaklı AI uygulamaları ve AI okuryazarlığı (AI literacy) yükümlülükleri |
| **2 Ağustos 2025** | Genel amaçlı AI (GPAI) model kuralları ve yönetişim yapıları |
| **2 Ağustos 2026** | Şeffaflık yükümlülükleri (Madde 50 — derin sahteler, AI üretimi içerik bildirimi) |
| **2 Aralık 2026** | Digital Omnibus ile eklenen yeni yasaklar (rızasız cinsel deepfake/"nudifier", sentetik CSAM) ve eski üretken araçlarda işaretleme geçiş süresinin sonu |
| **2 Aralık 2027** | Tekil yüksek riskli AI sistemleri (Ek III) zorunlu uyum tarihi *(Digital Omnibus ile 16 ay ertelendi)* |
| **2 Ağustos 2028** | Düzenlemeye tabi ürünlere gömülü yüksek riskli AI sistemleri (Ek I, ör. tıbbi cihazlar) |

### 6.2. Diğer Standartlar
- **NIST AI RMF 1.0:** ABD merkezli gönüllü risk yönetimi çerçevesi; 4 çekirdek işlev: **Govern, Map, Measure, Manage**.
- **ISO/IEC 42001:** Yapay Zekâ Yönetim Sistemi (AIMS) için uluslararası, sertifikalandırılabilir standart (ISO 27001 benzeri HLS yapısı). AB AI Yasası'na otomatik yasal uyum sağlamaz; ancak denetim ve dokümantasyon omurgası sunar.

Ayrıntılar için: [[HUK01-ai-etik-hukuk-ve-yonetisim|HUK01 — EU AI Act, KVKK/GDPR ve Yönetişim]].

---

## İlişkili Modüller

- [[S02-teknik-dogruluk-ve-kaynak-disiplini|S02 — Teknik Doğruluk ve Kaynak Disiplini]] *(ÖNKOŞUL)*
- [[T04-transformer-cagi-ve-buyuk-dil-modelleri|T04 — Transformer Çağı ve Büyük Dil Modelleri]] *(ÖNKOŞUL: tarihsel bağlam)*
- [[Y18-claude-api-ile-uygulama-gelistirme|Y18 — Claude API ile Uygulama Geliştirme]] *(UYGULAMA)*
- [[AJ01-ajan-protokolleri-ve-framework-karsilastirmasi|AJ01 — Ajan Protokolleri: MCP, A2A ve AAIF]] *(UYGULAMA)*
- [[SEC01-owasp-llm-top-10-2025-ve-savunmada-ai|SEC01 — OWASP LLM Top 10 (2025)]] *(RİSK)*
- [[HUK01-ai-etik-hukuk-ve-yonetisim|HUK01 — EU AI Act, KVKK/GDPR ve Yönetişim]] *(RİSK)*

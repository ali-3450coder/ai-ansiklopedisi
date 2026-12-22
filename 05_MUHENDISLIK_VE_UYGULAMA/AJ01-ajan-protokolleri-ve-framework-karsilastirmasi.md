---
id: "AJ01"
baslik: "Ajan Protokolleri ve Framework Karşılaştırması"
aliases:
  - "Agent Protocols and Framework Comparison"
  - "MCP, A2A, AAIF, LangGraph, CrewAI, PydanticAI, AutoGen"
katman: "MUHENDISLIK"
seviye: 4
tur: "referans"
durum: "aktif"
kritiklik: "ileri"
onkosul:
  - "Y14-mcp-ve-dis-dunya-baglantisi"
  - "Y15-gorev-ayristirma-ve-ajan-dusuncesi"
  - "Y16-coklu-ajan-ve-orkestrasyon"
cerceve: "genel"
kaynak: []
son_dogrulama: "2026-12-22"
tags:
  - "ai/muhendislik"
  - "ai/protokol"
  - "ai/mcp"
  - "ai/a2a"
  - "ai/aaif"
  - "ai/framework"
---

# Ajan Protokolleri ve Framework Karşılaştırması

**← Geri:** [[Y14-mcp-ve-dis-dunya-baglantisi|MCP ve Dış Dünya Bağlantısı]] · [[Y15-gorev-ayristirma-ve-ajan-dusuncesi|Görev Ayrıştırma ve Ajan Düşüncesi]] · [[Y16-coklu-ajan-ve-orkestrasyon|Çoklu Ajan ve Orkestrasyon]]
**→ İleri:** [[E07-uretime-alma-ve-izleme|Üretime Alma ve İzleme]] · [[G12-ajan-guvenligi-ve-katmanli-savunma|Ajan Güvenliği ve Katmanlı Savunma]]
**⚠ Risk:** [[G04-dolayli-injection-saldirilari|Dolaylı Injection Saldırıları]] · [[G11-guven-sinirlari-ve-en-az-yetki|Güven Sınırları ve En Az Yetki]]

---

## 1. Çekirdek Fikir: $M \times N$ Entegrasyon Probleminden Açık Standartlara

Ajan mimarisi 2024'te her sağlayıcının kendi özel araç çağırma sarmalayıcısını yazdığı parçalı bir ekosistemden oluşuyordu. $M$ adet ajan uygulaması ile $N$ adet dış araç/servisi bağlamak $M \times N$ adet kırılgan bağdaştırıcı (adapter) gerektiriyordu. Tıpkı web'in HTTP ile, editörlerin LSP (Language Server Protocol) ile standartlaşması gibi, ajan ekosistemi de **iki dik eksende** standartlaşmıştır:

1. **Dikey Eksen (Ajan ↔ Araç / Veri Kaynağı):** **MCP (Model Context Protocol)** — tek bir ajanın veritabanına, dosya sistemine, API'ye veya dokümantasyon kaynağına bağlanması.
2. **Yatay Eksen (Ajan ↔ Ajan):** **A2A (Agent2Agent Protocol)** — birbirinden bağımsız, farklı çerçevelerle yazılmış ve iç belleğini paylaşmayan ajanların görev devretmesi ve birlikte çalışması.

Bu iki protokol **rakip değil, tamamlayıcıdır**. Bir mühendislik sorusu olarak: *"Aradığım şey bir uç nokta/fonksiyon mu (MCP), yoksa kendi başına muhakeme yürütüp uzun süreli görev yürütebilen opak bir iş ortağı mı (A2A)?"*

---

## 2. Agentic AI Foundation (AAIF) — Linux Foundation (9 Aralık 2025)

Doğrulanmış kurumsal yönetişim çerçevesine göre **Agentic AI Foundation (AAIF)**, **9 Aralık 2025** tarihinde **Linux Foundation** bünyesinde kurulmuştur (kurucu katkılar: **Anthropic, Block ve OpenAI**; destekçiler arasında Google, Microsoft ve AWS yer alır). Amaç, ajan altyapı standartlarını tek bir satıcının kontrolünden çıkarıp açık yönetişime taşımaktır.

| AAIF / Linux Foundation Projesi | Kökeni | Katman / Çözdüğü Problem |
|---|---|---|
| **MCP (Model Context Protocol)** | Anthropic (AAIF kurucu projesi) | **Agent-to-tool / veri kaynağı** standardı; araç tanımları, kaynaklar ve istem şablonları |
| **A2A (Agent2Agent Protocol)** | Google (Nisan 2025'te tanıtıldı; ardından Linux Foundation yönetişimine bağışlandı) | **Agent-to-agent** iletişim ve görev devri standardı (HTTP, JSON-RPC, SSE, gRPC, Agent Cards) |
| **`AGENTS.md`** | OpenAI | Proje/depo düzeyinde ajan talimatları için araçlar arası açık standart (`CLAUDE.md` ile paralel kavram) |
| **`goose`** | Block | Açık kaynaklı ajan çalışma zamanı / geliştirici ajanı projesi |

```mermaid
graph TD
    U["Kullanıcı / Sistem İsteği"] --> A1["Orkestratör Ajan\n(ör. LangGraph / PydanticAI)"]
    A1 -- "MCP (Dikey): Araç & Veri" --> T1["Veritabanı MCP Sunucusu\n(salt-okuma)"]
    A1 -- "MCP (Dikey): Uzak Doküman" --> T2["Context7 Uzak MCP\n(mcp.context7.com/mcp)"]
    A1 -- "A2A (Yatay): Agent Card + Task" --> A2["Uzman Ajan B\n(farklı framework/ekip)"]
    A2 -- "MCP (Dikey): Araç & Veri" --> T3["Ticket / İzleme MCP"]
    CFG["AGENTS.md / CLAUDE.md\n(Proje Talimat Katmanı)"] -.-> A1
    CFG -.-> A2
    style A1 fill:#1e3a5f,color:#fff
    style A2 fill:#14532d,color:#fff
```

---

## 3. MCP vs A2A — Mimari Karşılaştırma

| Boyut | MCP (Model Context Protocol) | A2A (Agent2Agent Protocol) |
|---|---|---|
| **Yön** | Dikey: Ajan → Araç / Kaynak | Yatay: Ajan → Ajan |
| **Soyutlama düzeyi** | Yapılandırılmış fonksiyon, veri kaynağı, prompt şablonu | Otonom görev (`Task`), çok turlu mesajlaşma, `Artifact` |
| **Keşif (Discovery)** | Sunucunun araç/kaynak listelemesi (`inputSchema` ile) | **Agent Card** (JSON metadata; yetenekler, uç nokta, kimlik doğrulama şemaları) |
| **Taşıma (Transport)** | Yerel `stdio`, uzak HTTP tabanlı (doğrulanmış örnek: `https://mcp.context7.com/mcp`) | **HTTP, JSON-RPC, SSE** (akış), **gRPC** |
| **Durum modeli** | Çoğunlukla tekil araç çağrısı / kısa ömürlü istek-yanıt | Uzun sürebilen görev yaşam döngüsü (`submitted → working → input-required → completed/failed`) |
| **İç şeffaflık** | Araç şeması ve çıktısı çağırana açıktır | **Opak ajanlar**: karşı ajanın iç prompt'u, araçları veya ara belleği gizli kalabilir |
| **Güven riski** | Araç açıklaması enjeksiyonu (tool poisoning), geniş token kapsamı, rug-pull | Ajanlar arası injection yayılımı, yetki devri/birikimi, kimlik sahteciliği |
| **Ne zaman seçilir?** | SQL sorgusu, dosya okuma, API çağrısı, doküman arama | Farklı ekiplerin/dillerin yönettiği uzman ajanlara iş devri (delegasyon) |

### Anti-Desen: MCP'yi A2A Gibi, A2A'yı MCP Gibi Kullanmak
- Basit bir "hava durumunu getir" fonksiyonunu A2A ajanı olarak sarmalamak gereksiz LLM maliyeti ve gecikme doğurur.
- Karmaşık bir "6 saatlik güvenlik denetimi yürüt ve ara onay iste" sürecini tek bir senkron MCP araç çağrısına sıkıştırmak zaman aşımı (timeout) ve durum kaybı üretir.

---

## 4. Ajan Framework Karşılaştırması: LangGraph vs CrewAI vs PydanticAI vs AutoGen

Framework seçimi "hangisi en popüler" sorusu değil, **durum yönetimi, tip güvenliği, dayanıklılık (durability) ve kontrol düzeyi** sorusudur. *(Not: Çerçeve sürümleri hızla değiştiği için bu tablo kasıtlı olarak sürüm numarası veya sentetik benchmark iddiası içermez; mimari tasarım felsefesini karşılaştırır.)*

| Boyut | **LangGraph** | **CrewAI** | **PydanticAI** | **AutoGen** |
|---|---|---|---|---|
| **Temel Metafor** | Açık durum makinesi / yönlü çizge (`StateGraph`: düğüm + kenar + koşullu dallanma) | Rol tabanlı ekip (Role, Goal, Backstory + Task + Crew) | Tip-güvenli (type-safe) Python ajan çekirdeği ve bağımlılık enjeksiyonu (`RunContext`) | Çoklu ajan mesajlaşma ve sohbet/aktör tabanlı orkestrasyon |
| **Kontrol vs Soyutlama** | **Yüksek kontrol**, düşük sihir; her geçiş açıkça kodlanır | **Yüksek soyutlama**, hızlı prototipleme; rol/görev orkestrasyonu hazır gelir | **Yalın & Pythonic**; Pydantic şemalarıyla katı giriş/çıkış ve araç doğrulaması | Esnek konuşma örüntüleri (grup sohbeti, yönlendirici, insan vekili) |
| **Durum Yönetimi (State)** | Tipli ortak durum şeması + reducer fonksiyonları; **kalıcı checkpointer** desteği | Görev çıktıları ve ekip belleği üzerinden akış; açık durum çizgesi daha az merkezdedir | Çoğunlukla uygulama koduna bırakılan açık mesaj/bağımlılık durumu | Konuşma geçmişi / aktör mesaj durumu |
| **Durable Execution (Kalıcı Yürütme)** | **Güçlü** (düğüm bazlı checkpoint, çökme sonrası devam, time-travel debug) | Sınırlı/ek katman gerektirir (`doğrulama gerekli` — sürüme göre değişir) | Çekirdek minimaldir; kalıcılık dış iş akışı motorlarıyla (ör. kuyruk/Temporal) veya uygulama DB'siyle kurulur | Aktör/oturum durum serileştirmesine bağlıdır (`doğrulama gerekli` — sürüme göre değişir) |
| **Human-in-the-Loop (HITL)** | Birinci sınıf `interrupt` / onay / durum düzenleme ve `resume` desteği | Görev düzeyinde insan girdisi/onayı akışları | Araç çağırma/yanıt öncesi uygulama kodunda açık onay kapıları | İnsan vekili (human proxy) / onay adımı desenleri |
| **Şema ve Tip Güvenliği** | `TypedDict` / Pydantic durum şemaları; araç katmanında esnek | Görev çıktılarında Pydantic şema desteği | **En güçlü**: uçtan uca statik tip kontrolü + Pydantic doğrulama + otomatik yeniden deneme | Araç imzaları / tip ipuçları üzerinden şema üretimi |
| **En Uygun Olduğu Yer** | Üretim sınıfı, dallanmalı, döngülü, HITL ve checkpoint gerektiren kritik iş akışları | Hızlı iş akışı prototipleri, içerik/araştırma gibi rol ayrımı belirgin ekipler | Standart backend mühendisliği, REST/mikroservis içine gömülü katı şemalı ajanlar | Çoklu ajan tartışma/müzakere ve deneysel/araştırmacı orkestrasyon senaryoları |
| **Tipik Mühendislik Riski** | Basit tek çağrılı iş için aşırı çizge karmaşıklığı | "Sihirli" gizli prompt'lar yüzünden hata ayıklama zorluğu ve token sürprizleri | Karmaşık çoklu-ajan topolojisini kendinizin kurması gerekir | Açık uçlu ajan-ajan sohbetinde **tur patlaması** (token/maliyet sızıntısı) |

### Karar Ağacı (Hangi Yaklaşımı Seçmeli?)

```mermaid
flowchart TD
    S["Yeni Otomasyon / Ajan İhtiyacı"] --> Q1{"Adımlar deterministik mi\n(LLM yönlendirmesi gerekmiyor mu)?"}
    Q1 -- "Evet" --> R1["Framework kullanma!\nDüz Python/script + tekil LLM API çağrısı"]
    Q1 -- "Hayır" --> Q2{"Tek ajan + katı tip/şema güvenliği\nve backend entegrasyonu mu?"}
    Q2 -- "Evet" --> R2["PydanticAI veya\nminimal SDK döngüsü (Y15/Y18)"]
    Q2 -- "Hayır" --> Q3{"Dallanma, checkpoint, çökme sonrası\ndevam ve HITL zorunlu mu?"}
    Q3 -- "Evet" --> R3["LangGraph (veya özel dayanıklı durum makinesi)"]
    Q3 -- "Hayır" --> Q4{"Hızlı rol-bazlı prototip mi\nyoksa çok-aktörlü diyalog mu?"}
    Q4 -- "Rol-bazlı prototip" --> R4["CrewAI (üretimde maliyet & sınır ekle)"]
    Q4 -- "Çok-aktörlü diyalog" --> R5["AutoGen (sıkı tur ve bütçe limiti zorunlu!)"]
```

---

## 5. Üretim Sınıfı Ajanların Üç Yapı Taşı

Framework ne olursa olsun, üretimdeki güvenilir bir ajan şu üç mühendislik sorununu çözmek zorundadır:

### 5.1. Durable Execution (Dayanıklı Yürütme)
Bir ajan 12 adım atıp 9. adımda ağ hatası, `429 Rate Limit` veya konteyner yeniden başlatmasıyla çökerse ne olur?

- **Checkpointing (Kayıt Noktası):** Her adımın sonunda durum (`state`) atomik olarak kalıcı depoya (PostgreSQL / SQLite vb.) yazılır. Süreç yeniden başladığında 1. adımdan değil 9. adımdan devam eder.
- **Idempotency Key (Eşetkililik Anahtarı):** Yan etkili (para transferi, e-posta, DB yazma) her araç çağrısı benzersiz bir `idempotency_key = hash(run_id, step_id, tool_name, canonical_args)` taşır. Yeniden deneme (retry) aynı işlemi **iki kez** yürütmez!
- **Yan Etki İzolasyonu (Replay Güvenliği):** LLM çağrıları ve salt-okuma sorguları tekrarlanabilir; ancak dış dünyaya yazan çağrılar "önce kaydet, yürüt, sonucu kaydet" (outbox / write-ahead log) düzeniyle korunmalıdır.

### 5.2. Human-in-the-Loop (HITL) — Interrupt / Resume Sözleşmesi
HITL bir `input()` çağrısı değildir; bir HTTP sunucusunda kullanıcı saatler sonra onay verebilir:

1. Ajan geri alınamaz bir eylem önerdiğinde (`send_invoice`, `delete_records`), yürütme motoru durumu **`PENDING_APPROVAL`** olarak diske kaydeder ve çalışan iş parçacığını **serbest bırakır**.
2. İnsan inceleyiciye **modelin özeti değil**, gerçek araç adı, doğrulanmış parametreler, tahmini etki ve kaynağı (`origin`) gösterilir.
3. Onay/ret kararı geldiğinde sistem aynı `run_id` üzerinden durumu yükler ve yalnızca o adımdan devam eder (`resume`).

### 5.3. Araç Şeması Standartları (Tool Schema Standards)
Bir aracın şeması hem **LLM'e verilen arayüz sözleşmesi** hem de **uygulama katmanındaki güvenlik kapısıdır**:

- **JSON Schema (temel ortak dil):** Anthropic API `input_schema`, MCP `inputSchema` ve OpenAI function calling şemaları JSON Schema alt kümesine dayanır.
- **`additionalProperties: false` ve dar `enum`:** Modelin uydurma parametre veya serbest metin kaçırmasını engeller.
- **Açık `description`:** Sadece "ne yapar" değil, **"ne zaman çağrılır / ne zaman çağrılmaz"** bilgisini içerir.
- **Çalışma zamanı doğrulaması:** Model şemaya uysa bile sunucu kodu gelen argümanı **deterministik olarak doğrular** (ör. Pydantic modeli, aralık/izin kontrolü). LLM çıktısı her zaman *güvenilmez kullanıcı girdisi* gibi ele alınmalıdır (**OWASP LLM05: Improper Output Handling**).

---

## 6. Uygulama — Saf Python ile Durable State Machine, Idempotent Tool Runner ve HITL Kapısı

Aşağıdaki bağımsız, harici kütüphane gerektirmeyen örnek; (1) **Agent Card** doğrulamasını, (2) **idempotency** destekli araç çalıştırmasını, (3) **checkpoint/resume** akışını ve (4) **HITL onay kapısını** gösterir:

```python
from dataclasses import dataclass, field, asdict
import hashlib
import json
from typing import Any, Callable

def validate_agent_card(card: dict[str, Any]) -> None:
    """A2A benzeri minimal Agent Card yapisini dogrular."""
    required = {"name", "description", "url", "capabilities", "skills"}
    missing = required - card.keys()
    if missing:
        raise ValueError(f"Agent Card eksik alanlar: {sorted(missing)}")
    if not str(card["url"]).startswith("https://"):
        raise ValueError("Uretim ortaminda Agent Card URL alani https:// olmalidir")
    if not isinstance(card["skills"], list) or not card["skills"]:
        raise ValueError("Agent Card en az bir skill tanimlamalidir")
    for skill in card["skills"]:
        if not {"id", "name", "description"}.issubset(skill.keys()):
            raise ValueError(f"Gecersiz skill tanimi: {skill}")

@dataclass
class RunState:
    run_id: str
    step_index: int = 0
    status: str = "RUNNING"  # RUNNING | PENDING_APPROVAL | COMPLETED | FAILED
    pending_action: dict[str, Any] | None = None
    completed_keys: dict[str, Any] = field(default_factory=dict)
    audit_log: list[dict[str, Any]] = field(default_factory=list)

def make_idempotency_key(run_id: str, step_index: int, tool: str, args: dict[str, Any]) -> str:
    canonical = json.dumps(args, sort_keys=True, ensure_ascii=False)
    raw = f"{run_id}:{step_index}:{tool}:{canonical}".encode("utf-8")
    return hashlib.sha256(raw).hexdigest()[:16]

class DurableAgentRunner:
    """Checkpointing, idempotency ve HITL iceren minimal yurutme motoru."""

    def __init__(
        self,
        tools: dict[str, Callable[[dict[str, Any]], Any]],
        high_risk_tools: set[str],
        max_steps: int = 10,
    ) -> None:
        self.tools = tools
        self.high_risk_tools = high_risk_tools
        self.max_steps = max_steps
        self.checkpoints: dict[str, str] = {}  # Uretimde: PostgreSQL/SQLite

    def save_checkpoint(self, state: RunState) -> None:
        self.checkpoints[state.run_id] = json.dumps(asdict(state), ensure_ascii=False)

    def load_checkpoint(self, run_id: str) -> RunState:
        raw = self.checkpoints[run_id]
        return RunState(**json.loads(raw))

    def step_all(self, run_id: str, plan: list[dict[str, Any]], approved: bool = False) -> RunState:
        if run_id in self.checkpoints:
            state = self.load_checkpoint(run_id)
        else:
            state = RunState(run_id=run_id)

        if state.status == "PENDING_APPROVAL":
            if not approved:
                state.status = "FAILED"
                state.audit_log.append({"event": "hitl_rejected", "action": state.pending_action})
                self.save_checkpoint(state)
                return state
            state.status = "RUNNING"

        while state.step_index < len(plan):
            if state.step_index >= self.max_steps:
                state.status = "FAILED"
                state.audit_log.append({"event": "max_steps_exceeded"})
                break

            action = plan[state.step_index]
            tool_name = action["tool"]
            args = action["args"]

            if tool_name not in self.tools:
                state.status = "FAILED"
                state.audit_log.append({"event": "unknown_tool", "tool": tool_name})
                break

            if tool_name in self.high_risk_tools and state.pending_action != action:
                state.status = "PENDING_APPROVAL"
                state.pending_action = action
                state.audit_log.append({"event": "hitl_paused", "tool": tool_name, "args": args})
                self.save_checkpoint(state)
                return state

            idem_key = make_idempotency_key(state.run_id, state.step_index, tool_name, args)
            if idem_key in state.completed_keys:
                result = state.completed_keys[idem_key]
            else:
                result = self.tools[tool_name](args)
                state.completed_keys[idem_key] = result

            state.pending_action = None
            state.audit_log.append(
                {
                    "event": "tool_executed",
                    "step": state.step_index,
                    "tool": tool_name,
                    "idempotency_key": idem_key,
                    "result": result,
                }
            )
            state.step_index += 1
            self.save_checkpoint(state)

        if state.status == "RUNNING":
            state.status = "COMPLETED"
            self.save_checkpoint(state)
        return state

if __name__ == "__main__":
    card = {
        "name": "fatura-uzmani",
        "description": "Fatura dogrulama ve onay surecini yurutur.",
        "url": "https://agents.example.internal/billing",
        "capabilities": {"streaming": True},
        "skills": [{"id": "verify", "name": "Verify Invoice", "description": "Tutar kontrolu"}],
    }
    validate_agent_card(card)

    plan = [
        {"tool": "read_invoice", "args": {"invoice_id": "INV-42"}},
        {"tool": "pay_invoice", "args": {"invoice_id": "INV-42", "amount": 1200}},
    ]
    runner = DurableAgentRunner(
        tools={
            "read_invoice": lambda a: {"id": a["invoice_id"], "status": "verified"},
            "pay_invoice": lambda a: {"paid": a["amount"], "tx": "TX-99"},
        },
        high_risk_tools={"pay_invoice"},
    )
    paused = runner.step_all("run-001", plan)
    assert paused.status == "PENDING_APPROVAL"
    completed = runner.step_all("run-001", plan, approved=True)
    assert completed.status == "COMPLETED"
    print("Durum:", completed.status, "| Adim:", completed.step_index)
```

---

## 7. Güvenlik Riskleri (OWASP LLM Top 10 — 2025 Eşlemesi)

| OWASP 2025 Maddesi | Protokol / Framework Katmanındaki Yansıması | Temel Savunma |
|---|---|---|
| **LLM01: Prompt Injection** | A2A üzerinden gelen rakip ajan mesajının veya MCP çıktısının komut gibi işlenmesi | Yapılandırılmış şema aktarımı + veri/talimat ayrımı + kaynak etiketleme |
| **LLM03: Supply Chain Vulnerabilities** | Üçüncü taraf MCP sunucuları (sürüm sabitlenmemiş `npx -y`), güvenilmeyen ajan kartları ve framework eklentileri | Sürüm sabitleme, SBOM, araç açıklaması denetimi |
| **LLM05: Improper Output Handling** | Şema doğrulanmadan araç çıktısının veya LLM argümanının SQL/kabuk/UI'a geçirilmesi | Katı JSON Schema / Pydantic + parametreli sorgu + çıkış kodlama |
| **LLM06: Excessive Agency** | A2A zincirinde yetki birikimi ve yüksek riskli araçların onaysız çalıştırılması | Varsayılan salt-okuma, ayrıcalık düşürme, HITL interrupt kapıları |
| **LLM10: Unbounded Consumption** | AutoGen / çoklu-ajan döngülerinde sınırsız karşılıklı mesajlaşma ve maliyet patlaması | Kesin `max_steps`, token/bütçe tavanı ve timeout |

---

## 8. Egzersizler ve Cevap Anahtarı

### Uygulamalı Egzersizler

**E1 — Protokol Sınıflandırma (15 dk)** Bir e-ticaret sisteminde şu 5 bağlantıyı **MCP** veya **A2A** olarak sınıflandır ve gerekçelendir: (1) PostgreSQL'den sipariş durumu sorgulama, (2) Lojistik firmasının bağımsız "iade uyuşmazlığı" ajanına dosya devri, (3) `context7` ile kütüphane dokümanı çekme, (4) Farklı ekipteki güvenlik triyaj ajanına olay raporu iletme, (5) Yerel git diff okuma.

**E2 — Framework Kararı (25 dk)** "Fatura itirazı geldiğinde 3 farklı kaynaktan veri çek, risk skorla, tutar 5.000 TL üzeriyse finans uzmanından saatler sonra gelebilecek onay bekle, onay sonrası ödeme API'sini bir kez çağır" senaryosu için framework seç ve checkpoint + idempotency şemasını tasarla.

**E3 — Idempotency Deneyi (20 dk)** §6'daki Python kodunu çalıştır; `completed_keys` kontrolünü kaldırıp `step_index` artışından önce simüle edilmiş bir çökme eklersen hangi tehlikeli hatanın oluştuğunu gözlemle (çift ödeme).

### Kavrama Soruları (Cevaplarıyla)

1. **Soru:** MCP ile A2A arasındaki temel mimari fark nedir? Biri diğerinin yerini alabilir mi?
   - **Cevap:** MCP *dikey* (ajan ↔ araç/veri kaynağı), A2A *yatay* (ajan ↔ ajan) protokoldür. Birbirlerinin yerini almazlar, tamamlayıcıdırlar: A2A üzerinden görev alan bir uzman ajan, kendi iç görevini tamamlamak için MCP araçlarını kullanır.
2. **Soru:** 9 Aralık 2025'te Linux Foundation bünyesinde kurulan AAIF hangi dört açık ekosistem bileşeniyle anılır?
   - **Cevap:** **MCP** (Anthropic), **A2A** (Google tarafından Linux Foundation yönetişimine bağışlandı), **`AGENTS.md`** (OpenAI) ve **`goose`** (Block).
3. **Soru:** Yan etkili bir araç (`pay_invoice`) çağrısında `idempotency_key` neden `checkpoint` kaydından ayrı düşünülemez?
   - **Cevap:** Araç dış sistemde başarıyla çalıştıktan hemen sonra ama checkpoint diske yazılamadan süreç çökerse, kurtarma (replay) aynı adımı tekrar çağırır. `idempotency_key` olmadan çift işlem (ör. çift ödeme) oluşur.
4. **Soru:** Uzun sürebilen bir insan onayını (HITL) neden `while` döngüsü + `input()` ile beklemek üretimde yanlış bir tasarımdır?
   - **Cevap:** Süreç yeniden başladığında tüm bellek kaybolur ve boşta bekleyen iş parçacığı/bağlantı kaynak tüketir. Doğrusu durumu kalıcı olarak `PENDING_APPROVAL` kaydetmek ve dış olayla `resume` etmektir.
5. **Soru:** Yüksek bütçe riskine sahip çok-turlu bir AutoGen veya çoklu-ajan tartışma akışında kesinlikle eksik olmaması gereken iki deterministik fren nedir?
   - **Cevap:** **Maksimum adım/tur sınırı (`max_steps`)** ve **toplam token/maliyet bütçe limiti** (gerekirse buna ek olarak zaman aşımı ve ilerlemesizlik kontrolü).

---

## 9. Genişleme Bağlantıları

| Tip | Bağlantı |
|---|---|
| ÖNKOŞUL ← | [[Y14-mcp-ve-dis-dunya-baglantisi\|MCP ve Dış Dünya Bağlantısı]] · [[Y15-gorev-ayristirma-ve-ajan-dusuncesi\|Görev Ayrıştırma ve Ajan Düşüncesi]] · [[Y16-coklu-ajan-ve-orkestrasyon\|Çoklu Ajan ve Orkestrasyon]] |
| UYGULAMA ← | [[Y18-claude-api-ile-uygulama-gelistirme\|Claude API ile Uygulama Geliştirme]] · [[Y03-claude-md-proje-hafizasi\|CLAUDE.md Proje Hafızası]] (`AGENTS.md` paralelliği) |
| GÜVENLİK ⚠ | [[G12-ajan-guvenligi-ve-katmanli-savunma\|Ajan Güvenliği ve Katmanlı Savunma]] · [[G11-guven-sinirlari-ve-en-az-yetki\|Güven Sınırları ve En Az Yetki]] · [[G04-dolayli-injection-saldirilari\|Dolaylı Injection Saldırıları]] |
| OPERASYON 📊 | [[E07-uretime-alma-ve-izleme\|Üretime Alma ve İzleme]] · [[E06-maliyet-ve-performans\|Maliyet ve Performans]] |

---

## Durum
- [ ] Okundu
- [ ] E1–E3 egzersizleri tamamlandı
- [ ] §6 DurableAgentRunner yerel ortamda çalıştırıldı
- [ ] Kendi notum eklendi

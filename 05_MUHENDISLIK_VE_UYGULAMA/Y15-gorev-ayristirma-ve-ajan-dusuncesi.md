---
id: "Y15"
baslik: "Görev Ayrıştırma ve Ajan Düşüncesi"
aliases:
  - "Task Decomposition and Agentic Thinking"
  - "ReAct Döngüsü ve Otonomi Merdiveni"
katman: "MUHENDISLIK"
seviye: 3
tur: "modul"
durum: "aktif"
kritiklik: "cekirdek"
onkosul:
  - "K07-gorev-tanimi-ve-spesifikasyon"
  - "K09-sistem-dusuncesi-temelleri"
cerceve: "genel"
kaynak: []
son_dogrulama: "2026-12-22"
tags:
  - "ai/muhendislik"
  - "ai/ajan"
  - "ai/react"
  - "ai/maliyet"
---

# Görev Ayrıştırma ve Ajan Düşüncesi

**← Geri:** [[K07-gorev-tanimi-ve-spesifikasyon|Görev Tanımı ve Spesifikasyon]] · [[K09-sistem-dusuncesi-temelleri|Sistem Düşüncesi Temelleri]] · [[Y05-plan-modu-ve-onay-dongusu|Plan Modu ve Onay Döngüsü]]
**→ İleri:** [[Y16-coklu-ajan-ve-orkestrasyon|Çoklu Ajan ve Orkestrasyon]] · [[AJ01-ajan-protokolleri-ve-framework-karsilastirmasi|Ajan Protokolleri ve Framework Karşılaştırması]] · [[E01-degerlendirme-eval-tasarimi|Değerlendirme ve Eval Tasarımı]]
**⚠ Risk:** [[G12-ajan-guvenligi-ve-katmanli-savunma|Ajan Güvenliği ve Katmanlı Savunma]]

---

## 1. Çekirdek Fikir

Büyük görevler AI ile başarısız olur — modelin yetersizliğinden değil, **büyük görevin doğrulanamaz olmasından**. 12 adımlık bir iş tek seferde yapıldığında, sonuç yanlışsa hangi adımın sorumlu olduğu bilinmez; kısmen doğruysa ne kadarının güvenilir olduğu belirsizdir. Ayrıştırma, bu belirsizliği **doğrulanabilir parçalara** böler. Her parçanın kendi kabul kriteri olur (→ [[K07-gorev-tanimi-ve-spesifikasyon|Görev Tanımı ve Spesifikasyon]]) ve zincir, her halkası kanıtlanmış olarak ilerler.

İyi ayrıştırmanın ölçütü parça sayısı değil, **parçaların bağımsız doğrulanabilirliğidir**. "Backend'i yap, frontend'i yap" kötü bir ayrıştırmadır — parçalar hâlâ devasa ve iç içedir. "Şemayı ekle ve migration'ı test et → uç noktayı ekle ve 200/400 durumlarını test et → istemciyi bağla ve uçtan uca akışı test et" iyidir: her parça tek başına yeşile döner ve bir sonrakinin sağlam zemini olur.

Ajan düşüncesi bunun bir üst basamağıdır: ayrıştırmayı ve yürütmeyi **modele devretmek**. Bir ajan dört şeyle tanımlanır — **amaç/beyin** (LLM + ne başarılacak), **araçlar** (neyle), **bellek/döngü** (nasıl ilerleyecek), **durma koşulu** (ne zaman bitecek). Dördüncüsü en sık atlanandır ve en tehlikelisidir: durma koşulu olmayan bir döngü, kaynak tükenene kadar döner ya da hatayı her turda büyütür (→ [[K09-sistem-dusuncesi-temelleri|Sistem Düşüncesi Temelleri]], güçlendirici döngü). Ajan tasarlarken asıl iş, amacı yazmak değil **sınırları çizmektir**.

---

## 2. Zihinsel Model

> **Büyük görev, doğrulanamaz görevdir.**
> **Ajan = amaç + araçlar + döngü + DURMA KOŞULU. Dördüncüsü en kritik olanıdır.**

### İyi ayrıştırma testi

```mermaid
graph TD
    T["Görev"] --> Q1{"Her parça tek başına\ndoğrulanabilir mi?"}
    Q1 -->|hayır| R["Yeniden böl"]
    Q1 -->|evet| Q2{"Her parçanın\nkabul kriteri var mı?"}
    Q2 -->|hayır| R
    Q2 -->|evet| Q3{"Sıra ve bağımlılık\nnet mi?"}
    Q3 -->|hayır| R
    Q3 -->|evet| G["İyi ayrıştırma"]
    style G fill:#14532d,color:#fff
```

| Kötü ayrıştırma | İyi ayrıştırma |
|---|---|
| "Backend / Frontend" | Her biri test edilebilir dikey dilim |
| Zamansal ("önce hepsini yaz, sonra test et") | Değer bazlı (her adım çalışan bir şey bırakır) |
| Bağımlılıkları belirsiz | Sıra ve önkoşul açık |
| Kabul kriteri toplu | Parça başına kriter |

### Ajanın Dört Bileşeni ve ReAct Döngüsü (R01 §8.2–8.3)

Modern ajanların patlama nedeni üç yeteneğin aynı anda olgunlaşmasıdır: **model planlama yeteneği**, **tool use / function calling** ve **uzun bağlam + bellek**. Eksik biri varsa o "ajan" değil, daha basit bir araçtır:

```text
   ┌────────────────────────────────────────────────────────┐
   │                       A J A N                          │
   │   ┌──────────┐   karar    ┌───────────────┐            │
   │   │  BEYİN   │──────────▶ │   ARAÇLAR     │            │
   │   │  (LLM)   │ ◀──────────│ bash, arama,  │            │
   │   └────┬─────┘  gözlem    │ DB, API, kod  │            │
   │        ▼                  └───────────────┘            │
   │   ┌──────────┐      ┌──────────────────────┐           │
   │   │  BELLEK  │      │  DÖNGÜ (agent loop)  │           │
   │   │ bağlam + │      │  hedefe ulaşana dek  │           │
   │   │ kalıcı   │      │  tekrarla            │           │
   │   └──────────┘      └──────────────────────┘           │
   └────────────────────────────────────────────────────────┘
```

**ReAct (Reason → Act → Observe) akışı:**

```text
   HEDEF: "Rakip ürünün fiyatını bul ve bizimkiyle karşılaştır"
        │
        ▼
   ┌─▶ [1] REASON (Düşün): "Önce rakibin sitesinden fiyatı çekmeliyim"
   │        ▼
   │   [2] ACT (Eylem): web_ara(rakip_urun) aracını çağır
   │        ▼
   │   [3] OBSERVE (Gözlem): araç döndü → "Rakip: 1.299 TL"
   │        ▼
   │   [4] "Yeterli bilgim var mı?" ── HAYIR ──┐
   └───────────────────────────────────────────┘
            │ EVET
            ▼
   [5] Nihai cevabı üret (stop_reason: end_turn)
```

Kritik: model her turda **bağlamın tamamını** yeniden görür (API durumsuzdur — her istekte tüm geçmiş gönderilir). "Gözlem" (araç sonucu) bir sonraki "düşünce"yi besler.

### Otonomi Merdiveni — "Her Şeye Ajan Deme" (R01 §8.4)

En sık ve en pahalı hata: basit bir işi ajanla çözmeye çalışmak. En alttan başla:

```text
   Karmaşıklık ↑                                     Maliyet/Risk ↑
   ┌─────────────────────────────────────────────────────────┐
   │ 4. OTONOM AJAN — model kendi yörüngesini belirler       │ ← en güçlü, en riskli
   │    (açık uçlu, çok adımlı, önceden tanımlanamayan görev)│
   ├─────────────────────────────────────────────────────────┤
   │ 3. WORKFLOW (iş akışı) — adımları SEN kodlarsın,        │
   │    model her adımda çağrılır (öngörülebilir hat)        │
   ├─────────────────────────────────────────────────────────┤
   │ 2. TOOL USE — tek görev + birkaç araç                   │
   ├─────────────────────────────────────────────────────────┤
   │ 1. TEK ÇAĞRI — sınıflandırma, özet, çıkarım             │ ← en ucuz, en güvenilir
   └─────────────────────────────────────────────────────────┘
```

**Ajan seçmeden önce 4 soruyu sor:**
1. **Karmaşıklık:** Görev gerçekten çok adımlı ve önceden tam tanımlanamıyor mu? ("Bu tasarım dokümanını PR'a çevir" = evet; "PDF'ten başlığı çıkar" = hayır.)
2. **Değer:** Sonuç, ekstra maliyet ve gecikmeyi hak ediyor mu?
3. **Yapılabilirlik:** Model bu görev tipinde gerçekten yetenekli mi?
4. **Hata maliyeti:** Hatalar yakalanıp geri alınabilir mi? (test, onay, rollback)

Bir soruya "hayır" diyorsan **daha alt basamağa in**.

### Hata Birikimi (Compounding Errors — R01 §8.6)

Bağımsız adımlarda her adımdaki başarı olasılığı $p$ ise, $n$ adımlık zincirin hatasız tamamlanma olasılığı $p^n$'dir:

$$p = 0.95,\ n = 10 \implies P(\text{tam başarı}) = 0.95^{10} \approx 0.5987 \ (\approx \%60)$$

$$p = 0.97,\ n = 15 \implies 0.97^{15} \approx 0.6333 \ (\approx \%63)$$

Bu yüzden uzun otonom zincirler sessizce sapar! **Altın kural:** Ajana **görevi** devret, **yargıyı ve etik sınırı** değil.

### Otomasyon Sözleşmesi

| Alan | Tanım |
|---|---|
| Tetikleyici | Kullanıcı isteği, olay veya zamanlama |
| Girdi | Kaynak dosyalar ve sürüm |
| Yetki | Okuma/yazma kapsamı ve dış işlem sınırı |
| Durma koşulu | Başarı kriteri, hata sınırı, süre veya harcama limiti |
| Kanıt | Log, test sonucu, değişiklik listesi |
| Kurtarma | Tekrar deneme ve geri alma yöntemi |

Basit görevlerde kısa bağlam ve doğrudan çıktı kullan. Karmaşık görevlerde önce belirsizliği azalt; aynı yanlış yönü uzun süre tekrar denemek maliyeti büyütür. **Token veya fiyat varsayımıyla bütçe kurma; kullanılan ürünün gerçek tüketim göstergesini esas al.**

### Skill, Ajan, Hook ve MCP Ayrımı

| Mekanizma | Hangi ihtiyacı çözer? | Ne ile karıştırılmamalı? |
|---|---|---|
| Proje talimatı | Teknoloji, komut ve kalıcı çalışma kurallarını belgeler | Gerçek sistem izni veya güvenlik kontrolü |
| Skill / komut | Tekrarlanan bir işin sürecini yeniden kullanır | Her zaman bağımsız çalışan ajan |
| Alt ajan | Sınırları belirlenmiş alt görevi ayrı çalışma bağlamında yürütür | Sınırsız paralellik veya otomatik doğruluk |
| Hook | Belirli olayda bir kontrol veya işlem tetikler | Her olayda aynı sonucu garanti eden talimat |
| MCP bağlantısı | Harici araç/veri kaynağına erişim arayüzü sağlar | İzinleri ortadan kaldıran veya kaynak doğruluğunu garantileyen katman |

### Durma koşulu tipleri

| Tip | Örnek |
|---|---|
| Başarı | Kabul kriteri karşılandı |
| Bütçe | Maksimum adım / süre / maliyet |
| İlerlemesizlik | N tur boyunca ölçülebilir ilerleme yok |
| Sınır | Kapsam dışına çıkma gereği doğdu |
| Belirsizlik | Karar için yeterli bilgi yok → insana sor |

**En az üç tanesi her ajanda bulunmalıdır** — özellikle bütçe ve ilerlemesizlik.

### Mimari Desenler Özeti (R01 §8.5)

| Desen | Ne zaman | Mekanik |
|---|---|---|
| **Tek ajan** | Çoğu görev | Bir LLM + araç seti + döngü |
| **Çoklu-ajan (orchestrator + sub-agents)** | Paralelleşebilen/uzmanlık gerektiren işler | Koordinatör alt görevleri uzman alt-ajanlara dağıtır (→ [[Y16-coklu-ajan-ve-orkestrasyon\|Çoklu Ajan ve Orkestrasyon]]) |
| **İnsan-döngüde (human-in-the-loop)** | Yıkıcı/geri alınamaz eylemler | Kritik adımda durur, insan onayı bekler |
| **Plan-then-execute** | Net hedef, çok adım | Önce tüm planı çıkarır, sonra uygular |

---

## 3. Pratik Kullanım

### Verimli Ajan Tasarımının 7 İlkesi (R01 §8.7)

1. **Görev kapsamını netleştir ("bitti" ne demek?):** Ölçülebilir başarı kriteri tanımla ("CSV'de her SKU için sayısal `fiyat` sütunu olacak").
2. **Araçları dar, net ve az ayrıcalıklı tasarla:** Gating/onay gereken eylemi özel, tipli bir araca ayır. `description` alanı *ne zaman çağrılacağını* da söylesin.
3. **Bağlamı yönet (context engineering):** Dolduğunda compaction / context editing; oturumlar arası kalıcılıkta memory; sabit öneki önde tutup prompt caching uygula.
4. **Maliyet & gecikmeyi kontrol et:** Ana döngü güçlü modelde (`claude-opus-5-6` / `claude-opus-5`), basit alt görevler ekonomik modelde (`claude-haiku-5-5` / `claude-haiku-4-5`); `effort` ayarını göreve göre düşür; uzun çıktıda streaming kullan.
5. **Hata kurtarma kur:** Araç hatalarını `is_error: True` ile modele geri ver; kritik adım sonrası doğrula; `MAX_TUR` sınırı koy.
6. **Gözlemlenebilirlik (loglama + izleme):** Her tur için araç, argüman, sonuç ve `response.usage` token tüketimini logla.
7. **İnsan onay kapıları:** Silme, ödeme, e-posta, deploy gibi tersine çevrilemez eylemlerde dur ve insan onayı bekle.

### Güvenli Manuel Agent Loop (Python — `ast` Tabanlı Hesaplayıcı, `eval` YOK!)

Aşağıdaki örnekte `R01 §8.8`'deki güvensiz `eval(..., {"__builtins__": {}})` yerine güvenli bir **AST aritmetik değerlendiricisi** kullanılmıştır ve `content` blokları güvenle filtrelenmiştir:

```python
import ast
import operator
from typing import Any
import anthropic

SAFE_BIN_OPS = {
    ast.Add: operator.add,
    ast.Sub: operator.sub,
    ast.Mult: operator.mul,
    ast.Div: operator.truediv,
    ast.Mod: operator.mod,
}
SAFE_UNARY_OPS = {
    ast.UAdd: operator.pos,
    ast.USub: operator.neg,
}

def safe_eval_math(expr: str) -> float:
    """Sadece basit aritmetik ifadeleri AST uzerinden guvenle hesaplar."""
    tree = ast.parse(expr, mode="eval")

    def _eval(node: ast.AST) -> float:
        if isinstance(node, ast.Expression):
            return _eval(node.body)
        if isinstance(node, ast.Constant) and isinstance(node.value, (int, float)):
            return float(node.value)
        if isinstance(node, ast.BinOp) and type(node.op) in SAFE_BIN_OPS:
            left = _eval(node.left)
            right = _eval(node.right)
            if isinstance(node.op, ast.Div) and right == 0:
                raise ValueError("Sifira bolme")
            return SAFE_BIN_OPS[type(node.op)](left, right)
        if isinstance(node, ast.UnaryOp) and type(node.op) in SAFE_UNARY_OPS:
            return SAFE_UNARY_OPS[type(node.op)](_eval(node.operand))
        raise ValueError(f"Izin verilmeyen ifade dugumu: {type(node).__name__}")

    return _eval(tree)

def extract_text(content: list[Any]) -> str:
    return "\n".join(b.text for b in content if getattr(b, "type", None) == "text")

def run_agent_loop() -> None:
    client = anthropic.Anthropic()
    tools = [
        {
            "name": "web_ara",
            "description": "Guncel bilgi gerektiginde (fiyat, son olay) web'de arar.",
            "input_schema": {
                "type": "object",
                "properties": {"sorgu": {"type": "string"}},
                "required": ["sorgu"],
            },
        },
        {
            "name": "hesapla",
            "description": "Guvenli aritmetik hesaplama yapar (+, -, *, /, %).",
            "input_schema": {
                "type": "object",
                "properties": {"ifade": {"type": "string"}},
                "required": ["ifade"],
            },
        },
    ]

    def execute_tool(name: str, tool_input: dict[str, Any]) -> tuple[str, bool]:
        if name == "web_ara":
            return "Rakip urun fiyati: 1299 TL", False
        if name == "hesapla":
            try:
                return str(round(safe_eval_math(tool_input["ifade"]), 4)), False
            except Exception as exc:
                return f"HATA: {exc}", True
        return f"Bilinmeyen arac: {name}", True

    messages: list[dict[str, Any]] = [
        {
            "role": "user",
            "content": "Rakip urunun fiyatini bul, bizim 999 TL urunumuzle yuzde kac fark var hesapla.",
        }
    ]

    max_turns = 8  # Ilke 5: sonsuz donguyu engelle
    for turn in range(max_turns):
        resp = client.messages.create(
            model="claude-opus-5-6",
            max_tokens=2048,
            tools=tools,
            messages=messages,
        )
        if resp.stop_reason == "end_turn":
            print("CEVAP:", extract_text(resp.content))
            break

        messages.append({"role": "assistant", "content": resp.content})
        tool_results = []
        for block in resp.content:
            if getattr(block, "type", None) == "tool_use":
                print(f"[tur {turn}] arac={block.name} girdi={block.input}")  # Ilke 6
                output, is_err = execute_tool(block.name, block.input)
                tool_results.append(
                    {
                        "type": "tool_result",
                        "tool_use_id": block.id,
                        "content": output,
                        "is_error": is_err,
                    }
                )
        if not tool_results:
            print("DURDU: stop_reason=", resp.stop_reason)
            break
        messages.append({"role": "user", "content": tool_results})
    else:
        print("UYARI: tur sinirina ulasildi, ajan tamamlayamadi.")
```

> **Güvenlik notu:** Python'da `eval(expr, {"__builtins__": {}})` **güvenli değildir**; nesne hiyerarşisi (`().__class__.__base__.__subclasses__()`) üzerinden sandbox kaçışı mümkündür. Sadece beyaz listeli `ast` düğümleriyle değerlendirme yap!

### Aşama Devri İçin Kısa Kayıt

```text
Hedef:
Tamamlanan iş:
Yetkili kararlar:
Değişen dosyalar:
Son kontrol ve gerçek sonucu:
Kalan iş ve engel:
Bir sonraki adımın kapsamı:
```

### Ne zaman ajan, ne zaman elle

| Durum | Yaklaşım |
|---|---|
| Adımlar öngörülebilir ve sabit | Komut / script → [[Y12-slash-komutlari-ve-skills\|Slash Komutları ve Skills]] |
| Adımlar keşif gerektiriyor | Ajan |
| Her adım insan kararı istiyor | Elle + plan modu → [[Y05-plan-modu-ve-onay-dongusu\|Plan Modu ve Onay Döngüsü]] |
| Yüksek risk / geri alınamaz | Ajan değil; S0/S1 |

**Sık yapılan hata:** deterministik bir işi ajana yaptırmak. Sabit adımlı iş için script daha hızlı, ucuz ve güvenlidir.

---

## 4. Örnek Promptlar

**A) Ayrıştırma (ana desen)**
```text
Decompose this task into independently verifiable steps:
<task>
Rules for the decomposition:
- Each step must produce something I can verify on its own (a command that
  passes, an observable behavior).
- Each step must state its acceptance criterion.
- Order steps by dependency; mark which are prerequisites for which.
- Prefer vertical slices (each step leaves something working) over horizontal
  layers (all backend, then all frontend).
Do not implement anything yet. Show the decomposition and wait.
```

**B) Ajan tanımı (dört bileşen)**
```text
Define an agent for this recurring work: <description>.
Specify all four:
1. GOAL — what counts as achieved (observable).
2. TOOLS — the minimal set it needs; justify each.
3. LOOP — how it proceeds, and what it does after each observation.
4. STOP CONDITIONS — at least: success, budget (max steps/time), no-progress
   (N turns without measurable advance), boundary (scope breach), uncertainty
   (needs human input).
Flag any tool that could cause irreversible effects; those need approval gates.
```

**C) Runaway denetimi**
```text
Review this agent loop for runaway risk:
<describe loop>
1. Is there any path where the agent's own output becomes its next input?
2. What bounds the total number of iterations?
3. What happens if the acceptance check can never be satisfied?
4. Could an error be amplified rather than corrected each turn?
Propose the stop conditions needed to make this loop safe.
```

**D) İlerleme ölçümü**
```text
After each step, report:
- What measurably changed (evidence, not narrative)
- Which acceptance criterion is now met
- Remaining steps and whether the plan still holds
If two consecutive steps produce no measurable progress, STOP and report
instead of continuing.
```

---

## 5. Saldırı ve Zafiyet ⚠️

### Zafiyet 1: Durma koşulsuz döngü (runaway)

Ajanın kendi çıktısını tekrar işlediği bir döngü, sınır yoksa kontrolsüz büyür: kaynak tüketir, hatayı çoğaltır ve — güvenlik açısından kritik — bir injection'ı her turda **yeniden uygular ve yayar** → [[K09-sistem-dusuncesi-temelleri|Sistem Düşüncesi Temelleri]], [[G12-ajan-guvenligi-ve-katmanli-savunma|Ajan Güvenliği ve Katmanlı Savunma]].

### Zafiyet 2: Ayrıştırma sırasında yetki birikimi

Çok adımlı bir ajan, her adımda farklı araçlar kullanır. Adımlar tek tek güvenli görünse de **bileşimleri** tehlikelidir: 2. adımda okunan sır, 6. adımdaki ağ erişimiyle birleşir.

### Zafiyet 3: Alt görev sınırlarının erimesi

Ajan ilerledikçe kapsam sessizce genişler ("bunu da düzeltmek mantıklı"). Her genişleme küçük görünür; toplamı planlanmamış bir iştir.

### Zafiyet 4: Otonomi + gecikme

Ajan 30 adım atar, insan sonucu görür. 9. adımdaki sapma geç fark edilir. Otonomi arttıkça **ara raporlama** artmalıdır.

### Başarısızlık senaryosu

Bir "dokümantasyon güncelleme ajanı" kurulur: dosyaları tarar, eksik dokümanı yazar, sonucu bir dosyaya kaydeder, sonra o dosyayı tekrar okuyup iyileştirir. Durma koşulu yalnızca "kalite yeterli olduğunda"dır — ölçülemez bir kriter. Ajan sonsuz döner, her turda dosyayı büyütür, bütçeyi tüketir. **Ölçülemez durma koşulu = durma koşulu yokluğu.**

---

## 6. Savunma Stratejileri 🛡️

| # | Kontrol | Uygulama |
|---|---|---|
| 1 | **En az 3 durma koşulu** | Başarı + bütçe + ilerlemesizlik zorunlu (B promptu) |
| 2 | **Durma koşulu ölçülebilir olmalı** | "Kalite yeterli" değil; "test yeşil", "N adım", "değişiklik yok" |
| 3 | **Kendi çıktısını yeniden işleme sınırı** | Öz-besleme döngülerinde tur limiti ve fark kontrolü (C promptu) |
| 4 | **Adım başına dar yetki** | Yetki adım bazında; birikmesin → [[G11-guven-sinirlari-ve-en-az-yetki\|Güven Sınırları ve En Az Yetki]] |
| 5 | **Ara raporlama** | Otonomi arttıkça adım başına kanıt ve durum raporu (D promptu) |
| 6 | **Kapsam çiti her adımda** | Genişleme sessizce değil, açıkça onaylanarak olur |
| 7 | **Deterministik işi ajana verme** | Sabit adımlı iş script/komut olur → [[Y12-slash-komutlari-ve-skills\|Slash Komutları ve Skills]] |

### Verimli Ajan Kontrol Listesi (10 Madde — R01 §8.10)

```text
□ 1. Görev gerçekten ajan gerektiriyor mu? (Otonomi Merdiveni — değilse aşağı in)
□ 2. "Bitti" kriteri net mi?
□ 3. Araçlar dar, az ve iyi açıklamalı mı?
□ 4. Yıkıcı eylemlerde insan onayı var mı?
□ 5. Tur sınırı + hata kurtarma (is_error: True) var mı?
□ 6. Bağlam yönetimi (compaction/memory) planlandı mı?
□ 7. Prompt caching + doğru model + effort ayarlandı mı?
□ 8. Her tur loglanıyor mu? (gözlemlenebilirlik)
□ 9. Harici veri "güvenilmez" muamelesi görüyor mu? (injection)
□ 10. En az ayrıcalık uygulanıyor mu?
```

---

## 7. Egzersizler ve Cevap Anahtarı

### Uygulamalı Egzersizler

**E1 — Ayrıştırma kalitesi (30 dk)** Bir büyük görevi A promptu ile ayrıştır. Her parça tek başına doğrulanabilir mi? Değilse yeniden böl.

**E2 — Dört bileşen (25 dk)** Kullandığın bir otomasyonu B promptu ile dört bileşene ayır. Hangisi eksikti?

**E3 — Runaway avı (25 dk) ⚠️** C promptu ile mevcut döngülerini denetle. Durma koşulu ölçülemez olan var mı?

**E4 — Bütçe testi (20 dk) ⚠️** Bir ajana bilerek çözülemez bir görev ver. Bütçe sınırında durdu mu, yoksa döndü mü?

**E5 — Ajan mı script mi (15 dk)** Ajana yaptırdığın işleri listele. Kaçı aslında deterministik ve script olmalıydı?

### Kavrama Soruları (Cevaplarıyla — R01 §8.11 Dahil)

1. **Soru (R01 8.1):** Bir görevde her adım %97 isabetli. 15 adımlık otonom zincirde toplam başarı tahmini nedir? Bu sayı ne söylüyor?
   - **Cevap:** $0.97^{15} \approx 0.633$ (**≈ %63**). Her adımdaki küçük hata hızla birikir; bu nedenle zinciri kısa tutmalı, ara doğrulama kapıları ve geri alma mekanizmaları koymalısınız.
2. **Soru (R01 8.2):** "Faturaları otomatik ödeyen" bir ajan tasarlıyorsun. Hangi adımı kesinlikle insan onayına bağlarsın ve neden?
   - **Cevap:** **Ödeme yürütme (banka/transfer API çağrısı)** adımı. Fatura okuma/eşleştirme/anomali kontrolü otonom yapılabilir; ancak ödeme *geri alınamaz finansal etki* ve *dolaylı injection* hedefi olduğu için kesinlikle insan onayı (HITL) kapısına bağlanmalıdır.
3. **Soru:** Neden `eval(ifade, {"__builtins__": {}})` hesap makinesi aracı olarak bile güvensizdir?
   - **Cevap:** Python'da yerleşik işlevler kapatılsa bile nesne zinciri (`__class__`, `__subclasses__`) üzerinden keyfî kod çalıştırılabilir; yalnızca izinli `ast` düğümlerini yürütmek gerekir.

---

## 8. Genişleme Bağlantıları

| Tip | Bağlantı |
|---|---|
| ÖNKOŞUL ← | [[K07-gorev-tanimi-ve-spesifikasyon\|Görev Tanımı ve Spesifikasyon]] · [[K09-sistem-dusuncesi-temelleri\|Sistem Düşüncesi Temelleri]] · [[Y05-plan-modu-ve-onay-dongusu\|Plan Modu ve Onay Döngüsü]] |
| UYGULAMA ⇒ | [[Y16-coklu-ajan-ve-orkestrasyon\|Çoklu Ajan ve Orkestrasyon]] · [[AJ01-ajan-protokolleri-ve-framework-karsilastirmasi\|Ajan Protokolleri ve Framework Karşılaştırması]] |
| ALTERNATİF ⇒ | [[Y12-slash-komutlari-ve-skills\|Slash Komutları ve Skills]] — deterministik iş için |
| RİSK ⚠ | [[G12-ajan-guvenligi-ve-katmanli-savunma\|Ajan Güvenliği ve Katmanlı Savunma]] · [[G11-guven-sinirlari-ve-en-az-yetki\|Güven Sınırları ve En Az Yetki]] |
| ÖLÇÜM 📊 | [[E01-degerlendirme-eval-tasarimi\|Değerlendirme ve Eval Tasarımı]] · [[E06-maliyet-ve-performans\|Maliyet ve Performans]] |

---

## Durum
- [ ] Okundu
- [ ] Egzersiz uygulandı — tarih: — ne yaptım:
- [ ] Tüm döngülerimde ≥3 durma koşulu var ⚠️
- [ ] Kendi notum eklendi

## Kendi Notlarım
<!-- Ölçülemez durma koşulu bulduğun bir yer var mı? -->

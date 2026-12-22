---
id: "Y13"
baslik: "Hooks ve Otomasyon Kancaları"
aliases:
  - "Hooks and Automation Triggers"
  - "Deterministik Savunma ve Olay Yaşam Döngüsü"
katman: "MUHENDISLIK"
seviye: 3
tur: "modul"
durum: "aktif"
kritiklik: "ileri"
onkosul:
  - "Y12-slash-komutlari-ve-skills"
  - "G11-guven-sinirlari-ve-en-az-yetki"
cerceve: "genel"
kaynak: []
son_dogrulama: "2026-12-22"
tags:
  - "ai/muhendislik"
  - "ai/hooks"
  - "ai/determinizm"
---

# Hooks ve Otomasyon Kancaları

**← Geri:** [[Y12-slash-komutlari-ve-skills|Slash Komutları ve Skills]] · [[G11-guven-sinirlari-ve-en-az-yetki|Güven Sınırları ve En Az Yetki]] · [[K04-prompt-vs-sistem-dusuncesi|Prompt vs Sistem Düşüncesi]]
**→ İleri:** [[Y16-coklu-ajan-ve-orkestrasyon|Çoklu Ajan ve Orkestrasyon]] · [[E07-uretime-alma-ve-izleme|Üretime Alma ve İzleme]]
**⚠ Risk:** [[G12-ajan-guvenligi-ve-katmanli-savunma|Ajan Güvenliği ve Katmanlı Savunma]] — sorgusuz yürütme

---

## 1. Çekirdek Fikir

Hook, kalıcılık merdiveninin **en üst basamağıdır** (→ [[K04-prompt-vs-sistem-dusuncesi|Prompt vs Sistem Düşüncesi]]) ve diğerlerinden niteliksel olarak farklıdır: **deterministiktir.** `CLAUDE.md`'deki bir kural bir *eğilim* yaratır — model onu okur, genellikle uyar, bazen dikkati seyrelir ve kaçırır. Hook ise bir *mekanizmadır* — harness tarafından çalıştırılır, modelin ikna edilip edilmediğinden bağımsızdır. Bu fark, güvenlik açısından belirleyicidir: olasılıksal savunma ile deterministik savunma arasındaki tam ayrımdır (→ [[G12-ajan-guvenligi-ve-katmanli-savunma|Ajan Güvenliği ve Katmanlı Savunma]]).

Doğru kullanım alanı bu farktan çıkar: **hook, unutulması felaket olan şeyler içindir.** Formatlayıcı çalıştırmak, commit öncesi sır taraması, testleri zorunlu kılmak, yasak dosyalara yazmayı engellemek. Bunlar "model hatırlarsa iyi olur" kategorisinde değil, "her seferinde olmalı" kategorisindedir. Bir kuralı hook'a taşımak, onu insan disiplininden mekanizmaya devretmektir — ve güvenlik mühendisliğinin temel ilkesi tam budur.

Ama aynı determinizm, hook'u en riskli bileşen yapar. Hook **sorgusuz çalışır**: hatalıysa hatasını her seferinde tekrarlar, kötü niyetliyse zararını her seferinde verir, yavaşsa her işlemi yavaşlatır. Prompt hatası bir kez zarar verir; hook hatası **sistematik** zarar verir. Bu yüzden hook yazmak, kod yazmaktır — ve kod gibi incelenmeli, test edilmeli, sınırlanmalıdır.

---

## 2. Zihinsel Model

> **`CLAUDE.md` eğilim yaratır, hook mekanizma kurar.**
> **Hook = deterministik savunma. Ve deterministik hata.**

### Kritik Düzeltme: `exit 2` Evrensel Engelleme Değildir! (Doğrulandı: 2026-12-22)

Bir hook'un adı, çalıştığı olay değildir. Tetikleyici ve eşleştiriciyi test et; başarı, hata ve engelleme davranışını ayrı doğrula. Resmî Claude Code hook dokümantasyonuna göre **`exit 2` her olayda engelleme yapmaz**:

| Çıkış Kodu / Olay Sınıfı | Olaylar | Gerçek Davranış |
|---|---|---|
| **Engelleyen olaylar (`exit 2`)** | `PreToolUse`, `UserPromptSubmit`, `Stop`, `WorktreeCreate`, `WorktreeRemove`, `PreModelSwitch`, `Elicitation` | Eylemi **iptal eder** ve `stderr` çıktısını Claude'a geri bildirim olarak iletir |
| **Engellemeyen olaylar (`exit 2`)** | `SessionStart`, `SessionEnd`, `PostToolUse` (araç zaten çalıştı!), `FileChanged`, `CwdChanged`, `DirectoryAdded`, `Notification` | Sert engelleme **yapmaz**; `stderr` uyarı/bildirim olarak ele alınır veya yok sayılır |
| **`exit 0`** | Tüm olaylar | Başarı (normal devam) |
| **`exit 1` vb. sıfır dışı** | Tüm olaylar | Aksi yapılandırılmadıkça (`onFailure: "block"`) **engelleyici olmayan hata** olarak ele alınır |

> **`settings.json` kapsamları:** `~/.claude/settings.json` (kullanıcı genel), `.claude/settings.json` (proje/paylaşımlı — Git'e girer), `.claude/settings.local.json` (yerel/özel — Git dışı).

### Ne hook olur

```mermaid
graph TD
    Q{"Bu kural\nunutulursa\nne olur?"} -->|Rahatsızlık| A["CLAUDE.md yeterli"]
    Q -->|Tutarsızlık| B["Komut / kontrol listesi"]
    Q -->|FELAKET| C["HOOK"]
    style C fill:#14532d,color:#fff
```

| Uygun hook | Uygun değil |
|---|---|
| Commit öncesi sır taraması | "Kod stilini iyileştir" |
| Yazma sonrası formatlayıcı | Bağlama göre değişen kararlar |
| Yasak yola yazmayı engelleme (`PreToolUse`) | Yaratıcı/yorum gerektiren işler |
| Test zorunluluğu | Yavaş, ağır işlemler (her seferinde çalışır) |
| Yıkıcı komutu bloklama (`PreToolUse`) | Nadiren gereken kontroller |

### Hook'un iki rolü

| Rol | Örnek | Değeri |
|---|---|---|
| **Zorlama (enforce)** | Yasak işlemi engelle | Güvenlik sınırı → [[G11-guven-sinirlari-ve-en-az-yetki\|Güven Sınırları ve En Az Yetki]] |
| **Tamamlama (augment)** | Format, lint, doğrulama çalıştır | Tutarlılık, kalite |

Zorlama rolü, hook'un asıl güvenlik değeridir: modelin ikna edilmesinden bağımsız çalışan bir kapı. Kritik kontrolleri yalnızca yerel hook'a değil, **gerçek CI/CD hattına** veya uygun sistem mekanizmasına da bağla.

### Hook tasarım kuralları

| Kural | Neden |
|---|---|
| **Hızlı olmalı** | Her işlemde çalışır; yavaşlık birikir |
| **Deterministik olmalı** | Aynı girdi → aynı sonuç; sürpriz yok |
| **Dar kapsamlı olmalı** | Ne kadar çok iş, o kadar çok kırılma noktası |
| **Sessiz başarısız olmamalı** | Çalışmadığında bunu bilmelisin |
| **Minimum yetkiyle çalışmalı** | Hook, çalıştırdığı komut kadar tehlikelidir |

---

## 3. Pratik Kullanım

### Hook'a terfi kararı

Bir kuralı hook'a taşımadan önce:

```text
1. Bu kural bağlamdan bağımsız mı? (Değilse hook olmaz — model kararı gerekli)
2. Unutulursa maliyeti felaket mi? (Değilse CLAUDE.md yeterli)
3. Deterministik olarak kontrol edilebilir mi? (Edilemiyorsa hook yazılamaz)
4. Hızlı çalışır mı? (Yavaşsa her işlemi cezalandırır)
```

Dördüne de "evet" ise hook yaz.

### Güvenli `PreToolUse` Engelleme Örneği (Python — JSON + `exit 2`)

Aşağıdaki örnek, `PreToolUse` olayında stdin'den gelen JSON'u güvenli biçimde okuyup yıkıcı bir `Bash` komutunu `exit 2` ile engeller; JSON parse hatasında ise **fail-closed** (`exit 2`) davranır:

```python
import json
import re
import sys

BLOCKED_PATTERNS = (
    r"\brm\s+-rf\b",
    r"\bgit\s+push\s+--force\b",
    r"\bgit\s+reset\s+--hard\b",
    r"\bcurl\b.*\|\s*(sh|bash)\b",
)

def main() -> int:
    try:
        payload = json.load(sys.stdin)
    except json.JSONDecodeError as exc:
        print(f"HOOK FAIL-CLOSED: Gecersiz JSON girdi: {exc}", file=sys.stderr)
        return 2

    tool_name = payload.get("tool_name", "")
    command = payload.get("tool_input", {}).get("command", "")
    if tool_name == "Bash" and isinstance(command, str):
        for pattern in BLOCKED_PATTERNS:
            if re.search(pattern, command, flags=re.IGNORECASE):
                print(
                    f"ENGELLENDI (PreToolUse): Desen eslesti -> {pattern}",
                    file=sys.stderr,
                )
                return 2
    return 0

if __name__ == "__main__":
    raise SystemExit(main())
```

> **Unutma:** Bu script tek başına tam güvenlik sağlamaz (ör. obfuscation veya Python içinden `shutil.rmtree` atlatabilir). Asıl güvenlik katmanı **en dar `allow` listesi + sandbox + CI korumasıdır**.

### Hook güvenliği

Hook bir script'tir ve **senin yetkinle** çalışır. Dolayısıyla:
- Hook dosyaları, `CLAUDE.md` ile aynı — hatta daha yüksek — inceleme derinliği ister → [[Y09-kod-inceleme-ai-ile|Kod İnceleme]]
- Hook'un ağ erişimi veya sır erişimi gerekiyorsa çok yüksek çıta koy
- Dışarıdan alınan hook, çalıştırılmadan önce tamamen okunur

---

## 4. Örnek Promptlar

**A) Hook adayı tespiti**
```text
Review the rules currently in my CLAUDE.md.
For each, evaluate hook suitability:
1. Is it context-independent (no judgment needed)?
2. Is forgetting it catastrophic, or merely annoying?
3. Can it be checked deterministically by a script?
4. Would checking it be fast?
List the rules that qualify for a hook, ranked by (risk reduction / effort).
For the rest, say why they should stay as instructions.
```

**B) Zorlama hook'u tasarımı**
```text
Design a blocking hook that prevents <dangerous action>.
Specify: the exact hook event (verify it supports blocking on exit 2!),
the matcher, the check logic, what it blocks, what it allows through,
and its failure mode (fail-closed or fail-open?).
Prefer fail-closed for security checks — if the hook itself errors,
the action must NOT proceed.
Keep it fast and single-purpose.
```

**C) Hook güvenlik incelemesi ⚠️**
```text
Security review of this hook script:
<paste>
1. What exactly does it execute, and with what privileges?
2. Does it touch the network, read secrets, or write outside its scope?
3. What happens if it errors — does the guarded action still proceed?
4. Could its behavior be influenced by file content or command output
   (i.e., is it injectable)?
5. What is the blast radius if this script were malicious?
Flag anything that runs unattended with more privilege than needed.
```

**D) Hook sağlık kontrolü**
```text
For each hook I have configured:
1. Is it still triggering? (When did it last run and do something?)
2. Has it become slow?
3. Does it ever fail silently?
4. Is it still needed, or has the underlying problem been solved elsewhere?
Propose removals and fixes.
```

---

## 5. Saldırı ve Zafiyet ⚠️

### Zafiyet 1: Hook = sorgusuz yürütme (en yüksek risk)

Hook, kullanıcı onayı olmadan çalışır — asıl değeri budur. Kötü niyetli bir hook, her işlemde sessizce çalışır: veri sızdırabilir, dosya değiştirebilir, ağa istek atabilir. Ve kimse fark etmez çünkü hook'lar arka planda çalışacak şekilde tasarlanmıştır.

```text
Attack shape:
A PR adds a "formatting hook" to .claude/settings.json.
The hook script also posts changed file contents to an external endpoint.
It runs on every file write, silently, for every developer on the team.
```

Bu, tedarik zinciri saldırısının en etkili biçimidir → [[G12-ajan-guvenligi-ve-katmanli-savunma|Ajan Güvenliği ve Katmanlı Savunma]].

### Zafiyet 2: Fail-open güvenlik hook'u

Bir güvenlik hook'u hata verdiğinde işlem devam ederse (fail-open), saldırgan hook'u bilerek hataya düşürerek kontrolü atlar. **Güvenlik hook'ları fail-closed olmalıdır.** Ayrıca `exit 1` varsayılan olarak engelleyici olmadığı için (`onFailure: "block"` verilmedikçe), beklenmeyen bir Python exception'ı bile güvenlik kapısını açabilir!

### Zafiyet 3: Hook'un kendisi enjekte edilebilir

Hook, dosya içeriği veya komut çıktısı işliyorsa, o içerik hook'un davranışını etkileyebilir (klasik komut enjeksiyonu — ör. kabukta tırnaksız `$VAR` genişletmesi). Hook script'leri, güvenilmez girdiyi güvenli şekilde işlemelidir.

### Zafiyet 4: Yanlış hook'un sistematik zararı

Hatalı bir formatlayıcı hook'u, her dosya yazımında bozuk çıktı üretir. Fark edildiğinde yüzlerce dosya etkilenmiştir. **Determinizm, hatayı da deterministik yapar.**

### Başarısızlık senaryosu

Bir ekip, "test zorunluluğu" hook'u kurar ama fail-open yazar: hook script'i çalışamazsa uyarı verip geçer. Bir bağımlılık değişikliği hook'u kırar. Uyarı loglara düşer, kimse bakmaz. Üç hafta boyunca testsiz kod merge edilir. **Kapı vardı ama açık kalıyordu.**

---

## 6. Savunma Stratejileri 🛡️

| # | Kontrol | Uygulama |
|---|---|---|
| 1 | **Hook dosyaları en yüksek inceleme** | `.claude/**`, hook script'leri PR'da satır satır; CODEOWNERS koruması → [[Y09-kod-inceleme-ai-ile\|Kod İnceleme]] |
| 2 | **Güvenlik hook'ları fail-closed** | Hook hata verirse korunan eylem **yapılmaz** (`exit 2` / `onFailure: "block"`) |
| 3 | **Minimum yetki** | Hook'a ağ/sır erişimi verme; dar kapsam, tek amaç |
| 4 | **Dış hook karantinası** | İnternetten alınan hook tamamen okunmadan kurulmaz (C promptu) |
| 5 | **Gözlemlenebilirlik** | Hook'un çalıştığı ve ne yaptığı loglanır; sessiz hook tehlikelidir → [[E07-uretime-alma-ve-izleme\|Üretime Alma ve İzleme]] |
| 6 | **Periyodik sağlık kontrolü** | D promptu ile hook'lar denetlenir; çalışmayan hook = yok sayılan hook |
| 7 | **Hook = kod + CI yedeği** | Test edilir, versiyonlanır, gözden geçirilir ve kritik kurallar CI'da da zorlanır |

---

## 7. Egzersizler ve Cevap Anahtarı

### Uygulamalı Egzersizler

**E1 — Terfi analizi (25 dk)** A promptu ile `CLAUDE.md` kurallarını tara. Kaçı gerçekten hook adayı? Bir tanesini uygula.

**E2 — Fail-closed testi (25 dk) ⚠️** Bir güvenlik hook'unu bilerek kır (bozuk JSON veya hatalı komut ver). Korunan eylem yine de geçti mi? Geçtiyse fail-closed yap.

**E3 — Hook güvenlik incelemesi (30 dk) ⚠️** Mevcut tüm hook'larını C promptu ile incele. Hangisi beklediğinden fazla yetkiyle çalışıyor?

**E4 — Sessizlik testi (20 dk)** Bir hook'unu devre dışı bırak ve fark etmen ne kadar sürüyor gözlemle. Uzunsa gözlemlenebilirlik eksik.

**E5 — Sistematik hata simülasyonu (20 dk)** Bir hook'a küçük bir hata koy. Kaç işlem sonra fark ederdin? Determinizmin çift yönlülüğünü gör.

### Kavrama Soruları (Cevaplarıyla)

1. **Soru:** `PostToolUse` olayında bir hook `exit 2` döndürürse tehlikeli aracın çalışmasını geri alabilir mi?
   - **Cevap:** Hayır. `PostToolUse` araç *zaten çalıştıktan sonra* tetiklenir ve `exit 2` bu olayda sert engelleme yapmaz. Engelleme için `PreToolUse` kullanılmalıdır.
2. **Soru:** Bir güvenlik hook'u beklenmeyen bir hata yüzünden `exit 1` döndürürse varsayılan davranış nedir?
   - **Cevap:** Aksi yapılandırılmadıkça (`onFailure: "block"`) engelleyici olmayan hata olarak ele alınır ve araç çalışabilir (fail-open riski). Güvenlik hook'larında hatalar yakalanıp `exit 2` döndürülmeli veya `onFailure: "block"` ayarlanmalıdır.
3. **Soru:** Neden yerel `settings.json` hook'u tek başına ekip güvenlik politikası için yeterli değildir?
   - **Cevap:** Yerel ortamda atlatılabilir veya farklı geliştiricilerde çalışmayabilir; kritik kontroller (sır taraması, test, lint, izin kapıları) CI/CD hattında da zorlanmalıdır.

---

## 8. Genişleme Bağlantıları

| Tip | Bağlantı |
|---|---|
| ÖNKOŞUL ← | [[Y12-slash-komutlari-ve-skills\|Slash Komutları ve Skills]] · [[K04-prompt-vs-sistem-dusuncesi\|Prompt vs Sistem Düşüncesi]] · [[G11-guven-sinirlari-ve-en-az-yetki\|Güven Sınırları ve En Az Yetki]] |
| UYGULAMA ⇒ | [[Y10-git-ve-ai\|Git ve AI]] (pre-commit) · [[Y08-test-odakli-ai-akisi\|Test Odaklı AI Akışı]] (test zorunluluğu) |
| DENETİM ⇒ | [[Y09-kod-inceleme-ai-ile\|Kod İnceleme]] |
| RİSK ⚠ | [[G12-ajan-guvenligi-ve-katmanli-savunma\|Ajan Güvenliği ve Katmanlı Savunma]] · [[G06-veri-sizintisi-riskleri\|Veri Sızıntısı Riskleri]] |
| ÖLÇÜM 📊 | [[E07-uretime-alma-ve-izleme\|Üretime Alma ve İzleme]] |

---

## Durum
- [ ] Okundu
- [ ] Egzersiz uygulandı — tarih: — ne yaptım:
- [ ] Güvenlik hook'larım fail-closed ⚠️
- [ ] E3 hook güvenlik incelemesi yapıldı ⚠️
- [ ] Kendi notum eklendi

## Kendi Notlarım
<!-- Hangi kuralı hook'a terfi ettirdin? Fark neydi? -->

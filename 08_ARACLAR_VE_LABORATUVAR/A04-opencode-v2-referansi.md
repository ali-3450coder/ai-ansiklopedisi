---
id: "A04"
baslik: "OpenCode V2 Kullanım ve Yapılandırma Referansı"
aliases:
  - "OpenCode V2 Referansı"
  - "OpenCode Kullanım Kılavuzu"
  - "@opencode/cli"
katman: "ARAC"
seviye: 2
tur: "referans"
durum: "aktif"
kritiklik: "standart"
onkosul:
  - "S02-teknik-dogruluk-ve-kaynak-disiplini"
  - "S03-model-surum-ve-protokol-referansi"
cerceve: "genel"
kaynak: []
son_dogrulama: "2026-12-22"
tags:
  - "ai/arac"
  - "ai/opencode"
  - "ai/mcp"
---

# OpenCode V2 Kullanım ve Yapılandırma Referansı

> **Doğrulama notu (2026-12-22):** OpenCode V2, resmî npm paketi **`@opencode/cli`** (eski v1 `opencode-ai` paketinin yerini almıştır), satır içi **`#variant`** model sözdizimi, **`"last matching rule wins"`** (son eşleşen kural kazanır) izin motoru ve `https://mcp.context7.com/mcp` uzak MCP uç noktasıyla **doğrulanmıştır**. Örnekler en az yetki ve sabit sürüm ilkelerine göre sertleştirilmiştir.
>
> Resmî dokümantasyon: [opencode.ai/v2/docs/](https://opencode.ai/v2/docs/)

---

## İçindekiler

1. [OpenCode Nedir?](#1-opencode-nedir)
2. [Mimari: İstemci–Sunucu Yapısı](#2-mimari-istemcisunucu-yapısı)
3. [Kurulum ve İlk Çalıştırma](#3-kurulum-ve-ilk-çalıştırma)
4. [Arayüz Kullanımı (TUI)](#4-arayüz-kullanımı-tui)
5. [Klavye Kısayolları (Keybinds)](#5-klavye-kısayolları-keybinds)
6. [Slash Komutları](#6-slash-komutları)
7. [`@` Bağlamı ve Dosya Ekleme](#7--bağlamı-ve-dosya-ekleme)
8. [Shell Modu (`!`)](#8-shell-modu-)
9. [Modeller](#9-modeller)
10. [Ajanlar (Agents)](#10-ajanlar-agents)
11. [Skills (Yetenekler)](#11-skills-yetenekler)
12. [Yapılandırma (Config)](#12-yapılandırma-config)
13. [MCP Sunucuları](#13-mcp-sunucuları)
14. [Pluginler](#14-pluginler)
15. [Permissions (İzinler)](#15-permissions-izinler)
16. [Sessions (Oturumlar)](#16-sessions-oturumlar)
17. [Snapshots (Anlık Görüntüler)](#17-snapshots-anlık-görüntüler)
18. [Komut Satırı Komutları](#18-komut-satırı-komutları)
19. [Web Arayüzü ve Uzaktan Erişim](#19-web-arayüzü-ve-uzaktan-erişim)
20. [ACP / Editör Entegrasyonu](#20-acp--editör-entegrasyonu)
21. [API, Client ve SDK](#21-api-client-ve-sdk)
22. [Sorun Giderme (Troubleshooting)](#22-sorun-giderme-troubleshooting)
23. [Faydalı İpuçları](#23-faydalı-ipuçları)

---

## 1. OpenCode Nedir?

OpenCode, terminalde çalışan yapay zekâ destekli bir **kodlama asistanı / açık kaynaklı ajandır**. Farklı model sağlayıcılarına (OpenAI, Anthropic, Google, OpenCode Console vb.) bağlanabilir, dosyalarınızı okuyup düzenleyebilir, komut çalıştırabilir ve sizin adınıza çok adımlı görevler yürütebilir.

Temel farkları:

- **İstediğiniz modelle** çalışır (`opencode models`).
- **Yereldir:** Dosyalarınız ve komutlarınız sizin makinenizde çalışır.
- **Genişletilebilir:** MCP sunucuları, pluginler, skills, commands ve özel ajanlar.
- **Otomasyon:** `opencode run` ile CI/CD ve betiklerde kullanılabilir.

---

## 2. Mimari: İstemci–Sunucu Yapısı

OpenCode iki parçadan oluşur:

```text
TUI / Web / CLI  ──►  Arka Plan Servisi  ──►  Modeller, araçlar, MCP
   (istemci)         (oturumlar, pluginler,
                      izinler, araç çalıştırma)
```

*(QC-06: Özgün kaynaktaki ayrışmış Unicode karakterli yazım `oturumlar` olarak düzeltildi.)*

```mermaid
flowchart LR
    C["İstemciler (TUI / Web / CLI)"] --> S["Arka Plan Servisi (oturumlar, izinler, araçlar)"]
    S --> M["Model Sağlayıcıları"]
    S --> T["Yerel Dosya / Kabuk Araçları"]
    S --> P["MCP Sunucuları ve Pluginler"]
```

- Arka plan servisi otomatik başlar.
- İstemci kapanırsa servis ve oturumlar yaşamaya devam eder.

```bash
opencode service status    # durum
opencode service restart   # yeniden başlat
opencode --standalone      # izole, özel sunucuyla çalıştır
```

---

## 3. Kurulum ve İlk Çalıştırma

*(Doğrulandı 2026-12-22: `@opencode/cli` eski `opencode-ai` paketinin yerini almıştır.)*

```bash
npm install --global @opencode/cli            # npm ile genel kurulum
# Alternatif doğrulanmış kurulum yolları:
# Güvenlik notu: borulu kurulum yerine önce betiği indir -> incele -> çalıştır:
# curl -fsSL https://opencode.ai/v2/install | bash
# brew install anomalyco/tap/opencode-v2
# bun install -g --trust @opencode/cli

opencode auth login                           # bir sağlayıcıya giriş yap
opencode                                      # interaktif TUI'yi aç
```

Güncelleme:

```bash
opencode upgrade
```

---

## 4. Arayüz Kullanımı (TUI)

Proje klasörünüzde `opencode` yazın ve `Enter`'a basarak mesaj gönderin.

| İşlem | Kısayol |
| --- | --- |
| Mesaj gönder | `Enter` |
| Yeni satır | `Shift+Enter`, `Ctrl+Enter`, `Alt+Enter` veya `Ctrl+J` |
| Çalışırken mesajınızı yönlendirme | `Enter` |
| Mesajı kuyruğa alma | `Ctrl+X`, sonra `Enter` |
| Dosya bağlama | Metin içinde `@` |
| Slash komutu | Metin içinde `/` |
| Shell modu | Boş satıra `!` |
| Komut paleti | `Ctrl+P` |

**Sekme (tab):** `Ctrl+Tab` / `Ctrl+Shift+Tab` geçiş, `Ctrl+X W` kapat, `Ctrl+Shift+T` son kapananı aç.

---

## 5. Klavye Kısayolları (Keybinds)

Leader tuşu varsayılan olarak **`Ctrl+X`**'tir.

| İşlem | Kısayol |
| --- | --- |
| Model seç | `Ctrl+X`, `M` |
| Ajan seç | `Ctrl+X`, `A` |
| Yeni oturum | `Ctrl+X`, `N` |
| Oturuma dön | `Ctrl+X`, `L` |
| Undo (geri al) | `Ctrl+X`, `U` |
| Redo (yinele) | `Ctrl+X`, `R` |
| Editörde düzenle | `Ctrl+X`, `E` |
| Ajan değiştir (döngü) | `Shift+Tab` |
| Son modeller arası | `F2` |

Tüm aksiyonlar için **`Ctrl+P`** komut paletini kullanın. Kısayolları `~/.config/opencode/cli.json` içindeki `keybinds` bölümünden değiştirebilirsiniz (komut kimlikleri için resmî keybinds dokümanına bakın — varsayım yapmayın).

---

## 6. Slash Komutları

`/` yazarak komut listesini açın, yazdıkça filtreleyin, `Enter` ile çalıştırın:

| Komut | Açıklama |
| --- | --- |
| `/new` | Yeni oturum |
| `/sessions` | Oturumlar arasında geçiş |
| `/models` | Model seç |
| `/agents` | Ajan seç |
| `/undo` / `/redo` | Geri al / yinele |
| `/editor` | Mesajı dış editörde düzenle |
| `/btw <soru>` | Konuşma hakkında kısa soru (ana konuşmaya eklenmez) |
| `/mcps` | MCP sunucularını görüntüle / giriş yap |

---

## 7. `@` Bağlamı ve Dosya Ekleme

```text
Review @src/auth.ts for error handling problems
Explain @src/auth.ts#20-45
```

`@` yazarak dosya araması açılır; seçtiğiniz dosya mesaja eklenir. Sonuna `#satır` veya `#başlangıç-bitiş` ekleyebilirsiniz.

---

## 8. Shell Modu (`!`)

Boş istem satırına `!` yazın, komut verin, `Enter` ile çalıştırın. `Esc` iptal eder.

```text
!git status
```

Komut çıktısı oturumda kalır ve model tarafından görülebilir. *(Dikkat: hassas çıktı üreten komutları `!` ile çalıştırmadan önce ortam değişkenlerini/sırları maskeleyin.)*

---

## 9. Modeller

```bash
opencode models          # mevcut modelleri listele
```

Seçim yolları:

- TUI içinde `Ctrl+X M` veya `/models`
- `/` ile `provider/model` biçimi, satır içi varyant ile:
  - Güncel örnek (2026-12-22): `anthropic/claude-sonnet-5-5#high`
  - Yapısal olarak geçerli önceki sürüm örneği: `anthropic/claude-sonnet-4-5#high` *(v1'de `--variant high` biçimiydi)*
- Config içinde: `"model": "provider/model"`

`F2` ile son kullanılan modeller arasında döngü yapabilirsiniz.

---

## 10. Ajanlar (Agents)

Ajan = **sistem promptu + model + izinlerden** oluşan profil.

**Yerleşik ajanlar:**

| Ajan | Mod | Görev |
| --- | --- | --- |
| `build` | `primary` | Varsayılan kodlama ajanı; dosya/komut araçları varsayılan açık |
| `plan` | `primary` | Salt planlama; normal dosyaları düzenlemez |
| `general` | `subagent` | Araştırma ve çok adımlı işler |
| `explore` | `subagent` | Web/kod arama, dosya okuyabilir ama düzenlemez |

**Özel ajan ekleme** — Markdown dosyası (`.opencode/agents/reviewer.md`):

```markdown
---
description: Reviews changes for correctness
mode: subagent
model: anthropic/claude-sonnet-4-5#high
permissions:
  - action: edit
    resource: "*"
    effect: deny
---

Review the current changes. List findings in severity order.
```

Kullanım: `Use the reviewer subagent to review my current changes.`

**Modlar:** `primary` (ana ajan), `subagent` (yalnızca alt görev), `all` (ikisi de).

Config ile de tanımlanabilir:

```jsonc
{
  "default_agent": "writer",
  "agents": {
    "writer": { "mode": "primary" }
  }
}
```

Ajan konumları:

```text
~/.config/opencode/agents/<isim>.md   (global)
.opencode/agents/<isim>.md            (proje)
```

---

## 11. Skills (Yetenekler)

Skill, belirli bir görev için tekrar kullanılabilir talimat paketi sağlar. Ajan, ilgili gördüğünde `skill` aracıyla yükler.

**Oluşturma:**

```text
.opencode/skills/
└── git-release/
    ├── SKILL.md
    ├── scripts/
    │   └── changelog.ts
    └── references/
        └── release-policy.md
```

```markdown
---
name: Git Release
description: Prepare release notes, version bumps, and GitHub releases
---

## Workflow
1. Read `references/release-policy.md`.
2. Summarize merged changes.
3. Propose the version bump before changing files.
```

- ID, dosya yolundan türetilir: `git-release/SKILL.md` → `git-release`
- Model yalnızca `id`, `name`, `description` alanlarını görür; gövdeyi yükleme zamanında okur.
- Kendiniz yüklemek için promptta `@skill-id` kullanabilirsiniz.

**Keşif konumları (öncelik sırasıyla):**

1. Yerleşik skiller
2. `~/.claude/skills` ve `.claude/skills`
3. `~/.agents/skills` ve `.agents/skills`
4. `~/.config/opencode/skills`
5. Proje `.opencode/skills`
6. Config'deki açık `skills` girişleri

**Ek kaynak ekleme:**

```jsonc
{
  "skills": [
    "./team-skills",
    "~/shared/opencode-skills"
    // Uzak URL üzerinden skill yüklemeyi yalnızca denetlenmiş/imzalı
    // ve güvenilen iç depolar için kullanın (SEC-02 uyarısını okuyun!):
    // "https://example.com/opencode/skills/"
  ]
}
```

> **Güvenlik düzeltmesi (SEC-02 — Uzak skill tedarik zinciri + varsayılan `"ask"`):**
> 1. Uzak bir HTTP/HTTPS URL'sinden otomatik skill çekmek; **tedarik zinciri zehirlenmesi** ve **dolaylı prompt injection** (`LLM01` / `LLM03`) riski taşır. Sunucu ele geçirilir veya içerik değiştirilirse tüm ajan oturumlarına gizli talimat enjekte edilebilir.
> 2. Özgün kaynaktaki `{ "action": "skill", "resource": "*", "effect": "allow" }` kuralı **aşırı geniştir**. OpenCode'da *"son eşleşen kural kazanır"* kuralı gereği **varsayılan `"ask"`** olmalı; yalnızca elle incelediğiniz belirli güvenilir skill'lere `"allow"` verilmelidir:

```jsonc
{
  "permissions": [
    { "action": "skill", "resource": "*", "effect": "ask" },
    { "action": "skill", "resource": "git-release", "effect": "allow" },
    { "action": "skill", "resource": "experimental-*", "effect": "ask" }
  ]
}
```

- `allow`: otomatik yükle
- `ask`: yüklemeden önce sor *(varsayılan öneri)*
- `deny`: listede gizle ve yüklemeyi reddet

---

## 12. Yapılandırma (Config)

OpenCode yapılandırması JSON/JSONC biçimindedir. Şeması editörde otomatik tamamlama sağlar:

```jsonc
{
  "$schema": "https://opencode.ai/config.json"
}
```

**Konumlar:**

| Kapsam | Yol |
| --- | --- |
| Global | `~/.config/opencode/opencode.json(c)` |
| Proje | `opencode.json(c)` veya `.opencode/opencode.json(c)` |

OpenCode, bulunduğunuz dizinden köke kadar tüm üst dizinlerdeki config'leri birleştirir. `.opencode` config'leri doğrudan config'leri geçersiz kılar; global config en düşük önceliğe sahiptir.

**Sık kullanılan alanlar:**

```jsonc
{
  "model": "anthropic/claude-sonnet-4-5",
  "default_agent": "build",
  "permissions": [ ],
  "agents": { },
  "commands": { },
  "plugins": [ ],
  "providers": { },
  "mcp": { },
  "skills": [ ],
  "instructions": [ ],
  "references": [ ],
  "formatter": { },
  "lsp": { }
}
```

> **Not:** TUI/terminal tercihleri (tema, keybinds, depolama) `cli.json` içinde yaşar; proje config'ine girmez. *(QC-06: `teminal` → `terminal` olarak düzeltildi.)*

---

## 13. MCP Sunucuları

MCP (Model Context Protocol), harici araç ve veri kaynaklarını OpenCode'a bağlar.

```bash
opencode mcp list

# Doğrulanmış uzak salt-okuma dokümantasyon MCP uç noktası (Upstash Context7):
opencode mcp add context7 --url https://mcp.context7.com/mcp

# Uzak sunucu kimlik doğrulaması:
opencode mcp auth sentry
```

> **Güvenlik düzeltmesi (SEC-08 — `npx -y` global/unpinned MCP kaldırıldı!):**
> Özgün kaynaktaki `opencode mcp add everything --global -- npx -y @modelcontextprotocol/server-everything` örneği **iki ciddi risk** taşır:
> 1. **`npx -y` (sürüm sabitlenmemiş otomatik indirme):** Her başlatmada veya güncellemede npm'den en son sürümü sessizce indirip çalıştırır; tipoyazım (*typosquatting*) veya ele geçirilmiş sürüm saldırısına açıktır.
> 2. **`@modelcontextprotocol/server-everything`:** Test amaçlı geniş yetenekli bir referans sunucusudur; üretim/günlük projede küresel (`--global`) olarak bağlanması gereksiz saldırı yüzeyi yaratır.
>
> **Güvenli alternatif — Sürüm sabitlenmiş (pinned) yerel, salt-okunur MCP örneği:**
> Önce paketi izole proje/dizin içinde tam sürüm ve kilit dosyasıyla (`package-lock.json` / `npm ci`) kurun, ardından **proje kapsamında** ve yalnızca salt-okunur dizine bağlayın:

```bash
# 1. Güvenli yerel kurulum (örnek sürüm yer tutucudur — gerçek doğrulanmış sürümü kilitleyin):
#    npm install --save-exact @modelcontextprotocol/server-filesystem@<DOGRULANMIS_SURUM>
# 2. Yalnızca salt-okuma amaçlı, izin verilen tek klasörle ekle (proje kapsamı):
opencode mcp add docs-ro -- ./node_modules/.bin/mcp-server-filesystem ./docs
```

- Uzak sunucular varsayılan olarak OAuth kullanır; giriş gerekirse TUI'da `/mcps` → sunucu seç → `sign in`.
- API anahtarı gerekirse `opencode.json` içinde **`{env:MCP_API_KEY}`** gibi ortam değişkeni kullanın; gizli anahtarı config dosyasına **asla** düz metin yazmayın.

---

## 14. Pluginler

Pluginler araç, dönüşüm (*transform*), olay ve TUI genişletmeleri ekler. *(Üçüncü taraf pluginler tam yerel kod çalıştırma yetkisine sahip olabileceğinden kaynak kodunu ve sürümünü yüklemeden önce inceleyin.)*

```bash
opencode plugin list
opencode plugin add @example/opencode-tui
opencode plugin update
opencode plugin remove @example/opencode-tui
```

Ayrıntılı geliştirme için: [opencode.ai/v2/docs/build/plugins](https://opencode.ai/v2/docs/build/plugins)

---

## 15. Permissions (İzinler)

Araç kullanımını kurallarla yönetirsiniz. **Doğrulandı (2026-12-22): "Last matching rule wins" (son eşleşen kural kazanır)** — bu nedenle **geniş kuralları başa, özel istisnaları sona** yazın!

```jsonc
{
  "permissions": [
    { "action": "shell", "resource": "*", "effect": "ask" },
    { "action": "shell", "resource": "git push *", "effect": "ask" },
    { "action": "edit", "resource": "src/**", "effect": "allow" },
    { "action": "read", "resource": ".env", "effect": "deny" },
    { "action": "read", "resource": ".env.*", "effect": "deny" }
  ]
}
```

Etkiler: `allow`, `ask`, `deny`. Ajan bazında da aynı kurallar tanımlanabilir. *(Not: Tıpkı Claude Code'da olduğu gibi `read` deny kuralı tek başına `shell` üzerinden dolaylı okumayı engellemez; en az ayrıcalık ve ortam ayrımı şarttır.)*

---

## 16. Sessions (Oturumlar)

```bash
opencode session list
opencode session delete ses_9c1b08
opencode session export ses_4f2a1c
opencode session export ses_4f2a1c --sanitize   # hassas verileri temizle
opencode session import session.json
```

TUI'da: `Ctrl+X N` yeni, `Ctrl+X L` mevcutlara dön, `Ctrl+O` son oturum ve projeler.

---

## 17. Snapshots (Anlık Görüntüler)

OpenCode, dosya değişikliklerini geri alabilmeniz için anlık görüntüler (*snapshots*) alır. Undo/redo geçmişi bu mekanizma üzerinden çalışır. *(Yine de büyük yeniden düzenlemeler öncesi temiz bir Git dalında çalışmak en sağlam güvencedir.)*

---

## 18. Komut Satırı Komutları

| Komut | Açıklama |
| --- | --- |
| `opencode` | TUI başlat |
| `opencode run "…"` | Tek seferlik çalıştır (CI/betik) |
| `opencode mini` | Minimal arayüz |
| `opencode session …` | Oturum yönetimi |
| `opencode auth …` | Sağlayıcı girişi |
| `opencode models` | Modelleri listele |
| `opencode mcp …` | MCP sunucuları |
| `opencode plugin …` | Plugin yönetimi |
| `opencode stats` | Kullanım istatistikleri |
| `opencode serve` | API + web sunucusu |
| `opencode pair` | Tarayıcı/uygulama eşleştirme (QR) |
| `opencode service …` | Arka plan servisini yönet |
| `opencode reload` | Config'i yeniden yükle |
| `opencode api …` | Çalışan sunucuya istek |
| `opencode acp` | Editör entegrasyonu (ACP) |
| `opencode debug …` | Hata ayıklama |
| `opencode upgrade` | Güncelle |
| `opencode uninstall` | Kaldır |

Örnekler:

```bash
opencode run --standalone --model anthropic/claude-sonnet-4-5 "Review this repository"
opencode run --format json "List the TODO comments"
opencode run --file src/a.ts --file src/b.ts "Review these"
opencode run --agent build "Fix the failing test"
```

---

## 19. Web Arayüzü ve Uzaktan Erişim

*(SEC-01 Güvenlik Düzeltmesi — Varsayılan loopback bağlama!)*

```bash
opencode serve                                # varsayılan sunucu + web arayüzü
opencode serve --hostname 127.0.0.1 --port 4096   # GÜVENLİ: yalnızca yerel makine (loopback)
opencode pair                                 # QR kod ile tarayıcı/uygulama eşleştirme
```

> **KRİTİK GÜVENLİK UYARISI (SEC-01 — `0.0.0.0` ile ağa açma!):**
> Özgün kaynakta gösterilen `opencode serve --hostname 0.0.0.0 --port 4096` komutu, servisi **tüm ağ arayüzlerine** (yerel Wi-Fi, kurumsal LAN veya açık internete) bağlar. Kimlik doğrulama ve TLS olmadan bu sunucuya erişen herhangi biri kodlarınıza, sırlarınıza ve makinenizde komut çalıştırma yetkisine ulaşabilir!
>
> **Güvenli uzaktan erişim yöntemleri:**
> 1. Sunucuyu her zaman **`127.0.0.1`** üzerinde başlatın.
> 2. Uzaktan erişim gerekiyorsa **SSH port yönlendirme** (`ssh -L 4096:127.0.0.1:4096 kullanici@sunucu`), **WireGuard/VPN** veya **kimlik doğrulamalı + TLS'li ters proxy** kullanın.
> 3. Gerçekten `0.0.0.0` gerekiyorsa güvenlik duvarı (firewall) ile yalnızca güvenilen IP'lere izin verin ve güçlü kimlik doğrulama katmanını zorunlu kılın.

---

## 20. ACP / Editör Entegrasyonu

```bash
opencode acp
```

Agent Client Protocol (ACP) ile editörleriniz (ör. VS Code eklentileri) OpenCode'a bağlanabilir.

---

## 21. API, Client ve SDK

Sunucunun HTTP API'si vardır:

```bash
opencode api GET /api/session
opencode api session.create --data '{"title": "New session"}'
```

- OpenAPI dokümanı: çalışan sunucuda `/openapi.json`
- JS istemci: `@opencode/client`
- Uygulamaya gömmek için: SDK (`opencode` paketi)

---

## 22. Sorun Giderme (Troubleshooting)

1. `opencode service status` — servis sağlıklı mı?
2. `opencode api GET /api/info` — API çalışıyor mu?
3. `opencode --standalone` — izole **deneyerek** paylaşılan servis sorununu ayırın. *(QC-06: `deniyerek` → `deneyerek` düzeltildi.)*
4. Log dosyası: `~/.local/share/opencode/log/opencode.log`
   - `role=cli` → istemci başlangıcı
   - `role=server` → oturumlar, sağlayıcılar, pluginler
5. Ayrıntı için: `OPENCODE_LOG_LEVEL=DEBUG opencode`
6. Config kaynaklarını görmek için: `opencode debug config`
7. Yolları görmek için: `opencode debug paths`

> Veritabanını silmeyin/değiştirmeyin; sorun üretmeden önce yedek alın.

---

## 23. Faydalı İpuçları

- **Plan önce, kod sonra:** `plan` ajanıyla mimariyi konuşun, sonra `build`'e geçin.
- **Küçük ve net görevler:** `"src/auth.ts içinde token süresini 15 dakika yapmak için gerekenleri listele, dokunma"` → onay verince uygula.
- **`@` ile bağlam taşıyın**, alakasız dosya vermekten kaçının.
- **`/btw`** ile yan soru sorun; ana konuşmayı kirletmez.
- **Skills** ile sık tekrarlanan iş akışlarınızı (release, review, test) sabitleyin.
- **İzin kuralları** ile hassas işlemleri (`git push`, `.env` okuma, dış skill yükleme) `ask` veya `deny` yapın.
- **Snapshots + undo** sayesinde kontrollü deneyin; `Ctrl+X U` kurtarıcıdır.
- **CI'da `opencode run --standalone`** kullanın ve API anahtarını gizli ortam değişkeni (*secret*) olarak geçin.

---

## Kaynaklar

- Resmî dokümantasyon: [opencode.ai/v2/docs/](https://opencode.ai/v2/docs/)
- Makine okunabilir indeks: [opencode.ai/v2/llms.txt](https://opencode.ai/v2/llms.txt)
- V1 → V2 geçiş kılavuzu: [opencode.ai/v2/docs/migrate-v1/](https://opencode.ai/v2/docs/migrate-v1/)
- Context7 MCP dokümantasyonu: `https://mcp.context7.com/mcp`

---

## Kavrama Alıştırmaları

1. **Soru:** OpenCode V2 izin listesinde sırayla (1) `{ "action": "skill", "resource": "*", "effect": "allow" }` ve (2) `{ "action": "skill", "resource": "experimental-*", "effect": "ask" }` yazarsanız, `experimental-foo` skill'i çağrıldığında ne olur? Kural sırasını güvenli hâle getirmek için ne değişmelidir?
2. **Soru:** `opencode serve --hostname 0.0.0.0 --port 4096` komutunun temel riski nedir? Güvenli alternatif nedir?
3. **Soru:** `npx -y @modelcontextprotocol/server-everything` ile MCP eklemek neden anti-pattern sayılır?

<details>
<summary>Cevap Anahtarı</summary>

1. OpenCode V2 **"son eşleşen kural kazanır"** ilkesini kullanır; bu yüzden `experimental-foo` için `ask` çalışır. Ancak başa `"*" → "allow"` yazmak bilinmeyen tüm yeni skill'lere otomatik izin vererek risk doğurur. Güvenli sıralama: önce `{ "resource": "*", "effect": "ask" }`, ardından yalnızca elle denetlenmiş belirli skill adları için `"allow"`.
2. Servis kimlik doğrulama/TLS olmadan tüm ağ arayüzlerine açılır; aynı ağdaki (veya port yönlendirildiyse internetteki) saldırganlar kodlarınıza erişebilir ve komut çalıştırabilir. Güvenli alternatif: `--hostname 127.0.0.1` ile yalnızca loopback'e bağlayıp uzaktan erişim için SSH tüneli, VPN veya kimlik doğrulamalı TLS ters proxy kullanmaktır.
3. `npx -y` sürüm sabitlemeden uzaktan en güncel paketi otomatik indirip çalıştırır (tedarik zinciri riski) ve `server-everything` geniş test araçları sunarak gereksiz saldırı yüzeyi açar. Sürüm sabitlenmiş yerel, salt-okunur ve dar kapsamlı MCP sunucusu tercih edilmelidir.

</details>

---

## İlgili Notlar

- [[A01-claude-code-yapilandirma-ve-hooks|Claude Code Yapılandırma ve Hooks]]
- [[A03-ai-arac-katalogu-ve-secim-rehberi|AI Araç Kataloğu ve Seçim Rehberi]]
- [[A05-antigravity-yerel-referansi|Antigravity (Anti) Yerel Referansı]]

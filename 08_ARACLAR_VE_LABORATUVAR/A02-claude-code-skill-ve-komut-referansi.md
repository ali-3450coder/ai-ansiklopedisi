---
id: "A02"
baslik: "Claude Code Skill ve Komut Referansı"
aliases:
  - "Claude Code Skill Rehberi"
  - "Claude Code Slash Komutları"
katman: "ARAC"
seviye: 2
tur: "referans"
durum: "aktif"
kritiklik: "standart"
onkosul:
  - "A01-claude-code-yapilandirma-ve-hooks"
cerceve: "genel"
kaynak: []
son_dogrulama: "2026-12-22"
tags:
  - "ai/arac"
  - "ai/claude-code"
  - "ai/skill"
---

# Claude Code Skill ve Komut Referansı

> **Amaç:** Claude Code içindeki yerleşik (built-in) slash komutlarını doğrulanmış durumlarıyla tanımak ve projeye özgü, yeniden kullanılabilir özel komut/skill şablonlarını güvenli biçimde yazmak.

> **Doğrulama notu (2026-12-22):** Yerleşik olarak anılan komutlar resmî dokümantasyona karşı denetlenmiştir. **`/run` yerleşik bir slash komutu değildir**; **`/schedule`** ise CLI genelinde kesinleştirilememiştir (`doğrulama gerekli`). Ayrıca `commands/*.md` dosyaları ile `skills/<ad>/SKILL.md` paketleri farklı dosya düzenleridir; kullandığınız Claude Code sürümündeki keşif kurallarını doğrulayın.

---

## 1. Skill Nedir?

**Skill**, Claude Code içinde `/komut-adi` biçiminde çağrılan hazır talimat setidir. En basit hâliyle bir Markdown (`.md`) dosyasından oluşur; dosyanın gövdesi Claude'a gönderilen yapılandırılmış prompttur.

- **Hazır (built-in) skill'ler:** Anthropic tarafından sağlanır ve doğrudan çağrılabilir.
- **Özel skill'ler / komutlar:** Kendi projenizin kurallarını, inceleme kontrol listelerini ve iş akışlarını kodlamak için yazılır.

---

## 2. Yerleşik Komutlar — Doğrulanmış Durum Tablosu

| Komut | Durum (2026-12-22) | Özet İşlev |
| --- | --- | --- |
| `/deep-research` | **Doğrulandı** | Çok açılı web araştırması ve kaynaklı rapor |
| `/code-review` (alias `/review`) | **Doğrulandı** | Branch/PR diff incelemesi (`ultra`, `--comment`, `--fix`) |
| `/security-review` | `doğrulama gerekli` | OWASP Top 10, auth, XSS, SQL injection odaklı tarama |
| `/run` | **YANLIŞ — YOK** | Yerleşik `/run` komutu **yoktur** (doğal dil, `!` öneki veya özel skill kullanın) |
| `/verify` | **Doğrulandı** | Uygulamayı derleyip/çalıştırarak değişikliği doğrulama |
| `/simplify` | **Doğrulandı** | Değişen kodda temizlik, sadeleştirme ve tekrar giderme |
| `/update-config` | `doğrulama gerekli` | `settings.json` yapılandırma yardımcısı |
| `/keybindings-help` | `doğrulama gerekli` | `~/.claude/keybindings.json` kısayol yardımcısı |
| `/loop` (alias `/proactive`) | **Doğrulandı** | Belirli aralıklarla istem/bakım rutini tekrarlama |
| `/schedule` | `doğrulama gerekli` | Zamanlanmış görevler/Routines mevcut; `/schedule` slash adı netleşmedi |
| `/init` | `doğrulama gerekli` | Proje kökünde `CLAUDE.md` oluşturma |
| `/claude-api` | **Doğrulandı** | Claude API / Agent SDK dokümantasyonunu bağlama yükleme |

---

## 3. Komut Ayrıntıları ve Güvenli Kullanım

### `/deep-research` *(Doğrulandı)*
Web'i paralel tarar, kaynaklar getirir, bulguları çapraz doğrular ve alıntılı rapor üretir. Konu yeterince spesifik değilse netleştirici soru (*clarifying question*) sorar.

```text
/deep-research PHP 8.2 fiber vs geleneksel async karşılaştırması
```

---

### `/code-review` *(Doğrulandı — alias: `/review`)*
Mevcut dal (branch) farkını (`diff`) inceler. Efor seviyesi ve eylem parametresi alır:

| Parametre | Açıklama |
| --- | --- |
| `low` / `medium` | Az sayıda, yüksek güvenli bulgu |
| `high` / `max` | Geniş kapsam, belirsiz/kenar durum bulguları dahil |
| `ultra` | Bulut sandbox ortamında çok ajanlı derin inceleme (`/ultrareview`) |
| `--comment` | Bulguları PR yorumu olarak bırakır |
| `--fix` | Bulguları otomatik olarak koda uygular |

```text
/code-review high
/code-review ultra --fix
```

> **Güvenlik düzeltmesi (SEC-07 — `--fix` öncesi güvenlik ağı):** `--fix` bayrağı kodu doğrudan değiştirir. Çalıştırmadan önce:
> 1. Temiz bir Git dalında/çalışma ağacında (`git status`) olduğunuzdan emin olun.
> 2. Önce `--fix` **olmadan** bulguları okuyup inceleyin veya değişiklik sonrasında mutlaka `git diff` incelemesi ve test koşumu yapın.
> 3. Kritik kimlik doğrulama/yetkilendirme veya ödeme mantığında kör otomatik yama uygulamayın.

---

### `/security-review` *(doğrulama gerekli — sürüm/eklenti kapsamını kontrol edin)*
Dal üzerindeki değişiklikleri OWASP Top 10, kimlik doğrulama (auth) hataları, XSS ve SQL injection açısından tarar.

```text
/security-review
```

---

### `/run` — **DÜZELTME: Yerleşik Komut YOKTUR**
> **Yanlış iddia düzeltmesi (2026-12-22):** Özgün yerel kaynakta `/run` *"projeyi tespit edip başlatır (PHP sunucu, CLI, tarayıcı vb.), ekran görüntüsü veya çıktıyla raporlar"* şeklinde yerleşik bir komut olarak yazılmıştır. Resmî Claude Code komut doğrulamasına göre **`/run` adında yerleşik bir slash komutu yoktur.**
>
> **Doğru alternatifler:**
> - Doğrudan doğal dil istemi: *"Bu projeyi başlat ve hata çıktısını raporla."*
> - Kabuk öneki: `!npm run dev` veya `!pytest`
> - Kendi özel skill'iniz: `.claude/skills/run/SKILL.md` veya `.claude/commands/run.md`

---

### `/verify` *(Doğrulandı)*
Belirli bir değişikliğin beklenen davranışı üretip üretmediğini uygulamayı derleyip/açarak ve sonucu gözlemleyerek doğrular.

```text
/verify
```

---

### `/simplify` *(Doğrulandı)*
Değiştirilen kodda tekrar (DRY ihlali), gereksiz soyutlama ve verimsizlik arar; kodu sadeleştirir. **Hata bulma odaklı değildir** — mantıksal/güvenlik hataları için `/code-review` kullanın.

```text
/simplify
```

---

### `/update-config` *(doğrulama gerekli)*
`settings.json` üzerinden Claude Code'u yapılandırır: hook, izin ve ortam değişkeni ayarları. *"Her X olduğunda Y yap"* türündeki otomasyonlar hafızayla değil, deterministik hook ile sağlanır (bkz. [[A01-claude-code-yapilandirma-ve-hooks|Claude Code Yapılandırma ve Hooks]]).

> **Güvenlik düzeltmesi (SEC-07 — Aşırı geniş `npm` izni anti-pattern!):** Özgün kaynaktaki `/update-config npm komutlarına otomatik izin ver` örneği **tehlikelidir** (`npm install`, `npm exec` veya kötü niyetli `postinstall` betikleri üzerinden tedarik zinciri riski doğurur). Bunun yerine **yalnızca belirli, güvenli script'lere** izin verin:

```text
# YANLIŞ (aşırı geniş):
# /update-config npm komutlarına otomatik izin ver

# DOĞRU (dar izin — SEC-07):
/update-config yalnızca "Bash(npm run lint)", "Bash(npm run test)" ve "Bash(npm run build)" komutlarına izin ver
/update-config her git commit öncesinde güvenlik incelemesi hook'u çalıştır
```

---

### `/keybindings-help` *(doğrulama gerekli)*
`~/.claude/keybindings.json` üzerinden klavye kısayollarını düzenler, yeni kısayol ekler.

```text
/keybindings-help submit tuşunu ctrl+enter yap
```

---

### `/loop` *(Doğrulandı — alias: `/proactive`)*
Bir komutu veya bakım rutinini belirli zaman aralıklarında tekrarlar. Aralık belirtilmezse model kendi hızını ayarlar.

```text
/loop 5m /code-review
/loop 10m deploy durumunu kontrol et
```

---

### `/schedule` *(doğrulama gerekli)*
Özgün kaynakta *"Cron tabanlı uzak ajan zamanlar. Tekrar eden veya tek seferlik görevler için"* şeklinde açıklanmıştır. 2026-12-22 doğrulamasında **Zamanlanmış Görevler / Routines** (bulut/masaüstü) ve oturum içi **`/loop`** resmî olarak doğrulanmıştır; ancak `/schedule` ifadesinin tüm CLI sürümlerinde yerleşik bir slash komutu olduğu **kesinleştirilememiştir**.

```text
# Özgün kaynak örnekleri (yerleşik slash adı kurulu sürümde doğrulanmalıdır):
# /schedule her gece 02:00'de güvenlik taraması yap
# /schedule yarın 10:00'da test raporunu hazirla
```

---

### `/init` *(doğrulama gerekli)*
Proje kökünde `CLAUDE.md` oluşturur; mimariyi, teknoloji yığınını ve proje kurallarını belgeler.

```text
/init
```

---

### `/review` *(Doğrulandı — `/code-review` alias'ı)*
Bir pull request'i baştan sona inceler.

```text
/review
/review 42
```

---

### `/claude-api` *(Doğrulandı)*
Anthropic SDK uygulamaları geliştirir, hata ayıklar ve model sürüm geçişi yapar. Kod `anthropic` paketini içe aktarıyorsa otomatik olarak devreye girebilir; Claude API ve Agent SDK dokümantasyonunu bağlama yükler.

```text
/claude-api prompt caching nasıl eklerim
```

---

## 4. Kendi Skill'inizi ve Komutunuzu Nasıl Yazarsınız?

### Dosya Konumu

```text
.claude/
  commands/
    komut-adim.md          ← Proje düzeyinde (sadece bu proje)

~/.claude/
  commands/
    komut-adim.md          ← Kullanıcı düzeyinde (tüm projeler)

.claude/
  skills/
    komut-adim/
      SKILL.md             ← Modern paket düzeni (yardımcı betik/referans içerebilir)
```

Dosya adı (veya skill klasör adı), komutun adını belirler: `ornek-ozet.md` → `/ornek-ozet`.

### Temel Şablon

```markdown
Aşağıdaki görevi yap: $ARGUMENTS

[Buraya ne yapmasını istediğini yaz.]
[Ne kadar ayrıntılı olursa o kadar tutarlı davranır.]
```

`$ARGUMENTS`, komutu çağırırken yazılan her şeyi bu konuma taşır.  
Örnek: `/ornek-ozet bugün` → `$ARGUMENTS` = `bugün`.

### Argümansız Şablon

```markdown
[Sabit bir görev — hep aynı şeyi yap.]

Proje kuralları:
- PHP dosyaları snake_case kullanır
- Tüm açıklamalar ve kullanıcı çıktıları Türkçe olmalı
- Response::ok / Response::fail ile dön
```

### Adım Adım Şablon

```markdown
Aşağıdaki adımları sırayla takip et:

1. $ARGUMENTS ile ilgili dosyaları bul
2. İlgili endpoint'leri listele
3. Her endpoint için güvenlik kontrolü yap:
   - Prepared statement kullanılıyor mu?
   - `auth_required.php` include edilmiş mi?
4. Sorunları madde madde raporla
5. Düzeltme önerisini göster, değişiklik yapma
```

### Rol + Kural Şablonu *(SEC-11: Anonimleştirilmiş URL)*

```markdown
Sen bu projede kıdemli (senior) PHP geliştiricisin.
Proje: XAMPP + PHP 8.2 + MariaDB, URL: /ornek-randevu-sistemi/

Görev: $ARGUMENTS

Kurallar:
- Sadece `backend/` klasörünü etkile
- Değişiklik yapmadan önce ne değişeceğini açıkla
- SQL değişikliği varsa migration SQL'ini ayrıca göster
- Dosya, klasör, sütun ve URL adlarında ASCII karakterler kullan;
  açıklama ve dokümantasyon metinlerinde düzgün Türkçe kullan
```

> **Gizlilik/anonimleştirme notu (SEC-11):** Özgün kaynaktaki yerel proje yolu/URL adı kamuya açık ansiklopedi standardına uygun olarak `/ornek-randevu-sistemi/` yer tutucusuyla anonimleştirilmiştir.

> **QC-05 notu:** Özgün şablonda *"Türkçe karakter kullanma"* ifadesi genel bir kısıt gibi yazılmıştı. Mühendislik açısından doğru ayrım: **kod tanımlayıcıları, dosya/klasör adları, DB sütunları ve URL yollarında** ASCII uyumluluğu tercih edilebilir; **yorum, kullanıcı arayüzü ve dokümantasyonda** ise okunabilirlik için tam Türkçe karakterler kullanılmalıdır.

---

## 5. Gerçek Örnek — Proje İçi API Denetim Skill'i

**Dosya:** `.claude/commands/api-kontrol.md`

```markdown
Sen bu projenin backend API'sini denetleyen bir kod gözlemcisisin.

Kontrol edilecek endpoint: $ARGUMENTS
Proje yolu: backend/api/

Şu kontrolleri yap ve madde madde raporla:

1. `auth_required.php` include edilmiş mi? (`admin/` endpoint'lerinde zorunlu)
2. `Validator::check()` ile girdi doğrulama var mı?
3. Tüm sorgular prepared statement mı?
4. `Response::ok` / `Response::fail` / `Response::list` ile mi dönüyor?
5. Hassas veri (şifre, token) log'a yazılıyor mu?

Her madde için: `[TAMAM]` veya `[SORUN — açıklama]` formatında yaz.
Sorun bulursan düzeltme önerisini göster ama değişiklik yapma.
```

**Kullanım:**

```text
/api-kontrol admin/kayitlar.php
/api-kontrol public/durum.php
```

---

## 6. Skill Yazarken Dikkat Edilecekler ve Hızlı Referans

| Kural | Neden |
| --- | --- |
| `$ARGUMENTS` kullan | Skill'i farklı girdi ve hedeflerle tekrar kullanılabilir yapar |
| Rol tanımla | Claude'un ton, derinlik ve yetki sınırını belirler |
| Adım adım yaz | Tutarlı çıktı sağlar, kontrol maddelerinin atlanmasını önler |
| "Değişiklik yapma / onay al" ayrımını koy | İstenmeyen otomatik düzenlemeleri (oto-edit) önler |
| Proje özelinde kural ekle | Her projede mimari ve güvenlik standartlarına uygun davranılır |

| Konum | Kapsam |
| --- | --- |
| `.claude/commands/ad.md` | Sadece bu proje (klasik komut) |
| `~/.claude/commands/ad.md` | Tüm projeler (kullanıcı düzeyi) |
| `.claude/skills/ad/SKILL.md` | Modüler skill paketi (yardımcı dosya/betik destekli) |
| Dosya/klasör adı = komut adı | `api-kontrol.md` → `/api-kontrol` |
| `$ARGUMENTS` | Komutu çağırırken verilen argüman |

---

## 7. Kavrama Alıştırmaları

1. **Soru:** Bir geliştirici `/run` yazarak Claude Code'un projesini başlatmasını bekliyor ancak komut tanınmıyor. Neden ve hangi iki doğru alternatifi kullanmalı?
2. **Soru:** `/update-config npm komutlarına otomatik izin ver` ifadesi neden güvenlik açığı (tedarik zinciri riski) yaratır? Daha güvenli kural nasıl yazılır?
3. **Soru:** `/simplify` ile `/code-review` arasındaki temel amaç farkı nedir?

<details>
<summary>Cevap Anahtarı</summary>

1. Claude Code'da **`/run` adında yerleşik bir slash komutu yoktur.** Alternatifler: (a) doğrudan doğal dil istemi veya `!npm run dev` gibi kabuk öneki kullanmak, (b) `.claude/skills/run/SKILL.md` (veya `.claude/commands/run.md`) ile kendi özel komutunu tanımlamak.
2. Geniş `npm` izni; `npm exec`, keyfi paket kurulumu ve zararlı `postinstall` betikleri çalıştırabilen komutlara onay sormadan izin verir. Bunun yerine yalnızca belirli script'lere izin verilmelidir: `Bash(npm run lint)`, `Bash(npm run test)`, `Bash(npm run build)`.
3. `/simplify` değişen kodda tekrar, gereksiz soyutlama ve sadeleştirme fırsatlarını giderir; hata bulma odaklı değildir. Mantıksal ve güvenlik hataları için `/code-review` (veya güvenlik taraması) kullanılmalıdır.

</details>

---

## İlgili Notlar

- [[A01-claude-code-yapilandirma-ve-hooks|Claude Code Yapılandırma ve Hooks]]
- [[A03-ai-arac-katalogu-ve-secim-rehberi|AI Araç Kataloğu ve Seçim Rehberi]]
- [[V01-vaka-noteforge-full-stack-gelistirme|Vaka: NoteForge Full-Stack Geliştirme]]

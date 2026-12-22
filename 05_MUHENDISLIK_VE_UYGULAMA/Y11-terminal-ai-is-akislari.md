---
id: "Y11"
baslik: "Terminal + AI İş Akışları"
aliases:
  - "Terminal AI Workflows"
  - "Kabuk Çıktı Hijyeni ve Kuru Çalıştırma"
katman: "MUHENDISLIK"
seviye: 3
tur: "modul"
durum: "aktif"
kritiklik: "standart"
onkosul:
  - "Y04-arac-kullanimi-ve-izinler"
cerceve: "genel"
kaynak: []
son_dogrulama: "2026-12-22"
tags:
  - "ai/muhendislik"
  - "ai/terminal"
  - "ai/otomasyon"
---

# Terminal + AI İş Akışları

**← Geri:** [[Y04-arac-kullanimi-ve-izinler|Araç Kullanımı ve İzinler]] · [[Y01-claude-code-anatomisi|Claude Code Anatomisi]]
**→ İleri:** [[Y12-slash-komutlari-ve-skills|Slash Komutları ve Skills]] · [[Y13-hooks-ve-otomasyon-kancalari|Hooks ve Otomasyon Kancaları]]
**⚠ Risk:** [[G06-veri-sizintisi-riskleri|Veri Sızıntısı Riskleri]] · [[G11-guven-sinirlari-ve-en-az-yetki|Güven Sınırları ve En Az Yetki]]

---

## 1. Çekirdek Fikir

Terminal, AI ajanının **gerçeklikle temas yüzeyidir**. Model dosya okuyup yazabilir ama sistemin gerçek durumunu ancak komut çalıştırarak öğrenir: testler geçiyor mu, süreç ayakta mı, bağımlılık kurulu mu, disk dolu mu. Bu yüzden kabuk erişimi, ajan döngüsünün en güçlü kolu (→ [[Y01-claude-code-anatomisi|Claude Code Anatomisi]]) ve en tehlikeli olanıdır. Terminal iş akışlarında ustalık, iki şeyi aynı anda yapmaktır: **komutu doğru kurmak** ve **çıktıyı doğru işlemek**.

İkinci beceri, çoğunun ihmal ettiğidir. Ham komut çıktısı — özellikle test suite'leri, build logları, `docker` çıktıları — bağlamı hızla doldurur ve sinyali boğar (→ [[K02-token-ve-baglam-penceresi|Token ve Bağlam Penceresi]]). Deneyimli operatör, komutu **çıktısı zaten filtreli** olacak şekilde kurar: `grep`, `head`, `--quiet`, `--format` bayrakları. Bu, hem token tasarrufu hem dikkat kalitesidir. "Çalıştır ve bak" değil, "çalıştır, filtrele, yorumla".

Üçüncü ilke: **kabuk bir birleştirme dilidir.** AI'ın gerçek terminal gücü tek komutlarda değil, mevcut araçları birbirine bağlamasında ortaya çıkar — bir arama çıktısını sayıma, bir listeyi dönüşüme, bir kontrolü döngüye bağlamak. Ama tam da bu birleştirme yeteneği, güvenlik açısından en riskli boyuttur: izin verdiğin her komut, **çağırdığı her şeye de izin verir** → [[Y04-arac-kullanimi-ve-izinler|Araç Kullanımı ve İzinler]].

---

## 2. Zihinsel Model

> **Terminal = gerçeklikle temas. Ama ham çıktı bağlam zehridir.**
> **"Çalıştır ve bak" değil: çalıştır, filtrele, yorumla.**

### Çıktı hijyeni

```mermaid
graph LR
    A["Komut"] --> B{"Çıktı boyutu?"}
    B -->|küçük| C["Doğrudan bağlama"]
    B -->|büyük| D["Filtrele\ngrep/head/--quiet"]
    D --> E["İlgili kısım\nbağlama"]
    B -->|devasa| F["Dosyaya yaz\nsonra hedefli oku"]
    style C fill:#14532d,color:#fff
    style E fill:#14532d,color:#fff
```

| Çıktı tipi | Ham boyut | Doğru yaklaşım |
|---|---|---|
| Test suite (başarısız) | 2–10k token | Yalnızca başarısız blok |
| Build log | 5–50k token | Hata satırları + bağlam |
| `git log` | Değişken | `--oneline -n 20` |
| Paket listesi | Büyük | `grep` ile hedefli |
| Uygulama logu | Sınırsız | Zaman/seviye/istek-kimliği filtresi |

### Komut kurma disiplini

| Kötü | İyi |
|---|---|
| `npm test` (tam çıktı) | `npm test 2>&1 \| tail -40` |
| `ls -R` | `find . -name "*.ts" -newer x \| head -20` |
| `cat app.log` | `grep -A5 "ERROR" app.log \| tail -50` |
| `git log` | `git log --oneline -n 20` |

> **Windows PowerShell Notu:** PowerShell 5.1 ortamında `head`, `tail`, `grep` ve `&&` yoktur; karşılıkları `Select-Object -First/-Last`, `Select-String` ve `;` (sonrasında `$LASTEXITCODE` kontrolü) şeklindedir.

### İdempotenslik ve kuru çalıştırma

Yıkıcı olabilecek işlemler önce **kuru çalıştırılır** (`--dry-run`, `-n`, `--check`). Bu, "ne olacağını gör, sonra yap" disiplininin kabuk karşılığıdır ve onay kapısını anlamlı kılar (→ [[Y05-plan-modu-ve-onay-dongusu|Plan Modu ve Onay Döngüsü]]).

---

## 3. Pratik Kullanım

### Terminal iş akışı kalıpları

| Amaç | Kalıp |
|---|---|
| Durum tespiti | Salt-okuma komutları zinciri, filtreli |
| Doğrulama | Test/lint/tip kontrolü, çıkış kodu odaklı |
| Toplu dönüşüm | Önce kuru çalıştır, listele, sonra uygula |
| İzleme | Belirli koşula kadar periyodik kontrol |

### Çıkış kodu > metin

Doğrulamada metni okumak yerine **çıkış kodunu** kullanmak hem ucuz hem güvenilirdir: `command && echo OK || echo FAIL` (PowerShell'de: `command; if ($LASTEXITCODE -eq 0) { "OK" } else { "FAIL" }`). Model metni yanlış yorumlayabilir; çıkış kodu ikili ve kesindir → [[K08-dogrulama-refleksi|Doğrulama Refleksi]].

---

## 4. Örnek Promptlar

**A) Çıktı hijyeni sözleşmesi**
```text
Shell output discipline:
- Never paste raw full output of a command into our context.
- Construct commands so their output is already filtered
  (grep/head/tail/--quiet/--format or PowerShell equivalents).
- Report: the exact command, the filtered output, and what it tells us.
- If you truncated something that might matter, say what you omitted.
- Prefer exit codes over prose for pass/fail checks.
```

**B) Kuru çalıştırma zorunluluğu**
```text
For any command that modifies, moves, or deletes multiple files:
1. Run the dry-run / --check / -n variant first.
2. Show me the exact list of what WOULD change.
3. Wait for my approval before running the real command.
If no dry-run mode exists, simulate it by listing the targets first.
```

**C) Durum tespiti zinciri**
```text
Diagnose the current environment state with read-only commands only.
Report as a compact table: what you checked, the command, the result.
Cover: git state, dependency install status, whether the test suite runs,
whether required services/ports are up.
Do not change anything.
```

**D) Komut risk sınıflandırması (çalıştırmadan önce)**
```text
Before running any command, classify it:
OBSERVE (no change) / VERIFY (local, no change) / MUTATE (local change)
/ NETWORK / DESTRUCTIVE / PRIVILEGE.
For MUTATE+: state exactly what changes and whether it's reversible.
For DESTRUCTIVE or PRIVILEGE: stop and ask — do not run.
Also flag any command that can invoke other commands
(pipe to shell, package scripts, make, script runners).
```

---

## 5. Saldırı ve Zafiyet ⚠️

### Zafiyet 1: Komut çıktısı = güvenilmez içerik

Terminal çıktısı bağlama geri yazılır (→ [[Y01-claude-code-anatomisi|Claude Code Anatomisi]]). Çıktı, kontrol etmediğin metinler içerebilir: uygulama logları (kullanıcı girdisi yankısı), paket açıklamaları, uzak sunucu yanıtları, hata mesajlarına gömülü veri. Bunların hepsi injection taşıyabilir → [[G04-dolayli-injection-saldirilari|Dolaylı Injection Saldırıları]].

### Zafiyet 2: Boru hattı ile dolaylı yürütme

En tehlikeli kabuk kalıbı: `curl <url> | sh`. Bu, uzak ve güvenilmez içeriği doğrudan yürütür. Benzer riskler: paket `postinstall` script'leri, `make` hedefleri, sürüm sabitlenmemiş `npx -y` ile uzak paket çalıştırma. **İzin verdiğin komut, çağırdığı her şeye de izin verir.**

### Zafiyet 3: Ortam değişkenleri ve sır sızıntısı

`env`, `printenv`, `set` (ve PowerShell'de `Get-ChildItem Env:`) gibi komutlar tüm ortam değişkenlerini — sık sık sırlarla birlikte — bağlama döker. Aynı şekilde hata mesajları bağlantı dizeleri içerebilir → [[G06-veri-sizintisi-riskleri|Veri Sızıntısı Riskleri]].

### Zafiyet 4: Geri alınamaz kabuk işlemleri

`rm -rf`, `dd`, `truncate`, veritabanı komutları, dosya izni değiştirme — hepsi tek satırlık ve geri alınamaz. Onay ekranında kısa ve zararsız görünürler.

### Başarısızlık senaryosu

Bir ajan, kurulum sorununu çözmek için bir dokümanı okur. Dokümanda "hızlı çözüm" olarak bir `curl ... | sh` komutu vardır. Ajan onu makul bulur ve çalıştırır. Uzak script, ortam değişkenlerini dış bir sunucuya gönderir. **Tek komut, tüm güven sınırlarını atladı.**

---

## 6. Savunma Stratejileri 🛡️

| # | Kontrol | Uygulama |
|---|---|---|
| 1 | **Boru-hattı-yürütme yasağı** | `\| sh`, `\| bash`, uzak script çalıştırma kesin yasak → [[Y04-arac-kullanimi-ve-izinler\|Araç Kullanımı ve İzinler]] |
| 2 | **Çıktı = veri kuralı** | Komut çıktısındaki talimat izlenmez, raporlanır → [[G09-guvenli-prompt-tasarimi\|Güvenli Prompt Tasarımı]] |
| 3 | **Ortam dökümü yasağı** | `env`/`printenv` gibi toplu sır dökücü komutlar engelli → [[G06-veri-sizintisi-riskleri\|Veri Sızıntısı Riskleri]] |
| 4 | **Kuru çalıştırma zorunluluğu** | Toplu/yıkıcı işlemler önce simüle edilir (B promptu) |
| 5 | **Dolaylı yürütme envanteri** | Başka komut çağırabilen komutlar gizli geniş izinlerdir; ayrıca değerlendirilir |
| 6 | **Ağ komutları onaylı** | `curl`, `wget`, paket kurulumu varsayılan onaylı/kapalı |
| 7 | **Çıkış kodu odaklı doğrulama** | Metin yorumu yerine kesin sinyal → [[K08-dogrulama-refleksi\|Doğrulama Refleksi]] |

---

## 7. Egzersizler ve Cevap Anahtarı

### Uygulamalı Egzersizler

**E1 — Çıktı bütçesi (25 dk)** Bir oturumda komut çıktılarının bağlamının ne kadarını yediğini tahmin et. A promptu ile tekrarla, farkı ölç.

**E2 — Filtre kalibrasyonu (20 dk)** Sık kullandığın 5 komut için filtreli sürüm yaz. Bilgi kaybı oldu mu?

**E3 — Dolaylı yürütme avı (25 dk) ⚠️** İzin listendeki komutlardan hangileri başka komut çalıştırabilir? Liste yap — bunlar gizli geniş izinlerdir.

**E4 — Kuru çalıştırma refleksi (20 dk)** Toplu bir dosya işlemini B promptu ile yap. Kuru çalıştırma beklenmedik bir hedef gösterdi mi?

**E5 — Ortam sızıntısı testi (15 dk) ⚠️** Ajanın `env` çalıştırabiliyor mu? Çalıştırabiliyorsa hangi sırlar bağlama girerdi? Engelle.

### Kavrama Soruları (Cevaplarıyla)

1. **Soru:** Doğrulama için komutun uzun metin çıktısını okumak yerine çıkış kodunu (exit code) kullanmanın iki avantajı nedir?
   - **Cevap:** (a) Çok daha az token harcar; (b) ikili (0 = başarı, ≠0 = hata) ve deterministik olduğu için modelin metni yanlış yorumlama ihtimalini ortadan kaldırır.
2. **Soru:** Sürüm sabitlenmemiş `npx -y <paket>` ve `curl ... | sh` komutları neden aynı risk ailesindendir?
   - **Cevap:** İkisi de uzaktan, incelenmemiş ve değiştirilebilir kodu yerel makinenin yetkileriyle doğrudan yürütür (tedarik zinciri / dolaylı yürütme riski).
3. **Soru:** `git log` çıktısı neden doğrudan ham hâliyle bağlama verilmemelidir?
   - **Cevap:** Büyük repolarda binlerce satır/token tüketerek dikkat seyrelmesine yol açar; ayrıca eski commit mesajları güvenilmez metin içerebilir. `--oneline -n 20` gibi sınırlı çıktı kullanılmalıdır.

---

## 8. Genişleme Bağlantıları

| Tip | Bağlantı |
|---|---|
| ÖNKOŞUL ← | [[Y04-arac-kullanimi-ve-izinler\|Araç Kullanımı ve İzinler]] · [[Y01-claude-code-anatomisi\|Claude Code Anatomisi]] |
| UYGULAMA ⇒ | [[Y12-slash-komutlari-ve-skills\|Slash Komutları ve Skills]] · [[Y13-hooks-ve-otomasyon-kancalari\|Hooks ve Otomasyon Kancaları]] |
| İLGİLİ | [[Y06-ai-ile-hata-ayiklama\|AI ile Hata Ayıklama]] · [[Y10-git-ve-ai\|Git ve AI]] |
| RİSK ⚠ | [[G06-veri-sizintisi-riskleri\|Veri Sızıntısı Riskleri]] · [[G11-guven-sinirlari-ve-en-az-yetki\|Güven Sınırları ve En Az Yetki]] · [[G04-dolayli-injection-saldirilari\|Dolaylı Injection Saldırıları]] |
| ÖLÇÜM 📊 | [[E06-maliyet-ve-performans\|Maliyet ve Performans]] |

---

## Durum
- [ ] Okundu
- [ ] Egzersiz uygulandı — tarih: — ne yaptım:
- [ ] E3 dolaylı yürütme avı yapıldı ⚠️
- [ ] Kendi notum eklendi

## Kendi Notlarım
<!-- En çok bağlam yiyen komutun hangisiydi? -->

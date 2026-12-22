---
id: "S02"
baslik: "Teknik Doğruluk ve Kaynak Disiplini"
aliases:
  - "Teknik Doğruluk Notları"
  - "Doğrulama Metodolojisi"
  - "S02 Doğruluk"
katman: "SISTEM"
seviye: 1
tur: "rehber"
durum: "aktif"
kritiklik: "cekirdek"
onkosul:
  - "S00"
cerceve: "genel"
kaynak: []
son_dogrulama: "2026-12-22"
tags:
  - "ai/sistem"
  - "ai/dogrulama"
  - "ai/metodoloji"
---

# S02 — Teknik Doğruluk ve Kaynak Disiplini

> Yapay zekâ ekosisteminde modeller, API parametreleri, CLI komutları ve yasal takvimler aylarla ölçülen hızlarda değişir.
> Bu modülün amacı, ansiklopedideki **her iddiayı kanıt düzeyine göre sınıflandırmak** ve "eski dokümanda yazıyordu" hatasını sistematik olarak önlemektir.

Tek doğruluk kaynağı güncel referans tablosu için: [[S03-model-surum-ve-protokol-referansi|S03 — Model, Sürüm ve Protokol Referansı]].

---

## 1. Üç Ayrı Doğruluk Düzeyi

Bir teknik ifade duyduğunda veya ürettiğinde şu üç düzeyi birbirinden kesin olarak ayır:

| Düzey | Soru | Gerekli Kanıt | Örnek |
|---|---|---|---|
| **1. Kaynakta yazıyor** | Bir doküman, blog veya eski kılavuz bunu söylüyor mu? | Dosya adı, tarih, satır veya URL | "Eski rehber `claude-sonnet-4-20250514` diyor." |
| **2. Bu sürümde destekleniyor** | Resmî ve güncel üretici dokümantasyonu hâlâ doğruluyor mu? | Resmî API/CLI dokümanı, sürüm notu, `son_dogrulama` tarihi | "`claude-sonnet-4-20250514` 15 Haziran 2026'da emekliye ayrıldı." |
| **3. Bu görevde çalıştı** | Kendi ortamında test edilip çıktısı gözlemlendi mi? | Komut çıktısı, çıkış kodu, `pytest` sonucu, ekran/log kanıtı | "`ast.parse` doğrulaması 0 sözdizimi hatası döndürdü." |

> **Kural:** Birinci düzey, ikinciyi garanti etmez; ikinci düzey, üçüncüyü garanti etmez. Bir araç erişimin veya test ortamın yoksa sonucu açıkça **"doğrulanmadı / çalıştırılmadı"** olarak işaretle.

---

## 2. Ansiklopedide Doğrulama Metodolojisi

`AI_ANSIKLOPEDI` içindeki zaman duyarlı her bilgi şu dört adımlı denetimden geçirilir:

```mermaid
flowchart LR
    A["Ham İddia (eski not / LLM çıktısı)"] --> B{"Canlı Resmî Kaynakla Kontrol"}
    B -->|"Doğrulandı"| C["S03 Tablosuna Tarihli Kayıt"]
    B -->|"Kısmen / Sürüm Farklı"| D["Koşullu Düzeltme + Sürüm Nüansı"]
    B -->|"Erişim Yok / Belirsiz"| E["Etiket: doğrulama gerekli"]
    B -->|"Çelişiyor / Emekli"| F["Tarihsel Not + Güncel Karşılık"]
```

- **Doğrulanan gerçekler** [[S03-model-surum-ve-protokol-referansi|S03]] dosyasında `son_dogrulama: "2026-12-22"` ile tek merkezde tutulur.
- **Doğrulanamayan** tarih, sürüm, benchmark veya akademik yayın bilgileri asla tahminle doldurulmaz; açıkça **`doğrulama gerekli`** olarak etiketlenir.
- **API ve CLI davranışları** sürüm duyarlıdır (ör. Claude 4.6 vs 4.7+/5.x farkı): hangi sürümde geçerli olduğu mutlaka belirtilir.
- **İddia ≠ Kanıt** ilkesi: [[K08-dogrulama-refleksi|K08 — Doğrulama Refleksi]] modülüyle doğrudan bağlantılıdır.

---

## 3. Teknik İddialara Uygulanan 13 Satırlık Doğrulama Çerçevesi

Zaman duyarlı teknik iddiaları ele alırken uygulanacak düzeltme ve doğrulama tablosu (`2026-12-22` tarihli resmî dokümantasyon kontrolüne göre):

| Yaygın İddia / Kaynak İfadesi | İlke (Nasıl Ele Alınmalı?) | Güncel Doğrulama Durumu (`2026-12-22`) |
|---|---|---|
| Claude rehberinde "Mayıs 2026 doğrulandı" | Eski kaynağın iddiasıdır; yeni işlemde yeniden doğrulanmadan mutlak kabul edilmez. | `claude-sonnet-4-6` 17 Şubat 2026'da yayımlanmıştır ve gerçektir; güncel sürümler `S03`'tedir. |
| Tüm listelenen slash komutları yerleşiktir | Kurulu uygulamanın komut ve plugin listesinden doğrula. | `/deep-research`, `/code-review`, `/verify`, `/simplify`, `/loop`, `/claude-api` doğrulandı; **`/run` yoktur**, `/schedule` durumu **doğrulama gerekli**. |
| Hook'lar istisnasız çalışır ve her eylemi engeller | Olay, matcher, yapılandırma ve hata davranışı test edilmeden garanti verme. | Sadece belirli karar olayları engelleme yapabilir; `SessionStart`, `PostToolUse` vb. engellemez. |
| `exit 2` her zaman engeller | Engelleme anlamını kullanılan hook olayının sözleşmesinden doğrula; Git hook'u ile AI araç hook'unu karıştırma. | **Düzeltildi:** `PreToolUse`, `UserPromptSubmit`, `Stop`, `WorktreeCreate`, `WorktreeRemove`, `PreModelSwitch`, `Elicitation` engeller; bildirim olaylarında engellemez. |
| Ajan kritik bulursa merge engellenir | Rapor tek başına gerçek birleştirme engeli değildir; sistem kontrolü gerekir. | Doğru: branch protection + zorunlu CI check + deterministik kapı gerekir ([[G11-guven-sinirlari-ve-en-az-yetki\|G11]]). |
| Her değişiklikte otomatik commit | Projeye özel tercih olarak değerlendir; doğrulama ve kullanıcı kapsamını esas al. | Doğru: doğrulama ve `git diff` incelemesi olmadan körlemesine otomatik commit **anti-desendir**. |
| Özgün kaynakta glob ve JSON kaçışları | Claude notundaki kaçışlar düzeltildi; yapılandırmayı yine de kurulu sürümün şemasıyla doğrula. | Geçerli ilke: JSON/YAML dosyalarını ayrıştırıcıyla doğrula. |
| `pip` için her zaman `--break-system-packages` | Ortama özel kaynak önerisidir; evrensel kurala çevrilmemeli. | **Güvenlik kuralı:** Önce `venv` / `uv` kullan; sistem Python paketlerini zorla kırma. |
| Artifact API çağrısı anahtarsızdır | Yalnızca bunu açıkça sağlayan barındırılmış ortamda varsayılabilir; genel API örneği sayılmaz. | **Düzeltildi:** Doğrudan `api.anthropic.com/v1/messages` çağrısı API anahtarı zorunlu kılar; tarayıcıda sunucu tarafı proxy gerekir. |
| Araç parametreleri ve sabit token limitleri | Mevcut aracın şemasını esas al; katalogdan ezberle uygulama. | Geçerli ilke (`count_tokens` ve resmî model tablosu kullan; ör. Haiku 4.5 **200K**, 4.6/5.x **1M**). |
| OpenCode V2 paket/komut/config listesi | Kaynak sürüm iddiası korunur; kurulu sürümle eşleştirmeden çalıştırma. | **Doğrulandı:** `@opencode/cli`, `opencode.ai/v2`, `#high` varyantı ve "last matching rule wins" gerçektir. |
| Anti modeli, sandbox bypass ve slash komutları | Yerel kaynak iddiasıdır; güncel ürün yeteneği olarak doğrulanmadı. | **doğrulama gerekli** — yetkili laboratuvar dışında sandbox bypass kesinlikle uygulanmaz. |
| `.docx` uzantılı her dosya gerçek bir Word belgesidir | Dosya uzantısı içeriği garanti etmez; başlık baytları (ör. ZIP/OOXML vs MIME/MHTML) kontrol edilmelidir. | Biçim doğrulama kuralıdır (aşağıdaki §4). |

> [!warning] NoteForge Çelişkileri
> [[V01-vaka-noteforge-full-stack-gelistirme|V01 — NoteForge Uçtan Uca Vaka]] modülünde sürücü/async (`PyMySQL` vs `aiomysql`/`asyncmy`), `PATCH` (`model_fields_set` vs `UNSET`), Türkçe `I/İ` normalizasyonu, `LIKE` vs `FULLTEXT`, `root` DB hesabı ve pagination çelişkileri ayrıntılandırılmıştır.

---

## 4. Dosya Biçimini Uzantıdan Bağımsız Doğrulama

Güvenli veri işleme ve kaynak dönüşümünün temel kurallarından biri şudur: **dosya uzantısına asla güvenme, içeriğin başlığını (magic bytes / MIME) kontrol et.**

Örneğin web tarayıcısından kaydedilip `.docx` uzantısıyla adlandırılmış bir dosya aslında bir Word/OOXML ZIP paketi (`PK\x03\x04`) değil, `From: <Saved by Blink>` başlığıyla başlayan bir **MIME/MHTML web kaydı** olabilir. Böyle bir durumda gerçek içerik HTML belge bölümünden ayıklanmalı; tarayıcı taşıma kodları ve arayüz düğmeleri içerik sayılmamalıdır.

### Dönüşüm ve Aktarım Disiplini
1. Önce gerçek dosya biçimini (`file`, Python başlık baytları veya metin önizlemesi) belirle.
2. Metin ve işlevsel içeriği arayüz gürültüsünden (menü, takip parametresi, redirect URL) ayır.
3. Görseldeki şablonu okunabilir Markdown metnine/tablosuna, JSX/HTML uygulamasını açıklamalı kod bloklarına, tekrarlanan metinleri **tek ana nota** dönüştür.
4. Kaynak dosyayı ancak hedef içeriğin eksiksiz işlendiğini doğruladıktan sonra arşivle.

---

## 5. Kendini Sına

1. Bir blog yazısında "`pip install --break-system-packages` ve doğrudan tarayıcıdan API anahtarsız Claude çağrısı en kolay yoldur" yazdığını görüyorsun. Bu iki iddiayı §1'deki üç doğruluk düzeyine ve güvenlik ilkelerine göre nasıl değerlendirirsin?
2. Bir kaynağın `son_dogrulama: "2026-12-22"` etiketine sahip olması, o kaynağın verdiğin komutu senin bilgisayarında da hatasız çalıştıracağı anlamına gelir mi? Neden?

### Cevap Anahtarı
1. İki ifade de en fazla **"1. Kaynakta yazıyor"** düzeyindedir ve genel geçer olarak **hatalıdır**: `--break-system-packages` sistem Python ortamını bozabilir (`venv`/`uv` tercih edilir); doğrudan Messages API çağrısı API anahtarı zorunlu kılar ve anahtar tarayıcıya değil sunucu tarafı proxy'ye konmalıdır.
2. Hayır. Bu etiket bilginin **2. düzey** (resmî dokümana göre güncel sürümde desteklenme) kontrolünden geçtiğini gösterir. Senin ortamındaki Python/CLI sürümü, ağ/yetki kısıtı veya işletim sistemi farklı olabileceğinden **3. düzey** ("bu görevde çalıştı") kanıtı ayrıca gerekir.

---

## İlişkili Modüller

- [[S00-ansiklopedi-moc|S00 — Master MOC]] *(ÖNKOŞUL)*
- [[S03-model-surum-ve-protokol-referansi|S03 — Model, Sürüm ve Protokol Referansı]] *(UYGULAMA: doğrulanmış güncel kayıtlar)*
- [[K08-dogrulama-refleksi|K08 — Doğrulama Refleksi]] *(UYGULAMA: iddia → kanıt)*
- [[K06-belirsizlik-ve-halusinasyon|K06 — Belirsizlik ve Halüsinasyon]] *(RİSK: güven tonu ≠ doğruluk)*

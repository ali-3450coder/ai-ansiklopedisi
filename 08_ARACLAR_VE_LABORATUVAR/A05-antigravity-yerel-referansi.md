---
id: "A05"
baslik: "Antigravity (Anti) Yerel İş Akışı Referansı"
aliases:
  - "Anti Verimlilik Kılavuzu"
  - "Anti Yerel Referansı"
  - "Antigravity Yerel Notları"
katman: "ARAC"
seviye: 2
tur: "referans"
durum: "aktif"
kritiklik: "standart"
onkosul:
  - "S02-teknik-dogruluk-ve-kaynak-disiplini"
cerceve: "savunma-amacli"
kaynak: []
son_dogrulama: "2026-12-22"
tags:
  - "ai/arac"
  - "ai/anti"
  - "ai/guvenlik"
---

# Antigravity (Anti) Yerel İş Akışı Referansı

> [!warning] Ortama özgü kaynak (`INF-03`)
> Bu not, **Anti** iş akışı yaklaşımındaki kullanım fikirlerini özetler ve güvenlik sınırlarını netleştirir. Burada geçen model adı, slash komutları (`/grill-me`, `/goal`), sandbox davranışı ve araç parametreleri (`BypassSandbox: true`) mevcut tüm ortamlarda evrensel olarak doğrulanmış **değildir** (`doğrulama gerekli`). Kullanım fikirleri iletişim, full-stack geliştirme, savunma amaçlı güvenlik analizi ve planlama/otomasyon başlıklarında birleştirilmiştir.

---

## 1. İletişim ve İsimlendirme Disiplini

Görevi başlatırken üç temel bilgiyi açıkça belirtin:

1. **Görev (ne yapılacak?):** Tek yorumlu ve ölçülebilir sonuç tanımı.
2. **Hedef (kime / hangi probleme?):** Bağlam, kullanıcı tipi ve kalite beklentisi.
3. **İzin verilen kapsam:** Hangi dosya/dizinlere dokunulabilir, hangi dış sistemlere erişim yasaktır.

- Özgün kaynak **"Anti"** adını kullanır.
- **İsimlendirme kuralı:** Dosya ve klasör adlarında Türkçe anlamlı **ASCII** isimler (`kullanici_servisi.py`, `proje_plani.md`), açıklama ve dokümantasyon metinlerinde ise düzgün **Türkçe** karakter kullanımı önerilir.

---

## 2. Full-Stack Geliştirme Pratikleri

- **Tasarım tercihleri:** Tasarım isteğinde ihtiyaç varsa karanlık mod (*dark mode*), glassmorphism, mikro animasyonlar, HSL renk paleti ve `Inter` / `Outfit` / `Roboto` gibi font seçeneklerini açıkça belirtin. *Not: Bunlar kalite garantisi değil, estetik tasarım tercihleridir; erişilebilirlik ve kontrast ayrıca doğrulanmalıdır.*
- **Uygulama sırası:** Önce tasarım değişkenlerini (CSS token'ları) ve ortak stilleri, ardından yeniden kullanılabilir bileşenleri ve en son sayfayı oluşturun. Özgün kaynak bu sıra için `index.css` örneğini verir; dosya adı projeye göre seçilir.
- **Bağımlılık ve sürüm disiplini:** Yeni framework kurulumunda paket ve sürüm uyumunu doğrulayın; otomasyon gerekiyorsa etkileşimsiz (*non-interactive*) CLI seçeneklerini kullanın. *"En güncel"* sürümü gerekçesiz tercih etmeyin (kırıcı değişiklik ve tedarik zinciri riski).
- **Soru-cevap ile tasarım netleştirme:** Kaynakta **`/grill-me`** tasarım kararlarını soru-cevap ile netleştirme komutu olarak geçer; bu komutun evrensel kullanılabilirliği **`doğrulama gerekli`** durumundadır (yerleşik değilse aynı davranışı doğrudan prompt ile isteyebilirsiniz).

---

## 3. Güvenlik Analizleri ve Sandbox Sınırları (`INF-03`)

Bu bölüm yalnızca **yetkili ve savunma amaçlı** güvenlik mühendisliği çerçevesinde uygulanır:

- **Kapsam tanımı:** Statik analiz, zafiyet tarama betikleri ve log çözümleme için **yetkili hedefi** ve **izole deney ortamını** açıkça tanımlayın.
- **Raporlama formatı:** Kod incelemesinde **SQL Injection**, **XSS**, **SSRF** ve **IDOR** gibi riskleri üçlü kanıt yapısıyla raporlayın:
  1. **Kanıt** (dosya, satır, yeniden üretim adımı)
  2. **Etki** (riskin iş ve güvenlik sonucu)
  3. **Düzeltme** (değişikliklerin `diff` çıktısı ile gösterilmesi)
- **Laboratuvar POC sınırı:** Özgün kaynak Python/JavaScript ile laboratuvar POC'leri, port kontrolü, parola deneme deneyleri ve log ayrıştırıcı örneklerine değinir. Bunlar **yalnızca yetkili, kendi sahibi olduğunuz veya yazılı izinli izole çalışma kapsamına** dönüştürülür; yetkisiz sistemlere karşı kullanılmaz.

> [!CAUTION] **`INF-03` — `BypassSandbox: true` ve Sandbox Güvenliği**
> Özgün kaynakta CVE sorgusu, ağ taraması veya dış API çağrıları için `BypassSandbox: true` iddiası yer alır:
> - Bu alanı **tüm araçlarda desteklenen evrensel bir parametre gibi kullanmayın**; bulunduğunuz ortamın gerçek araç şemasını, izin mekanizmasını ve ağ sınırını kontrol edin.
> - Yalnızca ortamın belgelediği ve onay kapısına bağladığı resmi yolları kullanın; erişim denetimlerini veya sandbox sınırlarını aşmaya yönelik geçici çözümler uygulamayın.
> - **Sandbox tek başına güvenlik garantisi değildir:** Yanlış yapılandırılmış bağlama (mount), aşırı ağ izni veya sızan ortam değişkenleri izolasyonu zayıflatabilir. En az ayrıcalık ve insan onayı her zaman birlikte uygulanmalıdır.

---

## 4. Planlama ve Otonom Çalışma

- **`/goal` komutu (`doğrulama gerekli`):** Özgün kaynakta hedef tamamlanana kadar çalışma komutu olarak sunulur; tüm ortamlarda yerleşik olduğu doğrulanmamıştır.
- **Otomasyon önkoşulları:** Uzun süreli/otonom bir görev başlatmadan önce mutlaka şu üç sınırı tanımlayın:
  1. **Kabul kriteri** (*"bitti" ne demek?*)
  2. **Durma koşulu** (maksimum tur/deneme, hata eşiği)
  3. **Harcama / token sınırı**

### Üçlü Planlama Belge Düzeni

Aynı bilgiyi üç dosyada tekrarlamak yerine her belgenin tek ve net bir sorumluluğu olmalıdır:

```mermaid
flowchart LR
    P["implementation_plan.md (Mimari, kararlar, onay kapısı)"] --> T["task.md (Adım adım görev ve durum takibi)"]
    T --> W["walkthrough.md (Teslim özeti, çalıştırılan testler ve kanıtlar)"]
```

| Belge | Sorumluluk | Ne içermez? |
| --- | --- | --- |
| `implementation_plan.md` | Yaklaşım, mimari kararlar, riskler, kullanıcı onay kapıları | Ham terminal logları |
| `task.md` | Küçük, atomik görev listesi ve ilerleme durumu | Uzun tasarım tartışmaları |
| `walkthrough.md` | Ne değişti, hangi doğrulama/testler gerçekten çalıştırıldı | Yapılmayan/planlanan gelecek işler |

- **Onay kapıları:** Kapsam gerektiriyorsa kullanıcı onayını ilgili aşamaya bağlayın (ör. şema değişikliği, dış API çağrısı veya silme işlemi öncesi).
- **Alt-ajan kullanımı:** Özgün kaynak, bağımsız dokümantasyon ve kod araştırması için **`research`** alt-ajanı örneği verir. Paralel alt-ajan çalışması ancak **yetkili görev kapsamı** ve **açık çıktı sözleşmesi** (dosya sahipliği + döndürülecek biçim) varsa güvenli ve verimlidir.

---

## 5. Anti-Pattern'ler

| Anti-Pattern | Risk | Doğru Pratik |
| --- | --- | --- |
| `BypassSandbox: true` parametresini evrensel sanmak | Hatalı şema / denetim bypass girişimi | Gerçek araç şemasını ve resmi izin mekanizmasını doğrula |
| Aynı metni 3 plan dosyasına kopyalamak | Çelişkili/bayat belge ve bağlam israfı | Plan / Takip / Teslim sorumluluklarını ayır |
| Kabul kriteri ve durma koşulu olmayan otonom döngü | Sonsuz döngü, kontrolsüz maliyet ve kapsam kayması | Ölçülebilir kriter + maksimum tur + maliyet sınırı |
| Tasarım tercihlerini (glassmorphism vb.) güvenlik/kalite garantisi saymak | Estetik ama erişilemez veya kırık arayüz | Kontrast, klavye erişimi ve duyarlılık testlerini ayrıca yap |

---

## 6. Kavrama Alıştırmaları

1. **Soru:** `implementation_plan.md`, `task.md` ve `walkthrough.md` dosyalarını birbirinden ayıran temel sorumluluklar nelerdir?
2. **Soru:** Bir araçta *"CVE sorgusu için `BypassSandbox: true` kullan"* notunu gördüğünüzde ilk mühendislik tepkiniz ne olmalıdır?

<details>
<summary>Cevap Anahtarı</summary>

1. `implementation_plan.md` uygulama öncesi mimari/karar ve onay belgesidir; `task.md` aktif iş adımlarının durum takibidir; `walkthrough.md` ise yapılan değişikliklerin ve gerçekten çalıştırılan test/doğrulama kanıtlarının teslim raporudur.
2. Bu parametreyi ezberden veya evrensel kabul edip kullanmak yerine bulunduğunuz ortamın gerçek araç şemasını, ağ/izin sınırlarını ve onay mekanizmasını kontrol etmek gerekir; ayrıca sandbox'ın tek başına mutlak güvenlik garantisi olmadığını hesaba katmalısınız.

</details>

---

## İlgili Notlar

- [[A01-claude-code-yapilandirma-ve-hooks|Claude Code Yapılandırma ve Hooks]]
- [[A04-opencode-v2-referansi|OpenCode V2 Referansı]]
- [[V01-vaka-noteforge-full-stack-gelistirme|Vaka: NoteForge Full-Stack Geliştirme]]

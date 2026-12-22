---
id: "A03"
baslik: "AI Araç Kataloğu ve Seçim Rehberi"
aliases:
  - "AI Araç Kataloğu"
  - "Araç Seçim Karar Matrisi"
katman: "ARAC"
seviye: 1
tur: "referans"
durum: "aktif"
kritiklik: "standart"
onkosul:
  - "S02-teknik-dogruluk-ve-kaynak-disiplini"
cerceve: "genel"
kaynak: []
son_dogrulama: "2026-12-22"
tags:
  - "ai/arac"
  - "ai/katalog"
  - "ai/tool-use"
---

# AI Araç Kataloğu ve Seçim Rehberi

> **Amaç:** Görev için gereken dış veriye veya işleme göre doğru AI aracını seçmeyi, araçlar arası veri zincirlerini (`search → fetch`, `scores → game_id → stats`, `tool_search → invoke`) kurmayı ve ortam varsayımlarını gerçek şemadan doğrulamayı öğretmek.

> **Senkronizasyon notu:** Bu katalog, `03_arac_katalogu.md` karar matrisini ve [[V02-vaka-interaktif-rehber-uygulamasi|İnteraktif Rehber Uygulaması]] içindeki **6 kategori, 17 kart (18 araç adı)** ve **12'li hızlı karar matrisini** birebir senkronize ederek tek bir doğruluk kaynağında birleştirir. Bir araç ismini bilmek, onun bulunduğunuz oturumda mevcut olduğunu göstermez — **önce aktif araç şemasını ve izinleri okuyun.**

---

## 1. Sezgi ve Ortak Mekanizma

Bir dil modeli tek başına dış dünyayı göremez, dosya yazamaz ve canlı veriye erişemez. **Araçlar (tools)** modele "göz" ve "el" kazandırır. Başarılı araç kullanımının üç altın kuralı:

1. **Veri zinciri (ID aktarımı):** Bir aracın çıktısı sonraki aracın girdisidir. Harita için `place_id`, maç ayrıntısı için `game_id`, düzenleme için birebir metin eşleşmesi **tahmin edilmez**; önceki aracın gerçek çıktısından aynen kopyalanır.
2. **Dürüst hata raporlama:** Bir araç başarısız olduğunda veya izin reddedildiğinde "iş tamamlandı" denmez; hata ve eksik sonuç açıkça belirtilir.
3. **Ortam sınırlarını doğrulama:** Kaynak örneklerindeki *"1–6 kelime"*, *"3–4 görsel"*, *"30 edit"*, *"100k karakter"* ve *"10 sorgu"* gibi sayılar belirli bir ortamın tarihsel varsayımlarıdır; mevcut şemadan doğrulanmadan evrensel kurala dönüştürülmez.

```mermaid
flowchart LR
    Q["Kullanıcı İsteği"] --> D{"Dış veri / eylem gerekli mi?"}
    D -->|"Hayır (statik bilgi)"| LLM["Doğrudan Yanıt"]
    D -->|"Evet"| S{"Araç şeması yüklü mü?"}
    S -->|"Hayır (deferred)"| TS["tool_search → Şemayı Oku"]
    S -->|"Evet"| CALL["Aracı Çağır (doğru sıra + ID)"]
    TS --> CALL
    CALL --> CHK{"Başarılı mı?"}
    CHK -->|"Hayır"| ERR["Hatayı ve eksik sonucu raporla"]
    CHK -->|"Evet"| NEXT["Çıktıyı sonraki adıma aktar / Yanıtla"]
```

---

## 2. Ana Karar Matrisi (16 Satır — `03_arac_katalogu.md`)

| İhtiyaç | Kaynaktaki Araç Örneği | Mantıklı Sıra ve Kontrol |
| --- | --- | --- |
| Güncel bilgi ve sayfa okuma | `web_search`, `web_fetch` | Ara → asıl kaynağı aç → tarih/sürümü doğrula |
| Görsel kaynak | `image_search` | Konu ve coğrafi bağlamı belirt → kullanım/telif uygunluğunu değerlendir |
| Kod ve veri çalıştırma | `bash_tool` | Ortamı ve kapsamı kontrol et → komutu çalıştır → çıktıyı incele |
| Yeni dosya | `create_file` | Hedef kökü belirle → oluştur → kullanıcıya erişilebilir teslim et |
| Mevcut dosyada düzenleme | `str_replace` | Eşleşmeyi doğrula → küçük değişiklik yap → dosyayı yeniden oku |
| Dosya inceleme | `view` | İlgili dosya/satır aralığını oku; büyük çıktıda kesilme riskini yönet |
| Dosya teslimi | `present_files` | Ortamın teslim mekanizmasını kullan; var olmayan dosyayı hazır gösterme |
| Arayüz içinden model çağrısı | Anthropic API örneği | Kimlik doğrulama, model ID ve çıktı sınırını ortam sözleşmesine göre belirle |
| Mekân ve harita | `places_search`, `places_map_display` | Arama çıktısındaki gerçek `place_id` ile harita oluştur |
| Hava durumu | `weather_fetch` | Doğru konum (enlem/boylam), zaman aralığı ve birimle veri al |
| Skor ve istatistik | `fetch_sports_data` | Skordan gerçek maç ID'sini al → destekleniyorsa ayrıntıyı getir |
| Kullanıcı belleği | `memory_user_edits` | Yetkili ekleme/değiştirme/silme işlemini araçla yap; hassas veri kaydetme |
| Sonradan yüklenen araç | `tool_search` | Aracı keşfet → parametre şemasını oku → çağır |
| Kullanıcı tercihi | `ask_user_input` | Yalnızca gerekli bilgiyi, kısa ve anlaşılır seçeneklerle sor |
| İletişim taslağı | `message_compose` | Hedef ve tona uygun taslak hazırla; taslak ile gönderimi ayır |
| Yemek tarifi | `recipe_display` | Malzeme ID'leri, adımlar ve süreler arasındaki ilişkiyi koru |

---

## 3. Senkronize Tam Katalog: 6 Kategori, 17 Kart (18 Araç Adı)

Aşağıdaki tablo [[V02-vaka-interaktif-rehber-uygulamasi|İnteraktif Rehber Uygulaması]] JSX veri modelindeki `tools` dizisiyle **birebir senkronizedir** (`places_search + places_map_display` tek kartta 2 ayrı araç adı sayıldığında **17 kart / 18 araç adı** eder).

> **Seviye notu:** `Temel / Orta / İleri` etiketleri gerçek izin veya risk derecesi değil, yalnızca **öğrenme sırası** sınıflandırmasıdır. Dağılım: **Temel: 11**, **Orta: 4**, **İleri: 2** (toplam 17 kart).

### Kategori 1 — Bilgi Araçları

| # | Araç Adı | Seviye | Tetikleyici | Örnek / Kullanım | Yaygın Hata ve İpucu |
| :---: | --- | :---: | --- | --- | --- |
| 1 | `web_search` | Temel | Güncel bilgi, değişen veriler, son olaylar | `web_search("bitcoin ETF 2025 SEC approval")` *(kısa/spesifik, yıl ekle; ortam destekliyorsa operatör kullan)* | Statik bilgiyi gereksiz arama. Geniş başla → sonuçlara göre daralt → `web_fetch` ile tam sayfa al. |
| 2 | `web_fetch` | Temel | URL verildiğinde, arama özeti yetersizse | `web_fetch("https://docs.anthropic.com/api")` *(auth gerektirmeyen tam URL; PDF özütü ortam desteğine bağlı)* | Login gerektiren sayfalara gitme, gereksiz `www.` öneki ekleme. Search → Fetch en güçlü örüntüdür. |
| 3 | `image_search` | Temel | Görsel konular (mekân, ürün, mimari, doğa, tarih) | `image_search("brutalist architecture London Barbican")` | Kod/analiz için görsel arama; telif hakkını gözet. Coğrafi bağlam ekle (`"Paris France Eiffel Tower"`). |

### Kategori 2 — Üretim ve Dosya Araçları

| # | Araç Adı | Seviye | Tetikleyici | Örnek / Kullanım | Yaygın Hata ve İpucu |
| :---: | --- | :---: | --- | --- | --- |
| 4 | `bash_tool` | İleri | Kod çalıştırma, dosya işleme, sistem komutu, paket kurulumu | **Güvenli yaklaşım:** `python -m venv .venv && .venv/bin/pip install pandas` *(eski kaynakta `--break-system-packages` geçer; yalnızca izole konteyner istisnasıdır!)* | Ağ kapalı olabilir (`x-deny-reason` başlığını incele), salt-okunur dizinlere yazma. Uzun görevleri adımlara böl ve doğrula. |
| 5 | `create_file` | Temel | Yeni dosya oluşturma (rapor, kod, doküman) | `create_file(path="...", ...)` *(hedef kök ve parametre sırası aktif şemaya göre)* | Çıktı dizini dışına yazıp teslimi unutma; teslim mekanizmasıyla sonlandır. |
| 6 | `str_replace` | Orta | Mevcut dosyada küçük, atomik düzenleme | `str_replace(path="app.py", old_str="def main():", new_str="def main(args=None):")` | Eski görünümden çalışmak (*stale view*). Her düzenlemeden sonra dosyayı yeniden oku (`re-view`). |
| 7 | `view` | Temel | Dosya okuma, dizin yapısı, kod inceleme | `view(path="app.py", view_range=[1, 50])` | Büyük dosyanın tamamını okuyup kesilmeye (*truncation*) düşme. Varsa önce ilgili `SKILL.md` dosyasını oku. |
| 8 | `present_files` | Temel | Kullanıcıya üretilen dosyayı sunma | `present_files(filepaths=[".../report.pdf"])` | Bu adımı atlamak (kullanıcı dosyayı göremez). En önemli dosyayı başa al, açıklamayı kısa tut. |

### Kategori 3 — AI Araçları (Uygulama İçi Model Çağrısı)

| # | Araç Adı | Seviye | Tetikleyici | Örnek / Kullanım | Yaygın Hata ve İpucu |
| :---: | --- | :---: | --- | --- | --- |
| 9 | `Anthropic API (Artifact içinde)` | İleri | Web/uygulama arayüzünün kendi AI çağrısı yapması | Sunucu tarafı proxy ile `POST /v1/messages`, güncel model ID (örn. `claude-sonnet-4-6` veya `claude-sonnet-5-6`) | **KRİTİK DÜZELTME:** Kaynaktaki `claude-sonnet-4-20250514` **15 Haziran 2026'da emekliye ayrıldı**. Doğrudan `api.anthropic.com/v1/messages` çağrısı **API anahtarı zorunlu kılar**; anahtarsız çağrı yalnızca barındırılmış Claude Artifacts arayüzü için geçerlidir. |

### Kategori 4 — Konum ve Dış Veri Araçları

| # | Araç Adı | Seviye | Tetikleyici | Örnek / Kullanım | Yaygın Hata ve İpucu |
| :---: | --- | :---: | --- | --- | --- |
| 10–11 | `places_search` + `places_map_display` *(2 araç adı, 1 kart)* | Orta | Mekân önerisi, gezi planı, restoran/otel araması | `places_search({queries: [{query: "ramen restaurants Tokyo Shibuya", max_results: 3}]})` | `place_id`'yi tahmin etme/değiştirme (büyük-küçük harf duyarlıdır). Arama yapmadan harita aracını çağırma. |
| 12 | `weather_fetch` | Temel | Hava durumu sorusu, dış mekân planı | `weather_fetch({location_name: "Istanbul", latitude: 41.01, longitude: 28.97})` | Tarihsel/iklim araştırması için kullanma; küçük sohbette gereksiz çağırma. Bölgeye uygun birim (TR → °C) seç. |
| 13 | `fetch_sports_data` | Orta | Canlı skor, puan durumu, maç istatistiği | `fetch_sports_data({data_type: "scores", league: "nba", team: "Lakers"})` | Hafızadan skor/oyuncu verme. Sıra: `scores` → `game_id` al → `game_stats` çek (bazı sporlarda `game_stats` yoktur). |

### Kategori 5 — Hafıza ve Kişiselleştirme Araçları

| # | Araç Adı | Seviye | Tetikleyici | Örnek / Kullanım | Yaygın Hata ve İpucu |
| :---: | --- | :---: | --- | --- | --- |
| 14 | `memory_user_edits` | Temel | "Hatırla", "unut", "güncelle" komutları | `memory_user_edits({command: "add", control: "Kullanıcı Python kullanıyor"})` | Aracı çağırmadan "hatırlayacağım" demek. Şifre, kimlik no gibi hassas verileri **asla** kaydetme. |
| 15 | `tool_search` | Orta | Sonradan yüklenen (*deferred*) araçlar: Slack, Gmail, Drive, Calendar vb. | `tool_search({query: "google calendar events"})` | `tool_search` ile şemayı okumadan parametre tahmin edip aracı çağırmaya çalışmak. |

### Kategori 6 — UI ve Etkileşim Araçları

| # | Araç Adı | Seviye | Tetikleyici | Örnek / Kullanım | Yaygın Hata ve İpucu |
| :---: | --- | :---: | --- | --- | --- |
| 16 | `ask_user_input` | Temel | 2–10 seçenekli kapalı soru, önceliklendirme | `ask_user_input({questions: [{question: "Hangi framework?", type: "single_select", options: ["React", "Vue", "Svelte"]}]})` | Açık uçlu veya yanıtı belli sorularda kullanma. Soru sayısını en aza indir. |
| 17 | `message_compose` | Temel | E-posta, Slack, SMS taslağı (yüksek riskli iletişim) | `message_compose({kind: "email", variants: [{label: "Doğrudan", body: "..."}]})` | Tek ton sunma; farklı strateji etiketleriyle (*"Sınır koy"*, *"Uzlaş"*) varyant hazırla. **Taslak ≠ gönderim.** |
| 18 | `recipe_display` | Temel | Yemek tarifi, pişirme talimatları | `recipe_display({title: "Türk Mercimek Çorbası", base_servings: 4, ...})` | Tarif dışı içerik için kullanma. Malzeme ID referanslarını (`'0001'` → `{0001}`) ve `timer_seconds` sürelerini koru. |

---

## 4. 12'li Hızlı Karar Matrisi (İnteraktif Rehber Senkronize)

| # | Soru / İhtiyaç | Doğru Araç Zinciri (Güncel Notlu) |
| :---: | --- | --- |
| 1 | Güncel bilgi lazım mı? | `web_search` → `web_fetch` |
| 2 | Görselle anlatmalı mıyım? | `image_search` |
| 3 | Dosya oluşturacak mıyım? | `create_file` → `present_files` |
| 4 | Mekân önerisi mi? | `places_search` → `places_map_display` *(gerçek `place_id` ile)* |
| 5 | Hava durumu mu? | `weather_fetch` |
| 6 | Skor / istatistik mi? | `fetch_sports_data(scores)` → `game_id` → `game_stats` |
| 7 | Web arayüzünde AI çağrısı mı? | Sunucu proxy + Anthropic API *(anahtarsız yalnızca barındırılmış Artifacts)* |
| 8 | Hafıza güncelleme mi? | `memory_user_edits` *(sadece söz verme, aracı çağır!)* |
| 9 | Slack / Gmail / Drive gibi dış servis mi? | Önce `tool_search` → şemayı oku → çağır |
| 10 | Kullanıcıdan seçenek mi alacaksın? | `ask_user_input` |
| 11 | E-posta / mesaj taslağı mı? | `message_compose` *(çoklu varyant; gönderme yetkisinden ayrı)* |
| 12 | Dosya düzenleme mi? | `str_replace` → `view` (`re-view`) |

---

## 5. Uygulama ve Quiz Bağlantısı

Kaynakta yer alan **8 soruluk quiz ve çeldiricileri**, düzeltilmiş hâliyle [[V02-vaka-interaktif-rehber-uygulamasi|İnteraktif Rehber Uygulaması]] içindeki `quizQuestions` dizisinde yer alır. Quiz'deki eski ortam varsayımlarını (`--break-system-packages` ve anahtarsız doğrudan API çağrısı) ezberlemek yerine **neden** belirli araç sıralarının ve izolasyon pratiklerinin tercih edildiğini kavrayın.

---

## 6. Kavrama Alıştırmaları

1. **Soru:** Bir restoran öneri isteğinde `places_map_display` aracına `place_id` bilgisini neden kendi bilginizden veya URL'den tahmin edip vermemelisiniz?
2. **Soru:** `str_replace` ile bir Python dosyasında iki ayrı düzenleme yapacaksınız. İlk düzenlemeden sonra neden dosyayı tekrar okumanız (`view`) gerekir?
3. **Soru:** "Kataloğun toplam araç sayısı 17 mi 18 mi?" sorusunu doğru biçimde nasıl açıklarsınız?

<details>
<summary>Cevap Anahtarı</summary>

1. `place_id` büyük-küçük harfe duyarlı benzersiz bir tanımlayıcıdır ve API sözleşmesi gereği yalnızca `places_search` çıktısından aynen alınmalıdır. Tahmin edilen veya değiştirilen ID hatalı/var olmayan mekân gösterir.
2. İlk düzenleme dosyanın satır içeriğini değiştirmiş olduğundan önceki görünüm bayatlamıştır (*stale view*). İkinci `str_replace` çağrısında tam string eşleşmesi sağlanabilmesi ve beklenmedik yan etkilerin görülmesi için yeniden okuma şarttır.
3. Katalogda **17 arayüz kartı** vardır; ancak *"places_search + places_map_display"* kartı iki ayrı aracı tek kartta grupladığı için **18 ayrı araç adı** bulunur.

</details>

---

## İlgili Notlar

- [[V02-vaka-interaktif-rehber-uygulamasi|Vaka: İnteraktif Araç Rehberi (React + HTML)]]
- [[A01-claude-code-yapilandirma-ve-hooks|Claude Code Yapılandırma ve Hooks]]
- [[A04-opencode-v2-referansi|OpenCode V2 Referansı]]
- [[LAB01-ilk-uygulama-guvenli-agent-loop-ve-ab-kodu|Lab 01: Güvenli Agent Loop ve A/B Kodu]]

---
id: "V02"
baslik: "Vaka Çalışması: İnteraktif AI Araç Rehberi (React ve HTML)"
aliases:
  - "İnteraktif AI Araç Rehberi"
  - "Claude Tools Rehberi JSX"
katman: "LAB"
seviye: 2
tur: "vaka"
durum: "aktif"
kritiklik: "standart"
onkosul:
  - "A03-ai-arac-katalogu-ve-secim-rehberi"
cerceve: "genel"
kaynak: []
son_dogrulama: "2026-12-22"
tags:
  - "ai/lab"
  - "ai/vaka"
  - "ai/react"
  - "ai/guvenlik"
---

# Vaka Çalışması: İnteraktif AI Araç Rehberi (React ve HTML)

> **Amaç:** Bir AI araç kataloğunu kategori filtresi, açılan ayrıntı kartları, 12'li hızlı karar matrisi ve 8 soruluk quiz ile sunan tek dosyalık React + HTML uygulamasını incelemek ve kaynak koddaki güvenlik/doğruluk hatalarını (`SEC-09` `innerHTML` XSS, `(0, eval)`, CDN SRI eksikliği, emekliye ayrılmış `claude-sonnet-4-20250514`, `Math.random()` render hatası, `--break-system-packages` ve yazım hatası) düzelterek üretim kalitesine yaklaştırmak.

## 1. Yol Haritasındaki Yeri ve Veri Modeli

Önce [[A03-ai-arac-katalogu-ve-secim-rehberi|AI Araç Kataloğu ve Seçim Rehberi]] belgesindeki seçim mantığını öğrenin. Ardından bu vakada **veri modelini** ve **güvenli arayüz akışını** inceleyin. *(Bu düzenleme sırasında tarayıcıda canlı çalıştırma yapılmamıştır; tüm düzeltmeler statik kod incelemesiyle uygulanmıştır.)*

| Parça | Görevi |
| --- | --- |
| `tools` | 6 kategori içindeki **17 kart / 18 araç adı** (`places_search + places_map_display` tek kartta 2 araç) |
| `levels` | `Temel`, `Orta` ve `İleri` etiketlerinin renk haritası (`Temel: 11`, `Orta: 4`, `İleri: 2`) |
| `selected` | Ayrıntısı açık araç kartını seçer |
| `activeCategory` | Görünen kategoriyi filtreler |
| `quizMode`, `quizStep` | Referans/quiz geçişini ve soru sırasını yönetir |
| `quizAnswers`, `showAnswer` | Seçilen cevapları saklar ve doğru cevabı gösterir |
| `allTools` | Kategorilerdeki araçları düz listeye dönüştürür |
| `shuffledOptions` | *(Düzeltme)* `useMemo` + Fisher-Yates ile seçenekleri soru başına **bir kez** karıştırıp sabitler |
| `Section` | Kullanım, örnek, hata ve ipucu alanını tekrar kullanılır biçimde çizer |

---

## 2. Kaynak Örneğine Uygulanan Güvenlik ve Kalite Düzeltmeleri

| # | Özgün Kaynaktaki Sorun | Uygulanan Düzeltme |
| :---: | --- | --- |
| 1 | **`SEC-09` — `document.body.innerHTML` ile `err.stack` yazımı** | XSS riskine karşı `document.createElement("pre")` + **`pre.textContent`** + `replaceChildren(pre)` kullanıldı. |
| 2 | **`(0, eval)(compiled)` kullanımı** | Güvenilmeyen JSX'te keyfi kod çalıştırma riski açıkça uyarıldı; üretim için **Vite + React** (sıfır `eval`) alternatifi verildi. |
| 3 | **CDN `integrity`/SRI ve sürüm sabitleme eksikliği** | Kayan sürümler (`react@18`, `@babel/standalone`) için tam sürüm sabitleme ve gerçek SRI `sha384` hash üretme komutu eklendi (*uydurma hash yazılmadı!*). |
| 4 | **Emekliye ayrılmış `claude-sonnet-4-20250514`** | **15 Haziran 2026'da retired** olduğu için güncel `claude-sonnet-4-6` / yer tutucu `CLAUDE_MODEL_ID` (Aralık 2026: `claude-sonnet-5-6` seçeneği) ile değiştirildi; anahtarsız doğrudan API çağrısının yalnızca Artifacts arayüzüne özgü olduğu vurgulandı. |
| 5 | **`.sort(() => Math.random() - 0.5)` render bug'ı** | Her yeniden render'da seçenek sırası zıplıyordu → `useMemo` + Fisher-Yates ile `quizStep` başına sabitlendi. |
| 6 | **`"← REFERANSa DÖN"` yazım hatası** | **`"← REFERANSA DÖN"`** olarak düzeltildi. |
| 7 | **`--break-system-packages` evrensel kural gibi sunumu** | Hem `bash_tool` kartında hem Quiz #5'te **`python -m venv .venv` (venv-first)** önerildi; eski kaynak iddiası tarihsel not olarak korundu. |

---

## 3. Düzeltilmiş Tam JSX Bileşeni (`claude-tools-rehberi.jsx`)

```jsx
import { useMemo, useState } from "react";

// NOT: Gerçek uygulamada model ID'yi sabit gömmek yerine ortam/yapılandırmadan okuyun.
// 2026-12-22 doğrulaması: "claude-sonnet-4-20250514" 15 Haziran 2026'da emekliye ayrıldı.
const CLAUDE_MODEL_ID = "claude-sonnet-4-6"; // Alternatif güncel sürüm: "claude-sonnet-5-6"

const tools = [
  {
    category: "🔍 Bilgi Araçları",
    color: "#00d4ff",
    bg: "#001a2e",
    tools: [
      {
        name: "web_search",
        trigger: "Ne zaman? Güncel bilgi, değişen veriler, son olaylar",
        nasil:
          "1-6 kelimelik kısa, spesifik sorgu. Ortam kısıtları varsa şemayı kontrol et. Tarih için yıl ekle.",
        ornek: `web_search("bitcoin ETF 2025 SEC approval")`,
        hata: "Zaten bildiğin statik bilgileri arama. Her soru için search tetikleme.",
        ipucu:
          "Broad başla → sonuçlara göre daralt. web_fetch ile tam sayfa al.",
        seviye: "Temel",
      },
      {
        name: "web_fetch",
        trigger:
          "Ne zaman? URL verildiğinde, search snippet yetersizse, full içerik gerektiğinde",
        nasil:
          "Tam URL ver. Auth gerektiren sayfalar çalışmaz. PDF extract ortam desteğine bağlıdır.",
        ornek: `web_fetch("https://docs.anthropic.com/api") // tam dokümantasyonu çek`,
        hata: "Gereksiz www. prefix ekleme (bazı siteler kırılır). Login gerektiren sayfalara gitme.",
        ipucu:
          "Search → Fetch kombinasyonu en güçlü örüntüdür. Token sınırıyla yönet.",
        seviye: "Temel",
      },
      {
        name: "image_search",
        trigger:
          "Ne zaman? Görsel konular: mekan, ürün, mimari, doğa, tarihsel fotoğraf",
        nasil: "3-6 kelime, coğrafi bağlam ekle. İhtiyaca göre sınırlı görsel çek.",
        ornek: `image_search("brutalist architecture London Barbican")`,
        hata: "Kod soruları, analiz, rapor için görsel arama. Telif hakkı riskleri olan içerik.",
        ipucu: "Context ekle: 'Paris France Eiffel Tower' > sadece 'Paris'",
        seviye: "Temel",
      },
    ],
  },
  {
    category: "⚙️ Üretim & Dosya Araçları",
    color: "#ff6b35",
    bg: "#1a0a00",
    tools: [
      {
        name: "bash_tool",
        trigger:
          "Ne zaman? Kod çalıştırma, dosya işleme, sistem komutları, paket kurulumu",
        nasil:
          "Python paketleri için ÖNCE izole sanal ortam (venv/uv) kullan. (--break-system-packages yalnızca tek kullanımlık izole konteyner istisnasıdır.)",
        ornek: `python -m venv .venv && .venv/bin/pip install pandas && .venv/bin/python analyze.py`,
        hata: "Network kapalı olabilir (x-deny-reason header'ına bak). Salt-okunur dizinlere yazma. Sistem Python'unu kirletme.",
        ipucu:
          "Uzun görevleri adımlara böl. Her adımı doğrula. Hata çıkınca stack trace oku.",
        seviye: "İleri",
      },
      {
        name: "create_file",
        trigger:
          "Ne zaman? Yeni dosya oluşturma. 100+ satır kod, rapor, doküman",
        nasil:
          "Aktif şemadaki parametre sırasını kullan (ör. description → path → file_text). Çalışma dizinini doğrula.",
        ornek: `create_file(path="./outputs/report.md", ...)`,
        hata: "Çıktıyı teslim klasörüne koymadan bırakma → kullanıcı göremez.",
        ipucu:
          "Teslim aracı (present_files vb.) ile mutlaka sonlandır.",
        seviye: "Temel",
      },
      {
        name: "str_replace",
        trigger:
          "Ne zaman? Mevcut dosyada değişiklik. Tam string eşleşmesi şart.",
        nasil:
          "old_str → dosyada birebir eşleşmeli, unique olmalı. Sonra re-view et.",
        ornek: `str_replace(path="app.py", old_str="def main():", new_str="def main(args=None):")`,
        hata: "Edit sonrası eski view'dan çalışma — stale olur. Her edit'ten sonra re-view.",
        ipucu:
          "Küçük, atomik değişiklikler yap. Büyük refactor → sıralı str_replace'ler.",
        seviye: "Orta",
      },
      {
        name: "view",
        trigger: "Ne zaman? Dosya okuma, dizin yapısı görme, kod inceleme",
        nasil: "view_range ile satır aralığı belirt. Büyük dosyalarda şart.",
        ornek: `view(path="./app.py", view_range=[1, 50])`,
        hata: "Tüm büyük dosyayı okuma — truncation olur. Skills okumayı atlama.",
        ipucu:
          "Üretim görevlerinde varsa önce ilgili SKILL.md dosyasını oku.",
        seviye: "Temel",
      },
      {
        name: "present_files",
        trigger:
          "Ne zaman? Kullanıcıya dosya sunma. HER dosya çıktısından sonra kullan.",
        nasil:
          "En önemli dosyayı ilk sıraya koy. Yalnızca var olan çıktı dosyalarını sun.",
        ornek: `present_files(filepaths=["./outputs/report.pdf"])`,
        hata: "Bu adımı atlamak = kullanıcı dosyayı göremez. Kritik son adım.",
        ipucu: "Birden fazla dosyayı tek seferde sun. Açıklamayı kısa tut.",
        seviye: "Temel",
      },
    ],
  },
  {
    category: "🤖 AI Araçları (Sunucu Proxy / Artifact)",
    color: "#a855f7",
    bg: "#0d0019",
    tools: [
      {
        name: "Anthropic API (Artifact / Proxy)",
        trigger: "Ne zaman? Uygulamanın kendi AI çağrısı yapması gerektiğinde",
        nasil:
          `Model: ${CLAUDE_MODEL_ID}. Doğrudan API çağrısı API anahtarı GEREKTİRİR → tarayıcıdan sunucu tarafı proxy (/api/chat) çağır. Anahtarsız kullanım yalnızca barındırılmış Claude Artifacts arayüzü içindir.`,
        ornek: `// GÜVENLİ (üretim): Tarayıcı kendi sunucu proxy'nize istek atar.
// API anahtarı YALNIZCA sunucuda ortam değişkeninde (ANTHROPIC_API_KEY) durur.
fetch("/api/chat", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({
    model: "${CLAUDE_MODEL_ID}",
    max_tokens: 1000,
    messages: [{ role: "user", content: prompt }]
  })
})`,
        hata: "API anahtarını tarayıcı koduna/localStorage'a koyma! Emekli model ID (claude-sonnet-4-20250514) kullanma.",
        ipucu:
          "Yapılandırılmış JSON çıktısı için Messages API'de output_config.format (json_schema) tercih et.",
        seviye: "İleri",
      },
    ],
  },
  {
    category: "🗺️ Konum & Dış Veri",
    color: "#22c55e",
    bg: "#001a0d",
    tools: [
      {
        name: "places_search + places_map_display",
        trigger: "Ne zaman? Mekan önerisi, itinerary, restoran/otel araması",
        nasil:
          "Önce places_search → place_id al → map_display'e AYNEN kopyala. ID case-sensitive.",
        ornek: `places_search({queries: [{ query: "ramen restaurants Tokyo Shibuya", max_results: 3 }]})`,
        hata: "place_id'yi tahmin etme veya modifiye etme. Map tool'u search olmadan çağırma.",
        ipucu:
          "Multi-query destekliyorsa tek çağrıda topla; geniş bölge için parçala.",
        seviye: "Orta",
      },
      {
        name: "weather_fetch",
        trigger: "Ne zaman? Hava durumu sorusu, outdoor aktivite planlaması",
        nasil:
          "Lat/lon koordinat ver. TR kullanıcıları → Celsius. US → Fahrenheit.",
        ornek: `weather_fetch({ location_name: "Istanbul", latitude: 41.01, longitude: 28.97 })`,
        hata: "İklim veya tarihsel hava bilgisi için kullanma — bu tarih araştırmadır.",
        ipucu: "Small talk'ta hava yoksa araç çağırma.",
        seviye: "Temel",
      },
      {
        name: "fetch_sports_data",
        trigger: "Ne zaman? Canlı skor, puan durumu, maç istatistikleri",
        nasil: "Önce scores → game_id al → game_stats çek. Birini atlama.",
        ornek: `fetch_sports_data({ data_type: "scores", league: "nba", team: "Lakers" })`,
        hata: "Hafızadan oyuncu/skor verme — her zaman fetch et. Golf/NASCAR'da game_stats yok.",
        ipucu: "Canlı maçta: scores → stats → cevap ver sırası şart.",
        seviye: "Orta",
      },
    ],
  },
  {
    category: "🧠 Hafıza & Kişiselleştirme",
    color: "#f59e0b",
    bg: "#1a1000",
    tools: [
      {
        name: "memory_user_edits",
        trigger: "Ne zaman? 'Hatırla', 'unut', 'güncelle' komutları geldiğinde",
        nasil:
          "Önce view → sonra add/replace/remove. Gerçek limitleri aktif şemadan doğrula.",
        ornek: `memory_user_edits({ command: "add", control: "Kullanıcı Python kullanıyor" })`,
        hata: "Hafıza komutunu sadece söyleyip tool çağırmama → kullanıcıya yalan söylemiş olursun.",
        ipucu:
          "Hassas bilgi (kimlik no, şifre, token) kaydetme. Çelişkili editler öncekini değiştirir.",
        seviye: "Temel",
      },
      {
        name: "tool_search",
        trigger:
          "Ne zaman? Deferred tool kullanmadan ÖNCE. Slack, Gmail, Drive, Calendar vb.",
        nasil:
          "Önce tool_search → parametre adlarını öğren → sonra çağır. Parametre tahmin etme.",
        ornek: `tool_search({ query: "google calendar events" }) // sonra Calendar tool'u çağır`,
        hata: "tool_search yapmadan deferred tool çağırma → başarısız olur.",
        ipucu:
          "Parametre adları asla ezberden yazılmaz; önce şemayı oku.",
        seviye: "Orta",
      },
    ],
  },
  {
    category: "💬 UI & Etkileşim Araçları",
    color: "#ec4899",
    bg: "#1a0010",
    tools: [
      {
        name: "ask_user_input",
        trigger:
          "Ne zaman? 2-10 seçenekli kapalı soru, öneri isteme, önceliklendirme",
        nasil:
          "Önce kısa açıklama → sonra widget. Gerektiğinde multi-select tercih et.",
        ornek: `ask_user_input({ questions: [{ question: "Hangi framework?", type: "single_select", options: ["React","Vue","Svelte"] }] })`,
        hata: "Açık uçlu sorular için kullanma. Yanıt belli olan sorular için kullanma.",
        ipucu: "Soru sayısını minimumda tut. Tek seferde gerekli bilgiyi topla.",
        seviye: "Temel",
      },
      {
        name: "message_compose",
        trigger:
          "Ne zaman? Email, Slack, SMS taslağı. Özellikle yüksek riskli iletişimde.",
        nasil:
          "kind: email/textMessage/other. Birden fazla strateji sun (farklı ton/amaç).",
        ornek: `message_compose({ kind: "email", variants: [{ label: "Doğrudan", body: "..." }] })`,
        hata: "Tek varyant sunmak veya taslağı doğrudan gönderilmiş gibi göstermek.",
        ipucu: "Label'lar stratejiyi tanımlamalı: 'Sınır koy' / 'Uzlaş' gibi.",
        seviye: "Temel",
      },
      {
        name: "recipe_display",
        trigger: "Ne zaman? Yemek tarifi, pişirme talimatları",
        nasil:
          "Ingredient ID'leri 4 karakter: '0001'. Steps'te {0001} syntax ile referans.",
        ornek: `recipe_display({ title: "Türk Mercimek Çorbası", base_servings: 4, ... })`,
        hata: "Tarif dışı içerik için kullanma.",
        ipucu: "timer_seconds: bekleme adımları için her zaman ekle.",
        seviye: "Temel",
      },
    ],
  },
];

const levels = { Temel: "#22c55e", Orta: "#f59e0b", İleri: "#ef4444" };

const quizQuestions = [
  {
    q: "Güncel NBA skorunu almak için hangi araç sırası doğru?",
    a: "fetch_sports_data(scores) → game_id al → fetch_sports_data(game_stats)",
    wrong: ["web_search → scores", "Hafızadan yaz", "weather_fetch"],
  },
  {
    q: "Kullanıcı 'bunu hatırla' dediğinde ne yapmalısın?",
    a: "memory_user_edits tool'unu çağır, sadece söz verme",
    wrong: ["Konuşmaya not ekle", "System prompt'a yaz", "Kullanıcıya sor"],
  },
  {
    q: "Tarayıcı tabanlı bir üretim uygulamasında Claude API anahtarı nasıl yönetilmeli?",
    a: "Sunucu tarafı proxy'de ortam değişkeni olarak saklanır (tarayıcıya gönderilmez)",
    wrong: [
      "React bileşenine sabit yazılır",
      "localStorage'dan okunur",
      "URL query parametresine eklenir",
    ],
  },
  {
    q: "places_map_display'e place_id nasıl girilmeli?",
    a: "places_search'ten gelen ID'yi AYNEN kopyala",
    wrong: ["Google Maps URL'den al", "Tahmin et", "Herhangi ID gir"],
  },
  {
    q: "Python projelerinde paket kurulumu için ilk tercih ne olmalıdır?",
    a: "İzole sanal ortam (python -m venv .venv veya uv venv)",
    wrong: ["--break-system-packages (varsayılan olarak)", "sudo pip install", "--force"],
  },
  {
    q: "Kullanıcıya dosya sunmak için son adım ne?",
    a: "present_files tool'unu çağır",
    wrong: ["Dosya yolunu yaz", "Dosyayı açıkla", "Link ver"],
  },
  {
    q: "Deferred tool (Slack, Gmail) kullanmadan önce ne yapmalı?",
    a: "tool_search ile parametreleri öğren",
    wrong: ["Parametre tahmin et", "Direkt çağır", "Dokümantasyon oku"],
  },
  {
    q: "str_replace sonrası ne yapılmalı?",
    a: "Dosyayı re-view et, eski view stale olur",
    wrong: ["Direkt devam et", "Test çalıştır", "Sonucu söyle"],
  },
];

// Fisher-Yates karıştırma (render içinde Math.random().sort() anti-pattern'i yerine)
function shuffleOnce(items) {
  const arr = [...items];
  for (let i = arr.length - 1; i > 0; i -= 1) {
    const j = Math.floor(Math.random() * (i + 1));
    [arr[i], arr[j]] = [arr[j], arr[i]];
  }
  return arr;
}

export default function ClaudeToolsRehber() {
  const [selected, setSelected] = useState(null);
  const [activeCategory, setActiveCategory] = useState(null);
  const [quizMode, setQuizMode] = useState(false);
  const [quizStep, setQuizStep] = useState(0);
  const [quizAnswers, setQuizAnswers] = useState({});
  const [showAnswer, setShowAnswer] = useState(false);

  const allTools = useMemo(
    () =>
      tools.flatMap((c) =>
        c.tools.map((t) => ({ ...t, category: c.category, color: c.color })),
      ),
    [],
  );

  const currentQ = quizQuestions[quizStep];
  // Seçenekler yalnızca soru (quizStep) değiştiğinde bir kez karıştırılır!
  const shuffled = useMemo(() => {
    if (!currentQ) return [];
    return shuffleOnce([currentQ.a, ...currentQ.wrong]);
  }, [currentQ]);

  return (
    <div
      style={{
        fontFamily: "'Courier New', monospace",
        background: "#0a0a0f",
        minHeight: "100vh",
        color: "#e0e0e0",
        width: "100%",
        padding: "clamp(16px, 2.8vw, 40px)",
        maxWidth: "none",
        margin: 0,
        boxSizing: "border-box",
        overflowX: "hidden",
      }}
    >
      {/* Header */}
      <div
        style={{
          borderBottom: "2px solid #333",
          paddingBottom: "20px",
          marginBottom: "24px",
        }}
      >
        <div
          style={{
            display: "flex",
            justifyContent: "space-between",
            alignItems: "center",
            flexWrap: "wrap",
            gap: "12px",
          }}
        >
          <div>
            <div
              style={{
                color: "#00d4ff",
                fontSize: "13px",
                letterSpacing: "3px",
                marginBottom: "8px",
              }}
            >
              ARAÇ REHBERİ v2.1 (GÜVENLİ)
            </div>
            <h1
              style={{
                margin: 0,
                fontSize: "clamp(30px, 3.5vw, 44px)",
                fontWeight: "bold",
                color: "#fff",
                lineHeight: "1.2",
                overflowWrap: "anywhere",
              }}
            >
              Claude Araçları — Kapsamlı Referans
            </h1>
            <div
              style={{
                color: "#666",
                fontSize: "clamp(15px, 1.35vw, 20px)",
                marginTop: "8px",
              }}
            >
              {allTools.length} kart · 18 araç adı · 6 kategori · Quiz modu dahil
            </div>
          </div>
          <button
            type="button"
            onClick={() => {
              setQuizMode(!quizMode);
              setQuizStep(0);
              setShowAnswer(false);
              setQuizAnswers({});
            }}
            style={{
              background: quizMode ? "#a855f7" : "#1a1a2e",
              border: "1px solid #a855f7",
              color: quizMode ? "#fff" : "#a855f7",
              padding: "12px 24px",
              cursor: "pointer",
              fontSize: "14px",
              fontFamily: "inherit",
              letterSpacing: "1px",
            }}
          >
            {quizMode ? "← REFERANSA DÖN" : "QUIZ MODUNU AÇ →"}
          </button>
        </div>
      </div>

      {/* QUIZ MODE */}
      {quizMode ? (
        <div style={{ maxWidth: "min(1100px, 100%)", margin: "0 auto" }}>
          <div
            style={{
              color: "#a855f7",
              fontSize: "13px",
              letterSpacing: "2px",
              marginBottom: "18px",
            }}
          >
            SORU {quizStep + 1} / {quizQuestions.length}
          </div>
          <div
            style={{
              background: "#0d0019",
              border: "1px solid #a855f7",
              padding: "28px",
              marginBottom: "24px",
            }}
          >
            <div
              style={{
                fontSize: "clamp(20px, 2.2vw, 32px)",
                color: "#fff",
                lineHeight: "1.7",
                overflowWrap: "anywhere",
              }}
            >
              {currentQ.q}
            </div>
          </div>
          <div
            style={{ display: "flex", flexDirection: "column", gap: "10px" }}
          >
            {shuffled.map((opt) => {
              const isSelected = quizAnswers[quizStep] === opt;
              const isCorrect = opt === currentQ.a;
              const revealed = showAnswer;
              return (
                <button
                  key={opt}
                  type="button"
                  onClick={() => {
                    if (!showAnswer) {
                      setQuizAnswers({ ...quizAnswers, [quizStep]: opt });
                      setShowAnswer(true);
                    }
                  }}
                  style={{
                    background: revealed
                      ? isCorrect
                        ? "#001a0d"
                        : isSelected
                          ? "#1a0000"
                          : "#111"
                      : isSelected
                        ? "#1a1a3e"
                        : "#111",
                    border: `1px solid ${revealed ? (isCorrect ? "#22c55e" : isSelected ? "#ef4444" : "#333") : isSelected ? "#00d4ff" : "#333"}`,
                    color: revealed
                      ? isCorrect
                        ? "#22c55e"
                        : isSelected
                          ? "#ef4444"
                          : "#555"
                      : "#e0e0e0",
                    padding: "16px 22px",
                    cursor: showAnswer ? "default" : "pointer",
                    textAlign: "left",
                    fontFamily: "inherit",
                    fontSize: "clamp(17px, 1.5vw, 24px)",
                    lineHeight: "1.55",
                    whiteSpace: "normal",
                    overflowWrap: "anywhere",
                    transition: "all 0.2s",
                    boxSizing: "border-box",
                  }}
                >
                  {revealed && isCorrect
                    ? "✓ "
                    : revealed && isSelected
                      ? "✗ "
                      : ""}
                  {opt}
                </button>
              );
            })}
          </div>
          {showAnswer && (
            <div style={{ marginTop: "16px", display: "flex", gap: "12px" }}>
              {quizStep < quizQuestions.length - 1 ? (
                <button
                  type="button"
                  onClick={() => {
                    setQuizStep(quizStep + 1);
                    setShowAnswer(false);
                  }}
                  style={{
                    background: "#001a2e",
                    border: "1px solid #00d4ff",
                    color: "#00d4ff",
                    padding: "12px 24px",
                    cursor: "pointer",
                    fontFamily: "inherit",
                    flex: 1,
                  }}
                >
                  Sonraki Soru →
                </button>
              ) : (
                <div
                  style={{
                    color: "#22c55e",
                    padding: "12px",
                    flex: 1,
                    textAlign: "center",
                    fontSize: "clamp(16px, 1.4vw, 22px)",
                    overflowWrap: "anywhere",
                  }}
                >
                  Quiz tamamlandı! Doğru:{" "}
                  {
                    Object.entries(quizAnswers).filter(
                      ([k, v]) => v === quizQuestions[parseInt(k, 10)].a,
                    ).length
                  }{" "}
                  / {quizQuestions.length}
                </div>
              )}
            </div>
          )}
        </div>
      ) : (
        <>
          {/* Category Filter */}
          <div
            style={{
              display: "flex",
              gap: "10px",
              flexWrap: "wrap",
              marginBottom: "24px",
            }}
          >
            <button
              type="button"
              onClick={() => setActiveCategory(null)}
              style={{
                background: !activeCategory ? "#1a1a1a" : "transparent",
                border: "1px solid #444",
                color: !activeCategory ? "#fff" : "#666",
                padding: "8px 16px",
                cursor: "pointer",
                fontFamily: "inherit",
                fontSize: "13px",
              }}
            >
              TÜMÜ
            </button>
            {tools.map((c) => (
              <button
                key={c.category}
                type="button"
                onClick={() =>
                  setActiveCategory(
                    activeCategory === c.category ? null : c.category,
                  )
                }
                style={{
                  background:
                    activeCategory === c.category ? "#1a1a1a" : "transparent",
                  border: `1px solid ${activeCategory === c.category ? c.color : "#333"}`,
                  color: activeCategory === c.category ? c.color : "#555",
                  padding: "8px 16px",
                  cursor: "pointer",
                  fontFamily: "inherit",
                  fontSize: "13px",
                }}
              >
                {c.category}
              </button>
            ))}
          </div>

          {/* Tool Grid */}
          {tools
            .filter((c) => !activeCategory || c.category === activeCategory)
            .map((cat) => (
              <div key={cat.category} style={{ marginBottom: "32px" }}>
                <div
                  style={{
                    color: cat.color,
                    fontSize: "14px",
                    letterSpacing: "2px",
                    marginBottom: "14px",
                    borderBottom: `1px solid ${cat.color}22`,
                    paddingBottom: "10px",
                  }}
                >
                  {cat.category}
                </div>
                <div
                  style={{
                    display: "grid",
                    gridTemplateColumns:
                      "repeat(auto-fit, minmax(min(100%, 420px), 1fr))",
                    gap: "16px",
                  }}
                >
                  {cat.tools.map((tool) => (
                    <div
                      key={tool.name}
                      role="button"
                      tabIndex={0}
                      onClick={() =>
                        setSelected(selected?.name === tool.name ? null : tool)
                      }
                      onKeyDown={(e) => {
                        if (e.key === "Enter" || e.key === " ") {
                          e.preventDefault();
                          setSelected(
                            selected?.name === tool.name ? null : tool,
                          );
                        }
                      }}
                      style={{
                        background:
                          selected?.name === tool.name ? cat.bg : "#111",
                        border: `1px solid ${selected?.name === tool.name ? cat.color : "#222"}`,
                        padding: "20px",
                        cursor: "pointer",
                        transition: "all 0.2s",
                        boxSizing: "border-box",
                        overflow: "hidden",
                      }}
                    >
                      <div
                        style={{
                          display: "flex",
                          justifyContent: "space-between",
                          alignItems: "center",
                          marginBottom: "8px",
                        }}
                      >
                        <div
                          style={{
                            color: cat.color,
                            fontSize: "clamp(18px, 1.65vw, 26px)",
                            fontWeight: "bold",
                            overflowWrap: "anywhere",
                          }}
                        >
                          {tool.name}
                        </div>
                        <div
                          style={{
                            background: `${levels[tool.seviye]}22`,
                            border: `1px solid ${levels[tool.seviye]}`,
                            color: levels[tool.seviye],
                            fontSize: "11px",
                            padding: "3px 9px",
                            letterSpacing: "1px",
                          }}
                        >
                          {tool.seviye.toUpperCase()}
                        </div>
                      </div>
                      <div
                        style={{
                          color: "#888",
                          fontSize: "clamp(16px, 1.25vw, 20px)",
                          lineHeight: "1.65",
                          overflowWrap: "anywhere",
                        }}
                      >
                        {tool.trigger}
                      </div>

                      {selected?.name === tool.name && (
                        <div
                          style={{
                            marginTop: "14px",
                            borderTop: `1px solid ${cat.color}33`,
                            paddingTop: "16px",
                          }}
                        >
                          <Section
                            label="NASIL KULLANILIR"
                            color={cat.color}
                            content={tool.nasil}
                          />
                          <Section
                            label="ÖRNEK"
                            color={cat.color}
                            content={tool.ornek}
                            isCode
                          />
                          <Section
                            label="⚠ YAYGIN HATA"
                            color="#ef4444"
                            content={tool.hata}
                          />
                          <Section
                            label="💡 PRO İPUCU"
                            color="#f59e0b"
                            content={tool.ipucu}
                          />
                        </div>
                      )}
                    </div>
                  ))}
                </div>
              </div>
            ))}

          {/* Quick Reference Table (12 items) */}
          <div
            style={{
              marginTop: "32px",
              borderTop: "1px solid #222",
              paddingTop: "24px",
            }}
          >
            <div
              style={{
                color: "#666",
                fontSize: "13px",
                letterSpacing: "2px",
                marginBottom: "18px",
              }}
            >
              HIZLI KARAR MATRİSİ
            </div>
            <div
              style={{
                display: "grid",
                gridTemplateColumns:
                  "repeat(auto-fit, minmax(min(100%, 420px), 1fr))",
                gap: "12px",
              }}
            >
              {[
                ["Güncel bilgi lazım?", "web_search → web_fetch"],
                ["Görselle anlatmalı mıyım?", "image_search"],
                ["Dosya oluşturacak mıyım?", "create_file → present_files"],
                ["Mekan önerisi?", "places_search → places_map_display"],
                ["Hava durumu?", "weather_fetch"],
                ["Skor/İstatistik?", "fetch_sports_data(scores+stats)"],
                ["Uygulamada AI çağrısı?", "Sunucu Proxy + Anthropic API"],
                ["Hafıza güncelle?", "memory_user_edits (tool!)"],
                ["Slack/Gmail/Drive?", "tool_search önce!"],
                ["Kullanıcıdan seçenek?", "ask_user_input"],
                ["Email taslağı?", "message_compose"],
                ["Dosya düzenle?", "str_replace → re-view"],
              ].map(([q, a]) => (
                <div
                  key={q}
                  style={{
                    background: "#111",
                    border: "1px solid #1a1a1a",
                    padding: "12px 16px",
                    display: "flex",
                    justifyContent: "space-between",
                    gap: "12px",
                    flexWrap: "wrap",
                    boxSizing: "border-box",
                  }}
                >
                  <span
                    style={{
                      color: "#888",
                      fontSize: "clamp(15px, 1.15vw, 18px)",
                      overflowWrap: "anywhere",
                    }}
                  >
                    {q}
                  </span>
                  <span
                    style={{
                      color: "#00d4ff",
                      fontSize: "clamp(15px, 1.15vw, 18px)",
                      fontWeight: "bold",
                      overflowWrap: "anywhere",
                    }}
                  >
                    {a}
                  </span>
                </div>
              ))}
            </div>
          </div>

          {/* Footer Stats */}
          <div
            style={{
              marginTop: "24px",
              display: "flex",
              gap: "16px",
              flexWrap: "wrap",
            }}
          >
            {Object.entries(levels).map(([l, c]) => (
              <div
                key={l}
                style={{ display: "flex", alignItems: "center", gap: "6px" }}
              >
                <div style={{ width: "8px", height: "8px", background: c }} />
                <span
                  style={{
                    color: "#555",
                    fontSize: "clamp(14px, 1.05vw, 16px)",
                    overflowWrap: "anywhere",
                  }}
                >
                  {l}: {allTools.filter((t) => t.seviye === l).length} kart
                </span>
              </div>
            ))}
          </div>
        </>
      )}
    </div>
  );
}

function Section({ label, color, content, isCode }) {
  return (
    <div style={{ marginBottom: "10px" }}>
      <div
        style={{
          color: color,
          fontSize: "11px",
          letterSpacing: "2px",
          marginBottom: "6px",
        }}
      >
        {label}
      </div>
      {isCode ? (
        <pre
          style={{
            color: "#e0e0e0",
            fontSize: "clamp(14px, 1.05vw, 17px)",
            background: "#0a0a0a",
            padding: "10px",
            margin: 0,
            overflowX: "hidden",
            whiteSpace: "pre-wrap",
            overflowWrap: "anywhere",
            wordBreak: "break-word",
            lineHeight: "1.6",
          }}
        >
          {content}
        </pre>
      ) : (
        <div
          style={{
            color: "#bbb",
            fontSize: "clamp(16px, 1.2vw, 20px)",
            lineHeight: "1.75",
            overflowWrap: "anywhere",
            wordBreak: "break-word",
          }}
        >
          {content}
        </div>
      )}
    </div>
  );
}
```

---

## 4. HTML Başlatıcısı (`run-claude-tools.html`) — Güvenli Sürüm ve Alternatif

> [!CAUTION] **`(0, eval)` ve CDN SRI Uyarısı**
> 1. Özgün başlatıcı JSX'i tarayıcıda Babel ile dönüştürüp **`(0, eval)(compiled)`** ile çalıştırır. **Güvenilmeyen veya dış kaynaklı JSX dosyalarını bu başlatıcıya ASLA vermeyin**; üretim uygulamalarında sıfır `eval` içeren **Vite + React** derleme hattını (`npm create vite@latest`) tercih edin.
> 2. Özgün başlatıcıdaki `react@18` ve `@babel/standalone` CDN bağlantıları **sürüm sabitlenmemiş (unpinned)** ve **Subresource Integrity (`integrity`)** özetsizdir. Aşağıdaki örnekte `integrity` yer tutucuları bilinçli olarak **`doğrulama gerekli`** bırakılmıştır (uydurma hash yazılmaz!). Gerçek hash'i kendiniz şu komutla üretip yapıştırın:
>    ```bash
>    curl -sL "<TAM_SABIT_CDN_URL>" | openssl dgst -sha384 -binary | openssl base64 -A
>    ```

```html
<!doctype html>
<html lang="tr">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Claude Tools Rehberi - Standalone (Yalnızca Yerel Demo)</title>
    <!-- Sürüm ve sha384 integrity değerlerini indirdiğiniz dosyadan üretin (doğrulama gerekli) -->
    <script
      crossorigin="anonymous"
      src="https://unpkg.com/react@18.3.1/umd/react.production.min.js"
      integrity="sha384-<GERCEK_HASH_ILE_DEGISTIR>"
    ></script>
    <script
      crossorigin="anonymous"
      src="https://unpkg.com/react-dom@18.3.1/umd/react-dom.production.min.js"
      integrity="sha384-<GERCEK_HASH_ILE_DEGISTIR>"
    ></script>
    <script
      crossorigin="anonymous"
      src="https://unpkg.com/@babel/standalone@<SABIT_SURUM>/babel.min.js"
      integrity="sha384-<GERCEK_HASH_ILE_DEGISTIR>"
    ></script>
  </head>
  <body style="margin: 0">
    <div id="root"></div>

    <script>
      async function boot() {
        const response = await fetch("./claude-tools-rehberi.jsx");
        if (!response.ok) {
          throw new Error(
            "claude-tools-rehberi.jsx yüklenemedi (HTTP " + response.status + ")"
          );
        }
        const source = await response.text();

        // YALNIZCA kendi yerel, güvenilen demo dosyanız için kullanın!
        // Üretimde Vite/esbuild derlemesi kullanın — (0, eval) kullanmayın.
        const patched = source
          .replace(
            /import\s+\{\s*useMemo,\s*useState\s*\}\s+from\s+["']react["'];?/,
            "const { useMemo, useState } = React;"
          )
          .replace(
            /export\s+default\s+function\s+ClaudeToolsRehber\s*\(/,
            "function ClaudeToolsRehber("
          )
          .concat(`
const root = ReactDOM.createRoot(document.getElementById("root"));
root.render(React.createElement(ClaudeToolsRehber));`);

        const compiled = Babel.transform(patched, { presets: ["react"] }).code;
        (0, eval)(compiled);
      }

      // SEC-09 DÜZELTMESİ: innerHTML yerine textContent (DOM XSS önlenir!)
      boot().catch((err) => {
        const pre = document.createElement("pre");
        pre.style.padding = "16px";
        pre.style.color = "#b00020";
        pre.style.whiteSpace = "pre-wrap";
        pre.textContent =
          "Çalıştırma hatası:\n" +
          (err && err.stack ? err.stack : String(err));
        document.body.replaceChildren(pre);
      });
    </script>
  </body>
</html>
```

### Güvenli Üretim Alternatifi (`eval` ve Çalışma Zamanı Babel Olmadan)

```bash
npm create vite@latest ai-tools-rehberi -- --template react
cd ai-tools-rehberi
# src/App.jsx içine yukarıdaki ClaudeToolsRehber bileşenini yapıştırın
npm run dev   # veya üretim için: npm run build
```

---

## 5. Uygulama ve Doğrulama Adımları

1. Bilgi modelindeki bir aracı gerçek ortamın araç şemasına göre güncelleyin; değişikliğin gerekçesini açıklayın.
2. Kategori filtresini, kart açma/kapatmayı (fare + klavye `Enter`/`Space`), quiz başlangıcını, cevap gösterimini ve sonuç hesabını kontrol edin.
3. `useMemo` + Fisher-Yates ile seçeneklerin soru boyunca sabit kaldığını doğrulayın.
4. Dar ve geniş ekranlarda taşma, okunabilirlik ve kontrastı kontrol edin.
5. CDN veya JSX yüklenemediğinde `textContent` hata yolunun HTML yorumlamadığını doğrulayın.

---

## 6. Kavrama Alıştırmaları

1. **Soru:** `boot().catch(...)` bloğunda `err.stack` değerini `innerHTML` yerine `textContent` ile yazmak hangi saldırıyı engeller?
2. **Soru:** `[a, ...wrong].sort(() => Math.random() - 0.5)` kodunu React bileşen gövdesinde doğrudan çalıştırmak hangi kullanıcı arayüzü hatasına yol açar?

<details>
<summary>Cevap Anahtarı</summary>

1. Hata mesajı veya yığın izi içinde `<script>`/`<img onerror=...>` gibi HTML yükleri bulunursa **`innerHTML`** bunları DOM olarak ayrıştırıp çalıştırır (**DOM-based XSS**). `textContent` metni düz karakter olarak ekler ve HTML enjeksiyonunu önler.
2. React durum her değiştiğinde (örneğin bir şıkka tıklandığında `showAnswer` true olurken) bileşeni yeniden çalıştırır; şıklar her render'da tekrar karışarak göz önünde yer değiştirir. `useMemo` + Fisher-Yates bu sırayı yalnızca `quizStep` değiştiğinde bir kez belirler.

</details>

---

## İlgili Notlar

- [[A03-ai-arac-katalogu-ve-secim-rehberi|AI Araç Kataloğu ve Seçim Rehberi]]
- [[V01-vaka-noteforge-full-stack-gelistirme|Vaka: NoteForge Full-Stack Geliştirme]]
- [[LAB01-ilk-uygulama-guvenli-agent-loop-ve-ab-kodu|Lab 01: Güvenli Agent Loop ve A/B Kodu]]

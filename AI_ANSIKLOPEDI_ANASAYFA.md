---
id: "ROOT-ANASAYFA"
baslik: "AI Mühendisliği Ansiklopedisi — Ana Sayfa"
aliases:
  - "AI Ansiklopedisi Ana Sayfa"
  - "AI_ANSIKLOPEDI_ANASAYFA"
katman: "SISTEM"
seviye: 1
tur: "harita"
durum: "aktif"
kritiklik: "cekirdek"
onkosul: []
cerceve: "genel"
kaynak: []
son_dogrulama: "2026-12-22"
tags:
  - "ai/sistem"
  - "ai/harita"
  - "ai/yol-haritasi"
---

# AI Mühendisliği Ansiklopedisi (1943 → 2026)

> Bu depo bir özet not yığını değil, yazılım mühendisliği öğrencisi için tasarlanmış **bilgi grafı tabanlı bir ansiklopedi ve çalışma sistemidir**.
> Hedef yalnızca iyi prompt yazmak değildir: yapay zekânın tarihsel ve matematiksel temelini kavramak, problemi doğru çerçevelemek, araçlarla güvenle üretmek ve sonucu doğrulanabilir kanıtlarla teslim etmektir.

Başlangıç haritası için: [[S00-ansiklopedi-moc|Master İçerik Haritası (MOC)]] · Graf mantığı için: [[S01-graf-ve-ogrenme-mimarisi|Graf ve Öğrenme Mimarisi]] · Güncel model ve protokol referansı için: [[S03-model-surum-ve-protokol-referansi|Model, Sürüm ve Protokol Referansı]].

---

## 1. Sekiz Bölümlü Ansiklopedi Haritası

`00_SISTEM` üst katmanı tüm kasayı yönetir; altındaki **8 içerik bölümü** ise tarihten üretime kapalı bir öğrenme ve mühendislik döngüsü oluşturur.

```mermaid
flowchart TD
    S["00_SISTEM (MOC, Graf, Doğruluk, Sözlük)"] --> T["01_TARIH_VE_EVRIM (1943-2026)"]
    T --> M["02_MATEMATIK_VE_KLASIK_AI (Cebir, Arama, Klasik ML)"]
    M --> D["03_DERIN_OGRENME_VE_MIMARILER (MLP, CNN, RNN, Transformer)"]
    D --> L["04_MODERN_LLM_VE_INFERENCE (Scaling, MoE, Reasoning, Multimodal)"]
    L --> U["05_MUHENDISLIK_VE_UYGULAMA (Bağlam, Prompt, API, RAG, Ajanlar)"]
    U --> G["06_GUVENLIK_ETIK_VE_HUKUK (OWASP 2025, Savunma, AB AI Yasası)"]
    G --> U
    U --> E["07_EVAL_MLOPS_VE_URETIM (Eval, Benchmark, Gözlem, Maliyet)"]
    U --> A["08_ARACLAR_VE_LABORATUVAR (CLI Araçlar, NoteForge, Python Lab)"]
    E --> S
    G --> S
```

| Klasör | Modül Kodları | Kapsam |
|---|---|---|
| `00_SISTEM/` | `S00`–`S05` | Master MOC, graf kuralları, teknik doğruluk disiplini, Aralık 2026 referansları, 80+ terimlik sözlük, yol haritası |
| `01_TARIH_VE_EVRIM/` | `T01`–`T04` | 1943 McCulloch-Pitts'ten 2026 reasoning, ajan ve AAIF/MCP/A2A çağına eksiksiz tarihçe |
| `02_MATEMATIK_VE_KLASIK_AI/` | `M01`–`M05` | Lineer cebir, olasılık, arama/oyun ağaçları, mantık, uzman sistemler, klasik ML ve optimizasyon |
| `03_DERIN_OGRENME_VE_MIMARILER/` | `D01`–`D06` | Nöron, backpropagation, CNN, RNN/LSTM, Transformer & Self-Attention, VAE/GAN/Difüzyon, MoE/SSM/Multimodal |
| `04_MODERN_LLM_VE_INFERENCE/` | `L01`–`L06` | Tokenization, Scaling Laws, LoRA/QLoRA, RLHF/DPO/GRPO hizalama, reasoning, KV cache, quantization ve açık ekosistem |
| `05_MUHENDISLIK_VE_UYGULAMA/` | `K01`–`K10`, `Y01`–`Y20`, `RAG01`, `AJ01` | Bağlam mühendisliği, prompt desenleri, ajan döngüsü, Claude Code, API, RAG, MCP ve A2A orkestrasyon |
| `06_GUVENLIK_ETIK_VE_HUKUK/` | `G01`–`G14`, `SEC01`, `HUK01`, `INT01` | Tehdit modeli, prompt injection, jailbreak, en az yetki, tedarik zinciri, OWASP LLM Top 10 (2025), AB AI Yasası ve KVKK/GDPR |
| `07_EVAL_MLOPS_VE_URETIM/` | `E01`–`E08`, `BM01`, `MLO01` | Eval tasarımı, geri besleme, benchmark tuzakları, maliyet ekonomisi, izleme ve LLMOps |
| `08_ARACLAR_VE_LABORATUVAR/` | `A01`–`A05`, `V01`–`V02`, `LAB00`–`LAB03` | Ortam kurulumu, araç yapılandırma rehberleri, NoteForge vaka çalışması, güvenli Python laboratuvarları ve bitirme projesi |

---

## 2. Üç Öğrenme Rotası

Tek bir doğru okuma sırası yoktur. Süre takvimi yerine **kazanım sırası ve geçiş ölçütü** kullanılır. Hangi rotayı seçersen seç, **[[G02-prompt-injection-nedir|G02 — Prompt Injection Nedir?]]** modülünü rotanın ilk üçte birinde oku; saldırı yüzeyini bilmeden yetenek eklemek teknik borç biriktirir.

### Rota 1 — Temelden İleriye (Lisans / Yüksek Lisans Omurgası)
Matematiksel sezgi, tarihsel bağlam ve modern mühendisliği birlikte inşa etmek isteyen öğrenciler için:
`LAB00` → `S02` → `T01` → `T02` → `T03` → `T04` → `M01`–`M05` → `D01`–`D06` → `L01`–`L06` → `K01`–`K10` → `G01`–`G02` → `Y01`–`Y20` → `RAG01` / `AJ01` → `G03`–`G14` → `E01`–`E08` → `LAB01`–`LAB02` → `LAB03`

### Rota 2 — Hızlı Mühendis (Bugün Kod ve Sistem Üretmek İsteyenler)
Önce çalışma mantığını ve güvenli bağlam tasarımını kurup hemen proje geliştirmek isteyenler için:
`LAB00` → `S02` → `S03` → `T04` → `K01` → `K02` → `K03` → `K05` → `G02` → `K07` → `K08` → `Y01` → `Y03` → `Y05` → `Y06` → `Y08` → `Y10` → `Y18` → `Y19` → `G11` → `E01` → `V01` → `LAB03`

### Rota 3 — Güvenlik, Denetim ve Araştırma (Red-Team / Araştırmacı)
Savunma mimarisi, tehdit modellemesi, yorumlanabilirlik ve regülasyon odaklı rota:
`S02` → `S03` → `T04` → `D04` → `D05` → `L04` → `K03` → `G01` → `G02` → `G03` → `G04` → `G05` → `G06` → `G07` → `G08` → `G09` → `G10` → `G11` → `G12` → `G13` → `G14` → `SEC01` → `HUK01` → `INT01` → `BM01`

---

## 3. Aşamalı Geçiş Ölçütü Disiplini

8 aşamalı uygulama disiplini: **yalnızca notu okumak "öğrenildi" sayılmaz.** Her aşamada önce kavramı incele, sonra küçük bir uygulama üret ve geçiş ölçütünü somut kanıtla doğrula.

| Aşama | Odak Modüller | Uygulama Görevi | Geçiş Ölçütü |
|---|---|---|---|
| 0 — Kurulum ve doğruluk | [[LAB00-ortam-kurulumu-ve-python-baslangic\|LAB00]], [[S02-teknik-dogruluk-ve-kaynak-disiplini\|S02]], [[S03-model-surum-ve-protokol-referansi\|S03]] | İzole `.venv` ortamında `ortam_kontrol.py` çalıştır; bir araç rehberindeki üç iddianın kanıt durumunu yaz, erişim yoksa "doğrulanmadı" kaydet. | Temiz Python 3.11+ ortamı doğrulanmalı; öneri, varsayım ve çalıştırılmış kontrolü ayırabilmelisin. |
| 1 — Model ve bağlam | [[T04-transformer-cagi-ve-buyuk-dil-modelleri\|T04]], [[K01-yapay-zeka-gercekte-nedir\|K01]], [[K02-token-ve-baglam-penceresi\|K02]] | Aynı problem için bir açıklama isteği ve bir araçla kontrol isteği hazırla; gerekli dosyaları ve yetkiyi ayır. | Modelin söylediği ile aracın gösterdiği farkı açıklayıp gereksiz bağlamı ayıklayabilmelisin. |
| 2 — Görev sözleşmesi | [[K03-baglam-muhendisligi\|K03]], [[K07-gorev-tanimi-ve-spesifikasyon\|K07]], [[Y02-prompt-muhendisligi-desenleri\|Y02]] | Belirsiz bir isteği hedef/girdi/kapsam/kabul kriteri/doğrulama sözleşmesine çevir; başarısız çıktıyı aynı kriterle iyileştir. | "Daha iyi yap" demeden hatayı, beklenen davranışı ve doğrulama yöntemini tarif edebilmelisin. |
| 3 — İş akışı | [[Y06-ai-ile-hata-ayiklama\|Y06]], [[Y08-test-odakli-ai-akisi\|Y08]], [[Y09-kod-inceleme-ai-ile\|Y09]] | Bir kaynak metni özetle, bir hata senaryosunu teşhis et veya küçük bir veriyi analiz et; doğrulama çıktısını kaydet. | Araştırma, kod veya analiz çıktısını kaynak ve gerçek kontrol sonucuyla teslim edebilmelisin. |
| 4 — Araç kullanımı | [[A03-ai-arac-katalogu-ve-secim-rehberi\|A03]], [[A01-claude-code-yapilandirma-ve-hooks\|A01]], [[A04-opencode-v2-referansi\|A04]] | Yetkili deneme ortamında ilgili dosyayı oku, en küçük değişikliği sınırla ve uygun kontrolü çalıştır (araç yoksa "çalıştırılmadı" tut). | Araç şemasını tahmin etmeden kullanabilmeli; izin ve kapsam ihlalini fark edebilmelisin. |
| 5 — Otomasyon | [[Y12-slash-komutlari-ve-skills\|Y12]], [[Y13-hooks-ve-otomasyon-kancalari\|Y13]], [[Y14-mcp-ve-dis-dunya-baglantisi\|Y14]], [[AJ01-ajan-protokolleri-ve-framework-karsilastirmasi\|AJ01]] | Tekrarlanan bir işi giriş/kapsam/adımlar/çıktı/kanıt/durma sınırıyla tanımla; başarı ve hata yolunu ayrı kontrol et. | Neden otomasyon gerektiğini açıklayabilmeli; uzun çalışma süresini tamamlanma kanıtı saymamalısın. |
| 6 — Bütünleşik proje | [[V01-vaka-noteforge-full-stack-gelistirme\|V01]], [[V02-vaka-interaktif-rehber-uygulamasi\|V02]] | NoteForge'un tek bir özelliği için çelişkileri çözüp belge, kapsam, kabul kriteri ve test planı hazırla; ardından uygula. | Her kod değişikliğinin gereksinim karşılığını ve test kanıtını gösterebilmelisin. |
| 7 — Kalite, güvenlik ve bitirme | [[G02-prompt-injection-nedir\|G02]], [[G11-guven-sinirlari-ve-en-az-yetki\|G11]], [[E01-degerlendirme-eval-tasarimi\|E01]], [[LAB03-bitirme-projesi-capstone-ve-rubrik\|LAB03]] | Normal, eksik veri, çelişkili kaynak ve %20 güvenlik vakalı eval kümesiyle [[LAB03-bitirme-projesi-capstone-ve-rubrik\|LAB03]] bitirme projesini `G0`–`G4` kapılarından geçir. | Daha iyi sonucu anlatıma bakarak değil ölçülebilir kanıtla seçebilmeli ve 100 puanlık rubrikten ≥75 almalısın. |

### Kişisel Çalışma Kaydı

| Aşama | Durum | Uygulama ve Kanıt | Kalan Konu |
|---|---|---|---|
| 0 — Doğruluk | Başlanmadı | — | — |
| 1 — Model ve bağlam | Başlanmadı | — | — |
| 2 — Görev sözleşmesi | Başlanmadı | — | — |
| 3 — İş akışı | Başlanmadı | — | — |
| 4 — Araç kullanımı | Başlanmadı | — | — |
| 5 — Otomasyon | Başlanmadı | — | — |
| 6 — Proje | Başlanmadı | — | — |
| 7 — Kalite ve güvenlik | Başlanmadı | — | — |

---

## 4. Obsidian Kullanımı ve Belge Düzeni

1. Bu klasörü Obsidian'da **Open folder as vault / Klasörü kasa olarak aç** seçeneğiyle aç. Başlangıç notu `README.md`, ana dizin haritası [[S00-ansiklopedi-moc|S00-ansiklopedi-moc]] dosyasıdır.
2. Tüm `.md` dosyaları **UTF-8 (BOM'suz)** ve **LF** satır sonuyla saklanır; ek topluluk eklentisi gerekmez.
3. Kasa `Dark Moss` teması ve klasör bazlı renkli graf görünümüyle önceden yapılandırılmıştır.
4. `tags`, `aliases`, `onkosul`, `durum` ve `son_dogrulama` YAML alanları arama ve filtreleme için standarttır.
5. Her bilginin **tek ana yeri** vardır: kopyalamak yerine `[[dosya-adi|Görünen Başlık]]` biçiminde bağlantı ver.

> [!info] Doğrulama ve Sorumluluk Notu
> Zaman duyarlı tüm model ID'leri, API parametreleri, OWASP LLM Top 10 (2025), AAIF/MCP/A2A ve AB AI Yasası tarihleri `2026-12-22` tarihinde [[S03-model-surum-ve-protokol-referansi|S03]] içinde toplanmıştır. Doğrulanamayan iddialar açıkça `doğrulama gerekli` etiketiyle işaretlenmiştir.

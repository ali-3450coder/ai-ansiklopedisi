<p align="center">
  <img src="assets/hero-3d.svg" alt="AI Mühendisliği Ansiklopedisi — 1943'ten 2026'ya 3D İnteraktif Bilgi Grafı" width="100%" />
</p>

<p align="center">
  <strong>Turing'den Reasoning ve Ajan Sistemlerine — Yazılım Mühendisleri İçin Doğrulanmış, Obsidian Uyumlu AI Mühendisliği Külliyatı</strong>
</p>

<p align="center">
  <a href="AI_ANSIKLOPEDI_ANASAYFA.md"><strong>🏠 Ana Sayfa</strong></a> ·
  <a href="08_ARACLAR_VE_LABORATUVAR/LAB00-ortam-kurulumu-ve-python-baslangic.md"><strong>⚙️ LAB00 Kurulum</strong></a> ·
  <a href="00_SISTEM/S00-ansiklopedi-moc.md"><strong>🗺️ Master MOC</strong></a> ·
  <a href="00_SISTEM/S01-graf-ve-ogrenme-mimarisi.md"><strong>🕸️ Graf Mimarisi</strong></a> ·
  <a href="00_SISTEM/S03-model-surum-ve-protokol-referansi.md"><strong>📌 Sürüm Referansı</strong></a> ·
  <a href="00_SISTEM/S04-sozluk-ve-kisaltmalar.md"><strong>📖 92 Terimlik Sözlük</strong></a> ·
  <a href="08_ARACLAR_VE_LABORATUVAR/LAB03-bitirme-projesi-capstone-ve-rubrik.md"><strong>🎓 LAB03 Capstone</strong></a>
</p>

<p align="center"><img src="assets/divider.svg" alt="" width="100%" /></p>

## Hızlı Bakış

| Metrik | Değer |
|---|---|
| **Kapsam** | **1943 → 2026** (Tarihçe, Matematik, Klasik AI, DL, LLM, RAG, Ajanlar, Güvenlik, Hukuk, LLMOps) |
| **İçerik Hacmi** | **9 klasör · 98 içerik dosyası** (+ bu `README.md`) · **92 terimlik sözlük** |
| **Doğrulama** | **`67/67`** Python kod bloğu `ast.parse` doğrulamalı · **13 alanlı** birleşik YAML frontmatter |
| **Biçim** | UTF-8 (no BOM) · LF satır sonu (`.gitattributes`) · **0** harici bağımlılık · **Obsidian hazır** |
| **Lisans** | Kod: [MIT](LICENSE) · Eğitim İçeriği: [CC BY-SA 4.0](LICENSE-CONTENT.md) · **© 2026 ali-3450coder** |

## Obsidian Kullanımı

Bu depo **tek başına ayrı bir Obsidian kasası** olarak (`.obsidian/` yapılandırması ve `Dark Moss` temasıyla, topluluk eklentisi gerekmeden) doğrudan açılabilir.

- Ana giriş notu **`AI_ANSIKLOPEDI_ANASAYFA.md`** olarak adlandırılmıştır.
- Kişisel oturum ve editör durumu dosyaları `.gitignore` ile dışlanmıştır; `sync` eklentisi kapalıdır.

<p align="center"><img src="assets/divider.svg" alt="" width="100%" /></p>

## Bölüm Yapısı

| Klasör | Kodlar | Adet | Kapsam |
|---|---|---:|---|
| [`00_SISTEM/`](00_SISTEM/) | `S00`–`S05` | 6 | Master MOC, graf kuralları, doğruluk disiplini, sürüm referansı, 92 terimlik sözlük, yol haritası |
| [`01_TARIH_VE_EVRIM/`](01_TARIH_VE_EVRIM/) | `T01`–`T04` | 4 | 1943–2026 AI tarihi, AI kışları, derin öğrenme, Transformer ve ajan çağı |
| [`02_MATEMATIK_VE_KLASIK_AI/`](02_MATEMATIK_VE_KLASIK_AI/) | `M01`–`M05` | 5 | Lineer cebir/istatistik, arama/oyun ağaçları, mantık/Bayes, klasik ML, RL temelleri |
| [`03_DERIN_OGRENME_VE_MIMARILER/`](03_DERIN_OGRENME_VE_MIMARILER/) | `D01`–`D06` | 6 | MLP/backprop, CNN/ResNet, RNN/LSTM/GRU, VAE/GAN/Difüzyon, Transformer, MoE/SSM/Multimodal |
| [`04_MODERN_LLM_VE_INFERENCE/`](04_MODERN_LLM_VE_INFERENCE/) | `L01`–`L06` | 6 | Tokenization, scaling laws, LoRA/QLoRA, RLHF/DPO/GRPO, reasoning, quantization/vLLM, açık ekosistem |
| [`05_MUHENDISLIK_VE_UYGULAMA/`](05_MUHENDISLIK_VE_UYGULAMA/) | `K01`–`K10`, `Y01`–`Y20`, `RAG01`, `AJ01` | 32 | Bağlam, prompt, yürütme, API, ileri hibrit RAG, AAIF/MCP/A2A ve ajan framework'leri |
| [`06_GUVENLIK_ETIK_VE_HUKUK/`](06_GUVENLIK_ETIK_VE_HUKUK/) | `G01`–`G14`, `SEC01`, `HUK01`, `INT01` | 17 | Tehdit modeli, injection, jailbreak, OWASP LLM Top 10 (2025), EU AI Act, KVKK/GDPR, yorumlanabilirlik |
| [`07_EVAL_MLOPS_VE_URETIM/`](07_EVAL_MLOPS_VE_URETIM/) | `E01`–`E08`, `BM01`, `MLO01` | 10 | Eval tasarımı, benchmarklar, LLM-as-a-Judge, MLOps/LLMOps, gözlemlenebilirlik ve SLO |
| [`08_ARACLAR_VE_LABORATUVAR/`](08_ARACLAR_VE_LABORATUVAR/) | `A01`–`A05`, `V01`–`V02`, `LAB00`–`LAB03` | 11 | Sıfırdan kurulum (`LAB00`), Claude Code, OpenCode V2, Antigravity, NoteForge ve İnteraktif Rehber vakaları, AST-güvenli Agent Loop, 20/20 cevap anahtarı ve Capstone (`LAB03`) |
| *(Kök)* | `AI_ANSIKLOPEDI_ANASAYFA` | 1 | Obsidian ana giriş sayfası |

<p align="center"><img src="assets/divider.svg" alt="" width="100%" /></p>

## Doğrulama ve Kapsam

- Tüm modüller tek merkezî bilgi grafı altında birleştirilmiş, iç bağlantıları ve güncel protokol/model bilgileri doğrulanmıştır.
- Format: UTF-8 (no BOM), LF satır sonu (`.gitattributes` ile korunur), 13 alanlı birleşik YAML frontmatter, `67/67` Python bloğu `ast.parse` doğrulamalı.
- Son doğrulama tarihi: **2026-12-23**.

## Lisans ve Katkı

Telif hakkı © 2026 **ali-3450coder**. Bu depo ikili lisans modeliyle sunulmaktadır:

- **Ders metinleri ve eğitim içeriği:** [Creative Commons Atıf-AynıLisanslaPaylaş 4.0 Uluslararası (CC BY-SA 4.0)](LICENSE-CONTENT.md)
- **Python kod ve laboratuvar örnekleri:** [MIT Lisansı](LICENSE)

Hata bildirimi, güncel sürüm/dokümantasyon düzeltmeleri ve yeni örnek önerileri için Pull Request veya Issue açabilirsiniz:

1. Tüm `.md` dosyalarını **UTF-8 (BOM'suz)** ve **LF** satır sonuyla saklayın.
2. 13 alanlı YAML frontmatter şemasını ve `[[dosya-adi|Görünen Başlık]]` bağlantı biçimini koruyun.
3. Zaman duyarlı iddiaları resmî dokümantasyonla doğrulayın; doğrulanamayan bilgileri `doğrulama gerekli` olarak işaretleyin.
4. Güvenlik açısından tehlikeli kalıpları (`eval`, kimlik doğrulamasız `0.0.0.0`, sabitlenmemiş `npx -y`, `root` DB hesabı vb.) çalışır örnek olarak eklemeyin.

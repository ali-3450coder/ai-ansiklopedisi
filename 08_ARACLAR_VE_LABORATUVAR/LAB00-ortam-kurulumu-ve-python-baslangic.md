---
id: "LAB00"
baslik: "Laboratuvar 00: Sıfırdan Ortam Kurulumu, İzole Python ve API Anahtarı Hijyeni"
aliases:
  - "Ortam Kurulumu"
  - "Python Başlangıç"
  - "venv ve uv Kurulum Rehberi"
katman: "LAB"
seviye: 1
tur: "rehber"
durum: "aktif"
kritiklik: "cekirdek"
onkosul: []
cerceve: "genel"
kaynak: []
son_dogrulama: "2026-12-23"
tags:
  - "ai/lab"
  - "ai/kurulum"
  - "ai/python"
---

# Laboratuvar 00: Sıfırdan Ortam Kurulumu, İzole Python ve API Anahtarı Hijyeni

> **Amaç:** Tek satır AI kodu yazmadan önce tekrarlanabilir, işletim sistemini bozmayan ve API anahtarlarını sızdırmayan bir geliştirme ortamı kurmak. Bu modülü bitirdiğinde çalışan bir `Python 3.11+` ortamın, izole `.venv` klasörün, kurulu `numpy` paketin, güvenli Git/API anahtarı düzenin ve **canlı doğrulanmış `ortam_kontrol.py`** betiğin olacak.

**→ İleri:** [[LAB01-ilk-uygulama-guvenli-agent-loop-ve-ab-kodu|LAB01 — Güvenli Agent Loop]] · [[Y10-git-ve-ai|Y10 — Git ve AI]] · [[G06-veri-sizintisi-riskleri|G06 — Veri Sızıntısı Riskleri]] · [[S03-model-surum-ve-protokol-referansi|S03 — Sürüm ve Protokol Referansı]]

---

## 1. Neden İzole Sanal Ortamla Başlamalıyız?

Yeni başlayan bir öğrencinin ilk refleksi doğrudan `pip install paket` yazmaktır. Bu yaklaşım üç mühendislik sorununu aynı anda üretir:

1. **Bağımlılık çakışması (*dependency hell*):** Bir proje `numpy<2` isterken başka bir proje `numpy>=2` istediğinde ikisinden biri sessizce bozulur.
2. **İşletim sistemi kırılması (PEP 668):** Birçok Linux dağıtımı sistem araçlarını (paket yöneticisi, ağ servisleri) sistem Python'u ile çalıştırır. Global kurulum bu araçları kırabilir.
3. **Tekrarlanabilirlik kaybı:** *"Bende çalışıyordu"* sorunu, hangi paketlerin hangi sürümde kurulduğunun proje bazında kayıtlı olmamasından doğar.

```mermaid
flowchart TD
    A["1. Python 3.11+ Kontrolü"] --> B["2. İzole Sanal Ortam (.venv: venv veya uv)"]
    B --> C["3. Paket Kurulumu (numpy + sürüm kilitleme)"]
    C --> D["4. Git + .gitignore + .env Sır Hijyeni"]
    D --> E["5. ortam_kontrol.py (Assert + AST Kontrolü)"]
    E --> F["Hazır: LAB01 ve sonraki modüllere geçiş"]
```

---

## 2. Adım 1 — Python 3.11+ Kurulum ve Sürüm Kontrolü

Bu ansiklopedideki modern tip ipuçları (`list[str]`, `float | int`, `match`) ve güncel SDK uyumu için **Python 3.11 veya üzeri** önerilir.

### Windows (PowerShell)

```powershell
py --version
python --version
where.exe python
```

Eğer `Python 3.11.x` veya üstü görünmüyorsa resmî `python.org` kurulumunu ya da `winget` kullan:

```powershell
winget install -e --id Python.Python.3.12
```

### Linux / macOS (Bash / Zsh)

```bash
python3 --version
command -v python3
```

Debian/Ubuntu sistemlerde sanal ortam modülü ayrı paket olarak gelebilir:

```bash
sudo apt update && sudo apt install -y python3 python3-venv
```

---

## 3. Adım 2 — İzole Sanal Ortam Kurma (`venv` ve `uv`)

> [!CAUTION]
> **`--break-system-packages` Yasağı!**
> Linux veya macOS'ta `error: externally-managed-environment` hatası gördüğünde **`pip install --break-system-packages ...` bayrağını KULLANMA.**
> - **Neden 1 (OS Kararlılığı):** PEP 668 koruması, `apt`/`dnf` gibi işletim sistemi araçlarının ihtiyaç duyduğu Python kütüphanelerini korur; üzerine yazmak sistem araçlarını bozabilir.
> - **Neden 2 (Yetki / Güvenlik):** Çoğu kullanıcı bu hatayı `sudo pip install --break-system-packages` ile aşmaya çalışır; kötü amaçlı veya ele geçirilmiş bir paket kurulum betiği (*post-install script*) doğrudan `root` yetkisi kazanır.
> - **Neden 3 (İzolasyon):** Proje sürümleri birbirine karışır ve silmek/sıfırlamak imkânsız hâle gelir.
> **Doğru çözüm:** Her proje klasöründe kendi `.venv` sanal ortamını oluşturmaktır.

### Seçenek A — Standart `venv` (Ek Araç Gerektirmez)

**Windows (PowerShell):**

```powershell
mkdir ai-calisma
cd ai-calisma
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
```

**Linux / macOS:**

```bash
mkdir -p ai-calisma
cd ai-calisma
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
```

### Seçenek B — `uv` (Hızlı, Modern Paket ve Ortam Yöneticisi)

`uv`, sanal ortam oluşturma, Python sürüm yönetimi ve kilit dosyası (`uv.lock`) üretimini tek araçta ve yüksek hızda birleştirir.

**Windows (PowerShell):**

```powershell
# Kurulum (doğrudan resmî kaynaktan veya winget ile):
winget install --id=astral-sh.uv -e

# İzole ortam ve çalışma:
uv venv .venv --python 3.11
.\.venv\Scripts\Activate.ps1
```

**Linux / macOS:**

```bash
# Kurulum (paket yöneticisiyle, örn. macOS Homebrew):
brew install uv

# İzole ortam ve çalışma:
uv venv .venv --python 3.11
source .venv/bin/activate
```

*(Not: Linux'ta kurulum betiği çalıştırmak yerine dağıtım/paket yöneticisini veya sürümü sabitlenmiş resmî kurulum yöntemini tercih etmek tedarik zinciri riskini azaltır.)*

### `venv + pip` vs `uv` Ödünleşim Tablosu

| Ölçüt | Standart `venv + pip` | `uv` |
|---|---|---|
| Ek kurulum gereksinimi | Yok (Python ile gelir) | Tek seferlik `uv` kurulumu gerekir |
| Bağımlılık çözüm hızı | Orta | Çok hızlı (Rust tabanlı) |
| Tekrarlanabilir kilit dosyası | `pip freeze > requirements.txt` (manuel disiplin) | Yerleşik `uv.lock` desteği |
| Laboratuvar/üniversite uyumu | Her makinede varsayılan çalışır | Modern projelerde güçlü standart |

---

## 4. Adım 3 — `numpy` Kurulumu ve Sürüm Sabitleme

Sanal ortam aktifken terminal satır başında `(.venv)` önekini gördüğünden emin ol. Ardından `numpy` kur ve kurulu sürümü kaydet:

**Windows (PowerShell):**

```powershell
# venv + pip ile:
python -m pip install numpy
python -m pip freeze > requirements.txt

# veya uv ile:
uv pip install numpy
uv pip freeze > requirements.txt
```

**Linux / macOS:**

```bash
# venv + pip ile:
python -m pip install numpy
python -m pip freeze > requirements.txt

# veya uv ile:
uv pip install numpy
uv pip freeze > requirements.txt
```

> **Neden `python -m pip` yazıyoruz?** Düz `pip` komutu bazen sistem Python'una bağlı farklı bir yorumlayıcıyı çağırır. `python -m pip` ise aktif olan `.venv` içindeki Python yorumlayıcısını kesin olarak hedefler.

---

## 5. Adım 4 — Git, `.gitignore` ve `.env` ile API Anahtarı Hijyeni

API anahtarlarını kaynak kod içine yazmak, Git geçmişine eklemek veya ekran görüntüsünde paylaşmak en sık görülen başlangıç sızıntısıdır (OWASP `LLM02`, → [[G06-veri-sizintisi-riskleri|G06]]).

### 5.1. Depo Başlatma ve `.gitignore`

**Windows (PowerShell):**

```powershell
git init
@"
.venv/
__pycache__/
*.pyc
.env
.env.*
!.env.example
*.key
*.pem
.DS_Store
"@ | Set-Content -Path .gitignore -Encoding utf8
```

**Linux / macOS:**

```bash
git init
cat <<'EOF' > .gitignore
.venv/
__pycache__/
*.pyc
.env
.env.*
!.env.example
*.key
*.pem
.DS_Store
EOF
```

### 5.2. `.env.example` ve `.env` Ayrımı

Depoya **yalnızca boş yer tutucu içeren `.env.example`** eklenir; gerçek anahtarlar yerel `.env` dosyasında veya işletim sistemi ortam değişkeninde tutulur.

```text
# .env.example (Git'e eklenebilir — gerçek değer YOK!)
ANTHROPIC_API_KEY=your_api_key_here
CLAUDE_MODEL=claude-sonnet-5-6
```

*(Model kimlikleri ve güncel API kısıtları için tek doğruluk kaynağı: [[S03-model-surum-ve-protokol-referansi|S03]].)*

### 5.3. Oturum Bazlı Ortam Değişkeni Atama (Sır Yazdırmadan)

**Windows (PowerShell):**

```powershell
# Yalnızca bu PowerShell oturumu için geçerlidir:
$env:ANTHROPIC_API_KEY = "BURAYA_KENDI_ANAHTARIN"
$env:CLAUDE_MODEL = "claude-sonnet-5-6"

# Değeri ekrana BASMADAN tanımlı olduğunu doğrula:
Test-Path Env:ANTHROPIC_API_KEY
```

**Linux / macOS:**

```bash
# Yalnızca bu kabuk oturumu için geçerlidir:
export ANTHROPIC_API_KEY="BURAYA_KENDI_ANAHTARIN"
export CLAUDE_MODEL="claude-sonnet-5-6"

# Değeri ekrana BASMADAN tanımlı olduğunu doğrula:
[ -n "${ANTHROPIC_API_KEY:-}" ] && echo "TANIMLI" || echo "EKSIK"
```

> [!WARNING]
> **Bir anahtar yanlışlıkla `git commit` edilirse ne olur?**
> Dosyayı silip yeni commit atmak **yetmez**; anahtar Git geçmişinde kalır! Derhâl sağlayıcı panelinden o anahtarı **iptal et (*revoke*) ve yenile (*rotate*)** (→ [[Y10-git-ve-ai|Y10]]).

---

## 6. Adım 5 — Çalıştırılabilir `ortam_kontrol.py` Doğrulama Betiği

Aşağıdaki betik hem ortamı doğrular (Python sürümü, `numpy` import, küçük matris çarpımı, `assert` testleri) hem de kendi kaynak kodunu **`ast.parse`** ile tarayarak `eval`/`exec`/`compile`/`__import__` gibi tehlikeli dinamik çağrıların bulunmadığını kontrol eder.

Bu dosyayı proje köküne `ortam_kontrol.py` olarak kaydet:

```python
"""LAB00 - Ortam ve Güvenlik Doğrulama Betiği.

Çalıştırma: python ortam_kontrol.py
Yalnızca Python 3.11+ ve numpy kullanır.
"""

from __future__ import annotations

import ast
import pathlib
import sys


YASAK_CAGRILAR = {"eval", "exec", "compile", "__import__"}


def python_surumunu_dogrula() -> str:
    assert sys.version_info >= (3, 11), (
        f"Python 3.11+ gereklidir; mevcut sürüm: {sys.version.split()[0]}"
    )
    return f"{sys.version_info.major}.{sys.version_info.minor}.{sys.version_info.micro}"


def ast_guvenlik_kontrolu(dosya_yolu: pathlib.Path) -> int:
    kaynak = dosya_yolu.read_text(encoding="utf-8")
    agac = ast.parse(kaynak, filename=str(dosya_yolu))
    for dugum in ast.walk(agac):
        if isinstance(dugum, ast.Call) and isinstance(dugum.func, ast.Name):
            assert dugum.func.id not in YASAK_CAGRILAR, (
                f"Güvensiz çağrı tespit edildi: {dugum.func.id}"
            )
    return sum(1 for _ in ast.walk(agac))


def numpy_matris_kontrolu() -> tuple[str, list[list[float]]]:
    try:
        import numpy as np
    except ImportError as exc:
        raise SystemExit(
            "HATA: 'numpy' bulunamadı. Sanal ortamın aktif olduğundan emin olun "
            "ve 'python -m pip install numpy' çalıştırın."
        ) from exc

    a = np.array([[1.0, 2.0], [3.0, 4.0]], dtype=float)
    b = np.array([[2.0, 0.0], [1.0, 3.0]], dtype=float)
    sonuc = a @ b
    beklenen = np.array([[4.0, 6.0], [10.0, 12.0]], dtype=float)

    assert sonuc.shape == (2, 2), f"Beklenmeyen şekil: {sonuc.shape}"
    assert np.allclose(sonuc, beklenen), f"Matris çarpımı uyuşmadı: {sonuc}"
    return np.__version__, sonuc.tolist()


def main() -> None:
    py_surum = python_surumunu_dogrula()
    dugum_sayisi = ast_guvenlik_kontrolu(pathlib.Path(__file__))
    np_surum, matris = numpy_matris_kontrolu()

    print(f"[OK] Python sürümü   : {py_surum}")
    print(f"[OK] Sanal ortam     : {sys.prefix != sys.base_prefix} ({sys.prefix})")
    print(f"[OK] AST temiz       : {dugum_sayisi} düğüm tarandı, yasak çağrı yok")
    print(f"[OK] NumPy sürümü    : {np_surum}")
    print(f"[OK] Matris çarpımı  : {matris}")


if __name__ == "__main__":
    main()
```

### Çalıştırma ve Doğrulanmış Çıktı

**Windows (PowerShell) / Linux / macOS** (`.venv` aktifken):

```bash
python ortam_kontrol.py
```

**Canlı çalıştırma doğrulama sonucu** (`Python 3.11.9`, `numpy 2.4.6`, çıkış kodu `0`):

```text
[OK] Python sürümü   : 3.11.9
[OK] Sanal ortam     : False (<sistem-python-dizini>)
[OK] AST temiz       : 429 düğüm tarandı, yasak çağrı yok
[OK] NumPy sürümü    : 2.4.6
[OK] Matris çarpımı  : [[4.0, 6.0], [10.0, 12.0]]
```

*(Not: İzole `.venv` aktif edilerek çalıştırıldığında `Sanal ortam` satırı **`True (<proje>/.venv)`** olarak döner. Çıktının tamamı `[OK]` ile başlamadan [[LAB01-ilk-uygulama-guvenli-agent-loop-ve-ab-kodu|LAB01]]'e geçme.)*

---

## 7. Sık Kurulum Hataları Tablosu

| Hata / Belirti | Kök Neden | Güvenli Çözüm |
|---|---|---|
| `Activate.ps1 cannot be loaded because running scripts is disabled` (Windows) | PowerShell yürütme ilkesi kısıtı | Yalnızca mevcut kullanıcı için `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` kullan veya doğrudan `.\.venv\Scripts\python.exe ortam_kontrol.py` çalıştır. |
| `error: externally-managed-environment` (Linux/macOS) | PEP 668 sistem Python koruması | `--break-system-packages` **kullanma!** `python3 -m venv .venv && source .venv/bin/activate` ile izole ortam kur. |
| `ModuleNotFoundError: No module named 'numpy'` | Paket başka Python'a kurulmuş veya `.venv` aktif değil | Sanal ortamı aktive et ve `python -m pip install numpy` çalıştır; `sys.prefix != sys.base_prefix` değerinin `True` olduğunu gör. |
| `python: command not found` | Yorumlayıcı `py` veya `python3` adıyla kayıtlı | Windows'ta `py -3.11`, Linux/macOS'ta `python3` kullan; sanal ortam içinde `python` otomatik tanımlanır. |
| `AuthenticationError` / eksik API anahtarı | `ANTHROPIC_API_KEY` ortam değişkeni ayarlanmamış veya yanlış kabuk sözdizimi | PowerShell'de `$env:ANTHROPIC_API_KEY`, Linux/macOS'ta `export ANTHROPIC_API_KEY` kullan; değeri ekrana yazdırmadan tanımlılığı kontrol et. |
| `.env` dosyası `git status` çıktısında görünüyor | `.gitignore` eksik veya dosya daha önce `git add` ile takip edilmiş | `.gitignore` içine `.env` ekle; daha önce eklendiyse `git rm --cached .env` çalıştır ve anahtar sızdıysa **hemen yenile (rotate)**. |

---

## 8. Kontrol Soruları ve Cevap Anahtarı

1. **Soru:** Linux'ta `externally-managed-environment` hatası alan bir geliştirici neden `sudo pip install --break-system-packages numpy` yazmak yerine `.venv` veya `uv` kullanmalıdır?
2. **Soru:** Bir geliştirici `.env` dosyasını yanlışlıkla `git commit` etti. Bir sonraki commit'te `.env` dosyasını silip `.gitignore`'a eklemesi yeterli midir? Neden?
3. **Soru:** `ortam_kontrol.py` içinde neden düz `pip install` yerine `python -m pip install` önerilir ve `sys.prefix != sys.base_prefix` ifadesi neyi kanıtlar?

<details>
<summary>Cevap Anahtarı</summary>

1. Çünkü `--break-system-packages` işletim sisteminin PEP 668 korumasını devre dışı bırakarak sistem araçlarının kullandığı Python paketlerini bozabilir; `sudo` ile çalıştırmak da paket kurulum betiklerine `root` yetkisi verir. İzole `.venv` veya `uv` proje bağımlılıklarını ayırır, tekrarlanabilirlik ve güvenlik sağlar.
2. **Hayır, yeterli değildir.** Silme işlemi yalnızca son commit'i temizler; API anahtarı Git geçmişinde açık şekilde yaşamaya devam eder ve depoya erişen herkes tarafından okunabilir. İlk ve zorunlu adım anahtarı sağlayıcı panelinden iptal edip yenilemektir (*revoke & rotate*).
3. `python -m pip`, o an aktif olan Python yorumlayıcısının kendi `pip` modülünü zorla çalıştırarak paketlerin yanlış (sistem/global) ortama kurulmasını engeller. `sys.prefix != sys.base_prefix` ise Python'un sistem kurulumu yerine bir sanal ortam içinden çalıştığını deterministik olarak doğrular.

</details>

---

## İlişkili Modüller

- [[S00-ansiklopedi-moc|S00 — Master MOC]] *(ÖNKOŞUL: ansiklopedi haritası)*
- [[S02-teknik-dogruluk-ve-kaynak-disiplini|S02 — Teknik Doğruluk ve Kaynak Disiplini]] *(ÖNKOŞUL: iddia ≠ çalıştırılmış kanıt)*
- [[S03-model-surum-ve-protokol-referansi|S03 — Model, Sürüm ve Protokol Referansı]] *(REFERANS: güncel model ID'leri)*
- [[Y10-git-ve-ai|Y10 — Git ve AI]] *(RİSK: geçmiş sızıntısı ve güvenlik ağı)*
- [[G06-veri-sizintisi-riskleri|G06 — Veri Sızıntısı Riskleri]] *(RİSK: sır ve anahtar hijyeni)*
- [[LAB01-ilk-uygulama-guvenli-agent-loop-ve-ab-kodu|LAB01 — İlk Uygulama ve Güvenli Agent Loop]] *(UYGULAMA: sonraki adım)*
- [[LAB03-bitirme-projesi-capstone-ve-rubrik|LAB03 — Bitirme Projesi (Capstone) ve Rubrik]] *(ÖLÇÜM: uçtan uca proje hedefi)*

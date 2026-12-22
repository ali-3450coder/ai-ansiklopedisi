---
id: "V01"
baslik: "Vaka Çalışması: NoteForge Full-Stack Backend Geliştirme Akışı"
aliases:
  - "NoteForge Vaka Çalışması"
  - "NoteForge REST API"
  - "Cowork ve Claude Code İş Akışı"
katman: "LAB"
seviye: 3
tur: "vaka"
durum: "aktif"
kritiklik: "standart"
onkosul:
  - "A01-claude-code-yapilandirma-ve-hooks"
  - "A02-claude-code-skill-ve-komut-referansi"
cerceve: "genel"
kaynak: []
son_dogrulama: "2026-12-22"
tags:
  - "ai/lab"
  - "ai/vaka"
  - "ai/noteforge"
  - "ai/fastapi"
---

# Vaka Çalışması: NoteForge Full-Stack Backend Geliştirme Akışı

> **Amaç:** Gerçek bir backend REST API projesi (**NoteForge** — FastAPI + MySQL + SQLAlchemy) üzerinden; **Planlama → Dokümantasyon (Cowork) → Teknik Çelişki Denetimi → Geliştirme Oturumu (Claude Code) → Özel Skill Üretimi** hattını uçtan uca incelemek ve AI destekli geliştirme sırasında sık yapılan teknik/güvenlik hatalarını (`PyMySQL` async uyumsuzluğu, `root` DB hesabı, Türkçe `I/İ` eşlemesi, `UNSET` sentinel vs `model_fields_set`) düzeltmek.

> **Kapsam notu:** Bu depoda çalışan bir NoteForge uygulaması yoktur; aşağıda adı geçen `app/` ve `docs/` yolları hedef proje şablonudur. Geliştirme aşamaları, dokümantasyon görevi ve örnek geliştirme oturumu bu modülde bütünleşik olarak sunulur.

---

## 1. Doğrulanmış Ürün ve Sürüm Notları (2026-12-22)

- **Oracle MySQL 9.6.0 Innovation:** **20 Ocak 2026**'da yayımlanan gerçek **Innovation** sürümüdür (`MD5()`/`SHA1()` işlevlerinin opsiyonel `classic_hashing` bileşenine taşınması, JSON duality view tablo düzeyi DML etiketleri, SQL katmanında yabancı anahtar yönetimi).
- **Claude Cowork:** Anthropic'in Claude Code ajan mimarisini bilgi işçilerine ve genel üretkenliğe taşıyan; web/masaüstü/mobilde yerel/bulut dosyalar, korumalı dahili tarayıcı ve zamanlanmış görevlerle çalışan gerçek ürünüdür.

---

## 2. 8 Aşamalı Geliştirme Hattı

| Aşama | Görev | Kaynaktaki Araç Önerisi | Çıkış Kapısı (Doğrulama) |
| :---: | --- | --- | --- |
| 1 | Planlama ve mimari | Claude Chat | Çelişkisi giderilmiş mimari karar listesi |
| 2 | PRD ve teknik spec | **Cowork** — dosya üretimi | 3 spec dosyası tutarlı mı? |
| 3 | Proje iskeleti | Claude Code — terminal | Uygulama ayağa kalkıyor ve DB bağlantısı çalışıyor mu? |
| 4 | Feature geliştirme | Claude Code — ana geliştirme döngüsü | Endpoint'ler spec'e uygun mu? |
| 5 | Skills entegrasyonu | Claude Code + Skills | `SKILL.md` dosyaları doğru tetikleniyor mu? |
| 6 | MCP bağlantısı | Claude Code + MCP server | İzinler en az ayrıcalıkla tanımlı mı? |
| 7 | Test ve review | Claude Code — subagents | Testler yeşil ve diff temiz mi? |
| 8 | Dokümantasyon ve export | **Cowork** | Nihai dokümanlar kodla eşleşiyor mu? |

```mermaid
flowchart LR
    S1["1. Planlama (Chat)"] --> S2["2. PRD & Spec (Cowork)"]
    S2 --> G{"Teknik Kontrol Kapısı (10 Madde)"}
    G --> S3["3. İskelet (Claude Code)"]
    S3 --> S4["4. Feature Döngüsü"]
    S4 --> S5["5. Skills"]
    S5 --> S6["6. MCP"]
    S6 --> S7["7. Test & Review (Subagents)"]
    S7 --> S8["8. Doküman & Export (Cowork)"]
```

> Bu bir araç dağılımı örneğidir; her aşamada ayrı araç kullanmak zorunlu değildir. **Bir aşamanın çıktısı doğrulanmadan bir sonraki aşamayı tamamlandı saymayın.**

---

## 3. Uygulamadan Önce Çözülmesi Gereken 10 Teknik Kontrol ve Çelişki

AI'nin ürettiği ilk spec ve şablonlar genellikle kulağa doğru gelen ama çalışma zamanında kırılan **gizli çelişkiler** taşır. NoteForge örneğinde yakalanan 10 kritik nokta:

| # | Sorun / Çelişki | Neden Kritik? | Doğru Mühendislik Çözümü |
| :---: | --- | --- | --- |
| 1 | **SQLAlchemy `async` + `PyMySQL`** | `PyMySQL` **senkron** bir sürücüdür; SQLAlchemy `asyncio` motoruyla doğrudan async sürücü gibi çalışmaz. | `aiomysql` (`mysql+aiomysql://...`) veya `asyncmy` (`mysql+asyncmy://...`) gibi gerçek async sürücü seçin ve bağlantı URL'si/oturum davranışını gerçek ortamda doğrulayın. |
| 2 | **MySQL 9.6 sözdizimi** | Özgün notta sürüm doğrulanmamıştı; 2026-12-22 itibarıyla **9.6.0 Innovation** gerçektir. | Kurulu DB sürümünü (`SELECT VERSION();`) ve kullanılan SQL/indeks özelliklerini (örn. `classic_hashing`) doğrulayın. |
| 3 | **`root` DB hesabı (`SEC-11`)** | Uygulamayı `root` ile bağlamak tek bir SQLi/sızıntıda tüm DB sunucusunu ele geçirir. | **En az yetkili uygulama kullanıcısı** (`noteforge_app`) oluşturun ve bağlantı dizesini `.env` (`DATABASE_URL`) üzerinden okuyun; sırrı asla dokümana/Git'e koymayın. |
| 4 | **`PATCH`: `model_fields_set` vs `UNSET` sentinel** | Alanın hiç gönderilmemesi (değiştirme) ile açık `null` gönderilmesi (temizle) farklı durumlardır; iki yöntem aynı mekanizma değildir. | Birini açıkça seçin (Pydantic v2'de `model_fields_set` veya özel `UNSET` sentinel) ve örnek JSON istekleriyle test edin. |
| 5 | **Türkçe `I`/`İ` eşlemesi** | Python'da `"İ".lower()` birleşik nokta (`'i\u0307'`) üretebilir; `"I".lower()` ise Türkçe `'ı'` yerine İngilizce `'i'` olur! | Dönüşüm sırasını **önce `İ→i`, `I→ı`**, sonra `lower()` ve `NFC` olarak sabitleyin; birim testleriyle doğrulayın. |
| 6 | **`LIKE` vs `FULLTEXT` arama** | Metot adının `full_text_search` olması, arkada `FULLTEXT` indeksi kullanıldığı anlamına gelmez. | MVP'de `LIKE '%q%'` kullanılıyorsa adını dürüstçe koyun ve performans sınırını belgeleyin; gerçek `FULLTEXT` için DDL indeksi + `MATCH ... AGAINST` gerekir. |
| 7 | **Kullanıcı başına etiket limiti (100)** | Yalnızca DDL/spec yorum satırına *"max 100"* yazmak eşzamanlı isteklerde limiti korumaz (*race condition*). | Transaction kilidi (`SELECT ... FOR UPDATE` veya kullanıcı satırı kilidi) + servis katmanı kontrolü tasarlayın. |
| 8 | **Pinned notlar + Cursor pagination** | Sabitlenen notlar ve cursor birlikte kullanıldığında atlama (*skip*), tekrar (*duplicate*) ve sayfa boyutu bozulması oluşur. | Cursor, sıralama anahtarıyla birebir uyumlu olmalıdır; MVP'de pinned notların yalnızca ilk sayfada gelmesi ve cursor'un unpinned kayıtları takip etmesi sözleşmeye yazılır. |
| 9 | **Refresh token rotation, logout ve sahiplik** | *"Kasıtlı tasarım"* ifadesi tek başına güvenlik/sözleşme açıklaması değildir. | Eski token iptali (*revoke*), tekrar kullanım tespiti (*reuse detection*), 404-over-403 sahiplik politikası ve logout davranışını açıkça belgeleyin. |
| 10 | **Fixture kuralı** | *"Hiç yeni fixture açma"* mutlak yasağı test kalitesini düşürüp aşırı şişkin paylaşımlı fixture yaratabilir. | Mevcut `conftest.py` fixture'larını tercih edin; ihtiyaç kanıtlanırsa hedefli ve küçük yeni fixture ekleyin. |

---

## 4. Cowork Dokümantasyon Görev Şablonu

*(SEC-11 düzeltmeli: `root` geliştirme hesabı yerine en az yetkili `.env` kullanıcısı!)*

```text
Görev: NoteForge REST API projesi için proje dokümantasyonu oluştur.

Proje: Saf backend REST API — not tutma uygulaması
Stack: Python, FastAPI, MySQL 9.6, SQLAlchemy 2.0 (async — aiomysql/asyncmy sürücüsünü doğrula;
       kaynak taslaktaki PyMySQL senkrondur!), Alembic, Pydantic v2, pytest

Veritabanı bilgileri (SEC-11 — en az yetkili kullanıcı, sırlar .env içinde):
- Host: localhost, Port: 3306
- User: noteforge_app (yalnızca ilgili veritabanında SELECT/INSERT/UPDATE/DELETE;
  migration için ayrı geçici yetkili hesap veya CI adımı)
- Bağlantı: .env içindeki DATABASE_URL ortam değişkeninden okunur (düz metin şifre yazılmaz)
- Charset: utf8mb4

Şu dosyaları oluştur:

1. docs/PRD.md
   - Proje amacı ve kapsamı
   - Kullanıcı hikayeleri (not CRUD, etiket yönetimi, arama, arşiv, pin)
   - Fonksiyonel gereksinimler
   - Fonksiyonel olmayan gereksinimler (performans, güvenlik, ölçeklenebilirlik)
   - MVP kapsamı vs sonraki fazlar

2. docs/TECHNICAL_SPEC.md
   - Tam proje dizin yapısı (ağaç formatında)
   - Veritabanı şeması (tablolar, kolonlar, tipler, ilişkiler, indexler) — MySQL 9.6 syntax
   - SQLAlchemy async model tanımları
   - Servis katmanı mimarisi (router → service → repository pattern)
   - Hata yönetimi stratejisi (custom exceptions, HTTP status mapping)
   - Test stratejisi (unit, integration, fixtures)

3. docs/API_SPEC.md
   - Tüm endpoint listesi (method, path, açıklama)
   - Her endpoint için request/response JSON şemaları
   - HTTP durum kodları ve hata formatları
   - Pagination (cursor-based), filtreleme ve sıralama kuralları
   - Rate limiting notları

Her dosya Türkçe, profesyonel ve geliştirici tarafından doğrudan kullanılabilir
formatta olsun. Markdown kullan.
```

### En Az Yetkili MySQL Kullanıcı Şablonu (`SEC-11`)

```sql
-- Önceki kaynak anti-pattern'i: "root" hesabını uygulamada kullanmak!
-- Güvenli yaklaşım: yalnızca noteforge veritabanına erişebilen uygulama kullanıcısı:
CREATE DATABASE IF NOT EXISTS noteforge
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;

CREATE USER 'noteforge_app'@'127.0.0.1' IDENTIFIED BY '<GUCLU_PAROLA_ENV_DEN>';
GRANT SELECT, INSERT, UPDATE, DELETE ON noteforge.* TO 'noteforge_app'@'127.0.0.1';
FLUSH PRIVILEGES;
```

`.env.example` *(Git'e örnek olarak girer; gerçek `.env` dosyası `.gitignore`'da olmalıdır)*:

```env
DATABASE_URL=mysql+asyncmy://noteforge_app:<PAROLA>@127.0.0.1:3306/noteforge?charset=utf8mb4
```

---

## 5. 7 Adımlık Örnek Claude Code Geliştirme Oturumu

> Aşağıdaki içerik bir **oturum yönlendirme şablonudur**; geliştirme veya testlerin tamamlandığını göstermez.

### Adım 1 — Ortamı Başlatma

```bash
# 1. Proje dizinine git
cd ~/noteforge

# 2. Claude Code'u başlat
claude
```

### Adım 2 — Belgeleri Okuma (Önce Anla, Sonra Kodla)

```text
Merhaba. Bu proje için docs/ klasöründe hazır bir teknik spec var.
Önce şu dosyaları oku: docs/TECHNICAL_SPEC.md, docs/API_SPEC.md, docs/PRD.md

Okuduğunda bana özet geç ve anlamadığın veya çelişkili bulduğun noktaları söyle.
Kod yazmaya henüz başlama.
```

### Adım 3 — 10 Mimari Kararı İşleme ve `CLAUDE.md` Oluşturma

```text
Şu kararlar alındı, spec dosyalarını güncelle:

1. Rate limit: API_SPEC geçerli, PRD'deki eski — PRD'yi API_SPEC ile uyumlu hale getir
2. Cursor: sort parametresine göre (updated_at, id) veya (created_at, id) encode et
3. Token rotation: refresh kullanılınca eski token revoke edilir — TECHNICAL_SPEC'e ekle
4. PATCH null: sentinel UNSET pattern — NoteUpdate şemasına açıklama ekle
5. Pin + cursor: MVP'de pinned notlar her zaman başta, cursor sadece unpinned takip eder
6. Tag limiti: kullanıcı başına max 100 etiket — DDL'e ve API_SPEC'e ekle
   (uygulama katmanında transaction/kilit kontrolü ile!)
7. VALIDATION_ERROR: REQUEST_VALIDATION_ERROR ile birleştir, API_SPEC tablosuna ekle
8. Türkçe normalize: locale-aware mapping — TECHNICAL_SPEC'e implementasyon notu ekle
9. Search sort: created_at_asc seçeneğini GET /notes/search'e ekle
10. Logout: token iptali/davranışı açıkça tanımlandı — API_SPEC'e açıklama notu ekle

Spec güncellemelerini bitirince bu proje için CLAUDE.md oluştur.
CLAUDE.md şunları içersin:
- Proje özeti (3 satır max)
- Stack ve versiyonlar (async sürücü doğrulanmış olarak: aiomysql veya asyncmy)
- Dizin yapısı kuralları
- Kod kuralları (async zorunlu, Pydantic v2 model_config, UNSET pattern nerede kullanılır)
- MySQL bağlantı: 127.0.0.1:3306, en az yetkili kullanıcı (DATABASE_URL via .env), utf8mb4
  [SEC-11: root hesabı kullanılmaz!]
- Test komutu
- Kesinlikle yapılmayacaklar (sync kod yazma, print() debug, bare except, düz metin şifre, vs.)

Bitince sadece "tamamlandı" de ve hangi dosyaları değiştirdiğini listele.
```

### Adım 4 — Not Endpointlerini Geliştirme

```text
CLAUDE.md'yi oku. Sonra sırayla yaz:

1. app/schemas/note.py
   - NoteCreate, NoteUpdate (UNSET sentinel — model_fields_set pattern)
   - NoteResponse, NoteListResponse

2. app/repositories/note_repository.py
   - get_by_id, get_all (cursor pagination, pin-aware ORDER BY), create, update, delete
   - selectinload ile tag ilişkisi
   - Cursor: sort parametresine göre (updated_at,id) veya (created_at,id) encode

3. app/services/note_service.py
   - create, get, list, update, delete
   - Sahiplik kontrolü: 404 over 403
   - PATCH: model_fields_set üzerinden sadece gelen alanları güncelle
   - Pin + cursor MVP kuralı: pinned notlar başta, cursor unpinned takip eder

4. app/api/v1/endpoints/notes.py
   - POST /notes
   - GET /notes (cursor pagination, sort, pin filter)
   - GET /notes/{id}
   - PATCH /notes/{id}
   - DELETE /notes/{id}
   - POST /notes/{id}/pin, DELETE /notes/{id}/pin
   - POST /notes/{id}/archive, DELETE /notes/{id}/archive

5. app/core/pagination.py
   - encode_cursor, decode_cursor
   - CursorPage response şeması

6. app/api/v1/router.py — notes router'ı include et

Kaynak: docs/API_SPEC.md notes bölümü, docs/TECHNICAL_SPEC.md cursor pagination §6.
Sadece bu dosyalar. Bitti mi "notes tamamlandı" de, dosya listesi ver.
```

### Adım 5 — Etiket Yönetimini Geliştirme

```text
CLAUDE.md'yi oku. Sonra sırayla yaz:

1. app/schemas/tag.py
   - TagCreate, TagResponse, TagListResponse
   - TagNoteAssign, TagNoteRemove

2. app/repositories/tag_repository.py
   - get_by_id, get_by_user, get_by_name_and_user
   - create, delete
   - assign_to_note, remove_from_note, get_tags_for_note
   - NOT: note_repository içindeki get_tags_by_ids_for_user buraya taşı

3. app/services/tag_service.py
   - create_tag, list_tags, delete_tag
   - assign_tag_to_note, remove_tag_from_note
   - Türkçe normalize: TagService.normalize_name() — İ→i, I→ı mapping
   - Kullanıcı başına max 100 tag limiti — TagLimitExceeded exception
   - Nota max 20 tag limiti — FR-13

4. app/api/v1/endpoints/tags.py
   - POST /tags
   - GET /tags
   - DELETE /tags/{id}
   - POST /notes/{note_id}/tags/{tag_id}
   - DELETE /notes/{note_id}/tags/{tag_id}

5. app/api/v1/router.py — tags router include et

Kaynak: docs/API_SPEC.md tags bölümü.
Sadece bu dosyalar. Bitti mi "tags tamamlandı" de, dosya listesi ver.
```

### Adım 6 — Aramayı Geliştirme

```text
CLAUDE.md'yi oku. Sonra sırayla yaz:

1. app/schemas/search.py
   - SearchRequest (q, sort, tags, cursor, limit)
   - SearchResponse — NoteListResponse ile aynı yapı, ayrı tip

2. app/repositories/search_repository.py
   - full_text_search: MySQL LIKE tabanlı (MVP)
   - Filtreler: etiket, arşiv durumu, tarih aralığı
   - Sort: created_at_asc, created_at_desc, updated_at_desc
   - Cursor pagination entegrasyonu — app/core/pagination.py kullan

3. app/services/search_service.py
   - search metodu — query boşsa tüm notları döndür
   - Türkçe normalize: arama query'si TagService.normalize_name() ile değil,
     unicodedata.normalize('NFC') + İ→i, I→ı mapping + lower()

4. app/api/v1/endpoints/search.py
   - GET /notes/search — q, sort, tags[], cursor, limit parametreleri

5. app/api/v1/router.py — search router include et
   - DİKKAT: /notes/search route'u /notes/{id}'den ÖNCE register edilmeli

Kaynak: docs/API_SPEC.md search bölümü.
Sadece bu dosyalar. Bitti mi "search tamamlandı" de, dosya listesi ver.
```

> **Route sırası notu:** FastAPI'de `/notes/{id}` önce kaydedilirse, `GET /notes/search` isteğinde `"search"` metni `id` parametresi olarak yakalanır ve `422 Unprocessable Entity` (UUID/int parse hatası) döner!

### Adım 7 — Projeye Özel 2 Skill Görevi

```text
CLAUDE.md'yi oku. Sonra iki skill dosyası oluştur:

1. .claude/skills/api-endpoint-writer/SKILL.md

Bu skill şu durumlarda tetiklenir: kullanıcı yeni bir endpoint,
feature veya API route eklemek istediğinde.

Skill içeriği şunları tanımlamalı:
- Tetiklenme koşulu (trigger): "yeni endpoint", "yeni route", "feature ekle" gibi ifadeler
- NoteForge'a özel endpoint yazma süreci:
  * Önce docs/API_SPEC.md'de endpoint tanımla
  * Schema yaz (app/schemas/)
  * Repository metodu yaz (app/repositories/)
  * Service metodu yaz (app/services/)
  * Router endpoint'i yaz (app/api/v1/endpoints/)
  * Router'a kaydet (app/api/v1/router.py)
- Her adımda uyulacak kurallar (CLAUDE.md'den referans ver)
- Output formatı: her dosya için ne yazıldığını tablo olarak özetle

2. .claude/skills/test-writer/SKILL.md

Bu skill şu durumlarda tetiklenir: kullanıcı test yaz, test ekle,
coverage artır gibi ifadeler kullandığında veya yeni bir dosya yazıldığında.

Skill içeriği:
- Tetiklenme koşulu
- NoteForge test yazma süreci:
  * Unit test: app/core/ ve app/services/ için
  * Integration test: endpoint'ler için httpx.AsyncClient kullan
  * Mevcut conftest.py fixture'larını öncelikle kullan; gerekçeli ihtiyaç varsa hedefli yeni fixture ekle
  * Her test fonksiyonu tek bir davranışı test eder
  * Test isimlendirme: test_[action]_[condition]_[expected_result]
- Coverage hedefi: %80 minimum, %90 hedef
- Output formatı

Her SKILL.md dosyası profesyonel, kısa (max 60 satır) ve
Claude'un otomatik yükleyeceği formatta olsun.
Bitti mi "skills oluşturuldu" de.
```

---

## 6. Doğrulanmış Yardımcı Python Kodu — Türkçe Normalize ve `UNSET` Sentinel

Aşağıdaki örnek, teknik kontrol maddeleri #4 (`PATCH` eksik alan vs `null`) ve #5 (Türkçe `İ`/`I` sıralama hatası) için minimal, çalıştırılabilir referanstır:

```python
import unicodedata

# --- Madde 5: Türkçe karakter duyarlı normalize ---
_TR_MAP = str.maketrans({"İ": "i", "I": "ı"})

def tr_normalize(text: str) -> str:
    """Önce NFC birleştir, sonra İ->i / I->ı eşle, en son lower() uygula."""
    nfc = unicodedata.normalize("NFC", text.strip())
    return nfc.translate(_TR_MAP).lower()

# Karşılaştırma:
# "İSTANBUL".lower()   -> 'i\u0307stanbul' (birleşik nokta tuzağı!)
# tr_normalize("İSTANBUL") -> 'istanbul'
# tr_normalize("IŞIK")     -> 'ışık'

# --- Madde 4: PATCH'te "gönderilmedi" ile "açık null" ayrımı ---
class _UnsetType:
    def __repr__(self) -> str:
        return "UNSET"

UNSET = _UnsetType()

def apply_note_patch(note: dict, title=UNSET, summary=UNSET) -> dict:
    """UNSET ise alanı koru; None ise açıkça NULL yap."""
    updated = dict(note)
    if title is not UNSET:
        updated["title"] = title
    if summary is not UNSET:
        updated["summary"] = summary
    return updated
```

---

## 7. Kavrama Alıştırmaları

1. **Soru:** NoteForge'da `"IŞIK".lower()` ile `tr_normalize("IŞIK")` arasında ne fark çıkar? Arama/etiket eşleştirmede bu nasıl bir hataya yol açar?
2. **Soru:** FastAPI'de `/notes/search` route'u neden `/notes/{id}` route'undan **önce** kaydedilmelidir?
3. **Soru:** Geliştirme ortamında bile `root` DB kullanıcısı yerine `noteforge_app` kullanmanın pratik avantajı nedir?

<details>
<summary>Cevap Anahtarı</summary>

1. Standart Python `"IŞIK".lower()` çıktısı `"işık"` olur (İngilizce `I → i`), oysa doğru Türkçe karşılığı `"ışık"`tır. Ayrıca `"İ".lower()` birleşik nokta karakteri (`i\u0307`) üretebilir. Bu fark yüzünden `"Işık"` etiketi ile `"ışık"` araması eşleşmeyebilir veya duplicate etiketler oluşabilir.
2. FastAPI route'ları kayıt sırasına göre eşleştirir. `/notes/{id}` önce gelirse `GET /notes/search` isteğinde `search` değeri dinamik `{id}` parametresi sanılır ve tip doğrulaması (`422`) ya da yanlış kayıt sorgusu hatası oluşur.
3. Uygulamada bir SQL injection veya kimlik bilgisi sızıntısı yaşandığında etki alanı tüm MySQL sunucusuna (diğer DB'ler, `SUPER`/dosya yetkileri, kullanıcı yönetimi) değil, yalnızca `noteforge` veritabanındaki sınırlı DML işlemlerine (`SELECT/INSERT/UPDATE/DELETE`) daraltılır; ayrıca üretim ortamıyla geliştirme yetki alışkanlığı erken oturur.

</details>

---

## İlgili Notlar

- [[A01-claude-code-yapilandirma-ve-hooks|Claude Code Yapılandırma ve Hooks]]
- [[A02-claude-code-skill-ve-komut-referansi|Claude Code Skill ve Komut Referansı]]
- [[V02-vaka-interaktif-rehber-uygulamasi|Vaka: İnteraktif Araç Rehberi (React + HTML)]]
- [[LAB01-ilk-uygulama-guvenli-agent-loop-ve-ab-kodu|Lab 01: Güvenli Agent Loop ve A/B Kodu]]

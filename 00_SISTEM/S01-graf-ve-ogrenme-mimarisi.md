---
id: "S01"
baslik: "Graf ve Öğrenme Mimarisi"
aliases:
  - "Graf Mantığı"
  - "Öğrenme Mimarisi"
  - "S01 Graf"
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
  - "ai/graf"
  - "ai/ogrenme"
---

# S01 — Graf ve Öğrenme Mimarisi

> Bu ansiklopedi doğrusal bir ders kitabı değil, **düşünme ve karar verme sistemidir**.
> Modül = nöron. Bağlantı = sinaps. Bilgi sıraya değil, **komşuluğa** dayanır.
> Master harita: [[S00-ansiklopedi-moc|S00 — Master MOC]].

---

## 1. Kullanıcıdan AI Operatörüne Geçiş

Ansiklopedinin pedagojik amacı seni yalnızca AI **kullanıcısı** olmaktan çıkarıp güvenilir bir AI **operatörü ve mühendisi** haline getirmektir:

| AI Kullanıcısı | AI Operatörü / Mühendisi |
|---|---|
| Soru sorar | Tekrarlanabilir sistem kurar |
| Cevabı okur | Çıktıyı gözlemlenebilir kanıtla doğrular |
| Beğenmezse tekrar sorar | Beğenmezse **girdiyi ve bağlamı** değiştirir |
| Modele güvenir | Modeli deterministik sınırlarla **kısıtlar** |
| Tek atımlık konuşma yapar | Kalıcı iş akışı, test ve belge bırakır |
| Saldırı yüzeyini görmez | Her yeteneği aynı zamanda bir **risk** olarak okur |

---

## 2. Neden Graf, Neden Doğrusal Liste Değil?

Doğrusal bir kurs, bilgiyi tek bir okuma sırasına hapseder. Sıradan sapan öğrenci kaybolur; sırayı bitiren öğrenci ise kavramlar arasındaki yatay bağları kuramaz. Graf yapısı bunun tersini yapar:

- Bir kavramı, **ona giden** (önkoşul) ve **ondan çıkan** (uygulama, risk, ölçüm) yollarla öğrenirsin.
- Gerçek bir mühendislik problemiyle karşılaştığında "kursun kaçıncı haftasındaydı?" diye değil, **"Bu problem hangi düğümün komşusu?"** diye düşünürsün.
- Tarihsel bir kırılma (`T01`–`T04`), matematiksel mekanizmayı (`M01`–`D06`), o mekanizma mühendislik desenini (`K01`–`Y20`), her mühendislik yeteneği de güvenlik sınırını (`G01`–`G14`) besler.

---

## 3. Beş Bağlantı (Kenar) Tipi

Bu sistemde her geçerli wiki-bağlantısı aşağıdaki 5 tipten biriyle etiketlenebilmelidir:

| Tip | Gösterim | Anlam | Örnek |
|---|---|---|---|
| **ÖNKOŞUL** | `→` | A olmadan B tam anlaşılmaz | `K01 → K03`, `T04 → D04` |
| **UYGULAMA** | `⇒` | B, A'nın somut mühendislik kullanımıdır | `K03 ⇒ Y03`, `D04 ⇒ Y18` |
| **RİSK** | `⚠` | B, A'nın açtığı saldırı yüzeyini veya sınırını inceler | `Y14 ⚠ G12`, `Y19 ⚠ G04` |
| **ÖLÇÜM** | `📊` | B, A'nın başarısını ölçer | `Y08 📊 E01`, `L04 📊 BM01` |
| **GERİ BESLEME** | `↺` | B, A'nın zihinsel modelini veya kuralını günceller | `E05 ↺ K10`, `G14 ↺ G02` |

> **Kural:** Bir modülün "İlişkili Modüller" bölümündeki bağlantı bu 5 tipten biriyle gerekçelendirilemiyorsa gereksizdir; çıkar.

---

## 4. Katmanlar Arası Kapalı Döngü

Aşağıdaki diyagram, ansiklopedinin 9 klasörlü mimarisindeki katmanlar arası kapalı öğrenme döngüsünü ve güncel dosya dağılımını gösterir:

```mermaid
flowchart TD
    subgraph ANS["AI Mühendisliği Ansiklopedisi — Kapalı Döngü (98 içerik dosyası)"]
        H["TEMEL: 01_TARIH (4) + 02_MATEMATIK (5) + 03_DL (6) + 04_LLM (6)"]
        K["UYGULAMA: 05_MUHENDISLIK (K:10, Y:20, RAG01, AJ01)"]
        G["GÜVENLİK: 06_GUVENLIK_ETIK_VE_HUKUK (G:14, SEC01, HUK01, INT01)"]
        E["EVRİM: 07_EVAL_MLOPS_VE_URETIM (E:8, BM01, MLO01)"]
        A["PRATİK: 08_ARACLAR_VE_LAB (A:5, V:2, LAB:4)"]
    end

    H -->|"ÖNKOŞUL: mekanizma sağlar"| K
    K -->|"UYGULAMA: araç ve kod"| A
    K -->|"RİSK: saldırı yüzeyi üretir"| G
    A -->|"RİSK: dış dünya bağlantısı"| G
    G -->|"KISIT: yetki ve sınır dayatır"| K
    G -->|"KISIT: savunma kuralı"| A
    K -->|"ÖLÇÜM: eval ve log verisi"| E
    E -->|"GERİ BESLEME: modeli günceller"| H
    E -->|"SERTLEŞTİRME: tespit ve ASR"| G
    G -->|"TEHDİT MODELİ: varsayımı kırar"| H
```

Oklara dikkat et: **döngü kapalıdır.**
- **Temel → Uygulama:** Mekanizmayı bilmeden araç kullanmak taklittir.
- **Uygulama → Güvenlik:** Her yeni yetenek (dosya yazma, kabuk, MCP, otonomi) yeni saldırı yüzeyidir.
- **Güvenlik → Uygulama:** Savunma, çalışmayı yavaşlatmak değil; yetkiyi patlama yarıçapına göre boyutlandırmaktır.
- **Uygulama → Evrim:** Ölçüm olmadan "daha iyi oldu" iddiası yalnızca sezgidir.
- **Evrim → Temel ve Güvenlik:** Ölçüm ve olay sonuçları zihinsel modelleri ve savunma eşiklerini günceller.

---

## 5. Çekirdek Omurga Grafı

```mermaid
flowchart TD
    T04["T04 (Transformer ve LLM Çağı)"] --> D05["D05 (Attention Mekaniği)"]
    T04 --> K01["K01 (AI Gerçekte Nedir)"]
    K01 --> K02["K02 (Token ve Bağlam)"]
    K01 --> K06["K06 (Halüsinasyon)"]
    K02 --> K03["K03 (Bağlam Mühendisliği)"]
    K01 --> K04["K04 (Prompt vs Sistem)"]
    K04 --> K03
    K03 --> K05["K05 (İterasyon)"]
    K06 --> K08["K08 (Doğrulama Refleksi)"]
    K05 --> K08
    K04 --> K07["K07 (Görev Tanımı)"]
    K03 --> K10["K10 (Operatör Zihniyeti)"]
    K05 --> K10
    K08 --> K10
    K07 --> K10
    K09["K09 (Sistem Düşüncesi)"] --> K10

    K03 -. "RİSK" .-> G02["G02 (Prompt Injection)"]
    D05 -. "RİSK: veri=komut" .-> G02
    K10 --> Y01["Y01 (Claude Code Anatomisi)"]
    K03 --> Y03["Y03 (CLAUDE.md)"]
    Y01 --> Y04["Y04 (Araçlar ve İzinler)"]
    Y04 --> Y05["Y05 (Plan Modu)"]
    K05 --> Y06["Y06 (Hata Ayıklama)"]
    K07 --> Y08["Y08 (Test Odaklı Akış)"]
    Y01 --> Y14["Y14 (MCP)"]
    K07 --> Y15["Y15 (Görev Ayrıştırma ve Ajan)"]
    Y15 --> Y16["Y16 (Çoklu Ajan)"]

    G02 --> G03["G03 (Doğrudan Injection)"]
    G02 --> G04["G04 (Dolaylı Injection)"]
    G04 --> G05["G05 (Gizli Talimat)"]
    G04 --> G06["G06 (Veri Sızıntısı)"]
    Y14 -. "RİSK" .-> G12["G12 (Ajan Güvenliği)"]
    Y16 -. "RİSK" .-> G12
    G06 --> G11["G11 (En Az Yetki)"]
    G11 --> G12

    Y08 --> E01["E01 (Eval Tasarımı)"]
    K08 --> E01
    E01 --> E02["E02 (Geri Besleme)"]
    E02 --> E05["E05 (Kendini Geliştiren Döngü)"]
    E05 -. "GERİ BESLEME" .-> K10
    E05 -. "SERTLEŞTİRME" .-> G12
```

---

## 6. Merkezîlik ve Kesişim Noktaları (Cut Vertices)

Graf teorisinde **merkezî düğümler** en yüksek bağlantı derecesine sahip olanlardır; **kesişim noktaları (cut vertices)** ise kaldırıldığında grafı ikiye bölen düğümlerdir.

| Sıra | Düğüm | Derece | Neden Kritik? | Neyi Neyden Ayırır? |
|---:|---|---|---|---|
| 1 | [[K03-baglam-muhendisligi\|K03 — Bağlam Mühendisliği]] | En yüksek | Her yürütme ve her saldırı buradan geçer | Kavramları pratik uygulamadan ayırır |
| 2 | [[K10-ai-operatoru-zihniyeti\|K10 — AI Operatörü Zihniyeti]] | Çok yüksek | Zihinsel modellerin çıkış kapısı | Kuramsal bilgiyi yürütmeden ayırır |
| 3 | [[G02-prompt-injection-nedir\|G02 — Prompt Injection Nedir?]] | Yüksek | Tüm güvenlik alt-grafının kökü | Kaldırılırsa güvenlik alt-grafı kopar |
| 4 | [[Y01-claude-code-anatomisi\|Y01 — Claude Code Anatomisi]] | Yüksek | Tüm ajanlı araç modüllerinin temeli | Kaldırılırsa yürütme alt-grafı kopar |
| 5 | [[E01-degerlendirme-eval-tasarimi\|E01 — Eval Tasarımı]] | Yüksek | Geri besleme döngüsünün kapanma noktası | Kaldırılırsa evrim katmanı ölçülemez olur |

> **Operatör Kuralı:** Graf, en zayıf merkezî düğümü kadar güçlüdür. Rota ne olursa olsun bu 5 düğüm atlanamaz.

---

## 7. Zorunlu Güvenlik Kenarları Haritası

Sol sütundaki bir yürütme modülünü çalışıp sağ sütundaki güvenlik modülünü atlamak, o yeteneği **korumasız (açık) halde** kullanmak demektir:

| Yetenek / Modül | Ürettiği Saldırı Yüzeyi | Zorunlu Eş Güvenlik Modülü |
|---|---|---|
| `Y03` — `CLAUDE.md` okuma | Repo dosyasına gömülü kalıcı talimat | [[G04-dolayli-injection-saldirilari\|G04 — Dolaylı Injection]] |
| `Y04` — Araç / izin kullanımı | Yetki aşımı, yıkıcı komut | [[G11-guven-sinirlari-ve-en-az-yetki\|G11 — Güven Sınırları ve En Az Yetki]] |
| `Y06` — Hata ayıklama (log okuma) | Log içeriğinden gelen gizli talimat | [[G05-gizli-talimat-saldirilari\|G05 — Gizli Talimat Saldırıları]] |
| `Y11` — Terminal akışları | Komut enjeksiyonu, sır sızıntısı | [[G06-veri-sizintisi-riskleri\|G06 — Veri Sızıntısı Riskleri]] |
| `Y13` — Hooks | Otomatik ve sorgusuz yürütme | [[G11-guven-sinirlari-ve-en-az-yetki\|G11 — Güven Sınırları ve En Az Yetki]] |
| `Y14` / `AJ01` — MCP ve A2A | Güvenilmeyen kaynak, araç açıklaması enjeksiyonu, tedarik zinciri | [[G12-ajan-guvenligi-ve-katmanli-savunma\|G12 — Ajan Güvenliği ve Katmanlı Savunma]] |
| `Y15` / `Y16` — Ajan & çoklu ajan | Yayılan injection, yetki birikimi | [[G12-ajan-guvenligi-ve-katmanli-savunma\|G12 — Ajan Güvenliği ve Katmanlı Savunma]] |
| `Y19` / `RAG01` — RAG | Bilgi havuzuna zehirli belge sokma | [[G04-dolayli-injection-saldirilari\|G04]] · [[SEC01-owasp-llm-top-10-2025-ve-savunmada-ai\|SEC01 (LLM08)]] |

---

## 8. Kasa Kuralları ve Graf Sağlığı Denetimi

### 6 Kasa Kuralı
1. **Her modül atomiktir:** Bir modül, tek bir belirgin kavram veya mühendislik alanı etrafında derinleşir.
2. **Güvenlik ve ödünleşim zorunludur:** Her teknik modül gerçek mühendislik ödünleşimlerini, anti-desenleri ve ilgili güvenlik riskini açıkça belirtir.
3. **Çift yönlü bağlantı zorunludur:** Önkoşullar ve ileri uygulama bağları net olmalıdır.
4. **Her yürütme modülü en az bir güvenlik modülüne bağlanır.**
5. **Okumak öğrenmek değildir:** Egzersizleri veya uygulaması yapılmamış modül tamamlanmış sayılmaz.
6. **Planlanan yer tutucular biçimsel olarak temiz yazılır:** Henüz oluşturulmamış modüllere yalnızca [[S00-ansiklopedi-moc|S00]] içinde kayıtlı geçerli dosya adlarıyla bağ verilir; şablon veya örnek metindeki literal `` `[[bağlantı]]` `` ifadeleri daima ters tırnak (backtick) içine alınır ki Obsidian sahte kırık bağlantı üretmesin.

### 4 Graf Patolojisi (Her 10 Modülde Bir Kontrol Et)

| Patoloji | Belirti | Anlamı | Düzeltme |
|---|---|---|---|
| **Yetim düğüm** | Hiç bağlantısı yok | Modül sistemin dışında | En az 1 önkoşul + 1 uygulama bağı ekle |
| **Zincir** | Uzun tek yollu dizi | Doğrusal kursa dönüşmüş | Çapraz katman bağı ekle |
| **Ada** | Ana graftan kopuk küme | Alt sistem izole | Bir kesişim düğümüne bağla |
| **Güvenlik boşluğu** | Yürütme modülünde hiç `G` bağı yok | Saldırı yüzeyi haritalanmamış | Risk / savunma bölümünü yeniden yaz |

### Yeni Modül Eklerken 6 Soruluk Kontrol Listesi

```text
1. KATMAN?    00..08 klasörlerinden tek bir tanesi
2. SEVİYE?    1 (giriş) .. 4 (ileri / sentez)
3. ÖNKOŞUL?   Bu modülü anlamak için hangi düğüm gerekli? (en az 1 geri bağ)
4. UYGULAMA?  Bu modül neyi mümkün kılar? (en az 1 ileri bağ)
5. RİSK?      Bu yetenek hangi saldırı yüzeyini veya sınırı açar? (en az 1 G bağı)
6. ÖLÇÜM?     Öğrenildiğini hangi kanıt gösterir? (kod / egzersiz / değerlendirme)
```

6 sorunun tamamı yanıtlanamıyorsa modül henüz atomik değildir: böl veya birleştir.

---

## İlişkili Modüller

- [[S00-ansiklopedi-moc|S00 — Master MOC]] *(ÖNKOŞUL)*
- [[K09-sistem-dusuncesi-temelleri|K09 — Sistem Düşüncesi Temelleri]] *(ÖNKOŞUL: döngü ve kaldıraç kavramları)*
- [[E03-beceri-takibi|E03 — Beceri Takibi]] *(ÖLÇÜM: grafın hangi bölgesinde zayıfsın)*
- [[E05-kendini-gelistiren-donguler|E05 — Kendini Geliştiren Döngüler]] *(GERİ BESLEME: grafın kendini güncellemesi)*

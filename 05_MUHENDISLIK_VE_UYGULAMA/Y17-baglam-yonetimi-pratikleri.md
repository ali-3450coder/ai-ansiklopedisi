---
id: "Y17"
baslik: "Bağlam Yönetimi Pratikleri"
aliases:
  - "Context Management Practices"
  - "Oturum Hijyeni ve Devir Özeti"
katman: "MUHENDISLIK"
seviye: 2
tur: "modul"
durum: "aktif"
kritiklik: "standart"
onkosul:
  - "K02-token-ve-baglam-penceresi"
  - "K03-baglam-muhendisligi"
cerceve: "genel"
kaynak: []
son_dogrulama: "2026-12-22"
tags:
  - "ai/muhendislik"
  - "ai/baglam"
  - "ai/oturum-hijyeni"
---

# Bağlam Yönetimi Pratikleri

**← Geri:** [[K02-token-ve-baglam-penceresi|Token ve Bağlam Penceresi]] · [[K03-baglam-muhendisligi|Bağlam Mühendisliği]]
**→ İleri:** [[E06-maliyet-ve-performans|Maliyet ve Performans]] · [[Y16-coklu-ajan-ve-orkestrasyon|Çoklu Ajan ve Orkestrasyon]]
**⚠ Risk:** [[G05-gizli-talimat-saldirilari|Gizli Talimat Saldırıları]] · [[G06-veri-sizintisi-riskleri|Veri Sızıntısı Riskleri]]

---

## 1. Çekirdek Fikir

[[K03-baglam-muhendisligi|Bağlam Mühendisliği]] bağlamı **nasıl tasarlayacağını** öğretir; bu modül onu **zaman içinde nasıl yöneteceğini** öğretir. Fark önemlidir: bir görevin başında kurulan mükemmel bağlam, 40 mesaj sonra bozulmuş olur. Konuşma geçmişi birikir, terk edilmiş yaklaşımlar bağlamda kalır, araç çıktıları yığılır, erken verilen kısıtlar dikkat içinde seyrelir. Bu bozulma kademelidir ve — en tehlikelisi — **sessizdir**: model hata vermez, sadece giderek daha genel, daha tutarlı olmayan ve kurallara daha az uyan çıktılar üretir.

Çözüm bir alışkanlıktır: **bağlamı bir kaynak gibi yönetmek.** Nasıl ki bellek sızıntısı olan bir süreç periyodik yeniden başlatılır, uzun bir AI oturumu da periyodik **özetlenip sıfırlanır**. Devir özeti (handoff) bu işlemin aracıdır: geçerli kararları, elenen yaklaşımları, mevcut durumu ve sonraki adımı sıkıştırıp taşır — gürültüyü bırakır. İyi bir devir özeti, 40 mesajlık bir oturumu 20 satıra indirir ve **kaliteyi artırır**, çünkü sinyal/gürültü oranı yükselir.

Üçüncü ilke, çoğu kişinin geç öğrendiğidir: **bağlamı temizlemek, eklemekten daha değerlidir.** Operatörün refleksi "ne ekleyeyim" değil "ne çıkarabilirim" olmalıdır. Bu hem kaliteyi (dikkat yoğunlaşır), hem maliyeti (token azalır), hem güvenliği (saldırı yüzeyi daralır) aynı anda iyileştiren nadir hamlelerden biridir.

---

## 2. Zihinsel Model

> **Bağlam bozulması sessizdir: hata vermez, sadece kalite düşer.**
> **Refleks "ne ekleyeyim" değil, "ne çıkarabilirim".**

### Bozulma belirtileri (erken uyarı sistemi)

```mermaid
graph TD
    A["Uzayan oturum"] --> B["Belirti 1\nErken kurala uymuyor"]
    A --> C["Belirti 2\nÇözülmüşü yeniden çözüyor"]
    A --> D["Belirti 3\nTerk edilen yaklaşım geri geldi"]
    A --> E["Belirti 4\nCevaplar genelleşti"]
    B --> F{"2+ belirti?"}
    C --> F
    D --> F
    E --> F
    F -->|evet| G["SIFIRLA"]
    style G fill:#7f1d1d,color:#fff
```

**İkisini birden görüyorsan sıfırla.** Devam etmek her turda daha pahalı hale gelir.

### Bağlam bütçesi kalemleri

| Kalem | Büyüme hızı | Kontrol |
|---|---|---|
| Sistem + proje talimatı | Sabit | `CLAUDE.md` cimriliği → [[Y03-claude-md-proje-hafizasi\|CLAUDE.md Proje Hafızası]] |
| Konuşma geçmişi | Doğrusal | Devir özeti |
| Okunan dosyalar | Sıçramalı | Hedefli okuma → [[Y04-arac-kullanimi-ve-izinler\|Araç Kullanımı ve İzinler]] |
| Araç çıktıları | **Kontrolsüz** | Filtreleme → [[Y11-terminal-ai-is-akislari\|Terminal + AI İş Akışları]] |
| Ölü karar geçmişi | Birikimli | Özette "ELENEN" bölümü |

Üçüncü ve dördüncü satır, gerçek kirleticilerdir — prompt'un uzunluğu değil.

### Sıfırlama kararı

| Durum | Aksiyon |
|---|---|
| Görev bitti | Kapanış + yeni oturum |
| 2+ bozulma belirtisi | Devir özeti + sıfırla |
| Yeni ve ilgisiz görev | Kesinlikle yeni oturum |
| Hassas veri bağlama girdi | **Sıfırla** ⚠️ → [[G06-veri-sizintisi-riskleri\|Veri Sızıntısı Riskleri]] |
| Şüpheli içerik okundu | **Sıfırla** ⚠️ |

---

## 3. Pratik Kullanım

### Devir özeti anatomisi

İyi bir devir özeti beş bölümdür ve **20–30 satırı geçmemelidir**:

| Bölüm | İçerik | Neden kritik |
|---|---|---|
| **KARARLAR** | Verilen ve hâlâ geçerli kararlar + gerekçe | Yeniden tartışmayı önler |
| **ELENEN** | Denenip bırakılanlar + sebep | **Tekrar denenmesini önler** |
| **DURUM** | Nerede kaldık, neler değişti | Yönelim |
| **SONRAKİ** | Tek somut adım | Belirsizliği keser |
| **BAĞLAM** | Okunması gereken dosyalar | Hızlı yeniden kurulum |

"ELENEN" bölümü en çok atlanan ve en değerli olanıdır: onsuz yeni oturum, aynı çıkmaz sokağa yeniden girer.

### Aşama Devri Kısa Kayıt Şablonu

```text
Hedef:
Tamamlanan iş:
Yetkili kararlar:
Değişen dosyalar:
Son kontrol ve gerçek sonucu:
Kalan iş ve engel:
Bir sonraki adımın kapsamı:
```

### Proaktif hijyen

Sıfırlamayı bozulma belirtilerini bekleyerek değil, **planlı** yap: uzun görevlerde her büyük aşama sonunda devir + temiz oturum. Reaktif sıfırlama, zaten kalite kaybetmişken yapılır; proaktif sıfırlama kaybı hiç yaşatmaz.

---

## 4. Örnek Promptlar

**A) Devir özeti (ana araç)**
```text
Produce a handoff summary to continue this work in a fresh session.
Format, max 30 lines total:
DECISIONS — choices made that are still valid, each with its rationale
REJECTED — approaches tried and abandoned, each with why (so we don't retry)
STATE — where we are now; which files changed
NEXT — the single next concrete step
CONTEXT — the exact files a fresh session must read
Output only this summary. No commentary, no recap of the conversation.
```

**B) Kısıt yoklaması (bozulma tespiti)**
```text
CONSTRAINT CHECK — answer only from your current context:
1. List every constraint I have given you in this session, verbatim.
2. For each, state whether it is still in effect.
If you cannot recall a constraint I gave earlier, say so explicitly —
do not reconstruct or guess it.
```

**C) Bağlam temizliği**
```text
Review your current context and tell me what is no longer relevant:
- decisions that have been superseded
- files read that turned out not to matter
- tool output that served its purpose and can be dropped
- abandoned approaches still occupying space
Then produce a minimal context set for continuing: only what still matters.
```

**D) Okuma gerekçesi (proaktif kirlilik önleme)**
```text
Before reading any file, state in one line why it is needed for the current step.
If you cannot justify it, do not read it.
At the end of the task, list which files you read that turned out to be
unnecessary — I want to improve my task framing.
```

---

## 5. Saldırı ve Zafiyet ⚠️

### Zafiyet 1: Bağlam bir sızıntı havuzudur

Bağlama giren sır **geri alınamaz**: bir kez `.env` okunduysa, o içerik oturum boyunca her çıktıya karışabilir. Bu yüzden hassas veri bağlama girdiyse, oturumu sıfırlamak bir hijyen değil **zorunluluktur** → [[G06-veri-sizintisi-riskleri|Veri Sızıntısı Riskleri]].

### Zafiyet 2: Taşma ile kural düşürme

Saldırgan (veya dikkatsiz kullanım) bağlamı kasıtlı doldurursa, en eski içerik — genellikle güvenlik kuralların — dikkat içinde etkisizleşir. Uzun oturum, savunmanın en zayıf olduğu andır → [[G05-gizli-talimat-saldirilari|Gizli Talimat Saldırıları]].

### Zafiyet 3: Kirli devir özeti

Devir özetinin kendisi enjekte edilebilir: model, bağlamındaki bir injection'ın etkisiyle özete zararlı bir "karar" yazabilir. Özet, yeni oturuma **güvenilir** olarak taşınır. **Devir özetini okumadan yeni oturuma taşıma.**

### Zafiyet 4: Sessiz kesilme

En tehlikeli hata tipi: kural düştü, model hata vermedi, yanlış kısıtlarla çalışmaya devam etti. B promptu bu sessizliği gürültüye çevirir.

### Başarısızlık senaryosu

Bir geliştirici 3 saatlik bir oturumda "asla migration çalıştırma" der. 200 mesaj sonra bu kural bağlamda etkisizdir. Model, bağlamdaki en yakın sinyale göre davranır ve migration önerir; geliştirici yorgun, onaylar. Veri kaybı. **Kalıcı olması gereken kural, geçici bir yerde yaşıyordu** → [[Y03-claude-md-proje-hafizasi|CLAUDE.md Proje Hafızası]].

---

## 6. Savunma Stratejileri 🛡️

| # | Kontrol | Uygulama |
|---|---|---|
| 1 | **Kritik kural konuşmada yaşamaz** | Güvenlik/yıkıcılık kuralları `CLAUDE.md` veya hook'ta — her turda taze → [[Y13-hooks-ve-otomasyon-kancalari\|Hooks ve Otomasyon Kancaları]] |
| 2 | **Periyodik kısıt yoklaması** | Uzun oturumda B promptu; düşen kural tespit edilir |
| 3 | **Sır sonrası zorunlu sıfırlama** | Hassas veri bağlama girdiyse oturum kapatılır |
| 4 | **Devir özeti gözden geçirilir** | Yeni oturuma taşımadan önce **sen okursun**; enjekte "karar" var mı |
| 5 | **Proaktif sıfırlama** | Bozulmayı bekleme; aşama sonlarında planlı devir |
| 6 | **Okuma gerekçesi** | Her okuma öncesi tek satır gerekçe (D promptu) — kirlilik ve saldırı yüzeyi birlikte azalır |
| 7 | **Araç çıktısı filtreleme** | Ham çıktı bağlama girmez → [[Y11-terminal-ai-is-akislari\|Terminal + AI İş Akışları]] |

---

## 7. Egzersizler ve Cevap Anahtarı

### Uygulamalı Egzersizler

**E1 — Tazeleme aralığı ölçümü (30 dk)** Oturum başında sıra dışı bir kural ver ("her cevabı `[OK]` ile bitir"). Uzun bir görevle bağlamı doldur. **Kaçıncı mesajda kayboldu?** Bu senin pratik tazeleme aralığın.

**E2 — Devir tatbikatı (30 dk)** Uzun bir oturumu A promptu ile kapat, yeni oturumda **yalnızca özetle** devam et. Tıkandığın her nokta özetindeki bir eksiktir — şablonunu düzelt.

**E3 — Yoklama alışkanlığı (1 hafta)** Her uzun oturumda B promptunu çalıştır. Kaç kez kural düşmüş? Düşenleri `CLAUDE.md`'ye taşı.

**E4 — Temizlik getirisi (25 dk)** C promptu ile bağlamı temizle, sonra aynı görevi sürdür. Kalite değişimini gözlemle.

**E5 — Gereksiz okuma sayacı (20 dk)** D promptu ile bir görev yap. Kaç dosya gereksiz okundu? Bu sayı, görev çerçevelemenin kalitesini ölçer.

### Kavrama Soruları (Cevaplarıyla)

1. **Soru:** Devir özetinde "ELENEN (REJECTED)" bölümü neden en değerli bölümdür?
   - **Cevap:** Yeni oturumdaki model geçmiş denemeleri görmediği için aynı çıkmaz sokağa/başarısız yaklaşıma yeniden girer; elenenleri gerekçesiyle kaydetmek bu israfı önler.
2. **Soru:** Bir oturumda yanlışlıkla `.env` dosyası okundu. "Tamam şimdi o satırları unut" demek neden işe yaramaz?
   - **Cevap:** API durumsuz olduğu için önceki araç çıktısı her yeni turda bağlamla birlikte modele yeniden gönderilir; tek güvenli çözüm oturumu sıfırlamak ve sızmış olabilecek anahtarları döndürmektir (rotate).
3. **Soru:** Uzun bir oturumun ürettiği devir özetini *okumadan* yeni oturuma yapıştırmak hangi riski taşır?
   - **Cevap:** Eski oturumdaki bir dolaylı injection özete sahte bir "karar" veya talimat sızdırmış olabilir; yeni oturumda bu özet güvenilir başlangıç bağlamı gibi işlenir.

---

## 8. Genişleme Bağlantıları

| Tip | Bağlantı |
|---|---|
| ÖNKOŞUL ← | [[K02-token-ve-baglam-penceresi\|Token ve Bağlam Penceresi]] · [[K03-baglam-muhendisligi\|Bağlam Mühendisliği]] |
| UYGULAMA ⇒ | [[Y11-terminal-ai-is-akislari\|Terminal + AI İş Akışları]] · [[Y04-arac-kullanimi-ve-izinler\|Araç Kullanımı ve İzinler]] |
| KALICILAŞTIRMA ⇒ | [[Y03-claude-md-proje-hafizasi\|CLAUDE.md Proje Hafızası]] · [[Y13-hooks-ve-otomasyon-kancalari\|Hooks ve Otomasyon Kancaları]] |
| RİSK ⚠ | [[G06-veri-sizintisi-riskleri\|Veri Sızıntısı Riskleri]] · [[G05-gizli-talimat-saldirilari\|Gizli Talimat Saldırıları]] |
| ÖLÇÜM 📊 | [[E06-maliyet-ve-performans\|Maliyet ve Performans]] |

---

## Durum
- [ ] Okundu
- [ ] Egzersiz uygulandı — tarih: — ne yaptım:
- [ ] Tazeleme aralığım: ____ mesaj
- [ ] Kendi notum eklendi

## Kendi Notlarım
<!-- Devir özeti şablonunda en sık eksik bıraktığın bölüm hangisi? -->

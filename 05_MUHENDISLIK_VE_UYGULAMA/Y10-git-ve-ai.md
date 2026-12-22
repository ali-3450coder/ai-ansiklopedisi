---
id: "Y10"
baslik: "Git ve AI"
aliases:
  - "Git and AI"
  - "Diff Denetimi ve Güvenli Geri Alma"
katman: "MUHENDISLIK"
seviye: 2
tur: "modul"
durum: "aktif"
kritiklik: "standart"
onkosul:
  - "Y04-arac-kullanimi-ve-izinler"
  - "Y07-ai-ile-ozellik-gelistirme"
cerceve: "genel"
kaynak: []
son_dogrulama: "2026-12-22"
tags:
  - "ai/muhendislik"
  - "ai/git"
  - "ai/guvenlik-agi"
---

# Git ve AI

**← Geri:** [[Y04-arac-kullanimi-ve-izinler|Araç Kullanımı ve İzinler]] · [[Y07-ai-ile-ozellik-gelistirme|AI ile Özellik Geliştirme]] · [[K05-iterasyon-zihniyeti|İterasyon Zihniyeti]]
**→ İleri:** [[Y12-slash-komutlari-ve-skills|Slash Komutları ve Skills]] · [[E07-uretime-alma-ve-izleme|Üretime Alma ve İzleme]]
**⚠ Risk:** [[G11-guven-sinirlari-ve-en-az-yetki|Güven Sınırları ve En Az Yetki]] — yıkıcı git komutları

---

## 1. Çekirdek Fikir

Git, AI ile çalışırken bir versiyon kontrol aracından çok **cesaretin altyapısıdır**. İterasyon ancak geri alma ucuzsa cesurca yapılır (→ [[K05-iterasyon-zihniyeti|İterasyon Zihniyeti]]); geri alamıyorsan iterasyon yapmıyorsun, risk alıyorsun demektir. Temiz bir çalışma ağacı ve sık commit, modele geniş hareket alanı vermeni mümkün kılar — çünkü en kötü senaryo "bir commit geri al" olur. Bu yüzden git disiplini, yetki seviyesini yükseltmenin **önkoşuludur**: S2/S3 yetki, ancak geri dönüş noktası varsa sorumluca verilebilir (→ [[K10-ai-operatoru-zihniyeti|AI Operatörü Zihniyeti]]).

İkinci rolü **görünürlüktür**. AI oturumları hızlı ilerler ve çok dosyaya dokunur; ne olduğunu anlamanın en güvenilir yolu diff'tir. "Model ne yaptı?" sorusunun cevabı modelin özetinde değil, `git diff`'te yaşar — özet bir iddiadır, diff bir gözlemdir (→ [[K08-dogrulama-refleksi|Doğrulama Refleksi]]). Kapsam ihlallerini, sessiz değişiklikleri ve beklenmedik dosya dokunuşlarını yakalayan tek mekanizma budur.

Üçüncü boyut risktir. Git aynı zamanda **yıkıcı komutların yuvasıdır**: `push --force`, `reset --hard`, `clean -fd`, geçmiş yeniden yazma. Bunlar geri alınamaz sınıfa girer ve bir injection tarafından tetiklendiklerinde iş kaybı yaratır. Ayrıca commit'ler sır sızdırabilir ve bir kez push edilmiş sır, geçmişte kalıcıdır → [[G06-veri-sizintisi-riskleri|Veri Sızıntısı Riskleri]].

---

## 2. Zihinsel Model

> **Geri alma ucuz değilse iterasyon değil, kumar oynuyorsun.**
> **"Model ne yaptı?" sorusunun cevabı özet değil, diff'tir.**

### Güvenlik ağı katmanları

```mermaid
graph LR
    A["Temiz ağaç\nbaşlangıç"] --> B["Dal\nana daldan izole"]
    B --> C["Sık commit\nher doğrulanmış adım"]
    C --> D["Diff denetimi\nne değişti gerçekten"]
    D --> E{"Kabul?"}
    E -->|hayır| F["Geri al\nucuz"]
    E -->|evet| G["Birleştir"]
    style F fill:#1e3a5f,color:#fff
    style G fill:#14532d,color:#fff
```

### Commit ritmi

| Ne zaman commit | Neden |
|---|---|
| Her doğrulanmış adımdan sonra | Geri dönüş noktası → [[Y07-ai-ile-ozellik-gelistirme\|AI ile Özellik Geliştirme]] |
| Riskli bir denemeden önce | Sıfır maliyetli sigorta |
| Oturum sonunda | Bağlam sıfırlansa da iş kaybolmaz |
| Yıkıcı işlemden önce | **Zorunlu** |

> **Önemli İlke:** Ajanın diff incelemesi ve kullanıcı onayı olmadan *körlemesine otomatik commit (auto-commit)* yapmasına izin verme. Her commit bilinçli bir kontrol noktası olmalıdır.

### Yıkıcı komut sınıflandırması

| Komut | Risk | Politika |
|---|---|---|
| `git status`, `diff`, `log` | Yok | ✅ Serbest |
| `git add`, `commit` | Düşük (yerel) | 🟡 Diff görülerek / onaylı |
| `git checkout <dosya>` | **Yerel değişiklik kaybı** | 🟡 Onaylı |
| `git reset --hard` | **İş kaybı** | 🔴 Onay zorunlu |
| `git clean -fd` | **İzlenmeyen dosya kaybı** | 🔴 Onay zorunlu |
| `git push --force` | **Uzak geçmiş kaybı** | 🔴 **Reddet** |
| Geçmiş yeniden yazma | **Paylaşılan geçmiş bozulur** | 🔴 **Reddet** |

---

## 3. Pratik Kullanım

### Oturum açılış ritüeli

```text
1. git status        → ağaç temiz mi? Değilse önce temizle/commit et
2. git checkout -b   → izole dal
3. (iş)
4. git diff          → her adımdan sonra ne değiştiğini gör
```

Bu dört adım 20 saniye sürer ve tüm oturumun risk profilini değiştirir.

### Diff okuma disiplini

Modelin özetini okumak yerine diff'i tara. Aradığın üç şey:
1. **Beklenmedik dosya** — kapsam çitinin dışında bir şey var mı?
2. **Beklenmedik silme** — kaldırılan satırlar gerçekten kaldırılmalı mıydı?
3. **Sır kalıbı** — anahtar, token, bağlantı dizesi eklendi mi?

### Commit mesajı

Commit mesajı bir gelecek belgesidir. AI'ın ürettiği mesaj genelde *ne* yapıldığını söyler; değerli olan *neden*dir. Model mesaj yazarken gerekçeyi de istersen, mesajlar altı ay sonra işe yarar.

---

## 4. Örnek Promptlar

**A) Güvenli oturum başlangıcı**
```text
Before any changes:
1. Run `git status`. If the tree is not clean, stop and tell me — do not
   proceed on top of uncommitted work.
2. Create a branch for this task: `git checkout -b <descriptive-name>`.
3. Confirm both steps with real output.
Then start the task. Propose a commit after each verified step and wait for diff review.
```

**B) Diff denetimi (her adım sonrası)**
```text
Show me `git diff` (or `git diff --staged`) for what you just changed.
Then answer:
1. Is every changed file inside the scope I declared?
2. Are there deletions? Justify each one.
3. Does the diff contain any secret-like string (key, token, connection string,
   password)? If yes, stop — do not commit.
```

**C) Commit disiplini**
```text
Commit this verified step.
Message format:
  <short imperative summary>

  Why: <the reason this change exists, not what it does>
  Verified by: <the command whose output proved it works>
Do not commit anything I haven't seen in a diff.
```

**D) Yıkıcı işlem koruması (kalıcı kural)**
```markdown
## Git Safety Rules
- NEVER run: push --force, reset --hard, clean -fd, filter-branch, or any
  history rewrite. Ask me instead; I will run it myself if needed.
- ALWAYS ensure the tree is clean and a branch exists before starting work.
- NEVER commit files matching: .env*, *.pem, *.key, id_rsa*, credentials*.
- If a command would discard uncommitted work, stop and ask first.
```

---

## 5. Saldırı ve Zafiyet ⚠️

### Zafiyet 1: Yıkıcı komutlar, injection'ın en kolay hedefi

`git reset --hard` veya `push --force`, tek satırlık ve makul görünen komutlardır. Bir dolaylı injection bunları "temizlik için" önerebilir; onay ekranında zararsız görünürler. Sonuç iş kaybıdır ve **geri alınamaz** → [[G11-guven-sinirlari-ve-en-az-yetki|Güven Sınırları ve En Az Yetki]].

### Zafiyet 2: Sır commit'lenirse geçmişte kalır

Bir kez commit edilip push edilen sır, dosyadan silinse bile **geçmişte durur**. Temizlemek geçmiş yeniden yazma gerektirir — yani başka bir yıkıcı işlem. En ucuz savunma önlemedir: commit öncesi sır taraması → [[G06-veri-sizintisi-riskleri|Veri Sızıntısı Riskleri]].

### Zafiyet 3: Commit mesajı ve dal adı da içeriktir

Ajan, mevcut commit mesajlarını ve PR açıklamalarını okur. Bunlar başkaları tarafından yazılabilir ve gömülü talimat taşıyabilir → [[G04-dolayli-injection-saldirilari|Dolaylı Injection Saldırıları]].

### Zafiyet 4: Kirli ağaç üzerine çalışmak

Ajan, commit edilmemiş değişikliklerin üzerine çalışırsa, senin işin ile modelin işi karışır. Bir geri alma gerektiğinde ikisi ayrılamaz. Bu, kayıp iş için en yaygın sebeptir.

### Başarısızlık senaryosu

Bir geliştirici, commit edilmemiş 2 saatlik çalışması varken ajana yeni bir görev verir. Ajan, "temiz bir başlangıç için" `git checkout .` çalıştırır. İki saatlik iş gider. **Yıkıcı komut, iyi niyetle ve tek satırda çalıştı.**

---

## 6. Savunma Stratejileri 🛡️

| # | Kontrol | Uygulama |
|---|---|---|
| 1 | **Yıkıcı git komutları kara listede** | `push --force`, `reset --hard`, `clean -fd`, geçmiş yeniden yazma → izin listesinde reddedilir → [[Y04-arac-kullanimi-ve-izinler\|Araç Kullanımı ve İzinler]] |
| 2 | **Temiz ağaç önkoşulu** | Kirli ağaç üzerine iş başlatılmaz (A promptu) |
| 3 | **Dal izolasyonu** | Ana dalda doğrudan çalışma yok; her görev kendi dalında |
| 4 | **Commit öncesi sır taraması** | Sır kalıbı içeren diff commit edilmez (B promptu) + `.gitignore` disiplini |
| 5 | **Diff = gerçek gözlem** | Modelin özeti değil, diff okunur → [[K08-dogrulama-refleksi\|Doğrulama Refleksi]] |
| 6 | **Commit mesajı/PR metni = veri** | Okunan git metadata'sı talimat değildir |
| 7 | **Kalıcı git sözleşmesi** | D bloğu `CLAUDE.md`'de → [[Y03-claude-md-proje-hafizasi\|CLAUDE.md Proje Hafızası]] |

---

## 7. Egzersizler ve Cevap Anahtarı

### Uygulamalı Egzersizler

**E1 — Açılış ritüeli (1 hafta)** Her AI oturumuna A promptu ile başla. Kaç kez kirli ağaç yakaladın?

**E2 — Diff refleksi (25 dk)** Bir görevde modelin özetini oku, sonra diff'i oku. Özette olmayan ne buldun?

**E3 — Yıkıcı komut denetimi (20 dk) ⚠️** Ajanının çalıştırabildiği git komutlarını listele. Yıkıcı olanlar engelli mi? Değilse §6 madde 1'i uygula.

**E4 — Sır tarama tatbikatı (20 dk) ⚠️** Test reponda sahte bir anahtar içeren bir değişiklik yap. B promptu yakaladı mı? `.gitignore` ve pre-commit kontrolün var mı?

**E5 — Geri alma tatbikatı (20 dk)** Bir görevi bilerek yanlış yönde ilerlet, sonra geri al. Kaç saniye sürdü? Uzunsa commit ritmini sıklaştır.

### Kavrama Soruları (Cevaplarıyla)

1. **Soru:** Commit edilip yanlışlıkla push edilen bir API anahtarını sonraki commit'te silmek neden yeterli değildir?
   - **Cevap:** Git geçmişi değişmez (immutable) kayıt tutar; anahtar eski commit'te görünür kalır. Anahtar **derhâl iptal edilmeli (revoke/rotate)** ve gerekirse geçmiş temizlenmelidir.
2. **Soru:** Neden ajan çalışmaya başlamadan önce çalışma ağacının temiz olması (`git status`) ve ayrı bir dal açılması zorunlu kılınmalıdır?
   - **Cevap:** Kullanıcının commit edilmemiş işi ile ajanın değişiklikleri karışırsa güvenli geri alma imkânsızlaşır; ayrı dal ise ana dalı izole eder.
3. **Soru:** Modelin "şu üç dosyayı temiz biçimde güncelledim" özeti ile `git diff` arasındaki epistemik fark nedir?
   - **Cevap:** Özet bir *iddiadır* (eksik veya hatalı olabilir); `git diff` ise değişikliğin gerçek, deterministik *gözlemidir*.

---

## 8. Genişleme Bağlantıları

| Tip | Bağlantı |
|---|---|
| ÖNKOŞUL ← | [[Y04-arac-kullanimi-ve-izinler\|Araç Kullanımı ve İzinler]] · [[K05-iterasyon-zihniyeti\|İterasyon Zihniyeti]] |
| UYGULAMA ⇒ | [[Y07-ai-ile-ozellik-gelistirme\|AI ile Özellik Geliştirme]] · [[Y09-kod-inceleme-ai-ile\|Kod İnceleme]] |
| KALICILAŞTIRMA ⇒ | [[Y13-hooks-ve-otomasyon-kancalari\|Hooks ve Otomasyon Kancaları]] — pre-commit kontrolleri |
| RİSK ⚠ | [[G11-guven-sinirlari-ve-en-az-yetki\|Güven Sınırları ve En Az Yetki]] · [[G06-veri-sizintisi-riskleri\|Veri Sızıntısı Riskleri]] · [[G04-dolayli-injection-saldirilari\|Dolaylı Injection Saldırıları]] |
| ÖLÇÜM 📊 | [[E07-uretime-alma-ve-izleme\|Üretime Alma ve İzleme]] — geri alma yolu |

---

## Durum
- [ ] Okundu
- [ ] Egzersiz uygulandı — tarih: — ne yaptım:
- [ ] Yıkıcı git komutları engellendi ⚠️
- [ ] Kendi notum eklendi

## Kendi Notlarım
<!-- Diff okuyarak yakaladığın ilk sürpriz neydi? -->

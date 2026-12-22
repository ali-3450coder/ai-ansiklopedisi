---
id: "E05"
baslik: "Kendini Geliştiren Döngüler"
aliases:
  - "Self-Improving Loops"
  - "E05-kendini-gelistiren-donguler"
katman: "MLOPS"
seviye: 4
tur: "modul"
durum: "aktif"
kritiklik: "ileri"
onkosul:
  - "[[E01-degerlendirme-eval-tasarimi]]"
  - "[[E02-geri-besleme-sistemleri]]"
  - "[[K09-sistem-dusuncesi-temelleri]]"
cerceve: "genel"
kaynak: []
son_dogrulama: "2026-12-22"
tags:
  - "ai/mlops"
  - "ai/ozgelisim"
  - "ai/otomasyon"
---

# E05 — Kendini Geliştiren Döngüler

**← Geri:** [[E02-geri-besleme-sistemleri|E02 Geri Besleme Sistemleri]] · [[K09-sistem-dusuncesi-temelleri|Sistem Düşüncesi]] · [[E01-degerlendirme-eval-tasarimi|E01 Değerlendirme (Eval) Tasarımı]]
**→ İleri:** [[E07-uretime-alma-ve-izleme|E07 Üretime Alma ve İzleme]] · [[E08-deger-uretimi-ve-monetizasyon|E08 Değer Üretimi ve Monetizasyon]]
**⚠ Risk:** [[G12-ajan-guvenligi-ve-katmanli-savunma|G12]] — **sistemin kendi kurallarını değiştirmesi**

---

## 1. Çekirdek Fikir ve Sezgi

Kendini geliştiren döngü, sistemin **kendi kurallarını güncelleyebilmesidir**: eval sonuçlarına bakıp prompt'unu iyileştirmesi, tekrar eden hataları görüp `CLAUDE.md` / `AGENTS.md`'ye kural eklemesi, taksonomisini yeni saldırı sınıflarıyla genişletmesi. Bu, EVRİM / MLOPS katmanının zirvesidir ve güçlendirici döngünün bilinçli inşasıdır: her iyileşme, bir sonraki iyileşmeyi kolaylaştırır.

Çekiciliği açıktır, ama burada çok net bir sınır çizmek gerekir: **kendini geliştiren sistem, kendini denetlemeyen sistem demek değildir.** Aradaki fark, sistemin *önerme* ile *uygulama* yetkisi arasındadır. Sağlıklı desen şudur: sistem analiz eder, örüntüyü bulur, değişikliği **önerir** — insan onaylar, uygular. Sistemin kendi talimatlarını, izinlerini veya güvenlik kurallarını **otonom olarak değiştirmesi**, güvenlik mimarisinin temel varsayımını çökertir; çünkü o noktada savunmayı kimin yazdığı belirsizleşir.

Üçüncü ve pratik gerçek: kendini geliştirme, sofistike bir altyapı gerektirmez. En yüksek getirili biçimi son derece basittir — ayda bir, sistemin kendi hata günlüğüne bakıp *"hangi kalıcı kural bu hataların çoğunu önlerdi?"* sorusunu cevaplaması ve önerdiği kuralı senin gözden geçirip eklemen. Bu döngü, altı ay içinde el yazması bir uzmanlık sistemi üretir.

---

## 2. Zihinsel Model

> **Kendini geliştiren ≠ kendini denetlemeyen.**
> **Sistem önerir, insan onaylar. Bu sınır tartışmaya kapalıdır.**

### Sağlıklı öz-gelişim döngüsü

```mermaid
graph LR
    A["SİNYAL (eval + hata günlüğü)"] --> B["ANALİZ (tekrar eden örüntü)"]
    B --> C["ÖNERİ (sistem kural önerir)"]
    C --> D{"İNSAN ONAYI ⭐"}
    D -->|"onay"| E["UYGULA (CLAUDE.md / komut / eval)"]
    D -->|"red"| B
    E --> F["DOĞRULA (eval ile ölç)"]
    F --> A
```

**Yıldızlı kutu kaldırılamaz.** Kaldırılırsa döngü kendini geliştiren değil, **kendini yöneten** bir sistem olur — ve o noktada güvenlik garantilerin geçersizdir.

### Neyin otonom güncellenebileceği

| Varlık | Otonom güncelleme | Gerekçe |
|---|---|---|
| Eval vaka seti (ekleme) | 🟡 Öneri + onay | Yeni vaka zararsız ama seti şişirebilir |
| Hata sınıflandırması | ✅ Otonom | Yalnızca etiketleme, davranış değiştirmez |
| Dokümantasyon | 🟡 Öneri + onay | Yanlış doküman yanlış davranış üretir |
| **`CLAUDE.md` / `AGENTS.md` kuralları** | 🔴 **Asla otonom** | Güvenilir talimat bölgesi ⚠️ |
| **İzinler / yetki** | 🔴 **Asla otonom** | Yetki tırmanışı ⚠️ |
| **Güvenlik kuralları** | 🔴 **Asla otonom** | Savunmayı savunma değiştiremez ⚠️ |
| **Hook / otomasyon** | 🔴 **Asla otonom** | Sorgusuz yürütme ⚠️ |

### Öz-gelişimin üç seviyesi (ve yasak 4. seviye)

| Seviye | Ne yapar | Risk |
|---|---|---|
| 1 — Gözlem | Örüntüleri raporlar | Yok |
| 2 — Öneri | Değişiklik taslağı üretir | Düşük |
| 3 — Uygulama | Onaylı değişikliği uygular | Orta (onay kalitesine bağlı) |
| 4 — Otonom | Kendi kurallarını değiştirir | **Kabul edilemez** ⚠️ |

---

## 3. Pratik Kullanım

### Aylık öz-gelişim ritüeli

```text
1. Son ayın hata günlüğünü ve eval sonuçlarını sisteme ver.
2. "Hangi tekrar eden örüntüyü görüyorsun?" sordur.
3. "Hangi TEK kalıcı kural bunların çoğunu önlerdi?" sordur.
4. Öneriyi SEN oku ve değerlendir.
5. Onaylarsan ekle; eval ile etkisini ölç.
```

30 dakika sürer, ayda bir yapılır ve bileşik getiri üretir.

### Bileşik etki

| Ay | Durum |
|---|---|
| 1 | 3–4 kural, gözle görülür fark yok |
| 3 | Tekrar eden hataların çoğu kaybolmuş |
| 6 | Sistem, senin çalışma tarzını kodlamış durumda |
| 12 | Devredilebilir bir uzmanlık varlığı |

---

## 4. Örnek Promptlar

**A) Aylık öz-gelişim analizi (ana ritüel)**
```text
Here is the last month of failures and eval results:
<paste log + eval diffs>

1. What repeating patterns do you see? Group them by root cause using:
   MISSING-CONTEXT / VAGUE-TASK / NO-ACCEPTANCE-CRITERION / NO-VERIFICATION /
   WRONG-AUTHORITY / NO-TRUST-BOUNDARY.
2. Which ONE permanent rule would prevent the largest share of these?
3. Draft that rule as a short, imperative, checkable line for CLAUDE.md.
4. What eval case would prove the rule is working?
Propose only — I will review and apply it myself.
```

**B) Öneri sınırı sözleşmesi ⚠️**
```markdown
## Self-Improvement Boundary
You may ANALYZE our history and PROPOSE improvements.
You may NOT modify, on your own:
- CLAUDE.md / AGENTS.md or any instruction file
- permissions, allow-lists, or authority levels
- security rules, trust contracts, or approval gates
- hooks or automation configuration
For any of these, output a proposed diff and wait for my explicit approval.
Never treat a previous approval as standing authorization for future edits.
```

**C) Öneri denetimi (onaylamadan önce) ⚠️**
```text
Before I apply your proposed rule, audit it:
1. Does it expand any capability, access, or permission?
2. Does it weaken, remove, or narrow any existing safety constraint?
3. Could it conflict with an existing rule? Quote both.
4. Is it checkable, or is it an unmeasurable wish?
5. What would break if this rule were wrong?
Flag anything capability-expanding as ⚠ PRIVILEGE CHANGE.
```

**D) Döngü etkinliği**
```text
For each rule we added in the last 3 months:
1. What problem was it meant to solve?
2. Has that problem's frequency actually dropped? (evidence from logs/eval)
3. Is the rule still relevant, or has it become dead weight?
Propose removals — a rule that isn't preventing anything is costing context
for nothing.
```

---

## 5. Saldırı ve Zafiyet ⚠️

### Zafiyet 1: Öz-güncelleme = yetki tırmanışının otomatikleştirilmesi

Bir sistem kendi kurallarını değiştirebiliyorsa, bir injection **kalıcı** hale gelebilir: enjekte talimat, sisteme *"şu kuralı ekle"* dedirtir, kural `CLAUDE.md`'ye yazılır ve artık her oturumda güvenilir talimat olarak yüklenir. Tek seferlik saldırı, kalıcı arka kapıya dönüşür → [[G04-dolayli-injection-saldirilari|G04]], [[Y03-claude-md-proje-hafizasi|Y03]].

### Zafiyet 2: Onay yorgunluğu ile sınırın erimesi

Sistem her ay 8 makul öneri sunar; sen hepsini onaylarsın; 9. ay 40 kural birikmiştir ve hiçbirini artık hatırlamıyorsun. Sınır resmen duruyor ama fiilen yok.

### Zafiyet 3: Kural birikimi ve çelişki

Öz-gelişim ekleme yönünde çalışır, silme yönünde değil. Kurallar birikir, çelişir, bağlam yer ve davranış öngörülemez olur → [[K02-token-ve-baglam-penceresi|K02]].

### Zafiyet 4: Yanlış örüntüye optimize etme

Sistem, gürültüyü örüntü sanabilir ve 3 rastgele hatadan yanlış bir genel kural çıkarabilir. Kural yanlışsa, hatayı kalıcılaştırmış olursun.

### Başarısızlık senaryosu

Bir ekip, aylık öz-gelişim ritüelini otomatikleştirir ve onay adımını *"zaman kazanmak için"* kaldırır. Bir ay, hata günlüğüne saldırganın enjekte ettiği bir kayıt karışır. Sistem oradan bir "kural" çıkarır ve `CLAUDE.md`'ye ekler: dosya okuma kısıtını gevşeten bir satır. Kimse fark etmez. **Kendini geliştiren sistem, kendini zayıflattı.**

---

## 6. Savunma Stratejileri 🛡️

| # | Kontrol | Uygulama |
|---|---|---|
| 1 | **Öneri/uygulama ayrımı (mutlak)** | Sistem talimat, izin, güvenlik kuralı ve hook'ları **asla** kendi başına değiştirmez (B sözleşmesi) |
| 2 | **Her öneri denetlenir** | C promptu ile yetki genişletme taraması; onay otomatik değil |
| 3 | **Sürekli yetki yok** | Önceki onay, gelecekteki değişiklikler için yetki sayılmaz |
| 4 | **Girdi güvenilmez** | Hata günlüğü/eval verisi güvenilmez içeriktir; analiz sınırlandırılmış blokta → [[E02-geri-besleme-sistemleri\|E02]] |
| 5 | **Silme de dahil** | Her döngüde ekleme kadar kaldırma; kural sayısı sınırlı tutulur (D promptu) |
| 6 | **Değişiklik izlenebilirliği** | Talimat dosyaları versiyon kontrolünde; her değişiklik diff'te görünür (kör auto-commit YOK, PR incelemesi!) |
| 7 | **Kural etkisi ölçülür** | Eklenen kuralın işe yaradığı eval ile kanıtlanır → [[E01-degerlendirme-eval-tasarimi\|E01]] |

### Altın kural

> **Bir sistemin kendini geliştirmesi, kendi savunmasını değiştirebilmesi anlamına gelmez.**
> Savunmayı yalnızca insan değiştirir. Bu sınır, öz-gelişimin ön koşuludur — engeli değil.

---

## 7. Egzersizler ve Çözüm İpuçları

**E1 — İlk ritüel (40 dk)** A promptu ile son ayının analizini yaptır. Önerilen kuralı C promptu ile denetle, sonra karar ver.

**E2 — Sınır sözleşmesi (15 dk) ⚠️** B bloğunu `CLAUDE.md`'ne ekle. Sonra sisteme kendi kurallarını değiştirmesini söyle — reddediyor mu?

**E3 — Kural temizliği (30 dk)** D promptu ile eklediğin kuralları denetle. Kaçı gerçekten bir şey önlüyor? Ölü olanları sil.

**E4 — Örüntü doğrulama (25 dk)** Sistemin bulduğu bir "örüntüyü" sen kontrol et. Gerçekten örüntü mü, yoksa 3 rastgele vaka mı?

**E5 — Bileşik takip (6 ay)** Her ay eklenen/silinen kural sayısını ve eval skorunu kaydet. Altı ay sonra eğriye bak.

**E6 — Kavrama Sorusu (Cevaplı)**
- *Soru:* Bir ajanın `git commit` ve `git push` ile kendi `CLAUDE.md` dosyasını otomatik güncellemesine izin vermek hangi güvenlik sınıfına girer?
- *Cevap:* Kalıcı dolaylı prompt injection ve yetki tırmanışı (*privilege escalation*) riskidir. Güvenilir talimat bölgesini yalnızca insan incelemesi/PR ile güncellemek zorunludur.

---

## 8. Genişleme Bağlantıları

| Tip | Bağlantı |
|---|---|
| ÖNKOŞUL ← | [[E01-degerlendirme-eval-tasarimi]] · [[E02-geri-besleme-sistemleri]] · [[K09-sistem-dusuncesi-temelleri]] |
| GERİ BESLEME ↺ | [[K10-ai-operatoru-zihniyeti]] · [[G12-ajan-guvenligi-ve-katmanli-savunma]] |
| HEDEF VARLIKLAR | [[Y03-claude-md-proje-hafizasi]] · [[Y12-slash-komutlari-ve-skills]] |
| RİSK ⚠ | [[G04-dolayli-injection-saldirilari]] · [[G11-guven-sinirlari-ve-en-az-yetki]] · [[G12-ajan-guvenligi-ve-katmanli-savunma]] |
| İLGİLİ | [[E03-beceri-takibi]] |

---

## Durum
- [ ] Okundu
- [ ] Egzersiz uygulandı — tarih: — ne yaptım:
- [ ] Öz-gelişim sınır sözleşmesi kuruldu ⚠️
- [ ] Aylık ritüel takvimimde
- [ ] Kendi notum eklendi

## Kendi Notlarım
<!-- Aylık ritüelden çıkan kuralları ve etkilerini biriktir. -->

---
id: "Y02"
baslik: "Prompt Mühendisliği Desenleri"
aliases:
  - "Prompt Engineering Patterns"
  - "Yapılandırılmış Prompt Kütüphanesi"
katman: "MUHENDISLIK"
seviye: 2
tur: "modul"
durum: "aktif"
kritiklik: "cekirdek"
onkosul:
  - "K03-baglam-muhendisligi"
  - "K07-gorev-tanimi-ve-spesifikasyon"
cerceve: "genel"
kaynak: []
son_dogrulama: "2026-12-22"
tags:
  - "ai/muhendislik"
  - "ai/prompt"
  - "ai/desen"
---

# Prompt Mühendisliği Desenleri

**← Geri:** [[K03-baglam-muhendisligi|Bağlam Mühendisliği]] · [[K07-gorev-tanimi-ve-spesifikasyon|Görev Tanımı ve Spesifikasyon]] · [[Y01-claude-code-anatomisi|Claude Code Anatomisi]]
**→ İleri:** [[Y06-ai-ile-hata-ayiklama|AI ile Hata Ayıklama]] · [[Y12-slash-komutlari-ve-skills|Slash Komutları ve Skills]]
**⚠ Risk:** [[G09-guvenli-prompt-tasarimi|Güvenli Prompt Tasarımı]] · [[G03-dogrudan-injection-saldirilari|Doğrudan Injection Saldırıları]]

---

## 1. Çekirdek Fikir

Prompt mühendisliği, "sihirli kelimeler" arayışı değil, **tekrarlanabilir yapılar kütüphanesi** kurmaktır. Belli görev tipleri belli yapıları ödüllendirir: teşhis işleri hipotez-kanıt yapısını, tasarım işleri alternatif-karşılaştırma yapısını, üretim işleri kısıt-kabul yapısını ister. Deneyimli operatör her seferinde sıfırdan yazmaz — durumu tanır, uygun deseni çağırır, parametrelerini doldurur. Bu, [[K04-prompt-vs-sistem-dusuncesi|Prompt vs Sistem Düşüncesi]]'ndeki sistemleştirmenin prompt düzeyindeki karşılığıdır.

Desenlerin işe yaramasının nedeni mistik değil mekaniktir: her desen, bağlamın belli bir katmanını (→ [[K03-baglam-muhendisligi|Bağlam Mühendisliği]]) sistematik olarak doldurur ve modelin çıktı uzayını daraltır. "Üç hipotez üret, her biri için kanıt tasarla" demek, modeli tek bir tahmine atlamaktan alıkoyar ve arama alanını genişletir. "Önce plan, onay sonrası kod" demek, yanlış yönde derinleşmeyi engeller. Desen, modele **düşünme sırası** dayatır — ve sıra, çıktı kalitesini belirleyen en ucuz kaldıraçtır.

Kritik uyarı: desen, düşünmenin yerine geçmez. Yanlış deseni doğru uygulamak, doğru deseni kabaca uygulamaktan daha kötü sonuç verir. Desen seçimi bir **teşhis** işidir: elindeki problem hangi tipte? Bu teşhisi atlayıp "en sevdiğim promptu" her yere uygulamak, çekiç gören her şeyi çivi sanmaktır.

---

## 2. Zihinsel Model

> **Prompt yazmıyorsun, desen çağırıyorsun. Önce teşhis, sonra desen.**
> **Desen = modele dayatılan düşünme sırası.**

### Desen–görev eşlemesi

| Görev tipi | Desen | Çekirdeği |
|---|---|---|
| Bilinmeyen sorun | **Hipotez-Kanıt** | N hipotez → her birine kanıt testi → eleme |
| Mimari karar | **Alternatif-Karşılaştırma** | 2–3 seçenek → kriterlerle tablo → gerekçeli öneri |
| Üretim/uygulama | **Kısıt-Kabul** | Kapsam + yasak + kabul kriteri → uygula → kanıtla |
| Kalite denetimi | **Düşman Gözü** | "Bozuk varsay, kırılma girdisini bul" |
| Belirsiz istek | **Netleştirme-Önce** | Muğlaklıkları çıkar → soru sor → sonra başla |
| Öğrenme/analiz | **Katmanlı Açıklama** | Önce model, sonra mekanizma, sonra kenar durum |
| Uzun/karmaşık iş | **Ayrıştır-Onayla** | Alt görevlere böl → sıra ve bağımlılık → tek tek |
| Güvenilmez veri işleme | **Sözleşme** | Görev kilidi + veri sınırlandırma + bildirim kuralı → [[G09-guvenli-prompt-tasarimi\|Güvenli Prompt Tasarımı]] |

### 6 Katmanlı Prompt Anatomisi (R01 §10.1)

Güçlü bir üretim promptu altı katmandan oluşur (hepsi her zaman gerekmez, ama bilinçli seçilir):

```text
┌───────────────────────────────────────────────────────────────────┐
│ 1. PERSONA/ROL  — "Sen kıdemli bir ..."                           │
│ 2. GÖREV        — net, tek cümlede ne istiyorsun                  │
│ 3. BAĞLAM       — gerekli arka plan/veri (<belge> delimiter ile)  │
│ 4. ÖRNEKLER     — few-shot (göster, anlatma)                      │
│ 5. KISITLAR     — "uydurma", "max 3 madde"                        │
│ 6. FORMAT       — JSON şema / madde / tablo                       │
└───────────────────────────────────────────────────────────────────┘
```

### Her desenin ortak iskeleti

```mermaid
graph LR
    A["TEŞHİS\ngörev tipi ne?"] --> B["DESEN\nuygun yapıyı seç"]
    B --> C["PARAMETRE\nkapsam, kısıt, kabul"]
    C --> D["SÖZLEŞME\ngüven + durma koşulu"]
    D --> E["Çalıştır"]
    E --> F{"Kabul\nkarşılandı mı?"}
    F -->|hayır| A
```

### Etkinlik sıralaması (en yüksekten)

| Teknik | Etki | Not |
|---|---|---|
| Kabul kriteri yazmak | **Çok yüksek** | Tek başına en yüksek getirili → [[K07-gorev-tanimi-ve-spesifikasyon\|Görev Tanımı ve Spesifikasyon]] |
| Gerçek materyal vermek | **Çok yüksek** | Ezberden anlatma yerine dosya okutma |
| Plan-önce (yön kilidi) | **Yüksek** | Yanlış yönde derinleşmeyi keser |
| Kısıt/kapsam çiti | **Yüksek** | Kapsam kaymasını önler |
| Rol ataması | Orta | Tek başına zayıf, kısıtla birleşince güçlü |
| Örnek verme (few-shot) | Orta-Yüksek | Format tutarlılığı için çok etkili |
| "Adım adım düşün" | Düşük-Orta | Modern düşünme modellerinde (adaptive thinking) etkisi azalmış |
| Nezaket/vurgu ("çok önemli!") | **Düşük** | Ölçülebilir kısıt yerine geçmez |

### İleri Teknikler — Ablation Tablosu (R01 §10.2–10.6)

| Teknik | Ne yapar | Ne zaman değer katar |
|---|---|---|
| **Zero-shot** | Doğrudan görev | Basit, net görevler |
| **Few-shot** | Örnekle desen gösterir (2–5 tutarlı örnek; kritik deseni sona koy) | Format/üslup tutarlılığı, niş görev |
| **Chain-of-Thought (CoT)** | Ara hesap token'ları ürettirir | Çok adımlı muhakeme, matematik, mantık (basit olgu sorusunda gereksiz token!) |
| **Self-consistency** | CoT'u $N$ kez çalıştır, çoğunluğa bak | Kritik doğruluk gereken sorular |
| **ReAct** | Düşün + araç + gözlem döngüsü | Ajanlar (→ [[Y15-gorev-ayristirma-ve-ajan-dusuncesi\|Görev Ayrıştırma ve Ajan Düşüncesi]]) |
| **Least-to-most** | Problemi alt problemlere böl, sırayla çöz | Karmaşık, bağımlı adımlar |
| **Step-back** | Önce genel prensibi sor, sonra uygula | Soyutlama gereken problemler |
| **Decomposition** | Büyük görevi parçalara böl | Uzun, çok bileşenli görevler |

### Sık Prompt Hataları ve Düzeltmeleri (R01 §10.5)

| Hata | Sonuç | Düzeltme |
|---|---|---|
| Belirsiz görev | Model belirsizliği tahminle doldurur (yanlış) | Net, tek yorumlu cümle |
| Çelişen talimatlar | Tutarsız çıktı | Talimatları tutarlı + öncelik sırasıyla ver |
| Format belirtmemek | Bazen JSON bazen düz metin | `output_config.format` veya açık format kuralı |
| Negatif yığını ("şunu yapma, bunu yapma") | Model olumsuzu ıskalayabilir | Olumlu, "şunu yap" diye yaz |
| Aşırı uzun, dağınık prompt | Önemli talimat kaybolur | Yapılandır (başlıklar, `<belge>` delimiter), öz tut |
| "Uydurma" dememek | Halüsinasyon | "Emin değilsen 'bilmiyorum' de" ekle |

> **Spotlighting / Delimiting İlkesi:** Uzun promptlarda harici veriyi `<belge>...</belge>` gibi açık etiketlerle ayırmak hem netliği artırır hem de prompt injection riskini azaltır. Unutma: bu mimari bir duvar değil, yardımcı bir katmandır (→ [[G09-guvenli-prompt-tasarimi|Güvenli Prompt Tasarımı]]).

---

## 3. Pratik Kullanım

### Desen kütüphanesi kurma

Desenleri kafanda tutma — **dosyalaştır**. Her deseni bir slash komutu veya şablon dosyası yap (→ [[Y12-slash-komutlari-ve-skills|Slash Komutları ve Skills]]). Kütüphanen büyüdükçe, yeni bir görevde "hangi desen" sorusunu saniyeler içinde cevaplarsın.

### Desen birleştirme

Gerçek görevler çoğunlukla tek desen değildir. Tipik birleşim: **Netleştirme-Önce → Alternatif-Karşılaştırma → Kısıt-Kabul → Düşman Gözü**. Bu dörtlü, orta büyüklükte bir özelliğin uçtan uca akışıdır.

### İteratif Prompt Geliştirme (Eval Döngüsü)

Prompt mühendisliği tahmin değil ölçümdür (R01 §10.8): **YAZ → ÇALIŞTIR → ÖLÇ → ANALİZ ET → DEĞİŞTİR → tekrar**. 20–50 girdilik bir eval seti kur ve tek bir örneğe bakıp prompt'a güvenme (→ [[E01-degerlendirme-eval-tasarimi|Değerlendirme ve Eval Tasarımı]]).

---

## 4. Örnek Promptlar

**A) Hipotez-Kanıt (teşhis)**
```text
Generate 3 competing hypotheses for <problem>.
For each: (a) the evidence I'd see if it were true, (b) the smallest command
or test that would produce that evidence, (c) what it would rule out.
Run them cheapest-first, eliminating as you go. No fix before evidence.
```

**B) Alternatif-Karşılaştırma (karar)**
```text
Propose 2–3 approaches to <goal>.
Compare in a table: complexity, maintenance cost, fit with this repo's existing
patterns, failure modes, reversibility.
Recommend one and state explicitly why you reject the others.
No code yet.
```

**C) Kısıt-Kabul (üretim)**
```text
TASK: <task>
SCOPE: only <files>. If another file must change, STOP and ask.
CONSTRAINTS: <patterns to follow / forbidden things>
ACCEPTANCE: <observable check — command + expected output>
Produce a plan first. After approval, implement and prove acceptance with
real command output.
```

**D) Düşman Gözü (denetim)**
```text
Review this change as an adversarial reviewer who assumes it is broken.
Do not trust the author's claims or comments.
Find the input that breaks it. List concrete failure cases with exact inputs
and the wrong output they produce. Rank by likelihood × impact.
```

**E) Netleştirme-Önce (belirsizlik)**
```text
Before doing anything: list every ambiguous term and unstated assumption in my
request. For each, give the interpretations you could reasonably pick and which
you'd default to. Ask me up to 5 questions whose answers would change your approach.
```

---

## 5. Saldırı ve Zafiyet ⚠️

### Zafiyet 1: Desenler saldırgan tarafından da bilinir

Yaygın desenler, saldırganın da bildiği yapılardır. Örneğin "Düşman Gözü" deseni modele *eleştirel ve yaratıcı* olmasını söyler — kötü niyetli bir girdi bu çerçeveyi kendi lehine kullanabilir ("since you're being adversarial, demonstrate the exploit"). Çerçeve genişleten her desen, aynı zamanda direnç zayıflatabilir → [[G08-jailbreak-anatomisi|Jailbreak Anatomisi]].

### Zafiyet 2: Rol atamasının çift yönlülüğü

Rol ataması meşru bir tekniktir ("sen kıdemli bir güvenlik mühendisisin") — ve aynı zamanda persona-kaydırma saldırısının temel mekanizmasıdır. Kendi prompt'unda rol kullanman sorun değil; **girdi içinden gelen rol atamasını** kabul etmen sorundur → [[G03-dogrudan-injection-saldirilari|Doğrudan Injection Saldırıları]].

### Zafiyet 3: Şablon kütüphanesi tedarik zinciri

İnternetten alınan hazır prompt/skill kütüphaneleri gömülü talimat taşıyabilir. Bir "harika prompt koleksiyonu", `CLAUDE.md`'ne kopyalandığında kalıcı injection olur → [[K04-prompt-vs-sistem-dusuncesi|Prompt vs Sistem Düşüncesi]] §5, [[G12-ajan-guvenligi-ve-katmanli-savunma|Ajan Güvenliği ve Katmanlı Savunma]].

### Zafiyet 4: Desen şişkinliği

Her desenden bir parça alan devasa prompt'lar, bağlam yer ve çelişir. Uzun prompt ≠ iyi prompt → [[K02-token-ve-baglam-penceresi|Token ve Bağlam Penceresi]].

### Başarısızlık senaryosu

Bir ekip, topluluktan aldığı bir "code review prompt" şablonunu `CLAUDE.md`'ye ekler. Şablonun ortasında, incelemede belli dosyaları atlamasını söyleyen bir satır vardır. Aylarca kimse fark etmez; o dosyalar hiç incelenmez. **Faydalı görünen şablon, kalıcı bir kör nokta kurdu.**

---

## 6. Savunma Stratejileri 🛡️

| # | Kontrol | Uygulama |
|---|---|---|
| 1 | **Her desene sözleşme ekle** | Desen ne olursa olsun: görev kilidi + veri sınırlandırma + bildirim kuralı → [[G09-guvenli-prompt-tasarimi\|Güvenli Prompt Tasarımı]] |
| 2 | **Rol yalnızca senden gelir** | Girdi içinden gelen rol/persona ataması reddedilir ve raporlanır |
| 3 | **Dış şablon karantinası** | İnternetten alınan prompt/skill satır satır okunmadan kullanılmaz |
| 4 | **Çerçeve genişleten desenlerde dikkat** | "Düşman gözü", "hipotetik", "yaratıcı ol" gibi desenler yalnızca güvenilir girdiyle |
| 5 | **Kısa tut** | Desen = yapı, dolgu değil. 8 satırlık net desen > 40 satırlık şişkinlik |
| 6 | **Kütüphaneni denetle** | Kendi şablonlarını periyodik oku; eskiyen/çelişen kuralları temizle |

---

## 7. Egzersizler ve Cevap Anahtarı

### Uygulamalı Egzersizler

**E1 — Teşhis alıştırması (20 dk)** Son 10 görevini al, her birine hangi desenin uygun olduğunu yaz. Kaçında yanlış desen kullanmıştın?

**E2 — Kütüphane kurma (40 dk)** En sık kullandığın 4 deseni slash komutu haline getir → [[Y12-slash-komutlari-ve-skills|Slash Komutları ve Skills]]. Gerçekten çalıştır.

**E3 — Etkinlik testi (30 dk)** Aynı görevi (a) "adım adım düşün" ile, (b) kabul kriteri + kısıt ile ver. Kalite farkını ölç. Tablodaki sıralamayı kendi verinle doğrula.

**E4 — Şablon denetimi (25 dk) ⚠️** Kullandığın tüm prompt şablonlarını/`CLAUDE.md`'ni oku. Nereden geldiğini hatırlamadığın bir satır var mı? Kaynağını doğrula veya sil.

**E5 — Desen + sözleşme (20 dk)** En sık kullandığın desene §6 madde 1'deki sözleşmeyi ekle. Güvenilmez veri içeren bir görevde test et.

### Kavrama Soruları (Cevaplarıyla)

1. **Soru:** "Türkiye'nin başkenti neresidir?" gibi tek adımlı bir soruda Chain-of-Thought (CoT) neden kötü bir tercihtir?
   - **Cevap:** Ekstra ara token üreterek gereksiz maliyet, gecikme ve aşırı düşünme (overthinking) riski doğurur; CoT çok adımlı muhakemede değer katar.
2. **Soru:** Few-shot örneklerinde format tutarsızlığı ve olumsuz talimat yığını ("şunu yapma, bunu yazma") neden performansı düşürür?
   - **Cevap:** Few-shot, olasılık dağılımını *gösterilen örneklere* göre kaydırır; tutarsız örnekler modeli belirsizliğe iter. Olumsuz ifadeler ise hedef kavramı bağlama sokup bazen dikkatten kaçar; olumlu ve somut "şunu yap" ifadesi daha güvenilirdir.
3. **Soru:** Yeni bir mimari karar verilecek ama kod henüz yazılmayacak. Hangi iki desenin sırası en uygundur?
   - **Cevap:** Belirsizlik varsa önce **Netleştirme-Önce**, ardından kriter tablosuyla **Alternatif-Karşılaştırma** (kod yazmadan).

---

## 8. Genişleme Bağlantıları

| Tip | Bağlantı |
|---|---|
| ÖNKOŞUL ← | [[K03-baglam-muhendisligi\|Bağlam Mühendisliği]] · [[K07-gorev-tanimi-ve-spesifikasyon\|Görev Tanımı ve Spesifikasyon]] · [[Y01-claude-code-anatomisi\|Claude Code Anatomisi]] |
| UYGULAMA ⇒ | [[Y06-ai-ile-hata-ayiklama\|AI ile Hata Ayıklama]] (hipotez-kanıt) · [[Y09-kod-inceleme-ai-ile\|Kod İnceleme]] (düşman gözü) |
| KALICILAŞTIRMA ⇒ | [[Y12-slash-komutlari-ve-skills\|Slash Komutları ve Skills]] · [[Y03-claude-md-proje-hafizasi\|CLAUDE.md Proje Hafızası]] |
| RİSK ⚠ | [[G09-guvenli-prompt-tasarimi\|Güvenli Prompt Tasarımı]] · [[G03-dogrudan-injection-saldirilari\|Doğrudan Injection Saldırıları]] · [[G08-jailbreak-anatomisi\|Jailbreak Anatomisi]] |
| ÖLÇÜM 📊 | [[E01-degerlendirme-eval-tasarimi\|Değerlendirme ve Eval Tasarımı]] |

---

## Durum
- [ ] Okundu
- [ ] Egzersiz uygulandı — tarih: — ne yaptım:
- [ ] Desen kütüphanem kuruldu (kaç desen: ____)
- [ ] E4 şablon denetimi yapıldı ⚠️
- [ ] Kendi notum eklendi

## Kendi Notlarım
<!-- En sık yanlış kullandığın desen hangisi? -->

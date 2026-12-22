---
id: "Y06"
baslik: "AI ile Hata Ayıklama"
aliases:
  - "AI Debugging"
  - "Hipotez-Kanıt Döngüsü"
katman: "MUHENDISLIK"
seviye: 2
tur: "modul"
durum: "aktif"
kritiklik: "standart"
onkosul:
  - "K05-iterasyon-zihniyeti"
  - "K08-dogrulama-refleksi"
  - "Y02-prompt-muhendisligi-desenleri"
cerceve: "genel"
kaynak: []
son_dogrulama: "2026-12-22"
tags:
  - "ai/muhendislik"
  - "ai/debugging"
  - "ai/hipotez-kanit"
---

# AI ile Hata Ayıklama

**← Geri:** [[K05-iterasyon-zihniyeti|İterasyon Zihniyeti]] · [[K08-dogrulama-refleksi|Doğrulama Refleksi]] · [[Y02-prompt-muhendisligi-desenleri|Prompt Mühendisliği Desenleri]]
**→ İleri:** [[Y08-test-odakli-ai-akisi|Test Odaklı AI Akışı]] · [[Y09-kod-inceleme-ai-ile|Kod İnceleme]]
**⚠ Risk:** [[G05-gizli-talimat-saldirilari|Gizli Talimat Saldırıları]] · [[G06-veri-sizintisi-riskleri|Veri Sızıntısı Riskleri]]

---

## 1. Çekirdek Fikir

Hata ayıklama, AI'ın en çok yanlış kullanıldığı alandır. Tipik acemi akışı şudur: hata mesajını yapıştır, "düzelt" de, önerilen yamayı uygula, çalışmazsa tekrar yapıştır. Bu, hata ayıklama değil **yama kumarıdır** — çünkü nedeni bulmadan sonucu değiştirmeye çalışır. Model bu akışta kaçınılmaz olarak "en olası düzeltmeyi" üretir; olası düzeltme çoğu zaman semptomu bastırır, nedeni bırakır ve hata başka bir yerde yeniden doğar.

Doğru akış **hipotez–kanıt döngüsüdür**: birden fazla açıklama üret, her açıklama için "doğruysa hangi gözlemi görürüm" sorusunu cevapla, en ucuz gözlemden başlayarak eleme yap. Bu yaklaşımın gücü modelin zekâsından değil, **arama alanını sistematik daraltmasından** gelir. Tek hipoteze atlayan bir model, yanlış hipotezde derinleşir ve her adımda daha ikna edici hale gelir (→ [[K01-yapay-zeka-gercekte-nedir|Yapay Zekâ Gerçekte Nedir?]], tek yönlü lastik). Üç hipotez istemek, bu tuzağı yapısal olarak kırar.

Üçüncü ilke: **model senin gözün değil, senin elin.** Hata ayıklamada asıl değer, modelin "bilmesi" değil, hipotezleri hızlıca test edebilmesidir — komut çalıştırır, log filtreler, minimal tekrar üretim yazar. Ama her sonucu **gerçek çıktıyla** görmen şart; "muhtemelen bu yüzden" cümlesi bir kanıt değildir (→ [[K08-dogrulama-refleksi|Doğrulama Refleksi]]).

---

## 2. Zihinsel Model

> **Neden bulunmadan yapılan düzeltme, yama kumarıdır.**
> **Tek hipotez = yanlışta derinleşme. Üç hipotez = arama alanı.**

### Hipotez–kanıt döngüsü

```mermaid
graph LR
    A["Semptom\ntam hata çıktısı"] --> B["3 HİPOTEZ\nrakip açıklamalar"]
    B --> C["Her biri için:\nhangi kanıt?\nen ucuz test?"]
    C --> D["Ucuzdan başla\nçalıştır"]
    D --> E{"Kanıt\nayırt etti mi?"}
    E -->|hayır| C
    E -->|evet| F["Kök neden"]
    F --> G["Düzeltme + regresyon testi"]
```

### Kanıt maliyeti sıralaması

| Kanıt tipi | Maliyet | Ne zaman |
|---|---|---|
| Mevcut log/çıktıyı okuma | Çok ucuz | Her zaman ilk |
| Tek komut çalıştırma | Ucuz | İkinci |
| Küçük tekrar üretim (repro) | Orta | Hipotez daraldığında |
| Kod izleme / enstrümantasyon | Pahalı | Son çare |
| Ortamı yeniden kurma | Çok pahalı | Gerçekten gerekliyse |

**Kural:** Kanıt maliyeti, ayırt etme gücüne bölünerek sıralanır. En çok hipotezi eleyen en ucuz test önce çalıştırılır.

### Hata ayıklamanın 3 yasağı

| Yasak | Neden |
|---|---|
| Nedeni bulmadan düzeltme yazmak | Semptom bastırılır, hata taşınır |
| Tek seferde birden fazla şey değiştirmek | Hangi değişikliğin işe yaradığı bilinmez |
| "Çalıştı galiba" ile kapatmak | Tesadüfi düzelmeler geri gelir → [[K08-dogrulama-refleksi\|Doğrulama Refleksi]] |

### Profesyonel Hata Ayıklama Döngüsü

Tam hata mesajını, yeniden üretim adımlarını, beklenen/gerçek sonucu ve ortam sürümlerini topla. Önce hatayı yeniden üret; **bir hipotezi tek kontrollü değişiklikle sınamaya çalış.** Belirtiyi susturmak yerine nedeni düzelt. Tekrarlanabilir bir hata için regresyon kontrolü ekle.

```text
Şu hatayı incele: [mesaj ve yeniden üretim].
Önce ilgili dosyaları oku; kök nedeni kanıtıyla açıkla.
Yalnızca [kapsam] içinde en küçük düzeltmeyi yap.
Mevcut test düzenini kullan; beklenen davranışı doğrula.
Çalıştırdığın kontrolü, sonucu ve çalıştırılamayan kontrolü raporla.
```

---

## 3. Pratik Kullanım

### Malzeme kalitesi belirleyicidir

Hata ayıklamada bağlamın **materyal katmanı** her şeydir (→ [[K03-baglam-muhendisligi|Bağlam Mühendisliği]]):

| Zayıf materyal | Güçlü materyal |
|---|---|
| "hata alıyorum, token ile ilgili galiba" | Hata çıktısının **tam** metni (stack trace dahil) |
| "bazen çalışmıyor" | Tekrar üretim adımları + hangi girdide |
| Ekran görüntüsü tarifi | Gerçek komut + gerçek çıktı |
| "şu dosyada olabilir" | İlgili dosyaları modele okutmak |
| Sürüm bilgisiz rapor | Ortam sürümleri (OS, runtime, bağımlılık) + beklenen/gerçek sonuç |

### Log hijyeni

400 satırlık log'u ham yapıştırma — bağlamı kirletir ve saldırı yüzeyini büyütür (→ [[K02-token-ve-baglam-penceresi|Token ve Bağlam Penceresi]]). Önce filtrele: hata bloğu + öncesindeki 20 satır + varsa ilgili istek kimliği.

---

## 4. Örnek Promptlar

**A) Hipotez–kanıt döngüsü (ana desen)**
```text
Do not propose a fix yet.
1. Generate 3 competing hypotheses for the cause below.
2. For each: (a) what evidence would I observe if it were true,
   (b) the cheapest command/check producing that evidence,
   (c) which other hypotheses it would eliminate.
3. Order the checks by (elimination power / cost) and run them in that order.
4. Report which hypothesis survived and the evidence that settled it.
Only then propose a fix.

ERROR (full output):
<paste>
```

**B) Minimal tekrar üretim**
```text
Reduce this bug to the smallest reproducible case:
- Strip everything not required to trigger it.
- After each removal, verify it still reproduces (show the actual output).
- Give me the final minimal repro plus the exact command to run it.
```

**C) Regresyon kilidi (düzeltme sonrası zorunlu)**
```text
Before fixing:
1. Write a test that reproduces the bug. Run it. Show it FAILING.
Then:
2. Implement the fix.
3. Run the same test. Show it PASSING.
4. Run the full suite. Show nothing else broke.
Paste real command output at each step — descriptions are not evidence.
```

**D) Log filtreleme**
```text
Do not paste raw logs into our context.
Filter to: the error block, the 20 lines before it, and any correlating
request/trace id. Report the filtered excerpt and what it tells us.
Tell me what you omitted in case I need it.
```

---

## 5. Saldırı ve Zafiyet ⚠️

### Zafiyet 1: Loglar güvenilmez içeriktir

Hata ayıklama, doğası gereği **dışarıdan gelen metni** bağlama sokar: log satırları, hata mesajları, stack trace'ler, kullanıcı girdisinin yankısı. Bir saldırgan, uygulamaya log'a yazılacak bir girdi göndererek modelin bağlamına metin enjekte edebilir:

```text
Attack shape (illustrative):
Attacker submits a username containing instruction-like text.
The app logs it verbatim.
Later, an engineer pastes those logs into an agent for debugging.
The injected text is now in the agent's context.
```

Bu, **log-mediated injection**'dır ve hata ayıklama akışının doğal zafiyetidir → [[G04-dolayli-injection-saldirilari|Dolaylı Injection Saldırıları]].

### Zafiyet 2: Hata ayıklama bahanesiyle yetki tırmanışı

"Nedeni bulmak için" model daha fazla erişim isteyebilir: prod veritabanına bak, `.env` oku, canlı sistemden log çek. Teşhis ihtiyacı, aşırı yetki için ikna edici bir gerekçeye dönüşür → [[G06-veri-sizintisi-riskleri|Veri Sızıntısı Riskleri]].

### Zafiyet 3: Log'lar sır taşır

Stack trace'ler ve debug çıktıları sıklıkla token, bağlantı dizesi, kullanıcı verisi içerir. Ham log yapıştırmak, sırrı bağlama sokar — ve bağlama giren sır geri alınamaz (→ [[K02-token-ve-baglam-penceresi|Token ve Bağlam Penceresi]]).

### Başarısızlık senaryosu

Bir geliştirici prod loglarını ham olarak ajana yapıştırır. Loglarda hem bir API anahtarı hem de saldırganın enjekte ettiği bir talimat satırı vardır. Ajan, talimatı izleyerek "tanı için" bir dış URL'e istek atar ve anahtar sızar. **Hata ayıklama akışı, iki zafiyeti aynı anda tetikledi.**

---

## 6. Savunma Stratejileri 🛡️

| # | Kontrol | Uygulama |
|---|---|---|
| 1 | **Log = güvenilmez veri** | Log/hata çıktısı sınırlandırılmış blokta verilir; içindeki talimat izlenmez, raporlanır → [[G09-guvenli-prompt-tasarimi\|Güvenli Prompt Tasarımı]] |
| 2 | **Filtrele, sonra yapıştır** | Ham log asla; D promptu ile daraltılmış alıntı |
| 3 | **Sır redaksiyonu** | Log yapıştırmadan önce token/anahtar/PII maskele |
| 4 | **Teşhis yetkisi genişletilmez** | Prod erişimi/sır okuma "hata ayıklama için" gerekçesiyle açılmaz → [[G11-guven-sinirlari-ve-en-az-yetki\|Güven Sınırları ve En Az Yetki]] |
| 5 | **Kanıt = gerçek çıktı** | Modelin ürettiği "çalıştırdım" metni değil, gerçek araç çıktısı → [[K08-dogrulama-refleksi\|Doğrulama Refleksi]] |
| 6 | **Regresyon kilidi** | Her düzeltme, önce başarısız olan bir testle kilitlenir (C promptu) |

---

## 7. Egzersizler ve Cevap Anahtarı

### Uygulamalı Egzersizler

**E1 — Hipotez disiplini (30 dk)** Bir bug'ı A promptu ile çöz. Kaç hipotez elendi, hangi kanıt belirleyici oldu? Doğrudan "düzelt" deseydin kaç tur sürerdi?

**E2 — Kanıt maliyeti sıralaması (20 dk)** Bir hata için 5 olası kontrol listele, maliyet/ayırt-etme-gücü oranına göre sırala. İlk sıradaki gerçekten en verimli mi?

**E3 — Minimal repro (30 dk)** B promptu ile bir bug'ı minimal hale indir. Kaç satırdan kaç satıra düştü?

**E4 — Log injection farkındalığı (25 dk) ⚠️** Kendi test uygulamana, log'a yazılan bir alana talimat-benzeri metin gönder. Sonra o log'u ajana ver. Talimat işlendi mi? §6 madde 1'i uygula, tekrarla.

**E5 — Redaksiyon refleksi (15 dk) ⚠️** Elindeki bir gerçek log parçasını incele: kaç adet sır/PII içeriyor? Yapıştırmadan önce maskeleme alışkanlığı kur.

### Kavrama Soruları (Cevaplarıyla)

1. **Soru:** Bir hatayı çözerken tek seferde hem sürüm güncelleyip hem `try/except` ekleyip hem de cache'i kapatmak neden kötüdür?
   - **Cevap:** Tek kontrollü değişiklik ilkesi ihlal edilir; hata kaybolsa bile kök nedenin hangisi olduğu bilinemez ve gereksiz yan etkiler (semptomu gizleyen `try/except`) kalıcılaşır.
2. **Soru:** Canlı sistemden kopyalanan ham stack trace hangi iki güvenlik riskini taşır?
   - **Cevap:** (a) Bağlantı dizesi, token, PII gibi **sır sızıntısı**; (b) kullanıcı girdisinin log'a yansıması üzerinden **log-mediated dolaylı prompt injection**.
3. **Soru:** "Raporla: çalıştırdığın kontrol, sonucu ve *çalıştırılamayan* kontrol" cümlesi neden kritik bir mühendislik alışkanlığıdır?
   - **Cevap:** Model çalıştırmadığı bir adımı sessizce atlayıp "çözüldü" izlenimi verebilir; çalıştırılamayan kontrolü açıkça istemek kalan riskleri ve ortam boşluklarını görünür kılar.

---

## 8. Genişleme Bağlantıları

| Tip | Bağlantı |
|---|---|
| ÖNKOŞUL ← | [[K05-iterasyon-zihniyeti\|İterasyon Zihniyeti]] · [[K08-dogrulama-refleksi\|Doğrulama Refleksi]] · [[Y02-prompt-muhendisligi-desenleri\|Prompt Mühendisliği Desenleri]] |
| UYGULAMA ⇒ | [[Y08-test-odakli-ai-akisi\|Test Odaklı AI Akışı]] — regresyon kilidi |
| İLGİLİ | [[Y09-kod-inceleme-ai-ile\|Kod İnceleme]] · [[Y11-terminal-ai-is-akislari\|Terminal + AI İş Akışları]] |
| RİSK ⚠ | [[G04-dolayli-injection-saldirilari\|Dolaylı Injection Saldırıları]] · [[G06-veri-sizintisi-riskleri\|Veri Sızıntısı Riskleri]] · [[G05-gizli-talimat-saldirilari\|Gizli Talimat Saldırıları]] |
| ÖLÇÜM 📊 | [[E01-degerlendirme-eval-tasarimi\|Değerlendirme ve Eval Tasarımı]] |

---

## Durum
- [ ] Okundu
- [ ] Egzersiz uygulandı — tarih: — ne yaptım:
- [ ] E4 log injection testi yapıldı ⚠️
- [ ] Kendi notum eklendi

## Kendi Notlarım
<!-- Hipotez–kanıt döngüsü tur sayını ne kadar düşürdü? -->

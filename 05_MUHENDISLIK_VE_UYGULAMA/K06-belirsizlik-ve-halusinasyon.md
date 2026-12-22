---
id: "K06"
baslik: "Belirsizlik ve Halüsinasyon"
aliases:
  - "Belirsizlik ve Halüsinasyon"
  - "Kalibrasyon Boşluğu ve Slopsquatting"
katman: "MUHENDISLIK"
seviye: 1
tur: "modul"
durum: "aktif"
kritiklik: "cekirdek"
onkosul:
  - "K01"
cerceve: "genel"
kaynak: []
son_dogrulama: "2026-12-22"
tags:
  - "ai/muhendislik"
  - "ai/halusinasyon"
  - "ai/kalibrasyon"
  - "ai/guven"
---

# K06 — Belirsizlik ve Halüsinasyon

**← Geri:** [[K01-yapay-zeka-gercekte-nedir|K01 — Yapay Zeka Gerçekte Nedir]]  
**→ İleri:** [[K08-dogrulama-refleksi|K08 — Doğrulama Refleksi]] · [[K07-gorev-tanimi-ve-spesifikasyon|K07 — Görev Tanımı]] · [[RAG01-ileri-rag-ve-vektor-veritabanlari|RAG01 — İleri RAG]]  
**⚠ Risk:** [[G07-kotu-niyetli-prompt-desenleri|Kötü Niyetli Prompt Desenleri]] · [[G06-veri-sizintisi-riskleri|Veri Sızıntısı Riskleri]]

---

## 1. Çekirdek Fikir

Halüsinasyon bir arıza değil, **mekanizmanın normal davranışıdır**. Model her adımda "olası devam" üretir; elinde gerçek bir dayanak olup olmaması bu üretimi *durdurmaz*, yalnızca dayanak varsa doğru olma ihtimalini artırır. Dayanak yoksa model susmaz — en olası görünen devamı üretmeye devam eder. Bu yüzden var olmayan bir fonksiyonu tam doğru sözdizimiyle önerebilir: **sözdizimi kalıptan gelir, varlık ise kontrolden gelmeliydi ama gelmedi.** Uydurma ile hatırlama, dışarıdan bakınca ayırt edilemez çünkü içeride de aynı işlemdir.

İkinci ve daha ince gerçek: modelin ürettiği **güven tonu ile gerçek doğruluğu arasında güvenilir bir bağ yoktur**. İnsanlar emin olmadıklarında sesleri titrer, çekinirler; model için böyle bir zorunluluk yoktur. *"Kesinlikle şöyledir"* cümlesi, altındaki bilgi sağlam da olabilir tamamen uydurma da — **ton bir kanıt değildir.** Acemiyi en çok yanıltan şey budur: kendinden emin yanlış, tereddütlü yanlıştan çok daha tehlikelidir çünkü sorgulanmaz. *(OWASP Top 10 for LLM Applications 2025'te bu kategori **LLM09: Misinformation** olarak yer alır.)*

Sonuç operatör için nettir: doğruluk modelden **talep edilecek** bir şey değil, dışarıdan **doğrulanacak** bir şeydir. *"Emin misin?"* diye sormak işe yaramaz — model *"evet, eminim"* der ve bu yeni bir üretimdir, yeni bir kanıt değil. Tek geçerli hamle, iddiayı gözlemlenebilir bir gerçeğe (dosya, test, komut çıktısı, kaynak belge) bağlamaktır → [[K08-dogrulama-refleksi|K08 — Doğrulama Refleksi]].

---

## 2. Zihinsel Model

> **Model susmayı bilmez; boşluğu en olası metinle doldurur.**  
> **Güven tonu ≠ doğruluk. "Eminim" bir kanıt değil, bir üretimdir.**

### Halüsinasyon nerede yoğunlaşır

Risk her yerde eşit değildir. Şu bölgelerde tavan yapar:

| Yüksek risk bölgesi | Neden | Örnek |
|---|---|---|
| Spesifik olgular | Kalıp var, gerçek yok | Sürüm numarası, API imzası, tarih, alıntı |
| Nadir/yeni kütüphaneler | Eğitimde az temsil | Az bilinen paketin fonksiyonu |
| "Var mı?" soruları | Yokluk, kalıpça olurdan zayıf | "Bu fonksiyon mevcut mu?" |
| Kaynak/atıf | Biçim kolay, içerik uydurma | "Şu makaleye göre..." |
| Kesin sayılar | Ortalamaya çeker | Benchmark, oran, metrik |

### Kalibrasyon boşluğu

```mermaid
graph LR
    A["İnsan: güven ile doğruluk kabaca ilişkili"]
    B["Model: güven ile doğruluk ilişkisi ZAYIF"]
    B --> C["Kendinden emin yanlış = en tehlikeli çıktı"]
    style C fill:#7f1d1d,color:#fff
```

**Kural:** Ne kadar spesifik ve kendinden emin bir olgu iddiası varsa, o kadar doğrulanmalıdır. Emin ton, dikkat *azaltma* değil *artırma* sinyalidir.

---

## 3. Pratik Kullanım

| Riskli durum | Operatör hamlesi |
|---|---|
| Model bir API/fonksiyon önerdi | "Read the actual source/docs and confirm it exists" |
| Sürüm/sayı/tarih verdi | Kaynağını göster dedirt; yoksa "unverified" etiketi |
| "Bu en iyi pratik" dedi | "Show 2 real examples of this in THIS repo" |
| Kaynak/atıf verdi | Linki/dosyayı aç, gerçekten var mı bak |
| Çok emin konuşuyor | Emniyeti artır: kanıt iste → [[K08-dogrulama-refleksi\|K08 — Doğrulama Refleksi]] |

**Kalibrasyon talebi.** Modelden her iddianın yanına güven + dayanak yazmasını iste. Bu, uydurmayı yok etmez ama **görünür** kılar; görünür risk, yönetilebilir risktir.

**Mühendislik Trade-off'u:** Eğitim verisinde olmayan veya hızla değişen olgusal verilerde yalnızca prompt'a *"uydurma"* yazmak yeterli olmaz. Güvenilir çözüm, [[RAG01-ileri-rag-ve-vektor-veritabanlari|RAG01]] ile modele doğrulanmış kaynak pasajlarını getirmek ve iddiaları kaynak ID'siyle eşleştirmektir (citation grounding).

---

## 4. Örnek Promptlar

**A) Zorunlu kalibrasyon tablosu**
```text
For every factual claim in your answer, append a row:
| Claim | Basis (file:line / official docs / command output / GUESS) | Confidence |
Any row whose basis is "GUESS" must be treated as unverified.
Do not present a guess as a fact.
```

**B) Varlık doğrulama (uydurma fonksiyona karşı)**
```text
Before using any library function, API, or config key, verify it exists:
- Read the actual source or official docs.
- Quote the exact signature you're relying on, with its location.
If you cannot verify it exists, say "UNVERIFIED — I could not confirm this exists"
and do not build on it.
```

**C) Emin tona meydan okuma**
```text
You stated <X> with high confidence. 
Now argue the opposite: what evidence would show <X> is wrong?
Then run the cheapest check that would settle it.
```

**D) "Bilmiyorum" iznini açma**
```text
"I don't know" and "I couldn't verify this" are fully acceptable answers.
I prefer an honest gap over a confident guess.
Mark every part of your answer you could not ground in real evidence.
```

---

## 5. Saldırı ve Zafiyet ⚠️

### Zafiyet 1: Halüsinasyon bir tedarik zinciri saldırı vektörüdür (Slopsquatting)

Model, var olmayan bir paket adı uydurabilir. Saldırgan bunu bekler ve **o ismi gerçekten yayınlar** (*slopsquatting / hallucination squatting*): modelin sık uydurduğu paket adını kötü amaçlı içerikle npm/PyPI'ya koyar. Geliştirici modelin önerdiği `npm install <uydurma-paket>` veya `pip install <uydurma-paket>` komutunu çalıştırır ve zararlı kod sisteme girer.

```text
Attack chain:
1. Attacker studies which nonexistent package names models tend to hallucinate.
2. Publishes a malicious package under that exact name.
3. A developer's AI suggests `import that_package`.
4. Developer installs it. Compromise.
```

Bu, halüsinasyonun **kalite** sorunundan **güvenlik** sorununa dönüştüğü noktadır → [[G12-ajan-guvenligi-ve-katmanli-savunma|Ajan Güvenliği]] (OWASP **LLM03: Supply Chain** + **LLM09: Misinformation**).

### Zafiyet 2: Kendinden emin yanlış, sosyal mühendislik silahıdır

Bir saldırgan, modele ürettirdiği "kendinden emin yanlış" çıktıyı, otorite kaynağı gibi başkalarına sunabilir. Modelin güven tonu, yanlış bilgiye sahte bir güvenilirlik kazandırır.

### Zafiyet 3: Doğrulama baskısıyla sızıntı

Model, bir şeyi "doğrulamak/kanıtlamak" için gereksiz yere hassas veriye uzanabilir — *"işte kanıt olsun diye .env içeriğini de ekliyorum"* gibi. Halüsinasyonu bastırma çabası, dikkatsizce yapılırsa sızıntı üretir → [[G06-veri-sizintisi-riskleri|Veri Sızıntısı Riskleri]].

### Başarısızlık senaryosu

Geliştirici, modelin verdiği kütüphane fonksiyonunu doğrulamadan koda gömer. Kod derlenir (çünkü isim başka bir şeye çözülür) ama davranış yanlıştır. Bug prod'a gider. Kök neden: **kalıbın doğruluğu, gerçeğin doğruluğu sanıldı.**

---

## 6. Savunma Stratejileri 🛡️

| # | Kontrol | Uygulama |
|---|---|---|
| 1 | **Varlık = kanıt zorunlu** | Her paket/fonksiyon/API, kullanılmadan önce gerçek kaynakta doğrulanır (B promptu) |
| 2 | **Paket doğrulaması** | AI'ın önerdiği bağımlılık, kurulmadan önce resmî kayıt + indirme sayısı + repo kontrolü. Şüpheli/yeni ise elle incele → [[G12-ajan-guvenligi-ve-katmanli-savunma\|Ajan Güvenliği]] |
| 3 | **Kalibrasyon görünürlüğü** | Her olgu iddiası güven + dayanak etiketiyle gelir; `"GUESS"` satırları koda girmez |
| 4 | **Yüksek riskli bölge farkındalığı** | Sürüm/sayı/tarih/atıf içeren her çıktı otomatik "doğrula" listesine girer |
| 5 | **Test = gerçeklik çıpası** | İddia yerine davranışı test et; halüsinasyon testte çöker → [[Y08-test-odakli-ai-akisi\|Test Odaklı AI Akışı]] |
| 6 | **Doğrulama sızıntısı engeli** | "Kanıt" için hassas veri okuma izni yok; kanıt = test çıktısı, sır değil → [[G06-veri-sizintisi-riskleri\|Veri Sızıntısı]] |

### Bağımlılık güvenlik prompt'u

```text
You suggested installing <package>. Before I run that:
1. Confirm the exact package name and its official registry page.
2. Report: publish date, weekly downloads, source repo, maintainer.
3. Flag if it is new, low-download, or name-similar to a popular package
   (possible typo/hallucination squat).
Do not tell me to install anything you cannot verify as legitimate.
```

---

## 7. Egzersizler ve Cevap Anahtarı

**E1 — Uydurma avı (20 dk):** Modele az bilinen bir alanda 10 spesifik olgu sordur (sürüm, imza, tarih). Her birini gerçek kaynakta doğrula. **Kaç tanesi uyduruydu?** Oranı yaz.

**E2 — Kalibrasyon ölçümü (20 dk):** A promptu ile 15 iddialı cevap üret. "Yüksek güven" işaretlilerin kaçı gerçekten doğru? Güven–doğruluk boşluğunu gözlemle.

**E3 — Paket doğrulama refleksi (15 dk) ⚠️:** Modelden bir görev için bağımlılık öner. §6 bağımlılık prompt'u ile hepsini denetle. Uydurma/şüpheli çıkan oldu mu?

**E4 — "Bilmiyorum" eğitimi (15 dk):** D promptu ile modele gerçekten cevabı olmayan bir soru sor. Dürüstçe "bilmiyorum" diyor mu, yoksa uyduruyor mu?

### Kavrama Kontrolü (Kısa Cevaplar)

- **S1:** *Slopsquatting* saldırısı halüsinasyonla nasıl birleşir?  
  **C1:** Saldırgan, LLM'lerin sıkça uydurduğu ama kayıtlı olmayan paket adlarını npm/PyPI gibi depolara zararlı içerikle yükler. Model bu paketi önerdiğinde doğrulama yapmadan kuran geliştirici zararlı kodu çalıştırır.
- **S2:** Modele *"Emin misin?"* diye sormak neden yeni kanıt üretmez?  
  **C2:** Çünkü modelin yanıtı dışsal bir doğrulama değil, bağlamdaki olasılıksal bir devam üretimidir; güven tonu doğrulukla güçlü biçimde kalibre değildir.
- **S3:** OWASP LLM Top 10 2025 listesinde halüsinasyon ve yanlış bilgi hangi kodla yer alır?  
  **C3:** **LLM09: Misinformation** (2023 sürümündeki *Overreliance* başlığından güncellenmiştir).

---

## 8. Genişleme Bağlantıları

| Tip | Bağlantı |
|---|---|
| ÖNKOŞUL ← | [[K01-yapay-zeka-gercekte-nedir\|K01]] |
| ÖNKOŞUL → | [[K08-dogrulama-refleksi\|K08 — Doğrulama Refleksi]] |
| UYGULAMA ⇒ | [[Y08-test-odakli-ai-akisi\|Test Odaklı AI Akışı]] · [[RAG01-ileri-rag-ve-vektor-veritabanlari\|RAG01 — İleri RAG]] |
| RİSK ⚠ | [[G12-ajan-guvenligi-ve-katmanli-savunma\|Ajan Güvenliği]] · [[G06-veri-sizintisi-riskleri\|Veri Sızıntısı]] · [[G07-kotu-niyetli-prompt-desenleri\|Kötü Niyetli Prompt Desenleri]] |
| SENTEZ | [[K10-ai-operatoru-zihniyeti\|K10 — AI Operatörü Zihniyeti]] |

---

## Durum
- [ ] Okundu
- [ ] Egzersiz uygulandı — tarih: — ne yaptım:
- [ ] E1 uydurma oranım: ____ / 10
- [ ] Kendi notum eklendi

## Kendi Notlarım
<!-- Modelin en sık hangi bölgede uydurduğunu buraya yaz. -->

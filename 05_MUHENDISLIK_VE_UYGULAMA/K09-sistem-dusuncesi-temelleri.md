---
id: "K09"
baslik: "Sistem Düşüncesi Temelleri"
aliases:
  - "Sistem Düşüncesi Temelleri"
  - "Geri Besleme Döngüleri ve Kaldıraç Noktaları"
katman: "MUHENDISLIK"
seviye: 3
tur: "modul"
durum: "aktif"
kritiklik: "standart"
onkosul:
  - "K04"
cerceve: "genel"
kaynak: []
son_dogrulama: "2026-12-22"
tags:
  - "ai/muhendislik"
  - "ai/sistem-dusuncesi"
  - "ai/dongu"
  - "ai/kaldirac"
---

# K09 — Sistem Düşüncesi Temelleri

**← Geri:** [[K04-prompt-vs-sistem-dusuncesi|K04 — Prompt vs Sistem Düşüncesi]]  
**→ İleri:** [[K10-ai-operatoru-zihniyeti|K10 — AI Operatörü Zihniyeti]] · [[Y15-gorev-ayristirma-ve-ajan-dusuncesi|Görev Ayrıştırma ve Ajan Düşüncesi]] · [[E05-kendini-gelistiren-donguler|Kendini Geliştiren Döngüler]]  
**⚠ Risk:** [[G12-ajan-guvenligi-ve-katmanli-savunma|Ajan Güvenliği ve Katmanlı Savunma]]

---

## 1. Çekirdek Fikir

Sistem düşüncesi, dünyayı ayrık olaylar dizisi olarak değil, birbirini besleyen **döngüler ağı** olarak görmektir. Acemi *"hata oldu → düzelttim"* diye tekil bir olay görür; sistem düşünürü *"bu hatayı üreten yapı hangisiydi ve o yapı düzeltilmediği sürece hata tekrar üretilecek"* diye sorar. Fark, dikkatin nesnesindedir: biri **olaylara**, diğeri olayları üreten **yapıya** bakar. Yapı değişmeden olayı düzeltmek, musluğu kapatmadan yeri paspaslamaktır.

Üç kavram bu bakışın çekirdeğidir:
- **Geri besleme döngüsü (feedback loop):** Bir çıktının, kendi girdisini etkileyerek dengeleyici (kendini düzelten) ya da güçlendirici (kendini büyüten) bir çevrim oluşturması.
- **Gecikme (delay):** Sebep ile sonuç arasındaki zaman farkı — gecikmeler, sistemleri anlamayı zorlaştıran ve aşırı tepkiye yol açan asıl faktördür.
- **Kaldıraç noktası (leverage point):** Sistemde küçük bir müdahalenin orantısız büyük etki yarattığı yer; genellikle apaçık olmayan, yapının derininde bir kural veya bilgi akışıdır.

AI operatörlüğü için bunun önemi doğrudandır: bir ajan sistemi tam olarak böyle bir yapıdır — geri besleme döngüleri (`model -> araç -> gözlem -> model`), gecikmeler (bir hatanın çok sonra yüzeye çıkması) ve kaldıraç noktaları (tek bir talimat satırının tüm davranışı değiştirmesi) ile dolu. Ajanını olaylar üzerinden (*"şu çıktı yanlıştı"*) değil, yapı üzerinden (*"hangi döngü bu sınıf hatayı üretiyor"*) yönetmediğin sürece, aynı hatayı sonsuza dek düzeltirsin → [[E05-kendini-gelistiren-donguler|Kendini Geliştiren Döngüler]].

---

## 2. Zihinsel Model

> **Olayları değil, olayları üreten yapıyı düzelt.**  
> **Her tekrar eden sorun, düzeltilmemiş bir döngünün belirtisidir.**

### İki döngü tipi

```mermaid
graph TD
    subgraph Dengeleyici["Dengeleyici Döngü - hedefe çeker"]
        B1["Sapma"] --> B2["Düzeltme"] --> B3["Hedefe yaklaşma"] --> B1
    end
    subgraph Guclendirici["Güçlendirici Döngü - patlar ya da çöker"]
        R1["Artış"] --> R2["Daha fazla artış"] --> R1
    end
```

- **Dengeleyici döngü** istikrar üretir: `test -> hata bulunur -> düzeltilir -> kalite hedefe yaklaşır`. Operatörlükte savunma mekanizmaların bunlardır.
- **Güçlendirici döngü** bileşik büyüme (ya da çöküş) üretir: her kalıcı varlık → daha hızlı iş → daha çok varlık. [[K04-prompt-vs-sistem-dusuncesi|K04]]'teki bileşik getiri budur. Ama tersi de doğru: her atlanmış güvenlik kuralı → daha çok borç → daha kırılgan sistem.

### Kaldıraç merdiveni (etki sırasına göre)

Aynı efor, farklı yerlere uygulandığında farklı sonuç verir. Aşağı indikçe efor artar, etki azalır:

| Kaldıraç | Örnek (AI operatörlüğü) | Etki |
|---|---|---|
| **Paradigma** | "Model itaat eden bir varlık değil, sınırlanması gereken bir motor" | En yüksek |
| **Kurallar/yapı** | Güven modeli, yetki seviyeleri, kabul kriteri disiplini | Yüksek |
| **Bilgi akışı** | Hangi bağlam nereye, hangi kanıt görünür | Orta |
| **Parametre** | Tek bir prompt kelimesini değiştirmek | Düşük |

Acemi hep en altta çalışır (prompt'u kelime kelime kurcalar). Operatör yukarı çıkar (yapıyı değiştirir) → [[K10-ai-operatoru-zihniyeti|K10 — AI Operatörü Zihniyeti]].

### Gecikme tuzağı

AI sistemlerinde en tehlikeli gecikme: bir güvenlik açığı veya kötü kararın **çok sonra** yüzeye çıkması. Hook bugün eklenir, üç ay sonra zarar verir. Sebep-sonuç arası uzadıkça, yanlış nedene bakma riski artar.

---

## 3. Pratik Kullanım

### "Olay mı, yapı mı?" refleksi

Bir sorun tekrar ettiğinde sor:

```text
1. Bu tekil bir olay mı, yoksa bir örüntü mü?
2. Örüntüyse, hangi yapı (döngü/kural/akış) onu üretiyor?
3. O yapıyı değiştirmenin kaldıraç noktası nerede?
4. Değiştirirsem hangi gecikmeyle sonucu göreceğim?
```

### Sistem haritalama

Karmaşık bir ajan akışını tasarlarken, önce **döngüleri çiz**: nerede geri besleme var, nerede güçlendirici döngü kontrolsüz büyüyebilir (örn. bir ajanın kendi çıktısını tekrar tekrar işlemesi), nerede gecikme var. Bu harita, hata modlarını daha kod yazılmadan görünür kılar → [[Y15-gorev-ayristirma-ve-ajan-dusuncesi|Görev Ayrıştırma ve Ajan Düşüncesi]].

---

## 4. Örnek Promptlar

**A) Yapı analizi**
```text
This problem has recurred <N> times: <description>.
Don't fix this instance. Instead:
1. Identify the underlying structure (loop / rule / information flow) producing it.
2. Find the leverage point where a small change prevents the whole class.
3. Propose that structural change, and state the delay before we'd see its effect.
```

**B) Döngü haritalama (ajan tasarımı)**
```text
I'm designing an agent flow: <description>.
Map its feedback loops:
- Where are balancing loops (self-correcting)?
- Where are reinforcing loops (could run away or collapse)?
- Where are delays between an action and its observable consequence?
Flag any reinforcing loop that lacks a stopping condition as ⚠ RUNAWAY RISK.
```

**C) Kaldıraç bulma**
```text
List 5 possible interventions for <problem>, then rank them on a leverage scale
from "parameter tweak" (low) to "rule/structure change" (high) to "paradigm" (highest).
Recommend the highest-leverage one I can realistically implement.
```

---

## 5. Saldırı ve Zafiyet ⚠️

### Zafiyet 1: Kontrolsüz güçlendirici döngü (runaway loop)

Bir ajan, kendi çıktısını tekrar girdi olarak işlerse (kendi ürettiği metni okuyup ona göre davranırsa), güçlendirici bir döngü oluşur. Durma koşulu yoksa: kaynak tükenene kadar döner, hata her turda büyür, ya da injection her turda yayılır → [[G12-ajan-guvenligi-ve-katmanli-savunma|Ajan Güvenliği]] (OWASP **LLM10: Unbounded Consumption**).

```text
Runaway shape:
Agent output → written to a file → agent reads that file next turn →
treats its own (possibly injected) content as new instruction → amplifies.
No stopping condition = unbounded escalation.
```

### Zafiyet 2: Gecikmeli açık

Yapısal bir güvenlik zayıflığı (örn. gevşek yetki) uzun süre zararsız görünür — gecikme, yanlış güvenlik hissi üretir. *"Aylardır sorun çıkmadı"* bir kanıt değil, henüz tetiklenmemiş bir gecikmedir.

### Zafiyet 3: Yanlış kaldıraç

Operatör, yapısal bir sorunu parametre seviyesinde çözmeye çalışırsa (güven modeli eksikken prompt'u kelime kelime düzeltmek) efor harcar, sorun tekrar eder. Bu, saldırgana **sürekli açık bir yüzey** bırakır.

### Başarısızlık senaryosu

Ekip her injection olayını tek tek yamalar (olay düzeyi). Yapı — talimat/veri ayrımının olmaması — hiç ele alınmaz. Yamalar birikir, karmaşıklaşır, yeni açıklar doğar. **Olay avı, yapı körlüğüdür.**

---

## 6. Savunma Stratejileri 🛡️

| # | Kontrol | Uygulama |
|---|---|---|
| 1 | **Her döngüye durma koşulu** | Kendini besleyen her ajan akışında maksimum tur / bütçe / koşul → [[Y15-gorev-ayristirma-ve-ajan-dusuncesi\|Görev Ayrıştırma]] |
| 2 | **Yapısal savunma > olay yaması** | Injection'ı tek tek yamamak yerine güven modeli (yapı) kur → [[K03-baglam-muhendisligi\|K03 §6]] |
| 3 | **Gecikmeye karşı proaktif tarama** | "Sorun çıkmadı" güvence sayılmaz; yetki ve açıkları periyodik denetle |
| 4 | **Kaldıraç bilinci** | Sorunu çözmeden önce "bu hangi seviyede — parametre mi, yapı mı, paradigma mı" sor |
| 5 | **Güçlendirici döngü izleme** | Bileşik büyüyen her şeyi (varlık, ama aynı zamanda borç/maliyet) ölç → [[E02-geri-besleme-sistemleri\|Geri Besleme Sistemleri]] |

---

## 7. Egzersizler ve Cevap Anahtarı

**E1 — Olay/yapı ayrımı (20 dk):** Son ayda tekrar eden 3 sorununu al. Her biri için altındaki yapıyı ve kaldıraç noktasını yaz.

**E2 — Döngü haritası (30 dk):** Kullandığın bir ajan/otomasyon akışını al, geri besleme döngülerini çiz. Durma koşulu olmayan güçlendirici döngü var mı?

**E3 — Kaldıraç sıralaması (15 dk):** Güncel bir problemi C promptu ile 5 müdahaleye ayır, kaldıraç seviyelerine göre sırala. En yüksek kaldıracı uygula.

**E4 — Runaway tatbikatı (25 dk) ⚠️:** Kendi test ortamında, çıktısını tekrar okuyan basit bir döngü kur (`max_steps=5` gibi güvenli durma koşuluyla önce gözlemle, sonra bütçe ve token sınırları ekle). Farkı kaydet.

### Kavrama Kontrolü (Kısa Cevaplar)

- **S1:** Dengeleyici ve güçlendirici döngü arasındaki fark nedir? Her birine birer AI mühendisliği örneği ver.  
  **C1:** *Dengeleyici* döngü sapmayı azaltıp istikrara çeker (örn. otomatik test → hata düzeltme → yeşil build). *Güçlendirici* döngü artışı veya çöküşü büyütür (örn. her işten kalıcı eval/skill üretimi ya da durma koşulu olmayan self-feeding ajan döngüsü).
- **S2:** Bir prompt'u kelime kelime değiştirmek kaldıraç merdiveninde nerededir ve neden sık sık yetersiz kalır?  
  **C2:** En alt basamak olan **parametre** seviyesindedir. Yapısal sorunlar (eksik güven modeli, aşırı yetki, olmayan kabul kriteri) parametre ayarıyla kalıcı olarak çözülemez.
- **S3:** *"Aylardır hiçbir injection saldırısı yaşanmadı"* cümlesi neden güvenlik kanıtı değildir?  
  **C3:** Sistem düşüncesindeki **gecikme** etkisi nedeniyle yapısal açıklar tetiklenene kadar zararsız görünür; sessizlik güvenlik değil, ölçülmemiş risktir.

---

## 8. Genişleme Bağlantıları

| Tip | Bağlantı |
|---|---|
| ÖNKOŞUL ← | [[K04-prompt-vs-sistem-dusuncesi\|K04]] |
| UYGULAMA ⇒ | [[Y15-gorev-ayristirma-ve-ajan-dusuncesi\|Görev Ayrıştırma]] · [[Y16-coklu-ajan-ve-orkestrasyon\|Çoklu Ajan ve Orkestrasyon]] |
| RİSK ⚠ | [[G12-ajan-guvenligi-ve-katmanli-savunma\|Ajan Güvenliği]] — runaway ve yayılma |
| GERİ BESLEME ↺ | [[E02-geri-besleme-sistemleri\|Geri Besleme Sistemleri]] · [[E05-kendini-gelistiren-donguler\|Kendini Geliştiren Döngüler]] |
| SENTEZ | [[K10-ai-operatoru-zihniyeti\|K10 — AI Operatörü Zihniyeti]] |

---

## Durum
- [ ] Okundu
- [ ] Egzersiz uygulandı — tarih: — ne yaptım:
- [ ] Kendi notum eklendi

## Kendi Notlarım
<!-- Sadece olay düzeyinde yamadığın, yapısı hâlâ duran bir sorun yaz. -->

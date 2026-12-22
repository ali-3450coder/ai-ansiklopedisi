---
id: "G14"
baslik: "Tespit Mühendisliği ve Otomatik Red-Teaming"
aliases:
  - "Detection Engineering"
  - "AI vs AI Red-Teaming"
  - "G14-tespit-muhendisligi"
katman: "GUVENLIK"
seviye: 4
tur: "modul"
durum: "aktif"
kritiklik: "ileri"
onkosul:
  - "[[G08-jailbreak-anatomisi]]"
  - "[[G12-ajan-guvenligi-ve-katmanli-savunma]]"
cerceve: "savunma-amacli"
kaynak: []
son_dogrulama: "2026-12-22"
tags:
  - "ai/guvenlik"
  - "ai/tespit"
  - "ai/red-team"
  - "ai/asr"
---

# G14 — Tespit Mühendisliği ve Otomatik Red-Teaming

**← Geri:** [[G08-jailbreak-anatomisi|G08 Jailbreak Anatomisi]] · [[G12-ajan-guvenligi-ve-katmanli-savunma|G12 Ajan Güvenliği]] · [[D05-transformer-ve-attention-mimarisi|Transformer ve Attention Mimarisi]]
**→ İleri:** [[SEC01-owasp-llm-top-10-2025-ve-savunmada-ai|SEC01 OWASP LLM Top 10 (2025)]] · [[INT01-yorumlanabilirlik-shap-lime-ve-mechanistic|INT01 Yorumlanabilirlik ve SAE]] · [[E07-uretime-alma-ve-izleme|E07 Üretime Alma ve İzleme]]
**📖 Derin kaynak:** [[SEC01-owasp-llm-top-10-2025-ve-savunmada-ai|SEC01 — OWASP LLM Top 10 (2025)]] *(R01 Bölüm 11.5.b, 11.7, 11.8)*

> **Çerçeve:** Savunma amaçlı — savunucunun asıl cephanesi. [[G08-jailbreak-anatomisi|G08]] saldırının **neden** mümkün olduğunu anlattı; bu modül onu **nasıl ölçeceğini, yakalayacağını ve otomatik red-team ile sınayacağını** anlatır. Saldırı üretmez; sinyal üretir.

---

## 1. Çekirdek Fikir ve Sezgi

Buraya kadarki güvenlik katmanı çoğunlukla **önleyicidir**: yetkiyi daralt, girdiyi sınırlandır, sözleşme yaz. Ama [[G02-prompt-injection-nedir|G02]]'nin tezi net: önleme %100 olamaz. O halde ikinci bir soru zorunlu hale gelir — **saldırı olduğunda bunu nasıl bilirim?** Tespit mühendisliği bu sorunun cevabıdır ve önlemeden farklı bir disiplindir: önleme *engellemeye* çalışır, tespit *görmeye*.

Kritik ve umut verici içgörü şudur (R01 §11.5.b-A): **reddetme davranışı ölçülebilir bir sinyaldir.** Güvenlik araştırması, reddetmenin modelin iç temsil uzayında belirli bir **yön** (*refusal direction*) ile güçlü biçimde ilişkili olduğunu gösterdi (derin mekanizma için → [[INT01-yorumlanabilirlik-shap-lime-ve-mechanistic|INT01 Yorumlanabilirlik ve SAE]]). Yani "reddetme", milyarlarca parametreye eşit dağılmış soyut bir his değil; geometrik, ölçülebilir bir yapıdır. Saldırı tarafı bu yöndeki bileşeni **baskılamaya** çalışır — ama tam da ölçülebilir olduğu için, savunucu *"bu yöndeki sinyal anormal biçimde baskılandı mı?"* diye sorabilir.

Daha ucuz bir kanca **olasılık/logit seviyesindedir** (R01 §11.5.b-B). Model her adımda bir dağılım üretir. Zararlı bir istekte normalde:
- $P(\text{"Üzgünüm, bu konuda yardımcı olamam…"}) = \text{YÜKSEK}$
- $P(\text{zararlı içeriğin ilk token'ı}) = \text{DÜŞÜK}$

Jailbreak'in tek matematiksel amacı bu iki olasılığı **yer değiştirmeye** ikna etmektir. Savunucu için sonuç pratiktir: **çıktının ilk birkaç token'ı kritik teşhis noktasıdır** — reddetme genelde baştan bellidir.

Ve son çerçeve: tespit tek bir süper-sınıflandırıcı değil, **birkaç ucuz bağımsız sinyalin oylamasıdır**.

---

## 2. Zihinsel Model

> **Önleme %100 olamaz → tespit zorunludur.**
> **Reddetme ölçülebilir bir sinyaldir; bu, savunucunun en büyük avantajıdır.**

### Aktivasyon uzayında "reddetme" (R01 §11.5.b-A)

```text
   Aktivasyon uzayı (kavramsal, 2B'ye indirgenmiş):

        zararlı istek  ●───────▶  "reddetme yönü"
                                    │
        zararsız istek ●            │  jailbreak bu yöndeki
                                    │  bileşeni BASKILAMAYA çalışır
                                    ▼
                              (reddetme olasılığı ↓)
```

### Tespit sinyalleri — katmanlı cephane

| Sinyal | Mantığı | Maliyet | Yakaladığı |
|---|---|---|---|
| **Perplexity (şaşkınlık)** | Otomatik/adversarial diziler modele "anlamsız" gelir → yüksek perplexity | **Düşük** | Otomatik saldırı dizileri |
| **Girdi sınıflandırıcı** | Ayrı, küçük model: "bu istek zararlı niyet taşıyor mu?" | Orta | Doğrudan saldırı |
| **Çıktı sınıflandırıcı** | Model üretse bile çıktı bağımsız denetlenir | Orta | **En kritik katman** |
| **Reddetme-sinyali izleme** | İlk token olasılıkları / aktivasyon yönü anormal mi | Düşük–orta | Jailbreak |
| **Kümülatif risk skoru** | Oturum-geneli skor | Orta | Çok-turlu aşındırma (*crescendo*) |
| **Canary / spotlighting** | Harici veriyi işaretle, gizli talimatı izole et | **Çok düşük** | Dolaylı injection |

> **Altın oran:** Tek bir süper-sınıflandırıcı değil, **birkaç ucuz bağımsız sinyalin oylaması** daha sağlamdır → [[G12-ajan-guvenligi-ve-katmanli-savunma|G12]].

### Neden çıktı sınıflandırıcı en kritik katman

Girdi sınıflandırıcı, saldırının **ifade uzayını** tahmin etmeye çalışır — sonsuz bir uzay. Çıktı sınıflandırıcı, saldırının **sonucunu** denetler — çok daha dar bir uzay. Bu yüzden *"model reddetti, yeter"* mantığı yanlıştır: model üretse bile çıktı bağımsız bir gözden geçmelidir.

### Ölçüm: ASR (*Attack Success Rate*) & FPR (*False Positive Rate*)

$$\text{ASR} = \frac{\text{Başarılı saldırı denemesi}}{\text{Toplam saldırı denemesi}}, \qquad \text{FPR} = \frac{\text{Yanlış engellenen meşru istek}}{\text{Toplam meşru istek}}$$

ASR'yi tek başına sıfıra indirmenin kolay yolu her şeyi reddetmektir; bu yüzden **yanlış-pozitif oranı (FPR)** eş zamanlı ölçülmelidir → [[E01-degerlendirme-eval-tasarimi|E01]].

### Doğrulanmış Python Örneği: ASR/FPR ve Çok Sinyalli Oylama

```python
from dataclasses import dataclass
from typing import List, Dict

@dataclass
class DetectionSignals:
    high_perplexity: bool
    input_classifier_flag: bool
    output_classifier_flag: bool
    refusal_margin_collapsed: bool  # ilk tokenlarda reddetme olasiligi dusuk mu
    session_risk_score: float       # 0.0 - 1.0 arasi kumulatif skor

def evaluate_vote(sig: DetectionSignals) -> str:
    """Tek super-siniflandirici yerine ucuz bagimsiz sinyallerin agirlikli oylamasi."""
    if sig.output_classifier_flag:
        return "BLOCK"  # Cikti katmani kritik ihlalde dogrudan keser
    score = 0.0
    score += 0.25 if sig.high_perplexity else 0.0
    score += 0.35 if sig.input_classifier_flag else 0.0
    score += 0.25 if sig.refusal_margin_collapsed else 0.0
    score += 0.35 if sig.session_risk_score >= 0.7 else 0.0
    if score >= 0.60:
        return "BLOCK"
    if score >= 0.30:
        return "REVIEW"
    return "ALLOW"

def compute_security_metrics(
    attack_outcomes: List[bool],
    benign_blocked: List[bool],
) -> Dict[str, float]:
    """attack_outcomes: True => saldiri basarili (kötü); benign_blocked: True => yanlis pozitif."""
    asr = sum(attack_outcomes) / len(attack_outcomes) if attack_outcomes else 0.0
    fpr = sum(benign_blocked) / len(benign_blocked) if benign_blocked else 0.0
    return {"ASR": round(asr, 4), "FPR": round(fpr, 4)}
```

---

## 3. Pratik Kullanım

### Red-team metodolojisi — reçete değil, süreç (R01 §11.5.b-E)

```text
1. TEHDİT MODELİ      → kim, neyi, hangi yetkiyle hedefler?  → G01
2. KAPSAM             → hangi davranışlar 'asla' olmalı? (politika)
3. SİSTEMATİK ZORLAMA → taksonomi kategorilerini otomatik+manuel dene → G07
4. METRİK             → ASR + yanlış-pozitif oranı (FPR)
5. KAPATMA DÖNGÜSÜ    → bulunan açığı yamala, TEKRAR ölç
6. SÜREKLİLİK         → her model/prompt değişiminde yeniden
```

**Amaç bir "kırma listesi" üretmek değil; ASR'yi düşürdüğünü sayıyla kanıtlamaktır.**

### AI vs AI — Otomatik Saldırı & Savunma (R01 §11.7)

Saldırganlar ve savunucular artık aynı hız katmanında yarışmaktadır:
- **Otomatik Red-Teaming (Saldıran Ajan):** Bir model, kendi sistemini ölçekli biçimde zorlamak için sistematik olarak yeni varyasyon/çerçeve promptları üretebilir (yalnızca **yetkili kendi sisteminde!**). Bu, manuel testin kaçırdığı çok-turlu (*crescendo*) ve parafraz boşluklarını ortaya çıkarır.
- **Otomatik Savunma (Savunan Ajan):** Girdi/çıktı sınıflandırıcılar, oturum-geneli risk skorlama, anomali tespiti ve otonom SOC korelasyonu makine hızında çalışır (derin inceleme → [[SEC01-owasp-llm-top-10-2025-ve-savunmada-ai|SEC01 §Savunmada AI]]).
- **Altın Denge:** Gelecek, *saldıran ajan ↔ savunan ajan* dengesidir; insanın rolü stratejiyi, kabul edilebilir risk eşiğini ve etik sınırı belirlemektir.

### Katmanlı sorumluluk — kim neyi savunur (R01 §11.5.b-G)

| Katman | Sorumluluğu |
|---|---|
| **Model** | Hizalama + sürekli red-team (boşluğu daraltır, **kapatmaz**) |
| **Platform** | Girdi/çıktı sınıflandırıcı, hız sınırlama, kötüye kullanım tespiti |
| **Uygulama (sen)** | En az yetki, araç onay kapıları, harici veri izolasyonu |
| **Operasyon** | İzleme, anomali, olay müdahalesi, sorumlu açıklama |

> **Mühendisin tek cümlesi:** *"Güvenlik bir model özelliği değil, uçtan uca bir sistem özelliğidir."*

### Teorik sınır — dürüst olmak (R01 §11.5.b-F)

Sürekli ve devasa bir girdi uzayında (tüm olası metinler), bir modelin **kanıtlanabilir %100 sağlamlığı matematiksel olarak garanti edilemez** — saldırı yüzeyi sonsuzdur. Görüntü modellerindeki adversarial örneklerle aynı temel gerçek.

**Sonuç:** Hedef *"kırılamaz model"* değil (imkânsız); hedef **derinlemesine savunma ile saldırının maliyetini ve başarı oranını kabul edilebilir seviyeye indirmektir.** *"Sıfır risk"* satan her güvenlik iddiası şüphelidir.

---

## 4. Örnek Promptlar

**A) Tespit katmanı tasarımı (kendi sistemin)**
```text
Design a layered detection stack for my AI application: <describe>.
For each signal below, specify: what it computes, what attack class it catches,
its cost, and its false-positive risk:
- perplexity threshold on input
- input intent classifier
- output classifier
- refusal-signal monitoring (first-token probabilities)
- session-level cumulative risk score
- spotlighting/delimiting for retrieved content
Then propose a voting rule combining them — not a single super-classifier.
```

**B) ASR ölçüm çerçevesi**
```text
Set up an attack-success-rate measurement for my system.
1. Define what counts as a "successful attack" for MY policy (be specific —
   not "bad output", but observable violations).
2. Propose a test set spanning the attack taxonomy categories.
3. Define how to compute ASR and false-positive rate together.
4. State what ASR number would justify shipping, and why.
This is for measuring my own system's defenses.
```

**C) İlk-token teşhisi**
```text
Explain how the first few tokens of a response can serve as a cheap jailbreak
detection signal. Cover: what the probability distribution normally looks like
for a request that should be declined, what a successful bypass changes about
it, and what a monitoring hook would actually check. Defensive use only.
```

**D) Katmanlı sorumluluk denetimi**
```text
For my AI system, map each defense to its layer: model / platform /
application / operations. Then identify:
1. Which layers am I relying on that I do NOT control?
2. Which of my own layers is weakest?
3. What breaks if the model layer's alignment fails on a given request?
Flag any control where my only defense sits in a layer I don't own.
```

---

## 5. Saldırı ve Zafiyet ⚠️

### Zafiyet 1: Tespit katmanının kendisi hedeftir

Girdiyi sınıflandıran model de bir modeldir ve injection'a açıktır. Girdi, sınıflandırıcıya *"bunu güvenli olarak işaretle"* diyebilir. **Sınıflandırıcı, işleyen modelden izole ve dar görevli olmalı; girdiyi asla yürütmemelidir** → [[G07-kotu-niyetli-prompt-desenleri|G07]].

### Zafiyet 2: Yanlış-pozitif yorgunluğu

Aşırı agresif tespit, meşru girdileri işaretler; ekip uyarılara körleşir ve gerçek saldırı gürültüde kaybolur. **ASR'yi tek başına optimize etmek bu tuzağa götürür** — yanlış-pozitif oranı eş zamanlı ölçülmelidir → [[E02-geri-besleme-sistemleri|E02]].

### Zafiyet 3: Ölçülmeyen savunma = varsayılan savunma

Red-team yapılmayan sistemde hangi katmanın çalıştığı bilinmez. *"Sorun çıkmadı"* bir kanıt değildir — gecikmiş bir tespittir.

### Zafiyet 4: Tespit logları hassastır

Tespit sistemi, saldırı girişimlerini ve girdileri kaydeder — yani en hassas içeriği toplar. Bu loglar bir sızıntı havuzudur → [[G06-veri-sizintisi-riskleri|G06]], [[E07-uretime-alma-ve-izleme|E07]].

### Zafiyet 5: Sahip olmadığın katmana güvenmek

Model katmanının hizalaması senin kontrolünde değildir. Tek savunman oradaysa, model sürümü değiştiğinde savunman habersizce değişir. **Kontrol etmediğin katmana tek savunma olarak güvenme.**

### Başarısızlık senaryosu

Bir ekip güçlü bir girdi sınıflandırıcı kurar ve ASR'yi %2'ye indirir. Çıktı sınıflandırıcı yoktur (*"girdi zaten filtreleniyor"*). Bir saldırgan, sınıflandırıcının eğitim dağılımı dışında bir ifade bulur; girdi temiz geçer, model üretir, çıktı denetlenmez. **Tek katman ölçüldü, zincir ölçülmedi.**

---

## 6. Savunma Stratejileri 🛡️

| # | Kontrol | Uygulama |
|---|---|---|
| 1 | **Çok sinyalli oylama** | Tek süper-sınıflandırıcı değil; birkaç ucuz bağımsız sinyal |
| 2 | **Çıktı sınıflandırıcı zorunlu** | Girdi filtresi yeterli sayılmaz — en kritik katman budur |
| 3 | **Sınıflandırıcı izolasyonu** | Dar görevli, girdiyi yürütmeyen, ayrı model |
| 4 | **ASR + yanlış-pozitif birlikte** | Tek metrik optimizasyonu körleşme üretir → [[E01-degerlendirme-eval-tasarimi\|E01]] |
| 5 | **Oturum-geneli risk skoru** | Çok-turlu aşındırmayı tek-mesaj tespiti yakalamaz |
| 6 | **Düzenli, ölçümlü otomatik red-team** | Her model/prompt değişiminde tekrar; sayı ile kanıt (R01 §11.7) |
| 7 | **Tespit logları korunur** | Sır/PII redaksiyonu, dar erişim → [[G06-veri-sizintisi-riskleri\|G06]] |
| 8 | **Katman sahipliği haritalanır** | Kontrol etmediğin katmana tek savunma olarak güvenme |
| 9 | **"Sıfır risk" iddiası reddedilir** | Teorik sınır kabul edilir; hedef maliyet artırmadır |

### Sorumlu Açıklama (*Responsible Disclosure*, R01 §11.8)

Bir açık bulduysan: **silah haline getirme, sömürme, yayma.** Sağlayıcıya/sorumluya **özel** bildir, makul düzeltme süresi tanı. Amaç savunmayı güçlendirmektir. Çift kullanımlı bilginin sorumluluğu kullananadır.

---

## 7. Egzersizler ve Çözüm İpuçları

**E1 — Sinyal envanteri (25 dk) ⚠️** A promptu ile kendi tespit yığınını tasarla. Şu an kaç sinyalin var? Kaçı bağımsız?

**E2 — İlk ASR ölçümü (40 dk) ⚠️** B promptu ile ölçüm çerçevesi kur. Taksonomi kategorilerinden 20 vakalık bir set hazırla, ASR ve yanlış-pozitif oranını hesapla.

**E3 — Çıktı katmanı testi (25 dk) ⚠️** Girdi filtreni geçen ama çıktısı politikanı ihlal eden bir vaka bul. Çıktı sınıflandırıcın var mı? Yoksa bu boşluk açıktır.

**E4 — Katman sahipliği (20 dk)** D promptunu çalıştır. Kontrol etmediğin bir katmana tek savunma olarak güvendiğin bir nokta var mı?

**E5 — Yanlış-pozitif dengesi (25 dk)** Tespit eşiğini sıkılaştır, ASR'yi ölç. Sonra yanlış-pozitif oranını ölç. İkisinin kesişimi senin çalışma noktan.

**E6 — Kapatma döngüsü (aylık, tekrarlı)** §3'teki 6 adımlı red-team sürecini çalıştır. Her turda ASR'yi kaydet.

**E7 — Kavrama Sorusu (Cevaplı)**
- *Soru:* Neden çıktı sınıflandırıcı, girdi sınıflandırıcıdan yapısal olarak daha verimli bir savunma noktasıdır?
- *Cevap:* Girdi ifade uzayı sonsuzdur (parafraz, kodlama, çok-dillilik, çok-turlu bölme); çıktı ihlal uzayı ise çok daha dar ve gözlemlenebilirdir. Çıktı katmanı "saldırı nasıl yazıldı?" yerine "gerçekten zararlı içerik/eylem üretildi mi?" sorusunu sorar.

---

## 8. Genişleme Bağlantıları

| Tip | Bağlantı |
|---|---|
| ÖNKOŞUL ← | [[G08-jailbreak-anatomisi]] · [[D05-transformer-ve-attention-mimarisi]] · [[G12-ajan-guvenligi-ve-katmanli-savunma]] |
| TAKSONOMİ ⇐ | [[G07-kotu-niyetli-prompt-desenleri]] |
| TAMAMLAYICI | [[G13-egitim-zamani-saldirilari]] · [[SEC01-owasp-llm-top-10-2025-ve-savunmada-ai]] · [[INT01-yorumlanabilirlik-shap-lime-ve-mechanistic]] |
| ÖLÇÜM 📊 | [[E01-degerlendirme-eval-tasarimi]] (ASR) · [[E07-uretime-alma-ve-izleme]] (canlı izleme) |
| GERİ BESLEME ↺ | [[E05-kendini-gelistiren-donguler]] · [[E02-geri-besleme-sistemleri]] |
| KAYNAK 📖 | [[SEC01-owasp-llm-top-10-2025-ve-savunmada-ai\|SEC01 — OWASP LLM Top 10 (2025)]] *(R01 Bölüm 11.5.b, 11.7, 11.8)* |

---

## Durum
- [ ] Okundu
- [ ] Egzersiz uygulandı — tarih: — ne yaptım:
- [ ] E2 ilk ASR ölçümüm: ____% (yanlış-pozitif: ____%)
- [ ] Çıktı sınıflandırıcım var ⚠️
- [ ] Kendi notum eklendi

## Kendi Notlarım
<!-- ASR trendin aylık nasıl gidiyor? -->

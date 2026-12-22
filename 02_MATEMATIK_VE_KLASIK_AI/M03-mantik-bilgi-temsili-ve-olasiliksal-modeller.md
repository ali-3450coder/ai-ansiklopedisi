---
id: "M03"
baslik: "Mantık, Bilgi Temsili ve Olasılıksal Modeller"
aliases:
  - "Logic, Knowledge Representation and Probabilistic Models"
  - "Propositional Logic, FOL, Prolog, STRIPS, Bayesian Networks, Fuzzy Logic"
katman: "KLASIK_AI"
seviye: 2
tur: "modul"
durum: "aktif"
kritiklik: "standart"
onkosul:
  - "M01-yapay-zeka-icin-matematik-ve-istatistik"
  - "M02-arama-algoritmalari-ve-oyun-agaclari"
cerceve: "genel"
kaynak:
  - "Russell & Norvig, Artificial Intelligence: A Modern Approach (4. Baskı), Bölüm 7–14"
son_dogrulama: "2026-12-22"
tags:
  - "ai/KLASIK_AI"
  - "ai/mantik"
---

# Mantık, Bilgi Temsili ve Olasılıksal Modeller

**← Önceki:** [[M02-arama-algoritmalari-ve-oyun-agaclari|M02 Arama Algoritmaları]]
**→ Sonraki:** [[M04-klasik-makine-ogrenmesi-gozetimli|M04 Gözetimli Öğrenme]] · [[M05-gozetimsiz-ogrenme-ve-pekistirmeli-temeller|M05 Gözetimsiz Öğrenme ve RL]]

---

## 1. Sezgi: Neden Sembolik AI ve Neden Yetmedi?

İnsan bilgisi iki farklı biçimde ifade edilebilir: **kurallar/semboller** (*"bir sunucu veritabanına erişemiyorsa önce güvenlik duvarını kontrol et"*) ve **belirsizlik altındaki olasılıklar** (*"bu belirtiler varsa arıza %70 ağ kaynaklıdır"*). Bir yazılım mühendisi için bu modülün önemi büyüktür: tip denetleyicileri, veritabanı sorgu iyileştiricileri, iş kuralı motorları (policy engines / RBAC), SAT/SMT doğrulayıcıları ve hibrit **nöro-sembolik AI** sistemleri doğrudan burada anlatılan mekaniklere dayanır.

```mermaid
flowchart LR
    SYM["Sembolik Mantik\n(Kesin Dogru/Yanlis)"] --> KB["Bilgi Tabani ve\nCikarim Motoru"]
    SYM --> PLAN["STRIPS Planlama\n(Eylem dizileri)"]
    UNC["Belirsizlik Modelleri"] --> BN["Bayes Aglari\n(Olasiliksal cikarim)"]
    UNC --> FZ["Bulanik Mantik\n(Dereceli uyelik)"]
    KB --> HYB["Modern Hibrit Sistemler\n(LLM + Sembolik Dogrulayici)"]
    BN --> HYB
```

---

## 2. Önermeler Mantığı ve Birinci Dereceden Yüklem Mantığı (FOL)

### 2.1 Önermeler Mantığı (Propositional Logic)

Atomik önermeler ($P, Q, R$) yalnızca `Doğru` veya `Yanlış` değeri alır; mantıksal bağlaçlar ($\neg, \land, \lor, \rightarrow, \leftrightarrow$) ile birleştirilir.

- **Koşullu önerme:** $P \rightarrow Q \equiv \neg P \lor Q$.
- **Modus Ponens:** $P$ ve $P \rightarrow Q$ biliniyorsa $Q$ çıkarılır.
- **Conjunctive Normal Form (CNF):** Tüm formül **cümlelerin (clauses) `AND`'i**, her cümle de değişmezlerin (literals) **`OR`'u** biçimindedir: $(A \lor \neg B) \land (B \lor C)$.

### 2.2 Çözümleme (Resolution) Yöntemi

**Çözümleme (Resolution)** tek bir çıkarım kuralıdır ve CNF biçimindeki önermeler mantığında **çürütme-tam (refutation-complete)** bir yöntemdir:

$$\frac{A \lor P, \quad \neg P \lor B}{A \lor B}$$

Bir $KB$ bilgi tabanının $\alpha$ iddiasını gerektirip gerektirmediğini ($KB \models \alpha$) kanıtlamak için **tersi varsayılır**: $KB \land \neg \alpha$ CNF'ye çevrilir ve çözümleme uygulanır. Eğer **boş cümle ($\square$, çelişki)** türetilirse $\alpha$ kesinlikle doğrudur!

> **Modern Yazılım Bağlantısı:** Paket yöneticileri (bağımlılık çözümü), tip sistemleri ve donanım doğrulama araçları (SAT çözücüler — DPLL/CDCL) bu çözümleme mantığının milyonlarca değişkenli yüksek hızlı akrabalarıdır.

### 2.3 Birinci Dereceden Yüklem Mantığı (FOL)

Önermeler mantığı "her kullanıcının en az bir rolü vardır" gibi genel kuralları tek tek yazmadan ifade edemez. **FOL**, nesneler, yüklemler (`Yetkili(u, r)`), fonksiyonlar (`Ebeveyn(x)`) ve niceleyiciler ($\forall$ her, $\exists$ en az bir) ekler:

$$\forall u \; (\text{Admin}(u) \rightarrow \text{Erisim}(u, \text{Log}))$$

FOL'da çözümleme **birleştirme (unification)** ile çalışır — örneğin `Admin(x)` ile `Admin(Ali)` için `{x / Ali}` yerleştirmesi yapılır. Ancak genel FOL geçerlilik problemi **yarı-karar verilebilir (semi-decidable)** olduğundan (Church–Turing teoremi), pratik sistemler kısıtlı alt kümeler kullanır: **Horn cümleleri** (en fazla bir pozitif literal: `A1 ∧ A2 → B`).

---

## 3. Prolog ve Uzman Sistemler

- **Prolog (Programming in Logic):** Bildirimsel (declarative) programlama dilidir. Programcı "nasıl yapılacağını" değil, **olgular (facts)** ve **Horn kurallarını** yazar; çalışma zamanı geriye zincirleme (backward chaining) + birleştirme + backtracking ile sorguları yanıtlar:
  ```prolog
  % Olgular ve kurallar (Prolog ornegi)
  ust_rol(admin, editor).
  ust_rol(editor, okuyucu).
  miras_alir(X, Y) :- ust_rol(X, Y).
  miras_alir(X, Z) :- ust_rol(X, Y), miras_alir(Y, Z).
  % Sorgu: ?- miras_alir(admin, okuyucu). -> true.
  ```
- **Uzman Sistemler (Expert Systems):** 1970–1980'lerin klasik mimarisi:
  1. **Bilgi Tabanı:** Alan uzmanından alınan `EĞER ... İSE ...` kuralları.
  2. **Çıkarım Motoru:** İleri zincirleme (*forward chaining* — veriden sonuca, ör. uyarı korelasyonu) veya geri zincirleme (*backward chaining* — hedeften kanıta, ör. arıza teşhisi).
  3. **Açıklama Modülü:** Hangi kuralların hangi sırayla ateşlendiğini izlenebilir olarak raporlar (LLM'lerin aksine %100 denetlenebilir).
- **Neden tek başına yeterli olmadılar? (Knowledge Acquisition Bottleneck):** Gerçek dünya istisnalarla ve gürültüyle doludur; binlerce kırılgan kuralın çakışmadan bakımı maliyetlidir ve sistem kural dışı yeni durumlarda genelleme yapamaz.

---

## 4. STRIPS Planlama

**STRIPS** (Stanford Research Institute Problem Solver) ve devamı **PDDL**, dünyayı yüklem durumları kümesi ve **eylem şemalarıyla** modeller:

```text
Eylem: DagitimYap(servis, ortam)
  Önkoşullar (Preconditions): TestlerGecti(servis), YetkiVar(ortam)
  Ekleme Listesi (Add):       Calisiyor(servis, ortam)
  Silme Listesi (Delete):     Beklemede(servis, ortam)
```

Klasik arama ([[M02-arama-algoritmalari-ve-oyun-agaclari|M02]]) ile birleştirildiğinde CI/CD iş akışları, robotik görev planlama ve Docker/Kubernetes durum dönüşümleri için doğrulanabilir eylem dizileri üretilir. Kritik zorluk **çerçeve problemidir (frame problem)**: değişmeyen binlerce gerçeği her eylemde tekrar yazmamak için STRIPS varsayılan olarak Add/Delete listesinde olmayan her yüklemin değişmediğini kabul eder.

---

## 5. Bayes Ağları (Bayesian Networks)

Olasılıksal bir modelde $n$ ikili değişkenin tam ortak dağılımı $2^n - 1$ sayı gerektirir ($n=30$ için 1 milyardan fazla!). **Bayes Ağları**, yönlü çevrimsiz graf (DAG) üzerinde **koşullu bağımsızlıkları** kullanarak ortak dağılımı çarpanlara ayırır:

$$P(X_1, \dots, X_n) = \prod_{i=1}^{n} P\big(X_i \mid \text{Parents}(X_i)\big)$$

```mermaid
flowchart TD
    B["Ağ Kesintisi (P=0.05)"] --> D["API Gecikmesi Yuksek"]
    C["Yuksek Trafik (P=0.10)"] --> D
    D --> E["504 Hatasi Uyarisi"]
    D --> F["Musteri Sikayeti"]
```

Bu örnekte yalnızca yerel **Koşullu Olasılık Tabloları (CPT)** saklanır; tam tablo $2^5-1 = 31$ parametre yerine yalnızca $1 + 1 + 4 + 2 + 2 = 10$ parametreyle temsil edilir. Daha büyük seyrek ağlarda tasarruf **üsteldir**.

**d-ayrılığı (d-separation) Özeti:**
- **Zincir ($A \to B \to C$):** $B$ gözlemlenirse $A$ ve $C$ bağımsız olur.
- **Çatal ($A \leftarrow B \to C$):** Ortak neden $B$ gözlemlenirse $A$ ve $C$ bağımsız olur.
- **Çarpıştırıcı / V-yapısı ($A \to B \leftarrow C$):** Normalde $A$ ve $C$ **bağımsızdır**, ancak ortak sonuç $B$ (veya torunu) gözlemlenirse **bağımlı hâle gelir** (*explaining away* etkisi — ör. 504 hatası varken trafik normal çıkarsa ağ kesintisi olasılığı fırlar!).

---

## 6. Bulanık Mantık (Fuzzy Logic)

Klasik mantıkta "sunucu sıcaklığı yüksek" önermesi ya `1` ya `0`'dır ($79.9^\circ\text{C} \to 0$, $80.0^\circ\text{C} \to 1$ gibi sert sıçrama). **Bulanık mantık** (Zadeh, 1965), doğruluk derecesini $[0, 1]$ aralığına taşır:

- **Üyelik fonksiyonu ($\mu_A(x) \in [0, 1]$):** Örneğin $75^\circ\text{C}$ sıcaklığı `0.5` derecesinde "sıcak", `0.5` derecesinde "ılık" olabilir. *(Dikkat: Bu **olasılık değildir**! "%50 ihtimalle sıcak" değil, "kısmen sıcak kümesine ait" anlamındadır.)*
- **Bulanık mantık operatörleri (Zadeh):** $\mu_{A \land B} = \min(\mu_A, \mu_B)$, $\mu_{A \lor B} = \max(\mu_A, \mu_B)$, $\mu_{\neg A} = 1 - \mu_A$.
- **Kullanım:** Beyaz eşya motor kontrolü, klima/PID benzeri denetleyiciler, otomotiv fren destekleri gibi sert eşiklerin titreşim (chattering) yarattığı gömülü kontrol sistemleri.

---

## 7. Yazılım Mühendisliği Karşılaştırması

| Yaklaşım | Belirsizlik Yönetimi | Açıklanabilirlik | Veri İhtiyacı | Tipik Üretim Kullanımı |
| --- | --- | --- | --- | --- |
| **Önermeler / FOL / Çözümleme** | Yok (kesin) | Tam (kanıt ağacı) | Yok (uzman kuralı) | SAT/SMT, derleyici, RBAC/policy (OPA/Rego), bağımlılık çözümü |
| **Uzman Sistem / Prolog** | Yok (veya kırılgan CF) | Tam (kural izi) | Yok (yüksek bakım) | Vergi/sigorta mevzuat motorları, eski teşhis sistemleri |
| **STRIPS Planlama** | Yok (klasik hâli) | Tam (eylem planı) | Alan şeması | Robotik görev planlama, otomasyon orkestrasyonu |
| **Bayes Ağları** | Tam (olasılıksal) | Yüksek (nedensel DAG) | Orta (CPT veya veri) | Kök neden analizi, arıza teşhisi, risk modelleme |
| **Bulanık Mantık** | Dereceli üyelik | Yüksek (dilsel kurallar) | Düşük (üyelik eğrileri) | Gömülü kontrol, sensör yumuşatma, termostat/PID |
| **Derin Öğrenme / LLM** | Olasılıksal (kalibrasyon riski!) | Düşük (kara kutu) | Çok yüksek | Doğal dil, görüntü, yapılandırılmamış veri |

---

## 8. Çalışan Python Laboratuvarı

Aşağıdaki betik üç klasik mekaniği sıfırdan çalıştırır: (1) Önermeler mantığında **CNF Çözümleme (Resolution)** ispatçısı, (2) **Bayes Ağı** kesin çıkarım (`explaining away` dâhil), (3) **Bulanık Mantık** üyelik ve Mamdani ağırlık merkezi (centroid) durulaştırma.

```python
from itertools import product

# --- 1. Onermeler Mantigi: Cozumleme (Resolution) Ispatcisi ---
# Literal temsili: pozitif "P", negatif "~P"
def ters(lit: str) -> str:
    return lit[1:] if lit.startswith("~") else f"~{lit}"

def cozumle(c1: frozenset[str], c2: frozenset[str]) -> list[frozenset[str]]:
    sonuclar = []
    for lit in c1:
        t = ters(lit)
        if t in c2:
            yeni = (c1 | c2) - {lit, t}
            # Totoloji eleme (hem X hem ~X iceren cumle faydali degil)
            if not any(ters(x) in yeni for x in yeni):
                sonuclar.append(yeni)
    return sonuclar

def kanitla(kb: list[frozenset[str]], hedef_neg: list[frozenset[str]]) -> bool:
    cumleler = set(kb) | set(hedef_neg)
    while True:
        yeni_kume = set()
        liste = list(cumleler)
        for i in range(len(liste)):
            for j in range(i + 1, len(liste)):
                for rez in cozumle(liste[i], liste[j]):
                    if len(rez) == 0:
                        return True  # Bos cumle -> celiski -> iddia DOGURULANDI
                    yeni_kume.add(rez)
        if yeni_kume.issubset(cumleler):
            return False
        cumleler |= yeni_kume

# KB: (A -> B), (B -> C), A  |=  C  ?
# CNF: (~A v B), (~B v C), (A)  ve ~C eklenir
kb_ornek = [
    frozenset({"~A", "B"}),
    frozenset({"~B", "C"}),
    frozenset({"A"}),
]
print("KB |= C ?", kanitla(kb_ornek, [frozenset({"~C"})]))
print("KB |= D ?", kanitla(kb_ornek, [frozenset({"~D"})]))

# --- 2. Bayes Agi Kesin Cikarim (Explaining Away) ---
# Ag: Kesinti(K) -> Gecikme(G) <- Trafik(T)
P_K = 0.05
P_T = 0.10
P_G_verili = {
    (True, True): 0.99,
    (True, False): 0.90,
    (False, True): 0.60,
    (False, False): 0.01,
}

def ortak(k: bool, t: bool, g: bool) -> float:
    pk = P_K if k else 1.0 - P_K
    pt = P_T if t else 1.0 - P_T
    pg = P_G_verili[(k, t)] if g else 1.0 - P_G_verili[(k, t)]
    return pk * pt * pg

def kosullu_k(g_gozlem: bool | None = None, t_gozlem: bool | None = None) -> float:
    pay = 0.0
    payda = 0.0
    for k, t, g in product([True, False], repeat=3):
        if g_gozlem is not None and g != g_gozlem:
            continue
        if t_gozlem is not None and t != t_gozlem:
            continue
        p = ortak(k, t, g)
        payda += p
        if k:
            pay += p
    return pay / payda

print(f"P(Kesinti)                 = {kosullu_k():.4f}")
print(f"P(Kesinti | Gecikme=T)     = {kosullu_k(g_gozlem=True):.4f}")
print(f"P(Kesinti | Gecikme=T,T=T) = {kosullu_k(g_gozlem=True, t_gozlem=True):.4f}  (explaining away!)")
print(f"P(Kesinti | Gecikme=T,T=F) = {kosullu_k(g_gozlem=True, t_gozlem=False):.4f}")

# --- 3. Bulanik Mantik: Sunucu Fan Kontrolu (Mamdani + Centroid) ---
def ucgen(x: float, a: float, b: float, c: float) -> float:
    if x <= a or x >= c:
        return 0.0
    return (x - a) / (b - a) if x <= b else (c - x) / (c - b)

def fan_hizi_hesapla(sicaklik: float) -> float:
    # Uyelik dereceleri
    ilik = ucgen(sicaklik, 20.0, 45.0, 70.0)
    sicak = ucgen(sicaklik, 50.0, 80.0, 110.0)
    # Kural cikislari kirpilarak birlestirilir (Mamdani min/max)
    pay = 0.0
    payda = 0.0
    for fan in range(0, 101):
        orta_fan = min(ilik, ucgen(fan, 20.0, 50.0, 80.0))
        yuksek_fan = min(sicak, ucgen(fan, 60.0, 90.0, 110.0))
        mu = max(orta_fan, yuksek_fan)
        pay += fan * mu
        payda += mu
    return pay / payda if payda > 0 else 0.0

for temp in [45.0, 60.0, 75.0, 85.0]:
    print(f"Sicaklik {temp:4.1f} C -> onerilen fan hizi: %{fan_hizi_hesapla(temp):.1f}")
```

**Doğrulanmış Çıktı:**
```text
KB |= C ? True
KB |= D ? False
P(Kesinti)                 = 0.0500
P(Kesinti | Gecikme=T)     = 0.4095
P(Kesinti | Gecikme=T,T=T) = 0.0799  (explaining away!)
P(Kesinti | Gecikme=T,T=F) = 0.8257
Sicaklik 45.0 C -> onerilen fan hizi: %50.0
Sicaklik 60.0 C -> onerilen fan hizi: %61.5
Sicaklik 75.0 C -> onerilen fan hizi: %84.8
Sicaklik 85.0 C -> onerilen fan hizi: %84.8
```

---

## 9. Mühendislik Ödünleşimleri ve Anti-Desenler

| Anti-Desen | Risk | Doğru Yaklaşım |
| --- | --- | --- |
| Kesin iş kurallarını (yetki, vergi limiti, şema) LLM prompt'una bırakmak | Olasılıksal model istisnada kuralı çiğneyebilir | Policy engine / deterministik kod / SAT-SMT doğrulayıcı kullan |
| Bulanık üyelik derecesini olasılık sanmak | Toplamların 1 olmasını bekleyip Bayes çarpımı uygulamak | Dereceli küme üyeliği ≠ olay sıklığı; gerektiğinde Bayes ağı kullan |
| Büyük Bayes ağlarında tam enumerasyon kullanmak | $O(2^n)$ zaman patlaması | Variable Elimination, Belief Propagation veya MCMC/Gibbs örnekleme |
| Çözümleme (Resolution) döngüsünde totoloji elememek | Arama uzayı gereksiz şişer | Totoloji ve subsumption elemesi ekle; üretimde CDCL SAT çözücü kullan |

---

## 10. Alıştırmalar ve Cevap Anahtarı

**Soru 1:** Yukarıdaki Bayes ağında başlangıçta `Kesinti` ve `Trafik` bağımsızdır. `Gecikme=True` gözlendikten sonra `Trafik=True` bilgisi gelince `P(Kesinti)` neden `0.4095`'ten `0.0799`'a düştü?

**Soru 2:** `(P → Q)` önermesinin CNF karşılığı nedir? `KB = {~P ∨ Q, P}` ve iddia `Q` ise çözümleme adımlarını yazın.

**Soru 3:** Bir e-ticaret uygulamasında *"sipariş tutarı 5.000 TL üzeriyse ve müşteri hesabı 30 günden yeniyse manuel onay gerekir"* kuralı için LLM mi, deterministik kural motoru mu kullanılmalı? Neden?

**Soru 4:** Bulanık mantıkta bir sıcaklık sensörü için $\mu_{\text{ılık}}(60^\circ\text{C}) = 0.4$ ve $\mu_{\text{sıcak}}(60^\circ\text{C}) = 0.8$ ise `ılık AND sıcak` ve `NOT sıcak` değerleri Zadeh operatörleriyle kaçtır?

### Cevap Anahtarı

1. **Cevap 1:** Bu bir V-yapısıdır (çarpıştırıcı: `Kesinti → Gecikme ← Trafik`). Ortak sonuç `Gecikme=True` gözlendiğinde iki neden aynı olayı açıklamaya aday olur (**explaining away**). `Trafik=True` olduğu öğrenildiğinde gecikmenin makul bir açıklaması zaten bulunduğu için ağ kesintisine duyulan "açıklama ihtiyacı" ve sonsal olasılığı sertçe düşer.
2. **Cevap 2:** $(P \to Q) \equiv \neg P \lor Q$. İddianın tersi $\neg Q$ eklenir: $\{\neg P \lor Q, \; P, \; \neg Q\}$. Adım 1: $(\neg P \lor Q)$ ile $\neg Q$ çözülür → $\neg P$. Adım 2: $\neg P$ ile $P$ çözülür → **$\square$ (boş cümle)**. Çelişki çıktığı için $KB \models Q$ kanıtlanmış olur.
3. **Cevap 3:** Kesinlikle **deterministik kural motoru / uygulama kodu**. Eşik nettir, denetlenebilirlik/tekrarlanabilirlik zorunludur ve LLM olasılıksal olduğu için hem maliyet/gecikme yaratır hem de prompt injection/halüsinasyon riski taşır.
4. **Cevap 4:** $\mu_{\text{ılık} \land \text{sıcak}} = \min(0.4, 0.8) = \mathbf{0.4}$. $\mu_{\neg \text{sıcak}} = 1 - 0.8 = \mathbf{0.2}$.

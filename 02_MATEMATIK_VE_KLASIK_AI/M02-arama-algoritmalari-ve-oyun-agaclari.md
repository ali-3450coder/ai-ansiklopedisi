---
id: "M02"
baslik: "Arama Algoritmaları ve Oyun Ağaçları"
aliases:
  - "Search Algorithms and Game Trees"
  - "BFS, DFS, A*, Minimax, Alpha-Beta Pruning, CSP"
katman: "KLASIK_AI"
seviye: 2
tur: "modul"
durum: "aktif"
kritiklik: "standart"
onkosul:
  - "M01-yapay-zeka-icin-matematik-ve-istatistik"
cerceve: "genel"
kaynak:
  - "Russell & Norvig, Artificial Intelligence: A Modern Approach (4. Baskı), Bölüm 3–6"
son_dogrulama: "2026-12-22"
tags:
  - "ai/KLASIK_AI"
  - "ai/algoritmalar"
---

# Arama Algoritmaları ve Oyun Ağaçları

**← Önceki:** [[M01-yapay-zeka-icin-matematik-ve-istatistik|M01 Matematik ve İstatistik]]
**→ Sonraki:** [[M03-mantik-bilgi-temsili-ve-olasiliksal-modeller|M03 Mantık ve Bilgi Temsili]] · [[M05-gozetimsiz-ogrenme-ve-pekistirmeli-temeller|M05 Gözetimsiz Öğrenme ve RL]]

---

## 1. Sezgi: AI'ın İlk Çağı = Durum Uzayı Keşfi

Büyük dil modelleri ortaya çıkmadan çok önce yapay zekânın en somut başarıları (rota bulma, çizelgeleme, satranç, Sudoku, derleyici optimizasyonu) **arama problemi** olarak modellenmiştir. Bir arama problemi beş parçayla tanımlanır:

1. **Başlangıç durumu ($s_0$):** Ajanın başladığı nokta.
2. **Eylemler ($\text{Actions}(s)$):** $s$ durumunda geçerli hamleler.
3. **Geçiş modeli ($\text{Result}(s, a) = s'$):** Eylemin oluşturduğu yeni durum.
4. **Hedef testi ($\text{GoalTest}(s)$):** Hedefe ulaştık mı?
5. **Adım maliyeti ($c(s, a, s') \ge 0$):** Hamlenin bedeli (süre, mesafe, enerji).

Bir LLM'de bile çıkarım zamanındaki **beam search**, **Tree of Thoughts** veya araç planlaması klasik arama fikrinin modern uzantılarıdır.

```mermaid
flowchart TD
    S["Arama Problemi\n(Durum Uzayi Grafi)"] --> U["Bilgisiz Arama\n(BFS, DFS, IDS, Dijkstra)"]
    S --> I["Bilgili / Sezgisel Arama\n(Greedy, A*)"]
    S --> A["Cekismeli / Oyun\n(Minimax, Alpha-Beta)"]
    S --> C["Kisit Saglama\n(CSP, Backtracking, MRV)"]
```

---

## 2. Bilgisiz Arama (Uninformed Search)

Hedefe ne kadar yakın olduğumuza dair ek bilgi (heuristic) olmadan grafi sistematik gezme yöntemleridir.

- **BFS (Genişlik Öncelikli Arama):** FIFO kuyruğu (`collections.deque`) kullanır. Ağaç/graf katman katman genişler. **Birim adım maliyetinde** en kısa yolu garanti eder; ancak bellekte tüm sınırı (frontier) tuttuğu için bellek maliyeti üsteldir: $O(b^d)$.
- **DFS (Derinlik Öncelikli Arama):** LIFO yığını veya özyineleme kullanır. Bellek açısından çok cimridir ($O(bm)$), ancak döngü denetimi (`visited`) yoksa sonsuza gidebilir ve en kısa yolu **garanti etmez**.
- **IDS (Iterative Deepening Search):** Derinlik sınırı $l = 0, 1, 2, \dots$ ile tekrarlı DFS çalıştırır. DFS'in doğrusal belleğini ($O(bd)$) ve BFS'in tamlığını/eniyiliğini (birim maliyette) birleştirir! Tekrar ziyaret edilen üst katmanların maliyeti, dallanma faktörü $b \ge 2$ iken son katmanın toplam maliyeti yanında asimptotik olarak önemsizdir.
- **Dijkstra / UCS (Uniform-Cost Search):** Öncelik kuyruğu (`heapq`) ile başlangıçtan olan gerçek maliyeti $g(n)$ en küçük düğümü açar. Negatif olmayan tüm kenar ağırlıklarında en kısa yolu bulur.

---

## 3. Bilgili Arama: $A^*$ ve Heuristic Özellikleri

$A^*$ algoritması her $n$ düğümü için şu toplam tahmini minimize ederek genişletir:

$$f(n) = g(n) + h(n)$$

- $g(n)$: Başlangıçtan $n$'ye kadar ödenen **gerçek** maliyet.
- $h(n)$: $n$'den hedefe kalan maliyetin **sezgisel (heuristic)** tahmini.

> **Neden çalışır?** $h(n) = 0$ olursa $A^*$ doğrudan Dijkstra'ya dönüşür. $g(n) = 0$ olursa Açgözlü En-İyi-Önce (Greedy Best-First) olur — hızlıdır ama optimal yolu kaçırabilir. $A^*$ ikisini dengeler.

### Admissibility ve Consistency (Tutarlılık)

- **Admissible (Kabul edilebilir):** $h(n)$, gerçek kalan maliyeti $h^*(n)$ **asla aşmamalıdır**: $0 \le h(n) \le h^*(n)$ (iyimser tahmin). Örnek: 4 yönlü ızgarada Manhattan mesafesi $|x_1 - x_2| + |y_1 - y_2|$. Ağaç aramasında optimalliği garanti eder.
- **Consistent / Monotone (Tutarlı):** Her $(n, a, n')$ geçişi için üçgen eşitsizliği sağlanmalıdır:
  $$h(n) \le c(n, a, n') + h(n'), \quad h(\text{hedef}) = 0$$
  Graf aramasında (`closed` kümesiyle) her düğümün en fazla bir kez en iyi maliyetle açılmasını ve **mutlak optimalliği** garanti eder. (Her tutarlı heuristic aynı zamanda kabul edilebilirdir.)

**Dominance (Baskınlık):** İkisi de kabul edilebilir olan $h_2(n) \ge h_1(n)$ (tüm $n$'lerde) ise $h_2$, $h_1$'den **daha sıkı** tahmindir ve genellikle çok daha az düğüm genişletir (örneğin 8-puzzle'da Manhattan mesafesi, yanlış konumdaki taş sayısına baskındır).

---

## 4. Algoritma Karmaşıklık Karşılaştırma Tablosu

($b$: dallanma faktörü, $d$: en sığ çözümün derinliği, $m$: maksimum derinlik, $C^*$: optimal çözüm maliyeti, $\varepsilon > 0$: minimum adım maliyeti, $V, E$: düğüm ve kenar sayısı.)

| Algoritma | Tamlık (Complete) | Optimallik | Zaman Karmaşıklığı | Bellek Karmaşıklığı |
| --- | --- | --- | --- | --- |
| **BFS** | Evet ($b$ sonluysa) | Evet (birim maliyette) | $O(b^d)$ | $O(b^d)$ |
| **DFS** (ağaç) | Hayır (sonsuz dal/döngü) | Hayır | $O(b^m)$ | $O(bm)$ |
| **IDS** | Evet ($b$ sonluysa) | Evet (birim maliyette) | $O(b^d)$ | $O(bd)$ |
| **Dijkstra / UCS** | Evet ($\varepsilon > 0$) | Evet ($c \ge 0$) | $O((V+E)\log V)$ / $O(b^{1+\lfloor C^*/\varepsilon\rfloor})$ | $O(V)$ / $O(b^{1+\lfloor C^*/\varepsilon\rfloor})$ |
| **$A^*$** (consistent $h$) | Evet ($\varepsilon > 0$) | Evet | Üstel (en kötü); iyi $h$ ile çok azalır | $O(\text{açılan düğüm})$ — **ana darboğaz** |
| **Minimax** | Evet (sonlu oyun) | Evet (optimal rakibe karşı) | $O(b^m)$ | $O(bm)$ |
| **Alpha-Beta** (ideal sıra) | Evet | Evet (Minimax ile aynı sonuç) | En iyi $O(b^{m/2})$, en kötü $O(b^m)$ | $O(bm)$ |
| **CSP Backtracking** | Evet (sonlu alan) | Uygulanabilir çözüm | $O(d_{\text{dom}}^n)$ ($n$: değişken) | $O(n)$ |

> **Pratik Mühendislik Notu:** $A^*$'ın gerçek düşmanı çoğu zaman CPU süresi değil **RAM tüketimidir**. Gerçek oyun motorları ve harita sistemlerinde **IDA\*** (belleği $O(d)$ tutan iteratif $A^*$), **Jump Point Search** veya önceden hesaplanmış **Contraction Hierarchies** kullanılır.

---

## 5. Çekişmeli Arama: Minimax ve Alpha-Beta Budama

İki oyunculu, sıfır toplamlı, tam bilgili (satranç, Tic-Tac-Toe, Go) oyunlarda **MAX** oyuncusu skoru büyütmeye, **MIN** oyuncusu küçültmeye çalışır.

$$\text{Minimax}(s) = \begin{cases} \text{Utility}(s) & \text{Terminal}(s) \\ \max_{a} \text{Minimax}(\text{Result}(s, a)) & \text{Sıra MAX'ta} \\ \min_{a} \text{Minimax}(\text{Result}(s, a)) & \text{Sıra MIN'de} \end{cases}$$

**Alpha-Beta Budama**, Minimax'ın döndüreceği sonucu **hiç değiştirmeden** sonucu etkileyemeyecek alt ağaçları keser:

- $\alpha$: MAX'ın şu ana kadar kök-yolu boyunca **garanti ettiği en yüksek** değer (başlangıç $-\infty$).
- $\beta$: MIN'in şu ana kadar kök-yolu boyunca **garanti ettiği en düşük** değer (başlangıç $+\infty$).
- **Budama koşulu:** Herhangi bir düğümde $\alpha \ge \beta$ olduğunda kalan kardeş dallar incelenmez!

```text
          [MAX]  alpha=-inf, beta=+inf
         /     \
    [MIN]=3    [MIN] (beta <= 2 oldu!)
    /  |  \    /   \
   3  12   8  2    [X: BUDANDI! MAX zaten 3 alabiliyor,
                        bu dal 2'den buyuk olamayacak.]
```

Hamleler en iyiden en kötüye sıralanırsa (move ordering: iterative deepening, killer moves, transposition table) etkin arama derinliği **iki katına** çıkar ($O(b^m) \to O(b^{m/2})$).

---

## 6. Kısıt Sağlama Problemleri (CSP) ve Backtracking

Çizelgeleme, sınav takvimi, harita boyama, Sudoku ve kaynak atama gibi problemleri "nasıl gideceğim?" değil **"hangi atamalar tüm kuralları sağlar?"** biçiminde ifade ederiz: $(X, D, C)$ — değişkenler $X$, değer alanları $D$, kısıtlar $C$.

Temel **Backtracking**, üç sezgisel iyileştirmeyle gerçek dünyada dramatik biçimde hızlanır:
1. **MRV (Minimum Remaining Values):** En az geçerli değeri kalan değişkeni önce seç ("fail-first").
2. **Forward Checking / AC-3 (Arc Consistency):** Bir değişkene değer atandığında komşuların alanlarından çelişen değerleri hemen sil; bir alan boşalırsa dalı derhâl geri al.
3. **LCV (Least Constraining Value):** Komşuların seçeneklerini en az daraltan değeri önce dene.

---

## 7. Çalışan Python Implementasyonları

Aşağıdaki betik BFS, DFS, IDS, $A^*$, Alpha-Beta budamalı Tic-Tac-Toe Minimax ve MRV destekli 4-Vezir CSP çözücüsünü sıfırdan uygular ve doğrular.

```python
from collections import deque
import heapq
import math
from typing import Callable, Optional

# --- 1. Izgara uzerinde BFS, DFS, IDS ve A* ---
HARITA = [
    "S..#...",
    ".#.#.#.",
    ".#...#.",
    "..##...",
    "...#..G",
]

def bul(harita: list[str], ch: str) -> tuple[int, int]:
    for r, satir in enumerate(harita):
        for c, hucre in enumerate(satir):
            if hucre == ch:
                return (r, c)
    raise ValueError(f"Bulunamadi: {ch}")

def komsular(harita: list[str], dugum: tuple[int, int]) -> list[tuple[int, int]]:
    r, c = dugum
    R, C = len(harita), len(harita[0])
    sonuc = []
    for dr, dc in [(-1, 0), (1, 0), (0, -1), (0, 1)]:
        nr, nc = r + dr, c + dc
        if 0 <= nr < R and 0 <= nc < C and harita[nr][nc] != "#":
            sonuc.append((nr, nc))
    return sonuc

def yol_olustur(ebeveyn: dict, hedef: tuple[int, int]) -> list[tuple[int, int]]:
    yol = []
    cur = hedef
    while cur is not None:
        yol.append(cur)
        cur = ebeveyn[cur]
    return list(reversed(yol))

def bfs(harita: list[str], bas: tuple[int, int], son: tuple[int, int]):
    q = deque([bas])
    ebeveyn = {bas: None}
    acilan = 0
    while q:
        u = q.popleft()
        acilan += 1
        if u == son:
            return yol_olustur(ebeveyn, son), acilan
        for v in komsular(harita, u):
            if v not in ebeveyn:
                ebeveyn[v] = u
                q.append(v)
    return None, acilan

def dfs(harita: list[str], bas: tuple[int, int], son: tuple[int, int]):
    yigin = [bas]
    ebeveyn = {bas: None}
    acilan = 0
    while yigin:
        u = yigin.pop()
        acilan += 1
        if u == son:
            return yol_olustur(ebeveyn, son), acilan
        for v in komsular(harita, u):
            if v not in ebeveyn:
                ebeveyn[v] = u
                yigin.append(v)
    return None, acilan

def ids(harita: list[str], bas: tuple[int, int], son: tuple[int, int], max_derinlik: int = 30):
    toplam_acilan = 0
    def dls(u, derinlik, yol_set):
        nonlocal toplam_acilan
        toplam_acilan += 1
        if u == son:
            return [u]
        if derinlik == 0:
            return None
        for v in komsular(harita, u):
            if v not in yol_set:
                yol_set.add(v)
                alt = dls(v, derinlik - 1, yol_set)
                yol_set.remove(v)
                if alt is not None:
                    return [u] + alt
        return None
    for limit in range(max_derinlik + 1):
        sonuc = dls(bas, limit, {bas})
        if sonuc is not None:
            return sonuc, toplam_acilan
    return None, toplam_acilan

def a_star(
    harita: list[str],
    bas: tuple[int, int],
    son: tuple[int, int],
    h_fn: Callable[[tuple[int, int], tuple[int, int]], float],
):
    pq = [(h_fn(bas, son), 0.0, bas)]
    g_skor = {bas: 0.0}
    ebeveyn = {bas: None}
    kapali = set()
    acilan = 0
    while pq:
        _, g, u = heapq.heappop(pq)
        if u in kapali:
            continue
        kapali.add(u)
        acilan += 1
        if u == son:
            return yol_olustur(ebeveyn, son), acilan
        for v in komsular(harita, u):
            yeni_g = g + 1.0
            if yeni_g < g_skor.get(v, math.inf):
                g_skor[v] = yeni_g
                ebeveyn[v] = u
                heapq.heappush(pq, (yeni_g + h_fn(v, son), yeni_g, v))
    return None, acilan

manhattan = lambda a, b: abs(a[0] - b[0]) + abs(a[1] - b[1])
sifir = lambda a, b: 0.0

bas, son = bul(HARITA, "S"), bul(HARITA, "G")
for ad, sonuc in [
    ("BFS", bfs(HARITA, bas, son)),
    ("DFS", dfs(HARITA, bas, son)),
    ("IDS", ids(HARITA, bas, son)),
    ("Dijkstra (h=0)", a_star(HARITA, bas, son, sifir)),
    ("A* (Manhattan)", a_star(HARITA, bas, son, manhattan)),
]:
    yol, n = sonuc
    print(f"{ad:15s} | adim={len(yol)-1:2d} | acilan_dugum={n:3d}")

# --- 2. Tic-Tac-Toe: Minimax vs Alpha-Beta Dugum Sayisi ---
KAZANMA = [
    (0, 1, 2), (3, 4, 5), (6, 7, 8),
    (0, 3, 6), (1, 4, 7), (2, 5, 8),
    (0, 4, 8), (2, 4, 6),
]

def kazanan(tahta: list[str]) -> Optional[str]:
    for a, b, c in KAZANMA:
        if tahta[a] != "." and tahta[a] == tahta[b] == tahta[c]:
            return tahta[a]
    return None

def minimax_say(tahta: list[str], max_mi: bool) -> tuple[int, int]:
    k = kazanan(tahta)
    if k == "X": return 1, 1
    if k == "O": return -1, 1
    if "." not in tahta: return 0, 1
    toplam = 1
    en_iyi = -2 if max_mi else 2
    for i in range(9):
        if tahta[i] == ".":
            tahta[i] = "X" if max_mi else "O"
            skor, n = minimax_say(tahta, not max_mi)
            tahta[i] = "."
            toplam += n
            en_iyi = max(en_iyi, skor) if max_mi else min(en_iyi, skor)
    return en_iyi, toplam

def alphabeta_say(tahta: list[str], max_mi: bool, alfa: int = -2, beta: int = 2) -> tuple[int, int]:
    k = kazanan(tahta)
    if k == "X": return 1, 1
    if k == "O": return -1, 1
    if "." not in tahta: return 0, 1
    toplam = 1
    if max_mi:
        deger = -2
        for i in range(9):
            if tahta[i] == ".":
                tahta[i] = "X"
                skor, n = alphabeta_say(tahta, False, alfa, beta)
                tahta[i] = "."
                toplam += n
                deger = max(deger, skor)
                alfa = max(alfa, deger)
                if alfa >= beta:
                    break
        return deger, toplam
    else:
        deger = 2
        for i in range(9):
            if tahta[i] == ".":
                tahta[i] = "O"
                skor, n = alphabeta_say(tahta, True, alfa, beta)
                tahta[i] = "."
                toplam += n
                deger = min(deger, skor)
                beta = min(beta, deger)
                if alfa >= beta:
                    break
        return deger, toplam

tahta_ornek = list("XO..X....")
mm_skor, mm_n = minimax_say(tahta_ornek.copy(), False)
ab_skor, ab_n = alphabeta_say(tahta_ornek.copy(), False)
print(f"Minimax skor={mm_skor}, dugum={mm_n} | Alpha-Beta skor={ab_skor}, dugum={ab_n}")

# --- 3. CSP Backtracking + MRV: N-Vezir (N=8) ---
def n_vezir_coz(n: int = 8) -> Optional[list[int]]:
    # atama[satir] = sutun
    atama: dict[int, int] = {}

    def gecerli_sutunlar(satir: int) -> list[int]:
        return [
            s for s in range(n)
            if all(s != cs and abs(satir - cr) != abs(s - cs) for cr, cs in atama.items())
        ]

    def backtrack() -> bool:
        if len(atama) == n:
            return True
        kalan = [r for r in range(n) if r not in atama]
        # MRV: en az secenegi kalan satiri sec
        satir = min(kalan, key=lambda r: len(gecerli_sutunlar(r)))
        for sutun in gecerli_sutunlar(satir):
            atama[satir] = sutun
            if backtrack():
                return True
            del atama[satir]
        return False

    return [atama[r] for r in range(n)] if backtrack() else None

cozum = n_vezir_coz(8)
print("8-Vezir (satir->sutun):", cozum)
```

**Doğrulanmış Çıktı:**
```text
BFS             | adim=10 | acilan_dugum= 24
DFS             | adim=10 | acilan_dugum= 11
IDS             | adim=10 | acilan_dugum=154
Dijkstra (h=0)  | adim=10 | acilan_dugum= 25
A* (Manhattan)  | adim=10 | acilan_dugum= 20
Minimax skor=1, dugum=1061 | Alpha-Beta skor=1, dugum=270
8-Vezir (satir->sutun): [0, 4, 7, 5, 2, 6, 1, 3]
```

> **Gözlem:** `A*`, aynı 10 adımlık optimal yolu bulurken Dijkstra'ya (`25`) göre **%20**, BFS'e (`24`) göre **%17** daha az düğüm açtı (`20`). Alpha-Beta ise Minimax ile **birebir aynı skoru (`1`)** döndürürken incelenen düğüm sayısını `1061`'den `270`'e (**yaklaşık 4×**) düşürdü. *(DFS bu küçük haritada şans eseri `11` düğümde hedefe ulaştı; ancak genel graflarda optimal yolu **garanti etmez**!)*

---

## 8. Mühendislik Ödünleşimleri ve Anti-Desenler

| Anti-Desen | Neden Hatalı? | Doğru Çözüm |
| --- | --- | --- |
| Ağırlıklı grafta BFS ile en kısa yol aramak | BFS kenar sayısını minimize eder, ağırlık toplamını değil | Dijkstra veya tutarlı $h$ ile $A^*$ |
| $A^*$'da abartılı (inadmissible) heuristic kullanmak | $h > h^*$ optimal yolu kaçırabilir | Matematiksel alt sınır kanıtla (örn. Öklid / Manhattan) — bilinçli hız ödünleşimi yapacaksan *Weighted $A^*$* olarak belgele |
| Özyinelemeli DFS'te `visited` tutmamak | Döngülü graflarda `RecursionError` / sonsuz döngü | Açık iteratif yığın + `visited` kümesi |
| `heapq` içine sadece `(f, node)` koyup eşitlikte karşılaştırılamaz nesne kullanmak | Python `TypeError: '<' not supported` | `(f, g, tie_breaker_id, node)` üçlüsü kullan |
| Derinliği kesmeden Minimax çalıştırmak | Satranç gibi oyunlarda ($b \approx 35$) ömrü yetmez | Zaman/derinlik sınırı + değerlendirme fonksiyonu + quiescent search + alpha-beta |

---

## 9. Alıştırmalar ve Cevap Anahtarı

**Soru 1:** 4 yönlü hareket yerine **8 yönlü (çapraz dahil, her adım maliyeti $\sqrt{2}$)** bir ızgarada Manhattan mesafesi kabul edilebilir (admissible) bir heuristic midir? Değilse hangisi doğrudur?

**Soru 2:** `A*` algoritmasında $h(n) = h^*(n)$ (mükemmel heuristic) olursa algoritma nasıl davranır?

**Soru 3:** Bir oyunda dallanma faktörü $b = 10$ ve arama derinliği $m = 6$ olsun. Minimax ile **ideal hamle sıralamalı** Alpha-Beta arasındaki yaprak düğüm sayısı oranı nedir?

**Soru 4:** Çizelgeleme (CSP) probleminde **MRV** neden "en çok seçeneği olan değişkeni önce seç" kuralına göre üstündür?

### Cevap Anahtarı

1. **Cevap 1:** **Hayır, kabul edilebilir değildir.** $(0,0) \to (1,1)$ için gerçek maliyet $\sqrt{2} \approx 1.414$'tür; Manhattan mesafesi ise $|1-0| + |1-0| = 2 > 1.414$ döndürerek gerçek maliyeti **aşar**. Doğru kabul edilebilir (ve tutarlı) heuristic'ler **Öklid mesafesi** veya daha sıkı olan **Octile (diagonal) mesafesi**dir: $\max(\Delta x, \Delta y) + (\sqrt{2}-1)\min(\Delta x, \Delta y)$.
2. **Cevap 2:** Hiç yanlış kola sapmadan doğrudan optimal yol üzerindeki düğümleri açarak $O(d)$ adımda hedefe ulaşır (gerçek dünyada nadirdir; ama $h$'ye ne kadar yaklaşılırsa arama ağacı o kadar daralır).
3. **Cevap 3:** Minimax: $10^6 = 1.000.000$ yaprak. İdeal Alpha-Beta: $10^{6/2} = 10^3 = 1.000$ yaprak (yaklaşık $2b^{m/2}-1$). Yaklaşık **1.000 kat** küçülme!
4. **Cevap 4:** "Fail-first" ilkesi: Kısıtlanmış değişkenin çözüm alanı zaten çok dardır; çelişkiyi arama ağacının **en üstünde** erken yakalayarak alttaki devasa alt ağaçları gereksiz gezmekten kurtarır. (Buna karşın değer seçiminde LCV = "fail-last" uygulanır: en esnek değeri önce dene.)

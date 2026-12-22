---
id: "BM01"
baslik: "Değerlendirme Benchmarkları, RAGAS, LLM-as-a-Judge ve Veri Kirliliği"
aliases:
  - "LLM Benchmarks"
  - "LLM-as-a-Judge"
  - "RAGAS and Data Contamination"
katman: "MLOPS"
seviye: 3
tur: "referans"
durum: "aktif"
kritiklik: "cekirdek"
onkosul:
  - "[[E01-degerlendirme-eval-tasarimi]]"
  - "[[L04-reasoning-modelleri-ve-test-time-compute]]"
cerceve: "genel"
kaynak: []
son_dogrulama: "2026-12-22"
tags:
  - "ai/mlops"
  - "ai/benchmark"
  - "ai/eval"
  - "ai/ragas"
---

# BM01 — Değerlendirme Benchmarkları, RAGAS ve LLM-as-a-Judge

**← Geri:** [[E01-degerlendirme-eval-tasarimi|E01 Değerlendirme (Eval) Tasarımı]] · [[L04-reasoning-modelleri-ve-test-time-compute|Reasoning Modelleri]]
**→ İleri:** [[MLO01-mlops-llmops-gozlemlenebilirlik-ve-dagitim|MLO01 MLOps, LLMOps ve Dağıtım]] · [[E07-uretime-alma-ve-izleme|E07 Üretime Alma ve İzleme]]

---

## 1. Sezgi: "Hangi Model Daha İyi?" Neden Tek Bir Sayıyla Yanıtlanamaz?

[[E01-degerlendirme-eval-tasarimi|E01]]'de kendi ürünün için özel eval kümesi kurmayı öğrendin. Peki dış dünyadaki modelleri kıyaslayan **standart benchmarklar** ne ölçer, nerede güvenilirdir ve nerede yanıltır?

Bir yazılım mühendisi olarak benchmarklara **ürün mühendisliği gözüyle** bakmalısın:
- Bir benchmark **neyi ölçüyorsa sadece onu** söyler (çoktan seçmeli tıp bilgisinde %90 alan model, kendi depondaki çok-dosyalı refactor görevinde başarısız olabilir).
- Eğitim verisine sızmış bir benchmark (**veri kirliliği / *data contamination***), zekâyı değil **ezberi** ölçer.
- Üstelik benchmarklar hızla **doygunluğa (*saturation*)** ulaşır; bir testin skoru %90+ olduğunda modeller arasındaki gerçek farkı ayıramaz hale gelir.

---

## 2. Temel Benchmark Aileleri Haritası

*(Not: Zamanla değişen model skorları burada uydurulmamıştır; güncel liderlik tabloları için `doğrulama gerekli`.)*

| Benchmark | Ölçtüğü Yetenek | Format / Metrik | Güçlü Yönü | Başlıca Sınırı / Risk |
|---|---|---|---|---|
| **MMLU / MMLU-Pro** | Çok alanlı akademik ve mesleki bilgi | Çoktan seçmeli (MMLU: 4 şık; MMLU-Pro: 10 şık, daha zor) | Geniş konu kapsamı | Klasik MMLU doymuş ve veri kirliliğine açık; gerçek iş akışını yansıtmaz |
| **GPQA** (*Diamond*) | Lisansüstü / doktora düzeyi bilim muhakemesi (fizik, biyoloji, kimya) | Alan uzmanlarınca yazılmış, web'de kolay aranamayan sorular | Google-proof; muhakeme derinliğini ölçer | Küçük soru sayısı → yüksek varyans; yazılım mühendisliği ölçmez |
| **GSM8K / MATH** | İlkokul–lise / yarışma düzeyi çok adımlı matematik | Nihai sayısal/sembolik doğruluk | Otomatik doğrulanabilir | GSM8K büyük ölçüde doymuş ve ezberlenmeye açık |
| **HumanEval / MBPP** | Tek fonksiyonluk Python kod üretimi | Birim test geçiş oranı (**`pass@k`**) | Deterministik yürütme kontrolü | Gerçek mühendislik deposu değil; tek dosyalık oyuncak problemler |
| **SWE-bench** (*Verified* vb.) | Gerçek GitHub issue'larını çözme, yama (*patch*) üretme | Docker sandbox içinde gerçek birim test geçişi | Endüstri gerçekçiliği çok yüksek | Çalıştırma maliyeti yüksek; depo-spesifik veri kirliliği riski izlenmeli |

### Kod Benchmark Metriği: `pass@k` Formülü

Bir modele aynı kodlama problemi için $n$ adet örnek çözüm üretildiğinde ve bunlardan $c$ tanesi birim testleri geçtiğinde, rastgele seçilen $k$ çözümün **en az birinin** geçme olasılığı yansız tahmincisiyle (*Chen et al., 2021*) şöyle hesaplanır:

$$\text{pass@}k = \mathbb{E}_{\text{problemler}} \left[ 1 - \frac{\binom{n - c}{k}}{\binom{n}{k}} \right]$$

> **Mühendislik Nüansı:** `pass@1` tek denemede doğruluk (kullanıcının gerçek deneyimi), `pass@10` ise modelin arama/sampling potansiyelidir.

---

## 3. Klasik Metin Metrikleri: BLEU ve ROUGE

LLM öncesi çeviri ve özetleme değerlendirmesinden miras kalan sözlüksel (*lexical n-gram*) metriklerdir:

### BLEU (*Bilingual Evaluation Understudy* — Çeviri odaklı, Precision!)

Üretilen metindeki n-gram'ların referans metinde bulunma **kesinliğini** (*clipped precision* $p_n$) ve aşırı kısa çıktıları cezalandıran kısalık cezasını (*Brevity Penalty*, $\text{BP}$) birleştirir:

$$\text{BLEU} = \text{BP} \cdot \exp\left( \sum_{n=1}^{N} w_n \ln p_n \right), \qquad \text{BP} = \begin{cases} 1 & c > r \\ e^{1 - r/c} & c \le r \end{cases}$$

### ROUGE (*Recall-Oriented Understudy for Gisting Evaluation* — Özetleme odaklı, Recall!)
- **ROUGE-1 / ROUGE-2:** Unigram / bigram örtüşme *duyarlılığı* (*recall*).
- **ROUGE-L:** En uzun ortak alt diziyi (*Longest Common Subsequence — LCS*) kullanır.

> **Büyük Sınır:** Eş anlamlı sözcükleri ve anlamsal doğruluğu **görmezler**. *"İade 14 gün"* ile *"14 gün içinde geri verebilirsiniz"* düşük BLEU verebilir; öte yandan *"İade **yoktur**"* cümlesi referans *"İade **vardır**"* cümlesiyle çok yüksek kelime örtüşmesi (yüksek ROUGE) alıp anlamca tam tersi olabilir!

---

## 4. RAG Değerlendirmesi: RAGAS Üçlüsü (*RAG Triad*)

RAG sistemlerinde (→ [[Y19-rag-mimarisi|RAG Mimarisi]]) tek bir nihai skor yeterli değildir; hata **geri çağırmada mı (*retrieval*)** yoksa **üretimde mi (*generation*)** ayırt edilmelidir:

```mermaid
graph TD
    Q["Kullanıcı Sorusu (Query)"] -->|"Context Precision / Recall"| C["Çekilen Bağlam (Retrieved Context)"]
    C -->|"Faithfulness (Sadakat / Halüsinasyon yok)"| A["Üretilen Cevap (Answer)"]
    A -->|"Answer Relevancy (Soruya uygunluk)"| Q
```

| RAGAS Metriği | Ölçtüğü Bağ | Düşükse Kök Neden |
|---|---|---|
| **Context Precision** | Üst sıralarda çekilen parçalar gerçekten ilgili mi? | Zayıf sıralama / *reranker* eksikliği, kötü *chunking* |
| **Context Recall** | Soruyu yanıtlamak için gereken tüm bilgiler çekilen parçalarda var mı? | Eksik doküman, yetersiz `top_k`, zayıf embedding |
| **Faithfulness** (*Groundedness*) | Cevaptaki her iddia çekilen bağlam tarafından destekleniyor mu? | Modelin uydurması (halüsinasyon / OWASP LLM09) |
| **Answer Relevancy** | Cevap doğrudan sorulan soruya odaklanıyor mu (gereksiz laf kalabalığı yok mu)? | Zayıf sistem promptu, sapma |

---

## 5. LLM-as-a-Judge: Güçlü Yanı ve 5 Kritik Yanlılığı

Öznel kalite ölçütlerinde (üslup, tutarlılık, rubrik puanlama) insan etiketlemesi pahalı ve yavaştır. **LLM-as-a-Judge**, güçlü bir yargıç modele rubrik verip çıktıları puanlatma veya A vs B ikili kıyaslama yapma yöntemidir.

### Bilinen 5 Büyük Yanlılık ( ve Çözümleri )

| Yanlılık | Nasıl Ortaya Çıkar? | Pratik Azaltma Yöntemi |
|---|---|---|
| **1. Position Bias (Konum)** | İkili (A vs B) kıyaslamada yargıcın genellikle ilk (veya son) görünen cevabı tercih etmesi. | **Konum takası (*swap*):** Her çifti `(A, B)` ve `(B, A)` olarak iki kez puanla; çelişiyorsa "berabere" say. |
| **2. Verbosity Bias (Uzunluk)** | Aynı doğruluğu veren iki cevaptan daha uzun, maddeli ve "etkileyici görünenin" yüksek puan alması. | Rubrikte kısalık/özlük kriteri; uzunluk-normalize edilmiş skorlama. |
| **3. Self-Enhancement Bias** | Bir model ailesinin, kendi ürettiği üslubu ve çıktıları başka model ailesinden üstün görmesi. | Farklı sağlayıcılardan **yargıç topluluğu (*jury*)** kullan; insan altın setiyle kalibre et (Cohen's $\kappa$). |
| **4. Sycophancy / Otorite Tonu** | Özgüvenli ve kullanıcıyı onaylayan yanlış cevabın, temkinli doğru cevaptan yüksek puan alması. | Doğruluğu referans cevapla (*ground truth*) ve kaynak gösterimiyle denetle. |
| **5. Judge Injection** | Değerlendirilen çıktıya gömülü talimatın yargıcı etkilemesi (→ [[E01-degerlendirme-eval-tasarimi\|E01]]). | Çıktıyı nonce'lu sınırlandırma bloğuna al (→ [[G09-guvenli-prompt-tasarimi\|G09]]); puanlama çıktısını yapısal JSON şemasına zorla. |

---

## 6. Chatbot Arena ve Bradley-Terry / Elo Derecelendirmesi

**Chatbot Arena**, gerçek kullanıcıların kör (*blind*) olarak iki anonim modele aynı soruyu sorup kazananı seçtiği ikili karşılaştırma (*pairwise preference*) platformudur.

**Elo Derecelendirme Güncellemesi:** $R_A$ ve $R_B$ puanlı iki model karşılaştığında, $A$'nın beklenen kazanma olasılığı:

$$E_A = \frac{1}{1 + 10^{(R_B - R_A)/400}}$$

Gerçek sonuç $S_A \in \{1, 0{,}5, 0\}$ (kazanma, beraberlik, kaybetme) sonrası puanlar güncellenir:

$$R'_A = R_A + K (S_A - E_A)$$

*(Modern sıralamalar tek geçişli Elo'daki sıra bağımlılığını önlemek için tüm maç matrisi üzerinde **Bradley-Terry** maksimum olabilirlik tahminini ve bootstrap güven aralıklarını kullanır.)*

---

## 7. Veri Kirliliği (*Data Contamination*) ve Azaltma Stratejileri

**Problem:** Modelin eğitim verisi (internet kazıması) açık kaynaklı bir benchmark'ın sorularını ve cevaplarını içeriyorsa, benchmark **genellemeyi değil ezberi** ölçer.

**Tespit ve Azaltma Yöntemleri:**
1. **Canlı / Sürekli Yenilenen Benchmarklar:** Yeni yayınlanan GitHub PR'ları, güncel haberler ve tarih damgalı problemlerle dinamik eval seti oluşturmak.
2. **Gizli (*Holdout*) Test Kümeleri:** Kamuya açık olmayan iç şirket değerlendirme kümeleri (→ [[E01-degerlendirme-eval-tasarimi|E01]]).
3. **Pertürbasyon / Yeniden İfade Testleri:** Soru değerlerini (örn. sayıları, değişken adlarını, bağlamı) değiştirip skor düşüşünü ölçmek; ezberci model belirgin şekilde düşer.
4. **N-gram / Kanarya Dizesi Taraması:** Benchmark dosyalarına benzersiz kanarya GUID dizeleri gömüp eğitim/indeksleme taramalarında sızıntıyı izlemek.

---

## 8. Doğrulanmış Python Örneği: `pass@k` Tahmincisi ve Elo Güncelleyici

```python
import math
from typing import Tuple

def pass_at_k(n: int, c: int, k: int) -> float:
    """
    HumanEval/Chen et al. (2021) yansiz pass@k tahmincisi.
    n: toplam uretilen cozum, c: testleri gecen dogru cozum, k: secilen ornek sayisi.
    """
    if k <= 0 or n <= 0 or k > n:
        raise ValueError("0 < k <= n kosulu saglanmalidir.")
    if c < 0 or c > n:
        raise ValueError("0 <= c <= n kosulu saglanmalidir.")
    if n - c < k:
        return 1.0
    return 1.0 - math.comb(n - c, k) / math.comb(n, k)

def elo_update(
    rating_a: float,
    rating_b: float,
    score_a: float,
    k_factor: float = 32.0,
) -> Tuple[float, float]:
    """
    Iki model arasindaki karsilasma sonrasi Elo guncellemesi.
    score_a: 1.0 (A kazandi), 0.5 (berabere), 0.0 (B kazandi).
    """
    expected_a = 1.0 / (1.0 + 10.0 ** ((rating_b - rating_a) / 400.0))
    expected_b = 1.0 - expected_a
    new_a = rating_a + k_factor * (score_a - expected_a)
    new_b = rating_b + k_factor * ((1.0 - score_a) - expected_b)
    return round(new_a, 2), round(new_b, 2)
```

---

## 9. Anti-Desenler

- **Yalnızca kamuya açık liderlik tablosuna göre model seçmek:** Kendi Türkçe/alan-özel verin üzerinde küçük bir eval kümesi (20–50 vaka) koşmadan üretim kararı alma.
- **LLM-as-a-Judge skorunu insan kalibrasyonu olmadan mutlak gerçek sanmak:** En az 30–50 örnekte insan–yargıç uyumu (ör. *Cohen's kappa*) ölçülmelidir.
- **RAG sisteminde sadece nihai cevabı ölçmek:** Retrieval düşükken prompt iyileştirmek boşa kürek çekmektir.

---

## 10. Kavrama Egzersizleri (Cevaplı)

1. **Soru:** Bir kodlama probleminde $n=10$ örnek üretildi ve $c=2$ çözüm testleri geçti. `pass@1` ve `pass@5` yaklaşık nedir?
   - **Cevap:** $\text{pass@1} = 1 - \frac{8}{10} = 0{,}20$ (**%20**). $\text{pass@5} = 1 - \frac{\binom{8}{5}}{\binom{10}{5}} = 1 - \frac{56}{252} \approx 0{,}778$ (**%77,8**).
2. **Soru:** RAGAS'ta **Context Recall = 0.95** ama **Faithfulness = 0.45** çıkarsa sorun hangi bileşendedir?
   - **Cevap:** Geri çağırma (*retrieval*) doğru bilgiyi getiriyor; sorun **üretim (*generation*)** katmanındadır — LLM bağlamı görmezden geliyor veya bilgi uyduruyor (prompt sertleştirme, alıntı zorunluluğu veya model değişikliği gerekir).
3. **Soru:** İkili kıyaslama yapan bir LLM yargıcında **Position Bias** nasıl nötralize edilir?
   - **Cevap:** Her çifti hem `(A, B)` hem `(B, A)` sırasında iki kez puanlatarak. İki koşuda farklı kazanan seçilirse sonuç tutarsız (*tie*) olarak işaretlenir.
4. **Soru:** BLEU ve ROUGE neden modern LLM özetleme/sohbet görevlerinde tek başına yetersizdir?
   - **Cevap:** Yalnızca yüzeysel kelime/n-gram örtüşmesini ölçerler; eş anlamlı ifadeleri cezalandırır ve olumsuzluk ekleriyle tamamen tersine dönmüş yanlış anlamları yakalayamazlar.

---

## 11. Bağlantılar

- **Önkoşul:** [[E01-degerlendirme-eval-tasarimi|E01 Eval Tasarımı]] · [[L04-reasoning-modelleri-ve-test-time-compute|Reasoning Modelleri]]
- **İleri:** [[MLO01-mlops-llmops-gozlemlenebilirlik-ve-dagitim|MLO01 MLOps, LLMOps ve Dağıtım]]
- **İlgili:** [[SEC01-owasp-llm-top-10-2025-ve-savunmada-ai|SEC01]] (LLM09) · [[HUK01-ai-etik-hukuk-ve-yonetisim|HUK01]]

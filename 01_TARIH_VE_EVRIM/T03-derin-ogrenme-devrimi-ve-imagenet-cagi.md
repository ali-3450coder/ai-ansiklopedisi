---
id: "T03"
baslik: "Derin Öğrenme Devrimi ve ImageNet Çağı (1986–2017)"
aliases:
  - "Derin Öğrenme Devrimi"
  - "AlexNet ve ImageNet"
  - "AlphaGo ve GAN"
  - "T03 Tarih"
katman: "TARIH"
seviye: 1
tur: "modul"
durum: "aktif"
kritiklik: "standart"
onkosul:
  - "T02"
cerceve: "genel"
kaynak:
  - "Rumelhart, Hinton & Williams (1986), Hochreiter & Schmidhuber (1997), Krizhevsky et al. (2012), Mikolov et al. (2013), Goodfellow et al. (2014), He et al. (2015/2016), Silver et al. (2016)"
son_dogrulama: "2026-12-22"
tags:
  - "ai/tarih"
  - "ai/derin-ogrenme"
  - "ai/imagenet"
---

# T03 — Derin Öğrenme Devrimi ve ImageNet Çağı (1986–2017)

> 1986'da kâğıt üzerinde olgunlaşan **backpropagation** algoritması, 25 yıl boyunca iki şey bekledi: **devasa etiketli veri** ve **paralel GPU hesaplaması**.
> 2012'de üçü aynı anda buluştuğunda AI tarihi geri dönülmez biçimde değişti: özellik mühendisliğini insanlar değil, **derin sinir ağlarının kendisi** öğrenmeye başladı.

---

## 1. Sezgi ve Üçlü Patlama

Klasik ML döneminde mühendisler zamanlarının çoğunu elle özellik çıkarmaya (*feature engineering* — ör. görselde kenar/doku filtreleri tasarlama) harcıyordu. Derin öğrenmenin temel sıçraması şuydu: **ham veriyi ver, katmanlı temsilleri ağ kendi öğrensin.**

```mermaid
flowchart LR
    B1986["1986: Backpropagation (Rumelhart-Hinton-Williams)"] --> L1997["1997: LSTM (Kapılı Bellek)"]
    L1997 --> C2006["2006-2009: GPU/CUDA ve ImageNet"]
    C2006 --> A2012["2012: AlexNet (Derin Öğrenme Kırılması)"]
    A2012 --> W2013["2013: Word2Vec ve VAE"]
    A2012 --> G2014["2014: GAN (Çekişmeli Üretim)"]
    A2012 --> R2015["2015-2016: ResNet (Artık Bağlantı)"]
    R2015 --> AG2016["2016: AlphaGo (Derin RL + MCTS)"]
```

---

## 2. 1986 — Backpropagation: Çok Katmanlı Ağların Anahtarı

1969'da Minsky ve Papert'in gösterdiği `XOR` duvarı, ara (gizli) katmanların hataya katkısının nasıl hesaplanacağının yaygın bilinmemesinden kaynaklanıyordu. **1986**'da David Rumelhart, Geoffrey Hinton ve Ronald Williams, **Backpropagation (Geri Yayılım)** algoritmasını popülerleştirerek bu duvarı yıktı.

### Zincir Kuralı Sezgisi
Kayıp fonksiyonu $L$'nin bir iç katman ağırlığı $w$'ya göre türevi, çıktıdan geriye doğru yerel türevlerin çarpımı olarak verimli biçimde hesaplanır:

$$
\frac{\partial L}{\partial w} = \frac{\partial L}{\partial \hat{y}} \cdot \frac{\partial \hat{y}}{\partial h} \cdot \frac{\partial h}{\partial w}
$$

- Bu sayede tüm katmanlar tek bir ileri geçiş + tek bir geri geçişle güncellenebilir (**Otomatik Türev / Autograd** temeli — [[D01-yapay-sinir-aglari-ve-geri-yayilim|D01]]).
- Ancak çok katmanlı veya çok uzun ağlarda bu türevlerin ardışık çarpımı **kaybolan (vanishing)** veya **patlayan (exploding)** gradyan sorununa yol açtı; 1990'lar boyunca sinir ağlarının önündeki en büyük engel buydu.

---

## 3. GPU / CUDA ve 2012 AlexNet – ImageNet Devrimi

Neden 1986'da değil de **2012'de** patlama yaşandı? Çünkü üç koşul eşzamanlı olgunlaştı:

1. **Büyük Veri (ImageNet, Fei-Fei Li ve ark.):** Milyonlarca etiketli görsel ve 1.000 sınıf içeren standart benchmark yarışması.
2. **Donanım & Yazılım (GPU + CUDA):** Oyun grafikleri için geliştirilen GPU'lar, sinir ağlarının kalbi olan binlerce küçük **matris çarpımını** CPU'dan çok daha yüksek paralellikte yürütebildi.
3. **Mimari ve Eğitim İpuçları:** **AlexNet** (Alex Krizhevsky, Ilya Sutskever, Geoffrey Hinton — 2012) Sigmoid yerine **ReLU** (gradyan sönmesini azalttı), aşırı uyuma karşı **Dropout**, veri artırma (*data augmentation*) ve iki GPU üzerinde eğitimi birleştirerek ImageNet yarışmasında hata oranını klasik yöntemlere kıyasla dramatik biçimde düşürdü.

> **Kırılma anı:** 2012'den sonra bilgisayarlı görü araştırmaları birkaç yıl içinde neredeyse tamamen derin evrişimli sinir ağlarına (CNN — [[D02-cnn-ve-bilgisayarli-goru-mimarileri|D02]]) geçti.

---

## 4. 2013–2015: Word2Vec, RNN/LSTM ve ResNet

### Word2Vec (Mikolov ve ark., 2013)
Kelimeleri birbirinden kopuk tam sayı ID'leri (one-hot) olarak görmek yerine, **aynı bağlamda geçen kelimeler benzer anlama sahiptir** hipotezinden hareketle yoğun vektörlere (**embedding**) gömdü. Ünlü geometrik analoji ortaya çıktı:

$$
\vec{v}_{\text{kral}} - \vec{v}_{\text{erkek}} + \vec{v}_{\text{kadın}} \approx \vec{v}_{\text{kraliçe}}
$$

Bu fikir modern LLM embedding katmanlarının ve RAG vektör veritabanlarının ([[Y19-rag-mimarisi|Y19]]) temelidir.

### RNN ve LSTM (Hochreiter & Schmidhuber, 1997; 2014+ Seq2Seq)
Metin ve ses gibi sıralı veriler için **RNN**'ler gizli durumu bir adımdan diğerine taşıdı. Uzun cümlelerde yaşanan kaybolan gradyan sorununu **LSTM** (kapılı hücre belleği: unutma, giriş, çıkış kapıları) ve daha sonra **GRU** hafifletti.

- **Darboğaz:** RNN ve LSTM token'ları **sırayla** ($t = 1, 2, \dots, N$) işlemek zorundaydı. Bu yapı GPU paralelliğini kilitledi ve çok uzun mesafeli bağlamları (bir sayfa önceki zamirin neye gönderme yaptığını) tek bir gizli durum vektörüne sıkıştırmayı zorlaştırdı ([[D03-dizi-modelleri-rnn-lstm-ve-gru|D03]]). Bu darboğaz 2017'de Transformer'ı doğuracaktı.

### ResNet — Artık Bağlantılar (He ve ark., 2015/2016)
Ağlar derinleştikçe beklenenin aksine **eğitim hatası bile** yükselmeye başlamıştı (*degradation problem*). **ResNet**, bir bloğun doğrudan $H(x)$ öğrenmek yerine yalnızca farkı (artığı) öğrenmesini sağladı:

```text
x ──────────────────────┐
│                       │  (skip / identity connection)
▼                       │
[ Katman -> ReLU -> Katman ] -> F(x)
│                       │
└──────── (+) ──────────┘  -> H(x) = F(x) + x
```

Artık bağlantılar, gradyanın geriye doğru doğrudan "otoyoldan" akmasını sağlayarak yüzlerce katmanlı ağların ve bugünkü **her Transformer bloğunun** (`x + Attention(Norm(x))`) standart bileşeni oldu.

---

## 5. 2013–2016: Üretken Modeller (VAE, GAN) ve AlphaGo

### VAE (2013) ve GAN (2014)
Sınıflandırmanın (*"bu kedi mi?"*) ötesine geçip **yeni veri üretme** çağı başladı:
- **VAE** (Kingma & Welling, 2013): Veriyi olasılıksal bir örtük uzaya (*latent space*) sıkıştırıp örnekleyerek yeniden üretir.
- **GAN** (Goodfellow ve ark., 2014): Bir **Üreteç (Generator)** ile bir **Ayırt Edici (Discriminator)** ağını sıfır toplamlı bir oyuna sokarak keskin ve gerçekçi görseller üretti (eğitim kararsızlığı ve *mode collapse* zayıflıkları nedeniyle 2020'lerde yerini büyük ölçüde difüzyon modellerine bıraktı — [[D04-uretici-modeller-vae-gan-ve-difuzyon|D04]]).

### 2016 — AlphaGo: Derin RL + MCTS Zaferi
DeepMind'ın **AlphaGo** sistemi, Go dünya şampiyonu Lee Sedol'ü yendi. Go'nun arama uzayı kaba kuvvetle taranamayacak kadar büyüktü. AlphaGo, **T02**'deki arama mirasını **derin öğrenmeyle** birleştirdi:
- **Politika ağı (Policy Network):** Hangi hamlelerin mantıklı olduğuna dair olasılık üreterek arama ağacını budadı.
- **Değer ağı (Value Network):** Pozisyonun kazanma olasılığını tahmin etti.
- **MCTS (Monte Carlo Tree Search):** İki sinir ağının rehberliğinde seçici arama yaptı ve pekiştirmeli öğrenme (kendi kendine oynama) ile gelişti.

---

## 6. Mühendislik Dersi / Bugüne Etkisi

1. **Altyapı ve veri çoğu zaman algoritmadan belirleyicidir:** Backprop 1986'da vardı; devrimi 2012'de getiren CUDA/GPU paralelliği ve ImageNet verisiydi. Bugünkü AI yarışında da donanım verimliliği, veri kalitesi ve eval altyapısı belirleyicidir.
2. **Gradyan ve paralellik dostu mimari kazanır:** ResNet'in skip bağlantısı ve ReLU'nun basitliği, karmaşık matematiksel fikirlerden çok daha uzun ömürlü oldu. Transformer'ın LSTM'i geçmesinin de ana nedeni GPU paralelliğidir.
3. **Arama + öğrenme birleşimi evrensel bir desendir:** AlphaGo'nun mirası, bugünkü çıkarım zamanı düşünen (reasoning) modellerde ve araç kullanan ajanlarda ([[L04-reasoning-modelleri-ve-test-time-compute|L04]]) yaşamaya devam ediyor.
4. **Hızlı demo ve kararsız eğitim farkı:** GAN'lar etkileyici örnekler üretse de mod çökmesi ve zor eğitimi nedeniyle üretimde daha kararlı yöntemlere (difüzyon / flow matching) yenildi.

---

## 7. Kendini Sına

1. 1986'da bilinen backpropagation algoritması neden 2012'ye kadar büyük bir devrime yol açmadı?
2. ResNet'teki `F(x) + x` artık (skip) bağlantısı hangi temel eğitim problemini hafifletir?
3. RNN/LSTM mimarisinin modern LLM ölçeğine çıkmadaki en kritik mühendislik darboğazı nedir?

### Cevap Anahtarı
1. Büyük ölçekli etiketli veri kümeleri (ör. ImageNet), genel amaçlı paralel GPU hesaplaması (CUDA) ve ReLU/Dropout gibi eğitimi kararlı kılan pratik iyileştirmeler henüz bir araya gelmemişti.
2. Ağ derinleştikçe ortaya çıkan bozulma (*degradation*) ve kaybolan gradyan problemini hafifletir; kimlik (identity) yolu gradyanın geriye doğrudan ve sönmeden akmasını sağlar.
3. Ardışık hesaplama zorunluluğudur: $t$ anındaki gizli durum $t-1$'e bağımlı olduğu için eğitimde tüm dizi GPU üzerinde paralel işlenemez ve uzun bağlam bilgisi tek bir sabit boyutlu vektörde darboğaza girer.

---

## İlişkili Modüller

- [[T02-uzman-sistemler-ikinci-kis-ve-istatistiksel-donus|T02 — Uzman Sistemler, İkinci Kış ve İstatistiksel Dönüş]] *(ÖNKOŞUL)*
- [[T04-transformer-cagi-ve-buyuk-dil-modelleri|T04 — Transformer Çağı ve Büyük Dil Modelleri]] *(ÖNKOŞUL → Devam)*
- [[D01-yapay-sinir-aglari-ve-geri-yayilim|D01 — Yapay Sinir Ağları ve Geri Yayılım]] *(UYGULAMA)*
- [[D02-cnn-ve-bilgisayarli-goru-mimarileri|D02 — CNN ve Bilgisayarlı Görü Mimarileri]] *(UYGULAMA)*
- [[D03-dizi-modelleri-rnn-lstm-ve-gru|D03 — Dizi Modelleri: RNN, LSTM ve GRU]] *(UYGULAMA)*
- [[D04-uretici-modeller-vae-gan-ve-difuzyon|D04 — Üretici Modeller: VAE, GAN ve Difüzyon]] *(UYGULAMA)*
- [[M02-arama-algoritmalari-ve-oyun-agaclari|M02 — Arama Algoritmaları ve Oyun Ağaçları]] *(UYGULAMA: AlphaGo ve MCTS)*

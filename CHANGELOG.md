# MerQur — Sürüm Notları

**MerQur — Bütünleşik Akademik Veri Analizi ve Raporlama Platformu**

> English: [CHANGELOG.en.md](CHANGELOG.en.md)

---

## [3.2.0] — Aralık 2026 · **Bergama**

> "Çalışmadan, yorulmadan, üretmeden rahat yaşamak isteyen toplumlar; önce haysiyetlerini sonra hürriyetlerini ve daha sonra da istiklal ve istikballerini kaybetmeye mahkûmdurlar."
> — Mustafa Kemal Atatürk

> "Las sociedades que quieren vivir cómodamente sin trabajar, sin cansarse y sin producir están condenadas a perder primero su dignidad, luego su libertad y después su independencia y su porvenir."
> — Mustafa Kemal Atatürk

MerQur 3.2.0 on iki yeni analiz, Tietjen-Moore aykırı değer testi ve birçok analize yeni seçenek ekler; analiz sayısı 196 olur. Sonuç nesneleri ve tablolar artık hesaplanan değeri tam duyarlıkla saklar. Sınır durumlarındaki hata ve karar kusurları giderildi, bazı tanımlar yaygın başvuru yazılımlarının tanımlarıyla uyumlu hale getirildi. Sınır durumlarında ve tanımlanamayan modellerde hesaplanamayan değerler artık açık uyarıyla "—" olarak gösterilir. Sonucu değişen durumlar aşağıda listelenmiştir.

### Sonucu değiştiren değişiklikler

Aşağıdaki durumlar dışında sonuçlar 3.1.0 ile aynıdır. Yeni seçenekler (varsayılan kapalı) tabloya girmez.

#### Model kestirimi

| Analiz | Hangi durumda ya da veride sonuç değişir | 3.1.0 → 3.2.0 | Gerekçe |
|---|---|---|---|
| SEM ve yol analizi: göstergeler arası artık kovaryansı | Bir gizil değişkenin göstergesi aynı zamanda bir regresyonun çıktısı olan modeller (ikinci düzey yapıda birinci düzey faktörler dahil) | Kovaryans kendiliğinden ekleniyordu → eklenmez; sd, ki-kare, uyum ölçüleri ve kestirimler değişir (zamanla değişen ortak değişkenli büyüme modelinde sd 15 → 21). İstenen kovaryans "y1 ~~ y2" ile yazılır | Başvuru yazılımlarının varsayılan model tanımı |
| SEM ve yol analizi: çıktı değişkenleri | Gizil ve gözlenen çıktı değişkenlerinin birlikte bulunduğu modeller | Artık kovaryansları serbest bırakılır (ör. f1 ~~ y); sd, ki-kare ve kestirimler değişir | Aynı gerekçe |
| SEM ve yol analizi: dışsal gözlenen değişken | Kullanıcının dışsal gözlenen değişken için "~~" ya da "~ 1" satırı yazdığı modeller (MLM, GLS ve WLS yol tabloları dahil) | Bazı modellerde "model tanımlanmamış" hatası, diğerlerinde değişken sabit → momentler kestirilir, uyarı notu yazılır; yazılmayan kovaryanslar 0 sayılır; sd ve uyum ölçüleri değişir | Yazılan parametre modele girer |
| SEM sözdizimi | Aynı parametrenin iki kez yazıldığı modeller (NA*x1 + a*x1) | İkinci yazım yok sayılıyordu → değiştiriciler birleşir | Yazılan bütün kısıtlar uygulanır |
| Gizil sınıf analizi | Olabilirlik yüzeyi düz ya da çok tepeli olan veriler | Daha çok rastgele başlangıç ve sıkı hızlandırılmış EM: log-olabilirlik (daha yüksek ya da eşit), sınıf oranları, entropi, standart hatalar, testler ve tekrar sayıları değişebilir | Yerel çözümden kaçınma |
| Sağlam regresyon (M kestiricisi) | Bütün veriler (son basamaklar) | Katsayı ölçütlü sıkı yakınsama (göreli 1e-10); yineleme sayısı artar | Yakınsama katsayı üzerinden denetlenir |
| SEM bootstrap | Yakınsamayan bootstrap örneklemleri olan modeller | Bu örneklemler standart hata ve güven aralığı hesabından çıkarılır ve sayıları yazılır (örnek: SH 31.97 → 0.362) | Yalnız yakınsayan örneklemler kullanılır |
| Aşırı yayılım ölçeği, Pearson (ikili, sıralı, çok terimli lojistik) | Ölçek Pearson seçiliyken yinelenen ortak değişken örüntüsü olan veriler | Gözlem düzeyi → örüntüye göre toplanmış; φ, standart hata, z, p ve güven aralığı değişir | Toplanmış veri tanımı |
| Aşırı yayılım ölçeği, sapma (aynı modeller) | Ölçek sapma seçiliyken yinelenen örüntüler varsa (doymuş modelde ölçek uygulanmaz) | Gözlem düzeyi → örüntüye göre toplanmış (D = 2ΣO·ln(O/E), sd = G(J−1) − k); φ, standart hata, z, p ve güven aralığı değişir | Pearson ölçeğiyle tutarlılık |
| Probit (doğal yanıt, bireysel veri) | Ölçek Pearson ya da sapma seçiliyse | Gözlem düzeyi → ortak değişken örüntüsü (sd = örüntü − parametre); φ, standart hata, z, p ve ED/LD sınırları değişir. Sürekli ortak değişkende ölçek uygulanmaz | Olay/deneme biçimiyle aynı sonuç |
| Düzenlileştirilmiş lojistik regresyon | Yes/No etiketli hedef | Olay ortak kurala göre "Yes"; katsayı işaretleri döner | Bütün analizlerde tek olay kuralı |
| UCM (yapısal zaman serisi) | Zaman aralığı içinde açıklayıcı değişkeni eksik satır | Satır atılıp seri birleştiriliyordu → zaman konumunu koruyan eksik gözlem | Zaman ekseni korunur |
| ARIMAX | Fark alma sonrasında sıfır, sabit ya da eşdoğrusal kalan regresör | Regresör uyarıyla düşürülür | Tanımlanamayan katsayı kestirilmez |
| Üstel düzleştirme | "Koşullu SSE başlangıcı" seçeneği; varsayılan mevsim dönemi | Başlangıç düzey ve eğilimi yeniden kestiriliyordu → basit başlangıç (l0 = y1, b0 = y2 − y1); varsayılan dönem tarih sıklığından belirlenir | Seçeneğin tanımı ve verinin sıklığı |
| SEM ve CFA: tanımlanamayan model | Parametreleri tanımlanamayan modeller | Standart hata, z, p ve güven aralığı "—" ve uyarı; uyum değerlendirmesi, APA özeti ve değiştirme indeksleri verilmez (kestirimler tanı amaçlı kalır) | Tanımlanamayan modelde çıkarım yapılamaz |
| SEM ve CFA: ilk yükte eşitlik etiketi | a*x1 + a*x2 gibi ilk yükü de kapsayan etiket | Etiket uygulanır (örnek ki-kare 0.619, sd 2 → 5.952, sd 3) | Yazılan bütün kısıtlar uygulanır |
| SEM ve CFA: değiştirme indeksleri | Eksik verinin tam bilgi en çok olabilirlikle (FIML) işlendiği modeller | Değiştirme indeksleri hesaplanır | Eksik verili modelde de model tanısı |
| Genelleştirilmiş doğrusal karma model, varyasyonel Bayes | Tekrarlı çalıştırmalar | Sonuç 1e-6 düzeyinde oynayabiliyordu → sabit tohumla aynı sonuç | Yinelenebilirlik |
| Sıralı ve ikili lojistik regresyon | Ayrışma ya da yarı ayrışma; ayrışmada sağlam standart hata | Ayrışmada standart hata, z, p, güven aralığı, OR ve sözde R² "—" ve uyarı (sağlam standart hatada da); ikili modelde yarı ayrışma ile genel test birlikteyken artık çıktı verilir (yalnız Tip III tablosu atlanır) | Ayrışmada bu değerler tanımsızdır |
| VAR, son öngörü hatası (FPE) | Sabit ve eğilimin birlikte olduğu ya da deterministik terimsiz modeller | FPE terim sayısı düzeltildi | Deterministik terimler sayılır |
| İç içe karma model, karma model, varyans bileşenleri | Hücre başına tek gözlem; sınırda kalan varyans bileşeni | REML tablosunda tek gözlemli hücrede birleşik "R×F(P) + Hata" bileşeni; sınırdaki bileşende anlamsız büyük Wald güven aralığı üst sınırı (örnek 1.8e35) yerine "—" ve olabilirlik oranı testi önerisi. Kestirim, standart hata ve Z değişmez | İki bileşen ayrı tanımlanamaz; sınırda Wald aralığı geçersizdir |
| Yarışan riskler | Breslow bağ kuralı; sansür etiketi; ayrışma ya da az olay | Boş modelin log-olabilirliği Breslow değeriyle hesaplanır; neden numaraları sansür etiketine bağlı değildir; ayrışmış neden-özgü Cox raporlanmaz (kümülatif insidans verilir), ayrışmış Fine-Gray katsayıları "—"; 10 olaydan azında model raporlanmaz | Seçilen bağ kuralı; kestirilemeyen katsayı yazılmaz |

#### Uzaysal, sağkalım, test ve ölçek analizleri

| Analiz | Hangi durumda ya da veride sonuç değişir | 3.1.0 → 3.2.0 | Gerekçe |
|---|---|---|---|
| Uzaysal SAC | Bir uzaysal parametrenin sıfırdan farklı bir değere sabitlendiği modeller; kestirimlerin son basamakları | LR serbestlik derecesi serbest parametre sayısıdır, karşılaştırma iç içe modelle yapılır; küçük negatif LR 0 yazılır ve not düşülür. Kestirimlerde yaklaşık 1e-6 düzeyinde fark olabilir (iki sürüm de başvuru hesabıyla 5e-6 içindedir) | İç içe model tanımı |
| Moran I | Permütasyon p değeri | İki yönlü p artık 0 çıkmaz: önceden 0 olan p, 2/(R+1) olur; diğer p değerleri değişmez | İki yönlü test tanımı |
| Cronbach alfa ve McDonald omega | Sabit (varyanssız) madde içeren ölçek; eksik yanıtlı veride kaydedilen puan | Sabit madde alfadan çıkarılır; ham alfa, güven aralığı ve "madde silinirse alfa" değişir; omega değişken maddelerden hesaplanır. Kaydedilen ortalama puan yanıtlanan maddelerden alınır | Başvuru tanımı |
| Likert ve otomatik ters kodlama | Yalnız sabit maddenin öteki maddelerin aralığı dışında kaldığı veri | Yön kararı ve ölçek uçları varyanslı maddelerden alınır; ters kodlanan değerler ve kaydedilen puan değişebilir (alfa değişmez). Gömülü alfa hesaplanamazsa analiz durmaz, alfa tanımsız yazılır ve uyarı verilir | Sabit madde yön bilgisi taşımaz |
| Youden indeksi | Eşit indeks veren birden çok eşik | En yüksek özgüllüklü eşik seçilir ve not yazılır (TSS eşiklerinde aynı tolerans) | Kayan nokta farkı seçimi belirlemez |
| Kaplan-Meier | α 0.05 dışında; küçük grup içeren veri | Karar seçilen α ile verilir; APA satırındaki N küçük grupları içerir | Seçilen α ve bütün gözlemler |
| Eğilim oranı ve toplu hipotez | α seçimi; toplu testte "Anlamlı" işareti | Karar metni seçilen α'ya uyar; "Anlamlı" işareti Bonferroni düzeltmeli p ile verilir | Karar, yazdırılan düzeltmeyle aynıdır |
| Tek oran (binom) testi | Başarı alanı boş, iki sayısal kodlu veri | Küçük kod → büyük kod başarı (1/2 verisinde 2); k, p̂, p ve güven aralığı değişir. 0/1 verisi aynıdır; {3, 5} gibi kodlar artık hata vermez. Başarı düzeyi çıktıda yazılır | Cochran Q ile aynı kural |
| Cochran Q | Geniş biçimde 1/2 gibi kodlu veri | Büyük kod başarı; oranlar tümleyene döner; başarı düzeyi yazılır | Uzun biçimle aynı kural |
| Klinik paneller (Cochran-Armitage, PAF, katkı etkileşimi, kalibrasyon ve karar eğrisi) | Metin olarak saklanan sayısal kodlar ("2", "10") | Büyük kod metin sırasıyla değil sayı sırasıyla seçilir | Sayısal sıra |
| Kappa ölçüleri | Bir değerlendiricinin ya da bütün verinin tek kategori kullandığı durum | Cohen κ = 0; z, p, güven aralığı ve karar tanımsız. Fleiss κ, PABAK ve Krippendorff alfa tanımsız, açık ileti; p tanımsızken karar satırı "karar verilemez" | Varyans tanımsızdır |
| ICC | Ortalama ölçüm biriminin SEM değeri | SEM = √(MSE/k) | Ortalama puan ölçeği |
| ANCOVA | Šidák düzeltmesinde çok küçük p | p artık 0'a yuvarlanmaz | Sayısal duyarlık |
| Normallik | Küçük ölçekli veri | Çarpıklık ve basıklık yanlışlıkla 0 çıkmaz | Ölçekten bağımsız hesap |
| Normallik, gruba göre | Bütün gruplar normal, birleşik veri normal değil | Genel karar grup testlerinden verilir ("NORMAL (tüm gruplarda)"); önceden birleşik veriden "NORMAL DEĞİL" ve parametrik olmayan öneri. İstatistik ve p aynı | Gruba göre istenen sınama gruplarla yapılır |
| Çoklu yanıt çapraz tabloları (kategorik ve çoklu × çoklu) | İkili sette boş hücre | Boş hücre varsayılan olarak "seçilmedi" sayılır (önceden vaka atılıyordu; örnek veride 414 vakanın 402'si); ki-kare ve yüzdeler değişir. Tam vaka seçenek olarak kalır | Çoklu yanıt frekansıyla aynı kural |
| Bayesçi t testi, bilgilendirilmiş önsel | ν = 0, negatif ya da boş serbestlik derecesi | Giriş hatası verilir (önceden Normal(0,1) önselle hesaplanıp "t(ν = 0)" yazılıyordu) | Önsel tanımsızdır |
| Değişken kümeleme | Birleşme uzaklıklarının eşit olduğu veri | İstenen küme sayısı verilir ve çözümün tek olmadığı yazılır (önceden K = 3 istenip 2 küme listelenebiliyordu) | İstenen K |
| STL ayrıştırması | Dönem 1; girilen eğilim penceresi; çift mevsim penceresi | Dönem 1 artık hata (önceden sessizce 2); girilen eğilim penceresi kullanılır; çift pencerede varsayılanlar başvuru tanımıyla; bileşenler değişir | Girilen ayar uygulanır |
| PCA, paralel analiz | Kovaryans matrisiyle çözümleme | Eşikler kovaryans ölçeğinde; önerilen bileşen sayısı değişebilir (bir örnekte 5 → 1) | Eşik ve özdeğer aynı ölçekte |
| KMO | Tekil korelasyon matrisi | KMO ve Bartlett tanımsız | Tanımsız değer uydurulmaz |
| MANOVA | Bağımlı değişkenler arasında tam doğrusal bağımlılık | Uyarılı sonuç → açık hata iletisi | Test tanımlı değildir |
| Varyans bileşenleri (MINQUE) | Tanımlanamayan rastgele etken (tek düzey) | Açık iletiyle durur | Bileşen kestirilemez |
| Kabul örneklemesi | MIL-STD planı ve hipergeometrik dağılım | Artık tablo parti büyüklüğüyle hesaplanır | Sonlu parti tanımı |
| Metinden sayı okuma: kırılmalı eş bütünleşme, panel ek testleri, finans analizleri, tahmin karşılaştırma, yayılım (GFEVD), ekonometri, klinik raporlama, çok düzeyli aracılık, meta-analiz | Sayıların metin olarak saklandığı sütunlar | Ortak kural: ondalık virgül kanıtı yoksa "1,234" = 1234; "1.234,5" okunur; "-", "." ve "nd" eksik sayılır. Sayıların nasıl okunduğu çıktıya yazılır | Bütün analizlerde tek okuma kuralı |
| Uzaysal hata ve gecikme modelleri | ρ ya da λ −1 sınırına dayanan veri; n > 4000 için uzaysal Durbin ve gecikme etkileri | ρ ve λ −1 altına inebilir, sınıra takılan model yeniden kestirilir (örnek λ −1.00 → yaklaşık −1.68); etkiler θ terimini içerir (kesin iz momentleri) | Parametre uzayı ve etki tanımı |
| Coğrafi ağırlıklı regresyon (GWR, MGWR) | Tanımsız düzeltilmiş R² ve AICc; elle verilen bant genişliğinde tekil yerel tasarım | Tanımsız ölçüler "—"; elle bant genişliğinde tekil yerel tasarım açık hata verir | Tanımsız değer uydurulmaz |
| Etki büyüklüğü dönüşümü (d → r) | Eşit olmayan grup büyüklükleri | Girilen n1 ve n2 kullanılır (örnek d = 0.65, 85/15: 0.3091 → 0.2283) | Dönüşüm grup oranına bağlıdır |
| Korelasyon, bootstrap | Kullanıcının tohum girdiği çalıştırmalar | Girilen tohum kullanılır; güven aralığı değişebilir | Yinelenebilirlik |
| Varyans analizi, t testi, Mann-Whitney, Kruskal-Wallis | Sayıya çevrilemeyen değer içeren sütun | Bu değerler uyarıyla atılır; başlıktaki n analiz edilen satır sayısıdır | Bildirilen n hesapla aynıdır |
| Tek yönlü varyans analizi | Son basamaklar | F ve p tablodaki kareler ortalamasından hesaplanır; sonuç işlemci iş parçacığı sayısına bağlı değildir | Yinelenebilirlik |
| Bağımsız t testi | Gruplardan birinde tek gözlem | Cohen d = 0.000 → diğer grubun yayılımıyla hesaplanır (örnek 1.428); tek gözlemli grubun standart sapma ve hatası "—" | Tek gözlemin yayılımı yoktur |
| Permütasyon testi | "Medyan farkı" seçeneği; sabit bağımlı değişken | Gözlenen fark ve bootstrap güven aralığı medyanlardan hesaplanır; tanımsız t "t = —" yazılır | Seçilen istatistik raporlanır |
| Tekrarlı ölçümler varyans analizi | Greenhouse-Geisser düzeltmesi | Üst satırdaki serbestlik derecesi de düzeltilmiş değerdir (örnek 3.0 → 1.55) | Uygulanan düzeltme ile aynı sd |
| Breslow-Day testi | Ortak OR 1'e yakın veri | Sayısal olarak kararlı hesap (örnek 86.60 → 11.19; 28.05 değişmez) | Sayısal duyarlık |
| Runs testi | "Kesin p" seçeneği | Karar kesin p değerine göre verilir | Seçilen yöntem |
| Düzeltilmiş z ile aykırı değer | MAD = 0 | Skorlar "—" | Ölçek sıfırken skor tanımsızdır |
| t-SNE | Büyük veri, aynı tohum | Aynı tohum aynı sonucu verir | Yinelenebilirlik |

#### Sınır durumları ve tanımlanamayan modeller

| Analiz | Hangi durumda ya da veride sonuç değişir | 3.1.0 → 3.2.0 | Gerekçe |
|---|---|---|---|
| Sağlam regresyon (MM, S, LTS ve Huber) | Gözlemlerin yarıdan fazlasında tam uyum | Tam uyum bildirilir; standart hata, t, p, güven aralığı ve Wald "—". Huber öneri 2 ölçeğiyle tam uyumda katsayılar ve not verilir | Artık ölçeği sıfırdır |
| Gizil sınıf analizi: tanımlanamayan model | Parametre sayısı verinin taşıdığı bilgiyi aşan modeller | Standart hata, VLMR, aLMR ve BLRT "—", APA kararı yok; serbestlik derecesi negatifse G² ve X² "—" | Tanımlanamayan modelde test yoktur |
| Genelleştirilmiş toplamsal model (GAM) | Düzleştiricinin doğrusala çöktüğü veri | Karşılaştırma testi "—" | İki model aynıdır |
| Bayesçi varyans analizi | Boş hücreli tasarım | Etkileşim modeli ve Bayes faktörü verilmez | Etkileşim tanımlanamaz |
| Rosner ESD ve Grubbs | Sabit sütun | Aykırı sayısı 0 → "—" | Test tanımsızdır |
| Levene testi | Bütün gruplarda değerler sabit | W ve p "—" (önceden W = 6.9e30 ve "ihlal") | Test tanımsızdır |
| Bland-Altman, çoklu atama, yanıt yüzeyi, varyans bileşenleri, lojistik regresyon, yatırım performansı | Tam uyum, sabit yanıt, tam ayrışma, sayısal taşma | Anlamsız büyük istatistik (ör. t = −4.8e15) yerine "—" ya da açık ileti | İstatistik tanımsızdır |
| Bayesçi korelasyon | Tam ilişki (r = ±1) | Yönlü Bayes faktörü ∞ ya da 0 olarak yazılır | Sınır değeri |
| Doğrusal regresyon | Sabit sonuç değişkeni | t, p ve yıldız "—"; artık testleri verilmez | Model tanımsızdır |
| Koşullu lojistik regresyon | Tam doğrusal bağımlı yordayıcılar | Açık hata verilir | Katsayılar tanımlanamaz |
| ROC analizi | Eksik satırlar çıkınca tek sınıf kalan veri | Çevrilmiş hata verilir | Eğri tanımsızdır |
| Yol analizi | Tam doğrusal bağımlı gözlenen değişkenler | Açık hata verilir (önceden SH 0, çok büyük z ve yıldız) | Kovaryans matrisi tekildir |
| Sabit sonuç değişkeni (panel ek testleri, Bayesçi aracılık, eğilim puanı) | Sonuç değişkeni sabit | Açık hata ya da SH, t, p ve GA "—" (önceden z = 10.34, t = −inf ya da sahte aracılık kanıtı) | Model tanımsızdır |
| Yarışan riskler | Sabit ortak değişken | Değişken notla çıkarılır (önceden SH ≈ 3e14) | Katsayı tanımlanamaz |
| MCD (sağlam kovaryans) | Bütün veriler; tek değişkenli veri | Ham kovaryanstaki fazladan (h−1)/h çarpanı kaldırıldı; tek değişkenle hata yerine sonuç verilir | Başvuru tanımı |
| Johansen eş bütünleşme | Tam doğrusal bağımlı seriler | Tekil matris hatası verilir | Test tanımlı değildir |
| Heckman seçim modeli ve farkların farkı | Seçim denkleminde tam ayrışma; büyük ölçekli eşdoğrusal ortak değişken | Model reddedilir ve ileti yazılır | Katsayılar tanımlanamaz |
| Turnbull sağkalım kestirimi | Son aralık | Son sağkalım değeri 0 yazılır | Kestiricinin tanımı |
| Anket çok terimli lojistik ve çapraz tablo | Tekil (kontrast) kovaryansı | Wald ve ayarlı Wald F, p "—" ve not (önceden F = 8.6e12 gibi değerler) | Tekil kovaryansta test tanımsızdır |
| Sağlam regresyon, CFA ve ölçme değişmezliği skor testi | 0.05 dışındaki anlamlılık düzeyi | Anlamlılık yıldızları seçilen düzeyi izler | Seçilen α |

#### Sınıflandırma, kalite, panel ve anket analizleri

| Analiz | Hangi durumda ya da veride sonuç değişir | 3.1.0 → 3.2.0 | Gerekçe |
|---|---|---|---|
| Makine öğrenmesi sınıflandırması | 0.5 dışında olasılık eşiği | Eşik kaydedilen tahminlere ve eğitim sonuçlarına da uygulanır (çapraz doğrulama ve permütasyon 0.5 ile, notla); ayar satırı ayarlanmış ya da erken durdurulmuş modeli yazar, başlıktaki n kullanılan satır sayısıdır | Raporlanan model ve eşik aynıdır |
| Makine öğrenmesi: kümeli bölme | Katlama (küme) sütunu seçiliyken | Eğitim/test bölmesi kümeleri bölmez; test oranı küme oranıdır. Test ölçüleri ve çapraz doğrulama katlama sayısı değişebilir (örnek 6 → 4) | Aynı küme iki tarafa düşmez |
| Çoklu atama | Pasif (türetilmiş) sütun içeren modeller | Pasif sütun bileşenlerinden sonra güncellenir; sd, R² ve D1 uyan satırlarla hesaplanır; etkileşimi yineleyen pasif terim modele girmez | Atama ile analiz tutarlılığı |
| Süreç yeterliliği | Tek yönlü şartname sınırı | CPL, CPU, PPL ve PPU için kesin güven aralığı verilir ("-" yerine; örnek PPU 0.5000, n = 30: [0.3229; 0.6729]) | Aralık hesaplanabilir |
| Ölçme sistemi analizi (Gage R&R) | Özdeş okumalar | Ayrım kategorisi sayısı +∞ yazılır (önceden 4e14) | Parça içi değişim sıfırdır |
| Pareto analizi | Eşit sayılı kategoriler | Türkçe alfabe sırası; %80 listesine giren eşit kategoriler değişebilir | Belirli sıralama kuralı |
| Taguchi analizi | Tam uyumlu veri, etkisiz faktör | Sahte F ve p yerine "—" ve uyarı | Hata varyansı sıfırdır |
| EWMA kontrol grafiği | Eşit olmayan alt grup büyüklüğü | Kesin özyinelemeli varyans; kontrol sınırları değişir | Alt grup büyüklükleri hesaba katılır |
| Topluma atfedilen risk (PAF) | Tanımlanamayan düzeltme; etken katsayısının ıraksaması; vaka-kontrolde sıfır hücre | Düzeltilmiş PAF, OR ve güven aralığı "-"; yalnız etken katsayısı ıraksar ve PAF sonlu limitse nokta kestirimi ve bootstrap aralığı kalır, OR ve delta aralığı çıkarılır; sıfır hücrede Levin ve Miettinen değerleri eşittir | Tanımlanabilen büyüklük raporlanır |
| Landmark sağkalım | Virgüllü metin olarak saklanan sayısal ortak değişken | Sayı olarak modele girer (PAF ile aynı kural) | Tek ortak değişken kuralı |
| Driscoll-Kraay standart hataları | Çözümlenemeyen zaman etiketli dengesiz panel | Dönemler etikete göre hizalanır (örnek SH 0.1627 → 0.1690) | Aynı dönem aynı etiketle eşlenir |
| Oaxaca-Blinder ayrıştırması | Açıklayıcılar arasında yakın eşdoğrusallık | Grup ortalamaları ve fark SH'si eşdoğrusallıktan bağımsız hesaplanır; SH'nin hesaplandığı (ortalanmış) tasarımın koşul sayısı 1e7'yi aşarsa bileşen SH'leri "—" ve not. Yıl gibi kaydırılmış açıklayıcılar bu nedenle "—" vermez | Sayısal duyarlık |
| Fama-MacBeth | Kayan ya da genişleyen beta, dışlanan varlık | Dışlanan varlıklar ikinci aşamadan da çıkar | İki aşama aynı varlıkları kullanır |
| Ağırlıklı çapraz tablo ve çoklu yanıt grafiği | Ağırlıklı veri; silinmiş çoklu yanıt sütunu | Ağırlıklı N her yerde aynıdır (örnek 31.4); lejanttaki n yüzde tabanıdır ve silinen sütun kümeden çıkar | Tek N tanımı |
| Ağırlıklı frekans | x, y, est, se gibi adlı sütunlar | Etiketler ve tasarım etkisi doğru yazılır | Sütun adları sonucu etkilemez |
| Anomali tespiti | Filtrelenmiş görünüm | Satır numarası filtreli görünümdeki satırdır | Gösterilen satırla eşleşir |
| Mevsimsel Mann-Kendall | Eksik dönem içeren tarihli seri | Mevsim takvim tarihinden alınır; eksik dönem uyarısı verilir | Eksik dönem mevsimleri kaydırmaz |
| Çok faktörlü tekrarlı ölçümler ve karma ANOVA, Mauchly testi | Dört ya da daha çok düzeyli denek-içi faktör | p ikinci derece yaklaşımla hesaplanır (tek faktörlü yolla aynı); örnek 0.890507 → 0.890515. Üç düzeyde değişmez | Yaygın tanımla aynıdır |
| Doğrusal regresyon | Veri sekmesinde genel ağırlık ve formda ağırlık birlikte seçili | Formdaki ağırlık önceliklidir; genel ağırlık o analizde uygulanmaz, başlıkta not edilir (önce iki ağırlık birlikte uygulanıyordu) | Öteki analizlerdeki form önceliği kuralı |
| Oaxaca-Blinder ayrıştırması | Karışık büyük/küçük harfli ya da Türkçe harfli grup ve kategori etiketleri | A/B grubu ve taban düzey harf büyüklüğü ve aksandan bağımsız alfabetik sırayla seçilir; kategorik değişkenlerin taban düzeyi çıktıda yazılır | Düzey sırası yaygın istatistik yazılımlarındaki etken sırasıyla aynıdır |
| Ağ meta-analizi, çok değişkenli meta-analiz ve meta-regresyon | Rakam ya da aksan içeren etiketler | Varsayılan başvuru düzeyi yerel alfabetik sıradaki ilk düzeydir; rakamlar karakter olarak sıralanır (T10, T2'den önce gelir) | Başvuru düzeyi yaygın uygulamayla aynıdır |
| Madde tepki kuramı, DIF | Karışık harfli ya da Türkçe harfli grup etiketleri | Başvuru ve odak grup aynı alfabetik kuralla seçilir | Aynı kural |
| Eğilim skoru dengesi | İki farklı değer alan sayısal eşdeğişken (ör. 1/2) | İkili değişken sayılır, büyük değer 1; fark oran ölçeğinde verilir, terim adı değeri yazar (female_2). Örnek: ATT en yakın komşu en büyük düzeltilmiş mutlak SMD 0.084 → 0.037. 0/1 kodlu veride sonuç aynıdır | İkili değişken için doğru denge ölçüsü |
| Madde tepki kuramı, RMSEA güven aralığı | Bütün modeller | Sınırlar N·sd ile hesaplanır (nokta kestirimi değişmez); fark beşinci ondalıktadır (0.029079 → 0.029054) | Yaygın tanımla aynıdır |

#### Tam duyarlık

Sonuç nesneleri ve tablolar artık dört ondalığa yuvarlanmış değeri değil, hesaplanan tam değeri saklar. Yuvarlama yalnız gösterimdedir; tam duyarlıklı dışa aktarım ve karşılaştırmalar yuvarlanmamış değeri kullanır. Ara hesaplar tam değerle yapıldığı için aşağıdaki çıktılarda son basamak ya da gösterim değişir.

| Analiz | 3.1.0 → 3.2.0 |
|---|---|
| ANCOVA kısmi F | 124.809 → 124.810 |
| Bootstrap güven aralığı (değişim katsayısı aralık genişliği) | 0.1467 → 0.1468 |
| Doğrulayıcı faktör analizi, MLM ölçekli değer | 0.9422235294117648 → 0.9422228893110478 |
| Cochran Q | Kesin p 0.000000 → 6.83e-12; Monte Carlo p 0.0001 → <0.0001 (karar tam değerle) |
| Permütasyon testi | p 0.0001 → <0.0001 (karar tam değerle) |
| Çapraz tablo sütun yüzdesi harf tablosu | 12.8% → 12.7% |
| Karar ağacı, gradyan artırma, naive Bayes, rastgele orman, MLP | 5 katlı çapraz doğrulama ortalaması ya da SD, son basamakta ±0.0001 |
| Karma model Wald güven aralığı alt sınırı | −1.603 → −1.602 |
| PCA (kovaryans matrisi, varsayılan dışı seçenek) | 34.9412 → 34.9413 |
| ICC, sıfır hata sınırı | Saklanan sonuç tam olarak 1 |

Kümeli anket tasarımlarında ortalama, toplam ve frekansların standart hatası, güven aralığı ve CV değeri artık sabit toplama sırasıyla hesaplanır; son basamak koşudan koşuya değişmez.

### Yeni analizler

- **Regresyon:** kesin lojistik regresyon (Exact Logistic Regression), kesik regresyon (Truncated Regression), sıfırı kesik Poisson ve negatif binom regresyonu (Zero-Truncated Count Regression), aralık sansürlü regresyon (Interval Regression).
- **Zaman serisi:** yapısal VAR (A/B ve uzun dönem kısıtları, etki-tepki ve varyans ayrıştırması), yerel izdüşümler (duruma bağlı ve araç değişkenli biçimleriyle).
- **Sağkalım:** cezalı Cox regresyonu (lasso, ridge, elastik ağ), kişi-dönem kesikli zaman sağkalımı.
- **Meta-analiz:** çok değişkenli, üç düzeyli, ağ meta-analizi ve ikili sonuç için kesin olabilirlikli meta-analiz.
- **Aykırı değer:** Tietjen-Moore testi eklendi; Rosner genelleştirilmiş ESD testine adım tablosu geldi.
- Yeni analizler örnek veri, betik (.mqs) desteği, Yardım bölümü ve analiz danışmanı önerileriyle gelir. Analiz sayısı 22 kategoride 196'dır.

### Yeni seçenekler

Hepsi varsayılan olarak kapalıdır; mevcut sonuçlar değişmez.

- Regresyon ve GLM: küme-sağlam standart hata ve Root MSE; çok terimli lojistikte sağlam kovaryans; gamma, ters Gauss ve Tweedie GLM'de vaka ağırlığı; sıfır şişirmeli ve engelli modellerde ayrı sıfır kısmı yordayıcıları; sabitsiz ridge ve lasso; kantil regresyonda iid çekirdek standart hatası; doğrusal olmayan regresyonda n = p ve n = p + 1; Hosmer-Lemeshow dış doğrulama; sağlam regresyonda yuvarlatılmış MAD sabiti (0.6745) ve Huber ölçek sabiti.
- Karma modeller ve GEE: sabit terimsiz sabit etkiler, 2. ve 3. düzey rastgele eğim, köşegen heterojen artık varyansı; GLMM'de rastgele eğim ve çaprazlanmış rastgele etkiler; GEE'de sıralı ve nominal yanıt, Fay-Graubard ve Morel küçük örneklem kovaryansları.
- Sağkalım: Cox vaka ağırlığı; Kaplan-Meier'de sıklık ağırlığı, tam sayı olmayan ağırlık (sağlam standart hata) ve giriş zamanı; yeni sağkalım analizlerinde tabaka, ağırlık ve cezasız ortak değişken.
- Zaman serisi: Yule-Walker AR, sabitsiz ARIMA, aralıklarda en çok olabilirlik σ'sı, kuramsal ACF; sabit UCM varyansları; üstel düzleştirmede çarpımsal hata ve sabit başlangıç durumları; ikinci dereceden eğilimli VAR; eğilim-döngü süzgeçlerinde evrişim ve özyinelemeli süzgeç.
- Çok değişkenli ve ölçek: SEM ve CFA'da serbest etiketli ilk yük, yardımcı değişkenler ve CFI/TLI'nin 1'de kesilmesi; açımlayıcı faktör analizinde Bartlett düzeltmesiz ki-kare; gizil sınıf analizinde gözlenen bilgi ve sandviç standart hataları; MANOVA'da Hotelling-Lawley için Pillai-Samson F yaklaşımı; PCA'da döndürülmüş kareler toplamı; MTK'da karesel integrasyon noktası sayısı; MLP'de gruplu eğitim/test bölmesi.
- Testler ve betimsel: Pearson, Spearman ve Kendall tek çalıştırmada; Mann-Whitney ve Wilcoxon'da kesin ve asimptotik p birlikte; tek oran testinde Clopper-Pearson; normallikte PPCC ve düzeltilmiş Anderson-Darling; çok değişkenli özette açıklık ile ortalama ve varyans güven aralıkları.
- Deney tasarımı ve kalite: merkez noktaları, eğrilik testi ve indirgenmiş faktöriyel model; yanıt yüzeyinde verinin tasarım biriminde kanonik analiz; süreç yeterliliğinde el kitabı CPL/CPU güven aralığı.
- Güven düzeyi: GAM, uzaysal SAC ve varyans bileşenlerinde seçilebilir güven düzeyi (varsayılan %95); açımlayıcı faktör analizi ve madde tepki kuramında RMSEA güven düzeyi (varsayılan %90).
- Meta-analiz: oran (PFT) ve ön-son (SMCR, SMCC) etki büyüklükleri, huni grafiğinde Egger çizgisi ve gölgeli bölge.
- Yeni çıktılar: gizil sınıf ve gizil profil analizinde bootstrap olabilirlik oranı testi sürerken tekrar sayısı ve tahmini kalan süre gösterilir; yapısal VAR'da varyans ayrıştırması bütün ufuklar için metne ve tabloya eklendi.

### Düzeltmeler, uyarılar ve iletiler

- Ham hata veren durumlar giderildi: bir değerlendiricinin tam örneği olmadığı öznitelik uyum analizi; kimlik sütunlu ve k en yakın komşu ağırlıklı Moran I ve SAC; aynı sütunun iki role seçilmesi (doğrusal olmayan regresyon, zamana bağlı Cox, aralık sansürü).
- Doğrulayıcı faktör analizinde örnek veri yüklenince Çalıştır düğmesi pasif kalıyordu; düğme artık seçili faktörlere ve faktör sayısına göre açılır (faktör başına en az 2 gösterge, tek faktörde 3).
- Ridge ve lasso ikili hedefte metin etiketlerini kabul eder; satır sayısı yetmezse açık ileti yazar.
- Aracılık analizlerinde X ve ortak değişken listeleri 0/1 sütunlarını da sunar.
- Zamana bağlı Cox atılan satırları ve ilk ya da son aralıkları, yarışan riskler atlanan Fine-Gray modelini bildirir.
- Mevsimsel ARIMA sınır uyarısı her çarpanı ayrı denetler; iç boşluklu seride hesaplanmayan ölçüler ve ETS otomatik yönteminde uygulanmayan eğilim türü yazılır; GARCH özeti iki artık testini birlikte yansıtır.
- Yanıt yüzeyinde durağan nokta yoksa bu belirtilir; Bayesçi korelasyonda çok küçük BF bilimsel gösterimle yazılır; Bayesçi analizlerde yordayıcı sayısı sabit terimi saymaz; toplamsal etkileşimde tanımsız S değeri "-" ile gösterilir; kümesiz anket regresyonunda örnekleme birimi satırı belirtilir.
- Çapraz karma modelde ML/REML ve serbestlik derecesi başlıkları, Greenhouse-Geisser uygulanınca küresellik uyarısı, Wilcoxon Hodges-Lehmann etiketi, kNN, Tobit, uzaysal ve etkileşim notları ile Türkçe ekler düzeltildi.

Analizlere göre diğer düzeltmeler:

- **p gösterimi ve dışa aktarım:** çok küçük p değerleri tablo ve metinde "<0.0001" yazılır, "0.0" ya da "0.000" görünmez (araç değişkenli regresyon, çoklu atama, panel, parametrik sağkalım, yol analizi, PLS-SEM, sağlam yöntemler, SEM, uzaysal hata ve gecikme modelleri dahil). HTML, Word ve PDF dışa aktarımında küçük p ve ondalık basamaklar doğrudur; CSV ve Excel tam duyarlıklı değer yazar; "-0.0" yazılmaz. ROC eşitlik notunda sonsuz eşik sözle belirtilir.
- **Doğrusal olmayan regresyon:** doğru çözümde yersiz "pozitif tanımlı değil" ya da eyer noktası uyarısı çıkmaz; kestirim ve standart hata değişmez.
- **Doğrusal regresyon:** basamak kaybı uyarısı yalnız gerçekten kayıp olan verilerde çıkar; doğru hane tahmini her katsayının hatasını doğrudan ölçer, büyük sabit kaydırmalı yanıtta da kaybı gösterir; katsayılar değişmez.
- **Bayesçi korelasyon:** yöntem metni kullanılan κ değerini yazar.
- **Aykırı değer ve anomali:** anomali metnine ESD adım tablosu eklendi; ESD için küçük örneklem ve "yarıdan fazla aykırı" uyarıları verilir.
- **Uzaysal analiz:** Moran sabit seri iletisi eşiği doğru yazar.
- **Testler:** Cochran Q p etiketleri, McNemar güven aralığı notu; tek örneklem t testinde sütunlar ve toplu hipotezde çözümlenemeyen değişkenler sessizce düşmez, listelenir.
- **Boyut indirgeme:** t-SNE ve UMAP gürültü payı cümlesi düzeltildi; PCA tekil matris uyarısı gerçek en küçük özdeğeri yazar.
- **Ridge ve lasso:** başlık, çapraz doğrulamayla seçilen α değerini yazar.
- **Veri yükleme:** "310.20" ve "310.2" gibi sayıya çevrilince birleşen kodlar yükleme raporunda listelenir.

- **Sınır uyarıları:** sayım regresyonu ve göreli riskte tek gözlemli düzey ya da tek olayda yarı ayrışma uyarısı verilir (sayılar aynı); düzenlileştirilmiş regresyonda sıralı veride karıştırmasız ardışık katlar ve sıralı yanıtta k katlı çapraz doğrulama uyarısı verilir.
- **Etiket ve notlar:** iki yönlü varyans analizi üst bloğunda yıldız düzeyi doğru; Wilcoxon bölünmüş z notunda T⁺ doğru; probit sınıflandırma başlığı seçilen kesimi yazar; logit dışı sıralı bağlarda paralellik başlıkları doğru; aralık sansürlü AFT'de p "<0.0001"; tamsayı tarih sütunu değer olarak gösterilir; karmaşık örneklem Cox jackknife dipnotu, anomali yardım metni ve iki mevsim gücü ölçüsü notu düzeltildi; ICC'de %95 dışı düzey ya da ρ0 > 0 için not eklendi.
- **Girişler:** planlı kontrast kesirli katsayı (−1/3) kabul eder; HDBSCAN'de kullanılmayan eps kutusu kapalıdır; tohum alanları ilgili seçenek açılınca etkinleşir; makine öğrenmesi olasılık eşiği ipucu eşiğin uygulandığı bütün çıktıları yazar.
- **Metin:** "p = <0.0001", "-0.0000", "nan" ve liste gösterimleri sonuç metninden temizlendi; tek değerli sütun başlıkta not edilir.

- **Yerel izdüşümler ve ağ meta-analizi:** küçük örneklem uyarısı artık serbestlik derecesine (gözlem sayısı eksi katsayı sayısı) bakar; sıfır hücre iletisi eklenen 0.5 olaysız gözlemi de yazar.
- **İletiler ve örnekler:** sıfırı kesik sayım regresyonunda kesirli değer iletisi pozitif tamsayı ister; aracılık analizinin örnek verisi uyarısız yüklenir; koordinatlı örnek verilerde yüklemede koordinat sistemi sorulmaz.
- **Ayarlar ve uyarılar:** yaklaşık 25 formda o durumda etkisi olmayan ayarlar devre dışı görünür; çoklu karşılaştırmada atılan satır sayısı, çoklu yanıt tablolarında boş vakalar ve birikimli meta-analizde eşit sıralama değerleri için uyarı verilir; faktöriyel tasarımda metin düzeyli etkenler çözümlenir; sayımlar tam sayı olarak gösterilir; olabilirlik oranı testlerinde çok küçük p "p < 1e-300" biçiminde yazılır; Fama-MacBeth tabloları varlık tablosu ayarını izler.

### Örnek veri ve yardım

- Yeni analizlerin örnek veri dosyaları eklendi.
- Örnek ayarları: varyans bileşenleri örneğinde olabilirlik oranı testi açık gelir; korelasyon örnekleri varsayılan güven aralığını kullanır; sağkalım örnekleri düzey sırasını ve ayarlarını yükler.
- Yardım belgesine yeni analiz ve seçeneklerin bölümleri ile daha önce bölümü olmayan on üç analizin açıklaması eklendi; başlıklar menü adlarıyla aynıdır (Türkçe, İngilizce, İspanyolca).

### Sürüm kapısı

- Dayanıklılık turu: son kodda 196 analizde yaklaşık 59 000 çalıştırma (önceki turla birlikte 107 000'den fazla) (bozuk, eksik ve küçük veri, seçenek çiftleri, değişmezlik denetimi); ham hata sayısı 5'ten 0'a indi. Bellek yetmezliği ve kestirim hataları artık çevrilmiş uyarı verir; çoklu atamada MCAR notu seçilen anlamlılık düzeyini yazar.
- Tam test takımı: 1084 test dosyası geçti.
- Bağımsız okur denetimi: yeni on üç analiz ile bu sürümde değişen analizlerin bütün çıktıları kodu yazmamış bir denetçi tarafından satır satır okundu ve başvuru hesaplarıyla sınandı; bulunan kusurlar bu sürümde giderildi.
- Uzman soru bankası: sertifika sorularının hazırlanması sırasında bildirilen 222 kaydın tamamı yeniden sınandı; gerçek kusur olan 176 kayıt bu sürümde düzeltildi.
- Uluslararası başvuru veri setleriyle karşılaştırma: geliştirme kümesinde geçen eşleme 133'ten 138'e, ayrılmış kümede 38'den 39'a çıktı; hiçbir eşleme kötüleşmedi.
- NIST StRD doğrulama protokolü son kodda yeniden çalıştırıldı: hiçbir sınıf kötüleşmedi, hiçbir doğru hane (LRE) düşmedi; doğrusal olmayan regresyonda doğru çözümlerdeki yersiz eyer noktası uyarısı kalktı; Wampler4 doğru hane tahmini gerçek değeri (8.30) verir ve uyarır.
- Gerçek örnek uygulaması: Başvuru Kitabı'nın bütün bölüm örnekleri son kodda arayüzden yeniden çalıştırıldı ve 178 bağımsız başvuru hesabı betiği hatasız tamamlandı; kitap bu sürümün çıktılarıyla güncellendi.

---

## [3.1.0] — Aralık 2026 · **Veri Seçimi ve Doğruluk Sürümü**

> "Çalışmadan, yorulmadan, üretmeden rahat yaşamak isteyen toplumlar; önce haysiyetlerini sonra hürriyetlerini ve daha sonra da istiklal ve istikballerini kaybetmeye mahkûmdurlar."
> — Mustafa Kemal Atatürk

> "Las sociedades que quieren vivir cómodamente sin trabajar, sin cansarse y sin producir están condenadas a perder primero su dignidad, luego su libertad y después su independencia y su porvenir."
> — Mustafa Kemal Atatürk

MerQur 3.1.0, 3.0.0 sonrasında yapılan doğrulama taramalarının bulgularını tek sürümde toplar: yanlış ya da eksik çıkan sayılar düzeltildi, sınır durumlarına açık uyarılar ve çevrilmiş iletiler eklendi, yakınsama ölçütleri sıkılaştırıldı. Yeni olarak vaka seçimi (filtre), genel veri ağırlığı ve gruplara bölme eklendi; birçok analize küçük seçenekler geldi. Sonucu değişen durumlar aşağıdaki tabloda gösterilir.

### Sonucu değişen analizler

Aşağıdaki durumlar dışında sonuçlar 3.0.0 ile aynıdır. Yeni seçenekler (varsayılan kapalı) tabloya girmez.

| Analiz | Hangi durumda sonuç değişir | Önce (3.0.0) → sonra (3.1.0) örnek | Gerekçe |
|---|---|---|---|
| Doğrusal regresyon | Gözlem tam uyuyorsa (artık varyansı ≈ 0) | t ≈ 1e15, p = 0, F ≈ 1e31 → t, p, F ve F-p "—" (tanımsız); katsayı ve R² aynı | Sıfır artıkta test istatistiği tanımsızdır; yaygın başvuru yazılımlarının tanımı |
| Eğilim ve eş bütünleşme | Tam uyumlu artık | ADF sayısal gürültü → tanımsız | Aynı gerekçe |
| Betimsel istatistik | sd < 3e-6 olan veri | Çarpıklık ve basıklık 0 → gerçek G1 ve G2 | Merkezle-ölçekle; başvuru yazılımlarının yanlılığı düzeltilmiş tanımı |
| Pearson korelasyonu | 1e12 kaydırmalı veri | r'nin göreli hatası ≈ 6e-7 → < 1e-9 | Önce merkezleyen iki geçişli hesap |
| Yanıt yüzeyi | Kötü koşullu ham tasarım | SE(Kesişim) 4.6e5, SE(b) = nan ve 192.7 → 1.570e6, 441.4, 626.0 | Kovaryans QR ayrışımından hesaplanır, 60 haneli başvuru hesabıyla bire bir |
| İki yönlü sabit etkili panel | Bağlantısız panel (iki ayrık blok, N = 24) | df = N − n_u − n_t + 1 − k → N − rank(FE) − k | Başvuru yazılımının doğrusal model df tanımı; bağlı ve dengeli panelde değişmez |
| Medyan ve kantil regresyon | Tekil olmayan en iyi çözüm kümesi | Eğim satır sırasına bağlıydı → sıradan bağımsız (örnekte 3.5, −0.667); kontrol kaybı aynı | Çözüm kümesinin orta noktası raporlanır, notla belirtilir |
| Düzenlileştirilmiş GLM | Metin etiketli iki düzeyli hedef | Satırlar düşüyor ya da hata → çalışır, olay = ikinci düzey | Başvuru yazılımının düzey sırası kuralı |
| Çok yanıtlı değişken çaprazı (ÇY × kategorik, ÇY × ÇY) | Eksik hücreli ikili küme | Eksik "seçilmedi" sayılıyordu (χ² 14.82) → tam vaka varsayılan (χ² 11.24); "sıfır say" seçeneği | Başvuru yazılımının çok yanıtlı sınaması; test tabanı ve n çıktıya yazılır |
| ANCOVA Tip I | Kovaryatlı model | Terim sırası faktör önce → kovaryat önce (örnekte F = 2.207, p = 0.1468) | Etiket "önce kovaryat" der; ardışık SS tanımı |
| İkili sonuç (olay kodu) | Sayısal kod {1, 3} ya da {1, 5} | Olay küçük kod → büyük kod (uyarılı) | 0/1 mantığının genellemesi; {0, 1}, {1, 2} ve metin etiketleri değişmez |
| ROC ve sınıflandırma | n < 10 | Reddedilirdi → çalışır (uyarılı) | Alt sınır n ≥ 3 |
| LR+ ve LR− | Tek referans sınıfı | ∞ → tanımsız (NaN) | Özgüllük tanımsızsa oran tanımsızdır |
| Cochran Q | Monte Carlo ya da kesin p seçiliyse | p_value asimptotikti → seçilen yöntemin p'si | Seçilen yöntem tutarlılığı |
| Çapraz tablo | Kenar toplam yüzdesi | Yuvarlanmış hücrelerin toplamı → ham sayıdan | Hesap ham sayıyla yapılır |
| Anket etki alanı | Sayısal sütunda alan değeri "1" | Eşleşmezdi ("1.0" çalışırdı) → eşleşir | Değer sütun türüne göre çözülür |
| Yaş standardizasyonu | Sıfır olaylı grup | Oran oranı tanımsız → 0 (güven aralığı ve p NaN, uyarı) | Paydası sıfır olmayan oran yazılır |
| Tablo 1 ve minimizasyon | Sayısal kodlu düzeyler | Düzey sırası 1, 10, 2 → 1, 2, 10 | Doğal düzey sırası |
| Doğrusal regresyon dışa aktarımı, betimsel ve tek yönlü ANOVA tablo sayfası | Tam duyarlıklı dışa aktarım | Yuvarlanmış metin → tam duyarlıklı değer (0 ULP); ekran aynı | Tablo sayfası ile tam duyarlıklı dışa aktarım aynı değerleri taşır |
| GAM | Varsayılan düzgünleştirme | Sabit λ = 0.6 (ya da GCV) → REML (sin(x) + gürültü, n = 150: λ 0.6 → 0.1651, edf 5.832 → 6.875) | Başvuru yazılımının varsayılanı; sabit λ seçilebilir. log λ aralığı [−12, 20] → [−16, 24] genişletildi |
| DBSCAN | eps ≤ 0.011 | Sessizce "otomatik" sayılırdı → otomatik ayrı onay kutusu | Küçük eps kullanıcıya aittir |
| Poisson ve negatif binom GLM, Varimax, Cox (Efron), olasılık modelleri (probit, logit, tobit) | Yakınsama ölçütü | Göreli ≈ 1e-6 ile 1e-7 düzeyinde değişim (tolerans 1e-8 → 1e-12; Cox adım 0.95 → 1.0) | Başvuru yazılımının sıkı ölçütüyle uyum |
| SAC (uzaysal gecikme + hata) | Yakın-tam uyum | 1e-12·TSS altında reddedilirdi → 1e-20·TSS; sonuç verir | Kapı gevşetildi |
| Küresel Moran I | Sabit benzeri seri | Yuvarlama artığıyla sonlu z ve p → tanımsız | Göreli tolerans |
| Cox (frailty ve marjinal) | Sabit kalan tek kovaryat | Hata → terim NA, uyarıyla devam (başka kovaryat varsa) | Başvuru yazılımı terimi NA bırakıp sürdürür |
| İç içe LMM | n < 30; çoklu karşılaştırma yönü | Hata → uyarı; ikili fark yönü alfabetik → doğal sıra (EMM bloğuyla aynı) | Tutarlılık |
| Çok sınıflı lojistik | Boş modelin log-olabilirliği 0 | Pseudo-R² 0.0 → tanımsız | Tanımsız değer sıfır yazılmaz |
| Doğrulayıcı faktör analizi | n < 200 | Tek başlangıç → çoklu başlangıç, en yüksek olabilirlikli çözüm | Yerel çözümden kaçınma |
| PCA ve Bartlett | Tekil korelasyon matrisi | Hata ile durma; uydurma χ² = 31890.8 → özdeğerler + uyarı; Bartlett ve KMO NaN | Tanımsız değer uydurulmaz |
| CART çapraz doğrulama | cp = 0 ve NaN kat | "nan (±nan)" → geçerli katlardan ortalama + uyarı; etiket gerçek kat düzenini yazar (50-katlı yerine 5-katlı × 10 tekrar) | Etiket gerçek tasarımı yazar |
| Granger ve Toda-Yamamoto | Seri ortasında eksik değer ya da satırı olmayan ay | Hata ya da sıkışmış gecikme → takvim pencereli sonuç (örnekte N = 76, F = 16.3855, p = 1.41e-06); iki değişkenli sistemde yinelenen satırlar atlanır | Başvuru yazılımının eksik gözlem tanımı |
| ARIMA ve ETS | Satırı olmayan aylar | Sıkıştırılmış seride AR(1) sıfıra yanlı → takvim ızgarası (örnekte φ = 0.6861, logL = −150.4045) | Eksik dönem eksik gözlem sayılır |
| ARIMA (en çok olabilirlik) | Düz olabilirlik yüzeyi | Örnekte ma.L1 0.248643 → 0.248535 (başvuru 0.248557); ≈ 1e-4 kayma | BFGS + sıkı son cila |
| Birim kök (ADF) | Kritik değerler | Asimptotik (−2.86 vb.) → sonlu örneklem tepki yüzeyi (T = 100: −3.4975 / −2.8909 / −2.5824) | Sonlu örneklem kritik değeri |
| Zaman serisi ADF ve Phillips-Perron | Varsayılan p değeri | Asimptotik yaklaşık yüzey → MacKinnon (1996) sonlu örneklem dağılımı (sabitli, τ = −2.90, T = 24: p 0.0453 → 0.0601) | p, yazdırılan sonlu örneklem kritik değerleriyle aynı kararı verir; küçük örneklemde I. tip hata nominale iner |
| Yayılım (GFEVD) | Bootstrap güven aralığı | Ham yüzdelik → yanlılık düzeltmeli yüzdelik (nokta tahmin aralığın içinde kalır) | Yöntem notu çıktıda |
| Risk, performans ve portföy | Toplam kayıp (R = −1) | Reddedilirdi → kabul (yalnız R < −1 reddedilir) | −%100 getiri geçerlidir |
| ACF | n = 3 | Reddedilirdi → r(1) = −0.5, r(2) = 0 (güven aralığı ve Ljung-Box kapalı) | 2 ≤ n < 10 için nokta tahmini |
| Weibull güvenilirlik | 2 arıza | "En az 3 arıza" hatası → kestirim (μ = 5.37554187, σ = 1.18652658) | Başvuru yazılımı 2 arızayla kestirir |
| Veri yükleme (csv) | İlk 50 KB saf ASCII sonra UTF-8 bayt; saf ASCII dosya | Hata ya da sayısal sütun metin ("utf-7" sanılırdı) → doğru okunur | Önce tüm dosyada UTF-8 ve ASCII denenir |
| Betik yeniden oynatma | Tablo karması eşit, metin sayıları farklı | "Aynı" → "farklı" | Tablo ve metin sayıları birlikte karşılaştırılır |
| Değişken listesine bağlı sayısal sütunlar (birim kök, Granger, GARCH, sağlam regresyon, eşitsizlik, eğilim, Oaxaca) | Binlik ayırıcılı ya da virgüllü ondalıklı metin hücresi | "3.601,31" gibi hücre düşerdi → sayı okunur (eşitsizlik örneğinde n 597 → 600, GARCH 367 → 400); dönüşüm çıktıya not olarak yazılır | Ortak sayı okuma kuralı: ondalık nokta, binlik virgül |
| Veri yükleme (csv, xlsx metin hücresi) | "1,234" gibi belirsiz hücre | Ondalık 1.234 → binlik 1234; dosyada açık ondalık virgül ("0,5") varsa ondalık okunur; "1,234.5" artık sayı | Aynı kural; yükleme günlüğüne not düşülür |
| k-ortalamalar (Gap istatistiği) | Küme sayısı seçimi | Başlangıç sayısı 10 → 25 | Yerel çözüme düşme olasılığı azalır |
| Betimsel istatistik | Tek gözlem (ör. filtre sonrası) | Ortalama, ortanca, en küçük, en büyük "—" → değer yazılır; sd, varyans ve güven aralığı tanımsız kalır | Konum ölçüleri tek gözlemde tanımlıdır |
| Uyum iyiliği | Kesirli ağırlık | APA satırında ve yorumda N aşağı kesilirdi (41.804 → 41) → yuvarlanır (42) | Bağımsızlık ki-karesiyle aynı gösterim |
| Koşullu lojit örnek verileri | 9 örnek dosya | Tam ayrışma (β, SE, p NaN) → ayrışma yok (örn. duration_month β = −0.55) | Örnek verinin seçim sonucu yeniden üretildi |
| Probit regresyon | İkili probit modeli (her veri) | SH 0.852593, 0.081582, 0.161123 → 0.829913, 0.079498, 0.163220; z, p, güven aralığı, marjinal etki SH ve ED/LD sınırları buna göre değişir; katsayı ve log-olabilirlik aynı | Standart hata beklenen (Fisher) bilgi matrisinden hesaplanır; genelleştirilmiş doğrusal model başvuru tanımı. Gözlenen bilgi kullanan yazılımlarla küçük fark beklenir |
| Doğrusal regresyon | Sabitsiz model ve kategorik yordayıcı | İlk faktörün referans düzeyi düşüyordu (f[b] 1.4809, f[c] −0.9029, F(3, 87) = 1139.23) → bütün düzeyler (f[a] 2.1843, f[b] 3.3151, f[c] 0.9728, F(4, 86) = 977.88) | Sabit terimi olmayan modelde ilk faktör bütün düzeyleriyle kodlanır; başvuru yazılımlarının tasarım matrisi |
| Doğrusal ve lojistik regresyon, gamma / ters Gauss / Tweedie GLM | Ana etkisi modelde olmayan kategorik etkileşim (ör. y ~ z + f:x, x yok; f:g) ya da üçlü "a*b*c" | f:x için referans dışı eğimler → her düzeye bir eğim (R² 0.3750 → 0.6224, F(3, 86) = 17.20 → F(4, 85) = 35.03); "a*b*c" artık ikili etkileşimleri de içerir | Bir faktör, çıkarılınca kalan terim modelde yoksa bütün düzeyleriyle kodlanır; başvuru yazılımlarının tasarım matrisi |
| Doğrusal ve lojistik regresyon (adımsal seçim, bloklar) | Etkileşimli modelde ileri, geri ya da adımsal seçim; lojistikte bir ara modeli ya da bloğu etkileşimi ana etkisiz bırakan tasarım | Etkileşim, ana etkileri modele girmeden seçilebiliyor, ana etki etkileşim modeldeyken çıkarılabiliyordu → seçim yolu ve son model değişebilir; lojistikte ara adım istatistikleri ve blok −2LL, χ², sd o modelin kendi kodlamasıyla hesaplanır | Adaylar marjinallik kuralına uyar ve her aday model kendi tasarım matrisiyle yeniden uydurulur; başvuru yazılımlarının davranışı |

### Yeni özellikler

- Sütun başlığı menüsünde ölçme düzeyi (nominal, sıralı, ölçek); sıralı metin sütunlarının düzey sırası, sıralı kategori isteyen analizlerde kullanılır ve projeye kaydedilir.
- Boşlukla (bölünmez ve dar bölünmez boşluk dahil) binlik ayrılmış sayılar ("1 234,5") sütun tümüyle tutarlıysa sayı olarak okunur.
- **Vaka seçimi (filtre):** Veri sekmesinde "Vaka Seç": Değişken Hesapla motoruyla yazılan koşul, satır aralığı ya da tohumlu rastgele örneklem (yüzde ya da n). Satırlar silinmez; seçilmeyenler tabloda soluk görünür; sonucu NA olan satırlar dışarıda kalır. Etkin filtre durum çubuğunda ve her çıktının başında yazılır; proje dosyası, betik (.mqs) ve geri alma ile uyumludur. Harita sekmesi de filtreyi uygular. Genel ağırlık, ağırlıklı biçimi tanımlı harita yöntemlerinde uygulanır; gruplara bölme haritalarda uygulanmaz ve bunlar sonuç penceresinde yazılır.
- **Genel veri ağırlığı:** Sütun başlığından ağırlık sütunu işaretlenir. Betimsel istatistik, frekans, çapraz tablo ve ki-kare, t-testleri, tek ve iki yönlü ANOVA, korelasyon, doğrusal regresyon, lojistik, probit, sayım (Poisson ve negatif binom), sıralı ve çok kategorili lojistik regresyon ile Cronbach alfa desteklenir; sonuç, satırı ağırlık kadar yinelemekle aynıdır. Ağırlığı eksik, negatif ya da sıfır olan satır çıkarılır ve sayısı yazılır; desteklemeyen analiz açık ileti verir. Tamsayı ağırlık tüm bu analizlerde işlenir. Kesirli ağırlık betimsel istatistik, t-testleri, tek ve iki yönlü ANOVA, Pearson korelasyonu, Cronbach alfa, doğrusal regresyon, lojistik, probit, sayım, sıralı ve çok kategorili modeller, çapraz tablo, ki-kare ve uyum iyiliğinde işlenir ve çıktıya uyarı yazılır; Spearman ve Kendall kesirli ağırlıkta gerekçeli ileti verir. Tamsayı ağırlıkta post hoc, grafik, bootstrap, çarpıklık ve basıklık dâhil bütün çıktı yinelenmiş veriyle aynıdır (bootstrap ağırlık kadar çoğaltılmış veriden örnekler). Kesirli ağırlıkta post hoc ağırlıklı doğrusal modelle hesaplanır (Tukey HSD, Bonferroni, Šidák, Scheffé, LSD; tek yönlü analizde Dunnett); Games-Howell, Tamhane T2, Dunnett T3, Duncan, SNK, REGWQ, GT2 ve Gabriel'in ağırlıklı karşılığı olmadığından gerekçeli ileti yazılır. Grafikler ağırlıklıdır (Q-Q grafiği ağırlıklı gözlem için tanımsız olduğundan çizilmez; iki yönlü ANOVA artık Q-Q grafiği √w·artık ile çizilir). Çarpıklık ve basıklık ağırlıklı momentlerden, örneklem büyüklüğü olarak ağırlık toplamıyla hesaplanır. Bootstrap satırları ağırlıkla orantılı olasılıkla, satır sayısı kadar yeniden örnekler; aynı tohum aynı sonucu verir ve yüzdelik aralığı verilir (BCa verilmez). Kesirli ağırlıkta etki büyüklükleri, kontrastlar ve kestirilmiş marjinal ortalamalar ağırlıklı doğrusal modelden; t-testleri (eşit ve eşit olmayan varyans, tek yönlü, eşdeğerlik, bootstrap) ağırlıklı ortalama ve varyanstan; yüzdelikler kümülatif ağırlıktan, sağlam ölçüler (MAD, IQR, Huber M) ağırlıklı kantil ve yinelemeli ağırlıklandırmadan hesaplanır; çok değişkenli özet aynı sütunları ağırlıklı verir. Otomatik varyans seçiminde bağımsız örneklem t-testi Welch ile yapılır. Tanımlı bir ağırlıklı karşılığı olmadığı için gerekçesiyle hesaplanmayanlar: normallik ve varyans türdeşliği testleri, Welch ve Brown-Forsythe ANOVA, Welch kontrastı, kırpılmış ve Winsorize ortalama, Friedman χ² ve Cochran Q. Haritalarda yoğunluk (KDE), altıgen sayım, DBSCAN ve altıgen toplulaştırmalı sıcak nokta analizi genel ağırlığı uygular; nokta değerleri üzerindeki Moran I ve Gi*, Kriging ve nokta örüntüsü analizi uygulamaz ve nedenini yazar. Kesirli ağırlıkta çapraz doğrulamayla bant genişliği seçimi, HDBSCAN ve OPTICS gerekçeli ileti verir. Lojistik, probit, sayım, sıralı ve çok kategorili modellerde kesirli ağırlık olabilirliğin önsel ağırlığıdır: log-olabilirlik Σw·ℓ, standart hatalar model temellidir, BIC ve serbestlik dereceleri satır sayısını kullanır; probit standart hataları beklenen bilgiden gelir, lojistik modelin AIC değeri ağırlıklı log-olabilirlikle hesaplanır. Ağırlıklı başarı sayıları tam sayı değilse uyarı yazılır. Hosmer-Lemeshow ve Vuong testleri gerekçesi yazılarak hesaplanmaz. Ağırlık tahmini yapılan ya da sabitsiz doğrusal regresyon; değişken seçimi, bloklar, tüm alt kümeler, sıfırıncı derece, kısmi ve yarı kısmi korelasyonlar ve etkili gözlem tanılarıyla birlikte kullanılabilir; ağırlık tahmininde üs, bütün aday yordayıcılarla bir kez tahmin edilir.
- **Gruplara böl:** Analiz, seçilen sütunun her düzeyi için ayrı çalıştırılır; sıra filtre, bölme, ağırlıktır. Boş gruplar atlanır ve yazılır; kart başlığı grubu gösterir.
- **Eksik değer kodları:** Sütun sağ tık menüsünden kullanıcı tanımlı eksik değer kodu (99, −9); kodlu hücreler turuncu görünür.
- **Koordinatlar ve harita verisi:** Projeksiyonlu koordinat algılanır ve EPSG adayları sunulur; sütun enlem, boylam, X ya da Y olarak işaretlenebilir; GeoPackage ve GeoJSON tablo olarak açılır (çok katmanlıysa katman seçilir; ağırlık merkezi isteğe bağlı).
- **Word çıktısı:** Sonuç kartı .docx olarak kaydedilir.
- **Değişken Hesapla:** mod, %, %%, sin, cos, tan (radyan) ve sütun istatistikleri (col_mean, col_sd, col_min, col_max).
- **Düzey seçiciler:** Olay, referans düzey ve sıra alanları serbest metin yerine sütundaki düzeylerden seçilir.
- **Atanmış değer işareti:** Eksik değer atamada isteğe bağlı `<ad>_imputed` sütunu, hangi hücrenin atandığını gösterir.
- **Yeni denetim uyarıları:** Chow kırılma testi artıklarda birinci dereceden özilinti anlamlıysa (Breusch-Godfrey) uyarır. Doğrulayıcı faktör analizi küçük örneklemde (n ≤ 50) ya da uygunsuz çözümde ek başlangıçlarla daha düşük bir en küçük bulunursa uyarır. Metrik çok boyutlu ölçekleme 10 rastgele başlangıçla denetlenir; daha düşük Stress-1 bulunursa uyarır. k-ortalamalar sonucuna z-standartlaştırmanın değişkenlere eşit ağırlık verdiğini belirten not eklendi. Varsayılan sonuçlar değişmez.
- **Diğer yeni seçenekler:** Açımlayıcı faktör analizinde yakınsama toleransı; doğrusal olmayan regresyonda tolerans, en çok değerlendirme, yöntem, çoklu başlangıç ve tohum; doğrusal regresyonda polinom terimlerini merkezleyip ölçekleme (varsayılan kapalı); GARCH ve ARIMA'da sabit parametre; ETS'de koşullu SSE başlangıcı.

### Yanlış sayı düzeltmeleri

- İki düzenleyicili koşullu süreç: koşullu dolaylı etki farkında Z1; Z2 verilmediğinde öteki düzenleyici sessizce 0 alınıyordu; artık ortalamasında tutulur ve karşılaştırılan değerlerle birlikte yazılır.
- Kullanıcı bulguları: sabit hedefle doğrusal regresyonda AIC, BIC ve AICc "—" yazılır (yuvarlama gürültüsü değeri değil); lojistik regresyonda tam ayrışma ya da yakınsamama varken özet başlığında McFadden R², LR χ², p, AIC ve BIC tanımsızdır; sabit terimsiz modelde R² APA satırında, künyede ve başlıkta "merkezlenmemiş" diye etiketlenir ve uyarı verilir; değişkenliği sıfır olan sütunda z-skor, min-max, sağlam ölçekleme, Box-Cox ve Yeo-Johnson boş sütun açmaz, çevrilmiş uyarı verir; dosyaya bağlı olmayan veriyle betik adımı başarısız olursa nedeni günlüğe yazılır ve kaydederken uyarılır; veri kaybı %0 iken pencere başlığı "Az Gözlem Uyarısı"dır.
- Betimsel çarpıklık ve basıklık, Pearson matrisi, yanıt yüzeyi SE, iki yönlü panel df, ANCOVA Tip I sırası, çok yanıtlı çapraz tablo tabanı ve tam uyumlu regresyonda tanımsız t, p, F (tablodaki durumlar).
- Karışıklık matrisi ve aracılık sonuçları tam duyarlıkla saklanır; betimsel Min ve Maks en az 4 ondalıkla yazılır; ANOVA artık SD sonuç nesnesinde bulunur.
- İkili sonuçta {1, 3} ve {1, 5} kodlarında olay büyük koddur.
- Çapraz tabloda kenar toplam yüzdesi, Cochran Q p'si ve anket alan değeri eşleşmesi düzeltildi.
- Karışıklık matrisinde Wilson güven aralığına süreklilik düzeltmesi seçeneği eklendi; oran karşılaştırmada bir grupta sıfır olay varken oran yazılır.
- Takvimde boş aylar Granger, Toda-Yamamoto, ARIMA, ETS, VAR ve eş bütünleşmede ayrı ele alınır.
- İç içe LMM'de ikili farkların yönü EMM bloğuyla aynıdır; GFEVD güven aralığı nokta tahmini içerir.

### Uyarılar ve iletiler

- Verideki sonsuz değerler (±inf, ör. sıfırın logaritması) artık analizlerde eksik sayılır ve hangi sütunda kaç değer olduğu sonuç metninde yazılır. Betimsel istatistikte böyle bir sütun hata veriyordu.
- p değeri ya da güven aralığı hesaplanamadığında (NaN) karar satırları artık "anlamlı değil", "H0 reddedilemez" ya da "varsayım sağlandı" yazmaz; "—" ya da "karar verilemez" yazar (aracılık, meta-analiz, sağkalım, karma modeller, nedensellik, panel birim kök, zaman serisi, varsayım satırları, GWR ve diğerleri).
- Doğrusal regresyonda QR toleransıyla atılan sütun sınıra yakınsa (artık oranı 1e-10 ile tolerans arası) özel uyarı; kestirimin güvenilir hane sayısı 8.5'in altına düşerse hane kaybı uyarısı; ham tasarımın koşul sayısı da yazılır.
- Doğrusal olmayan regresyonda yakınsama sonrası Hessian pozitif tanımlı değilse uyarı.
- MANOVA'da hata SSCP sırası bağımlı değişken sayısından küçükse, bölünmüş parselde varyans bileşeni sınırdaysa, probit'te kontrol sayısı 0 iken, KNN'de tanımsız F1'li sınıf varken, çok sınıflı lojistik ve Cox'ta sabit kovaryatta, aracılık bootstrap'inde geçersiz örnek varken, GWR'de AICc farkı 2'den küçük rakip bant tepesi varken uyarı verilir.
- Eşli t, Friedman ve Wilcoxon işaretli sıra testlerinde eksik değer nedeniyle atılan denek sayısı yazılır; RR'de sıfır varyanslı kovaryat için açık uyarı; Hosmer-Lemeshow'da beklenen < 5 uyarısı.
- Kaynaksız eşikler (Oaxaca delta, Cornish-Fisher alt sınırı) değişmedi; çevrilmiş uyarı eklendi.
- Weibull'da 2 arıza ile kestirim çok geniş aralık verebilir; Rasch CML'de uygulanmayan kişi kestirimi seçenekleri ve Bayes çıktısında yöntem adı açıkça yazılır.
- Sınır durumu retleri (göreli risk, Moran) çevrilmiş ve açıklayıcıdır.

### Yakınsama ve duyarlık

- Poisson ve negatif binom GLM (tolerans 1e-12), Varimax (1e-12), Cox Efron (adım 1.0), Gamma/ters Gauss/Tweedie (ε alanı), tobit (analitik gradyanlı cila) ve probit/logit (Newton 1e-12) ölçütleri sıkılaştırıldı.
- ARIMA son cilası ve metrik MDS koordinat cilası; Lasso katsayı yolu ortak toleransla (1e-12) hesaplanır.
- Doğrusal olmayan regresyonda isteğe bağlı çoklu başlangıç (kötü yerel çözümü yakalar).
- GAM log λ aralığı genişletildi.

### Yeni seçenekler

- Doğrusal regresyon: panel tanı testleri (Durbin-Watson, Breusch-Pagan, Pesaran LM ve ölçekli LM); IV: Anderson-Rubin ve etkin F; panel ek: t(G−1) küme p'si.
- Zaman serisi: katı zaman modu, ETS koşullu SSE, Sortino MAR paydası, risk VaR/ES geriye dönük testleri, CUSUM alarm sonrası sıfırlama.
- Faktör ve ölçek: CFA n−1 paydalı olabilirlik, Cronbach ölçek aralığı alanı, paralel analiz B ve tohum, küme geçerliğinde dış bölüntü sütunu, Davies-Bouldin ve Dunn indeksleri, KNN oy eşitliği seçeneği.
- Hız ve oran: kesin koşullu oran karşılaştırma, ham hız tablosu ve kesin koşullu IRR; göreli riskte HC0-HC3 ve Tip III Wald.
- Modeller: GAM negatif binom ailesi, LMM üçüncü gruplama etkeni, çapraz LMM'de df yöntemi (Satterthwaite, Kenward-Roger) ve REML/ML, SAC ikinci ağırlık matrisi ve sabit ρ/λ, rekabet riskleri grup CIF güven aralığı, koşullu logit'te geçersiz kümeleri düşürme.
- Veri ve kalite: Tablo 1'de eksik değeri kategori sayma, çoklu atamada değişken başına "atama yapma" ve OR/IRR sütunu, Cpm biçimi, Weibull olay kodu seçici, öznitelik uyumunda dengesiz tasarım, Gage R&R'de "yalnız tam parçalar".
- Yol analizi: `:=` ile tanımlı parametre ve etiket (delta yöntemi SH); aracılıkta çoklu X (onay kutulu seçici); PSM eşleştirme sırası ve tohum; bootstrap regresyonda B ve tohum.
- Gage R&R: dengesiz çapraz tasarımda varyans bileşenlerini bütün veriden REML (kısıtlı en çok olabilirlik) ile kestirme seçeneği.

### Arayüz ve metin

- Değişken listeleri artık boş açılır (Cronbach, Likert, IRT, ICC, Cochran Q, içerik geçerliği, CFA ve EFA gibi madde listeleri seçili kalır).
- Kategori simgeleri birbirinden farklıdır (ör. Çok Seçimli Yanıtlar, Ekonomi).
- Tek örneklem t testinde μ kutusu geniş aralıklıdır; tohum kutuları 2^31−1'e kadar; güven düzeyi kutusu 2 ondalık.
- Regresyonda "Breusch-Pagan (sağlam sürüm)" etiketi, ZPP ve aracılık tablolarında sütun başlıkları bitişmez, ANOVA özetinde MS ve F ayrık yazılır, etiketler kesilmez.
- KMO yorum aralıkları tek tanımdır; SVM çıktısında APA satırı; "dendrogram" yazımı; yaş standardizasyonunda çarpan her dilde 100,000.
- İngilizce metinlerde Amerikan yazımı birliği; betik çıktı dosya adları dile göredir (İngilizce ve İspanyolca modda `script_report.txt`, `results.json`; eski adlar okunur).
- CFA faktör adı alanı; CV etiketi gerçek kat düzenini yazar.

### Örnek veri ve derleme

- Örnek veri: 9 koşullu lojit örneğindeki tam ayrışma giderildi; İngilizce Tıp örneklerinde "non-smoker" etiketi ve eksik #23 dosyaları eklendi; olay çalışması örneği 10 ayrı günde 10 olay; birim kök örneği "sabit ve trend"; katalogda eksik olan 19 örnek dosya tamamlandı.
- Windows çalıştırılabilir dosyasında sürüm bilgisi kaynağı; derlemede kritik paket eksikse hata; sürüm kapısında paketlenmiş uygulama duman testi adımı.
- Betik yeniden oynatma imzası tablo ve metin sayılarını birlikte denetler; eski kayıtlı betikler yüklenir.
- Kodlama algılayıcı sürümü sabitlendi.

---

## [3.0.0] — Aralık 2026 · **Kalite ve Doğrulama Sürümü**

> "Çalışmadan, yorulmadan, üretmeden rahat yaşamak isteyen toplumlar; önce haysiyetlerini sonra hürriyetlerini ve daha sonra da istiklal ve istikballerini kaybetmeye mahkûmdurlar."
> — Mustafa Kemal Atatürk

> "Las sociedades que quieren vivir cómodamente sin trabajar, sin cansarse y sin producir están condenadas a perder primero su dignidad, luego su libertad y después su independencia y su porvenir."
> — Mustafa Kemal Atatürk

MerQur 3.0.0 "Kalite ve Endüstri" kategorisini, iki yeni mekânsal analizi ve formülle değişken hesaplamayı ekler; tüm sayılar her dilde ondalık nokta ile yazılır. Mevcut analizler, kapsamlı bir doğrulama serisinde yaygın başvuru yazılımlarının ve literatürdeki tanımların sonuçlarıyla karşılaştırılarak yeniden denetlendi; tanımsız değer, küçük örneklem ve uç veri davranışları düzeltildi. Mevcut bazı analizlerde sonuçlar farklı olabilir, ayrıntı aşağıda.

### Yeni analizler ve özellikler

- **Kalite ve Endüstri kategorisi (12 analiz):** Değişken kontrol kartları (X̄-R, X̄-S, I-MR), nitelik kontrol kartları (p, np, c, u), CUSUM ve EWMA kartları, süreç yeterliliği (Cp, Cpk, Pp, Ppk, Cpm), çaprazlanmış Gage R&R, öznitelik uyum analizi, Pareto çözümlemesi, nitelik kabul örneklemesi, Weibull güvenilirlik analizi, multi-vari grafiği, iki düzeyli faktöriyel tasarım (kesirli ve Plackett-Burman dahil) ve Taguchi tasarımı (dik diziler, sinyal/gürültü analizi). Türkçe kart sınırları ÜKS/AKS (kontrol sınırları) olarak yazılır; ÜSL/ASL tolerans sınırlarını gösterir.
- **Küresel Moran I ve SAC (uzaysal gecikme + hata):** Mekânsal otokorelasyon için değişken başına I, beklenen değer, z ve p (isteğe bağlı permütasyon p'si) ile Moran saçılım grafiği; SAC modeli aynı komşuluk ve ağırlık seçenekleriyle.
- **Değişken Hesapla:** Formülle yeni sayısal sütun üretir. Formül veri dönüşümleriyle birlikte saklanır; betik (.mqs) yeniden çalıştırıldığında aynı motorla yeniden hesaplanır, geri al/yinele ile uyumludur.
- **Örnek veri:** Analiz başlığındaki düğme, seçili analiz için bilim alanına göre düzenlenmiş hazır örnek veri kümesini yükler. Katalog 184 analizin tamamını kapsar; "Genel" alanı Başvuru Kitabı örneklerini, ayrı bir alt menü doğrulama senaryolarını içerir; özel örnek klasörü seçilebilir.
- **Analiz sayısı:** 22 kategoride 184 analiz (14 yeni analiz).
- **Tek sayı biçimi:** Sonuç metni, grafik, tablo, satır sayısı ve sayı kutularında ondalık ayraç her dilde noktadır; binlik ayraç virgüldür (1,234.5). Yüzde işaretinin konumu dile göre kalır (%33.3 / 33.3%). Virgüllü ondalık içeren veri dosyaları eskisi gibi okunur.
- **Tam duyarlıklı dışa aktarım:** Kart kaydetme ve toplu betik çıktılarında değerlerin tam duyarlıklı JSON ve CSV kaydı; veri özeti (SHA-256), n, güven düzeyi, alternatif ve çalıştırma kimliği ile birlikte. Toplu çıktılar program sürümünü taşır.
- **Karar ve tanımsız değer gösterimi:** Test sonuçları "reddedilir", "reddedilemez" ve "karar verilemez" olarak ayrılır; x/0 sınır değeri ±∞, 0/0 tanımsızdır ve tanımsız p için karar cümlesi yazılmaz.
- **Düzey sırası:** Kategorik düzeyler tanımlı sıraya, yoksa sayısal/doğal sıraya, yoksa alfabetik sıraya göre dizilir ve uygulanan kural çıktıya yazılır. İsteğe bağlı "sıra sözcüklerini tanı" ayarı (varsayılan kapalı) sıralı sözcük dizilerini (ör. düşük-orta-yüksek) tanır. Eski sürümde kaydedilmiş betik adımlarında sıra farkı varsa uyarı verilir.
- **Yeni seçenekler:** ADF ve Phillips-Perron için MacKinnon (1996) p yöntemi ve ADF etkin örneklemi; otomatik ARIMA'da seçim ölçütü (AICc, AIC, BIC); korelasyonda ikinci küme (WITH) ve p düzeltme ailesi; Spearman kesin p (AS 89); doğrusal regresyonda QR sıra toleransı; negatif binom GLM'de gözlenen Hessian kovaryansı; GWR Monte Carlo bant genişliği tasarımı; metrik olmayan MDS'te bağ seçeneği; Cox'ta referans düzey ve L matrisi kontrastı; doğrusal karma modelde artık sd, profil GA ve model karşılaştırma; iki yönlü ANOVA ve karma ANOVA'da Tukey-Kramer; Kruskal-Wallis sonrası düzeltmesiz Dunn ve harf gösterimi; Tukey çiftlerinde RMSE tabanlı d; CFA'da ortalama yapısı ve değiştirme indisleri; yaş standardizasyonunda oran birimi seçeneği ve SMR için "minlike" kesin p.

### Sonucu değişen analizler

Aşağıdaki durumlar dışında sonuçlar 2.9.1 ile aynıdır. Yeni analizler tabloya girmez.

| Analiz | Hangi durumda sonuç değişir | Önce (2.9.1) → sonra (3.0.0) örnek |
|---|---|---|
| Üstel düzgünleştirme (ETS) | Seri ortasında eksik değer varsa | Eksik değer tek ise en uzun kesintisiz kesim kullanılırdı (n = 53); şimdi satır atılmaz, durum öngörüyle ilerler, n = 83 (84 gözlemden biri eksik) |
| Mann-Whitney U | Etki büyüklüğü r (sıra-ikili) | İşaret ters döner: r → −r (r = 2U₁/(n₁n₂) − 1; Hodges-Lehmann kayması ve etki büyüklüğü modülüyle aynı yön) |
| Wilcoxon işaretli sıra | Süreklilik düzeltmesi açıkken z | z ve p aynı istatistikten: \|z\| 7.8847 (düzeltmesiz) → 7.8831 (düzeltmeli) |
| Çok yanıtlı değişken çaprazı | İki küme aynı sütunları içeriyorsa; p düzeltmesi | 16 hücre 0 ve "tüm p ≥ 0.05" → gerçek eş-seçim sayıları (köşegen 37, 39, 41, 32); yinelenen çift bir kez sınanır, p düzeltmesi yalnız sınanan hücrelerde |
| Kısmi korelasyon | Bir değişken kontrol değişkenlerinin doğrusal birleşimiyse | r = nan, yarı kısmi r = 0.0000 → tanımsız (gerekçesiyle) |
| İki yönlü, karma ve tekrarlı ölçümlü ANOVA | Hata varyansı tam sıfırsa | F = 1e30 gibi kayan nokta gürültüsü, p < .0001 → F = ∞ ya da tanımsız, p tanımsız |
| Karışıklık matrisi | Pozitif/0 olan LR+, LR− ve DOR | "—" → ∞ (yalnız 0/0 tanımsız kalır) |
| Yatırım performansı | Sabit referans getirisi | İzleme hatası ve bilgi oranı tanımsız → hesaplanır |
| Portföy optimizasyonu | Sabit getirili varlık varsa | Özet yok → eşit ağırlıklı portföy özeti |
| Riske maruz değer ve beklenen kayıp | 3 ile 29 arası getiri | Hata (en az 30 getiri) → sonuç ve küçük örneklem uyarısı |
| Granger nedensellik | Seri 3 ya da daha az farklı değer alıyorsa | "Sabit seri" hatası → hesaplanır (yalnız standart sapması 0 olan seri durur) |
| Zamana bağlı Cox | 20 satırdan az veri | Hata → kestirim |
| Doğrulayıcı faktör analizi, uzaysal SAR ve SEM, düzenlileştirilmiş regresyon | n < 30 (CFA) ya da n < 20 (SAR/SEM, LASSO) | Hata → kestirim ve küçük örneklem uyarısı (CFA'da n ≤ gösterge sayısı ise açık ileti) |
| Meta-analiz | Egger, Begg ya da trim-and-fill tanımsız çıkan veri | Ana model ve meta-regresyon engelleniyordu → ana sonuç verilir, tanımsız test belirtilir |
| Lojistik ve çok sınıflı lojistik | Tam eşdoğrusal öngörücü; ayrışmış ya da ıraksamış kestirim | Hata ya da sınıflama çıktısı → eşdoğrusal öngörücü uyarıyla düşer; ayrışmış kestirimden sınıflama ve uyum çıktısı üretilmez |
| Ayırma analizi (LDA, QDA) | Bırak-birini-dışarıda geçerlemede önsel olasılıkların sınıf sırası farklıysa | Önsel olasılıklar etiketle eşlenir; geçerleme sonuçları değişebilir |
| Hausman testi (panel) | Kovaryans farkı pozitif tanımlı değilse | p değeri başvuru tanımıyla yazılır (uyarı kalır; test model önerisine katılmaz) |
| Mann-Whitney, Fisher, CMH, lojistik gibi iki düzeyli karşılaştırmalar | Kategorik düzeyin tanımlı sırası yok ve satır sırası alfabetik sıradan farklıysa | Satır sırasına bağlı yön → düzey sırası kuralına göre sabit yön (satırları karıştırmak sonucu değiştirmez) |

### Düzeltmeler

- **Tanımsız ve sonsuz değerler:** Sabit seride çarpıklık, basıklık ve permütasyon testi, sıfır hata varyanslı tasarımlar, tüm ağırlıkları sıfır olan ki-kare testleri, bilgi taşımayan kesin testler (McNemar, Cochran Q) ve toplamı sıfır olan tablolar için tanımsız değer kuralı uygulanır; kayan nokta gürültüsü sonuç sayılmaz. Tanımsız p için karar cümlesi yazılmaz.
- **Kendall tau:** Güven aralığının Fieller standart hatasıyla, p değerinin bağsız ve n < 50 veride kesin dağılımla, diğer durumlarda bağ düzeltmeli normal yaklaşımla hesaplandığı çıktıda belirtilir.
- **Tablo başlığı:** Türkçe sonuç tablolarında standart hata sütunu her yerde "SE" başlığıyla yazılır (z, p, OR gibi tablo simgesi); açıklama cümlelerinde "SH" kalır.
- **Sonuç metni ve iletiler:** Tanımsız R² "—" yazılır; sonuç kartında n çözümlenen gözlem sayısıdır; kullanıcıya ham hata metni yerine gerekçe ve çevrilmiş ileti gösterilir (NLS, kısa seri, bellek yetersizliği, tekil tasarım, tek sınıflı yanıt, olay sütununun etkileşimde kullanılması gibi durumlarda).
- **Panel:** İki yönlü sabit etkilerde zaman etkisine soğurulan değişken "zamanla değişmeyen" yerine eşdoğrusal olarak bildirilir; sıfır artıklı tasarımlarda testler ölçekten bağımsız korunur; kullanılamayan Hausman testi model önerisinde anlamlı değil sayılmaz.
- **Zaman serisi:** ETS iç eksikli seride model kurulumu çalışır; sabit ya da boşluklu seride ve dejenere ETS uyumlarında açık ileti verilir; ARIMA'da baştaki eksik değerde olabilirlik ve çıkarım koşulları netleştirildi; kısa seride ACF notu ve gerekçeli ileti verilir.
- **Sağkalım:** Rakip risklerde grup CIF'i seçilen zamanlarda yazılır; az olay uyarısı model kurulduysa "atlandı" demez; Cox'ta zaman ya da olay sütununun etkileşim teriminde kullanılması çevrilmiş hata verir; tanımsız log-rank ve RMST için ileti; sansürsüz grupta gözlenen süre SS satırı.
- **Anket analizleri:** Ağırlıklı frekans ve alt grup sayım tablolarında eksikli tamsayı kodlu düzeyler "0"/"1" yazılır; toplam için APA satırında güven aralığı binlik ayraçla yazılır; okunan ve kullanılan gözlem sayısı notu.
- **Çoklu karşılaştırma ve etki büyüklüğü:** Test etiketleri kesilmez; panelin kendi not satırı sahte "satır atlandı" uyarısı üretmez; Bland-Altman'da sabit fark ölçütü tek kurala bağlandı; Mann-Whitney ve etki büyüklüğü modülü aynı işaret kuralını kullanır.
- **Çoklu aracı yol diyagramı:** Her aracı ayrı kutu olarak çizilir; a_i, b_i ve doğrudan seri yolları gösterilir.
- **Yanıt yüzeyi:** Katsayı tablosu notu sütun başlığıyla aynıdır (SE); uzun etkileşim adları sütunları kaydırmaz.
- **Grafikler:** Sabit seride histogramda KDE ve normal eğri çizilmez; Bayes ANOVA eksenlerinde en çok 12 civarı etiket; Taguchi ana etki grafiğinde düzey numaraları ve faktör adı ayrı yazılır.
- **GWR:** Paralel bant seçimi herhangi bir nedenle başarısız olursa tek süreçte yeniden denenir; iletisiz hata kalmaz.
- **Toplu seçim:** Kimlik sütunu işaretlenmez.
- **Güvenilirlik ve kappa:** ICC'de eksik puan nedeniyle çıkarılan denek sayısı uyarıda belirtilir; metin "1" ile sayı 1 etiketleri arasındaki tür uyuşmazlığı çevrilmiş ileti verir.
- **Yardım ve arayüz ipuçları:** Karar durumları, düzey sırası kuralı, tam duyarlıklı dışa aktarım ve betik sırası uyarısı yardım belgesinde anlatılır; ipucu metinlerindeki sürüm dili kaldırıldı; tüm yeni analizler Türkçe, İngilizce ve İspanyolca ad ve metinlerle gelir.

---

## [2.9.1] — Kasım 2026 · **Kararlı Sürüm**

> "Çalışmadan, yorulmadan, üretmeden rahat yaşamak isteyen toplumlar; önce haysiyetlerini sonra hürriyetlerini ve daha sonra da istiklal ve istikballerini kaybetmeye mahkûmdurlar."
> — Mustafa Kemal Atatürk

> "Las sociedades que quieren vivir cómodamente sin trabajar, sin cansarse y sin producir están condenadas a perder primero su dignidad, luego su libertad y después su independencia y su porvenir."
> — Mustafa Kemal Atatürk

MerQur 2.9.1 mevcut analizlerin tanım ve uç durum davranışlarını bağımsız hesaplarla yeniden doğrular. Zaman sütunu işleme, uç ve bozuk veri iletileri ve tanımın kaynaklarda belirli olduğu yerlerde uyum düzeltilmiştir. Mevcut bazı analizlerde sonuçlar farklı olabilir, ayrıntı aşağıda.

### Sonucu değişen analizler

Aşağıdaki durumlar dışında sonuçlar 2.9.0 ile aynıdır.

| Analiz | Hangi durumda sonuç değişir | Önce (2.9.0) → sonra (2.9.1) örnek |
|---|---|---|
| Dayanıklı standart hatalı regresyon | Zaman sütunu metin ya da tarih ise ve alfabetik sıra kronolojik değilse; Newey-West, Andrews, Driscoll-Kraay, kümeli | Grunfeld firma 1, Newey-West gecikme 2, "1".."20" metin: (90,953; 0,023837; 0,056951) → (108,890; 0,027945; 0,048079) |
| Nedensellik | Tarih sütunu "Ocak 2000" ya da "Q1-2000" biçiminde ve dosya sırasız ise; ayrıca ADF testinin en büyük bütünleşme derecesi (d_max) tanımı | Granger ve Toda-Yamamoto p: (0,6707; 0,0058; 0,7204; 0,0038) → (0,0000; 0,5848; 0,0000; 0,2137). ADF t = -6,825 (tüm örneklem) → -6,394 (yaygın başvuru tanımı); %5 ADF kararı 200 benzetim serisinin 11-29'unda ayrışabilir (d_max, Toda-Yamamoto, Hatemi-J) |
| Ek birim kök testleri | Zivot-Andrews, alfa 0,01 ya da 0,05 ve istatistik yalnız %10 düzeyinde reddediyorsa | alfa 0,05: "-5,06 (kritik -5,08, H0 reddedilir)" çelişkisi → reddedilemez |
| Kırılmalı eşbütünleşme, tahmin karşılaştırma, yayılım ve GFEVD | Tarih gg.aa.yyyy ya da gg/aa/yyyy biçiminde ve satırlar sırasız ise | 40 karışık dizilimde doğru sıra: 24 → 40 (kırılmalı), 25 → 40 (tahmin), 15 → 40 (yayılım) |
| Panel ek testleri | Zaman sütunu "t1", gg.aa.yyyy ya da ay adı ise; sıra alfabetik | "GG.AA.YYYY": LLC -23,229 → -2,660; Hadri 3,249 → 60,920; "Jan 2000": Hadri -1,566 → 60,920 (durağanlık kararı değişir) |
| Trend ve döngü süzgeçleri | Satırlar zaman sırasında değilse; seri düzeyi 1e9 ve üstü, dönüşümsüz ise | HP döngü SS 45,17 → 1,5439; Hamilton (x 1e9) 1,0912 → 1,0000 |
| Yatırım performansı, riske maruz değer ve beklenen kayıp, portföy optimizasyonu | Tarih sütunu seçilmiş ve satırlar sırasız ise; kısa satışa açık en küçük varyanslı portföy; pencere gözlem sayısından büyükse | Risk normal VaR %99 0,048334 → 0,029022; EWMA 0,063248 → 0,030893. Yatırım aylık en büyük çekilme -0,7670 → -0,8291. Portföy sınır tablosu 1 nokta → 40 nokta |
| Fama-MacBeth | Sabit ya da faktörle tam uyumlu varlık varsa | GRS F 3,4e29, p 0 → F 1,1082, p 0,3007; CAPM+MKT F 1,1037 → 1,1219 |
| Kümülatif meta-analiz | Hunter-Schmidt seçilmişse; eşit sıralama değeri ile etiket sütunu varsa | Hunter-Schmidt son adım -0,71453 → -0,70454, τ² 0,31324 → 0,22836; eşit yıl: ilk iki adım 0,1000 ve 0,3275 → 0,9000 ve 0,5000 |
| Landmark sağkalım, RMST farkı | Kovaryat grup değişkeninin kopyası ya da sabit ise; olay kodu ondalıklı sütunda ise | Landmark HR(B) 1,159 (p 0,3484) → yazılmaz, tekil tasarım uyarısı; RMST olay 0/0 fark 0 → olay 46/53, fark -3,055 |
| Araç değişkenli regresyon | Kümelenmiş standart hata ve aşırı tanımlı model | Hansen J 0,07196 (p 0,7885) → 0,07041 (p 0,7907); küme SH p 5,17e-05 → 1,54e-03 |
| Atfedilebilir oran (PAF) | Kohort ya da kesitsel tasarımda kovaryatla düzeltilmiş PAF | birthwt 0,2485 → 0,1809 (bağımsız GLM ve gradyan hesabı 0,1809087) |
| Toplamsal etkileşim, PAF, Tablo 1, oranlarda eğilim | Metin biçimli ondalık kovaryat; metin düzey sırası; RR ölçeğinde olaysız hücre | Tablo 1: düzey sayısı hatası → sürekli özet; eğilim "10 < 2" sırası → değer sırası; RR olaysız hücre: sayı → hata |
| Regresyon (Durbin-Watson) | Yeni "DW zaman sütunu" seçilirse | AR(1) karışık sıralı: DW 1,70 → 0,589 |
| Oaxaca-Blinder | Neredeyse eşdoğrusal açıklayıcı (gürültü 1e-6 ve altı) ya da çok büyük/küçük ölçekli değişken | E\|a -0,0027777 → -0,0208396 (1e-8 gürültü); x1e12: "eşdoğrusal" hatası → -0,0133087 |
| Eşitsizlik ve yoksulluk | Eşit ya da ondalık ağırlıklı küçük örneklem; tohum 0 | x = 100..1000, ağırlık 0,1: medyan 500 → 550; ARPR 0,2 → 0,3; tohum 0: iki koşu farklı → aynı |
| Korelasyon | Spearman ve Kendall güven aralığı | Spearman r 0,5705: [0,3150; 0,7489] → [0,2921; 0,7598] |
| Sayım regresyonu | Poisson aşırı yayılım uyarısı sınırda ise | seed3: uyarı var → yok; seed4: yok → var (katsayılar aynı) |
| Kalibrasyon ve karar eğrisi | Öngörülerde tam 0 ya da 1 varsa | CITL -0,255 / eğim 0,051 (anlamsız) → 0/1 satırlar kalibrasyon kesişimi ve eğiminden çıkarılır; hepsi 0/1 ise "-" |
| Ki-kare bağımsızlık | R×C tabloda "kesin/Monte Carlo p" için Fisher seçilmişse | p = 22/10001 (Monte Carlo) → 0,002646 (kesin) |
| GAM | Panelden yeni analiz, varsayılan düzgünleştirme | Sabit λ = 0,6 → otomatik GCV/UBRE (edf 4,98 → 6,77; sabit λ AIC bakımından 6,4 birim kötüydü) |
| Doğrusal karma model | Eğim çıkarma olabilirlik oranı sınaması | Yalnız tutucu p → ek "p (½χ²)" sütunu (6,89e-15 → 3,78e-15) |

### Düzeltmeler

- **Zaman sütunu:** Tarih, ay adı, çeyrek ve gg.aa.yyyy biçimleri kronolojik sıralanır. "AA.YYYY" biçimindeki nokta ayraçlı ay-yıl etiketleri ondalık sayıdan ayırt edilemediğinden sayı sayılmaz; satır sırası korunur ve çıktıya not düşülür (YYYY-AA ya da AA/YYYY önerilir). Belirsiz gg-aa sırası gün-önce okunur. Bu işleme zaman sütunu kullanan tüm analizlerde aynıdır.
- **Regresyon:** Durbin-Watson için isteğe bağlı zaman sütunu eklendi.
- **MDS:** Eksik değer nedeniyle çıkarılan satır sayısı ve N > 300'de gevşek durma ölçütü kullanıldığı sonuç metnine not olarak eklendi; sayılar değişmedi.
- **Ayırma analizi:** Çapraz geçerlemede katları karıştırma seçeneği ve kat tanımı notu eklendi (varsayılan aynı); geçersiz kat sayısı anlaşılır hata verir.
- **Karmaşık örneklem regresyonu ve lojistiği:** Büyük ölçekli yordayıcıda standart hata ölçekten bağımsızdır; tanımsız standart hata "—" yazılır; sıfır ağırlık ve sonsuz değer için çevrilmiş hata iletisi verilir.
- **Peto odds oranı:** Tek çalışma, geçerli çalışma yokluğu ve varyansı sıfır çalışmalar için ileti ve APA cümlesi düzeltildi; sayılar değişmedi.
- **Landmark sağkalım:** Ayrışan ya da kopya düzeltme sütunu için uyarı eklendi.
- **Cochran-Mantel-Haenszel:** Ortak RR ve RD için olay düzeyi seçeneği eklendi; boş bırakılırsa sonuç değişmez.
- **Minimizasyon:** Tüm etmen ağırlıkları 0 ise "dengeleme uygulanmamıştır" uyarısı verilir; eşitlikte ilk kolun öne çıktığı durum uyarıda açıkça yazılır. Atamalar aynıdır.
- **Olay çalışması:** Getirinin yüzde ölçeğinde olması, olay gününün işlem günü olmaması (en büyük kaydırma) ve olay penceresinde eksik işlem günü için uyarılar eklendi; sayılar değişmedi.
- **GARCH:** Kök iptali ve model notları eklendi.
- **Uç veri iletileri:** Sabit bağımlı değişken, sabit düzgünleştirilen değişken, geçersiz düzgünleştirme parametreleri, sabit Y ve tek düzeyli değişken gibi bozuk girdilerde anlamsız sayı yerine çevrilmiş açık ileti ya da uyarı verilir (GAM, regresyon, Tablo 1, toplamsal etkileşim, kalibrasyon ve diğerleri).

---

## [2.9.0] — Kasım 2026 · **Klinik ve Epidemiyolojik Raporlama Sürümü**

> "Çalışmadan, yorulmadan, üretmeden rahat yaşamak isteyen toplumlar; önce haysiyetlerini sonra hürriyetlerini ve daha sonra da istiklal ve istikballerini kaybetmeye mahkûmdurlar."
> — Mustafa Kemal Atatürk

> "Las sociedades que quieren vivir cómodamente sin trabajar, sin cansarse y sin producir están condenadas a perder primero su dignidad, luego su libertad y después su independencia y su porvenir."
> — Mustafa Kemal Atatürk

MerQur 2.9.0 klinik araştırma ve epidemiyolojide makalelerde sık istenen 10 analizi ekler; analiz sayısı 160'tan 170'e, kategori sayısı 20'den 21'e çıkar. Mevcut analizlerin sonuçları bu sürümde değişmez.

Yeni analizler (yeni "Klinik Raporlama" kategorisi):
- **Tablo 1 (temel özellikler):** değişkenlerin tüm örneklemde ve gruplara göre özeti, uygun karşılaştırma testi (Welch t, Mann-Whitney, ANOVA, Kruskal-Wallis, ki-kare, Fisher), standartlaştırılmış fark (SMD) ve eksik veri sayıları.
- **Oranlarda eğilim (Cochran-Armitage):** sıralı etken ile ikili sonuç arasında doğrusal eğilim; kesin (permütasyon) p ve skor başına odds oranı.
- **Toplamsal etkileşim (RERI, AP, sinerji indeksi):** delta ve bootstrap aralıklarıyla, lojistik (OR) ya da değiştirilmiş Poisson (RR) ölçeğinde.
- **Popülasyon atfedilebilir oranı (PAF):** Levin, kohort ve olgu-kontrol kestiricileri; kovaryatla düzeltilmiş (Greenland-Drescher) PAF.
- **Landmark sağkalım analizi:** süre içinde ortaya çıkan durumun sonraki sağkalımla ilişkisi, ölümsüzlük yanlılığı olmadan; birden çok dönüm noktası, log-rank ve Cox.
- **RMST farkı:** kısıtlı ortalama sağkalım süresi farkı, oranı ve kayıp süre oranı; oransal tehlike varsayımı gerektirmez.
- **Peto odds oranı meta-analizi:** nadir olaylar için tek adım birleştirme, heterojenlik ve orman grafiği.
- **Kümülatif meta-analiz:** çalışmalar bir sıraya göre eklenerek birleşik etkinin değişimi; sabit/rastgele etki, τ² yöntemleri, Knapp-Hartung, Mantel-Haenszel.
- **Kalibrasyon ve karar eğrisi analizi:** kalibrasyon kesişimi ve eğimi, Brier, C istatistiği, Hosmer-Lemeshow, loess eğrisi (ICI, E50, E90, Emax), net fayda ve 100 hastada kaçınılan girişim.
- **Minimizasyon (Pocock-Simon):** önemli etmenleri dengeleyen uyarlamalı tedavi ataması; tohumla yinelenebilir.

Ortak özellikler:
- Yeni analizlerde güven düzeyi (%90, %95, %99) seçilebilir; aralık etiketleri seçilen düzeyi izler.
- Her analiz bağımsız bir hesapla (R ve yayımlanmış veri setleri) doğrulanmıştır; ayrıntılar Başvuru Kitabı Cilt 10'dadır.
- Yeni analizler uç ve bozuk veriyle (küçük örneklem, boş hücre, sabit sütun, tek düzey) sınanır; her durumda sonuç ya da açık bir uyarı verilir.

Panel ek testlerde ayrıca Maddala-Wu (Fisher-ADF) testinin p değerleri için MacKinnon (1996) sayısal dağılım fonksiyonu seçenek olarak eklendi (Birim kök bölümünde "Maddala-Wu p değeri yaklaşımı"). Varsayılan MacKinnon (1994) yaklaşımı olarak kalır; mevcut sonuçlar değişmez. 1996 seçilirse p değerleri varsayılandan az farklı çıkabilir; seçilen yaklaşım ve kaynak çıktıda belirtilir.

---

## [2.8.0] — 21 Kasım 2026 · **Finans ve Ekonomi Sürümü**

> "Çalışmadan, yorulmadan, üretmeden rahat yaşamak isteyen toplumlar; önce haysiyetlerini sonra hürriyetlerini ve daha sonra da istiklal ve istikballerini kaybetmeye mahkûmdurlar."
> — Mustafa Kemal Atatürk

> "Las sociedades que quieren vivir cómodamente sin trabajar, sin cansarse y sin producir están condenadas a perder primero su dignidad, luego su libertad y después su independencia y su porvenir."
> — Mustafa Kemal Atatürk

MerQur 2.8.0 finans ve ekonomi alanına 15 yeni analiz ekler; analiz sayısı 145'ten 160'a, kategori sayısı 18'den 20'ye çıkar. Mevcut analizlerin sonuçları bu sürümde değişmez.

Yeni analizler:
- **Zaman serisi ve ekonometri:** nedensellik (Granger, Toda-Yamamoto, Hatemi-J), ek birim kök testleri (DF-GLS, ERS, Ng-Perron, Zivot-Andrews), kırılmalı eşbütünleşme, tahmin karşılaştırma (Diebold-Mariano), yayılım ve GFEVD, panel ek testleri, dayanıklı standart hatalı regresyon, Oaxaca-Blinder ayrıştırması, trend ve döngü süzgeçleri, eşitsizlik ve yoksulluk ölçüleri.
- **Finans:** olay çalışması, Fama-MacBeth, portföy optimizasyonu, yatırım performansı ölçüleri, riske maruz değer ve beklenen kayıp.
- **GARCH ailesi genişledi:** IGARCH, APARCH, NAGARCH, GARCH-M; GED ve çarpık hata dağılımları. Eski seçeneklerin sayıları değişmedi.

Ortak iyileştirmeler:
- Yeni analizlerin çoğunda güven düzeyi (%90, %95, %99) seçilebilir. Güven aralığı etiketleri, yıldızlar ve kararlar seçilen düzeyi izler; %95'te çıktı değişmez.
- Uzun süren hesaplar (riske maruz değer, nedensellik, Oaxaca-Blinder, eşitsizlik, olay çalışması) arka planda çalışır; ilerleme penceresi açılır ve İptal edilebilir.
- Yeni analizler uç ve bozuk veriyle (kısa seri, boş hücre, sabit sütun) sınanır; her durumda sonuç ya da açık bir uyarı verilir.
- Tanımı kaynaklarda ayrışan ayrıntılar için varsayılan, ilgili makale ya da ders kitabındaki tanımdır; kaynağın belirlemediği yerlerde seçenek kullanıcıya bırakılır ve açıklamada belirtilir.

---

## [2.7.0] — 15 Kasım 2026 · **Doğrulama ve Tutarlılık Sürümü**

> "Çalışmadan, yorulmadan, üretmeden rahat yaşamak isteyen toplumlar; önce haysiyetlerini sonra hürriyetlerini ve daha sonra da istiklal ve istikballerini kaybetmeye mahkûmdurlar."
> — Mustafa Kemal Atatürk

MerQur 2.7.0 yeni analiz eklemez; bir doğrulama ve tutarlılık sürümüdür. Bu sürüm için 145 analizin her biri kaynak koduyla tek tek incelendi. Formüller birincil kaynaklardaki tanımlarla ve bağımsız hesapla karşılaştırıldı. Bulunan hatalar düzeltildi. Ayrıca 51 tanım ve tutarlılık kararı alındı; tanımın belirsiz olduğu ya da başvuru tanımlarının ayrıştığı yerlerde yöntemin özgün tanımı esas alındı. Bu kararlar ve düzeltmelerin bir bölümü sayısal sonucu değiştirir; bunlar aşağıda ayrı başlıkta verilmiştir. Öteki düzeltmeler çoğunlukla gösterim, uyarı ve iletilerle ilgilidir.

Ortak ilkeler (bütün analizlerde):
- **Düzey sırası:** grup ve kategori düzeyleri tek kuralla sıralanır. Önce Veri sekmesinde tanımlı sıra kullanılır. Sayısal ya da sayı içeren etiketlerde doğal sıra kullanılır ("hafta4" < "hafta12", "<55" < "55-70" < ">70"). Bunların dışında verideki ilk görülme sırası alınır. Alfabetik sıra kendiliğinden kullanılmaz. Varsayılan referans düzey bu sıranın ilk düzeyidir. Kullanılan sıra çıktıda yazılır. Sıralı yanıtta tanınan sıralı sözcük dizileri de kullanılır (düşük < orta < yüksek, Likert dizileri gibi); sıra hiçbir yoldan belirlenemiyorsa analiz yapılmaz ve sıranın tanımlanması istenir. Eğilim testleri sıra veriden gelmiyorsa uyarı verir.
- **Olay kategorisi:** ikili sonuçta olay kategorisi seçilmemişse bütün analizlerde aynı kural uygulanır. 0/1 ya da 1/2 kodda büyük değer olaydır. İki değerden yalnız biri tanınan olumlu bir etiketse (evet, var, pozitif, vaka, olay, ölüm gibi) o değer olaydır. Bunların dışında düzey sırasındaki ikinci değer olay alınır ve uyarı verilir. Olay ve referans kategorisi çıktıda yazılır.
- **Uç veride tanımsız sonuç:** sıfır varyans, bütün değerlerin eşit olduğu veri, mükemmel ilişki ya da sınırda kestirim gibi durumlarda p = 1, "fark yok", "varsayım karşılanıyor" ya da "✅ Normal" gibi bir karar basılmaz. Değer tanımsız ("—") gösterilir ve çevrilmiş bir uyarı verilir ya da analiz açık bir iletiyle durur.
- **Güven düzeyi ve α:** güven aralığı etiketleri, anlamlılık yıldızları, "anlamlı / anlamlı değil" kararları ve varsayım uyarıları formda seçilen güven düzeyini ve α'yı izler. Sabit bir eşik kullanılıyorsa çıktıda yazılır. %95 güven düzeyinde ve α = 0,05'te çıktı değişmez.

Sonucu değiştiren düzeltmeler:
- **Düzey sırası ve olay kategorisi.** Yukarıdaki iki ilke bütün analizlere uygulandı. Metin etiketli kategoriklerde şunlar değişebilir:
  - post hoc çiftlerinin sırası ve farkın yönü (büyüklük, p ve aralık genişliği aynıdır);
  - regresyon, lojistik, probit, sayım, sağkalım, karma model, GEE, anket ve aracılık modellerinde varsayılan referans düzey, kukla katsayılarının işareti ve sabit terim (model uyumu, test istatistikleri ve tahminler aynıdır);
  - Fisher kesin testinde, CMH'de ve doğrusal-doğrusal testinde tablo sırası ve OR yönü;
  - sınıflama analizlerinde sınıf sırası ve pozitif sınıf;
  - göreli risk, lojistik ve ROC'ta olay kategorisi.

  Karma desen ANOVA'da sayı içeren düzey adlarında polinom kontrastlar önceden yanlış sıraya uygulanıyordu; bu düzeltildi. McNemar testi iki ölçümün düzeylerini artık konuma göre değil ada göre eşler; farklı kodlanmış sütunlar (0/1 ve Hayır/Evet) açık bir iletiyle reddedilir. Naive Bayes'te adla verilen önsel olasılıklar önceden yanlış sınıfa gidebiliyordu; artık sınıf adına göre eşlenir. Cochran Q'da Evet/Hayır sütunları olay kuralıyla kodlanır.
- **ANOVA, ANCOVA, MANOVA ve post hoc:**
  - Tukey HSD farkı, p'si ve aralığı yuvarlanmış ara tablodan değil tam değerden hesaplanır.
  - Post hoc yöntemlerinde ve Dunnett testinde çok küçük düzeltilmiş p'ler 0 olarak saklanmaz.
  - SNK ve Duncan'da adım-aşağı kapanış uygulanır: kapsayan aralık anlamsızsa içindeki dar aralıklar da anlamsız sayılır.
  - ANCOVA'da Tip I kareler toplamında kovaryat önce girer. Düzeltilmiş ortalamalar kovaryatın yuvarlanmamış ortalamasında hesaplanır.
  - MANOVA'da karar yuvarlanmamış p'den verilir. Hotelling–Lawley F'si bütün MANOVA yollarında ve kanonik korelasyonda McKeon (1974) yaklaşımıyla verilir.
  - Çok lokasyonlu deneme, GLM motoru: rastgele lokasyon Tekrar(Lokasyon) kareler ortalamasıyla test edilir; dengeli veride iki motor aynı F'yi verir.
- **Parametrik olmayan testler ve benzetim p'leri:**
  - Monte Carlo p'leri (b + 1)/(B + 1) ile hesaplanır ve p = 0 yazılmaz. Bu kural Kolmogorov–Smirnov parametrik bootstrap, Mann–Whitney ve Wilcoxon Monte Carlo, Buishand ve SNHT testlerinde uygulanır.
  - Değerleri tümüyle eksik grup düzeyi Kruskal-Wallis, bağımsız t ve Mann–Whitney testinde analizden çıkarılır ve adıyla yazılır.
  - Mann–Whitney'de bütün değerler eşitken ve Friedman'da her denekte bütün koşullar eşitken p = 1 ya da tanımsız χ² yerine açık bir ileti verilir.
  - Wilcoxon'da zsplit yönteminin iki kesin p'si artık aynı sıralarla hesaplanır.
  - Cohen kappa ve Cochran Q p değerleri sağ kuyruktan hesaplanır.
  - Anderson–Darling testi n ≥ 8 için yapılır.
  - Binom testinde 0.9999999 gibi kayan nokta artıklı değerler 1'e yuvarlanır.
  - Permütasyon testinin bootstrap aralığı kendi rastgele sayı akışıyla üretilir. Aynı tohumla sınırlar önceki sürümden farklıdır.
- **Etki büyüklüğü ve bootstrap:**
  - Glass Δ'da kontrol grubu seçilebilir ve adıyla yazılır; payda kontrol grubunun standart sapmasıdır.
  - d_av bütün modüllerde ortalama fark / √((s₁² + s₂²)/2) olarak hesaplanır.
  - 2×2 risk ölçülerinde 0/1 kodlu sütunlarda varsayılan maruz grup ve olay 1'dir.
  - Bootstrap aralığında BCa'nın z0 sayımı kayan nokta artığından etkilenmez. Tabakalı bootstrap tabakaları düzey sırasıyla çeker.
- **Tanımlayıcı istatistikler ve ön testler:**
  - "Yüzdelik tanımı" seçeneği ana tablodaki Q1, Q3 ve IQR'ye de uygulanır.
  - Çoklu karşılaştırma düzeltmesinde iki nokta içeren etiketler ve ondalık virgüllü değerler doğru okunur; okunamayan satırlar sessizce atlanmaz.
  - Bland-Altman'da farkların varyansı sıfırken yanlılık testi tanımsızdır.
  - Bayesçi t testinde sonradan güç formdaki güven düzeyine karşılık gelen α ile hesaplanır.
- **Çapraz tablolar:**
  - G-testi seçiliyken Monte Carlo p'si G istatistiğiyle hesaplanır.
  - CMH'de tabakalar arasında düzey kümesi farklı olan veri 2×2×K sayılmaz.
  - McNemar'da uyumsuz çift yoksa test tanımsızdır.
  - Çoklu yanıt panellerinde 1/2 kodlu ikili setlerde frekanslar sessizce 0 çıkmaz, açık uyarı verilir.
  - Log-doğrusal model geriye elemesinde eşit adaylar belirleyici bir kuralla seçilir.
  - Göreli riskte (log-binom) kestirim sınırdayken geçersiz standart hata ve aralık gösterilmez.
- **Korelasyon ve regresyon:**
  - Korelasyonda ortak gözlem sayısı 3'ten az olan çiftlerin p'si tanımsızdır ve p düzeltmesine girmez.
  - Bayesçi korelasyonda güç yalnız Pearson'da, formdaki α ve hipotez yönüyle hesaplanır.
  - Kanonik korelasyonda Λ = 0 olduğunda Wilks testleri tanımsızdır.
  - Ridge, Lasso ve düzenlileştirilmiş regresyonda:
    - çapraz doğrulamada ceza parametresi (λ) katlarda sabit tutulur;
    - düzeltilmiş R² etkin serbestlik derecesiyle (df = tr(H_λ)) hesaplanır;
    - lojistik/Poisson yolunun durdurma ölçütü açıklanan sapma oranındaki mutlak artıştır;
    - R²(CV) kat büyüklüğüyle ağırlıklı kat ortalamasıdır;
    - kullanıcının girdiği α artık değişmez.
  - Sağlam regresyonda aykırı gözlem bütün kestiricilerde |r/ŝ| > 3 ölçütüyle belirlenir (Rousseeuw ve Leroy, 1987).
  - Probit heterojenlik χ²'si ortak değişken örüntülerine toplulaştırılmış veride hesaplanır.
  - Tobit'te sandviç standart hata seçildiğinde marjinal etkilerin standart hataları da sağlam kovaryansla hesaplanır.
  - Panel regresyonda seri korelasyon yorumu Wooldridge birinci fark testine dayanır.
  - Kantil regresyonda sözde R¹ Koenker–Machado tanımıyla hesaplanır.
  - Doğrusal olmayan regresyonda bootstrap yeniden uyumları asıl uyumla aynı çözücüyü kullanır.
  - Yanıt yüzeyinde kanonik analiz ve sırt analizi "Kodlama yok" seçeneğinde de kodlanmış ölçekte yapılır.
  - GAM'da düzgünleştirici terim p'si Wood (2013) testiyle hesaplanır. Kısmi bağımlılık eğrileri sıfır ortalamaya merkezlenir.
- **Bayesçi analizler:**
  - Bayesçi ANOVA'da kanıt etiketi JZS Bayes faktörüne göre verilir; BIC yaklaşımı ek bilgidir.
  - Bayesçi doğrusal regresyonda log marjinal olabilirlik büyük ölçekli yordayıcılarda da sonlu hesaplanır. "Sabit için düz önsel" seçiliyken önsel duyarlılığı tablosu da düz önselle hesaplanır.
  - Hiyerarşik Bayesçi regresyonda çok küçük sabit etki p'leri 0'a inmez.
- **Sağkalım ve zaman serisi:**
  - Zamana bağlı Cox'ta Cox paneliyle aynı sıkı yakınsama ölçütü kullanılır.
  - Parametrik sağkalımda Weibull ve log-lojistik kestirimi en çok olabilirlik noktasına kadar yakınsar. Tam ayrışmada katsayıların SH, p ve aralığı tanımsızdır.
  - Rakip risklerde metin olay kodları verideki ilk görülme sırasıyla numaralanır.
  - Aralık sansürlü sağkalımda bootstrap aralığı nokta kestirimiyle aynı kuralı kullanır.
  - Gamma kırılganlıkta θ = 0'daki log-olabilirlik doğru hesaplanır.
  - STL'de tek dönemli ve otomatik dönemli ayrıştırma standart tanıma uyar.
  - Mann–Kendall'da aynı zaman noktasındaki çiftler S'ye katılmaz.
  - ETS'de AIC, AICc ve BIC aynı parametre sayısıyla hesaplanır. Seri ortasında eksik değer varsa en uzun kesintisiz kesim kullanılır.
  - Mevsimli ARIMA'da başlangıç dönemi artıkları standart tanımla hesaplanır.
- **Çok değişkenli analizler ve makine öğrenmesi:**
  - k-en yakın komşuda eğitim/test bölmesi ve katlar sınıf adlarından bağımsızdır.
  - Gradyan artırma tek iş parçacığıyla kurulur; aynı veri ve tohum her bilgisayarda aynı modeli verir.
  - t-SNE'de örneklem formdaki tohumla çekilir. Üç boyutta KL ıraksaması doğru çekirdekle hesaplanır.
  - Gizil sınıf analizinde (LCA) en küçük sınıf sayısı seçilebilir; başlangıçlar gizil profil analiziyle aynı kurala göre üretilir.
  - YEM'de tanımlı parametrelerin bootstrap aralığı Yol Analizi paneliyle aynı tanımla hesaplanır. Bootstrap tohumu formda seçilir.
  - Diskriminant analizinde çapraz doğrulama doğruluğunun SS'si n − 1 bölenlidir.
  - TSS'in Wald aralığı [−1, 1] aralığına kırpılır.
  - Likert analizinde tümüyle boş satırlar n'ye girmez.
  - Açımlayıcı faktör analizinde döndürülmemiş faktörler kareler toplamına göre sıralanır.
- **Karmaşık örneklem (anket):**
  - Tasarım etkisinin (DEFF) paydası aynı n'lik iadeli basit rastgele örneklemdir; sonlu evren düzeltmesi verilmişse iadesiz örneklem kullanılır. Göreli ağırlıklı veride DEFF önceden çok büyük çıkıyordu.
  - Sıralı ve çok terimli lojistik regresyonda ayrışma denetimi doğrusal programla yapılır.
  - Cox regresyonunda uyum indeksi (C) tasarım ağırlıklarıyla hesaplanır.
  - Cox regresyonunda ve çapraz tablo testlerinde analiz değişkeni eksik gözlemler tasarımda sıfır katkıyla tutulur.
- **Çoklu atama:**
  - Her atama tek tohumdan türetilen bağımsız bir rastgele sayı akışıyla yapılır. Aynı tohumla atamalar ve havuzlanmış sonuçlar önceki sürümden farklıdır.
  - FMI uyarıları Barnard–Rubin FMI ile verilir.
  - Havuzlanmış R² aralığı seçilen güven düzeyiyle hesaplanır.
- **Aracılık analizleri:**
  - Dolaylı etkinin anlamlılık kararı her yapılandırmada seçilen bootstrap aralığına göre verilir.
  - Nedensel aracılıkta duyarlılık analizi ana tablodaki karşıtlıkla hesaplanır.
  - Çok düzeyli aracılık ve çok düzeyli YEM ile aracılıkta bir parametreye tek p verilir: tek parametrelerde Wald p'si, çarpım içeren etkilerde aralıkla aynı çekilişlerden "çekiliş p'si".
  - Çok düzeyli aracılıkta ML kestirimi erken durmaz.
- **GEE, GLMM ve öteki modeller:**
  - GEE'de QIC ve QICu Pan (2001) tanımıyla hesaplanır. Modeller arası QIC sırası değişmez; mutlak değerler değişir.
  - Koşullu lojit ve eğilim skorunda düzey sırası ortak kurala bağlandı.
- **Mekânsal analizler:**
  - SDEM'de satır standart olmayan ağırlık matrisinde dolaylı etki ortalama satır toplamıyla ölçeklenir.
  - Coğrafi ağırlıklı regresyonda Gauss ve üstel çekirdekte bant araması en küçük komşu uzaklığına kadar iner. Artık Moran's I komşuları coğrafi koordinatta büyük çember uzaklıkla bulunur.
  - Mekânsal gecikme ve hata modellerinde karar seçilen güven düzeyine göre verilir.
- **Uç (dejenere) veri:** sabit sütunda normallik testi, sabit seride Mann–Kendall ve ARIMA, sabit yanıtta pozitif GLM, Bayesçi doğrusal regresyon ve Bayesçi ANOVA artık karar basmaz; çevrilmiş iletiyle durur. Tam uyumda ANCOVA eğim homojenliği "karşılanıyor" demez. Mekânsal gecikme modelinde negatif LR tanımsızdır.

Diğer düzeltmeler:
- **p gösterimi:** "0.000", "0.000000" ya da "p = < .001" yazımları kaldırıldı. Çok küçük p'ler "<0.0001" ya da APA biçiminde "p < .001" yazılır. Benzetim p'si 0 çıktığında benzetimin çözünürlük sınırı yazılır (ör. B = 1000'de "p < .002").
- **Etiketler:** güven aralığı ve inanılırlık aralığı başlıkları seçilen düzeyi yazar. Sıralı lojistikte logit dışı bağlantıda exp(β) sütunu "OR" diye adlandırılmaz. Çok büyük test istatistikleri bilimsel gösterimle yazılır.
- **Metin ve tablo tutarlılığı:** APA satırları ve yorum cümleleri tablodaki değerden, seçilen referans testten ve gerçekleşen değerlerden kurulur (ör. istenen değil gerçekleşen küme sayısı).
- **Tanım notları:** kullanılan tanım çıktıda yazılır; örneğin RMSR (Harman 1976), GFI/AGFI, d_av paydası, DEFF paydası, QIC, kesinlik/duyarlılık/F1 ortalaması, bootstrap aralığı yöntemi, Cox temel sağkalım eğrisinin kovaryat profili.
- **Uyarılar ve iletiler:** ham kütüphane hataları çevrilmiş iletilere dönüştürüldü (ör. tekil matris, tam doğrusal bağımlılık, özdeş değişkenler). Sınırda kestirim, yakınsamama, küçük örneklem ve hesap sınırı durumlarında açık uyarı verilir.
- **Satır numaraları:** anomali tespiti, Poisson/negatif binom tanı tablosu ve sağlam regresyon tanılarında satır numarası veri görünümündeki 1 tabanlı satırdır.
- **Yeni küçük seçenekler:** karma desen ANOVA'da güven düzeyi, Bayesçi ANOVA'da inanılırlık düzeyi, YEM'de bootstrap tohumu, Glass Δ'da kontrol grubu, Cochran Q'da Monte Carlo tekrar sayısı ve tohum, anket analizlerinde DEFF paydası ve eksik değer kuralı, probit'te "Otomatik" olay seçeneği. Varsayılanlar önceki davranışı ya da yukarıdaki ilkeleri izler.
- **Arayüz:** araç ipuçları ve açıklama metinleri kodun gerçek davranışına göre güncellendi; Türkçe ve İspanyolca arayüzde İngilizce kalan etiketler çevrildi.

Doğrulama: her analizin kodu okunarak formülleri adım adım yazıldı; sonuçlar elle ve bağımsız hesapla yeniden üretildi. Başvuru tanımları ayrıştığında karar sırasıyla yöntemin birincil kaynaktaki tanımına, istatistiksel geçerliliğe, başvuru tanımlarının çoğunluğuna ve iç tutarlılığa göre verildi. Düzeltmeler için kalıcı regresyon testleri eklendi.

Dayanıklılık: bütün analizler bozuk, eksik ve küçük veri varyantlarıyla, değişen analizler ayrıca seçenek çiftleriyle çalıştırıldı; son turda ham istisna kalmadı. Bu sürümde ilk kez anlam değişmezlikleri de denetlendi: düzey adlarının değiştirilmesi ve satır sırasının karıştırılması, farklı güven düzeyleri, metin ile tablo sayılarının tutarlılığı, arayüz ile betik sonucunun eşitliği ve uç veride kararın anlamı. Bulunan aykırılıklar düzeltildi; değişen analizler yeniden tarandı.

---

## [2.6.0] — 13 Kasım 2026 · **Yeni Analizler ve Doğrulama Sürümü**

> "Çalışmadan, yorulmadan, üretmeden rahat yaşamak isteyen toplumlar; önce haysiyetlerini sonra hürriyetlerini ve daha sonra da istiklal ve istikballerini kaybetmeye mahkûmdurlar."
> — Mustafa Kemal Atatürk

MerQur 2.6.0 iki yeni analiz (kapsam geçerliliği ve Naive Bayes sınıflandırıcı), güç analizinde eğri altındaki alan (EAA) karşılaştırması ve Kruskal-Wallis, Friedman ve büyük çapraz tablolar için kesin (tam sayım) p değeri ekler. Ayrıca yayımlanmış çalışmaların bağımsız yeniden üretiminde ve bağımsız referans doğrulamasında ortaya çıkan hataları giderir. Düzeltmeler başta yapısal eşitlik modeli (YEM), doğrulayıcı faktör analizi (DFA) ve ölçme değişmezliği, ARIMA, karar ağacı, gizil profil/sınıf analizleri ve karmaşık örneklem sıralı lojistik regresyondadır. Yeni seçenekler varsayılan olarak kapalıdır. Aşağıda sonucu değiştiren düzeltmeler başlığında belirtilen durumların dışında sayısal sonuçlar değişmez.

Yeni analizler ve özellikler:
- Kapsam geçerliliği (Lawshe): madde kapsam geçerlik oranı (KGO), kesin binom kritik değeri (Ayre ve Scally, 2014; Lawshe 1975 tablosu bilgi amaçlı) ve kapsam geçerlik indeksi (KGİ). 4'lü uygunluk kipinde madde ve ölçek kapsam geçerlik indeksleri (I-CVI, S-CVI/Ave, S-CVI/UA) ve düzeltilmiş kappa (κ*) verilir; I-CVI karar ölçütü Polit, Beck ve Owen (2007; I-CVI ≥ ,78, varsayılan) ya da Lynn (1986; 5 ya da daha az uzmanda 1,00) olarak seçilebilir. Uzmanlar satırda ya da sütunda olabilir; kodlar formdan eşlenir.
- Naive Bayes sınıflandırıcı: sayısal yordayıcılar normal yoğunlukla, kategorik yordayıcılar koşullu olasılık tablosuyla modellenir; karma veride ikisi birlikte kullanılır. Laplace düzeltmesi, önsel olasılıklar (eğitim oranları, eşit ya da kullanıcı tanımlı), olasılık alt sınırı, isteğe bağlı çekirdek yoğunluğu ve eksik değer kuralı seçilebilir. Sınıf koşullu parametre tabloları, eğitim, test ve çapraz doğrulama başarımı, karışıklık matrisi, ROC ve kaydedilebilir sonsal olasılıklar verilir. Bir sınıfta sayısal değişkenin geçerli gözlemi 2'den azsa analiz durmaz; etkilenen satırların sonsal olasılıkları tanımsız ("—") bırakılır ve uyarı verilir.
- Güç analizi, yeni "ROC / EAA" sekmesi: tek EAA (bir H₀ değerine karşı) ve iki EAA karşılaştırması (eşleşik ya da bağımsız tasarım) için örneklem büyüklüğü, güç ve saptanabilir fark. Varyans için Obuchowski ve McClish binormal formülü ya da Hanley ve McNeil formülü seçilebilir.
- Kesin (tam sayım) p: Kruskal-Wallis, Friedman ve 2×2'den büyük çapraz tablolar (Fisher-Freeman-Halton; Fisher kesin testi ve Çapraz tablo panelleri) için Monte Carlo p'nin yanına isteğe bağlı kesin p eklendi. Bağlar orta sıralarla koşullu dağılımda hesaba katılır. Hesap sınırı aşılırsa kesin p verilmez ya da Monte Carlo p'ye geçilir; bu "İstenen ve uygulanan ayarlar" bloğunda belirtilir.

Sonucu değiştiren düzeltmeler:
- Veri sekmesinde kategorik işaretlenmiş 3 ve daha çok düzeyli bir sütun, düzey kodlarıyla kullanıldığında (ör. karar ağacının alt küme bölmeleri) analizden sessizce düşüyor, ön işleme notu ise sütunun kullanıldığını yazıyordu. Sütun artık analize girer; bu tür işaretli veride karar ağacı sonuçları değişebilir.
- YEM, ortalama yapısı: tek gruplu modelde sözdizimine `x ~ 1` biçiminde bir sabit terim yazıldığında ortalama yapısı modele katılmıyordu. Serbestlik derecesi eksik sayılıyor (örnek veride 38 yerine 27), RMSEA ve TLI yanlış hesaplanıyor, MLR kestiricisinde bilgi matrisi tekil çıkıyordu. Ortalama yapısı artık açılır; serbestlik derecesi ve uyum ölçüleri buna göre hesaplanır.
- YEM, ikinci düzey faktör: bir gizil değişken başka bir gizil değişkenin göstergesi olarak tanımlandığında ikinci düzey faktör kurulmuyor, onun yerine birinci düzey faktörler arasına serbest kovaryanslar ekleniyordu (örnek veride χ² = 79,49, sd = 90; doğrusu χ² = 115,84, sd = 100). İkinci düzey faktör artık kurulur; birinci düzey faktörler arasına ek kovaryans konmaz.
- Ölçme değişmezliği, eşitlik kısıtlarının puan (Lagrange çarpanı) testi: bilgi matrisi tekil olduğunda test istatistiği bu matrisin doğrudan tersiyle hesaplanıyor, çok büyük değerler (örnek veride 6282,5; doğrusu 0,052) ve yanlış anlamlılık işaretleri basılıyordu. Hesap artık genelleştirilmiş tersle yapılır; matris tekilse sonuçla birlikte uyarı verilir, hesaplanamayan satırlar basılmaz.
- ARIMA, dışsal değişkenli model: kestirimin son iyileştirme adımı geçersiz bir noktayı kabul edebiliyordu (negatif hata varyansı, durağan olmayan otoregresif ya da tersinir olmayan hareketli ortalama katsayıları). Bu adım artık yalnız geçerli noktaları kabul eder. Dışsal değişkenler kestirim sırasında ölçeklenir; katsayılar ve standart hatalar özgün ölçeğe geri çevrilir.
- ARIMA, otomatik model seçimi: otomatik model seçimi açıkken mevsimsel bölümde bir periyot (m ≥ 2) girilirse mevsimsel modeller de aranır; girilen m tarih sıklığından bulunan periyodun önüne geçer. Önceki sürümlerde girilen mevsimsel bileşen uyarısız atılıyordu. Değişiklik "İstenen ve uygulanan ayarlar" bloğunda gösterilir; m girilmeyen ve elle kurulan modeller değişmez.
- ARIMA, kestirim başlangıcı: en çok olabilirlik kestirimi koşullu kareler kestiriminden başlatılarak da denenir ve olabilirliği daha yüksek olan çözüm alınır. Böylece bazı modellerde yerel optimumda kalma sorunu giderilir; otomatik seçim AICc değeri daha düşük bir model bulabilir.
- Karar ağacı (CART): karmaşıklık parametresi (cp) artık varsayılan olarak ağaç büyütülürken hesaplanır; bu, özyinelemeli bölmenin başvuru tanımıdır. Ağaç, cp tablosu ve tahminler değişebilir. Önceki sonuç "kesin en zayıf halka" seçeneğiyle elde edilir; kullanılan hesap "İstenen ve uygulanan ayarlar" bloğunda yazılır.
- Karmaşık örneklem (anket) sıralı lojistik regresyon, logit bağlantı ve gözlenen bilgi matrisi (varsayılan): doğrusal yordayıcının uç değerler aldığı verilerde logit türevi sayısal duyarlık yitiriyor, standart hatalar olması gerekenden küçük çıkıyordu (örnek veride 0,0035; doğrusu 0,0191). Bu yüzden p değerleri, güven aralıkları ve oransal odds testi de etkileniyordu. Türev artık sayısal olarak kararlı hesaplanır. Katsayılar ve ılımlı verideki sonuçlar değişmez.

Diğer düzeltmeler ve yeni seçenekler:
- Ölçme değişmezliği, ölçekli kestiriciler (MLR, MLM): "ölçeklenmiş" diye etiketlenen ΔCFI ve ΔRMSEA ölçeklenmemiş değerlerden hesaplanıyordu; artık ölçekli değerlerin farkıdır. Yanına sağlam CFI ve RMSEA değerleri ve bunların farkları ayrı bir tabloda eklendi; eksik veride (tam bilgi en çok olabilirlik, FIML) bu değerler eksik veri düzeltmeli testten hesaplanır.
- Çok gruplu DFA ve ölçme değişmezliği: grup sayısı büyük olduğunda hesap çok daha hızlıdır (85 grupta süre dakikalardan saniyelere indi); sonuçlar aynıdır.
- DFA, iki göstergeli faktörler: başka bir faktörle ilişkili iki göstergeli faktörler artık kestirilir. Tek faktörlü iki göstergeli model tanımlanamadığından açık bir hata iletisiyle durdurulur.
- Karmaşık örneklem (anket) analizleri: ağırlık sütunu isteğe bağlı oldu. Seçilmezse bütün ağırlıklar 1 alınır ve bu "İstenen ve uygulanan ayarlar" bloğunda bildirilir.
- Gradyan artırma: klasik motorla çalıştırıldığında sonuçta sabit ve yanlış bir ayar etiketi ("100 ağaç, derinlik 3") basılıyordu. Etiket artık kullanılan motoru, ağaç sayısını (erken durdurmada son turu), öğrenme oranını, derinliği ve alt örneklemeyi yazar. Sayısal sonuçlar değişmez.
- Bootstrap güven aralığı: belgelenmemiş n < 10 alt sınırı kaldırıldı. Aralık n ≥ 2'de hesaplanır; n < 10'da kapsamanın düşük olabileceği uyarısı verilir ve varsayım metnine yazılır. n ≥ 10'da sonuçlar değişmez.
- ARIMA çıktısı:
  - En çok olabilirlik ve serbestlik derecesi düzeltmeli yenilik varyansı iki ayrı, açık adlı satırda verilir.
  - Uygulanan öngörü ufku yazılır.
  - Otomatik seçime isteğe bağlı yaklaşık (koşullu kareler) arama seçeneği eklendi; varsayılan kapalıdır.
- Makine öğrenmesi panelleri ve K-en yakın komşu: "Test dosyası" seçeneği eklendi. Hazır bölme kullanıldığında bölme satırı kullanılan bölmeyi yazar.
- Karışıklık ölçüleri: çok sınıflı özet ile makro ve ağırlıklı ortalamalar eklendi; sınıflar düzey sırasıyla gösterilir.
- Gizil profil ve gizil sınıf analizi (LPA/LCA), yeni ölçüler ve seçenekler:
  - En küçük sınıf sayısı (K) seçilebilir.
  - Entropi R² basılır.
  - Üç adımlı BCH yöntemiyle dış değişken karşılaştırması eklendi.
  - LPA'da standart hata türü seçilebilir: ampirik bilgi, gözlenen bilgi ya da sandviç.
- LPA/LCA çıktısı:
  - VLMR testinde kovaryans tanımına ilişkin not eklendi.
  - Bootstrap olabilirlik oranı testinde (BLRT) p değerinin 1/(B+1) tabanı not edilir.
  - Seçilmeyen K çözümleri de gösterilir.
- p gösterimi: çok küçük p değerleri artık "0.0" olarak saklanmaz ya da yazılmaz. ANOM ve Tolerans Aralıkları'nda metin içindeki "p = <0.0001" yazımı "p < 0.0001" oldu.
- Tanımsız istatistikler: çoklu yanıt çapraz tablolarında sd = 0 iken χ², sd ve p "—" olarak basılır. Korelasyon matrisi pozitif tanımlı değilken KMO tanımsızdır ("—" ve uyarı).
- Hiyerarşik Bayesçi regresyon: grup aralıkları "koşullu (ampirik Bayes) aralık" olarak adlandırılır.
- Panel regresyon:
  - İki yönlü modelde R² etiketleri netleştirildi.
  - Negatif Hausman istatistiği tanımsız olarak raporlanır; ayrı bir satırda istatistiğin mutlak değeriyle hesaplanan |χ²| ve p ek bilgi olarak verilir.
- Açımlayıcı faktör analizi, paralel analiz: yöntemin bileşen tabanlı olduğu yazılır. Faktör tabanlı paralel analiz seçeneği eklendi; varsayılan değişmedi.
- Betik uyumu: önceki sürümle kaydedilmiş analiz betiklerinde Tanımlayıcı İstatistikler sütun seçimi artık hatasız geri yükleniyor; çok seçimli listelerdeki seçim ve işaretlenebilir seçenek grupları da betiğe yazılıp geri yükleniyor.
- Negatif binom GLMM: θ üst sınıra gittiğinde (aşırı yayılım yok) sonuçlar Poisson sınırından verilip Poisson/binom aile önerisiyle uyarı gösteriliyor; hesaplanamayan standart hatalar 0 yerine "—" basılıyor ve bu satırlarda z, p, güven aralığı ve anlamlılık verilmiyor.
- Türkçe ve İspanyolca arayüzde İngilizce kalan etiketler çevrildi: DFA'da ölçekli CFI/TLI/RMSEA, Satorra-Bentler ölçekleme katsayısı ve log-olabilirlik; YEM parametre tablosunda güven aralığı sütunları; karar ağacı metin çıktısında kök düğüm.
- Kararlılık: çok kısa seride koşullu kareler (CLS) kestirimli ARIMA ve sayısal olarak uydurulamayan DFA modelleri kütüphane iletisi yerine çevrilmiş bir hata iletisi verir.
- Arayüz metinlerinde geçen bir program adı kaldırıldı; ölçme değişmezliği puan testinin notunda yöntemin adı (tek serbestlik dereceli Lagrange çarpanı / puan testi) yazılır.
- Pozitif değerli GLM (Gamma, ters Gauss, Tweedie): terim testinde terim çıkarılarak kurulan model yakınsamaz ya da kurulamazsa bu satır artık uyarısız basılmaz; değerler "—" ve † ile gösterilir, çevrilmiş bir uyarı verilir. Ayar bloğu Tweedie dışı ailede güç yöntemi ve güç değeri isteklerinin ikisini de kaydeder.
- Cox regresyonu: Firth düzeltmesi açıkken tek terim olabilirlik oranı testi isteği artık sessizce düşmez; ayar bloğunda gerekçesiyle gösterilir. Tehlike oranı güven aralığının büyük sınırları bilimsel gösterim yerine düz ondalıkla yazılır.
- Adımsal diskriminant analizi (F ölçütü): çıkarma adımlarının p değeri artık hesaplanır.
- Rastgeleleştirme planı: ortak böleni olan bir atama oranının sadeleştirildiği (ör. 2:2 → 1:1) özete not olarak yazılır; yinelenen tabaka adı iletisi düzeltildi. Plan değişmez.
- ANOM: büyük toplam N ve grup n değerleri tam sayı olarak, küçük oranlar en az dört anlamlı basamakla yazılır.
- Karmaşık örneklem sıralı ve çok terimli lojistik regresyon: z dağılımı seçildiğinde Wald testlerinin p değeri artık verilir; eksik değer içeren sayısal sütunda alt evren değeri (ör. 1) doğru eşleşir; gözlem sayısı binlik ayırıcısız yazılır, Wald tablosundaki model etiketi kesilmez, not satırı yalnız gösterilen istatistikleri anar. Kesim noktası ikili modellerinden biri ayrıştığında oransal odds testi anlamsız değer basmaz, "uygulanamadı" notu verir.
- Kararlılık (Windows): bazı modül yükleme sıralarında parquet dosyası okunurken oluşabilen çökmeye karşı ilgili kütüphane erken ve sistem bellek ayırıcısıyla yüklenir.

Doğrulama: düzeltilen ve eklenen hesaplar bağımsız referans sonuçlarla karşılaştırıldı. YEM, DFA ve ölçme değişmezliğinde serbestlik derecesi, χ², uyum ölçüleri (ölçekli ve sağlam değerler dahil) ve puan testi; ARIMA'da log olabilirlik, katsayılar, standart hatalar ve otomatik seçilen model ile AICc; karar ağacında cp tablosu ve ağaç; LPA/LCA'da Entropi R², BCH karşılaştırması ve standart hatalar; panel regresyonda Hausman testi; karmaşık örneklem analizlerinde ağırlıksız tasarım referansla uyumludur. Her düzeltme için kalıcı regresyon testleri eklendi. Daha önce bağımsız olarak sınanmamış altı analiz (ANOM, tolerans aralıkları, pozitif değerli GLM, göreli risk, karmaşık örneklem sıralı ve çok terimli lojistik) ile dört ek analiz, internetten indirilen açık veriler ve bağımsız referans hesaplarla toplam yaklaşık 27 000 değer üzerinden karşılaştırıldı; bulunan hatalar bu sürümde düzeltildi.

Dayanıklılık: değişen 29 analiz bozuk, eksik ve küçük veri varyantları ile seçenek çiftleri üzerinde 4094 kez çalıştırıldı; ilk turda bulunan iki kütüphane iletisi (çok kısa seride CLS kestirimli ARIMA, sayısal olarak uydurulamayan DFA) çevrilmiş hata iletisine dönüştürüldü ve son turda ham istisna kalmadı. p değerleri [0, 1] aralığında, güven aralıkları tahmini içerir; zaman aşımına uğrayan koşular yalnız en büyük ayarlardır (ör. 10 000 bootstrap, K = 12).

---

## [2.5.0] — 8 Kasım 2026 · **Doğruluk ve Doğrulama Sürümü**

> "Çalışmadan, yorulmadan, üretmeden rahat yaşamak isteyen toplumlar; önce haysiyetlerini sonra hürriyetlerini ve daha sonra da istiklal ve istikballerini kaybetmeye mahkûmdurlar."
> — Mustafa Kemal Atatürk

MerQur 2.5.0, bağımsız doğrulama çalışmalarının (yayımlanmış makalelerin kör yeniden üretimi ve NIST StRD sertifikalı veri setleriyle doğruluk değerlendirmesi) bulgularına dayanır. Amacı hesap doğruluğunu ve sonuçların güvenilirliğini artırmak, bu çalışmalarda eksikliği görülen seçenekleri eklemektir. Yeni seçenekler varsayılan olarak kapalıdır.

Öne çıkanlar:
- Tam duyarlık: sonuç değerleri tam duyarlıkla saklanır, ekrandaki gösterim değişmez; çok küçük istatistik ve p değerleri anlamlı basamakla yazılır.
- Sonucu değiştiren düzeltmeler: veri yüklemede alt çizgili metin değerleri, probit analizinde doğal yanıt, GLMM/GEE ve eşbütünleşme testlerinde örneklem alt sınırları, Cox regresyonunda tam ayrışma.
- Yeni seçenekler: panel regresyonunda kümelenmiş standart hata için küçük örneklem düzeltmesi; doğrusal karma modelde gruplar arası–grup içi serbestlik derecesi; yuvalanmış MANOVA; otomatik ARIMA'da mevsimsel arama; Cox regresyonunda olabilirlik oranı testleri; sağlam regresyonda t istatistiği ve sabit terim çıkarımı; tek yönlü Dunn testi; makine öğrenmesinde hazır bölme sütunu ve gruplu çapraz doğrulama; Monte Carlo ve bootstrap için ayarlanabilir tohum; çoklu atamada etkileşim terimleri ve pasif atama.
- Çok gruplu doğrulayıcı faktör analizi ve ölçme değişmezliği hesaplarında belirgin hızlanma.
- Uyarı ve sonuç metinlerinde, betik formunun geri yüklenmesinde ve kararlılıkta küçük iyileştirmeler.

Düzeltilen ve eklenen öğeler bağımsız referans sonuçlarla karşılaştırılarak doğrulandı.

---

## [2.4.1] — 5 Kasım 2026 · **Düzeltme Sürümü**

> "Çalışmadan, yorulmadan, üretmeden rahat yaşamak isteyen toplumlar; önce haysiyetlerini sonra hürriyetlerini ve daha sonra da istiklal ve istikballerini kaybetmeye mahkûmdurlar."
> — Mustafa Kemal Atatürk

MerQur 2.4.1, iki analiz grubunda belirli veri yapılarında yanlış sonuç veren hataları giderir. Bu yapıların dışındaki verilerde sonuçlar değişmez.

Düzeltmeler (sonucu değiştiren):
- Varyans Bileşenleri, ANOVA (Tip I) yöntemi: çok terimli iç içe tasarımlarda büyük örneklemde (yaklaşık 1000 gözlemden sonra) kareler toplamları ve bileşen kestirimleri yanlış hesaplanıyordu. Sorun, tasarım matrisinin rankını belirleyen sayısal eşikteydi; eşik düzeltildi.
- Varyans Bileşenleri, REML ve ML yöntemleri: bir faktörün adı başka bir faktörün adının başlangıcıysa (ör. "pop" ve "popfam", "rep" ve "reppop") bileşenler birbirine karışıyordu. Ayrıca sıfır sınırında bileşen bulunan çok terimli modellerde kestirim en iyi çözüme ulaşmayabiliyordu. REML ve ML artık Karma Model analiziyle aynı hesap motorunu kullanır; bileşenler, standart hataları ve güven aralıkları aynı model uyumundan gelir.
- İki Yönlü ANOVA, ANCOVA (iki faktörlü) ve Çapraz Karma Model: bir faktör düzeyi birleşiminde hiç gözlem olmadığında (boş hücre) etkileşimin serbestlik derecesi fazla, Tip II kareler toplamı yanlış hesaplanıyor ve uyarı verilmiyordu. Boş hücreli tasarımda kareler toplamları artık iç içe modellerin karşılaştırmasıyla, serbestlik dereceleri yalnız dolu hücreler sayılarak hesaplanır ve sonuçta bu durum belirtilir. Tip III kareler toplamı boş hücrede tanımlı olmadığından bu durumda Tip II ya da Tip I seçilmesi istenir. Boş hücre içermeyen verilerde sonuçlar değişmez.

Düzeltilen analizler bağımsız referans sonuçlarla karşılaştırılarak doğrulandı (bir orijin–döl denemesi verisinde 432 varyans bileşeni ve kareler toplamı değerinin tamamı uyumlu); büyük örneklem, iç içe adlandırma ve boş hücre durumları için kalıcı testler eklendi.

---

## [2.4.0] — 5 Kasım 2026 · **Yeni Analizler ve Rastgeleleştirme Planı**

> "Çalışmadan, yorulmadan, üretmeden rahat yaşamak isteyen toplumlar; önce haysiyetlerini sonra hürriyetlerini ve daha sonra da istiklal ve istikballerini kaybetmeye mahkûmdurlar."
> — Mustafa Kemal Atatürk

MerQur 2.4.0 altı yeni analiz, bir deneme planlama aracı ve dört mevcut analize yeni seçenekler getirir; veri yüklemede metin olarak saklanmış sayıların okunmasını düzeltir. Yeni seçenekler varsayılan olarak kapalıdır; açılmadıkça önceki analizlerin doğru veride sayısal sonuçları değişmez. Çıktısı değişen yerler aşağıda ayrıca belirtilmiştir.

Yeni analizler:
- Gamma / Ters Gauss / Tweedie GLM (Regresyon): sürekli ve pozitif yanıt için genelleştirilmiş doğrusal model; Tweedie ailesi tam sıfır içeren sürekli yanıtı da modeller. Bağlantı seçimi (kanonik, log, ters, özdeşlik, ters kare), kategorik değişkenler, etkileşim terimleri ve referans düzeyi; Tweedie güç parametresi elle ya da profil olabilirlikle (güven aralığı ve profil grafiği). Ölçek: Pearson χ²/sd (varsayılan), sapma/sd ya da en çok olabilirlik; bilgi matrisi: beklenen (varsayılan) ya da gözlenen. Katsayı tablosu (Wald ya da profil olabilirlik güven aralığı, log bağlantıda exp(β)), sapma, AIC/BIC, sıfır modeline karşı F ve olabilirlik oranı testleri, terim testleri, artık tanıları; gözlenen–kestirilen, artık, Q-Q ve p profili grafikleri.
- Göreli Risk ve Prevalans Oranı (Log-Binom / Değiştirilmiş Poisson) (Regresyon): ikili sonuçta göreli risk ya da prevalans oranı, güven aralığı ve p değeri; log-binom model ya da değiştirilmiş Poisson (sağlam sandviç standart hata). Düzeltilmiş ve ham oranlar, kategorik maruziyetlerde düzey başına olay oranı, referans düzeyi ve olay kategorisi seçimi; orman grafiği. Log-binom model yakınsamazsa ya da kestirim sınırdaysa açık uyarı verilir; değiştirilmiş Poisson'a kendiliğinden geçilmez.
- Karmaşık Örneklem Sıralı Lojistik Regresyon (Karmaşık Örneklem): üç ya da daha çok düzeyli sıralı yanıt için kümülatif bağlantı modeli (lojistik, probit, tamamlayıcı log-log, log-log). Ağırlık, tabaka, küme, sonlu evren düzeltmesi ve alt evren modeli; Taylor doğrusallaştırmalı standart hatalar; eşikler, eğimler, odds oranları, ayarlı Wald F testleri ve orantılı odds varsayımı için tasarım tabanlı Brant türü test. Y düzeylerinin sırası kullanıcı tarafından verilebilir.
- Karmaşık Örneklem Çok Terimli Lojistik Regresyon (Karmaşık Örneklem): üç ya da daha çok kategorili nominal yanıt için genelleştirilmiş logit modeli; referans kategori seçimi, aynı tasarım seçenekleri, odds oranları, model geneli ve terim bazlı ayarlı Wald F testleri, orman grafiği.
- Tolerans Aralıkları (Normal ve Dağılımdan Bağımsız) (Tanımlayıcı): anakütle değerlerinin en az seçilen oranını seçilen güvenle kapsayan aralık; iki yanlı ya da tek yanlı, gruplara göre. Normal aralıkta kesin (Odeh) ya da Howe çarpanı; dağılımdan bağımsız aralıkta sıra istatistikleri ve elde edilen güven. Örneklem istenen güvene yetmezse sınırlar en küçük ve en büyük gözlemdir; bu durum tabloda işaretlenir, uyarıda gereken en küçük örneklem büyüklüğü yazılır. Histogram ve tolerans sınırları grafiği.
- Ortalamalar Analizi (ANOM) (Parametrik Testler): her grup ortalaması genel ortalamayla karşılaştırılır; dengeli ve dengesiz grup boyutları, oranlar için p-ANOM ve sayımlar için u-ANOM. Kritik değer benzetimsiz, kesin olarak hesaplanır. Grup sapmaları, düzeltilmiş p değerleri, sınır dışı gruplar ve ANOM grafiği.

Yeni araç:
- Rastgeleleştirme Planı (Araçlar > Hesaplayıcılar): veri gerektirmeyen deneme planlama aracı. Tam tesadüf, tesadüf blokları, Latin kare, faktöriyel (2–3 faktör), bölünmüş parsel ve klinik deneme randomizasyon listesi (basit, sabit ya da değişken büyüklüklü blok, tabakalı); dengesiz ayırma oranı (ör. 2:1). Tohum ve parsel numaralandırma seçenekleri; plan tablosu, renkli saha yerleşim şeması ve yöntem özeti; Excel, CSV ve Veri sekmesine aktarma. Aynı tohum ve aynı girdiler aynı planı üretir.

Mevcut analizlere yeni seçenekler:
- Cox Regresyonu, Firth düzeltmesi (cezalı olabilirlik): katsayılar cezalı kısmi olabilirlikten, güven aralıkları ve p değerleri profil cezalı olabilirlikten hesaplanır; ayrışma durumunda (ör. bir grupta hiç olay olmaması) da sonlu kestirim verir. Tabakalı modelde çalışır. Firth kestirimi Breslow bağ yöntemiyle tanımlıdır; Efron/kesin bağ, küme-sağlam standart hata ve adımsal seçim Firth ile birlikte uygulanmaz ve bu "İstenen ve uygulanan ayarlar" bloğunda yazılır. Standart Cox çalıştırmasında ayrışma belirtisi görülürse uyarılara Firth düzeltmesini öneren bir ileti eklenir.
- Diskriminant Analizi, adımsal seçim: yön (adımsal / ileri / geri) ve ölçüt (F-giriş/F-çıkış ya da p-giriş/p-kalma). Adım tablosuna kısmi R², Wilks Λ'nın p değeri ve ortalama karesel kanonik korelasyon sütunları eklendi. Önceki varsayılan ayar aynı seçimi ve aynı sayıları verir.
- Doğrusal Regresyon, tüm alt kümeler: en çok 15 aday terimin bütün alt kümeleri uydurulur; her model büyüklüğü için en iyi k model ve seçilen ölçüte göre (düzeltilmiş R², R², Mallows Cp, AIC, BIC) sıralama. Kategorik bir değişkenin kukla sütunları tek terim olarak birlikte girip çıkar. İstenirse ana regresyon çıktıları en iyi modelle verilir. Bu tablodaki AIC ve BIC hata kareler toplamından hesaplanır; ana modeldeki olabilirlik tabanlı değerlerden sabit bir farkla ayrılır, modellerin sırası aynıdır.
- Ağırlıklı Lojistik Regresyon (Karmaşık Örneklem), eksik değerli gözlemler: "Tasarımdan çıkar" (varsayılan; önceki davranış) ya da "Tasarımda tut (sıfır katkı)". İkinci seçenekte tabaka başına küme sayısı ve sonlu evren düzeltmesi tam tasarımdan hesaplanır; kestirimler aynı kalır, yalnız standart hatalar değişebilir.

Veri yükleme:
- Metin olarak saklanmış sayılar: ondalık ayırıcısı virgül olan sayılar (ör. `12,5`, `1.234,5`, `2,95e-13`; noktalı virgül ayırıcılı CSV ve metin olarak saklanmış Excel hücreleri) ve metin hücresine yazılmış sayılar artık sayıya çevrilir. Önceden bu sütunlar Veri sekmesinde "sayısal" görünüyor ama değerleri metin olarak kalıyordu; normallik, korelasyon, regresyon gibi formlar bu sütunları listelemiyordu.
- Karışık sütunlar: değerlerinin en az %90'ı sayı olan sütunlarda metin hücreli sayılar sayıya çevrilir, sayı olmayan hücreler (ör. "yok", "-") eksik sayılır. Çevrilen sütunlar ve eksik sayılan hücrelerin sayısı örnekleriyle yükleme günlüğüne yazılır. Birden çok virgül içeren hücreler (ör. çok seçimli yanıt `1,2,3`), baştaki sıfırı anlamlı kod sütunları (ör. `007`) ve tarih sütunları olduğu gibi kalır.
- Ondalık virgüllü CSV'de yalnız "53,9" gibi değerlerden oluşan bir sütun tarih sanılıp analiz formlarında seçilemiyordu; artık sayısal okunur (gerçek tarih sütunları etkilenmez). Bütün hücreleri ondalık virgüllü olan noktalı virgül ayırıcılı CSV dosyaları da artık tek sütun olarak okunmaz.

Diğer düzeltmeler:
- Koşullu Lojit: eksik değerler çıkarıldıktan sonra 2'den az seçeneği kalan ya da seçilen seçeneği düşen seçim kümeleri olabilirliğe katkı vermediği için artık notla analizden çıkarılır; önceden analiz tümüyle reddediliyordu. Eksiksiz veride sonuçlar değişmez.
- Coğrafi ağırlıklı regresyon (GWR): otomatik bant aramasına alt ve üst sınır seçenekleri eklendi (uyarlanır bantta komşu sayısı, sabit bantta uzaklık). Güvenli alt sınırın altındaki değer bu sınıra çekilir; MGWR'de ve elle bant girildiğinde sınırlar uygulanmaz. Her iki durum da "İstenen ve uygulanan ayarlar" bloğunda belirtilir.
- Terim birliği: bütün analizlerde bağımlı değişken alanları "Bağımlı değişken", açıklayıcı değişken alanları "Bağımsız değişkenler" olarak adlandırıldı (önceden "Hedef sütun", "Yordayıcılar", "Bağımsız (Özellikler)" gibi farklı adlar kullanılıyordu). "Çoklu Doğrusal Regresyon" adı "Doğrusal Regresyon", "Lojistik Regresyon" adı "İkili Lojistik Regresyon" oldu. Hesaplar ve kayıtlı betikler değişmez.
- Anket önizlemesi: ölçekli (Likert) ve matris sorularda satırlar seçeneklerle hizalı görünür; tablonun ayrı kaydırma çubuğu kaldırıldı, uzun ifadeler alt satıra geçer.
- Getis-Ord Gi* artımlı uzamsal otokorelasyon (ISA) seçeneğinin ipucunda tablonun açıldığı pencere doğru adla ("Tablo / Grafik") yazıldı; Türkçe ayar bloğunda bir ifade düzeltildi.
- macOS ve Linux paketleri: `.sav`, `.dta`, `.sas7bdat`, eski Excel ve Parquet okuyucuları ile sağkalım, GWR/MGWR, yapısal eşitlik yardımcıları ve PowerPoint dışa aktarımı pakete eklendi (2.3.2'nin yeniden derlenmiş macOS ve Linux paketlerinde de yayımlandı).

Sonuçlarda değişen noktalar:
- Veri yükleme: yukarıdaki durumlarda önceden seçilemeyen sütunlar artık sayısal okunur ve analizlerde kullanılabilir; karışık sütunlarda sayı olmayan hücreler eksik değer olarak işlenir.
- Diskriminant Analizi: sabit bir değişken adımsal seçime artık girmez (önceden tanımsız F ile girebiliyordu); tek değişkenli Wilks tablosu sabit değişkende hata vermek yerine "—" yazar. Yalnız bozuk veride sonuç değişir.

Doğrulama: Yeni analizler ve seçenekler, aynı veri ve aynı tanımla bağımsız referans uygulamaların sonuçlarıyla karşılaştırıldı (yayımlanmış veriler dahil: McCullagh ve Nelder pıhtılaşma verisi, Hosmer ve Lemeshow düşük doğum ağırlığı verisi); katsayı, standart hata, güven aralığı ve test istatistikleri basılan basamakta aynıdır. Tanımın ayrıştığı noktalar (ör. sıralı modelde eğimlerin işaret kuralı, Tweedie'de güç parametresi sabitken verilen standart hatalar, p-/u-ANOM'un klasik normal yaklaşımlı tanımı) sonuç notlarında açıklanır.

---

## [2.3.2] — 2 Kasım 2026 · **Kararlı Sürüm**

> "Çalışmadan, yorulmadan, üretmeden rahat yaşamak isteyen toplumlar; önce haysiyetlerini sonra hürriyetlerini ve daha sonra da istiklal ve istikballerini kaybetmeye mahkûmdurlar."
> — Mustafa Kemal Atatürk

MerQur 2.3.2 kararlı sürümdür. Yayımlanmış çalışmaların verileriyle yapılan bağımsız, kör yeniden üretim doğrulamasında bulunan hatalar düzeltildi; programdaki bütün analizlerin seçeneklerinin gerçekten uygulanıp uygulanmadığı tek tek denetlendi. Varsayılan ayarlarla ve sorunsuz veride sonuçların büyük çoğunluğu değişmedi; sonucu değişen yerler aşağıda belirtilmiştir.

**Bağımsız kör yeniden üretim doğrulamasında bulunan hatalar**

- Sayım regresyonu (negatif binom): sıfırı bol verilerde θ'nın en çok olabilirlik kestirimi uyarısız olarak üst sınıra (Poisson'a) gidebiliyor; omnibus LR χ² negatif çıkıyor, Tip III testleri ve standart hatalar yanlış oluyordu. θ artık gerçek en büyük değere ulaşır; kestirimin sorunsuz yakınsadığı verilerde sonuç değişmez. Aynı düzeltme nedensel aracılığın negatif binom modeline de uygulandı.
- Açımlayıcı faktör analizi (polikorik korelasyon, çift bazında eksik veri): "çift bazında" seçildiğinde polikorik matris yine liste bazında hesaplanıyordu ve Bartlett testinin n'si tutarsızdı. Matris artık gerçekten çift bazında hesaplanır; KMO ve Bartlett değerleri değişir.
- Cronbach alfa: çift bazında seçiliyken sıralı (ordinal) α da artık çift bazında hesaplanan polikorik matristen elde edilir (önceden liste bazında ve etiketsizdi).
- Açımlayıcı faktör analizi, eğik döndürme: "Döndürme KT" sütununun neyi gösterdiği belirsizdi. Sütun artık diag(ΦP′P) olarak etiketlenir ve yanına yapı matrisinin kareler toplamı (ΣS²) eklenir; "toplanamaz" notu yalnız eğik döndürmede basılır. Sayılar değişmedi.
- MANOVA (çapraz desen): hesap yapılamadığında gerçek neden (boş hücre, tekil tasarım matrisi, yetersiz hata serbestlik derecesi) açıkça yazılır; önceden genel bir "post-hoc hesaplanamadı" iletisi veriliyordu.
- Zaman serisi, otomatik ARIMA: aday modeller yakınsama denetimi yapılmadan karşılaştırılıyordu; girdideki çok küçük farklar seçilen modeli değiştirebiliyordu. Yakınsamayan aday güçlendirilmiş ayarlarla yeniden kestirilir, yine yakınsamazsa bir notla dışlanır.
- Doğrulayıcı faktör analizi, ölçme değişmezliği: MLM kestiricisi seçildiğinde değişmezlik basamakları sessizce ML ile kestiriliyordu. Artık seçilen kestirici (ML, MLM, MLR) uygulanır; MLM'de ölçekli χ² ve Satorra-Bentler (2001) fark testi kullanılır, tablo başlığı kestiriciyi ve fark testini yazar. ML ve MLR sonuçları değişmedi.
- DFA/YEM, çok gruplu model: yakınsamayan grupta imkânsız değerler (χ² = 0, negatif R², sıfır standart hata) yalnız bir uyarıyla raporlanıyordu. Model kovaryans matrisinin artık pozitif tanımlı olması gerekir; yakınsama olmazsa ikinci bir başlangıç değeri denenir, yine olmazsa sorunlu grubun adıyla açık bir hata verilir.
- Panel regresyonu, iki yönlü sabit etkiler: grup içi, gruplar arası ve genel R² zaman etkileri dışarıda bırakılarak hesaplanıyordu. Artık zaman etkilerini içeren yaygın tanımla hesaplanır; zaman etkileri hariç içsel R² ayrı bir satırda verilir. Tek yönlü ve diğer modeller değişmedi.
- Veri sekmesinde "kategorik" olarak işaretlenen sayısal kodlu sütunlar (1/2/3 gibi) 50 analizde yok sayılıyor ve tek bir sayısal terim olarak kullanılıyordu. İşaret artık analizlere taşınır; yalnız sayısal girdi kabul eden alanlarda açık bir uyarı verilir. İşaretsiz veride sonuçlar değişmez.
- Ki-Kare Bağımsızlık ve Çapraz Tablo: sıfır hücreli 2×2 tabloda iki panel farklı ve etiketsiz odds oranı veriyordu. İkisi de artık Haldane–Anscombe düzeltmesi (bütün hücrelere +0,5) ve Woolf güven aralığıyla aynı sonucu verir; düzeltme açıkça belirtilir, ham odds oranı not olarak yazılır. Sıfır hücresi olmayan tablolarda sonuç değişmez.
- Probit (LD/ED): heterojenlik düzeltmesi Fieller güven sınırlarına uygulanmıyordu. Artık sınırlar da ölçek katsayısı ve t kritik değeriyle hesaplanır; isteğe bağlı heterojenlik eşiği (her zaman / uyum p < 0,15 / p < 0,10) eklendi. Ölçek uygulanmadığında sonuçlar aynıdır.
- Tek yönlü ANOVA (Welch): tek gözlemli ya da varyansı sıfır olan bir grup varken Welch istendiğinde uyarı verilmeden klasik F'ye dönülüyordu. Artık Welch "hesaplanmadı" olarak gösterilir ve etkilenen grup belirtilir; klasik F yalnız ayrı etiketli bir bilgi satırında yer alır. Aynı ilke Brown-Forsythe, Welch kontrastları ve Games-Howell için de uygulandı.
- Karmaşık örneklem lojistik regresyonu: tam ya da yarı-tam ayrışma uyarısı yoktu; artık ayrışmaya yol açan değişkenin adıyla uyarı verilir. Katsayılar ve standart hatalar değişmedi.
- Gizil sınıf / gizil profil analizi: "LMR p" ki-kare yaklaşımıyla hesaplanıyordu. Artık Vuong-Lo-Mendell-Rubin olabilirlik oranı testi ve düzeltilmiş LMR, ağırlıklı ki-kareler toplamı dağılımıyla hesaplanır (varsayılan sandviç kovaryans; Hessian seçenek olarak).

**Yeni ilke: "İstenen ve uygulanan ayarlar" bloğu**

- Seçilen bir seçenek (kestirici, düzeltme, model, eksik veri yöntemi, değişken türü vb.) uygulanamıyorsa artık sessizce başka bir yönteme geçilmez ya da seçenek yok sayılmaz. Sonuç metninin başındaki "İstenen ve uygulanan ayarlar" bloğunda istenen değer, uygulanan değer ve nedeni yazılır. Blok Sonuçlar sekmesine, sonuç geçmişine, proje dosyasına ve Word/PDF/rapor çıktılarına da yansır. Bütün seçenekler uygulanabildiğinde çıktı önceki sürümle aynıdır.
- Bütün analizlerin seçenekleri tek tek denetlendi; bir seçeneğin yalnız belirli koşullarda etkili olduğu durumlar (ör. Yates düzeltmesi yalnız 2×2 tabloda) bu blokta ya da sonuç notunda belirtilir; bağımlı seçenekler yalnız etkili olduklarında etkin görünür.

**Seçenek denetimiyle bulunan ve artık gerçekten uygulanan seçenekler**

- Sağlam regresyon (MM): ayar sabiti, en çok yineleme, ağırlık işlevi (Tukey, Hampel) ve ölçek kestiricisi yok sayılıyordu; artık uygulanır.
- Mekânsal otoregresif model: SDM ile GMM/S2SLS (sağlam standart hatalı seçenek dahil) sessizce en çok olabilirlik kestirimine dönüyordu; artık gerçekten GMM/S2SLS ile kestirilir.
- Kantil regresyon: eğim eşitliği testi seçilen çekirdek (Powell) standart hatasıyla yapılır.
- Tekrarlı ölçümler ANOVA (tek faktör): ikili karşılaştırmalarda seçilen düzeltme (LSD, Šidák; Holm eklendi) gerçekten uygulanır.
- Çoklu karşılaştırma: referans grup her değişiklikte uygulanır (önceden yalnız alandan çıkıldığında).
- Doğrusal regresyon: uyum eksikliği testi ağırlıklı (WLS) modelde de yapılır.
- Ridge ve Lasso: otomatik α kapalıyken de seçim ölçütü (GCV, HKB, L-W, k-kat λ_min / λ_1SE) ve çapraz doğrulama kat sayısı uygulanır; önerilen α ayrı bir bölümde bildirilir.
- Sayım regresyonu: sağlam (sandviç) kovaryans sıfır-şişirilmiş ve engel modelinin sıfır bölümünde de uygulanır.
- k-ortalamalar kümeleme: en çok yineleme sayısı uygulanır.
- Aracılık ve düzenleyicilik: koşullu dolaylı etki eğrisinde BCa seçildiğinde BCa sınırları hesaplanır (önceden yüzdelik); elle girilen düzenleyici değerleri uygulanır; yol analizi ve çok düzeyli aracılıkta kategorik işaretli değişkenler gösterge değişkenleriyle kodlanır.
- Çok lokasyonlu tesadüf blokları deneme analizi: Çeşit×Lokasyon rastgele seçeneği yok sayılıyordu; artık uygulanır (Çeşit F'i Çeşit×Lokasyon kareler ortalamasına karşı sınanır).

**Ek düzeltmeler**

- Çok düzeyli aracılık (yığılmış model): belirlenemez durumda düzeyler arası doğrudan etkinin güven aralığı ve p değeri sessizce normal (z) yaklaşımına düşüyor, θ standart hatası aşırı büyük basılıyordu. Satterthwaite serbestlik derecesi ve θ standart hatası artık genelleştirilmiş ters ile sonlu hesaplanır.
- GEE: zaman değişkeni aynı zamanda yordayıcı olarak seçildiğinde kategorik değişken sessizce sayısala çevriliyordu; düzeltildi.
- Hızlı panel değişiminde (ROC, TSS, karışıklık matrisi, karmaşık örneklem lojistik, t-SNE/UMAP) program ara sıra uyarısız kapanabiliyordu; giderildi.
- Sonuç geçmişi paneli: son kart gizlendikten sonra görülebilen çökme giderildi.
- Susturulan yakınsama uyarıları (sağkalım, çoklu atama, yardımcı uyumlar, MGWR geri uydurma vb.) artık sonuçta görünür; tekil matriste sözde ters kullanıldığında bu belirtilir.
- Lojistik ve sayım regresyonuna profil olabilirlik güven aralığı seçeneği eklendi (varsayılan Wald; mevcut sonuçlar değişmez).
- Türkçe metinlerde kalan İngilizce terimler çevrildi (ör. "robust" → "sağlam", "posterior" → "sonsal").

---

## [2.3.1] — 30 Ekim 2026 · **Düzeltme Sürümü**

- Özel kontrast (L matrisi): kontrast ifadesinde parantez, bölme, sayıyla çarpma, tekli eksi ve iç içe parantez kullanılabilir; örneğin `(A + B)/2 - C` artık `0.5*A + 0.5*B - C` ile aynı satırı verir. Eski biçimde yazılmış kontrastların sonucu değişmedi. Eşleşmeyen parantez, iki katsayının çarpımı ve sıfıra ya da katsayıya bölme çevrilmiş bir hata iletisiyle bildirilir.
- Program kapanışı: uzun bir oturumdan sonra (özellikle Harita sekmesi kullanıldıysa) kapatırken ara sıra görülen Windows hata penceresi (erişim ihlali) giderildi. Ana pencere artık çıkış temizliğinden önce düzenli biçimde kapatılıyor. Analiz sonuçları ve kaydedilen dosyalar etkilenmiyordu.
- Likert analizi: otomatik ölçek aralığında çok büyük bir aykırı değer varsa program takılmak yerine açık bir hata iletisi veriyor.
- MGWR: değişkene özgü bant araması altın oran yerine GWR'deki global yöntemle (kaba tam ızgara + en iyi noktaların çevresinde rafine) yapılır; başlangıç bandı ve geri uydurmanın her adımı bu yöntemi kullanır. Altın oran araması küçük ölçekli bantları bulamayıp yerel çözümde kalabiliyordu; MGWR bantları, AICc ve buna bağlı tüm MGWR sonuçları değişebilir (yeni çözümün AICc'si daha küçüktür). n > 2000 gözlemde hız için önceki yöntem kullanılır ve bir notla belirtilir.
- GWR yerel R²: varsayılan tanım (harita, dağılım) değişmedi; sonuç notunda tanımı verilir. Yerel sonuç tablosuna ikinci tanım olarak "Yerel R² (yerel uyum)" sütunu (her noktanın kendi ağırlıklı yerel regresyonunun uyumu) eklendi.
- GWR yerel koşul sayısı (CN): tek açıklayıcı değişkenli modelde artık hesaplanır (önce sessizce boş kalıyordu); tanımı çok açıklayıcılı durumla aynıdır ve sonuç metninde bir notla verilir. Tek açıklayıcıda yerel VIF tanımsızdır.
- GWR Monte Carlo yerel katsayı değişkenliği testi: p değeri artık (b + 1)/(N + 1) ile hesaplanır (Phipson & Smyth 2010; b: gözlenen standart sapmayı aşan permütasyon sayısı, N: permütasyon sayısı). Önceki b/N tanımı hiçbir permütasyon aşmadığında p = 0 veriyordu; şimdi en küçük p = 1/(N + 1). Bütün Monte Carlo p değerleri biraz değişir; tanım sonuç notunda verilir.
- GWR yerel sonuç tablosuna ikinci yerel koşul sayısı sütunu "Yerel CN (W½X)" eklendi: sütunları birim uzunluğa ölçeklenmiş W^½X matrisinin koşul sayısı. Varsayılan CN (W·X tanımı) ve diğer sonuçlar değişmedi; iki tanım sonuç notunda verilir. MGWR'de bu sütun yoktur.
- Hiyerarşik Bayesçi regresyon: seçilen grup değişkeni ya da iç içe alt grup gözlem sayısının yarısından fazla düzey oluşturuyorsa (düzey başına ortalama iki gözlemden az) ya da tamsayı olmayan sayısal değerler içeriyorsa, hesaptan önce çevrilmiş bir uyarı gösterilir ve "Yine de çalıştır" ile "İptal" seçenekleri sunulur; aynı uyarı sonuç notlarına da yazılır. Önceden böyle bir seçim (ör. yaşın alt grup olarak seçilmesi) uyarısız olarak dakikalarca sürebiliyordu. Sayısal sonuçlar değişmedi.
- Komut satırından betik çalıştırma (`--run`) ya da programın konsolsuz başlatılması: bazı Qt iletilerinde program uyarı vermeden kapanabiliyordu; giderildi.
- macOS: 2.3.0'ın macOS paketleri (Intel ve Apple Silicon) macOS 12–13'te açılır açılmaz kapanıyordu; sayısal kütüphaneler eski macOS sürümleriyle uyumlu biçimde paketlendi ve derlemeye en düşük sürüm denetimi eklendi.
- Karma modeller (LMM, GLMM, GEE, iç içe ve çapraz LMM): kestirilmiş marjinal ortalamalarda iki yeni seçenek. "Düzey sırası" alanına ör. `zaman: Hafta1, Ay1, Ay3; grup: Kontrol, Tedavi` yazılırsa EMM tabloları, basit etki karşılaştırmaları, ikili karşılaştırma listeleri ve EMM çizgi grafiği bu sırayı izler (önceden düzeyler alfabetik sıralanıyordu, ör. Ay1, Ay3, Hafta1); yazılmayan düzeyler sona eklenir, bilinmeyen faktör ya da düzey uyarıyla yok sayılır. Kestirimler ve referans düzeyi değişmez; yalnız sıra ve karşılaştırma yönü (A − B) değişir. LMM, GLMM ve GEE'de "Düzeltme kapsamı" seçeneği: ikinci EMM faktörünün düzeylerindeki ikili karşılaştırmalar her düzeyde ayrı aile (varsayılan, önceki davranış) ya da tüm karşılaştırmalar tek aile olarak düzeltilebilir (ör. 2 grup × 3 zamanda Bonferroni p = min(1, 3·p)); Tukey tek aile kapsamında tanımlı olmadığından Šidák uygulanır ve sonuçta belirtilir. Seçilen kapsam karşılaştırma başlığında yazılır. EMM ikili karşılaştırmalarındaki p düzeltmesi listesine Holm (adım adım azalan Bonferroni) eklendi: tek faktörlü karşılaştırmalarda tüm ikili karşılaştırmalar, basit karşılaştırmalarda seçilen kapsama göre her düzey ya da tüm karşılaştırmalar tek aile olarak düzeltilir; GLMM ve GEE'de yanıt ölçeği karşılaştırmaları da aynı ailede düzeltilir. Ham p, farklar ve güven aralıkları değişmez (güven aralıkları hiçbir yöntemde düzeltilmez); varsayılan Bonferroni olarak kalır. Seçenekler boş bırakıldığında sonuçlar değişmedi.

- Dil: program ilk açılışta işletim sisteminin arayüz diline göre açılır (Türkçe → Türkçe, İspanyolca → İspanyolca, diğer tüm diller → İngilizce); önceden her zaman İngilizce açılıyordu. Ayarlar'da seçilmiş bir dil korunur. Windows kurulum sihirbazı artık dil sormaz, aynı kurala göre Türkçe, İspanyolca ya da İngilizce açılır; lisans sözleşmesi sayfası da sihirbazın dilinde gösterilir (İspanyolcada İngilizce metin).
---

## [2.3.0] — 29 Ekim 2026 · **Düzenleyicilik ve Aracılık**

> "Çalışmadan, yorulmadan, üretmeden rahat yaşamak isteyen toplumlar; önce haysiyetlerini sonra hürriyetlerini ve daha sonra da istiklal ve istikballerini kaybetmeye mahkûmdurlar."
> — Mustafa Kemal Atatürk

> v1.0.0 ile aynı DOI tescili (2026/18517) altında yayımlanır.

MerQur 2.3.0, düzenleyicilik (moderasyon) ve aracılık (mediasyon) analizlerini yeni "Düzenleyicilik ve Aracılık" kategorisinde toplar ve beş yeni analiz getirir. Aracılık ve Yol Analizi bu kategoriye taşındı. Önceki analizlerin doğru veride sayısal sonuçları değişmedi; çıktısı değişen yerler aşağıda ayrıca belirtilmiştir.

Koşullu Süreç Motoru: Düzenleyicilik ve Aracılık analizleri, Hayes'in koşullu süreç modellerinin 1–92 numaralı şablonlarını kestiren ortak bir motor üzerinde çalışır. Koşullu doğrudan ve dolaylı etkiler, basit eğimler, Johnson-Neyman bölgeleri, düzenlenmiş aracılık indeksi ve dolaylı etki kontrastları; yüzdelik ve BCa bootstrap ile Monte Carlo güven aralıkları; kovaryatlar, çok kategorili X ve W, ikili bağımlı değişkende lojistik model ve ölçüm hatası düzeltmesi bulunur.

Yeni analizler:
- Düzenleyicilik Analizi (Model 1–3): basit eğim tabloları, Johnson-Neyman bölgesi ve etkileşim grafikleri.
- Çok Düzeyli Aracılık: 1-1-1, 2-1-1 ve 2-2-1 tasarımları; rastgele eğimler, küme içi/küme ortalaması merkezleme, Kenward-Roger ve Satterthwaite serbestlik dereceleri, Monte Carlo güven aralıkları.
- Nedensel Aracılık Analizi: ortalama nedensel aracılık etkisi (ACME) ve doğrudan etki (ADE), VanderWeele ayrıştırması, X × M etkileşimi ve duyarlılık analizi.
- Çok Düzeyli YEM ile Aracılık (MSEM): rastgele kesişimli model, gizil küme ortalamaları ve en çok olabilirlik; 1-1-1, 2-1-1 ve 2-2-1 tasarımları; düzey içi ve düzey arası dolaylı etkiler.
- Bayesçi Aracılık Analizi: Model 4, 6, 7 ve 14; sürekli ve ikili bağımlı değişken; sonsal dağılımdan eşit kuyruklu ve en yüksek yoğunluk (HDI) inanılırlık aralıkları ve düzenlenmiş aracılık indeksi.

Aracılık ve Yol Analizi: Aracılık ve Koşullu Süreç Analizi paneli Koşullu Süreç Motoruna geçirildi. Yol Analizi'ne özgül dolaylı, toplam dolaylı ve toplam etkiler (delta yöntemi ve bootstrap güven aralıkları) eklendi; doğrudan, dolaylı ve toplam etkiler artık seçilen kestirim yöntemiyle tek bölümde verilir.

Doğrulama: Yeni analizler R, SAS ve SPSS ile ve internetten indirilen yayımlanmış verilerle (Hayes 2022 kitabının verileri dahil) karşılaştırılarak doğrulandı. Teknik not ve doğrulama veri paketi bu sürümün dosyaları arasındadır.

Arayüz: Uzun süren analizler (yeniden örnekleme, makine öğrenmesi, zaman serisi, YEM) bir ilerleme penceresiyle çalışır ve İptal ile durdurulabilir. Menüdeki "YENİ" rozetleri kaldırıldı. Türkçe arayüzde analiz adları, sonuç tablosu başlıkları ve iletiler Türkçeleştirildi ve terimler birleştirildi (ör. kestirim, sağlam, önsel/sonsal, inanılırlık aralığı, sapma, yordayıcı); arayüz metinlerinden program ve paket adları kaldırıldı. Hakkında penceresine APA 7 biçiminde atıf metni eklendi (sürüm numarası çalışan sürümden alınır).

Sonuçlarda değişen noktalar:
- Aracılık: "tam / kısmi aracılık" sınıflaması kaldırıldı. Karar satırı artık "dolaylı etki anlamlı / anlamlı değil" biçimindedir ve bir açıklama notu eşlik eder.
- Aracılık ve koşullu süreç modellerinde ikili bağımlı değişkenli lojistik model, R'deki yakınsama ölçütüyle (ardışık sapma farkı, 1e-8) kestirilir; yineleme sınırı etkilidir ve model yakınsamazsa not verilir.
- Yol Analizi: MLM kestiriminde dışsal değişkenler sabit alınır (fixed.x); yol katsayılarının standart hataları, ölçekli χ² ve dolaylı etki standart hataları R lavaan MLM ile aynıdır ve önceki sürümden küçük ölçüde farklı olabilir. Bootstrap güven aralığı uçları yüzdelik enterpolasyonla hesaplanır.
- Anket frekanslarında "Wald (simetrik)" oran güven aralığı %95 düzeyinde de uygulanır (önceden bu düzeyde logit aralığı kalıyordu).
- VAR: APA özeti, artıklarda otokorelasyon bulunup bulunmadığını portmanteau testinin sonucuna göre yazar (önceden her durumda "otokorelasyon yok" yazıyordu); tanı gecikmesi gözlem sayısına ulaştığında portmanteau testi atlanır.

---

## [2.2.0] — 26 Ekim 2026 · **Çok Lokasyonlu Tesadüf Blokları ve Dayanıklılık Turu**

> v1.0.0 ile aynı DOI tescili (2026/18517) altında yayımlanır.

MerQur 2.2.0 bir yeni analiz getirir ve bütün analizlerin bozuk, eksik ya da uç verilerle sistematik olarak sınandığı bir dayanıklılık turunun düzeltmelerini içerir. Doğru veride analizlerin sayısal sonuçları değişmedi; çıktısı değişen yerler aşağıda ayrıca belirtilmiştir.

Yeni analiz: Çok Lokasyonlu Tesadüf Blokları (Birleştirilmiş Varyans Analizi). Tarımsal değerleri ölçme ve çeşit denemelerinde kullanılan standart çizelgeyi (lokasyon başına F, VK, AÖF, harf grupları; birleşik ortalamalar) ve birleştirilmiş varyans analizini (lokasyon sabit ya da rastgele) üretir. SAS ve R'daki seçeneklerin tamamı bulunur: on ortalama ayrımı yöntemi, Dunnett, aday-standart ve serbest kontrastlar, dilim analizi, etki büyüklükleri, sıra tabanlı testler, varyans homojenliği ve normallik tanıları, Tip I-IV kareler toplamı, LS-ortalamalar, karma model (REML, ML, TYPE3, MIVQUE0; Kenward-Roger ve Satterthwaite), lokasyon başına hata varyansı, dönüşümler, kayıp parsel (Yates), kovaryat ve çeşit × çevre etkileşimi ile stabilite analizleri (AMMI, GGE biplot, Eberhart-Russell, Finlay-Wilkinson ve on bir parametrik ve sıra tabanlı istatistik). Yirmi iki grafik türü vardır. Sonuçlar SAS 9.4 ve R ile karşılaştırılarak doğrulanmıştır; teknik not ve SAS karşılaştırması bu sürümün dosyaları arasındadır.

Veri sayfası: Program açıldığında boş bir veri giriş sayfası gelir (sütunlar var1, var2…, satırlar 1, 2, 3…); veri yazılabilir ya da Excel ve benzeri programlardan yapıştırılabilir. Sayfa kenara gelindikçe ve yapıştırılan veri sığmadığında kendiliğinden büyür; yapıştırılan ilk satır metinse sütun adı olarak kullanılması önerilir. Virgüllü ondalıklar (3,5) sayıya çevrilir; yalnız sayı içeren sütunlar sayısal, diğerleri kategorik olur ve tür, sütun başlığı menüsünden değiştirilebilir. Boş sütunlar ve sondaki boş satırlar analize ve kayda girmez. Dosya yapıştırmasında da tablo sınırı dışına taşan veri artık reddedilmez.

Rapor: Word, PDF, HTML, LaTeX ve Excel raporlarına her kartın Sonuçlar sekmesindeki metin eklenir (varsayılan açık).

Dayanıklılık turu: 132 analizin her biri, küçük örneklem, eksik değer, boş hücre, sabit sütun, tek düzeyli faktör, dengesiz tasarım, aykırı değer ve yinelenen satır içeren veri varyantlarıyla ve her seçeneğiyle çalıştırıldı (yaklaşık 9.000 koşu); ayrıca p değerlerinin [0, 1] aralığında, güven aralıklarının doğru sırada, bilgi ölçütlerinin −2LL'den büyük olduğu ve Türkçe ile İngilizce arayüzün aynı sayıları verdiği denetlendi. Bulunan çökmeler ve İngilizce kalan kütüphane iletileri çevrilmiş, açıklayıcı uyarı ya da hata iletilerine dönüştürüldü; hesaplanamayan (tanımsız) değerler "nan" ya da "inf" yerine "—" ve bir dipnotla gösteriliyor; Türkçe arayüzde kalan İngilizce etiketler çevrildi. Bu tur bundan sonra her sürümün öncesinde tekrarlanacak.

Sonuçlarda değişen noktalar:
- Uç verilerde anlamsız sonuç basılmıyor. Sabit bağımlı değişkende t-testleri, ANOVA, ANCOVA, karma modeller, MANOVA, permütasyon testi, ICC, kantil regresyon, Tobit ve çok lokasyonlu tesadüf blokları, R ve SAS'ın davrandığı gibi açıklayıcı bir hata ya da "—" verir (önceki sürümlerde bazı durumlarda kayan nokta gürültüsünden anlamsız F ya da t değerleri basılabiliyordu). Çapraz tabloda satır ya da sütun tek düzeyliyse ki-kare istatistiği hesaplanmaz (SAS PROC FREQ gibi); frekans tablosu gösterilir. Varyans bileşenlerinde tanımlanamayan bileşen için açıklayıcı hata verilir.
- Anket analizleri R `survey` paketi gibi davranır: 1'den küçük sonlu popülasyon düzeltmesi (FPC) değerleri örnekleme oranı olarak yorumlanır; negatif ağırlıkta ortalama, toplam ve frekans sonuç verir, regresyon modelleri R'deki gibi durur; anket regresyonunda sabit bir yordayıcı modelden düşülür ve "kestirilemez" olarak gösterilir.
- Karma modelde sabit sayısal kovaryat, lme4'teki gibi modelden düşülür ve uyarı verilir; MANOVA'da sabit bağımlı değişken SAS gibi düşülür.
- Çok lokasyonlu tesadüf bloklarında karma model ve rastgele çeşit seçildiğinde BIC değeri düzeltildi (SAS ile aynı) ve bu seçenekte ikili fark tablosu verilmez (rastgele faktörün LS-ortalaması yoktur).
- İki grup permütasyon testinde ve klasik t satırında fark, 2.1.2'den beri olduğu gibi veride ilk görünen gruptan ikinciye doğru alınır; tek yönlü p değerleri bu yöne göredir.
- Anket Cox regresyonunda (Survey-PHREG) tasarım serbestlik derecesi 0 ya da negatifse (PSU sayısı tabaka sayısını aşmıyorsa) katsayıların p değeri ve güven aralığı ile global Wald testi R gibi "—" ve açıklayıcı bir notla gösterilir (önceden serbestlik derecesi 1 alınıyordu); tek PSU'lu kümede oluşan çökme giderildi. Coğrafi ağırlıklı regresyonda sonsuz yerel koşul sayısı "—" ve bir notla gösterilir.
- Normallik ve betimsel istatistikte n = 3 için çarpıklığın standart hatası gösterilir (SPSS ile aynı).

Güncelleyici: Uygulama içi güncelleyici merqur.sdu.edu.tr adresine ulaşamadığında sürüm bilgisini GitHub sürüm sayfasından okur. 2.2.0'dan önceki sürümlerde site erişilemezken yeni sürüm GitHub sürüm sayfasından elle indirilebilir.

---

## [2.1.2] — 23 Ekim 2026 · **3 Boyutlu Grafikler ve Grafik Düzeltmeleri**

> v1.0.0 ile aynı DOI tescili (2026/18517) altında yayımlanır.

MerQur 2.1.2'de yeni analiz eklenmedi; sürüm, grafik katmanını büyüten ve bütün grafiklerin tek tek gözden geçirilmesiyle bulunan sorunları gideren bir sürümdür. Analizlerin hesaplama yöntemleri değişmedi; çıktısı değişen yerler aşağıda ayrıca belirtilmiştir.

3 boyutlu grafikler: Grafik Stüdyosu'na 3B saçılım (tabana izdüşüm seçeneğiyle), 3B yüzey (üçgen yüzey, ızgara enterpolasyonu ve ikinci derece uydurma), kontur, iki değişkenli yoğunluk yüzeyi ve 3B histogram eklendi; 3B grafikler döndürme animasyonu (GIF; ffmpeg kuruluysa MP4) ve etkileşimli HTML olarak dışa aktarılabiliyor. Analiz panellerine 3B seçenekler geldi: yanıt yüzeyi regresyonunda 3B yüzey; PCA, faktör analizi, MDS ve uyum analizinde 3B skor, yük ve biplot; doğrusal, lojistik, GAM, LOESS, sayım, kantil, sağlam, ridge/lasso/düzenlileştirilmiş, doğrusal olmayan, probit, tobit, sıralı ve çok kategorili lojistik regresyonda iki yordayıcılı 3B yüzey; Cox ve parametrik sağkalımda S(t|x) yüzeyi; makine öğrenmesinde 3B kısmi bağımlılık ve karar yüzeyi; Bayesçi modellerde ortak sonsal yüzey; kümeleme, diskriminant, t-SNE, UMAP, CCA ve PLS'de 3B gösterim; Harita sekmesinde kriging/IDW ve çekirdek yoğunluğu yüzeyleri; güç analizinde güç yüzeyi.

Grafik Stüdyosu kataloğu tamamlandı: yatay sütun, lolipop, şerit, hexbin, paralel koordinat, korelasyon matrisi, basamak, yığılmış alan, ağaç haritası, güneş patlaması, buz sarkıtı, daire paketleme, dendrogram, ağ, radar, kutupsal, Gantt, şelale, akış (streamgraph), Sankey ve alüvyon, sırt, çift ve hata çubuğu grafikleri ile takvim ısı haritası eklendi ya da menüye bağlandı; kaydetme PNG, SVG ve PDF olarak yapılabiliyor.

Anket: kaydedilen JSON dosyaları yeniden yüklendiğinde soru türü, seçenekler ve atlama mantığı korunuyor (önceki sürümde yükleme hata veriyordu); araç çubuğuna "JSON Aç" ve "JSON'dan Ekle" eklendi; Ölçek Kütüphanesi ile hazır ölçek formları (TR/EN) ankete aktarılabiliyor; PDF ve DOCX katılımcı formu yalnızca yönergeyi basıyor, künye ve lisans bilgileri ayrı "araştırmacı notları" alanında tutuluyor; soru sırası sürükle-bırak ile değiştirilebiliyor. Veri: Excel'den içe aktarmada sayfa, başlık satırı ve sütun seçimi yapılabiliyor (çok sayfalı dosyalarda pencere kendiliğinden açılır).

Sonuçlarda değişen noktalar: çok küçük p değerleri her yerde "p < 0.0001" biçiminde yazılıyor; Mann-Whitney U'da birinci grup artık kategori sırasına (yoksa veride görünme sırasına) göre belirleniyor, veride ilk görünen grup sıralamada ilk değilse U, r, Hodges-Lehmann kestirimi ve güven aralığının işareti ile tek yönlü p'nin yönü değişir, iki yönlü p aynıdır; permütasyon testinde fark işareti aynı kuralla dilden bağımsız; rastgele orman, gradyan artırma, SVM ve MLP sınıflandırıcılarında eğitim/test bölmesi ve çapraz geçerlik katları sınıf etiketinin dilinden bağımsız (önceki sürümde Türkçe ve İngilizce arayüzde aynı veri farklı doğruluk verebiliyordu; bu nedenle örnek verilerdeki doğruluk değerleri değişebilir); Getis-Ord Gi* permütasyon p'si için katlanmış/iki yönlü seçeneği eklendi (varsayılan önceki davranış); çok kategorili (multinomial) lojistik ve log-doğrusal analizlerde varsayılan referans düzeyi artık alfabetik ilk düzey değil, kategorik sıra, sayısal/aralık doğal sırası ya da verideki ilk görünme sırasıdır, böylece Türkçe ve İngilizce veri kopyaları aynı referansı alır; bu yalnız katsayı satırlarını (hangi düzeye göre karşılaştırıldığını) etkiler, log-olabilirlik, AIC/BIC, sapma, G²/χ², olabilirlik oranı testleri ve olasılık tahminleri değişmez; log-doğrusal panele isteğe bağlı "Referans düzeyler" alanı eklendi ve sonuç metni kullanılan referansı ve nasıl seçildiğini yazıyor.

Grafik düzeltmeleri: Grafik Stüdyosu'nun koyu teması uygulamanın geri kalanına sızıyor, sonraki analiz grafikleri ve PDF/DOCX rapor görselleri koyu zeminle çıkıyordu; rapor dışa aktarımı sonrasında grafiklerde yazı ailesi kayboluyordu; her iki sorun giderildi. Tüm Stüdyo ve analiz grafikleri WCAG kontrast, taşma ve çakışma ölçütleriyle tarandı; Türkçe arayüzde İngilizce ve İngilizce arayüzde Türkçe kalan başlık, eksen ve gösterge metinleri çeviriye bağlandı; başlıksız grafiklere başlık, adsız eksenlere ad eklendi; grup sırası ve renkleri iki dilde aynı (ANOVA, Kaplan-Meier, ki-kare ailesi, çoklu yanıt); orman grafiklerinde log eksen işaretleri düz sayı, az katsayılı grafiklerde satırlar ortalanmış ve yanında değer sütunu; Bayesçi grafiklerde frekansçı terimler sonsal dille değiştirildi ve BF ekseni büyük değerlerde genişliyor; iki yönlü ANOVA'nın artık grafiği boş çıkıyordu, düzeltildi; ARIMA/ETS'de "Gözlenen" çizgisi ham seri; aracılık diyagramında değişken adları kesilmiyor; SAR/SEM'de sabit terim grafiğe ölçek bozmadan not olarak yazılıyor; çok sınıflı hedefte ROC bire-karşı-diğerleri eğrileri; gradyan artırma öğrenme eğrisi erken durdurma kapalıyken de çiziliyor; 3B yük/biplot etiketleri çakışmıyor; Stüdyo'da pasta/halka/çubuk yüzdeleri ve işaret değerleri yerel biçimde, zaman ekseninde aylar okunuyor, orman ve huni grafiklerinde ters-varyans ağırlıklı havuz tahmini, takvim ısı haritası düzeni, lolipop/radar/aşama hunisi/waffle/kontur/buz sarkıtı/daire paketleme etiketleri; güç analizinde HR/OR etki ızgarası 1'in iki yanını kapsıyor (koruyucu etkiler) ve göstergeler tamamlandı; nokta örüntüsü zarfları 0-1 aralığında, KDE birimi haritada ve 3B'de aynı; sonuç kartı başlığındaki bağımsız değişken sayısı bir eksik yazılıyordu, düzeltildi.

Platform: Linux AppImage Ubuntu 22.04 üzerinde derleniyor ve glibc 2.35 ve üzeri dağıtımlarda açılıyor (kurulum ve sorun giderme notu README'de); macOS için Apple Silicon ve Intel DMG'leri ayrı ayrı sunuluyor.

---

## [2.1.1] — 19 Ekim 2026 · **Düzeltme Sürümü**

> v1.0.0 ile aynı DOI tescili (2026/18517) altında yayımlanır.

MerQur 2.1.1 bir düzeltme sürümüdür; yeni analiz eklenmedi. Analizlerin hesaplama yöntemleri değişmedi; çıktısı değişen yerler aşağıda belirtilmiştir.

Sonuçlarda değişen iki nokta: t-testlerinin varsayım bölümündeki Kolmogorov-Smirnov satırı artık Lilliefors düzeltmesiyle hesaplanıyor (Normallik analiziyle aynı test; ortalama ve standart sapma örneklemden kestirildiği için düzeltmesiz p değeri normalliği fazla kolay kabul ettiriyordu); Moran's I, Getis-Ord Gi* ve nokta örüntüsü analizinde tohum "Otomatik" iken sabit tohum (12345) kullanılıyor, böylece permütasyon p değerleri her çalıştırmada aynı çıkıyor.

Düzeltmeler: MANOVA'nın Bonferroni satırında, çoklu karşılaştırma düzeltmelerinde, çoklu atamada, Cox ve parametrik sağkalım modellerinde, SAR ve mekânsal hata modellerinde çok küçük p değerleri "0.0000" yerine "<0.0001" yazılıyor; Normallik analizinin açıklaması, testlerin örneklem büyüklüğüne göre nasıl seçildiğini ve gruplu analizlerde normalliğin her grupta ayrı incelendiğini yazıyor; hiyerarşik kümeleme ve k-ortalamalarda yalnızca grafik seçeneği değiştirildiğinde grafik artık güncelleniyor; üstel düzleştirmede otomatik seçim yapıldığında başlık seçilen modeli ve mevsim türünü gösteriyor; varyans bileşenlerinde her satırda farklı olan bir sütun sabit etki seçildiğinde hata yerine açıklayıcı bir uyarı çıkıyor; rakip riskler analizinde olay etiketleri arayüz dilinde yazılıyor; Anket sekmesinde düzenlenen soru listede görünüyor, "Diğer" seçeneği ve derecelendirme sınırları düzenlemede korunuyor; Veri > Kodlama'daki "Boş değer" seçimi (mod ile doldur, "Bilinmiyor" yaz, satırı düşür) artık uygulanıyor; keman, ridge ve Q-Q grafiklerinin başlıkları ile örneklem hesaplayıcıdaki yüzde yazımı arayüz dilinde; Windows kurulumu sessiz kurulumda önceki sürümün üzerine onay beklemeden kuruluyor ve tüm kullanıcılara kurulumda varsayılan klasör Program Files oluyor; İngilizce örnek veride bir bölüm adı düzeltildi.

---

## [2.1.0] — 17 Ekim 2026 · **Sekiz Yeni Analiz ve SPSS/SAS Düzeyinde Seçenekler**

> v1.0.0 ile aynı DOI tescili (2026/18517) altında yayımlanır.

MerQur 2.1, SPSS, SAS ve R'de bulunup MerQur'da eksik olan analiz ve seçeneklerin sistematik bir karşılaştırmayla belirlenip eklendiği sürümdür. Her yeni yöntem, internetten indirilen bağımsız veri setlerinde R ile, bulunduğu yerde SAS ve Stata'nın yayımlanmış örnekleriyle karşılaştırılarak doğrulandı.

Sekiz yeni analiz: PLS-SEM (kısmi en küçük kareler yol modellemesi; güvenirlik, geçerlik, HTMT ve bootstrap ile dolaylı etkiler), LOESS yerel regresyon, yanıt yüzeyi regresyonu (kanonik ve sırt analizi), k-en yakın komşu (KNN), yaş standardizasyonu ve SMR, gözlenemeyen bileşenler modeli (yapısal zaman serisi), Heckman örneklem seçimi ve kesik regresyon, Harita sekmesinde nokta örüntüsü analizi (Ripley K/L, G/F/J, Clark-Evans ve CSR zarfları).

Mevcut analizlere eklenenler: karma modellerde referans düzeyi seçimi, GLMM ve GEE'de etkileşim terimleri, grup x zaman tahmini marjinal ortalamaları ve her zamanda grup karşılaştırması ile grafiği; LMM, GLMM, GEE, ANOVA, ANCOVA, lojistik, sayım, IV ve anket regresyonunda özel kontrast (L matrisi); ağırlıklı anket analizlerinde jackknife, BRR, Fay ve bootstrap replikasyon varyansı ile hazır replikasyon ağırlıkları; panel birim kök testleri, SUR ve 3SLS; Van der Waerden, Savage ve ölçek testleri; REGWQ, uyum eksikliği, Breusch-Pagan/White ve Chow testleri; spektral pencereler, çapraz spektrum, ARIMA'da CLS/ULS ve VARX; sağkalım (log-rank) gücü; monoton atama ve MNAR duyarlılık analizi; kNN ve çekirdek diskriminant; paralel güvenirlik modeli; WLS ağırlık tahmini ve aşırı yayılım ölçeği; grafiklerde eksen, renk ve yakınlaştırma; geniş biçimden uzun biçime veri dönüştürme ve LaTeX tablo dışa aktarımı.

Önemli: Ağırlıklı anket regresyonu ve anket lojistik regresyonunda Wald F testleri, katsayı t testleri ve güven aralıkları artık R survey paketiyle aynı serbestlik derecesini (tasarım df + 1 - katsayı sayısı) kullanıyor; bu analizlerde p değerleri ve güven aralıkları önceki sürümden biraz farklı çıkabilir. Diğer analizlerde yeni seçeneklerin varsayılanları önceki sonuçları değiştirmez.

Düzeltmeler: veri yüklenirken aradaki tamamen boş satırlar artık gözlem olarak tutuluyor (yalnız dosya sonundaki boş satırlar atılıyor; R ile aynı) - çoklu yanıt analizlerinde n değişebilir; anket bootstrap varyansında ıraksayan replikasyon dışlanıp uyarı yazılıyor; sayım regresyonunda offset sütunu aynı zamanda açıklayıcıyken oluşan hata, yol analizinde şablon değiştirirken çıkan hata, özel kontrastta sayısal kodlu düzeylerin "faktör=düzey" yazımı ve nokta örüntüsünde tek yönlü dörtgen sayım testi düzeltildi; robust regresyonda katsayı güven aralıkları gösteriliyor; tanımsız değerler "nan" yerine "—", çok küçük p değerleri "p = 0.0000" yerine "p < .001" olarak yazılıyor; Likert madde istatistiklerindeki çift yuvarlama giderildi; GAM analizinin adı "Genelleştirilmiş Toplamsal Model" oldu (Doğrusal Olmayan Regresyon ile karışıyordu); harita küme haritalarında noktalar konturlu ve soluk altlık üzerinde daha belirgin; pencere düğmeleri ve kalan İngilizce etiketler arayüz dilinde.

Yeni analizlerin doğrulama verileri, bu sürüme eklenen veri paketine katıldı.

---

## [2.0.0] — 12 Ekim 2026 · **R, SPSS ve SAS ile Doğrulanmış Sürüm**

> v1.0.0 ile aynı DOI tescili (2026/18517) altında yayımlanır.

MerQur 2.0, 133 analizin tamamının internetten indirilen bağımsız veri setleriyle R, SPSS ve SAS'ta tüm seçenekleriyle yeniden hesaplanıp karşılaştırıldığı doğrulama sürümüdür. Bulunan hatalar giderildi, sonuca etki etmeyen seçenekler çalışır hâle getirildi, programlar arasında kalan küçük farklar yöntem tanımı farkı olarak belgelendi.

Önemli: Bazı analizlerde sonuçlar v1.0.26'dan farklı çıkabilir. Başlıcaları: faktör analizinde varimax/promax döndürmesi (SPSS/SAS tanımı), alt-saatlik zaman serilerinde mevsim periyodu (ör. 30 dakikalık veride 48), GARCH modellerinde sağlam standart hatalar, kırılganlık modelinde log-olabilirlik ve Cox modellerinde uyum indeksi, ağırlıklı anket analizleri, karma modellerde REML tahmini ve STL ayrıştırması. Ridge ve Lasso'da ceza ızgarası artık veriden hesaplanıyor; seçilen değer ızgara sınırındaysa uyarı veriliyor. Önceki sürümle yaptığınız analizleri raporlamadan önce yeniden çalıştırmanızı öneririz.

Doğrulamada kullanılan veri setleri, analiz adlarıyla ve her dosyanın kaynak URL'si ile SHA-256 değeriyle birlikte bu sürüme eklendi: [MerQur-2.1.0-validation-datasets.zip](https://github.com/omerorucu/merqur/releases/download/v2.1.0/MerQur-2.1.0-validation-datasets.zip)

---

## [1.0.26] — 10 Ekim 2026 · **Yeni Doğruluk ve Gösterim Düzeltmeleri**

> v1.0.0 ile aynı DOI tescili (2026/18517) altında yayımlanır.

Psikoloji-Sosyoloji, Peyzaj Mimarlığı ve Orman Genetiği örnek paketlerindeki analizler R, SPSS ve SAS ile karşılaştırıldı; bulunan farklar giderildi. Log-doğrusal analize frekans (sayım) sütunu seçeneği eklendi. Bayes hiyerarşik modelde ICC aralığı, sınırdaki varyans bileşenlerinin güven aralığı, mekânsal modellerde AIC, Kaplan-Meier medyanı ve süresi sıfır olan kayıtlarla parametrik sağkalım modeli düzeltildi. Çok sınıflı lojistik regresyon tam ayrışmayı uyarıyla bildiriyor. Kantil regresyonda kesişim terimi, Moran's I sonucunda beklenen değer, varyans ve z gösteriliyor. Küçük katsayılar ve güven aralıkları daha fazla basamakla yazılıyor. Bazı örnek veri setlerindeki olay sütunu düzeltildi.

---

## [1.0.25] — 10 Ekim 2026 · **Doğruluk Düzeltmeleri**

> v1.0.0 ile aynı DOI tescili (2026/18517) altında yayımlanır.

Tıp örnek veri paketindeki 130 analiz R, SPSS ve SAS sonuçlarıyla tek tek karşılaştırıldı ve bulunan farklar giderildi. Tukey ikili karşılaştırmalarının yönü, ANOVA ve regresyon tablolarında güven aralığı başlıkları, bağlı veride kesin Mann-Whitney p değeri, kanonik korelasyon testleri, çoklu uyum analizinde Benzécri düzeltmesi, anti-imaj korelasyonları, Tobit sansürü, tekrarlı ölçüm modellerinde zaman sıralaması, GEE AR(1) korelasyonu, log-lojistik sağkalım modeli, karmaşık örneklem çıktıları, Holt-Winters tahmini, yıl sütunuyla trend analizi, eğilim skoru tabakalama ve GARCH kestirimi düzeltildi. Kantil regresyonda girilen kantiller artık dikkate alınıyor. Cox regresyonu örnek veri seti daha gerçekçi bir sağkalım verisiyle yenilendi.

---

## [1.0.24] — 6 Ekim 2026 · **macOS Açılış Düzeltmesi ve Yeni Örnek Veri Setleri**

> v1.0.0 ile aynı DOI tescili (2026/18517) altında yayımlanır.

macOS'ta lisans sözleşmesi kabul edildikten sonra programın açılmaması giderildi: ayarlar
artık kullanıcı veri klasöründe tutuluyor, böylece Windows'ta güncellemeden sonra ayarların
sıfırlanması da sona erdi. Örnek veri paketlerine yeni analizler için her alana özgü 15 veri
seti eklendi. Türkçe raporlarda bazı güven aralığı etiketleri düzeltildi.

---

## [1.0.23] — 5 Ekim 2026 · **Daha Sıkı Arayüz ve Doğruluk Düzeltmeleri**

> v1.0.0 ile aynı DOI tescili (2026/18517) altında yayımlanır.

Arayüz daha sıkı hâle getirildi: seçim kutuları, açılır listeler ve yazılar küçültüldü,
gereksiz kaydırma çubukları kaldırıldı. Harita sekmesindeki iç içe geçen parametreler
düzeltildi. ANCOVA artık varsayılan olarak SPSS/SAS ile aynı Type III kareler toplamını
kullanıyor. Karma modeller, çoklu atama, Mann-Kendall ve mekânsal komşuluk
hesaplarında doğruluk düzeltmeleri yapıldı; seçilen anlamlılık düzeyi daha fazla
analizde dikkate alınıyor.

---

## [1.0.22] — 5 Ekim 2026 · **IRT, Gizil Sınıf, Ekonometri ve Analiz Betikleri**

> v1.0.0 ile aynı DOI tescili (2026/18517) altında yayımlanır.

Yeni analizler: madde tepki kuramı ve Rasch, gizil sınıf ve gizil profil analizi,
panel veri, araç değişken, eğilim skoru ve fark-içinde-fark, VAR, eşbütünleşme ve GARCH,
karar ağacı ve yapay sinir ağı. Analizler betik olarak kaydedilip yeniden
çalıştırılabiliyor. Yardım belgesi üç dilde güncellendi. Yeni çıktılar R ile doğrulandı.

---

## [1.0.21] — 5 Ekim 2026 · **Meta-Analiz, Tam SEM ve Kriging**

> v1.0.0 ile aynı DOI tescili (2026/18517) altında yayımlanır.

Yeni analizler: meta-analiz, tam yapısal eşitlik modeli (ölçme değişmezliği ve FIML ile)
ve variogram + kriging. Güç analizi G*Power düzeyine genişletildi; karma modellere hata
kovaryans yapıları, tekrarlı ölçüm ANOVA'ya çok faktörlü desen eklendi. Yeni çıktılar R ile
doğrulandı. Bazı analizlerin varsayılan yöntemi SPSS, R ve SAS ile aynı olacak şekilde
güncellendi; bu analizlerde sonuçlar önceki sürümden farklı olabilir, eski yöntemler
seçenek olarak duruyor. Kurulum güncellemesi sağlamlaştırıldı.

---

## [1.0.20] — 5 Ekim 2026 · **Profesyonel Analiz Seçenekleri Güncellemesi**

> v1.0.0 ile aynı DOI tescili (2026/18517) altında yayımlanır.

SPSS, R ve SAS'ta bulunan çok sayıda analiz seçeneği, ön kontrol ve çıktı eklendi;
yeni çıktılar R ile doğrulandı. Bazı hesaplama hataları düzeltildi, İngilizce ve
İspanyolca arayüzde regresyon analizindeki çökme giderildi, arayüz kararlılığı artırıldı.

---

## [1.0.19] — 4 Ekim 2026 · **İstatistiksel Doğruluk Güncellemesi**

> v1.0.0 ile aynı DOI tescili (2026/18517) altında yayımlanır.

Analizler IBM SPSS Statistics 27 ve R 4.5 ile karşılaştırmalı olarak doğrulandı;
bulunan hesaplama ve raporlama farkları giderildi. Genelleştirilmiş karma
modellere (GLMM) en çok olabilirlik (ML, adaptif Gauss-Hermite) tahmini eklendi.

---

## [1.0.18] — 28 Eylül 2026 · **AI Yorumlayıcı + Çok Dillilik Sertleştirmesi**

> v1.0.0 ile aynı DOI tescili (2026/18517) altında yayımlanır.

### ✨ Yeni — AI Yorumlayıcı
Rapor çıktılarındaki akademik yorumu (Bulgular / Yorum / Sınırlılıklar) bir dil
modeline yazdırma seçeneği eklendi. **Varsayılan olarak KAPALIDIR**; açılmadığı
sürece MerQur önceki sürümlerdeki gibi tamamen çevrimdışı çalışır.

- **Ham veri gönderilmez.** Yalnızca zaten hesaplanmış istatistik özeti
  (analiz adı, n, değişken adları, t/F/p/R² gibi değerler) gönderilir; veri
  setinin satırları, hücre değerleri, dosya yolları ve grafikleri gönderilmez.
- **Sayı denetimi.** Modelin yazdığı her sayı, analiz çıktısına karşı otomatik
  doğrulanır. Kaynakta bulunmayan bir değer varsa yorum tümüyle reddedilir ve
  MerQur'un kural tabanlı yorumu kullanılır. Yani model hesap yapmaz, yalnızca
  verilen sayıların etrafına cümle kurar.
- **Açık rıza.** İlk açılışta, gönderilecek içeriğin tamamını gösteren bir onay
  penceresi çıkar; onaylanmadan hiçbir istek gönderilmez.
- **Akademik bildirim.** AI ile yazılan her yorumun sonuna, dil modeli desteğiyle
  oluşturulduğunu belirten cümle otomatik eklenir.
- **Sağlayıcılar:** Claude (Anthropic), NVIDIA NIM (ücretsiz kotalı) ve DeepSeek.
  Kullanıcı kendi API anahtarını girer; anahtar işletim sisteminin kimlik
  kasasında saklanır, düz metin dosyada tutulmaz.
- İsteğe bağlı **değişken adı maskeleme** (V1, V2 …) — adların kendisi hassas
  bilgi taşıyorsa.

- **Kapsam uyarısı.** AI yorumunun yalnızca fikir vermek amacıyla sunulduğu,
  bilimsel değerlendirme ya da hakem görüşü yerine geçmediği ve kontrol
  edilmeden olduğu gibi kabul edilmemesi gerektiği; hem onay penceresinde,
  hem üretilen yorumun sonunda, hem de yardım belgesinde açıkça belirtilir.

### ✨ Yeni — Yorumu Önizle
Rapor panelinde, işaretli tek kartın akademik yorumunu rapor üretmeden gösteren
düğme. Yorumu hangi motorun (AI / kural tabanlı) ve hangi modelin yazdığını
bildirir, panoya kopyalanabilir.

### 🔧 İyileştirildi
- **Rapor ilerleme göstergesi:** çubuk büyütüldü, sayaç ve durum yazısı eklendi
  ("Yapay zekâ yorumları yazılıyor — 3 / 12 kart", ardından "Rapor dosyası
  yazılıyor").
- **Model yedeklenme zinciri:** sağlayıcıda bir model kaldırılmış veya doluysa
  (404/410/503/zaman aşımı) sıradaki model otomatik denenir. Anahtar ve kota
  hataları zinciri kırar.
- **Modelleri yenile** düğmesi: sağlayıcının güncel model listesini indirir.
- Sağlayıcı hata mesajları anlaşılır hâle getirildi; örneğin Claude API bakiyesi
  yetersizken artık ham hata kodu yerine, Claude.ai/Max aboneliğinin API
  kullanımını kapsamadığını açıklayan bir uyarı gösterilir.
- Ayarlar kaydedilirken, ayar panelinde karşılığı olmayan anahtarların
  korunması sağlandı.

### 🌍 Çok dillilik — kapsamlı sertleştirme
İngilizce ve İspanyolca arayüzde yer yer Türkçe metin göründüğü bildirilmişti.
Bu sürümde uygulamanın **tamamı** tarandı ve kullanıcıya görünen Türkçe
kalıntıların hepsi giderildi.

- **Analiz yardım metinleri:** 39 analizin ⓘ açıklaması (amaç / varsayım /
  yorum) İngilizce ve İspanyolca arayüzde Türkçe çıkıyordu — 117 paragraf
  çevrildi.
- **Analiz çıktıları:** tablo başlıkları, künye satırları, rapor gövdesi ve
  grafik etiketleri.
- **Hata ve uyarı mesajları:** 227 mesaj kalıbı üç dile taşındı.
- **Arayüz:** Veri, Analiz, Harita, Rapor ve Araçlar sekmelerinin tamamı;
  veri hazırlama diyalogları (Eksik Değer, Dönüştür, Sütun Ekle, Bul/Değiştir,
  Sütun Özeti, Bileşik Skor, Fotoğraf İçe Aktar).
- **Rapor çıktısı:** Excel sayfa adları, PDF/DOCX/HTML başlıkları ve —en
  önemlisi— **akademik yorum metninin tamamı** (Bulgular / Yorum /
  Sınırlılıklar). Önceden İngilizce bir raporda tam Türkçe akademik paragraf
  yer alabiliyordu.
- **Harita:** hotspot ve LISA lejantları, mekansal analiz uyarıları.

> Türkçe arayüz aynen korundu. Kullanıcının **kendi verisindeki** Türkçe
> değerler (sütun adları, kategori etiketleri) hiçbir şekilde çevrilmez —
> sıralı (ordinal) değişken tanıma ve kimlik sütunu sezgileri bu değerlere
> dayandığı için bilinçli olarak dokunulmadı.

### 🐞 Düzeltildi
- **CFA / SEM** analizinin ⓘ yardım metni hiçbir dilde görünmüyordu.
- **Kanonik Korelasyon (CCA)** frekans tablosu İngilizce ve İspanyolca
  arayüzde düzgün birleşmiyordu.
- Bir analiz çalıştırıldıktan **sonra** arayüz dili değiştirildiğinde
  Anomali Tespiti, Çapraz Random Karma Model ve Değişken Kümeleme hata
  veriyordu; Ridge/Lasso katsayı grafiği de aynı sebeple çiziliyordu.
- **GAM**, **Diskriminant** ve **Robust Regresyon** panellerinde açılır
  listeden yapılan seçim İngilizce/İspanyolca arayüzde tanınmıyor, sessizce
  varsayılana düşüyordu.
- Rapor dışa aktarımında ve Sütun Ekle penceresinde oluşan iki çökme
  giderildi.

### 📄 Belgeler
- Yardım menüsüne **AI Yorumlayıcı Rehberi** eklendi (TR/EN/ES): API anahtarının
  nereden alınacağı, yaklaşık maliyet, adım adım kurulum, sorun giderme.

---

## [1.0.17] — 22 Ağustos 2026 · **Kritik Açılış Hatası Düzeltmesi**

> v1.0.0 ile aynı DOI tescili (2026/18517) altında yayımlanır.

### 🐞 Düzeltildi — Uygulama açılışta çökebiliyordu
v1.0.16'da çok dilli arayüz düzenlemeleri sırasında ana pencerede bazı çeviri
çağrıları yanlış ada bağlanmıştı; bu yüzden özellikle **son projeler listesi
boşken** (temiz kurulumda ilk açılışta) uygulama `name '_t' is not defined`
hatasıyla açılamıyordu. Etkilenen tüm noktalar düzeltildi; açılış ve
menü oluşturma yeniden sağlam.

## [1.0.16] — 21 Ağustos 2026 · **İngilizce Sürüm İyileştirmeleri**

> v1.0.0 ile aynı DOI tescili (2026/18517) altında yayımlanır.

Uluslararası kullanıcılar için İngilizce sürüm baştan sona gözden geçirildi.

### ✨ İyileştirildi — Varsayılan dil İngilizce
- **Kurulum artık her zaman İngilizce başlar.** Lisans sözleşmesi (EULA) kabul
  ekranı da dâhil ilk açılış İngilizce; kullanıcı dilediğinde Ayarlar'dan
  Türkçe/İspanyolca'ya geçebilir. (Varsayılan üç ayrı katmanda İngilizce'ye
  alındı: uygulama ayarı, i18n başlangıç dili ve EULA penceresi.)

### 🐞 Düzeltildi — Arayüzde kalan Türkçe metinler
- Veri panelindeki **arama kutusu** İngilizce modda Türkçe görünüyordu, düzeltildi.
- Diyalog ve panellerde sabit kalmış ~90 Türkçe metin çok dilli (TR/EN/ES) hâle
  getirildi: sözleşme penceresi, güncelleme diyaloğu, sütun/dönüşüm/eksik-değer
  araçları, danışman paneli, çoklu-seçim paneli ve genel butonlar
  (Kapat / Temizle / Ekle / Sil / Uygula / Kopyala / Geri al …).
- Özel-karaktersiz Türkçe kelimelerden kaynaklanan gizli kaçaklar tarandı;
  arayüzde çevrilmemiş metin kalmadı (üç dil sözlüğü tam eşleşir).

## [1.0.15] — 2 Ağustos 2026 · **Çok Dilli Arayüz Düzeltmeleri + LMM Kararlılığı**

> v1.0.0 ile aynı DOI tescili (2026/18517) altında yayımlanır.

### 🐞 Düzeltildi — İngilizce/İspanyolca arayüzde bozuk analizler
Açılır listelerdeki "seçim yok" yer tutucusu çevriliyor (`(yok)` → `(none)` →
`(ninguno)`) ama kod sabit Türkçe metinle karşılaştırıyordu; yer tutucu gerçek
bir sütun adı sanılıyor ve analiz düşüyordu:

- **LMM** → `Random slope '(none - intercept only)' veride yok`
- **Ağırlıklı Ortalama / Frekans / Toplam / Regresyon / Lojistik** →
  `Küme/PSU sütunu bulunamadı: '(none)'`
- Ayrıca **VARCOMP** iç içe faktör, **Rekabet Eden Riskler** grup,
  **Poisson/NegBin** offset, **Survey-PHREG** ağırlık/küme/tabaka,
  **Koşullu Lojit** alternatif sütun, **Yol Analizi** şablon seçimi.

Dilden bağımsız tek kontrol eklendi; Türkçe arayüz etkilenmiyordu, davranışı
değişmez.

### 🐞 Düzeltildi — LMM "Singular matrix" hatası
Karma model optimizerı `lbfgs`'e sabitti; rastgele etki kovaryansı tekile
yaklaştığında analiz hiç çalışmıyordu. Artık `lbfgs → bfgs → powell` sırayla
denenir; aynı model diğer optimizerlarla sorunsuz yakınsıyor.

### 🔀 Değişti — Diskriminant Analizi'nin yeri
LDA/QDA bir sınıflandırma yöntemi olduğu hâlde kenar çubuğunda **İleri Düzey**
altındaydı. **Sınıflandırma** kategorisine, Gradient Boosting'in ardına alındı.
Toplam analiz sayısı değişmedi (110).

---

## [1.0.14] — 28 Haziran 2026 · **Profesyonel Parametre Paneli + İleri Çıktılar + i18n Temizliği**

> v1.0.0 ile aynı DOI tescili (2026/18517) altında yayımlanır. Mevcut kullanıcılar
> **Yardım → Güncellemeleri Denetle** ile yeni installer'a yönlenir.

### ✨ Yeni — analizlerin tüm parametreleri kullanıcı tercihine açıldı
SPSS/JASP tarzı; ortak "Gelişmiş Parametreler" çatısıyla:
- **t-testleri (tek/bağımsız/eşli):** hipotez yönü, Welch/Student, Hedges g/Glass Δ/CLES/d_av,
  etki büyüklüğü güven aralığı, Shapiro/K-S/Levene/Bartlett, betimsel, bootstrap GA.
- **ANOVA ailesi:** tek yön (Welch, ω²/ε²), iki yön (SS I/II/III, post-hoc, η²ₚ/η²/ω²,
  hücre/marjinal ortalama), **ANCOVA** (SS türü, eğim homojenliği, EMM post-hoc),
  **MANOVA** (referans test, Box's M, tek-değişkenli takip), **tekrarlı ölçümler**
  (Greenhouse-Geisser, Mauchly, genelleştirilmiş η², post-hoc).
- **Parametrik olmayan:** Mann-Whitney (yön/süreklilik/yöntem/CLES), Wilcoxon (zero_method),
  Kruskal (ε² + Dunn post-hoc), Friedman (ikili Wilcoxon post-hoc).
- **Korelasyon:** üç yöntemde de p-değeri, yön, p-düzeltme (Bonferroni/Holm/FDR), r için GA.
- **Kategorik:** ki-kare (Yates, G-testi, φ/C, beklenen değerler, standart artıklar).
- **Regresyon:** lineer (robust SE HC0-3, standart β), lojistik (Cox-Snell/Nagelkerke,
  sınıflandırma/AUC, Hosmer-Lemeshow, VIF), Ridge/Lasso (çapraz-doğrulama ile otomatik α).
- **İleri çıktılar:** Cox orantılı-tehlike (Schoenfeld) testi, LMM Nakagawa marjinal/koşullu R²,
  Probit sınıflandırma metrikleri.

### 🔧 Düzeltme
- İngilizce/İspanyolca arayüzde kalan tüm sabit-Türkçe etiketler giderildi: künye
  ("Grup"/"Hedef"/"Test edilen μ"), güven aralığı etiketleri ("%95 GA" → "95% CI"),
  form etiketleri (37) ve açılır liste öğeleri ("Otomatik"/"Yok" vb.). 3 dil senkron (~4408 anahtar).
- Veri seti paketlerine her analiz için "Gelişmiş Parametreler" açıklaması eklendi.

### 🔄 Güncelleme
Bu installer önceki sürümü otomatik kaldırıp v1.0.14'ü aynı dizine yükler; ayarlar,
projeler ve veriler korunur.

---

## [1.0.13] — 25 Haziran 2026 · **İki Yeni Analiz: Gruba Göre Tanımlayıcı + Karma Desen ANOVA**

> v1.0.0 ile aynı DOI tescili (2026/18517) altında yayımlanır. Mevcut kullanıcılar
> **Yardım → Güncellemeleri Denetle** üzerinden yeni installer'a yönlenir.

### ✨ Yeni
- **Gruba göre tanımlayıcı istatistik (SPSS "Split File" mantığı).** Tanımlayıcı İstatistik
  analizine isteğe bağlı **"Gruba göre (Split-File)"** seçici eklendi: bir kategorik değişken
  seçildiğinde sayısal değişkenin tüm tanımlayıcıları (ortalama, SS, medyan, çeyrekler,
  çarpıklık/basıklık, güven aralığı) her grup için ayrı ayrı tek tabloda hesaplanır; gruplara
  göre karşılaştırmalı kutu grafiği üretilir. Güven düzeyi (%90/%95/%99) ayarlanabilir.
- **Karma Desen ANOVA (Split-Plot / Mixed-Design).** Bir denekler-arası faktör (örn.
  deney/kontrol) ile bir denek-içi faktör (örn. ön-test/son-test/izleme) içeren karma desenleri
  analiz eden yeni analiz. Üç etkiyi raporlar: gruplar-arası ana etki, denek-içi ana etki ve
  **grup × zaman etkileşimi**. Küresellik (Mauchly) testi otomatik; ihlalde Greenhouse-Geisser
  düzeltmeli p ve kısmi eta-kare (np²) etki büyüklükleri verilir. Eğitim/psikolojideki
  ön-test/son-test deney-kontrol desenlerinin standart analizidir.

### 🔧 Düzeltme
- İki yeni analizde İngilizce/İspanyolca arayüzde kalan Türkçe ifadeler giderildi; sonuç metni,
  künye, tablo başlıkları, açıklama (ⓘ) ve grafik başlıkları üç dilde senkronlandı.

### 🔄 Güncelleme
Bu installer önceki sürümü otomatik kaldırıp v1.0.13'ü aynı dizine yükler; ayarlar, projeler
ve veriler korunur.

---

## [1.0.12] — 24 Haziran 2026 · **Güven Düzeyi Yaygınlaştırma + Kararlılık**

> v1.0.0 ile aynı DOI tescili (2026/18517) altında yayımlanır. Mevcut kullanıcılar
> **Yardım → Güncellemeleri Denetle** üzerinden yeni installer'a yönlenir.

### ✨ Yeni
- **Ayarlanabilir Güven Düzeyi (%90 / %95 / %99 / Özel) ~67 analize yaygınlaştırıldı.**
  Önceki sürümde 10 parametrik testte olan seçici, artık güven/güvenilirlik aralığı üreten
  analizlerin çoğunda mevcut:
  - **Regresyon:** Lojistik (odds-ratio GA), Probit, Tobit, Log-Linear, Poisson/Negatif
    Binomial, Multinomial, Ordinal, Koşullu Lojit, Quantile, Robust, Doğrusal Olmayan, Bayesçi Doğrusal.
  - **Karma/Anket:** LMM, GEE, GLMM, Ağırlıklı (Survey) Regresyon/Lojistik.
  - **Sağkalım:** Cox, Kaplan-Meier, Parametrik (AFT), Competing Risks, Frailty-Cox,
    Survey-PHREG, Aralık-Sansürlü, Zaman-bağımlı Cox.
  - **Kategorik:** CMH, Fisher (OR), Cohen's Kappa, Ki-Kare Bağımsızlık (2×2 OR), McNemar.
  - **Zaman serisi:** ARIMA, Mann-Kendall/Sen, Üstel Düzleştirme (tahmin bandı).
  - **Diğer:** Bland-Altman, Bootstrap GA, Etki Büyüklüğü, Binom, CFA/Yol Analizi, Kanonik
    Korelasyon, İç İçe/Çapraz LMM, Cronbach α, Karışıklık Matrisi metrikleri, İşaret/Permütasyon
    testleri, Mann-Whitney/Wilcoxon (Hodges-Lehmann), Çapraz Tablo, Tanımlayıcı İstatistikler,
    Çoklu Atama, Likert, Bayesçi Korelasyon.

### 🐛 Düzeltmeler
- **Sessiz çökme giderildi** — Bir analiz çalıştırıp ardından yeni veri içe aktarınca
  (özellikle İstatistik sekmesindeyken) uygulama hata vermeden kapanabiliyordu. Analiz
  çıktısı geçmişinin yeniden kurulması güvenli hale getirildi; ek olarak veri yeniden
  yükleme/sekme geçişi kararlılığı artırıldı.

### 🔄 Güncelleme
Bu installer, MerQur'un önceki sürümünü otomatik kaldırıp v1.0.12'yi aynı dizine yükler.
Ayarlarınız, projeleriniz ve verileriniz korunur.

---

## [1.0.11] — 23 Haziran 2026 · **Güven Düzeyi ve Çoktan Seçmeli İyileştirmeleri**

> v1.0.0 ile aynı DOI tescili (2026/18517) altında yayımlanır. Mevcut kullanıcılar
> **Yardım → Güncellemeleri Denetle** üzerinden yeni installer'a yönlenir.

### ✨ Yeni
- **Güven Düzeyi (ayarlanabilir güven aralığı)** — 10 hipotez/regresyon panelinde
  güven düzeyi seçilebiliyor; sonuç tabloları ve grafiklerde güven aralığı (%90/%95/%99)
  ona göre hesaplanıp etiketleniyor.
- **Manuel Çoklu Yanıt (MR) Set tanımı** — Excel'de zaten ayrıştırılmış sütunlar
  (örn. `Q10_1 … Q10_5`) doğrudan MerQur'a Çoklu Yanıt seti olarak tanıtılabiliyor
  (ham sayım veya 0/1 ikili biçim).

### 🐛 Düzeltmeler
- **Çoktan Seçmeli ayrıştırma** — ayraç seçimi sabitlendi (yanlış ayraç engellendi),
  soru numarası otomatik algılama iyileştirildi, artık (yetim) yardımcı sütunlar
  temizleniyor, düşük frekanslı seçenek eşiği makullendirildi.
- **Çoklu Yanıt Frekans grafiği** — tek renk paletine geçildi (lider çift-renk vurgusu
  kaldırıldı).
- **Dil paketi yüklemesi** — güncelleyicinin bıraktığı eski yerel dil paketi, yeni
  arayüz/sonuç metinlerini ham anahtar olarak gösterebiliyordu; yerleşik paket artık
  eksik anahtarları her durumda dolduruyor (katman birleştirme).
- **Koyu tema okunabilirliği** — Çoktan Seçmeli sütun listelerindeki vurgu renkleri
  (manuel/otomatik/uygulanmış) koyu zeminde okunur açık tonlara geçiyor.
- **Arayüz** — birkaç düzen uyarısı ve takılı pencere referansı giderildi.

### 🔄 Güncelleme
Bu installer, MerQur'un önceki sürümünü otomatik kaldırıp v1.0.11'i aynı dizine yükler.
Ayarlarınız, projeleriniz ve verileriniz korunur.

---

## [1.0.9] — 12 Haziran 2026 · **İyileştirmeler ve Sadeleştirme**

> v1.0.0 ile aynı DOI tescili (2026/18517) altında yayımlanır. Mevcut kullanıcılar
> **Yardım → Güncellemeleri Denetle** üzerinden yeni installer'a yönlenir.

### 🐛 Düzeltmeler
- **Bayesçi Doğrusal Olmayan Regresyon** — Sayısal kararlılık (lojistik/üstel modellerde
  taşma giderildi, veriden türetilen başlangıç değerleriyle güçlü yakınsama).
- **Koşullu Lojit (Seçim Modeli)** — Büyük ölçekli öngörücülerde (fiyat/gelir/mesafe)
  katsayıların sıfırlanması ve uyarı sorunu giderildi (öznitelik ölçekleme).
- **Koşullu Lojistik Regresyon** — Yakınsama uyarısı bastırıldı, tahminler kararlı.

### ✨ İyileştirmeler
- **Sade analiz açıklamaları** — Açıklama metinleri sadeleştirildi.
- **Veri yükleme** — Yüklemede çıkan sütun-öneri penceresi kaldırıldı; aynı tespit
  zaten sağ-tık menüsünde mevcut.
- **Bilgi simgesi (ⓘ)** — Analiz adının soluna alındı, başlık satırı kaydırma gerektirmiyor.
- **Proje dosyası uzantısı** — Artık `.mqr` (eski `.merqur` dosyaları açılmaya devam eder).
- **Çok dilli arayüz** — Sonuç metinleri, tablolar, ipuçları ve grafikler TR/EN/ES tam senkron.

---

## [1.0.8] — 8 Haziran 2026 · **Kararlılık ve İyileştirmeler**

> v1.0.0 ile aynı DOI tescili (2026/18517) altında yayımlanır. Mevcut kullanıcılar
> **Yardım → Güncellemeleri Denetle** üzerinden yeni installer'a yönlenir.

### 🐛 Düzeltmeler
- **Açılış kararlılığı** — Açılış ekranının "Hazır." yazısında donup arayüzün
  gelmemesi sorunu giderildi (pencere gösterimi event loop'a alındı + watchdog).
- **Kanonik Korelasyon (CCA)** — Y değişkenleri artık X gibi seçimle ekleniyor;
  analiz düzgün çalışıyor (eskiden Y okunamadığı için çalışmıyordu).
- **Karma Modeller (LMM/GLMM/GEE/Bayesçi Hiyerarşik)** — Sabit etki listesinde
  kategorik değişkenler de seçilebiliyor.
- **Gradient Boosting** — XGBoost yoksa otomatik scikit-learn ("Cannot find
  XGBoost Library" hatası giderildi).
- **Nested LMM** — Varyans tablosu etiketleri seçilen değişken adlarına göre
  gösteriliyor (eski sabit Replikasyon/Populasyon/Aile yerine).
- **Veri tablosu** — Tüm değerleri tam sayı olan sütunlar ondalıksız gösteriliyor
  (397.00 → 397).
- **GLM tablosu** — Poisson/ordinal regresyonda boş "equation" sütunu gizlendi.

### 📦 Yeni Örnek Paketler
- **Enfeksiyon Hastalıkları** — Tüm analizler için enfeksiyon temalı veri seti (TR/EN).
- **Peyzaj — Cochran's Q** — Çok-seçimli formatta yeni örnek veri seti.

---

## [1.0.6] — 2 Haziran 2026 · **Tam Çok Dilli Arayüz + Checkbox Değişken Seçimi**

> Çok dilli arayüz tamamlama güncellemesi. v1.0.0 ile aynı DOI tescili (2026/18517)
> altında yayımlanır. Mevcut kullanıcılar **Yardım → Güncellemeleri Denetle**
> üzerinden yeni installer'a yönlenir.

### 🌍 Tam Çok Dilli Arayüz (TR / EN / ES)

- **89 analiz panelinde** hardcoded Türkçe etiketler i18n anahtar sistemine
  taşındı. EN/ES dilinde uygulamayı kullananlar artık form etiketleri,
  dropdown opsiyonları, sonuç metin başlıkları ve test isimlerini seçili
  dilde görüyor.
- **~256 yeni anahtar × 3 dil = ~768 çeviri girişi** eklendi:
  - **Form etiketleri** (`form_*`): 135+ anahtar
  - **Sonuç formatlayıcısı** (`stats_*`): TEST / Statistic / p-value /
    df / Effect size / %95 CI / GROUP STATS / ANOVA TABLE / POST-HOC /
    DECISION / H₀
  - **Test isimleri** (`test_*`): 17 test adı (Bağımsız t-Testi, Ki-Kare
    Bağımsızlık Testi, MANOVA Wilks' Lambda, vb.)
  - **Etki büyüklüğü** (`es_*`): Küçük / Orta / Büyük / Zayıf / Güçlü
  - **Cohen's Kappa** (`kappa_*`): Anlaşma kalitesi (zayıf → mükemmel)
    + ağırlık türü (yok / lineer / kuadratik)
  - **Dropdown opsiyonları**: Listwise/Pairwise, Type I/III SS,
    Random/Fixed, Ward/Complete/Average/Single, k-means++, Varimax,
    Bayesian modları, Pearson/Spearman/Kendall, vb.
  - **VariableSelector widget**: Tümü/Temizle/Profil + sayım + dialog
  - **Sidebar**: 8 Advanced kategori analiz adı (VARCOMP, Bayesian
    t/Correlation/ANOVA/Hierarchical, SAR/Error/GWR)
  - **Help → Kullanıcı Sözleşmesi** menü öğesi

### ✅ Checkbox Tabanlı Değişken Seçimi

Virgülle ayrılmış değişken listesi yazma yerine **checkbox tıklama** ile
çoklu değişken seçimi:

- **MANOVA** — bağımlı değişkenler artık checkbox listesi
- **Mekansal Hata Modeli (SAR Error)** — bağımsız değişkenler
- **Mekansal Gecikme Modeli (SAR Lag)** — bağımsız değişkenler
- **GWR (Coğrafi Ağırlıklı Regresyon)** — bağımsız değişkenler
- **Hiyerarşik Bayesian Regresyon** — bağımsız değişkenler

**Tümünü Seç / Temizle / Profil Kaydet** butonları ile hızlı çalışma.

### 🐛 Düzeltmeler

- **Yeni dosya açıldığında eski analiz artığı temizleniyor:** Önceki
  dosyada üretilen harita, grafik ve sonuç metinleri yeni dosya açılır
  açılmaz silinir; worker thread'leri durdurulur; method dropdown ve
  parametre formu sıfırlanır.
- **Hiyerarşik Bayesian Regresyon — TypeError:** Aynı isimli yinelenen
  sütunlar (duplicate column names) analizi çökertiyordu (`arg must be
  a list, tuple, 1-d array, or Series`); sütun seçimi yinelenen isimleri
  filtreleyerek düzeltildi.

---

## [1.0.5] — 28 Mayıs 2026 · **Grafiksel Çıktı Açılımı + Çok Dilli Grafikler**

> Görselleştirme odaklı güncelleme. v1.0.0 ile aynı DOI tescili (2026/18517)
> altında yayımlanır. Mevcut kullanıcılar **Yardım → Güncellemeleri Denetle**
> üzerinden yeni installer'a yönlenir.

### 🆕 Grafik Eklenen Analizler (Grafik sekmesi)

- **Hiyerarşik Kümeleme** artık **dendrogram** çiziyor (yaprak etiketleri =
  çeşit/ID adları, Ward renkli kümeler).
- **27 analize grafik eklendi** (önceden hiç grafiği yoktu):
  - **Grup karşılaştırma (boxplot/etkileşim/profil)**: Bağımsız/Eşleştirilmiş/
    Tek-örneklem t-testi, Tek/İki Yönlü ANOVA, Tekrarlı Ölçümler ANOVA,
    Mann-Whitney, Kruskal-Wallis, Wilcoxon, Friedman, MANOVA.
  - **Kategorik (çubuk)**: Ki-Kare Bağımsızlık, Ki-Kare Uyum İyiliği, Çapraz Tablo.
  - **Ordinasyon (2B saçılım/biplot)**: MDS, UMAP, Correspondence, Diskriminant.
  - **Regresyon**: Çoklu Doğrusal (artık grafiği), Lojistik (olasılık dağılımı).
  - **Makine Öğrenmesi**: Random Forest & Gradient Boosting (değişken önemi).
  - **Zaman serisi**: Zaman Serisi & STL (ayrıştırma), ARIMA & Holt-Winters
    (tahmin + %95 GA), Mann-Kendall (Sen eğimi).

### 🌍 Çok Dilli Grafikler (TR / EN / ES)

- **Tüm grafik etiketleri** (başlık, eksen, lejant, anotasyon) artık seçili
  arayüz diline göre çevriliyor — hem yeni eklenen hem de mevcut tüm grafikler
  (PCA, Kaplan-Meier, ROC, Korelasyon, vb.). Dil paketlerine ~175 yeni anahtar.

### 🐛 Düzeltmeler

- **Harita (Harita sekmesi):** KDE/Hotspot haritaları artık tam ekrana oturuyor;
  lejant ve ölçek çubuğu ilk çalıştırmada kaydırma gerekmeden görünüyor (folium
  tam-sayfa render + tam-yükseklik CSS).
- **Grafik düzeni:** colorbar/çok-panelli grafiklerde çıkan "Tight layout not
  applied" uyarısı giderildi (constrained_layout'a geçildi).
- **Tanımlayıcı İstatistikler:** "Çalıştır" artık seçili değişkeni gösteriyor
  (önceden her zaman ilk değişkene dönüyordu).

---

## [1.0.4] — 21 Mayıs 2026 · **Geotag'li Fotoğraflardan İçe Aktar**

> Yeni özellik güncellemesi. v1.0.0 ile aynı DOI tescili (2026/18517)
> altında yayımlanır. Mevcut kullanıcılar **Yardım → Güncellemeleri Denetle**
> üzerinden yeni installer'a yönlenir.

### 🆕 Geotag'li Fotoğraflardan İçe Aktar (Yeni Özellik)

- **Dosya → 📷 Geotag'li Fotoğraflardan İçe Aktar…** (Ctrl+Shift+I).
- Bir klasör seç (alt klasör tarama opsiyonel) — MerQur tüm desteklenen
  görüntü dosyalarının (JPG/JPEG/TIF/TIFF/HEIC/HEIF/PNG/WEBP) EXIF + GPS
  metadata'sını okur ve tek bir tabloya dönüştürür.
- Üretilen 22 sütun: `foto_adi`, `dosya_yolu`, `dosya_boyutu_kb`,
  `genislik_px`, `yukseklik_px`, `cekim_zamani` (DateTimeOriginal),
  `lat`, `lon`, `yukseklik_m`, `yon_derece` (GPSImgDirection),
  `hiz_kmh`, `kamera_uretici`, `kamera_model`, `lens_model`,
  `focal_length_mm`, `apertur_f`, `pozlama_sn`, `iso`, `flash`,
  `beyaz_dengesi`, `geotag_var` (binary).
- DMS → decimal degree GPS dönüşümü, S/W ref → negatif değer.
- Çekim zamanı ISO 8601 datetime; hız KPH'e otomatik dönüştürülür.
- Tarama esnasında ilerleme çubuğu (16 px, petrol yeşili) + dosya adı.
- Özet kutusu: GPS'li/GPS'siz sayım, kamera modeli dağılımı, tarih aralığı,
  klasör yolu.
- İçe aktarımdan sonra DataFrame otomatik olarak Veri/Analiz/Harita
  panellerine akar; **lat/lon otomatik tespit** edilir; Harita sekmesinde
  doğrudan KDE / Hotspot / Moran's I / vektör katman analizleri çalıştırılabilir.
- Tam i18n (TR/EN/ES) — 5 yeni anahtar her dil için.

### 🐛 Düzeltmeler

- `requests` kütüphanesinin urllib3/chardet sürüm uyumsuzluğu uyarısı
  (RequestsDependencyWarning) main.py'de bastırıldı — başlangıçta artık
  zararsız uyarı mesajı yok.

### 📥 İndirilebilir Çıktılar

| Dosya | Boyut |
|---|---|
| `MerQur-1.0.4-windows-x64-Setup.exe` | ~315 MB |
| `MerQur-1.0.4-windows-x64.zip` | ~467 MB |

---

## [1.0.3] — 19 Mayıs 2026 · **Vektör Katmanlar + UX & Bug Hotfix Update**

> Bakım + özellik güncellemesi. v1.0.0 ile aynı DOI tescili (2026/18517)
> altında yayımlanır. Mevcut kullanıcılar **Yardım → Güncellemeleri Denetle**
> üzerinden yeni installer'a yönlenir.

### 🆕 Vektör Katmanlar (Yeni Özellik)

- Harita sekmesinde **SHP / KML / KMZ / GPKG / GeoJSON** overlay desteği.
  Araştırmacı çalışma alanı sınırını, ilgi noktalarını veya akış çizgilerini
  KDE / Hotspot / DBSCAN / Moran's I gibi analizler üzerine bindirir.
- Katman başına kompakt kart: ☑ göster · ad (inline edit) · 🎨 renk swatch ·
  🗑 sil · ◐ İçi dolu (polygon, sınır çizgisi her zaman görünür) · ☑ Lejant.
- Otomatik **CRS dönüşümü** (EPSG:4326 / WGS84) — KMZ otomatik unzip.
- Folium'un hem **standalone HTML** hem **iframe srcdoc** çıktısını
  destekleyen JS injection (folium quirky çift format).
- Lejant yığını: vektör (sağ-üst) + analiz (vektör altında) dikey stack.

### 🔧 UI / UX Düzeltmeleri

- **Harita sekmesi toolbar**: Çalıştır, Haritayı Kaydet, PNG butonları
  sol panelden harita üst-toolbar'ına taşındı (sağa yaslı, diğer analiz
  sekmelerine uyumlu). Sol panelde daha çok yer.
- **Sol panel splitter**: min 280, max 560, varsayılan 340px — kullanıcı
  splitter handle ile genişletebilir.
- **Analiz Yardımcısı** = `data_welcome_dialog` (v1.0.2'de eklenen
  ÖN BİLGİLENDİRME kartlı dialog). Eski AdvisorPanel'in sequential auto-runner
  davranışı kaldırıldı; sadece **öneri** + ne işe yarar açıklaması, otomatik
  çalıştırma yok. Hem otomatik (veri yüklendiğinde) hem manuel (Araçlar →
  Hesaplayıcılar → 🎯 Analiz Yardımcısı) aynı dialog'u açar.
- **ID sütun filtresi**: `ogrenci_id` gibi sütunlar analiz değişkeni olarak
  ÖNERİLMEZ; auto-excluded sütunlar info banner'da gösterilir.
- **Badge "Bilgilendirme"** (önceki "ÖN BİLGİLENDİRME").
- **"Bir daha gösterme"** metni netleştirildi: "Veri yüklendiğinde otomatik
  açılmasın (yine de Araçlar → Analiz Yardımcısı'ndan açabilirsiniz)".
- **🔍 Bul/Değiştir** (Veri sekmesi toolbar): 3 mod (İçerir/Tam hücre/Regex),
  büyük-küçük harf opsiyonu, tüm/seçili sütun kapsamı, undo destekli.

### 🐛 Kritik Bug Düzeltmeleri

- **Harita pan cursor wheel zoom regression**: Mouse wheel zoom sonrası
  pan/grab cursor tüm sekmelerde takılı kalıyordu. **`_override_poll_timer`**
  (200ms) QGuiApplication.mouseButtons() polling — NoButton ise overrideCursor
  stack'inden pan-tipi shape'ler pop edilir, Wait/Busy (analiz kum saati)
  korunur. `_cursor_enforce_timer.stop` SİLİNDİ — timer sürekli çalışır.
- **Data welcome dialog `t` shadow bug**: `for t in column_types.values()`
  döngü değişkeni i18n `t()` fonksiyonunu shadow ediyordu → TypeError silent
  catch → dialog hiç açılmıyordu. Loop değişkeni `ty` olarak değiştirildi.
- **Settings migration**: `_v103b_migrated_welcome` flag ile mevcut
  kullanıcıların `show_data_welcome=False` durumu tek seferlik True'ya çekilir.

### 🌓 Dark Mode + Q1 Grafik Hijyeni

- **Hardcoded beyaz arkaplanlar** (log paneli, info popover, analiz kartı)
  → `palette(base)` + `palette(text)` ile tema-duyarlı.
- **Matplotlib grafikleri her zaman akademik tema** (GUI dark olsa bile).
  Grafikler raporlara/yayınlara gömüldükleri için Q1 standardı (beyaz arkaplan,
  akademik renk paleti, ince gri grid). `apply_dark_theme()` matplotlib için
  artık çağrılmaz.

### 📥 İndirilebilir Çıktılar

| Dosya | Boyut |
|---|---|
| `MerQur-1.0.3-windows-x64-Setup.exe` | ~342 MB |
| `MerQur-1.0.3-windows-x64.zip` | ~515 MB |

---

## [1.0.2] — 18 Mayıs 2026 · **Bayesian + Mekansal Regresyon + SEM Update**

> Özellik güncellemesi. v1.0.0 ile aynı DOI tescili (2026/18517) altında
> yayımlanmıştır. Mevcut kullanıcılar **Yardım → Güncellemeleri Denetle**
> üzerinden yeni installer'a yönlenir.

### 🆕 8 Yeni İleri Düzey Analiz

**Bayesian Dörtlüsü** (PyMC bağımlılığı YOK — pingouin + Empirical Bayes):

- **Bayesian t-Test (BEST)** — Tek/Bağımsız/Eşleştirilmiş t-Test'in
  Bayesyen versiyonu. JZS Cauchy prior, **BF₁₀** + 8 bantlı Jeffreys yorum
  skalası grafik. Mod-aware form (Grup / 2. Ölçüm / μ₀ alanları otomatik
  enable/disable).
- **Bayesian Korelasyon** — Pearson/Spearman/Kendall korelasyonu BF₁₀ ile
  raporlar; "ilişki var / yok" için doğrudan kanıt.
- **Bayesian ANOVA** — 1 yönlü ve 2 yönlü (etkileşim dahil) ANOVA için
  pingouin `bayesfactor_anova` + BIC fallback; her etki için yatay BF
  bar grafiği.
- **Hiyerarşik Bayesian Regresyon** — statsmodels `MixedLM` + Empirical
  Bayes BLUP posteriorları + BIC tabanlı Bayes Faktörü (LMM vs OLS).
  Grup random intercept'lerinin ±%95 güvenilirlik aralıklı **caterpillar
  plot**'u.

**Mekansal Regresyon Üçlüsü** (libpysal + spreg + mgwr):

- **SAR (Spatial Autoregressive Lag)** — `Y = ρWY + Xβ + ε`. KNN /
  DistanceBand komşuluk matrisleri; spreg `ML_Lag`. Katsayı forest plot
  + ρ raporu.
- **Spatial Error Model** — `Y = Xβ + u, u = λWu + ε`. spreg `ML_Error`,
  λ spatial-error parametresi.
- **GWR (Geographically Weighted Regression)** — mgwr `Sel_BW` AICc-optimal
  bandwidth + lokal katsayı tahmini. Lokal R² mekansal scatter haritası,
  her katsayı için min/Q25/medyan/Q75/max + % anlamlı tablosu.

**CFA → SEM Genişletmesi**:

- CFA paneli artık opsiyonel **structural path** alanı kabul eder
  (`"F2 ~ F1; F3 ~ F1 + F2"`). Boş bırakılırsa klasik ölçüm modeli (CFA);
  doluysa **tam SEM** (measurement + structural). semopy çıktısı
  latent~latent satırlarını structural path olarak ayrıştırır.

### 🎨 Veri Karşılama Diyaloğu (Yeni)

- Kullanıcı bir veri seti yüklediğinde **"ÖN BİLGİLENDİRME"** rozetli
  modal karşılama. Sütun tiplerine (numeric / binary / categorical /
  datetime / geo) göre kart düzeninde uygun analiz önerileri: **ikon ·
  başlık · neden · örnek sütun rolleri (Grup/Değer/Hedef/Lat-Lon/...) ·
  "Analiz → ..." yol bilgisi**.
- 13 analiz tipi kapsamı: Tanımlayıcı, Normallik, Korelasyon, Bayesian
  Korelasyon, t-Test, Bayesian t-Test, ANOVA, Ki-Kare, Regresyon, Zaman
  Serisi, Mekansal, Mekansal Regresyon, Hiyerarşik Bayesian / LMM.
- "Bir daha gösterme" tercihi `settings.json`'a yazılır.
- Tam **i18n**: TR/EN/ES (`welcome_*` anahtarları, t() üzerinden).

### 🏷 Sekme Adlandırması

- **"İstatistik" → "Analiz"** (TR), **"Statistics" → "Analyze"** (EN),
  **"Estadística" → "Analizar"** (ES). SPSS/JASP/jamovi'nin
  *Analyze* menüsü ile uyumlu; Bayesian / SEM / Mekansal Regresyon
  gibi modern model sınıflarını da kapsayan daha kısa bir ad.

### 🐛 Bug Fix'leri (v1.0.1 sızıntıları)

- Grafik tabı boş kalma: `TAB_AVAILABILITY` filtresinde 7 yeni
  ASCII_TYPE; `_ANALYSIS_TYPE_MAP` Türkçe→ASCII eşleştirmeleri eklendi;
  Qt sekme geçişi sonrası `QTimer.singleShot(50, canvas.draw)` gecikmeli
  redraw; `ax.set_facecolor("white")` ile dark mode kontrast düzeltmesi.
- BF₁₀ format taşması: `>1e6` veya `<1e-6` için **bilimsel notasyon**
  eşiği; eski raw `200+ haneli` astronomik float çıktısı kaldırıldı.
- VARCOMP nested model spec: outer-as-dummy + nested ID zincirleme
  yaklaşımı sayesinde tüm faktörler `vc_formula` altında, identifiability
  iyileştirildi.

### 📦 Bağımlılıklar

- **Eklenen**: `spreg` 1.9.0 (~5 MB), `mgwr` 2.2.1 (~10 MB).
- **Mevcut kullanılanlar**: `pingouin` (Bayesian BF), `semopy` (SEM),
  `libpysal` (spatial weights), `statsmodels.MixedLM` (Hiyerarşik Bayes).
- **PyMC YOK** — Hiyerarşik Bayesian için Empirical Bayes / BIC
  yaklaşımı; ~500 MB bundle tasarrufu.

### 📥 İndirilebilir Çıktılar

| Dosya | Boyut |
|---|---|
| `MerQur-1.0.2-windows-x64-Setup.exe` | 342 MB |
| `MerQur-1.0.2-windows-x64.zip` | 515 MB |

---

## [1.0.1] — 15 Mayıs 2026 · **VARCOMP + Dark Theme Update**

> Bakım ve özellik güncellemesi. v1.0.0 ile aynı DOI tescili
> (2026/18517) altında yayımlanmıştır. Mevcut kullanıcılar
> **Yardım → Güncellemeleri Denetle** üzerinden yeni installer'a yönlenir.

### 🆕 Yeni Analiz

- **VARCOMP (Varyans Bileşenleri Analizi)** — SAS *PROC VARCOMP*'un Python
  eşdeğeri. Dinamik N-faktör formu (**"+ Faktör Ekle"** butonu ile sınırsız
  faktör), her faktör için **nested / crossed** seçimi, kümülatif nested
  ID zincirleme, **her bileşen için ayrı ICC** ve heritability (h²)
  yorumu, otomatik diagnostik notlar (singular fit, yetersiz seviye,
  confounding uyarısı).

### 🐛 VARCOMP / Mixed Model Kritik Düzeltmeler

- `statsmodels` `lbfgs` optimizer'ının boundary'de `llf=inf` döndürüp
  sonucu sıfıra çekme problemi giderildi (cascade: `bfgs` → `cg`).
- Çok faktörlü modellerde **outer faktör varyansının 0 boundary'e
  takılma** problemi giderildi (*dummy-outer strategy*) — tüm faktörler
  artık vcomp altında, identifiability artırıldı.

### 🌓 Dark Theme

- Tam palette tabanlı **koyu tema** — Ayarlar'dan açılır, açma anında
  hot-reload uygular (yeniden başlatma gerekmez).
- Anket Tasarımcısı, İstatistik kategori sidebar'ı, Kullanıcı Sözleşmesi
  diyaloğu, Veri Sekmesi toolbar — hepsi tema-duyarlı (`palette()` ile
  light/dark otomatik geçer).
- Splash freeze fix: tema değiştirip kaydedildiğinde uygulama eski
  davranışında **"hazırlanıyor..."** ile donuyordu — `core/theme.py`
  modülü `main.py`'den ayrıştırılarak çözüldü.

### 📋 Kullanıcı Sözleşmesi (EULA)

- İlk açılışta **modal EULA diyaloğu** — kabul edilmeden uygulama
  açılmaz. Kabul `settings.json`'a yazılır; sürüm bump'ında yeniden
  istenir. **Yardım menüsü** üzerinden salt-okunur görüntüleme.

### ⏳ Uzun Analizler için Modal İlerleme

- **`gui/analysis_runner.py`** — VARCOMP/LMM/GLMM gibi uzun analizler
  için QThread tabanlı worker + modal ilerleme penceresi. UI artık
  bloklanmıyor; **iptal** butonu desteği. Windows "MerQur yanıt vermiyor"
  uyarısı kalktı.

### 📊 Veri Sekmesi İyileştirmeleri

- 10 buton'lu hızlı eylem toolbar: 🔍 Ara, 📊 Sütun Özeti, 🏷 Kodla,
  🔗 Birleştir, ❌ Eksikleri Yönet, 🔄 Dönüştür, 📤 Dışa Aktar,
  ➕ Sütun Ekle, 🗑 Sütun Sil, ↶ Geri Al, ↷ İleri Al.
- **20 adımlı geri al / ileri al** (Ctrl+Z / Ctrl+Y) — `core/undo_redo.py`.
- **Sürekli / kesikli** numerik alt-tip ayrımı + sütun bazlı ayarlanabilir
  ondalık hassasiyet.
- Kesikli numerik sütunlar (kodlanmış grup ID'leri: `okul_no = 1,2,3 …`)
  artık **VARCOMP / LMM / Crossed LMM / Nested LMM** için random faktör
  olarak seçilebilir.

### 🗃 Yeni Örnek Veri

- **`varcomp_orman_genetik_5faktor.xlsx`** — 5-faktörlü orman ıslahı
  provenance/family trial: 6 saha × 5 popülasyon × 30 aile × 3 blok ×
  3 birey = 1620 gözlem. Gerçek varyans bileşenleri VARCOMP ile
  doğru tahmin edilebilir (test verisi olarak doğrulanmıştır).

### 🌐 Web Sayfası

- Anasayfa rozeti **Sürüm 1.0.1** olarak güncellendi (DOI atfında
  Sürüm 1.0.0 baseline korundu — tescil sürümü).
- `/indir/` sayfası v1.0.1 Setup.exe + ZIP linkleri ile güncel.
- VARCOMP için kapsamlı analiz tanıtım sayfası eklendi:
  `/bilim-dallari/ziraat-orman-su-urunleri/100-varcomp-varyans-bilesenleri/`.
- Anasayfa teşekkür bandına **SDÜ Rektörlüğü** ve **Bilgi İşlem Daire
  Başkanlığı** ile **Python ekosistemi + Visual Studio Code + Anthropic
  Claude Code** geliştirme araçları teşekkürleri eklendi.

---

## [1.0.0] — 11 Mayıs 2026 · **SDÜ Resmi Lansman Sürümü**

> **MerQur** ilk kez **Süleyman Demirel Üniversitesi** ev sahipliğinde
> resmi olarak yayımlanmıştır. T.C. Kültür ve Turizm Bakanlığı
> tarafından **2026/18517 sayılı eser tescili** ile koruma altındadır.
> Resmi adres: **https://merqur.sdu.edu.tr**

---

### 🎯 101 İstatistiksel Analiz

Akademik araştırmanın temel ve ileri istatistik ihtiyaçlarını karşılayan tam set:

- **Tanımlayıcı + Parametrik** (13) — Tanımlayıcı, Normallik, Tek/Bağımsız/Eşleştirilmiş t-test, Tek/İki Yönlü ANOVA, Tekrarlı Ölçümler ANOVA, MANOVA, ANCOVA, Bootstrap CI, Permütasyon, Çoklu Karşılaştırma
- **Non-parametrik** (7) — Mann-Whitney U, Wilcoxon, Kruskal-Wallis, Friedman, Binomial, Sign, Runs
- **Kategorik** (12) — Ki-Kare bağımsızlık/uyum, Fisher Exact, McNemar, Cohen's Kappa, CMH, Log-Linear, Çapraz Tablo, MR Frekans, MR×Kategorik, MR×MR, Cochran's Q
- **Korelasyon + Çok Değişkenli** (6) — Pearson/Spearman/Kendall, Bland-Altman, Effect Size, Kanonik Korelasyon (CCA), Correspondence Analysis, VARCLUS
- **Regresyon** (12) — Çoklu Doğrusal, Lojistik, Poisson, Multinomial, Ordinal, PLS, Probit, Tobit, Bayesian Linear, Non-linear, Ridge, LASSO
- **Aracılık + Karma Modeller** (9) — Mediation, Path Analysis, LMM, **Nested LMM**, **Crossed LMM**, Multiple Imputation, GEE, GLMM, Elastic Net, Robust, Quantile
- **Sınıflandırma + Kümeleme** (13) — ROC, TSS, Karmaşıklık Matrisi, Random Forest, SVM, Gradient Boosting, K-Means, Hiyerarşik, DBSCAN, PCA, t-SNE, MDS, UMAP
- **Güvenilirlik + Ölçek** (5) — Cronbach's α, Likert, EFA, ICC, CFA
- **Survey (Karmaşık Örnekleme)** (5) — Means, Frekans, Total, Regression, Logistic
- **Modern + Sağkalım** (11) — GAM, Diskriminant, Conditional Logit, Kaplan-Meier, Cox, Parametrik AFT, Competing Risks, Time-Dependent Cox, Survey-PHREG, Interval-Censored, Frailty Cox
- **Zaman Serisi + Anomali** (6) — Tanımlayıcı, STL, ARIMA, ETS, Mann-Kendall + Sen, Anomali Tespiti

### 🗺 5 Mekansal Analiz (Map sekmesi)

- **KDE Yoğunluk Haritası** — Otomatik gradient lejant, sıcak nokta gösterimi
- **Hexbin Yoğunluk** — Altıgen ızgara yoğunluk haritası
- **DBSCAN Mekansal Kümeleme** — Coğrafi yoğunluk kümeleri + gürültü ayrımı
- **Hotspot (Getis-Ord G\*)** — İstatistiksel sıcak/soğuk nokta tespiti
- **Moran's I** — Mekansal otokorelasyon + LISA lokal kümeleri

**Veri Keşfi modu:** Mekansal analizden önce noktaları kategorik sütuna göre **otomatik renklendirilmiş** haritada göster (örn. cinsiyet, yaş_grubu). Otomatik lejant, LayerControl, ölçek çubuğu, PNG export.

### 📄 Tek Tıkla APA 7 Raporu

Analiz çıktıları otomatik yorumlanır ve American Psychological Association 7. baskı standardında Word raporuna dönüştürülür. *t*, *p*, *d*, *F*, *r*, *M*, *SD* sembolleri otomatik italikleştirilir. Tablolar ve grafikler raporu kendiliğinden besler.

### 🎨 Chart Studio

30+ grafik tipi: boxplot, violinplot, heatmap, sankey, stacked bar, ridge plot, scatter matrix, dendrogram, parallel coordinates, vb. Başlık ve eksen etiketleri tamamen düzenlenebilir. PNG ve interaktif Plotly HTML çıktı.

### 📋 Anket + Ölçek

Yapılı anket inşa edici, dallandırma mantığı, çoklu cevap soruları, **örneklem büyüklüğü hesaplayıcısı** (kompakt 2-sütun düzen), Likert ölçek analizi (Cronbach's α, EFA, CFA, ICC).

### 🌍 Üç Dilli Arayüz

**Türkçe**, **İngilizce**, **İspanyolca** — sadece menü değil; analiz çıktıları, rapor cümleleri, tablo başlıkları ve hata mesajları tam çevirili. Tek tıkla dil değiştirme.

### 📂 Çoklu Format Desteği

Excel (.xlsx), CSV, SPSS (.sav), Stata (.dta), R (.rdata), Parquet. Yerleşik veri kodlama, eksik değer yönetimi, dönüştürme, birleştirme.

### 🔄 In-app Güncelleme Sistemi

Yardım menüsünden *Güncellemeleri Denetle* ile en son sürümü tek tıkla indir ve kur. Manifest sunucusu **merqur.sdu.edu.tr** üzerinden çalışır — SDÜ kurumsal hizmet.

### 🗺 11 Akademik Sample Paketi

Disiplin bazlı hazır veri setleri (her biri 99 analiz + 5 mekansal × .xlsx + REHBER.docx):

1. **Tıp / Sağlık Bilimleri**
2. **Eğitim Bilimleri / Sosyoloji**
3. **Spor Bilimleri**
4. **Ziraat / Orman Mühendisliği**
5. **Peyzaj Mimarlığı**
6. **Mimarlık · Şehir Bölge Planlama · İç Mimarlık · Endüstri Ürünleri Tasarımı**
7. **Görsel Algı · Görsel Kalite · Duyusal Peyzaj**
8. **Fen Bilimleri / Matematik**
9. **Turizm**
10. **Sosyal-Beşeri / İdari Bilimler**
11. **Karma (multi-disipliner)**

Ek olarak **ortak Tekrarlı Ölçümler ANOVA referans dataseti** (50 katılımcı × 4 zaman, hem wide hem long format).

### 📚 Dokümantasyon

- **Kullanım Kılavuzu** (Yardım menüsünde, 101 analiz sözlüğü dahil)
- **MerQur SAS · SPSS Karşılık Tablosu** (Word, 12 tablo, 104 analizin SAS PROC + SPSS komut karşılıkları)
- **İstatistik Çocuk Sunumu** (PowerPoint, 50 slayt, çocuk diliyle istatistik kavramları)
- **EULA TR + EN** (Markdown + Word) — Akademik kullanım açık, ticari kullanım yazılı izinle, APA 7 atıf zorunlu

### 🏛️ Tescil ve Kurumsal Kimlik

- **T.C. Kültür ve Turizm Bakanlığı Eser Sicil No: 2026/18517**
- **Süleyman Demirel Üniversitesi** kurumsal subdomain: **merqur.sdu.edu.tr**
- Geliştirici: **Ömer K. Örücü** (SDÜ Peyzaj Mimarlığı Bölümü)
- Resmi iletişim: **merqur@sdu.edu.tr**

### 🔧 Teknik Altyapı

- **Python 3.11 / PyQt6** masaüstü uygulaması
- **PyInstaller --onedir** ile bağımsız Windows / macOS / Linux dağıtımı
- **Bundled multiprocessing fix** — libpysal/esda gibi paketler için `freeze_support()` + spawn start method
- **esda analytic-mode** — Hotspot/Moran için crand worker spawn yok, BLAS int64 sorunsuz
- **Map cursor v6** — Multi-layered Chromium WebEngine cursor leak fix (CSS injection + Qt setCursor + CursorChange event filter)
- **QProgressDialog** — Uzun analizler (Nested LMM, Crossed LMM) için modal bekleme dialog'u

---

*Bu sürüm ile MerQur, akademik istatistik camiasına ücretsiz olarak sunulan, Türkiye menşeli ilk kapsamlı veri analizi platformu olarak resmi yayın hayatına başlamıştır.*

# Ezber Okumada Kelime Hatalarını Bulmak İçin Akışlı Konuşma Tanıma

Uygulama adı: Marqoom (مرقوم)

YZM423 Büyük Dil Modelleri · Final Projesi Raporu
Hasan Oso
Kod deposu: https://github.com/hasan-oso/marqoom-yzm423

Marqoom, Hasan Oso tarafından kurulan ve onun yürütücülüğünde geliştirilen bir projedir; Tefsir Merkezi projenin ortağıdır.

## Özet

Bu çalışmada, Kur'an'ı ezberden okuyan birinin sesini dinleyip hatalı görünen kelimeleri internet bağlantısı olmadan işaretlemeyi hedefleyen bir sistem ele alındı. Sistem, rastgele ağırlıklardan eğitilen yaklaşık 22,35 milyon parametreli akışlı bir Zipformer2 ses modeli ile bu modelin çıktısını mushaf metniyle eşleştiren bir izleyiciden oluşur. Sonuç olumlu değildir: ölçülen sürümlerin hiçbiri projenin önceden belirlediği kabul ölçütlerine ne hata yakalamada ne de yanlış alarmda ulaşabildi (ölçütlerin sayısal değerleri yayımlanmamaktadır). Son seçilen sürüm 104 hatanın 53'ünü yakaladı ve doğru okunan 6.228 kelimenin 520'sini yanlışlıkla işaretledi. Rapor neyin denendiğini, neyin işe yaramadığını ve ders konularıyla bağın nerede güçlü, nerede zayıf olduğunu anlatır. Bu çalışmadaki model bir büyük dil modeli değildir.

## 1. Giriş

Kur'an'ı ezberden okuyan biri, yaptığı hatayı çoğu zaman kendisi fark etmez. Bunun için genellikle karşısında onu dinleyen ikinci bir kişiye ihtiyaç duyar. Hedeflenen uygulama bu dinleme işinin bir kısmını üstlenecek, telefonda ve çevrimdışı çalışacaktır (Hafs rivayeti).

Problem genel amaçlı konuşma tanımadan bir noktada ayrılır. Genel bir tanıyıcının küçük bir telaffuz sapmasını "düzeltip" doğrusunu yazması çoğu uygulamada kazançtır. Ezber kontrolünde aynı davranış hatayı gizler. Projedeki asıl zorluk da buydu: model, ezberindeki mushaf metnini yazmaya eğilimlidir ve okuyanın gerçekte söylediği kaybolur.

## 2. Arka Plan

### 2.1 Dikkatten konuşma tanımaya

Vaswani ve arkadaşları (2017) yinelemeli yapıyı bırakıp dikkate dayanan Transformer'ı önerdi. Öz dikkatte her konum bir sorgu, bir anahtar ve bir değer vektörü üretir; yeni temsil, değerlerin sorgu–anahtar benzerliğine göre ağırlıklı toplamıdır: `softmax(Q·Kᵀ / √d) · V`. BERT (Devlin vd., 2019) bu kodlayıcıyı metin üzerinde önceden eğiten yaygın bir örnektir.

Ses için Conformer (Gulati vd., 2020) öz dikkati evrişimle birleştirir; Zipformer (Yao vd., 2024) diziyi farklı zaman çözünürlüklerinde işleyerek hesabı azaltır. wav2vec 2.0 (Baevski vd., 2020) etiketsiz sesten temsil öğrenip ince ayar yapar, Whisper (Radford vd., 2023) ise çok büyük veriyle eğitilmiş, metin üreten bir modeldir. Bu raporda anlatılan model hazır bir modelden ince ayarlanmadı; küçük bir akışlı kodlayıcı rastgele ağırlıklardan eğitildi.

Ses çerçeveleri yazılacak karakterlerden çok daha fazladır. CTC (Graves vd., 2006) çıktıya bir "boş" simge ekler ve doğru metne indirgenen bütün çerçeve dizilerinin olasılığını toplar; böylece elle hizalama gerekmez. Akışlı tanımada bir başka seçenek RNN dönüştürücüdür (Graves, 2012).

### 2.2 Telaffuz hatası bulma

Bilgisayar destekli dil öğreniminde bu problem uzun süredir çalışılıyor. Franco ve arkadaşları (1999) ile Witt ve Young (2000), tanıma modelinin olasılıklarından ses birimi düzeyinde puan çıkarıp eşikle karar verdi. Daha yeni çalışmalar uçtan uca ağlar kullanıyor: Leung ve arkadaşları (2019) CNN-RNN-CTC, Wu ve arkadaşları (2021) Transformer tabanlı bir yapıyla hatayı bulup türünü belirlemeye çalıştı. Buradaki yaklaşım ilk gruba daha yakındır: model yalnızca kare olasılıklarını verir, kararı beklenen metni bilen ayrı bir eşleştirici alır. Bu çalışmalarla sayısal karşılaştırma yapılmadı, çünkü dil, veri ve ölçütler farklıdır.

## 3. Sistem Mimarisi

![Sistemin yapısı](sekiller/mimari.png)

Ses, Mel özniteliklerine çevrilip akışlı kodlayıcıdan geçer ve her 40 ms için boş, harf, hareke ve şedde olasılıkları çıkar. Bir konuşma algılayıcı da o anda konuşma mı sessizlik mi olduğunu bildirir. İzleyici bu iki bilgiyi mushaf metniyle birleştirip kelime kararı üretir; bir dil modeli değil, dinamik programlamaya dayalı bir eşleştirme algoritmasıdır.

## 4. Veri ve Lisanslar

Birinci eğitimde kullanılan veri (veri artırımından önceki saatler):

| Kaynak | Tür | Saat | Belgelenen lisans |
|---|---|---|---|
| tlog (Tarteel) | Başka bir uygulamanın kullanıcılarına ait tilavet kayıtları | 124,96 | CC BY 4.0 (koşullu erişim) |
| everyayah | Stüdyo kayıtları | 28,50 | Ses kayıtlarının lisansı belgelenmemiş |
| muaalem-annotated-v3 | Stüdyo kayıtları | 20,74 | MIT etiketi; ses sahibinin hakkı doğrulanmadı |
| ClArTTS | Klasik Arapça | 7,03 | CC BY 4.0 |
| Arabic Speech Corpus | Klasik/standart Arapça | 1,05 | CC BY 4.0 |
| Sessizlik ve gürültü | | 5,17 | |
| **Toplam** | | **187,46** | |

Veri artırımında SLR28 (gürültü ve yankı) ile MUSAN kullanıldı; bunların alt bölümlerinin lisansları tek tek doğrulanmadı. Etiket ve başvuru metni olarak Tanzil Osmani metni (v1.1, CC BY 3.0, harfi harfine kopyalama koşuluyla) kullanıldı. Veri kümelerinin hiçbiri bu projenin deposunda yeniden barındırılmaz. Kaynakların tümünün hak durumu eşit derecede açık değildir; özellikle stüdyo kayıtlarında ses sahibinin hakkı belgelenmiş değildir.

Devam eğitiminde (5.5) karışım değişti: stüdyo tilaveti, klasik Arapça ve ağırlıklı olarak VoxCPM2 (Apache-2.0) ile üretilmiş konuşma kullanıldı; örnek sesler Common Voice (CC0), düzyazı ve şiir metinleri Vikikaynak'tandır (CC BY-SA 4.0). tlog bu aşamada kullanılmadı.

## 5. Model ve Eğitim

> **Ağırlıklar hakkında açık beyan.** Depodaki defterin ürettiği ağırlıklar **Marqoom'un gerçek modellerinin ağırlıkları değildir.** Bunlar, ekteki Colab defterinde herkese açık bir kaynağın (ClArTTS, CC BY 4.0) küçük bir bölümü üzerinde, gösterim ve öğretim için eğitilen küçük bir modele aittir. Sonuçları gerçek modeli temsil etmez; gerçek modelin sonuçları bu rapordaki tablolardadır. Gerçek model daha önce yaklaşık 182 saatlik sesle (sessizlik ve gürültü hariç) eğitilmiştir ve ağırlıkları yayımlanmamıştır.

### 5.1 Kodlayıcı

Model, icefall deposundaki Zipformer2'nin küçük tarifine dayanır (Apache-2.0) ve toplam 22.351.585 parametrelidir. 80 bantlı Mel öznitelikleri önce evrişimli bir alt örneklemeden, sonra altı katman grubundan geçer. Her katmanda öz dikkat, evrişim ve ileri beslemeli ağ vardır. Gruplar diziyi farklı zaman çözünürlüklerinde işler: çözünürlük önce düşürülür, sonra yeniden yükseltilir. Ortadaki gruplar böylece geniş bir zaman aralığını daha ucuza tarar; "Zip" (fermuar) adı bu daralıp açılmadan gelir.

### 5.2 Akış (bekletmeden çalışma)

Okuyan sustuktan sonra karar vermek geç olacağı için model nedenseldir: bir parçayı işlerken yalnızca o parçayı ve geçmişi görür. Eğitimde parça boyu 16, 32 ve 64 kare, sol bağlam 64 ve 128 kare olarak değiştirildi (saniyede 50 karelik kodlayıcı çözünürlüğünde). Dışa aktarımda parça 16 (yaklaşık 320 ms), sol bağlam 128 karedir. Çıkış saniyede 25 karedir, yani her 40 ms için bir olasılık vektörü üretilir.

### 5.3 Çıkış simgeleri

Arapçada bir ses çoğu zaman harf, hareke ve bazen şeddeden oluşur. Her bileşimi ayrı bir sınıf yapmak 393 sınıf demektir (boş + 28 harf × 7 hareke durumu × 2 şedde durumu). Bunun yerine başlık 38 değer üretir: boş, 28 harf, 7 hareke ve uzatma durumu (sükûn, fetha, ötre, esre, elif, vav ve ya ile uzatma), şedde için 2 değer. 393 sınıflık dağılım bunlardan hesaplanır. Böylece model örneğin fethayı bütün harflerden gelen örneklerle öğrenir ve izleyici "harf doğru, hareke yanlış" ayrımını yapabilir.

### 5.4 Kayıp fonksiyonu

Ana kayıp CTC'dir. CTC'de model her karede bir simge ya da boş seçer; art arda tekrarlar birleştirilip boşlar silinince metin elde edilir. Örneğin sekiz karelik şu dizide (tire boşu gösterir):

| Kare | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| Simge | ق | ق | – | ا | ل | ل | – | – |

Tekrarlar birleştirilip boşlar silinince "قال" elde edilir. Eğitim sırasında doğru metni veren bütün kare dizilerinin toplam olasılığı artırılır.

Buna iki terim eklendi: ara bir katman grubunun çıkışından hesaplanan ikinci bir CTC ve aynı kaydın iki farklı biçimde maskelenmiş kopyasının çıktılarını birbirine yaklaştıran tutarlılık terimi (CR-CTC, Yao vd., 2025).

### 5.5 Eğitim

Birinci eğitim rastgele ağırlıklardan başladı ve L4 üzerinde 30 tur, 22,7 saat sürdü. Veri artırımında hız değişimi, yankı, gürültü, telefon kanalı benzetimi ve SpecAugment (Park vd., 2019) kullanıldı. icefall'dan alınan `zipformer.py` dosyasına ara katman çıktısını okumak için iki satır eklendi.

![Birinci eğitimin kayıp eğrisi](sekiller/kayip_birinci.png)

Eğitim kaybı düzenli iner; doğrulama kaybı son turlarda 0,09 civarında dalgalanır.

Birinci modelin zayıf yanı hataları "ezberden düzeltmesi"ydi; buna karşı bilerek hata içeren üretilmiş konuşmayla 3.000 güncellemelik bir devam eğitimi yapıldı (L4, 1,63 saat). Doğrulama kaybı 0,1748'dir, ancak veri karışımı değiştiği için birinci eğitiminkiyle karşılaştırılmaz.

Ekteki defterdeki öğretici model ise Zipformer değil, küçük ve akışsız bir Conformer + CTC modelidir. Böylece hazır `torchaudio` bileşenleriyle Colab'da ek dosya kopyalamadan baştan sona çalışır.

## 6. İzleyici

İzleyici, okuyanın bulunduğu yerin çevresindeki kelimelerden bir arama ağı kurar ve kare olasılıkları üzerinde dinamik programlama yapar. Sonraki kelimeye geçme, atlama, tekrar, geri dönme ve metin dışı konuşma bu ağda ayrı yollardır. Sesi önce düz yazıya çevirip sonra karşılaştırmaz. Her kelime için "kareleri doğru okunuş mu, yoksa belirli bir değişiklik (hareke, harf, düşme, fazlalık, başka kelime) mi daha ucuza açıklıyor?" sorusunu sorar. Fark eşiğin altındaysa kelime "doğru", üstündeyse "şüpheli", daha da yüksekse "hata" sayılır. Karar hemen verilmez; onu destekleyen sonraki bir kelime, bir sessizlik veya süre aşımı beklenir. Güven düşükse okuyanın yeri bütün metinde yeniden aranır.

### 6.1 Yapay bir örnek

Aşağıdaki örnek yöntemi göstermek için **elle uydurulmuştur**; cümle Kur'an'dan değildir ve maliyetler ölçüm değildir. Beklenen metin "ذَهَبَ الْوَلَدُ إِلَى الْمَدْرَسَةِ", okuyan ise ikinci kelimeyi fethayla "الْوَلَدَ" diye söylüyor.

1. Model ilk kelimenin karelerinde yüksek olasılıkla beklenen harf ve harekeleri verir. "Doğru okunuş" yolunun maliyeti düşüktür.
2. İkinci kelimede son harfin karelerinde fethanın olasılığı ötreden yüksektir.
3. İzleyici iki açıklamayı hesaplar. Diyelim doğru okunuşun maliyeti 9,0, "son hareke fetha" değişikliğinin maliyeti 3,5 olsun. Fark 5,5'tir.
4. Üçüncü ve dördüncü kelime beklenen metne uyar. Bu, okuyanın yerinde bir yanlışlık olmadığını doğrular.
5. Fark eşiği aşıyorsa ikinci kelime için karar çıkar: hata, türü hareke, beklenen ötre, duyulan fetha. Eşik aşılmıyorsa kuşku okuyan lehine çözülür ve kelime işaretlenmez.

Tasarlandığı hata türleri: yanlış hareke, değişen, düşen veya fazladan harf, değişen, atlanan veya fazladan kelime. Med süresi, gunne, kalkale, kalınlık-incelik gibi tecvid kuralları model çıktısında görünmediği için **yakalanmaz**.

## 7. Değerlendirme Yöntemi

- **Yakalama:** gerçek hatalardan sistemin "hata" veya "şüpheli" olarak işaretlediklerinin sayısı.
- **Yanlış alarm:** doğru okunduğu halde işaretlenen kelimelerin sayısı.
- **Duyulan / ezberlenen:** hata bulunan bir yerde modelin söyleneni mi, yoksa mushaftaki doğrusunu mu yazdığı.

Güven aralıkları %95 düzeyinde, yeniden örneklemeyle hesaplandı.

Kabul kümesi 34 kayıttır: 104 hata (58 hareke, 22 değişen kelime, 11 eksik kelime, 13 diğer) ve 6.228 doğru kelime. Ölçütler sonuç görülmeden önce imzalandı.

## 8. Sonuçlar

> Bu bölümdeki sonuçlar **bağımsız bir incelemeden geçmemiştir**; eğitim kodu da gözden geçirilmemiştir. Doğru yanıtların çoğu tek bir dinleyicinin kulağına veya okuyanın onayladığı bir hata listesine dayanır.

### 8.1 Model ve izleyici birlikte

Kabul kararı beş maddeye bakıyordu: toplam yakalama, hareke, değişen kelime, eksik kelime ve yanlış alarm. Değerler sonuç görülmeden imzalandı ve yayımlanmamaktadır. **Ne devam öncesi model ne de seçilen sürüm bu beş maddeden herhangi birini karşıladı.**

| Ölçüm | Devam öncesi | Seçilen (3.000) |
|---|---|---|
| Toplam yakalama (104) | 47 (%45,2) | 53 (%51,0) |
| Hareke (58) | 30 | 34 |
| Değişen kelime (22) | 12 | 14 |
| Eksik kelime (11) | 1 | 1 |
| Yanlış alarm (6.228) | 337 (%5,4) | 520 (%8,35) |

![Hata türüne göre yakalanan ve kaçırılan](sekiller/hata_turleri.png)

Yakalamadaki artış (+6, %95 aralık −1 ile 15) rastlantı sınırları içindedir; yanlış alarmdaki artış (+183, aralık 99 ile 288) ise değildir. Devam eğitimi daha fazla hata yakaladığını kanıtlayamadı, ama daha fazla yanlış uyarı verdiği belli oldu.

![Devam eğitimi boyunca yakalama ve yanlış alarm](sekiller/kontrol_noktalari.png)

Yakalama ilk 500 güncellemeden sonra yerinde sayar, yanlış alarm ise yükselmeye devam eder. Aynı tarifle eğitimi uzatmayı destekleyen bir işaret yoktur.

### 8.2 Sistem neleri, neden kaçırıyor?

Proje ölçümlerinden bilinenler şunlardır:

- **Model ezberdekini yazabiliyor.** Model söylenen yerine mushaftaki doğrusunu yazarsa izleyicinin elinde kanıt kalmaz (8.3'teki ölçüm).
- **Kanıtın bir kısmı karardan önce kayboluyor.** Model tek başına 104 hatanın 80'inden fazlasında mushaftan ayrılan bir çıktı veriyor; izleyiciden sonra yaklaşık 53'ü işaretli kalıyor. Kuşkunun okuyan lehine çözülmesi yanlış alarmı sınırlar, ama gerçek hataların bir kısmını da siler.
- **İzleyici yeri kaybedebiliyor.** 34 kaydın yaklaşık 8–10'unda okuyanın yeri yitirildiği görüldü; yitirilen bölümdeki kelimeler için karar verilmez.
- **Atlanan kelimeler neredeyse hiç görünmüyor** (11'de 1). Sistemin en zayıf olduğu hata türü budur.

Bu etkenlerin her birinin toplam kayba ne kadar katkı yaptığı ayrı ayrı ölçülmedi.

### 8.3 Birinci modelin tek başına ölçümü

Ayrı bir kümede (345 hata yeri, 7.282 doğru kelime; hata yerlerinin büyük bölümü tek bir okuyucudan) yalnızca model, temiz sesle ölçüldü:

| Ölçüm | Sonuç |
|---|---|
| Hareke hatasında ezberdekini yazma | %21,4 (27/126) |
| Hareke hatasında duyulanı yazma | %75,7 (87/115) |
| Harf hatasında ezberdekini yazma | %53,9 (48/89) |
| Harf hatasında duyulanı yazma | %31,3 (25/80) |
| Harf doğruluğu | %96,1 |
| Hareke doğruluğu | %96,3 |

Harf hatası örnekleri azdır. Yine de model, bu örneklerin yarısından fazlasında söyleneni değil ezberdekini yazdı. Bu küme ile 8.1'deki küme farklıdır; sayıları birbiriyle karşılaştırılmaz.

**Ne işe yaramadı, ne ölçülmedi?** Harfleri kesip eklemek çoğu durumda yeni harfin duyulmadığı bozuk ses üretti (11 örneğin 8'i). Üretilmiş hatalarla devam eğitimi modelin duyduğunu yazmasını artırdı, ama toplam sistemde kanıtlanmış bir yakalama artışı vermedi. Telefondaki hız ve bellek, görülmemiş okuyuculardaki başarım ve çocuk okuyucular ölçülmedi. Ölçüm kümeleri model seçmek için defalarca kullanıldığından artık bağımsız bir son sınav sayılmaz.

### 8.4 Defterdeki öğretici modelin sonuçları (Marqoom'un sonuçları değildir)

Küçük Conformer + CTC modeli (4,50 milyon parametre), ClArTTS'ten 5.122 kayıtla (6 saat) 40 tur eğitildi; L4 üzerinde eğitim ve değerlendirme 14,4 dakika sürdü. Test bölümü 205 kayıttır (0,25 saat) ve eğitimdekiyle aynı konuşmacıya aittir.

| Ölçüt | Sonuç |
|---|---|
| Karakter hata oranı (CER) | %7,5 |
| Kelime hata oranı (WER) | %37,0 |
| Yapay hataların yakalanması | %99,0 (203/205) |
| Yanlış alarm | %33,5 (499/1.489) |

![Öz dikkat haritası](sekiller/oz_dikkat.png)

**Yanlış alarm neden bu kadar yüksek?** Defterdeki denetim izleyici değildir: modelin yazdığı kelimeler beklenen kelimelerle harfi harfine hizalanır ve birebir aynı olmayan her kelime işaretlenir. Tek bir harf veya hareke yanlışı yeter. Kelimelerin %37'sinde model zaten hata yaptığı için doğru okunan kelimelerin üçte birinin işaretlenmesi bununla uyumludur.

**%99 neden bir başarı değildir?** Deneyde ses değiştirilmez; beklenen metindeki bir kelimenin harekesi bozulur. Model sesi doğru yazdığında da, başka bir yanlış yazdığında da bozulmuş kelimeyle eşleşmez. Bu yüzden sayı, gerçek bir okuma hatasının yakalanacağını göstermez.

**Bilinmeyen:** modelin kelime hatasının ne kadarının az veriden, kısa eğitimden veya model boyutundan geldiği denenmedi.

## 9. Ders Konularıyla İlişki

| Ders konusu | Projedeki karşılığı | Bağın gücü | İlişkinin sınırı |
|---|---|---|---|
| Transformer'ın iç yapısı | Zipformer kodlayıcısı, öz dikkat, akışta durum saklama | Güçlü | Model metni değil sesi kodlar |
| Simgeler ve gömmeler | Harf, hareke ve şedde düzeyinde simge tasarımı | Orta | Metin gömme modeli eğitilmedi |
| Temsil ve üretken modeller | Kodlayıcı tabanlı yapı | Orta | Üretken dil modeli yok |
| Eğitim ve ince ayar | Sıfırdan eğitim ve devam eğitimi | Orta | Büyük dil modeli ince ayarı (LoRA vb.) yapılmadı |
| Metin sınıflandırma (yalnızca ölçütler) | Başarımın oranlarla ölçülmesi | Zayıf | Metin sınıflandırıcı yok |
| Kümeleme | Uygulanmadı | Yok | Gelecek çalışma olabilir |

Sistemin kendisinde istem mühendisliği, erişimle zenginleştirilmiş üretim (RAG) veya ajan bileşeni yoktur. Aşağıda güçlü ve orta bağlar, ders kitabındaki (Alammar ve Grootendorst, 2024) karşılıklarıyla açıklanmıştır.

### 9.1 Transformer'ın iç yapısı (güçlü)

Kitabın üçüncü bölümü bir Transformer bloğunu iki parçayla anlatır: simgelerin birbirinden bilgi aldığı öz dikkat ve her konumu ayrı ayrı işleyen ileri beslemeli ağ. Birden çok dikkat başlığı farklı ilişki türlerini yakalar; konum bilgisi ayrıca verilir.

Bu projede aynı parçalar kodlayıcının her katmanındadır: birden çok dikkat başlığı, ileri beslemeli ağ ve göreli konum bilgisi. Fark girdidedir: diziyi metin simgeleri değil, 40–80 ms'lik ses kareleri oluşturur. Ayrıca evrişim katmanı eklenmiştir ve dikkat akış için sınırlanmıştır: bir konum geleceğe bakamaz. Kitaptaki üretken modeller de geleceğe bakmaz, ama nedenleri farklıdır; onlar sıradaki simgeyi tahmin eder, bu sistem ise bekletmeden karar vermek ister. Kitabın anlattığı anahtar-değer önbelleği fikrinin buradaki karşılığı, bir parçadan diğerine taşınan sol bağlam durumudur. Defterdeki "Öz dikkat haritası" öğretici modelin son katmanında bu ağırlıkların nasıl göründüğünü gösterir; bir haritaya bakarak modelin neyi "anladığı" söylenemez.

### 9.2 Simgeler ve gömmeler (orta)

Kitabın ikinci bölümü metnin kelime, alt kelime, karakter veya bayt düzeyinde simgelere bölünebildiğini ve seçimin modelin neyi kolay öğreneceğini etkilediğini anlatır. Büyük dil modelleri çoğunlukla alt kelime kullanır.

Burada alt kelime kullanmak amaca aykırı olurdu: hata çoğu zaman tek bir harekededir ve büyük bir simge bu farkı içinde saklar. Bu yüzden karakterden de ince bir ayrım yapıldı: harf, hareke ve şedde ayrı bileşenler olarak tahmin edilir (5.3). Kodlayıcının her kare için ürettiği vektör bir gömmedir, ama bu gömmeler tek başına kullanılmadı ve bir benzerlik modeli eğitilmedi.

### 9.3 Temsil modelleri ve üretken modeller (orta)

Kitabın birinci bölümü iki aileyi ayırır: girdiyi temsil eden kodlayıcı modeller (BERT) ve metin üreten kod çözücü modeller (GPT). Bu sistem birinci aileye yakındır. Metin üretmez; her kare için sınırlı bir simge kümesi üzerinde olasılık verir. Bu bilinçli bir tercihtir: güçlü bir üretici, duyduğunu değil beklediği metni tamamlamaya daha yatkın olabilir. 8.3'teki ölçüm, dil modeli olmayan bir kodlayıcının bile eğitim verisinden bu alışkanlığı edinebildiğini gösteriyor.

### 9.4 Sıfırdan eğitim ve ince ayar (orta)

Kitabın son bölümleri (10–12) önceden eğitilmiş modelleri göreve uyarlamayı anlatır: gömme modeli eğitimi, temsil modeli ince ayarı, üretken modelde LoRA ve tercih ayarı. Raporda anlatılan model için hazır ağırlık alınmadı; ağırlıklar rastgele başlatıldı. 5.5'teki devam eğitimi ince ayara benzer: aynı ağırlıklardan, farklı bir veri karışımıyla, kısa bir eğitim. Ölçüm de ince ayarda bilinen bir riski gösterdi: hedeflenen davranış (duyduğunu yazma) artarken başka bir ölçüt (yanlış alarm) kötüleşti.

### 9.5 Zayıf ve olmayan bağlar

Metin sınıflandırma bölümündeki kesinlik ve duyarlılık düşüncesi burada yakalama ve yanlış alarm olarak kullanıldı; ikisi birlikte okunmadan bir şey söylemez (8.4'teki %99 örneği). Kümeleme uygulanmadı.

## 10. Sınırlılıklar, Etik ve Gizlilik

Bu sistem bir hocanın yerini tutmaz. Hata kaçırabildiği gibi doğru okunan bir kelimeyi de işaretleyebilir; ikincisi okuyanı doğru bildiğinden şüpheye düşürebilir.

Ses kaydı kişisel veridir. Böyle bir sistemde kayıtlar yalnızca sahibinin açık onayıyla toplanmalı ve kullanılmalı, sahibi istediğinde silinebilmelidir. Bu projenin deposunda hiçbir kişinin ses kaydı, ses kesiti veya spektrogramı yayımlanmaz.

> **Ağırlıklar hakkında açık beyan.** Depodaki defterin ürettiği ağırlıklar Marqoom'un gerçek modellerinin ağırlıkları değildir; ClArTTS'in küçük bir bölümünde eğitilen öğretici modele aittir ve gerçek modeli temsil etmez. Gerçek modelin ağırlıkları yayımlanmamıştır.

Öğretici model tek konuşmacılı ve Kur'an tilaveti olmayan veriyle eğitildiği için başka okuyuculara ve tilavete genellenemez.

## 11. Sonuç ve Gelecek Çalışmalar

Sıfırdan eğitilen akışlı bir ses modeli ile bir izleyiciden oluşan sistem kuruldu, fakat hata yakalama için konulan ölçütlere ulaşılamadı. En açık eksik atlanan kelimelerdir (11'de 1). Devam eğitimi yakalamada kanıtlanmış bir artış sağlamadı, yanlış alarmı ise artırdı. Sonraki adımlar gerçek insan hatalarını içeren daha güvenilir veri, daha önce kullanılmamış bir kabul kümesi ve sonuçların bağımsız incelenmesi olmalıdır.

## Kaynakça

- Alammar, J., & Grootendorst, M. (2024). *Hands-On Large Language Models*. O'Reilly Media.
- Baevski, A., Zhou, H., Mohamed, A., & Auli, M. (2020). wav2vec 2.0: A Framework for Self-Supervised Learning of Speech Representations. *NeurIPS*.
- Devlin, J., Chang, M.-W., Lee, K., & Toutanova, K. (2019). BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding. *NAACL-HLT*.
- Franco, H., Neumeyer, L., Ramos, M., & Bratt, H. (1999). Automatic detection of phone-level mispronunciation for language learning. *Eurospeech*, 851–854.
- Graves, A. (2012). Sequence Transduction with Recurrent Neural Networks. *ICML Workshop on Representation Learning*.
- Graves, A., Fernández, S., Gomez, F., & Schmidhuber, J. (2006). Connectionist temporal classification. *ICML*.
- Gulati, A., vd. (2020). Conformer: Convolution-augmented Transformer for Speech Recognition. *Interspeech*, 5036–5040.
- Kulkarni, A., Kulkarni, A., Shatnawi, S. A. M., & Aldarmaki, H. (2023). ClArTTS: An Open-Source Classical Arabic Text-to-Speech Corpus. *Interspeech*, 5511–5515.
- Leung, W.-K., Liu, X., & Meng, H. (2019). CNN-RNN-CTC Based End-to-end Mispronunciation Detection and Diagnosis. *ICASSP*, 8132–8136.
- Park, D. S., vd. (2019). SpecAugment: A Simple Data Augmentation Method for Automatic Speech Recognition. *Interspeech*, 2613–2617.
- Radford, A., vd. (2023). Robust Speech Recognition via Large-Scale Weak Supervision. *ICML*, 28492–28518.
- Vaswani, A., vd. (2017). Attention Is All You Need. *NeurIPS*.
- Witt, S. M., & Young, S. J. (2000). Phone-level pronunciation scoring and assessment for interactive language learning. *Speech Communication*, 30, 95–108.
- Wu, M., Li, K., Leung, W.-K., & Meng, H. (2021). Transformer Based End-to-End Mispronunciation Detection and Diagnosis. *Interspeech*, 3954–3958.
- Yao, Z., vd. (2024). Zipformer: A faster and better encoder for automatic speech recognition. *ICLR*.
- Yao, Z., vd. (2025). CR-CTC: Consistency regularization on CTC for improved speech recognition. *ICLR*.
- k2-fsa/icefall (Apache-2.0). https://github.com/k2-fsa/icefall
- Tanzil Quran Text (Uthmani, v1.1), © Tanzil Project, https://tanzil.net, CC BY 3.0.

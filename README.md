<p align="center">
  <img src="assets/kapak.png" alt="Marqoom: Ezber Okumada Kelime Hatalarını Bulmak İçin Akışlı Konuşma Tanıma, YZM423 Büyük Dil Modelleri" width="720">
</p>

<p align="center">
  <a href="rapor/rapor.pdf"><img src="assets/dugme-rapor.png" alt="Rapor (PDF)" width="240"></a>
  <a href="notebooks/marqoom_ogretici.ipynb"><img src="assets/dugme-defter.png" alt="Colab defteri" width="240"></a>
</p>

# Marqoom

Ezber okumayı dinleyip hatalı görünen kelimeleri işaretleyen, akışlı konuşma tanımaya dayalı bir çalışma.

**YZM423 Büyük Dil Modelleri dersi final projesi · Hasan Oso**

Kod deposu: https://github.com/hasan-oso/marqoom-yzm423

> **Ağırlıklar hakkında açık beyan.** Depodaki defterin ürettiği ağırlıklar **Marqoom'un gerçek modellerinin ağırlıkları değildir.** Bunlar, ekteki Colab defterinde herkese açık bir kaynağın (ClArTTS, CC BY 4.0) küçük bir bölümü üzerinde, gösterim ve öğretim için eğitilen küçük bir modele aittir. Sonuçları gerçek modeli temsil etmez; gerçek modelin sonuçları rapordaki tablolardadır. Gerçek model daha önce yaklaşık 182 saatlik veriyle eğitilmiştir ve ağırlıkları yayımlanmamıştır.

<h2 align="center"><img src="assets/baslik-sistem.png" alt="Sistem Mimarisi" width="560"></h2>

<p align="center">
  <img src="assets/sistem.png" alt="Rapordaki sistem yapısı: 16 kHz ses, 80 bantlı Mel öznitelikleri, evrişimli alt örnekleme, Zipformer2 (6 blok, nedensel), CTC başlıkları (harf, hareke, şedde), kare olasılıkları (40 ms); izleyici bunları konuşma algılayıcı ve mushaf metniyle birleştirip kelime kararı verir (doğru / şüpheli / hata)" width="460">
</p>

Ses, Mel özniteliklerine çevrilip akışlı kodlayıcıdan geçer ve her 40 ms için boş, harf, hareke ve şedde olasılıkları çıkar. Bir konuşma algılayıcı da o anda konuşma mı sessizlik mi olduğunu bildirir. İzleyici bu iki bilgiyi mushaf metniyle birleştirip kelime kararı üretir; bir dil modeli değil, dinamik programlamaya dayalı bir eşleştirme algoritmasıdır.

<h2 align="center"><img src="assets/baslik-defter.png" alt="Öğretici Defter" width="560"></h2>

<p align="center">
  <img src="assets/defter.png" alt="Öğretici defterin adımları: simgeleştirme, Conformer + CTC eğitimi, CER/WER, dikkat haritası, basit hata işaretleme" width="460">
</p>

<h2 align="center"><img src="assets/baslik-icerik.png" alt="İçerik" width="560"></h2>

<p align="center">
  <a href="rapor/"><img src="assets/kart-rapor.png" alt="Rapor klasörü: rapor/" width="48%"></a>
  <a href="notebooks/marqoom_ogretici.ipynb"><img src="assets/kart-defter.png" alt="Öğretici defter: notebooks/" width="48%"></a>
  <a href="NOTICE"><img src="assets/kart-notice.png" alt="Atıflar: NOTICE" width="48%"></a>
  <a href="LICENSE"><img src="assets/kart-lisans.png" alt="Lisans: LICENSE" width="48%"></a>
</p>

| Dosya | Açıklama |
|---|---|
| [`rapor/`](rapor/) | proje raporu ([PDF](rapor/rapor.pdf), [Markdown](rapor/rapor.md)) |
| [`notebooks/marqoom_ogretici.ipynb`](notebooks/marqoom_ogretici.ipynb) | Colab (L4) öğretici defteri: simgeleştirme, Conformer + CTC eğitimi, CER/WER, dikkat haritası, basit hata işaretleme |
| [`NOTICE`](NOTICE) | kaynaklar ve atıflar |
| [`LICENSE`](LICENSE) | Apache License 2.0 |

<h2 align="center"><img src="assets/baslik-calistirma.png" alt="Çalıştırma" width="560"></h2>

Defteri Google Colab'da açın, çalışma zamanı türünü L4 GPU yapın ve tüm hücreleri sırayla çalıştırın.

<h2 align="center"><img src="assets/baslik-veri.png" alt="Veri ve Atıf" width="560"></h2>

ClArTTS: A. Kulkarni, A. Kulkarni, S. A. M. Shatnawi, H. Aldarmaki, "ClArTTS: An Open-Source Classical Arabic Text-to-Speech Corpus", Interspeech 2023. Lisans: CC BY 4.0. https://huggingface.co/datasets/MBZUAI/ClArTTS

Bu depoda hiçbir kişinin ses kaydı bulunmaz.

<h2 align="center"><img src="assets/baslik-lisans.png" alt="Lisans" width="560"></h2>

Bu depodaki defter kodu Apache License 2.0 altındadır (`LICENSE`). Lisans; rapor metnini, veri kümelerini ve model ağırlıklarını kapsamaz. Kaynakların kendi lisansları `NOTICE` dosyasındadır.

<p align="center">
  <img src="assets/ayrac.png" alt="Ses dalgası ayracı" width="100%">
</p>

<p align="center">
  <img src="assets/alt.png" alt="Marqoom logosu" width="320">
</p>

<p align="center">Marqoom, Hasan Oso tarafından kurulan ve onun yürütücülüğünde geliştirilen bir projedir; Tefsir Merkezi projenin ortağıdır.</p>

<p align="center">Apache License 2.0 · Copyright 2026 Hasan Oso</p>

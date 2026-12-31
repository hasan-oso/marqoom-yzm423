<img src="assets/banner.png" alt="Marqoom: Ezber Okumada Kelime Hatalarını Bulmak İçin Akışlı Konuşma Tanıma, YZM423 Büyük Dil Modelleri, Hasan Oso" width="100%">

# Marqoom

Ezber okumayı dinleyip hatalı görünen kelimeleri işaretleyen, akışlı konuşma tanımaya dayalı bir çalışma.

**YZM423 Büyük Dil Modelleri dersi final projesi · Hasan Oso**

**[Rapor (PDF)](rapor/rapor.pdf)** · **[Colab defteri](notebooks/marqoom_ogretici.ipynb)**

Kod deposu: https://github.com/hasan-oso/marqoom-yzm423

Marqoom, Hasan Oso tarafından kurulan ve onun yürütücülüğünde geliştirilen bir projedir; Tefsir Merkezi projenin ortağıdır.

> **Ağırlıklar hakkında açık beyan.** Depodaki defterin ürettiği ağırlıklar **Marqoom'un gerçek modellerinin ağırlıkları değildir.** Bunlar, ekteki Colab defterinde herkese açık bir kaynağın (ClArTTS, CC BY 4.0) küçük bir bölümü üzerinde, gösterim ve öğretim için eğitilen küçük bir modele aittir. Sonuçları gerçek modeli temsil etmez; gerçek modelin sonuçları rapordaki tablolardadır. Gerçek model daha önce yaklaşık 182 saatlik veriyle eğitilmiştir ve ağırlıkları yayımlanmamıştır.

## Sistem mimarisi

<img src="assets/mimari.png" alt="Rapordaki sistem yapısı: 16 kHz ses, 80 bantlı Mel öznitelikleri, evrişimli alt örnekleme, Zipformer2 (6 blok, nedensel), CTC başlıkları (harf, hareke, şedde), kare olasılıkları (40 ms); izleyici bunları konuşma algılayıcı ve mushaf metniyle birleştirip kelime kararı verir (doğru / şüpheli / hata)" width="100%">

Ses, Mel özniteliklerine çevrilip akışlı kodlayıcıdan geçer ve her 40 ms için boş, harf, hareke ve şedde olasılıkları çıkar. Bir konuşma algılayıcı da o anda konuşma mı sessizlik mi olduğunu bildirir. İzleyici bu iki bilgiyi mushaf metniyle birleştirip kelime kararı üretir; bir dil modeli değil, dinamik programlamaya dayalı bir eşleştirme algoritmasıdır.

## İçerik

| Dosya | Açıklama |
|---|---|
| [`rapor/`](rapor/) | proje raporu ([PDF](rapor/rapor.pdf), [Markdown](rapor/rapor.md)) |
| [`notebooks/marqoom_ogretici.ipynb`](notebooks/marqoom_ogretici.ipynb) | Colab (L4) öğretici defteri: simgeleştirme, Conformer + CTC eğitimi, CER/WER, dikkat haritası, basit hata işaretleme |
| [`NOTICE`](NOTICE) | kaynaklar ve atıflar |
| [`LICENSE`](LICENSE) | Apache License 2.0 |

## Çalıştırma

Defteri Google Colab'da açın, çalışma zamanı türünü L4 GPU yapın ve tüm hücreleri sırayla çalıştırın.

## Veri ve atıf

ClArTTS: A. Kulkarni, A. Kulkarni, S. A. M. Shatnawi, H. Aldarmaki, "ClArTTS: An Open-Source Classical Arabic Text-to-Speech Corpus", Interspeech 2023. Lisans: CC BY 4.0. https://huggingface.co/datasets/MBZUAI/ClArTTS

Bu depoda hiçbir kişinin ses kaydı bulunmaz.

## Lisans

Bu depodaki defter kodu Apache License 2.0 altındadır (`LICENSE`). Lisans; rapor metnini, veri kümelerini ve model ağırlıklarını kapsamaz. Kaynakların kendi lisansları `NOTICE` dosyasındadır.

---

<sub>Apache License 2.0 · Copyright 2026 Hasan Oso</sub>

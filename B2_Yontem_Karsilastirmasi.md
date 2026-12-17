# B2. Yöntem Karşılaştırması

Görüntüde hedef bulmak için kullanılan üç temel yaklaşımın nasıl çalıştığı, nerede işe yaradığı, nerede bozulduğu ve hız/doğruluk durumu aşağıda yer alıyor.

---

## 1. Renk Eşikleme ve Kontur Bulma

- **Ne yapar:** Görüntü önce RGB/BGR'den ışığa karşı daha dengeli olan HSV renk uzayına çevrilir. Hedef rengin alt-üst sınırlarıyla (`inRange`) siyah-beyaz (binary) bir maske çıkarılır; beyaz pikseller hedef rengi, siyahlar arka planı gösterir. Ufak gürültüler morfolojik işlemlerle (erosion, dilation) temizlendikten sonra beyaz bölgelerin dış sınırları (**kontur**) bulunur ve hedefin alanı ile merkez noktası hesaplanır.
- **Nerede iyi çalışır:** Işığın sabit kaldığı, arka planın sade olduğu ve hedef renginin çevreden net ayrıldığı kapalı veya kontrollü alanlarda (örneğin düz fon önünde kırmızı/mavi balon) çok rahat çalışır.
- **Nerede başarısız olur:** Ortam ışığı değiştiğinde, hedefe gölge düştüğünde ya da arka planda hedefle aynı renkte başka cisimler varsa maske bozulur ve yanlış tespitler başlar. Hedef başka bir şeyin arkasında kısmen kalırsa tek nesne iki ayrı kontura bölünebilir, sadece renge baktığı için de aynı renkteki farklı maket türlerini ayırmada yetersiz kalır.
- **Hız ve doğruluk:** Basit piksel karşılaştırması yaptığı için sade bir CPU'da bile çok yüksek FPS ve düşük gecikmeyle çalışır. Doğruluk tarafında ise çevre şartlarına çok hassas olduğu için tek başına güvenilirliği düşüktür.

---

## 2. Hareket Tespiti (Kare Farkı ve Arka Plan Çıkarma)

- **Ne yapar:** İki temel yolu var. **Kare farkı (Frame Differencing)** ardışık iki karenin piksel değerlerini birbirinden çıkarır ve belirli eşiğin üstündeki değişimleri hareket diye işaretler. **Arka plan çıkarma (Background Subtraction - örneğin MOG2, KNN)** ise sahnenin sabit arka planını zamanla öğrenir; her yeni kareden bu arka planı çıkarıp sadece hareket eden ön plan nesnelerini bırakır.
- **Nerede iyi çalışır:** Kameranın tamamen sabit durduğu ve arka planın hareket etmediği ortamlarda, rengini veya şeklini önceden bilmediğimiz hareketli hedefleri yakalamada iyi sonuç verir.
- **Nerede başarısız olur:** Kamera hareket ettiği anda (örneğin pan-tilt taret hedefi takip için döndüğünde) sahnedeki tüm pikseller kaydığı için yöntem tamamen çöker. Hedef durduğunda bir süre sonra arka planın parçası sanılıp kaybolur. Ani ışık değişimi, gölge ya da rüzgarla sallanan arka plan cisimleri sahte hareket tespiti üretir.
- **Hız ve doğruluk:** İşlem yükü hafif olduğu için CPU'da gerçek zamanlı çalışabilir. Sabit kamera ve hareketli hedef şartı sağlanıyorsa orta-iyi doğruluk verir; kamera hareketliyse ya da hedef duruyorsa doğruluk sıfıra yakın düşer.

---

## 3. Derin Öğrenme ile Nesne Tespiti (YOLO'nun Temel Fikri)

- **Ne yapar:** YOLO (*You Only Look Once*), görüntüyü önce bölge önerisi sonra sınıflandırma diye iki adıma bölmeden evrişimsel sinir ağından (CNN) **tek seferde** geçirir. Görüntüyü `S x S` ızgaraya böler; her hücre kendi alanına düşen nesneler için sınırlayıcı kutu koordinatlarını, güven skorunu ve sınıf olasılıklarını aynı anda tahmin eder. En sonda **NMS (Non-Maximum Suppression)** ile aynı nesne üstündeki fazladan kutular elenir.
- **Nerede iyi çalışır:** Karmaşık arka planlarda, değişen ışıkta, kamera hareket halindeyken ve hedefler birbirini kısmen kapattığında çok iyi çalışır. Hem hedefin yerini hem sınıfını (örneğin dost/düşman maket ve balon ayrımı) tek seferde verebilir.
- **Nerede başarısız olur:** Eğitim verisinde olmayan yeni hedef türlerinde ya da görülmemiş açılarda hata yapabilir. Çok uzakta sadece birkaç piksel kaplayan küçük hedeflerde ve ağır hareket bulanıklığında güven skoru düşer, bir de etiketli veri seti, model eğitimi ve gerçek zamanlı hız için tercihen GPU/NPU gerekir.
- **Hız ve doğruluk:** Küçük modellerle (nano/small) gömülü GPU veya NPU üstünde (örneğin NVIDIA Jetson) gerçek zamanlı 30-100+ FPS alınabilir; sade CPU'da diğer iki yönteme göre yavaştır. Doğruluk ve farklı ortamlara uyum konusunda üçü arasında açık ara en güçlüsüdür.

---

## Karşılaştırma Tablosu

| Kriter | Renk Eşikleme ve Kontur | Hareket Tespiti (Kare Farkı / Arka Plan Çıkarma) | Derin Öğrenme (YOLO) |
| :--- | :--- | :--- | :--- |
| **Temel mantık** | HSV eşikleme ile maske ve sınır çıkarma | Ardışık kare veya arka plan modeli farkı | Tek geçişte CNN ile kutu ve sınıf tahmini |
| **Hareketli kamera uyumu** | Uyumlu (renk korunduğu sürece) | Uyumsuz (kamera dönünce tüm sahne hareketli görünür) | Tam uyumlu |
| **Durağan hedef tespiti** | Tespit edebilir | Tespit edemez (hedef durunca kaybolur) | Tespit edebilir |
| **Sınıf / tip ayrımı** | Zayıf (sadece renk ve kaba şekil) | Yok (sadece hareket eden kütleyi bulur) | Yüksek (eğitilen tüm sınıfları ayırır) |
| **Işık ve arka plan dayanımı** | Düşük | Düşük | Yüksek (uygun veriyle eğitildiyse) |
| **Hız ve donanım ihtiyacı** | Çok hızlı (CPU yeterli) | Hızlı (CPU yeterli) | GPU/NPU ile hızlı, sade CPU'da yavaş |
| **Genel doğruluk** | Düşük-Orta | Düşük-Orta (sadece sabit kamerada) | Yüksek |

---

## Kaynaklar
- OpenCV - _Thresholding Operations using inRange_: [https://docs.opencv.org](https://docs.opencv.org/4.x/da/d97/tutorial_threshold_inRange.html) (erişim: 17.12.2026)
- OpenCV - _Contours: Getting Started_: [https://docs.opencv.org](https://docs.opencv.org/4.x/d4/d73/tutorial_py_contours_begin.html) (erişim: 17.12.2026)
- OpenCV - _How to Use Background Subtraction Methods_: [https://docs.opencv.org](https://docs.opencv.org/4.x/d1/dc5/tutorial_background_subtraction.html) (erişim: 17.12.2026)
- Redmon ve ark. (2016) - _You Only Look Once: Unified, Real-Time Object Detection_: [https://arxiv.org](https://arxiv.org/abs/1506.02640) (erişim: 17.12.2026)

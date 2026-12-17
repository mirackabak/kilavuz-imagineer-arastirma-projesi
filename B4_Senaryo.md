# B4. Senaryo

**Senaryo:** Kapalı bir alanda, sabit bir kamerayla 5-15 m uzaklıkta hareket eden balon ve maket hedefleri bulmak.

---

## 1. İlk Olarak Hangi Yöntemi Denerdim ve Neden?

İlk aşamada **arka plan çıkarma (MOG2) + HSV renk eşikleme ve kontur analizi** birleşimini denerdim.

- **Neden bu yöntem:** Kamera sabit, hedefler hareketli olduğu için arka plan çıkarma sahnedeki durağan her şeyi (duvar, direk, masa vb.) doğrudan eler ve sadece hareket eden cisimleri öne çıkarır. Bu maskenin üstüne HSV renk filtresi ve alan/oran kontrolü eklenince hem renkli balonlar hem hareketli maketler düşük işlem yüküyle (CPU'da yüksek FPS) hızlıca ayrışır. Veri toplayıp model eğitmeden ilk gün çalışan bir prototip çıkarılabilir.
- **İleri aşama notu:** Eğer ileride maket türlerini (dost/düşman sınıfı) hassas ayırmak gerekirse ya da kamera taret üstünde dönmeye başlarsa bu hibrit yapıdan hafif bir YOLO modeline (örneğin YOLOv8n/YOLO11n) geçmek gerekir.

---

## 2. Zorlayıcı Durumlarda Ne Olur, Nasıl Fark Edilir ve Ne Yapılır?

### a) Ortam Işığının Değişmesi
- **Nasıl etkilenir:** Ani parlaklık değişimi veya gölge düşmesi, arka plan çıkarmada sahnenin büyük bölümünün "hareketli" görünmesine yol açar. HSV tarafında doygunluk (`S`) ve parlaklık (`V`) değerleri kaydığı için hedef maskesi parçalanır ya da tamamen kaybolur.
- **Nasıl fark edilir:** Ön plan maskesindeki beyaz piksel oranı normalde %2-5 civarındayken bir anda %30'un üstüne sıçrar, ortalama kare parlaklığı değişir veya tek karede gereksiz yere çok sayıda kontur çıkar.
- **Ne yapardım:** Kameranın otomatik pozlama (auto-exposure) ve otomatik beyaz dengesini sabitler, MOG2'nin gölge tespitini (`detectShadows=True`) açardım. Işık değişimini yumuşatmak için ön işlemede CLAHE gibi yerel kontrast dengeleme uygular, HSV'de `H` (renk özü) kanalına ağırlık verip `S` ve `V` aralıklarını biraz daha esnek tutardım.

### b) Hedefin Bir Kısmının Kapanması (Kısmi Oklüzyon)
- **Nasıl etkilenir:** Hedef başka bir nesnenin arkasından geçerken görünen kontur alanı küçülür ya da tek hedef iki ayrı parçaya bölünür, bu da merkez noktasının aniden sıçramasına veya hedefin birkaç kare boyunca kaybolmasına yol açar.
- **Nasıl fark edilir:** Takip edilen hedefin kutu alanında ve en-boy oranında ani düşüş olur; hedef merkezi fiziksel hız sınırının dışında bir sıçrama yapar ya da ardışık 2-3 karede tespit hiç gelmez.
- **Ne yapardım:** Tespit çıktısını ham haliyle kullanmak yerine her hedef için **Kalman filtresi** veya basit bir takipçi (tracker) eklerdim. Hedef kısa süreliğine kapandığında önceki hız ve yön bilgisinden konumu tahmin edilir, tekrar çıkınca aynı kimlikle (ID) eşleşir. Yakın mesafedeki bölünmüş konturları da morfolojik kapatma (closing) ile birleştirirdim.

### c) Görüntünün Bulanıklaşması (Hareket Bulanıklığı / Odak Kaybı)
- **Nasıl etkilenir:** 5-15 m mesafedeki hızlı balon ve maketlerin kenarları silikleşir, hedef arka plan rengine karışır. Kontur sınırları bozulur ve küçük hedefler eşik altında kalıp kaçırılabilir.
- **Nasıl fark edilir:** Her karede **Laplacian varyansı** (kenar keskinliği ölçütü) hesaplanıp izlenebilir, bu değer belirli eşiğin altına düştüğünde görüntünün bulanıklaştığı sayısal olarak anlaşılır.
- **Ne yapardım:** Hareket bulanıklığının ana sebebi uzun pozlama süresi olduğu için kameranın **pozlama süresini (shutter speed)** kısaltır, gerekirse kapalı alanda ek sabit aydınlatma kullanır ve FPS'yi yükseltirdim. Odak kaybı olmaması için otomatik odağı (autofocus) kapatıp 5-15 m aralığına sabit odak ayarı yapardım. Çok bulanık kareleri de Laplacian eşiğiyle eleyip takipçinin hatalı veriyle bozulmasını engellerdim.

---

## Kaynaklar
- OpenCV - _How to Use Background Subtraction Methods_: [https://docs.opencv.org](https://docs.opencv.org/4.x/d1/dc5/tutorial_background_subtraction.html) (erişim: 17.12.2026)
- OpenCV - _Histograms - 2: Histogram Equalization (CLAHE)_: [https://docs.opencv.org](https://docs.opencv.org/4.x/d5/daf/tutorial_py_histogram_equalization.html) (erişim: 17.12.2026)
- OpenCV - _cv::KalmanFilter Class Reference_: [https://docs.opencv.org](https://docs.opencv.org/4.x/dd/d6a/classcv_1_1KalmanFilter.html) (erişim: 17.12.2026)
- PyImageSearch - _Blur detection with OpenCV_: [https://pyimagesearch.com](https://pyimagesearch.com/2015/09/07/blur-detection-with-opencv/) (erişim: 17.12.2026)

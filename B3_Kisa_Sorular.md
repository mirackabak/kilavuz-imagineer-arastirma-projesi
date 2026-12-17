# **B3 KISA SORULAR**
## 1) IoU Hesabı
- **Verilenler:** A kutusu `(0,0)-(4,4)`, B kutusu `(2,2)-(6,6)`
- **Alanlar:**
    - A kutusu: `4 x 4 = 16`
    - B kutusu: `4 x 4 = 16`
- **Kesişim alanı:** İki kutu x ekseninde `2` ile `4` arasında (genişlik `2`), y ekseninde `2` ile `4` arasında (yükseklik `2`) çakışıyor. Kesişim alanı = `2 x 2 = 4`.
- **Birleşim alanı:** `16 + 16 - 4 = 28`
- **IoU:** `4 / 28 ≈ 0.143` (%14.3)
- **Yorum:** Sonuç %50'den yani 0.50'den oldukça uzak olduğu için kutu örtüşmesi yetersiz, tespit başarısızdır.
## 2) 30 FPS ve 50 ms İşlem Süresi
- **İki kare arası süre:** 1 saniye = 1000 milisaniye (ms) olduğu için `1000 / 30 ≈ 33.33 ms`, yani iki kare arası süre yaklaşık 33.33 ms sürer.
- **Saniyede işlenen kare:** `1000 ms / 50 ms = 20 FPS`, yani saniyede 20 kare işlenebilir.
## 3) %95 Doğruluk Yanılgısı
- **Neden yanıltıcı:** 100 görüntü olan bir testte halihazırda 95 boş görüntü, 5 hedefli görüntü olup her görüntüye "hedef yok" diyen bir dedektör için `TN = 95`, `TP = 0`, `FN = 5`, `FP = 0` olur. Doğruluk (Accuracy) `(TP + TN) / Toplam = 0.95 = %95` çıkar ama model gerçek hedefleri yakalayamaz. Ek olarak sınıf dengesizliği (class imbalance) olduğunda doğruluk tek başına yanıltıcıdır.
- **Bakılması gereken ölçütler:**
    - **Duyarlılık (Recall):** `TP / (TP + FN)` - Gerçek hedeflerin kaçını yakaladığımızı ölçer; bu modelde `0` çıkar ve sorun hemen görünür.
    - **Kesinlik (Precision):** `TP / (TP + FP)` - "Hedef var" dediklerinin kaçının gerçekten hedef olduğunu gösterir.
    - **F1 Skoru:** Precision ve Recall'un harmonik ortalaması; dengesiz veri setlerinde `TN`'yi hesaba katmadığı için gerçek performansı gösterir.
    - **mAP / PR Eğrisi:** Nesne tespitinde farklı eşik değerleri ve kutu örtüşmesi (`IoU`) ile birlikte genel başarımı ölçmek için kullanılır.
## KAYNAKLAR
- Google Developers ML Crash Course - _Classification: Accuracy, recall, precision, and related metrics_: [https://developers.google.com](https://developers.google.com/machine-learning/crash-course/classification/accuracy-precision-recall) (erişim: 17.12.2026)
- PyImageSearch - _Intersection over Union (IoU) for object detection_: [https://pyimagesearch.com](https://pyimagesearch.com/2016/11/07/intersection-over-union-iou-for-object-detection/) (erişim: 17.12.2026)
# Demo - Nesne Tespiti Gözlemleri

- **Demo Linki:** Ultralytics YOLO11 Hugging Face Space - [https://huggingface.co](https://huggingface.co/spaces/Ultralytics/YOLO11) (erişim: 17.12.2026)
- **Ayarlar:** Model `yolo11n`, giriş boyutu `640`, güven eşiği (`confidence`) `0.25`, `IoU` eşiği `0.70`.
- **Test Görselleri:** Kendi çektiğim iki TEKNOFEST videosundan alınan akrobasi uçağı ve iki T129 ATAK helikopteri kareleri.

---

## Gözlemler

Kendi çektiğim TEKNOFEST videolarından aldığım iki kareyi `yolo11n` modeliyle canlı web demosunda test ettim. İlk karede model gökyüzündeki kırmızı akrobasi uçağını duman izlerinden etkilenmeden `0.913` güven skoruyla `airplane` olarak yakaladı, ama `IoU = 0.70` eşiği biraz yüksek kaldığı için aynı uçağın üzerinde iç içe iki kutu oluştu (NMS eşiğinin pratik etkisini doğrudan gösterdi). İkinci karedeki iki T129 ATAK helikopteri de gökyüzünde ayrı ayrı ve temiz biçimde yakalandı, fakat standart COCO veri setinde `helicopter` sınıfı olmadığı için ikisi de `0.78` güven skoruyla `airplane` olarak etiketlendi, bu da Çelikkubbe Aşama 3'teki gibi uçak, helikopter ve İHA ayrımı gereken görevlerde hazır modelin yetmeyeceğini ve kendi veri setimizle özel eğitim (fine-tuning) yapmamız gerektiğini canlı olarak gösterdi. Helikopter karesinin altındaki kalabalıkta ise öndeki izleyiciler `person` (`0.26`-`0.59`) olarak bulunurken arka sırada kısmen kapanan kişilerin kaçırıldığı görüldü.

### Demo Çıktıları

![Akrobasi uçağı YOLO11 çıktısı](./gorseller/demo_ucak.png)

![T129 ATAK helikopterleri YOLO11 çıktısı](./gorseller/demo_helikopter.png)

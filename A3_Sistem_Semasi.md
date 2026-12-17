# A3. Sistem Şeması

Aşağıdaki şema, hava savunma sisteminde görüntü almadan atışa kadar giden temel akışı ve bir sorun çıktığında sistemin nasıl durdurulacağını gösteriyor.

```mermaid
flowchart TD
    K["1. Kamera (Görüntü Alma)"] --> KR["2. Karar (Tespit ve Takip)"]
    KR --> H["3. Hareket (Pan-Tilt Yönlendirme)"]
    H --> EM{"4. Emniyet Kontrolü<br/>(Yasak Bölge & Dost/Düşman)"}
    EM -- "Güvenli ve düşman kilitli" --> A["5. Atış (Tetikleme)"]
    EM -- "Yasak bölge / dost hedef / hata" --> KLT["Yazılımsal Kilit (Atış Engelli)"]
    KLT -.-> KR

    ES["ACİL DURDURMA (E-Stop)<br/>Donanımsal Güç Kesme"] ==>|"Motor gücünü keser"| H
    ES ==>|"Tetik gücünü keser"| A
    ES -.->|"Durum sinyali bildirir"| KR
```

---

## Kutu Açıklamaları

- **1. Kamera (Görüntü Alma):** Hedef sahasından belirli FPS ve çözünürlükte canlı görüntü kareleri alıp işleme birimine aktarır.
- **2. Karar (Tespit ve Takip):** Gelen karelerde hedefi bulur, dost-düşman ayrımını yapar ve taretin dönmesi gereken açı farkını hesaplar.
- **3. Hareket (Pan-Tilt Yönlendirme):** Karar biriminden gelen komutla yatay (pan) ve dikey (tilt) motorları sürüp namluyu hedefe çevirir.
- **4. Emniyet Kontrolü (Yasak Bölge & Dost/Düşman):** Namlunun yasak bölgeye girmediğini, hedefin düşman olduğunu ve kilitlenmenin oturduğunu doğrulamadan atış izni vermez.
- **5. Atış (Tetikleme):** Emniyet onayından sonra sadece hedef kilitliyken atış mekanizmasını tetikler.
- **Yazılımsal Kilit (Atış Engelli):** Yasak bölge ihlali, dost hedef algılanması veya hedef kaybı olduğunda yazılım atışı kesip sistemi tekrar takip adımına döndürür.
- **Acil Durdurma (E-Stop - Donanımsal Güç Kesme):** Tehlike anında veya yazılım kilitlendiğinde operatör dış kablolu acil durdurma butonuna basar; yazılımdan bağımsız olarak hem motorların hem atış hattının gücü fiziksel olarak kesilir ve sistem anında durur.

---

## Kaynaklar
- TEKNOFEST 2026 Çelikkubbe Hava Savunma Sistemleri Yarışması Teknik Şartnamesi (*Madde 4.2*, *Madde 5.4*, *Madde 6*): [https://cdn.teknofest.org](https://cdn.teknofest.org/media/upload/userFormUpload/2026_%C5%9Eartname_TR_v1.5_Y0WSf.pdf) (erişim: 17.12.2026)


# Gerçek Zamanlı Teslimat Rotası Planlama

    Günümüzde motokuryeler ile paket teslimatı pek çok işletme tarafından kullanılmaktadır. Özellikle yemek sektöründe önemli bir yeri vardır. Geliştirmiş olduğumuz proje,paket teslimatı sürecinde kuryeye teslimat için gerekli en kısa yolu hesaplamaktadır.


## Kullanılan Teknolojiler
### FastAPI

![](https://fastapi.tiangolo.com/img/logo-margin/logo-teal.png)

FastAPI, standart Python türü ipuçlarına dayalı Python 3.6+ ile API'ler oluşturmaya yönelik modern, hızlı (yüksek performanslı) bir web çerçevesidir.

[FastAPI Resmi Dökümanı](https://fastapi.tiangolo.com/)

### MongoDB
![](https://www.erkanceran.com/wp-content/uploads/mongodb.png)
MongoDB; MongoDB Inc. tarafından ölçeklenebilir, doküman tabanlı, C++ ile geliştirilmiş açık kaynak, NoSQL veritabanı uygulamasıdır.
 
[Mongo Resmi Dokumanı](https://docs.mongodb.com/)

### Uzaklık Hesaplama
Projede enlem be boylam bilgileri bilinen iki nokta aradındaki uzaklığı hesaplamak için. Eksen eğikliğini de hesaba katarak daha doğru bir hesaplama yapılmasını sağlayan Haversive Uzaklık Hesaplama methodu kullanılmakdatır. 

![](https://miro.medium.com/max/1400/1*RmJybWbSHzu4Nvc2elw9Ug.png)

Detaylı Bilgi için [Tıklayınız](https://medium.com/@sddkal/koordinatlar-aras%C4%B1-uzakl%C4%B1k-hesab%C4%B1-i%C3%A7in-haversine-fonksiyonu-982d90c550bf)

## Uygulamanın Çalışma Mantığı

1. Kurye konum bilgilerini /get/sender API'ına gönderir. Uygulama kuryesı atanmamış siparişi olan göndericilerden,kuryeye en yakın olan gönderici bilgisini döner.
2. Kurye /get/path/ API'ına gönderici bilgisini ve kendi kimlik bilgilerini gönerir. Uygulama en kısa yolu hesaplayarak kuryeye göner.





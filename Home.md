
# Gerçek Zamanlı Teslimat Rotası Planlama

## Projenin Amacı
Günümüzde motokuryeler ile paket teslimatı pek çok işletme tarafından kullanılmaktadır.
Özellikle yemek sektöründe önemli bir yeri vardır. Hem son kullanıcının hizmetten memnun kalması hem de işletmenin yakıt tasarrufu, daha kısa zaman içerisinde daha fazla müsteriye hizmet etmek istermesi gibi nedenler ile paket teslimatının hızlı bir şekilde yapılması önem taşımaktadır. Bu projede, birden fazla restorant veya göndericiye hizmet eden kuryeler düşünülmüştür. Kurye uygulama aracılığıyla kendisine en yakın göndericiyi bulur. Daha sonra uygulamaya ilgili gönderici bilgisini göndererek, göndericinin paketleri için en kısa teslimat rotasını edinir. Böylelikle hem kurye daha az yol katederek yakıt tasarrufu sağlar hem de paket teslimatı daha hızlı bir şekilde gerçekleştirilir.

## Kullanılan Teknolojiler

### Python 3.7.6

![pyhon logo](https://upload.wikimedia.org/wikipedia/commons/thumb/c/c3/Python-logo-notext.svg/640px-Python-logo-notext.svg.png)

Python, nesne yönelimli, yorumlamalı, birimsel ve etkileşimli yüksek seviyeli, platform bağımsız bir programlama dilidir. Girintilere dayalı basit söz dizimi, dilin öğrenilmesini ve akılda kalmasını kolaylaştırır. Python ile sistem programlama, kullanıcı arabirimi programlama, ağ programlama, web programlama, uygulama ve veri tabanı yazılımı programlama gibi birçok alanda yazılım geliştirilebilir.
***

### FastAPI

![](https://fastapi.tiangolo.com/img/logo-margin/logo-teal.png)

FastAPI, standart Python türü ipuçlarına dayalı Python 3.6+ ile API'ler oluşturmaya yönelik modern, hızlı (yüksek performanslı) bir web çerçevesidir. FastAPI, Pydantic'i temel alır ve verileri doğrulamak, seri hale getirmek ve seri durumdan çıkarmak ve OpenAPI belgelerini otomatik olarak oluşturmak için ipuçları verir. FastAPI hızlı bir şekilde API oluşturmanıza olanak sağlar.

[FastAPI Resmi Dökümanı](https://fastapi.tiangolo.com/)

### MongoDB

![](https://www.erkanceran.com/wp-content/uploads/mongodb.png)
MongoDB; MongoDB Inc. tarafından ölçeklenebilir, doküman tabanlı, C++ ile geliştirilmiş açık kaynak, NoSQL veritabanı uygulamasıdır.
 
[Mongo Resmi Dokumanı](https://docs.mongodb.com/)

## Yöntem
Uygulama temelde iki adımdan oluşur.

İlk Adımda kurye kendi konum bilgilerini request body içerisine ekleyerek /get/sender/ API ına POST request atar. API Kendisine en yakın göndericinin id ve mesafe bilgisini kuryeye gönderir.
![](https://github.com/umutBayraktar/courier-path/blob/master/navigasyon/img/Screenshot%20from%202022-01-02%2016-37-15.png)

#### Request Body

![get-sender-api-request-body](https://github.com/umutBayraktar/courier-path/blob/master/navigasyon/img/get-sender-body.png)

#### Request Response

![get-sender-api-response](https://github.com/umutBayraktar/courier-path/blob/master/navigasyon/img/get-sender-response.png)

İkinci adımda ise ilk API daki göndericiye gidip paketleri aldıktan sonra /get/path API ına ilk API dan gelen gönderici ID sini(sender) ve kendi ID sini gönererek en kısa rota bilgisini edinir. Response içerisinde gelen path_list bildisi kuryenin sıra ile gitmesi gereken noktaların alıcı, adres ve uzaklık bilgilerini edinir.

#### Request Body

![get-path-request](https://github.com/umutBayraktar/courier-path/blob/master/navigasyon/img/get-path-request.png)

#### Request Response

![get-path-response](https://github.com/umutBayraktar/courier-path/blob/master/navigasyon/img/get-path-response.png)


### Uzaklık Hesaplama
Projede enlem be boylam bilgileri bilinen iki nokta aradındaki uzaklığı hesaplamak için. Eksen eğikliğini de hesaba katarak daha doğru bir hesaplama yapılmasını sağlayan Haversive Uzaklık Hesaplama methodu kullanılmakdatır. 

![](https://miro.medium.com/max/1400/1*RmJybWbSHzu4Nvc2elw9Ug.png)

Detaylı Bilgi için [Tıklayınız](https://medium.com/@sddkal/koordinatlar-aras%C4%B1-uzakl%C4%B1k-hesab%C4%B1-i%C3%A7in-haversine-fonksiyonu-982d90c550bf)

## Uygulamanın Çalışma Mantığı

1. Kurye konum bilgilerini /get/sender API'ına gönderir. Uygulama kuryesı atanmamış siparişi olan göndericilerden,kuryeye en yakın olan gönderici bilgisini döner.
2. Kurye /get/path/ API'ına gönderici bilgisini ve kendi kimlik bilgilerini gönerir. Uygulama en kısa yolu hesaplayarak kuryeye göner.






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

### Adım 1

İlk Adımda kurye kendi konum bilgilerini request body içerisine ekleyerek /get/sender/ API ına POST request atar. API Kendisine en yakın göndericinin id ve mesafe bilgisini kuryeye gönderir.
![](https://github.com/umutBayraktar/courier-path/blob/master/navigasyon/img/Screenshot%20from%202022-01-02%2016-37-15.png)

#### Request Body

![get-sender-api-request-body](https://github.com/umutBayraktar/courier-path/blob/master/navigasyon/img/get-sender-body.png)

#### Request Response

![get-sender-api-response](https://github.com/umutBayraktar/courier-path/blob/master/navigasyon/img/get-sender-response.png)

### Adım 2

İkinci adımda ise ilk API daki göndericiye gidip paketleri aldıktan sonra /get/path API ına ilk API dan gelen gönderici ID sini(sender) ve kendi ID sini gönererek en kısa rota bilgisini edinir. Response içerisinde gelen path_list bildisi kuryenin sıra ile gitmesi gereken noktaların alıcı, adres ve uzaklık bilgilerini edinir.

#### Request Body

![get-path-request](https://github.com/umutBayraktar/courier-path/blob/master/navigasyon/img/get-path-request.png)

#### Request Response

![get-path-response](https://github.com/umutBayraktar/courier-path/blob/master/navigasyon/img/get-path-response.png)

### Rotanın Oluşturulması

get/path API ında rota oluşturulurken kuryenin göndericinin adresine gittiği ve başlangıç noktasının gönderici adresi olduğu varsayılır.
1. Göndericiye ve teslimat noktaları arasındaki uzaklıklar hesaplanır ve en yakın teslimat noktası secilir ve yol listesine eklenir.

   Uzaklıklar Hesaplanırken varsayılan olarak Haversine mesafe hesaplama yöntemi kullanılmıştır. Uygulamada öklidyan mesage hesaplama da kullanılabilir durumdadır ama kullanılmamaktadır.
2. Önceki adımda bulunan teslimat noktasi, teslimat listesinden çıkarılır.
3. Teslimat listesinde eleman var ise yol listesindeki son eleman için teslimat listesindeki noktalar ile uzaklıklar hesaplanır ve en kısa uzaklığa sahip olan teslimat noktası yol listesine eklenir.
4. Teslimat listesindeki tüm noktalar bitene kadar adım 2 ve 3 tekrar edilir.
5. Yol listesi sonuç olarak döndürülür.

#### Yol Listesi Hesaplama Örneği
Bir restoranımız olduğunu ve bu restoranın 3 adet teslimat noktası olduğunu düşünelim.
![restorant-teslimat-hesaplama](https://github.com/umutBayraktar/courier-path/blob/master/navigasyon/img/Screenshot%20from%202022-01-02%2016-37-45.png)

1. adımda tüm teslimat noktalarının restoranta olan uzaklıkları hesaplanır.
Yukarıdan aşağı olacak şekilde

   * Teslimat Listesi = [EV_1, EV_2, EV_3]
   * Yol Listesi = []

- EV_1 için uzaklık 1 km
- EV_2 için uzaklık 15 km
- EV_3 için uzaklık 3 km bulunur.
en kısa uzaklık EV_1 olarak bulunduğu için EV_1 yol listesine eklenir.
1. Adımın sonunda 

    * Teslimat Listesi = [EV_1, EV_2, EV_3]
    * Yol Listesi = [EV_1]

2. Adımda, önceki adımda bulunan teslimat adresi (EV_1) teslimat listesinden çıkarılır.

2. Adımın sonunda 

    * Teslimat Listesi = [EV_2, EV_3]
    * Yol Listesi = [EV_1]

3. adımda yol listesinin son elemanı (EV_1) ile teslimat listesinin elemanları arasındaki uzaklıklar hesaplanır.

- EV_1 ile EV_2 arası uzaklık 5 km
- EV_1 ile EV_3 arası uzaklık 10 km bulunur.

ve en kısa uzaklığa sahip teslimat noktası (EV_2) yol listesine eklenir.

3. Adımın sonunda 

    * Teslimat Listesi = [EV_2, EV_3]
    * Yol Listesi = [EV_1, EV_2]

Teslimat listesindeki tüm noktalar bitene kadar adım 2 ve 3 tekrar edilir.

 2. Adım yeniden uygulanması sonrası

    * Teslimat Listesi = [EV_3]
    * Yol Listesi = [EV_1, EV_2]

 3. Adım yeniden uygulanması sonrası

- EV_2 ile EV_3 arası uzaklık 5 km

    * Teslimat Listesi = [EV_3]
    * Yol Listesi = [EV_1, EV_2, EV_3]

 2. Adım yeniden uygulanması sonrası

    * Teslimat Listesi = []
    * Yol Listesi = [EV_1, EV_2, EV_3]

### Haversine Uzaklık Hesaplama
Projede enlem be boylam bilgileri bilinen iki nokta aradındaki uzaklığı hesaplamak için. Eksen eğikliğini de hesaba katarak daha doğru bir hesaplama yapılmasını sağlayan Haversive Uzaklık Hesaplama methodu kullanılmakdatır. 

![](https://miro.medium.com/max/1400/1*RmJybWbSHzu4Nvc2elw9Ug.png)

Detaylı Bilgi için [Tıklayınız](https://medium.com/@sddkal/koordinatlar-aras%C4%B1-uzakl%C4%B1k-hesab%C4%B1-i%C3%A7in-haversine-fonksiyonu-982d90c550bf)

### Öklidian Uzaklık Hesaplama
Matemetikte pisagor bağlantısı kullanılarak bulunan iki nokta arasındaki mesafe ölçüm birimidir. Buna göre iki boyutlu düzlemde iki nokta arasındaki mesafe basitçe iki noktanın x ve y koordinatlarının ayrı ayrı farklarının hipotenüs'üne eşittir.

![oklıd-uzaklığı](http://ahmetcevahircinar.com.tr/wp-content/uploads/2017/04/oklid-genel.jpg)





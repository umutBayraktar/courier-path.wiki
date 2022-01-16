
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
### Trafik Parametresinin eklenmesi
Uygulama içerisine Google Map API tarafından sunulan bölgedeki trafik verisinin de rota hesaplanırken parametre olarak eklenmesi planlanmıştı. Uzaklık * trafik katsayısı olarak rota hesaplaması yapılacaktı fakat Google Map tarafından sağlanan API'ın ücretli olması nedeniyle bu özellik şu anda eklenmedi.


## API Listesi

### **1. /add/courier/**

    Kurye eklemek için kullanılan endpoint

**Method**: POST

**Parametreler**:

- full_name: Kurye Adı
**Body**:

    {"full_name":"Kurye full name"}
**Response**:

    {"full_name":"Kurye full name"}

### **2. /add/sender/**

    Gönderici eklemek için kullanılan endpoint

**Method**: POST

**Parametreler**:

- name: Gönderici adı
- latitude: Gönderici enlem bilgisi (float)
- longitude: Gönderici boylam bilgisi (float) 

**Body**:

    {
      "name": "",    
      "latitude": 0,
      "longitude": 0
    }

**Response**:

    {
      "name": "string",
      "latitude": 0,
      "longitude": 0
    }

### **3. /add/order/{sender_id}**

    Göndericiye sipariş ekler

**Method**: POST

**Parametreler**:

- sender_id: Gönderici ID,url parametresi (int)
- receiver: Alıcı adı
- latitude: Teslimat noktası enlem bilgisi (float)
- longitude: Teslimat noktası boylam bilgisi (float) 
- courier: Gönderecek kurye bilgisi, herhangi bir kurye ataması yapılmak istenmiyorsa 0 gönderilir.

**Body**:

    {
      "receiver": "string",
      "latitude": 0,
      "longitude": 0,
      "courier": 0
    }

**Response**:

    {
      "receiver": "Teslımat noktası 1",
      "latitude": 41.01631442368197,
      "longitude": 29.12971815344735,
      "courier": 0,
      "id": 2
    }
- id: Teslimat noktası idsi

### **4. /get/sender/**

    Kuryeye en yakın göndericiyi döndürür.
**Method**: POST

**Parametreler**:

- latitude: Kurye enlem bilgisi (float)
- longitude: Kurye boylam bilgisi (float) 

**Body**:

    {
      "latitude": 41.016144425298826,
      "longitude": 29.130941240760812
    }
**Response**:

    {
      "sender": 1,
      "distance": 0.2969817470915379
    }

- sender: Gönderici id si
- distance: Gönderici uzaklığı

### **5. /get/path/{sender_id}**

    Teslimat rotası bilgisini döndürür.

**Method**: POST

**Parametreler**:

- sender_id: Gönderici ID,url parametresi (int)
- courier_id: Kurye ID,query parametresi (int)  

**Body**:

    {}

**Response**:

    {
      "empty_orders": [],
      "path_list": [
        {
          "receiver": "Alıcı adı",
          "latitude": 41.0189776744114,
          "longitude": 29.1256090093912,
          "courier": 0,
          "id": 7,
          "distance": 0.6356283805402436
        } ]
}
- empty_orders: Göndericinin Kurye atanmamıs siparişlerinin listesi.
- path_list: Oluşturulan teslimat noktaları rotası
    - receiver: Teslimat noktası adı
    - latitude: Teslimat noktası enlem bilgisi
    - longitude: Teslimat noktası boylam bilgisi
    - courier: Teslimat noktası kurye bilgisi
    - id: Teslimat noktası idsi
    - distance: Teslimat noktasının önceki teslimat noktasına olan uzaklığı


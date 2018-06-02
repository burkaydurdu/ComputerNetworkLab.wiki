Yetenekleri sürekli artan küçük sensör düğümleri çevrelerinde meydana gelen değişiklikleri algılayabilir (sensing), elde ettikleri veriyi işleyebilir (processing) ve haberleşebilirler (communicating). Birbirleriyle işbirliği içerisinde çalışan sensör düğümleri kablosuz sensör ağlarını meydana getirirler.

ZigBee, IEEE 802.15.4 standardı ile tanımlanan ve kişisel alan ağında haberleşmeyi sağlayan bir standarttır. Bundan dolayı ZigBee ve 802.15.4 kavramları karıştırılabilir. Fiziksel katman ve MAC katmanı 802.15.4 tarafından tanımlanırken ağ ve uygulama katmanı ZigBee tarafından tanımlanmaktadır.

``ZigBee`` cihazları internete açılamaz ve sunucu veya web tabanlı cihazlarla haberleşemezler. Bu problemi ortadan kaldırmak ve ZigBee cihazlarını IP adresiyle uyumlu hale getirmek için IETF (Internet Engineering Task Force) **6LowPAN** standardını geliştirmiştir. Bu çözüm ile paket başlıkları sıkıştırılmış ve boyutları küçültülmüştür. Ayrıca **6LowPAN** ile gerektiğinde paketler parçalanabilir ve hedefte birleştirilebilir. **RPL** ise ağ katmanında çalışan ve WSN düğümleri için geliştirilmiş bir yönlendirme protokolüdür.

**UDP** protokolü WSN için daha uygundur.

**IEEE 802.15.4 OSI** mimarisinde birinci ve ikinci katmanlar olan ﬁziksel ve veri bağı katmanlarını gerçeklerken; 6LoWPAN adaptasyon katmanı da bu iki katman ile Ağ katmanı arasında bir ara yüz görevi üstlenmenktedir.

``RPL`` Düşük Güç ve Kayıplı Ağları için IPv6 Yönlendirme Protokolü
IoT sistemleri için geliştirmiştir.
RPL protokolünün temel işlevi kablosuz sensörler ile internet bulutu arasındaki veri traﬁğinin yönlendirilmesini sağlamaktır.
Bunu yaparken de kablosuz sensörlerin düşük güç tüketimi, kayıplı olması gibi özelliklerini de göz önünde bulundurmaktadır.

**CoAP**, WSN düğümleri için geliştirilmiş bir web transfer protokolüdür.

# Contiki İşletim Sistemi

2002 yılında Adam Dunkels yönetiminde **C** programlama diliyle geliştirilmiş açık kaynaklı bir işletim sistemidir. Contiki işletim sistemi, kısıtlı hafızaya ve düşük güce sahip olan **IoT(internet of things)** cihazları ve **WSN** düğümleri için geliştirilmiştir. Normal bir Contiki konfigürasyonu 2 kilobyte RAM ve 40 kilobyte ROM belleğe sahip bir mikrokontrolcü içindir. Contiki IPv4 ve IPv6 üzerinden haberleşmeyi sağlayabilmektedir. Bu işletim sisteminin WSN düğümleri üzerinde koşulmasıyla birlikte birçok farklı uygulama geliştirmek mümkündür.

### Contiki Dizin Yapısı

* ``contiki/core:`` Sistemin kaynak kodlarını içerir. Sistemin farklı kısımları için alt dizinler bulunur.
* ``contiki/examples:`` Örnek uygulamaların kaynak dosyalarını içerir. Her bir örneğe ait dosyalar farklı dizinlerde bulunmaktadır.
* ``contiki/apps:``Kullanmaya hazır Contiki uygulamalarını içerir.
* ``contiki/platform:``Her bir mote (sensor düğümü) için spesifik sürücüleri içerir.
* ``contiki/cpu:``Spesifik MCU (microcontroller unit) dosyalarını içerir. Örneğin cpu/msp430/ dizini Z1 mote için gereken MCU sürücülerini içerir.
* ``contiki/tools:`` Contiki için yazdığınız bir uygulamanın simülasyonunu yapmak yada debug etmek için gereken araçları barındırır. Örneğin **COOJA** simülatörü bu dizin içerisindedir.


*Contiki işletim sistemi için yazılan kodlar iki şekilde çalışır. Bunlar;*

- **Cooperative Kod:** Bu kodlar sırayla birbiri ardınca çalışan kodlardır.
- **Preemptive Kod:** Bu kodlar önceliğe sahip kodlardır. Herhangi bir anda cooperative kodun çalışmasını durdurabilir. Preemptive kodların koşulması tamamlandıktan sonra cooperative kod kaldığı yerden çalışmasına devam eder.

*Bir contiki prosesi iki kısımdan oluşur. Bunlar;*

**Proses Kontrol Bloğu:** Ram de tutulur. Proses ile ilgili genel bilgileri içerir. Bunlar; prosesin ismi, prosesin durumu ve proses thread’ini gösteren işaretçi. Proses kontrol bloğu aşağıda gösterildiği gibidir.

**Proses Thread:** Prosesin asıl kodlarını içeren kısımdır. Bir proses thread aslında hafızanın boşa harcanmadığı bir protothread’dir.

## Tmote Sky

Tmote Sky, sensör ağlarda kullanılmak için geliştirilmiş çok düşük güç ile çalışan kablosuz bir modüldür. Bu modül Contiki OS ile hızlı bir şekilde programlanabilir ve yazılan uygulamaların çıktıları izlenebilir. Bu modül IEEE 802.15.4 standardını kullanarak diğer modüllerle işbirliği içinde çalışabilir. Üzerinde nem, sıcaklık ve ışık sensörleri bulunur.

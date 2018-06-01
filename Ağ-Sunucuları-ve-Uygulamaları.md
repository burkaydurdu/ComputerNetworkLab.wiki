Ağ sunucusu, bir ağ veya internet üzerinden gönderilen istekleri değerlendirip gerekli verileri istemcilere gönderen bilgisayar veya cihaza verilen isimdir.

# DHCP (Dynamic Host Configuration Protocol)

Dinamik istemci ayarlama protokolü, basit olarak sistemdeki bilgisayarlara IP adresi ve buna bağlı olarak çeşitli parametreleri otomatik olarak atamak için kullanılan servistir. Ağa bağlı olan ve bağlanacak olan her bilgisayar için manuel olarak atanması gereken parametreleri otomatik olarak atayarak sistem yöneticisinin işini kolaylaştırır.

##### ``Ağ Alt Maskesi (IP maskesi): ``
İki cihaz veya bilgisayarın aynı ağda olup olmadıklarını kullandıkları ağ alt maskeleri belirler. Ağ alt maskesi **IP** adresinin ilk *24* bitine karşı gelen kısımdır. Ağa bağlı her ethernet kartı için bir ağ alt maskesi bulunmalıdır.

##### ``Gateway IP Adresi``

Eğer bilgisayarların bağlı bulunduğu ağın internet bağlantısı var ise ağda bulunup internete bağlanacak olan bilgisayarların bir gateway(geçit) IP adresine sahip olması gerekir.


##### ``DNS IP Adresi``

Bir ağ için en az bir, tercihen iki adet DNS IP adresinin önceden belirlenmiş olması gerekir. DNS IP adresi , ağdaki bir bilgisayar için name resolving işlemi yapacak olan sunucunun IP adresidir.

### DHCP server işlemleri

``DHCP discover =`` Bir bilgisayar ağa ilk defa bağlandığında veya ağa bağlı bir bilgisayar ilk defa açıldığında, tüm ağa **DHCPDISCOVER** mesajını broadcast eder. Bu mesaj bilgisayarın, ağa bağlı bulunan herhangi bir DHCP sunucusunun olup olmadığını anlama şeklidir. **DHCPDISCOVER** mesajının içeriği;
 * Hedef IP Adresi : Bilinmemektedir. 255.255.255.255 IP adresi ile broadcast edilir.
 * Hedef MAC adresi : Bilinmemektedir. FF.FF.FF.FF.FF.FF adresi ile broadcast edilir.
 * Kaynak IP adresi : Mesajı gönderen bilgisayarın(istemci) IP adresi daha atanmadığı için 0.0.0.0 değerine sahiptir.
 * Kaynak MAC adresi : Mesajı gönderen bilgisayarın MAC adresidir. Ethernet kartının adresi olduğundan bellidir. Örnğin : 01:23:45:67:89:AB


``DHCP offer =`` DHCP sunucusu, istemci tarafından ağa broadcast edilen *discover* mesajını alır. Kendi IP veritabanını sorgulayarak istemciye verilecek olan IP adresini belirleyerek **DHCPOFFER** mesajı ile istemciye bildirir. Ağa bağlı bulunan birden fazla DHCP server bulunabilir. İstemci bu durumda gönderdiği discover mesajına en hızlı cevap veren DHCP sunucusunun IP bilgilerini benimseyecektir. DHCPOFFER mesajının içeriği;
 * Hedef IP Adresi : Onaylanmadığı için halen 0.0.0.0 adresidir.
 * Hedef MAC Adresi : İstemci bilgisayarın MAC adresidir. 01:23:45:67:89:AB
 * Kaynak IP adresi : DHCP sunucunun IP adresi. 10.0.0.1
 * Kaynak MAC adresi : DHCP sunucunun MAC adresi. 0F:44:56:76:90:FC

 ``DHCP request =`` İstemci kendisine tahsis edilen IP adresinin kiralandığına dair DHCP sunucuya bir boradcast mesajı yollar. Eğer istemci birden fazla DHCPOFFER mesajı aldıysa ikinci bir broadcast mesajı ile diğer DHCP sunucularına artık bir IP adresi olduğunu bildirir.

 ``DHCP acknowledgement =``  DHCP request mesajını alan DHCP sunucusu artık istemci ile ilgili gerekli kayıtları yaparak gerekli olan ağ alt maskesi,DNS adres veya adresleri gibi diğer parametreleri istemciye gönderir.


 ### DHCP Relay

 Farklı LAN ya da WAN’lar için DHCP sunucusunun IP atama işleminin gerçekleştirebilmesi için ağları birbirine bağlayan router’ların ayarlanması işlemidir. Bir yerel ağda bulunan DHCP sunucusun başka bir yerel ağdaki bilgisayara IP atayabilmesini sağlar.

# DNS (​Do​main​Na​me​Sy​stem)​

Alan adı sistemi, host isimleri ile IP adresleri arasında çift taraflı dönüşüm sağlayan dağıtık bir veritabanıdır. Bu sistem dünyanın en geniş ve en aktif dağıtılmış veritabanını oluşturarak internetin devamlılığını sağlar. Aynı zamanda da, internetteki alan adlarının tutulduğu ve e­posta alma­ gönderme sağlayıcılarına ait bilgilerin de saklandığı yerdir.

##### Adımlar :

1. İstemci öncelikle kendi belleğinde kayıtlı adresleri tarar.
2. İstemci tarafından cache’lenmiş kayıtlara bakar.
3. İstemci kendisinde aradığı cevabı, sorguyu belleğinde kayıtlı DNS sunucularına gönderir.
4. DNS sunucuları gelen sorgunun yetkili olduğu kısımda olup olmadığına bakar
5. Değilse cevabın önbelleğinde olup olmadığını kontrol eder.
6. Eğer DNS sunucusu sorguya cevap bulamazsa, belleğinde kayıtlı Root(Kök) sunucularına sorguyu yönlendirir.
7. Kök sunucuları sorguyu ilgili TLD(Top Level Domain) sunucularına yönlendirir.
8. TLD sunucuları sorguyu ilgili sunuculara yönlendirerek istemciye cevabın iletilmesi sağlanır.

### DNS Sorguları

``Rekürsif Sorgulama (Recursive Query) :``  İstemci tarafından DNS sunucusuna yapılan sorgu rekürsif olarak adlandırılır.

``İteratif Sorgulama (Iterative Query) :`` DNS sunucuların kendi aralarında yaptıkları sorgulara denir


### DNS Çözümlemesi


![image](https://github.com/burkaydurdu/ComputerNetworkLab/blob/master/image/AG_SUN_1.png)

Görüldüğü üzere domainler farklılaşabilirler. Sağdan başlayıp sola doğru özelleşir ve kapsadığı IP alanları azalmaya başlar bu şekilde alt alanlara doğru **127** basamak dallanır. Her bir alan **63** karakterden oluşur.

![image](https://github.com/burkaydurdu/ComputerNetworkLab/blob/master/image/AG_SUN_2.png)

Her bir ağın tanımlı olduğu bir *DNS* sunucusu vardır. Ördeğin **KTU** ağındayız. Bu ağda ``ktu.edu.tr`` gibi uzantılı sayfaları istersek DNS  sunucusu bunları kendi veritabanından çıkartıp isteği çözümleyecektir. Fakat bu ağdan yurt dışında tanımlı bir ağın dosyası istendiğinde DNS sunucusu kendi veritabanından bunu bulamıcak ve bir üst olarak *root* **(kök)** sunucularına sorguyu yöneltir. Kök sunucuları sorguyu ilgili TLD(Top Level Domain) sunucularına yönlendirir. Bu şekilde o ağı tanımlayan DNS serverdan domain name çözümlenerek *IP* adresi alınır ve erişim sağlanır.

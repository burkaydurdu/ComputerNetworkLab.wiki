Günümüzde bir çok yönlendirme protokolü mevcuttur. Bu protokolleri gerçekleştirildikleri katmanlar ve davranışları bakımından farklı kategorilere ayırabiliriz. Katmansal açıdan yaklaşıldığında iki adet yönlendirme protokolü karşımıza çıkmaktadır. Bu protokollerden ilki
veri iletim katmanında gerçekleşrilen çoklu protokol etiket anahtarlama (Multi Protocol Label Switching (MPLS)) olarak adlandırılan protokoldür. Üçüncü (Ağ) katmanda gerçeklenen yönlendirme protokollerinin tamamına IP tabanlı yönlendirme protokolleri diyoruz. IP tabanlı
yönlendirme protokolleri paketlere ait kaynak ve hedef adreslerini kullanarak yönlendirme yaparken MPLS protokolü veri paketlerine gömülen etiketler sayesinde yönlendirme işlevini gerçekleştirir.

MPLS anahtarlama verinin hedef adresine yada başka bir parametreye göre veriye eklenen etiket yardımıyla verinin internet üzerinden taşınmasını sağlar. Bu sayede herhangi bir veri içeriğine bakılmaksızın bir noktadan başka bir noktaya taşınabilir. Burada önemli olan verinin doğru şekilde etiketlenmesidir

### (Label Distribution Protocol (LDP)
Etiket dağıtım protokolü. Günümüzde kullanılan en popüler
etiket dağıtım protokolü Targetted LDP (TLDP) protokolüdür

MPLS sayesinde herhangi bir veri paketi IP adreslemeye muhtaç olmadan Internet alt yapısından taşınabilir. Bu sayede IP protokolüyle uyumlu olmayan verilerin dahi Internet üzerinden taşınması mümkün olur.

Herhangi bir verinin MPLS üzerinden taşınmasını sağlayan özeliğe (Any Transport over MPLS) AToM adı verilir. Bu sayede servis sağlayıcı müşterisine özel ağ çözümünü herhangi bir protokol uygulaması için gerçekleştirebilir.

### BGP (Border Gateway Routing Protocol)

Internet üzerindeki yönlendirme verilerini her yönlendirici için dağıtan protokoldür. Eğer bir servis sağlayıcı MPLS yönlendirmeyi kendi ağında kullanırsa (ISP Core network), BGP gibi oldukça büyük bir hafıza gereksinimi olan protokolü ağındaki her yönlendiricide kullanmak zorunda kalmayacaktır

![image](https://github.com/burkaydurdu/ComputerNetworkLab/blob/master/image/MPLS_1.png)

> Görüldüğü üzere BGP server sadece köşe routerlara bilgi servisi vermektedir.

### MPLS ile VPN oluşturma

![image](https://github.com/burkaydurdu/ComputerNetworkLab/blob/master/image/MPLS_2.png)

> Yukarıda görülen yapıya göre anlatıcak olursak. VPN bağlantısı yapıcak her client'ın **customer edge router** mevcuttur. Internet sağlayıcı firmanın tanımladığı *MPLS* ağının **provider edge router**  client ların *customer edge router* larını kayıt ederler. Şirketin VPN ağına başka bir ofisini kayıt ettirmek isterse sadece *provider* router bu *customer router tanıtmak olucaktır.* Bu şekilde güvenli bir ağ modeli oluşturulur.

### MPLS Etiketleri

![image](https://github.com/burkaydurdu/ComputerNetworkLab/blob/master/image/MPLS_3.png)

MPLS etiketleri Şekil 4’te verilen veri yapısını içerir. İlk 20-bit tekil etiket değeridir. Bu alan **1048575** adet etiketin tanımlanmasına imkan tanır ancak ilk 16 etiket (0-15 ) özel anlam içerdikleri için kullanılmazlar. **EXP** alanı servis kalitesi için kullanılır. Bu 3 bit başlangıçta deneysel olarak kullanıldıkları için hala EXP *(experimental-deneysel)* olarak isimlendirilmektedir. **BoS(Bottom of Stack)** biti eğer 1 ise etiket alanının bittiğini belirtir. Bir paket doğal olarak birden fazla MPLS ağdan geçebileceği için birden fazla etikete sahip olabilir. **BoS** *0* olduğu durumda şu andaki etiketi yeni bir etiket takip etmektedir. 24 ve 21 arasındaki 8 bit ise yaşama süresi **( Time To Live-TTL)** değerini taşır ve paketin

### MPLS Etiket Yığını

MPLS yönlendiriciler birden fazla etiketi aynı pakete koymak durumundan kalabilirler. Bu etiketleri bir yığın halinde veri paketine eklenerek yapılır. Veri paketinin ilk kısmındaki etikete tepe etiket denir ve son etiketin BoS biti bir olarak işaretlenir. Aşağıdaki şekil örnek bir MPLS yığınını göstermektedir.

![image](https://github.com/burkaydurdu/ComputerNetworkLab/blob/master/image/MPLS_4.png)


Etiket yığını katman 3 paketinin önünde bulunur. Bu durumda MPLS etiketleri **katman 2** başlığından sonra ve **katman 3** başlığından önce olacak şekilde konumlandırılır.

![image](https://github.com/burkaydurdu/ComputerNetworkLab/blob/master/image/MPLS_5.png)

### Etiket Anahtarlamalı Yönlendirici(​Label Switch Router)

Etiket Anahtarlamalı Yönlendirici (Label Switch Router - LSR) MPLS desteği olan bir yönlendirici tipidir. Bu yönlendirici MPLS  etiketlerini anlayabilir ve etiketlenmiş paketleri ağda taşıyabilir. MPLS ağında üç tip LSR yönlendiriciler vardır:

- Ingress LSR - Bu yönlendiriciler etiketlenmemiş ve MPLS ağının dışından gelen veri paketini alır, pakete bir etiket yığını koyar ve yönlendirmek için MPLS ağına gönderir.

- Egress LSR - Bu yönlendiriciler etiketlenmiş paketleri alırlar, etiketleri veri paketinden çıkartırlar ve yönlendirme işlemini MPLS ağının dışına doğru yaparlar. Ingress and Egress LSR yönlendiricilere kenar (Edge) yönlendirici adı verilir.

- Ara LSR yönlendiriciler - etiketlenmiş paketi alan ara LSR yönlendirici paketi gerekli operasyonları yaptıktan sonra doğru hedefe yönlendirir. Bir LSR paket üzerindeki etiket yığını üzerinde üç farklı operasyon yapabilir: **pop, push, swap**.

> LSR etiketlenmemiş bir paket aldığında bir etiket yığını oluşturur ve bu yığını pakete yerleştirir. Halen etiketlenmiş bir paket üzerinde etiket çıkarma işlemi ‘pop’ operasyonuyla yapılır. Eğer paket etiket içeriyorsa LSR ‘push’ işlemiyle etiket yığınına yeni etiket ekler. LSR ayrıca paketteki etiketi değiştirebilir, bu durumda etiket yığınının en üst noktasındaki etiket güncellenir ve paket hedefine yönlendirilir. Pakete ilk etiketi yerleştiren LSR’a benimsetici (imposing) LSR denir. Ingress LSR benimsetici LSRdır zira pakete ilk etiketi koymakla yükümlüdür. Paketten bütün etiketleri çıkartan LSR’a ise unutturucu (disposing) LSR adır verilir. Egress LSR bu tip bir LSRdır.

### Etiket Anahtarlamalı Yol(​Label Switched Path-LSP)

LSP MPLS ağı içerisinde LSRlar tarafından anahtarlanan bir paketin çizdiği rotaya verilen isimdir. LSPye ait ilk LSR ingress LSRdır ve LSPye ait son LSR ise egress LSRdır. LSP üzerindeki ilk ve son LSRlar dışındaki LSRlar ise ara LSRlardır.

![image](https://github.com/burkaydurdu/ComputerNetworkLab/blob/master/image/MPLS_6.png)

### Aktarma Eşitlik Sınıfı(​Forwarding Equivalence Class-FEC)

FEC aynı yoldan aktarılan ve aktarma açısından eşit şekilde işlenen paket gruplarıdır. MPLS ağındaki bütün ağ elemanların varsayılan *FEC* değeri **31**’dir. Ancak aynı etikete sahip paketin aynı FEC değerine sahip olduğunu söylemek mümkün olmaz. Zira, etiketteki EXP değeri farklılaşabilir. Bu durumda paketi yönlendiren LSRın paketi yönlendirme yaklaşımı farklılaşabilir ve paket farklı bir FEC değerine sahip olabilir. Hangi paketin hangi FEC değerine sahip olacağına karar veren LSR ingress LSRdır.
Aşağıda bu durum bir örnekle açıklanmıştır.

- Katman 3 hedef IPsi daha önce belirlenmiş bir ön eke (prefix’e örneğin ``192.169``) sahip paketler farklı FEC değerine sahip olabilir.
- Belli bir gruba ait multicast paketleri (örneğin, ``IPTV``)
- IP tarafından önceliklendirilmiş paketler (``IP DiffServ Code Point``).
- Katman 3 IP adresleri BGP ön eklerine sahip paketler ve sonraki hedefi ``BGP`` olan paketler.

### Etiket Dağıtımı(​Label Distribution-LDP)

Ingress LSRda pakete konulan ilk etiket bir LSPye aittir. Dolayısıyla paket MPLS ağının içerisinden geçerken bu ön tanımlı yolu kullanır. Yol boyunca değişen tek şey paketin içerisindeki etiketin LSRlar tarafından değiştirilmesidir. Ara LSRlar gelen paketin tepe (top) etiketini değiştirip iletirler. Paketin egress LSRı ise etiketi paketten çıkarır ve paketi yönlendirir. MPLS üzerinden IPv4 paketlerinin transfer edilmesi örneğini ele alalım. Bu durumda MPLS ağındaki LSRlar IPv4 tabanlı bir Internal Gateway Protocol (IGP) koşarlar. MPLS ağındaki en uygun rotayı bulmak için Open Shortest Path First (**OSPF**), Enhanced Interior Gateway Routing Protcol (EIGRP), v.b. Protokoller kullanılır. Ingres LSR IPv4 paketinin hedef adresine bakar ve bir etiketle etiketledikten sonra paketi iletir. Ara LSRlar etiketlenmiş paketi alır ve etiketini yenisiyle değiştirip bir sonraki LSRa yönlendirir. Egress LSR etiketi paketten çıkarır ve bu şekilde sonraki tanımlı yönlendiriciye paketi iletir. Bu sistemin çalışması için komşu LSRların her IGP öneki (IP prefix) için hangi etiketi kullanacaklarına karar vermeleri gerekir. Dolayısıyla her LSR gelen etiketi hangi etiketle değiştirmesi gerektiğine karar vermelidir. Bunu sağlamak için kullanılacak etiketlerin ağdaki yönlendiricilere bir şekilde öğretilmesi gerekir. Ve bütün etiketler komşu düğümlere özeldirler ve yereldirler. Dolayısıyla etiketlerin IP adreslerinde olduğu gibi global anlamı yoktur. Komşu LSRların hangi önek (prefix) için hangi etiketleri kullanacaklarına karar vermeleri için bir şekilde iletişime geçmiş olmaları beklenir. Bundan dolayı etiket dağıtım protokolü (LDP) gerekir.

Etiketleri bir MPLS ağda iki şekilde dağıtabilirsiniz:
- Zaten var olan IP yönlendirme protokolü paketlerine ekleyerek
- Yada etiketleri dağıtan ayrı bir protokol tanımlayarak.

İkinci yöntem ise ek bir etiket dağıtım protokolünün gerçeklenmesidir. Bu yöntem yönlendirme protokolünden bağımsız olma avantajına sahiptir. Bu durumda IP yönlendirme protokolünün etiket taşıyıp taşımayacağına bakılmaksızın etiketler etkin olarak dağıtılabilir. Bu yaklaşımı dezavantajı ise yeni bir protokol geliştirme ihtiyacıdır. Bütün yönlendirme donanımı üreticilerin ortak yaklaşımı ise IGP prefixlerine ait etiketleri dağıtan yeni bir etiket dağıtımı protokolü geliştirmek olmuştur. En çok bilinen ve kullanılan etiket dağıtım protokolü LDP’dir. Ancak LDP tek MPLS etiket dağıtım protokolü değildir. Aşağıda diğer iki kullanılan protokol ismi verilmiştir.

- Tag Distribution Protocol (TDP)
- Resource Reservation Protocol (RSVP)

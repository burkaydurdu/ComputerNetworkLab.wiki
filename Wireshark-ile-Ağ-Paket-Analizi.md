**Wireshark** Temelinde bir ağ paket ve protokol analiz
(sniffer) yazılımdır ve bir bilgisayar ağı üzerinde akan trafiğin yakalanması ve etkileşimli olarak içeriğinin irdelenmesi/gözlenmesine olanak sağlamaktadır.

**Adres Çözümleme Protokolü (ARP)** Yerel ağ içerisindeki cihazların haberleşebilmeleri cihazların fiziksel adresleri ile yapılır. Bu amaçla basit olarak ağ üzerindeki cihazlar birbirlerine paket göndermek için fiziksel adreslerini edinmeleri gerekir ve bu edinim işlemi IP’si bilinen bir cihazın fiziksel adresinin öğrenilmesini sağlayan ARP protokolü ile gerçekleştirilir.

![image](https://github.com/burkaydurdu/ComputerNetworkLab/blob/master/image/WIR_4.png)

Wireshark programını açtıkdan sonra yakalamak istediğiniz paketleri hangi ortamdan gerçekleştireceğini seçiyoruz. Daha sonra *CTR+E* kısa yolu ile yakalamaya başlıyoruz. Gelen paketleri filtrelemek istersek, Filtre kutusuna hangi tip paketi gözlemlemek istiyorsak onu yazıyoruz. Daha sonra paketler geliyor.

![image](https://github.com/burkaydurdu/ComputerNetworkLab/blob/master/image/WIR_3.png)

İlk olarak komut satırından **ping** çekiyoruz. *Ping* komutu bize **ICMP** mesajı yollamamıza yarayan bir komuttur. Belirtilen adrese bu mesajı yollar. Bu komutu çalıştırdığımızda giden ve gelen veriler olucaktır. Tabi bizim isteğimiz internete ulaşması için routerlar arasında geçiş yapması gerekecektir. Bu geçiş esnasında local routerlar yönlendireceği makinanın **MAC** adresini öğrene bilmek için *ARP* mesajı yollayacaktır.

![image](https://github.com/burkaydurdu/ComputerNetworkLab/blob/master/image/WIR_1.png)

Resimde görülen *ARP* mesajı bir istek mesajıdır. ``OPCODE`` seçeneği **1** olarak kodlanmış.

![image](https://github.com/burkaydurdu/ComputerNetworkLab/blob/master/image/WIR_2.png)

Bu *ARP* mesajı ise bir cevaptır. ``OPCODE`` seçeneği **2** dir.

![image](https://github.com/burkaydurdu/ComputerNetworkLab/blob/master/image/WIR_5.png)

ARP paketleri *IP* adresi bilinen bir makinanın *MAC* adresini öğrenmek için bir talep mesajı gönderir. Bunu alan makine istekte bulunan makinenin *IP* ve *MAC* adresini görür dilerse kayıt eder belleğine. İsteği cevaplayan makine kendi *MAC* adresini gönderir ve alıcı bunu aldığında kullanır. Dilerse bu bilgiyi belleğine kaydeder. İstek paketleri *BROADCAST* cevap paketleri ise *UNICAST* dir.

> komut satırından kaydedilen makineleri görmek için

```
$ arp -a
$ gateway (192.168.43.1) at 00:09:df:98:ee:e3 [ether] on wlp2s0
```

> komut satırından kaydedilen makineleri silmek için

```
$ sudo arp -d 192.168.43.1
```

*ARP*'nin üst katmanındaki protokoller *IP* kullanırken alt  katmanındaki protokoller *MAC* kullanır.


   - KATMAN 3
    - ARP
   - KATMAN 2

**HTTP (Hypertext Transfer Protocol)** Dünya Çağında Ağ (World Wide Web, WWW) üzerinde web sayfaları ile bilgi (metin, görüntü, ses, video vb. çoklu ortam dosyaları) alış verişi yapmaya olanak sağlayan basit ama güçlü bir standart kurallar kümesidir. Basitçe bir istemci (örn. web tarayıcısı) ve sunucu (örn. web sunucusu) arasında taşınacak bilginin nasıl kodlanacağı ve aktarılacağına dair kuralları düzenler. TCP/IP’de uygulama katmanında yer alan bir protokoldür.

![image](https://github.com/burkaydurdu/ComputerNetworkLab/blob/master/image/WIR_6.png)

# SIP (S​ession I​nitiation P​rotocol)

Oturum Başlatma Protokolü. **IP (Internet Protocol)** üzerinde çalışan multimedya (ses, görüntü) oturumlarını oluşturmak, değiştirmek ve sonlandırmak için tasarlanmıştır.
Bir multimedya uygulaması olan internet üzerinde
ses iletimi ile telefon aramaları yapan **VOIP** dünyasında SIP’in çok hızlı bir şekilde kullanımı artmıştır. HTTP, SMTP gibi TCP/IP’nin uygulama katmanında çalışan bu protokol, metin tabanlıdır, açık ve esnektir.

SIP, oturum başlatma protokolü, SDP (Session Description Protocol - Oturum Tanımlama Protokolü) ve IP ağı üzerinden gerçek zamanlı ses ve video iletimi sağlayan RTP (Real Time Transport Protocol - Gerçek Zamanlı İletim Protokolü) ile yakından ilgilidir.

Basit olarak SIP bir uygulama katmanı protokolüdür. İnternet üzerinden metin tabanlı bir takım sinyaller göndererek oturum açma, değiştirme ve sonlandırma işlemlerini gerçekleştirir.

SIP iki taraflı görüşme veya çoklu görüşme yapmak için kullanılabilir. Uygulama katmanında çalıştığı için altta yatan teknolojinin bir önemi yoktur, her şekilde çalışabilir.

## Proxy Server (Vekil Sunucu)
Proxy, ya da Türkçe adıyla vekil sunucu, internete erişim sırasında kullanılan bir ara sunucudur. Bu durumda, örneğin bir ağ sayfasına erişim sırasında doğrudan bağlantı yerine:

- Tarayıcı vekil sunucuya bağlanır ve hangi sayfayı istediğini söyler
- Vekil sunucu gerekiyorsa o sayfaya bağlanır ve içeriği alır
- Vekil sunucu tarayıcıya içeriği gönderir.

Vekil sunucu,internete erişim sırasında ara makine olarak kullanılan makinedır. İnternete erişim sırasında vekil görevi görürler. İnternete erişim sırasında direkt bağlantı yerine bu tür bağlantılar üzerinden bağlanılır ve ana bağlantıyı isteyen makine geçici olarak kimliğini gizleyebilir. Çünkü internete bu makinalar üzerinden bağlanıldığından karşı tarafın, bağlanan makineyi değil üzerindeki vekil sunucuyu görecektir. Bu tür makineler son zamanlarda özellikle hackerlar tarafından kimlik gizlemek için pek tercih edilmiyor. Daha çok ülke kısıtlaması olan sitelere giremeyen kullanıcıların bu yöntemi kullanrak internete girebilmesi gibi.

Bu teknoloji fazladan hız, kontrol, güvenlik, gizlilik ve asgari erişim gibi birçok farklı avantaj da sağlar. Proxy hizmetini genelde internet servis sağlayıcılar, şirketler ve büyük ağlar (kampüs ağları gibi) tarafından kullanılır.

## Registrar Server (Kayıt Sunucusu)

SIP ağını kullanmak isteyen istemciler kendilerini bu ağa kayıt ettirirler. Bunu sağlayan sunuculara kayıt sunucuları denir.

<p style="text-align:center">![image](https://github.com/burkaydurdu/ComputerNetworkLab/blob/master/SIP_4.png)

## Redirect Server (Yönlendirme Sunucusu)

Yönlendirme sunucusu mesajları kabul eden ve alıcısına göre yönlendiren uç nokta sunucusu olan cihazladır. Yönlendirme işleminden sonra geriye 3xx yönlendirme mesajlarını gönderirler.

## Location Server (Konum Sunucusu)

Konum sunucusu çağrı yapan kişinin muhtemel konum bilgilerini yönlendirme ve vekil sunuculara yardımcı olmak amacıyla tutan sunuculardır. Sadece yönlendirme veya vekil sunucularına bilgi sunduklarından diğer cihazlar bu sunucularla iletişime geçemezler.

## SIP - Mesaj Türleri

SIP mesajları istek ve cevap (requests​ve responses)​olmak üzere iki kategoride incelenmektedir.

#### ``Request (İstek) Methodları``
**Çekirdek Metodlar**

**<a style="color:green">INVITE</a>​**: İki kullanıcı arasında oturum başlatmak için kullanılır.
**<a style="color:green">BYE​</a>**: Oturum sonlandırmak için kullanılır. Bu mesaj gönderilirken vekil sunucu bybass edilir. Bu mesajın gönderilebilmesi için bir oturumun kurulmuş olması gerekir.
**<a style="color:green">REGISTER​</a>**: Bir kullanıcının kayıt sunucuna kaydı için kullanılır.
**<a style="color:green">CANCEL</a>**​: Henüz kurulmuş olmayan bir oturumu iptal etmek için kullanılır
**<a style="color:green">ACK</a>**​: Oturumu başlatmak için gönderilen INVITE mesajına gönderilen nihai mesajdır. Oturumu başlatmaonayı anlamına da gelir.
**<a style="color:green">OPTIONS</a>​**: Bu metod kullanıcının veya vekil sunucunun kapasitesini sorgulamak için kullanılır. Bu metodu uç birim kullanıcılar tarafından kullanılır. Vekil sunucular bu metodu kullanmazlar.

**Uzantı Metodlar**

**<a style="color:orange">SUBSCRIBE</a>**: Herhangi bir olay olduğunda otomatik güncelleme almak için kullanılan bir uzantı metodudur.
**<a style="color:orange">NOTIFY</a>**: Daha önce bir olayla ilgili abonelik kaydı varsa ve o olay gerçekleşirse bu metod kullanılarak bilgilendirme yapılır.
**<a style="color:orange">PUBLISH</a>**: bir uç kullanıcının durum bilgisini sunucuya göndermek için kullanılır. NOTIFY metoduna benzerdir. Daha çok birden çok kaynaktaki durum bilgisini yayımlamak için kullanılır.

#### ``SIP - Cevap (Response) Kodları``

-  1xx: Provizyon/Bilgilendirme Cevapları (100 Trying, 180 Ringing)
-  2xx: BAŞARILI cevap kodları (200 OK)
-  3xx: Yönlendirme cevapları
-  4xx: İstemci hata mesajı cevapları
-  5xx: Sunucu hata mesajı cevapları
-  6xx: Genel hata mesajı cevapları

# Oturum Tanımlama Protokolü (SDP)
SIP protokolünde oturum kurulduktan sonra yapılacak iletişimde (ses, video, metin) mesajların tanımlamasında kullanılan yardımcı bir başka protokol de SDP (Session Description Protocol - Oturum tanımlama protokolü)’dür.

## DENEY

<p style="text-align:center">![image](https://github.com/burkaydurdu/ComputerNetworkLab/blob/master/SIP_2.png)

> Öncelikle Setting kısmından kendi domain namemi oluşturuyorz. Servisi yeniden başlattığımız zaman ``Görev Yöneticisinden`` domain name güncellenecektir.

<p style="text-align:center">![image](https://github.com/burkaydurdu/ComputerNetworkLab/blob/master/SIP_1.png)

> .csv File sekmesinden user olusturuyoruz. Daha sonra bir kullanıcı daha oluşturuyoruz. Bu kullanıcıda biz oluyoruz. *OfficeSIP Message* programından kendimiz giriş yapıyoruz. *OfficeSIP Message programından* > *Contacts* > *Add Contact* seçeneğine tıklayarak mesajlaşacağımız kullanıcıyı ekliyoruz. (Tabi bu kullanıcılar server tarafından eklenmiş olmalı.)

<p style="text-align:center">![image](https://github.com/burkaydurdu/ComputerNetworkLab/blob/master/SIP_3.png)

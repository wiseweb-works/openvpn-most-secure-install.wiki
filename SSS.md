# Özet

Eski proje döneminden günümüze OpenVPN scripti ile ilgili bazı sorular oldukça sık soruluyor, bu yüzden onları burada toplamaya çalışıyoruz.

<details>
<summary>Ayrıntılar</summary>

### Fihriste

- [Özet](#özet)
	- [Kurulum Soruları](#öncelikle-kurulum-sırasında-sorulan-sorular)
		- [1.IPV4/IPV6 adresimi vermem neden gerekli ?](#1ipv4ipv6-adresimi-vermem-neden-gerekli-)
		- [2. OpenVPN için port seçmem neden gerekiyor ?](#2-openvpn-için-port-seçmem-neden-gerekiyor-)
		- [3. DNS çözümlerini neden seçmem gerekiyor ?](#3-dns-çözümlerini-neden-seçmem-gerekiyor-ve-bu-neden-o-kadar-önemli-)
		- [4. Sıkıştırma algoritması ?](#4-sıkıştırma-algoritması-kullanırsam-gerçekten-sorunla-karşılaşır-mıyım)
		- [5. Ayarları özelleştirmediğim zaman ?](#5-ayarları-özelleştirmediğim-zaman-benim-yerime-neler-seçiliyor-ve-bunlar-ne-anlama-geliyor-)
		- [6. Ayarları özelleştiriyorum ?](#6-ayarları-özelleştiriyorum-o-yüzden-tek-tek-anlatır-mısın-bana-bu-aes-128-falan-nedir-)
		- [7. RSA/ECDSA ve sertifika nedir ?](#7-peki-rsaecdsa-ve-sertifika-nedir-neden-bunlara-ihtiyacım-var-)
		- [8. Diffie Hellman da kim ?](#8-diffie-hellman-da-kim-güvensiz-bir-ortamda-neden-buna-ihtiyaç-duyuyorum-)
		- [9. Bu kontrol kanalı nedir ?](#9-bu-kontrol-kanalı-ve-uzun-uzadıya-o-ayarlar-nedir-acaba-)
		- [10. Bu `tls-auth` ve `tls-crypt` ne ?](#10-peki-bu-tls-auth-ve-tls-crypt-de-neden-kullanılıyor-madem-)
		- [11. Başka bir sorunla karşılaştım.](#11-kurulum-sorularında-burada-mevcut-olmayan-bir-sorunla-karşılaştım-ne-yapmam-gerekiyor-)
	- [SSS](#sss)
  	- [1. Hangi VPS/VDS sağlayıcıyı önerirsiniz ?](#1-hangi-vpsvds-sağlayıcıyı-önerirsiniz-)
  	- [2. Hangi OpenVPN istemcisini önerirsiniz ?](#2-hangi-openvpn-istemcisini-önerirsiniz-)
  	- [3. NSA'dan/Devletten güvende miyim ?](#3-projenizdeki-scripti-kullanarak-nsadandevletten-güvende-miyim-)
  	- [4. OpenVPN için `man/manual` belgeleri var mı ?](#4-openvpn-için-manmanual-belgeleri-var-mı-)
  	- [5. Betik ve OpenVPN'i nasıl güncellerim ?](#5-betik-openvpni-kurduğumdan-beri-güncellendi-nasıl-güncellerim-)
  	- [6. DNS sızıntılarını nasıl kontrol ederim ?](#6-dns-sızıntılarını-nasıl-kontrol-ederim-)
  	- [7. DNS sızıntılarını nasıl düzeltirim ?](#7-dns-sızıntılarını-nasıl-düzeltirim-)
  	- [8. OpenVPN 2.3 istemcisi kullanabilir miyim ?](#8-openvpn-23-istemcisi-kullanabilir-miyim-)
  	- [9. IPv6, Hetzner sanal makinemde çalışmıyor](#9-ipv6-hetzner-sanal-makinemde-çalışmıyor)
  	- [10. DNS, Linux istemcimde çalışmıyor](#10-dns-linux-istemcimde-çalışmıyor)
  	- [11. `Syctl` ve `iptables`'da hangi değişiklikler yapılıyor ?](#11-komut-dosyası-tarafından-hangi-syctl-ve-iptables-değişiklikleri-yapılır-)
  	- [12. Aynı sunucuya bağlı istemcilere nasıl erişebilirim ?](#12-aynı-openvpn-sunucusuna-bağlı-diğer-istemcilere-nasıl-erişebilirim-)
  	- [13. Yönlendiricim bağlanamıyor](#13-yönlendiricim-bağlanamıyor)
  	- [14. OpenVPN sunucusunun uzak LAN'ına nasıl erişebilirim ?](#14-bilgisayarlara-openvpn-sunucusunun-uzak-lanında-nasıl-erişebilirim-)
  	- [15. Varsayılan `.ovpn` dosyasını nasıl değiştiririm ?](#15-gelecekteki-istemciler-için-oluşturulan-varsayılan-ovpn-dosyasını-nasıl-değiştiririm-)
</details>

## Öncelikle Kurulum Sırasında Sorulan Sorular

Eğer kaputun altında nelerin döndüğünü merak ediyorsanız tam yerine geldiniz. Kurulum sırasında size sormuş olduğumuz soruların nedenini ve neleri tetiklediğinden kısaca bahsedeceğim.

### 1.IPV4/IPV6 adresimi vermem neden gerekli ?
- Kurulum sırasında scriptin ilk tespit ettiği şey aktif bir internet bağlantınızın olup olmadığı ve bir filtre, firewall v.b güvenlik önlemi tarafından gelen/giden trafiğinizin engellenip engellenmediğidir. Script tespit ettiği IP adresini çifte doğrulama için size göstererek doğru bir tespit yapıp yapmadığını da teyit ettirir. Bu almış olduğu bilgiyi ileride üreteceğiniz istemcilerin config dosyasına işleyecek ve üreteceği sertifikas otoritesi için kullanacak. Yani kısacası vermiş olduğunuz bu bilgi tamamen sizin kendi OpenVPN sunucunuzun kurulabilmesi içindir. İnternete aktif bir şekilde bağlanamayan, firewall tarafından engellenen veya trafiği filtrelenen bir sunucuda bu scriptin daha başlangıçta sizi uyarması elbette faydanıza olacaktır. Zamanınız en kıymetli varlığınızdır.

### 2. OpenVPN için port seçmem neden gerekiyor ?
- OpenVPN ön tanımlı olarak 1394/TCP portunu kullanmaktadır. Bu seçim internet bağlantınızın ISS veya halka açık Wi-Fi noktası sahibi tarafından dinlendiğini düşündüğünüz zaman önem arzetmektedir. Paket dinleme yazılımları bu öntanımlı portu dinleyerek sizin temelde (sadece) bir vpn bağlantısı yapmış olduğunuzu anlayabilmektedirler. Bu süreci zorlaştırmak ve bağlantıyı sekteye uğratma yönündeki girişimleri sonuçsuz bırakmak adına daha başta beklenmeyen bir port ve protokol ikilisi kullanarak paket dinleme yazılımlarının öncelikli hedefi olmaktan çıkıyoruz. Elbette süper bir çözüm değil ama neredeyse hiç çaba sarfetmeden birçok sorundan kaçınmanızı sağlıyor ilk aşamada. Mesela 443/TCP ikilisini kullanarak trafiğinizi HTTPS kullanan bir siteye bağlanıyor gibi göstermeniz mümkündür.

### 3. DNS çözümlerini neden seçmem gerekiyor ve bu neden o kadar önemli ?
- DNS çözümleyicileri sanal dünyanın adres defterleri gibidir. Eğer siz VPN kullanmanıza rağmen kendi ISS'nizin veya Ülkenizin DNS çözümlerini kullanmaya devam ederseniz hangi siteye bağlandığınız yine de tespit edilebilecektir. Bunu insanların sizi duyamadığı ama kiminle ne kadar süreyle konuştuğunuzu bildiği bir duruma benzetebiliriz. Evet içeriği hakkında bilgi sahibi değiller ama fikir yürütmek hiç de zor olmayacaktır. Mesela Saat 02:00'da bir Diş Hekiminin (!) web sayfasına girdiğinizin ve bazı videolar izlediğinizi düşünelim. İnsanların böyle bir bilgiye vakıf olmalarını bence istemezsiniz. Bu yüzden genel topluluk tarafından kabul görmüş ve aranızdaki DNS sorgularını da şifreli bir şekilde yürüten bir DNS çözümleyici seçmeniz önem arzetmektedir.

### 4. Sıkıştırma algoritması kullanırsam gerçekten sorunla karşılaşır mıyım?
- VPN hizmetlerinde sıkıştırma kullanma fikri ilk başta kaynaktan tasarruf ve bant genişliği açısından iç açıcı gözükse de aslında o kadar gerekli olmadığını biraz düşününce farkedeceksiniz. Daha VORACLE atak vektörüne gelmeden dahi sıkıştırma algoritmasının o kadar da önemli olmadığını söyleyebilirim. Sıkıştırma algoritması kullanma fikri internetin çok da hızlı ve ucuz olmadığı zamanlardan gelen bir fikirdi. İnsanlar zaten yavaş bağlandıkları internet üzerinde daha da yavaş gezmek istemiyorlardı. Ayrıca internet paketleri de MB/GB kıstası üzerinden satıldığı için biraz daha güvenli olacak diye cebimizden fazla para çıkmasını istemiyorduk. Fakat zaman bize gösterdi ki şifrelenmiş bir veriyi sıkıştırdığınız zaman bazı kısıtlamalar ile karşılaşıyorsunuz. Örneğin tekrar edemeyecek bazı kalıpların olduğunu keşfediyorsunuz ve bunu bir atak vektörüne çeviriyorsunuz. Böylece 2 üzeri bilmem kaç derece güvenli olduğunu düşündüğünüz şifrelemenizin aslında bi'kaç saatlik ömürü kalıyor. İkinci önemli husus ise sıkıştırma ve çözme evresinde işlemciye ek bir yük bindirmenin günümüzde anlamlı olmamasıdır. Örneğin eskiden dosya boyutu ~1-2 MB bile azalsa bize dakika bazında çok zaman kazandırırken şimdi saniyede 1-2 GB boyutunda dosyalar indirmek mümkün hale gelmekte. Bu yüzden de eskiden sıkıştırılmış dosya indir sonra PC'de aç düşüncesi tam tersine döndü. Artık yönelim sıkıştırılmamış ham yüksek boyutlu dosyayı direk indirmek yönünde. Tabi bir de hız etkisi var ki görmezden gelmek imkansız.

### 5. Ayarları özelleştirmediğim zaman benim yerime neler seçiliyor ve bunlar ne anlama geliyor ?
- Kısaca bahsetmek gerekirse eğer ayarları değiştirmezseniz script sizin yerinize şunları seçiyor:
 - `CIPHER="AES-128-GCM"` Gönderilecek verileri ham bir kutu olarak düşünürsek bu ayar kaç bitlik bir şifre ve hangi counter (oyun olan değil) modu ile şifreleneceğini belirliyor.
 - `CERT_TYPE="1" # ECDSA` İstemci ile sunucunun görüşmesi sırasında kullanılacak olan sertifikanın hangi asimetrik şifreleme türünü kullanması gerektiğini belirliyor. ECDSA güvenli ve hızlıdır.
 - `CERT_CURVE="prime256v1"` Kullanılacak Elliptik eğriyi seçiyoruz. Eğriler birer matematiksel formül gibi düşünebilirsiniz. Ne kadar tekrarsız ve öngörülemez olurlarsa o kadar iyidir.
 - `CC_CIPHER="TLS-ECDHE-ECDSA-WITH-AES-128-GCM-SHA256"` Kontrol kanalı için uzuuun bir yapılandırma. Kısaca şöyle söyleyebilirim ki sayılar ne kadar büyükse o kadar iyi :D.
 - `DH_TYPE="1" # ECDH` İstemci ve sunucunun güvensiz ilk görüşmede ortak bir anahtar belirlemesi için gerekli algoritmayı belirliyoruz. ECDH hızlı ve güvenlidir.
 - `DH_CURVE="prime256v1"` Yukarıda olduğu gibi yine bir eğri seçiyoruz.
 - `HMAC_ALG="SHA256"` Tamam bize bir şeyler geldi sunucu tarafından da bunun göndericisinin gönderdiği gibi olduğundan içinde zayi olmadığından değiştirilmediğinden nasıl emin olacağız. Kargo bile gönderdiğinizde tek parça gider mi diye düşünüyoruz. Bu ayar işte özet algoritması ile bütünlüğünü doğruluyor.
 - `TLS_SIG="1" # tls-crypt` Biraz paranoyak olan benim gibi kişiler için tekrar tekrar ve tekrar kontrol/doğrulama v.b süreçler ekleyen bir ayar daha.

### 6. Ayarları özelleştiriyorum. O yüzden tek tek anlatır mısın bana bu AES-128 falan nedir ?
- Ayarları özelleştirdiğiniz taktirde ilk olarak veri kanalı için bir şifreleme seçmeniz gerekiyor. Buradaki `AES` şifreleme algoritmasının genel adını, `128`-`256` gibi sayılar anahtar boyutunu, `CBC`/`GCM` ise counter modu denen karıştırma/değiştirme modunun adıdır. Burada bir yanlış anlaşılmayı gidermek lazım ki hangi boyutu seçerseniz seçin 128'lik blok boyutu kullanılıyor değişen şey **anahtar boyutu**. Kütüphanede dolabın kapasitesi sabit ama içine koyulabilecek kitapların sayısı artıyor gibi düşünün. Daha büyük anahtar boyutu daha iyidir gibi düşünebilirsiniz. Projenin önceki yöneticileri tam tersini düşünse de günümüzde aksi yönde çalışmalar da vardır. Yani büyük anahtar daha iyi güvenlik şeklinde. CBC modu eski bir mod olup GCM'ye göre birçok eskisi vardır. Mesela bir video izlerken tak diye orta kısma atlamanız mümkün değildir. Bir zincir gibi önceki ve sonraki paketler birbirine bağlıdır. Üstüne üstlük daha da güvenli değildir. O yüzden önerilen counter modu GCM'dir.

### 7. Peki RSA/ECDSA ve sertifika nedir, neden bunlara ihtiyacım var ?
- Sunucu istemci ile iletişim kurarken kullanmak üzere bir sertifika üretiyor ve bunu kendisi imzalıyor. İmzaladığı bu veriyi de otomatik olarak her istemcinin config dosyasına ekliyor. Böylece bir siteye girerken HTTPS/güvenli yazısını gördüğümüz gibi aralarındaki iletişimin güvenli olduğunu anlıyorlar. `RSA` ise eskiden beri kullanılan ve en bilinen asimetrik şifreleme algoritmasıdır. `2048 bit`-`3076 bit`-`4096 bit` gibi anahtar boyutu seçimleri mevcuttur. Burada anahtar boyutu büyüyünce daha güvenli olur düşüncesi direk oturuyor. Çünkü biraz daha farklı bir sistem ile çalışan ve uzun uzayıda iş yapan bir algoritmadır. Bundan dolayı sadece bir takım işlemler için kullanılıyor. Örneğin kimlik doğrulama gibi. Sürdürülebilir bir hıza sahip değildir. Dış kapının en sağlam malzemeden yapılıp ev içindeki kapıların ahşap basit malzemeden olmasındaki gibidir mantığı. Her yere çelik kapı yapmazsınız sanırım sevgili kullanıcı. `ECDSA` ise elliptik eğriler kullanılarak daha küçük işlem güçlerine aynı güvenlik sevilerini gerçek zamanlı olarak sunabilen yeni nesil bir asimetrik şifreleme algoritmasıdır. Örneğin gram ağırlıkta olan elinizde kolayca taşıyabileceğiniz ama çok sağlam olan bir madde gibi düşünün bunu. Mesela uzay mekiklerinin ısı/koruma kalkanları böyledir.

### 8. Diffie Hellman da kim, güvensiz bir ortamda neden buna ihtiyaç duyuyorum ?
- Aslında iki kelimenin arasında tire olması gerekiyor. Bu iki kişinin bulmuş olduğu bir algoritma olup güvensiz bir ortamda iki tarafın güvenli bir ilk anahtar oluşturmasını sağlıyor. Birçok güvenlik önlemi almamıza rağmen her zaman için ilk temasın güvensiz bir ortamda hatta üçüncü kişiler tarafından dinlendiği varsayarak hareket ediyoruz. Ayrıntısına girmeyeceğim ama dinleniyor olsanız dahi belirli bir oranda güvenli bir sonuç elde etmeniz mümkündür. Matemeatik işte bu kadar güzel bir şey. İstedikleri kadar dinleseler de aynı işlemleri yapıp aynı sonuca varamıyorlar. Ancak baştan başlayıp tüm ihtimalleri deneyerek bulmaya çalışabilirler ama o da oldukça uzun sürecek ve size yetişemeyeceklerdir. Daha ayrıntılı bilgi için [Youtube](https://www.youtube.com/watch?v=NmM9HA2MQGI) üzerindeki videoya sizi gönderiyorum.

### 9. Bu kontrol kanalı ve uzun uzadıya o ayarlar nedir acaba ?
- Sanırım kastetdiğiniz şey `TLS-ECDHE-RSA-WITH-AES-128-GCM-SHA256` ve benzeri şeyler olsa gerek. Burada istemci sunucu ile `TLS` katmanında iletişime başlar. Öncelikle güvensiz bir ortam olması nedeniyle `ECDHE` ile ortak bir giz/anahtar üretirler tek kullanımlık olarak. Bu anahtar onlara kısa bir süre için gizli iletişimlerine başlamaları fırsatı tanır. Ardından sunucu `RSA` ile ürettiği sertifikayı (ki bu istemciye gömülüdür) göstererek önce kendi kimliğini doğrular ve aynı zamanda da istemcinin de doğru kişi olduğunu ve gerekli asimetrik anahtarlara sahip olduğunu teyit eder. Böylece `mutual-authentication` yapılmış olur. Ardından taraflar aralarında veri paylaşımına başlar ve bu veriler `AES` algoritması ile `128 Bit`lik anahatar boyutunda ve `GCM` counter modunda şifrelenir. Şifrelenen veriye `SHA256` tarafından oluşturulmuş özet eklenir ve istemciye gönderilir. İstemci de kendisine gönderilen veriyi çözümler ve özet dosyası ile karşılaştırır. Eğer sonuç `true` olur ise güvenli bir şekilde iletişim tamamlanmış demektir. Gerisi artık tekrardan ibarettir. Basit bir ihtiyaç (gizlilik ve güvenlik) için çokça matematik maalesef.

### 10. Peki bu `tls-auth` ve `tls-crypt` de neden kullanılıyor madem ?
- Dediğim gibi biraz daha paranoyaklık. TLS katmanında konuşma başladıktan sonra süreç başka katmanlarda devam ediyor. Bunu açıklamak çok zor olacak ama duyu organlarına benzetebiliriz. Şifreli konuşuyor olsanız dahi mimikleriniz veya hareketleriniz sizi eleverebilir mesela. Aynı o şekilde veri kanalını şifrelemiş olsak da TLS katmanındaki gelen gidenin güvenli şekilde olduğundan, eksik gelen giden bir şey olmadığından ve göndericinin/alıcının'ın doğru olduğundan emin olmak içindir. `tls-auth` paketlerin sadece kimliğini doğrular, `tls-crypt` ise onları hem doğrular hem de şifreler.

### 11. Kurulum sorularında burada mevcut olmayan bir sorunla karşılaştım ne yapmam gerekiyor ?
- Öncelikle bununla ilgili bir sorun bildirimi (issue) açabilirsiniz. Ekran görüntüsü paylaşmanız durumunda sorunu daha çok kavrayabilir ve çözüm üretebiliriz. Kullandığınız sistem, yeni/kullanılan bir sistem olması ve diğer etki edebileceğini düşündüğünüz bilgileri de paylaşmanız önem arzetmektedir. Eğer çözümünü kendiniz bulduğunuz bir sorun mevcut ise bunu düzelten bir yamayı içeren bir branch üretip ardından çekme talebi (pull request) gönderebilirsiniz. İngilizce kelimeler kullanmadan izah etmeye çalışıyorum ama bazen zor oluyor ve tam anlamı karşılamıyor kusura bakmayın.

## SSS

Eğer yukarıdaki cevaplar sizi memnun etmediyse veya daha başka açıları kapsayan sorularınız var ise doğru yerdesiniz. Şimdi de sizin sıkça sorduğunuz ve benim de cevaplamaktan mutluluk duyduğum genel özellikli sorulara geçiyoruz. README sayfasındaki soruları da buraya alıyorum ki tüm soruları kapsayan bir sayfa olsun.

### 1. Hangi VPS/VDS sağlayıcıyı önerirsiniz ?
- Bunları tavsiye ederim:
 - [Vultr](https://www.vultr.com/): Dünya çapında konumlar
 - [Hetzner](https://hetzner.cloud/): Almanya
 - [Digital Ocean](https://digitalocean.com/): Dünya çapında konumlar
 - [Oracle Always Free](https://www.oracle.com/tr/cloud/free/): Dünya çapında konumlar, Aylık 4vCpu ve 24 GB Ram'e kadar ücretsiz

### 2. Hangi OpenVPN istemcisini önerirsiniz ?
- Resmi bir OpenVPN => 2.4 istemcisi. Mümkünse en son versiyonu [Github Sayfasından](https://github.com/OpenVPN/openvpn/tags) indirin.
 - Windows: [Resmi OpenVPN topluluk istemcisi](https://openvpn.net/index.php/download/community-downloads.html).
 - Linux: Dağıtımınızdaki `openvpn` paketi. Debian/Ubuntu tabanlı dağıtımlarınız için bir [resmi APT deposu](https://community.openvpn.net/openvpn/wiki/OpenvpnSoftwareRepos) vardır.
 - macOS: [Mac için Resmi İstemci](https://openvpn.net/client-connect-vpn-for-mac-os/)
 - Android: [Android için OpenVPN](https://play.google.com/store/apps/details?id=de.blinkt.openvpn).
 - iOS: [Resmi OpenVPN Connect istemcisi](https://itunes.apple.com/us/app/openvpn-connect/id590379981).

### 3. Projenizdeki scripti kullanarak NSA'dan/Devletten güvende miyim ?
- Lütfen tehdit modellerinizi inceleyin. Bu komut dosyası aslında oldukças güvenli ve gizlilik öncelikli olsa da size kesinlikle böyle bir söz veremez. Çünkü hiçbir zaman için bir sistem %100 güvenli değildir.

### 4. OpenVPN için `man/manual` belgeleri var mı ?
- Evet, lütfen tüm seçeneklere atıfta bulunan [OpenVPN Kılavuzuna](https://community.openvpn.net/openvpn/wiki/Openvpn24ManPage) gidin.

### 5. Betik, OpenVPN'i kurduğumdan beri güncellendi. Nasıl güncellerim ?
- Yapamazsınız. Komut dosyasındaki güncellemeleri ve yeni özellikleri yönetmek çok fazla çalışma gerektirir. Tek çözümünüz OpenVPN'i kaldırıp güncellenmiş komut dosyasıyla yeniden yüklemek. Tabii ki, hatta tavsiye edilir, paket yöneticinizle `openvpn` paketini güncelleyebilirsiniz.

### 6. DNS sızıntılarını nasıl kontrol ederim ?
- Bilgisayarınızla [browserleaks.com](https://browserleaks.com/dns) veya [ipleak.net](https://ipleak.net/) adresine gidin (her ikisi de IPv4 ve IPv6 kontrolü gerçekleştirir) tarayıcı. IP'niz görünmemelidir (VPN olmadan ve VPN olmadan test edin). DNS sunucuları, IP adresiniz veya ISS'nizin DNS sunucularının adresleri değil, kurulum sırasında seçtiğiniz sunucular olmalıdır.

### 7. DNS sızıntılarını nasıl düzeltirim ?
- Windows 10'da DNS sızıntıları varsayılan olarak "dns'yi engelle" seçeneğiyle engellenir.
Linux'ta, Dağıtımınıza göre bu satırları `.ovpn` dosyanıza eklemeniz gerekir.

Debian 9, 10 ve Ubuntu 16.04, 18.04

```
script-security 2
up /etc/openvpn/update-resolv-conf
down /etc/openvpn/update-resolv-conf
```

### 8. OpenVPN 2.3 istemcisi kullanabilir miyim ?
- Evet. Güncel bir istemci kullanmanızı gerçekten tavsiye ederim, ancak gerçekten ihtiyacınız varsa, aşağıdaki seçenekleri kullanın:
 - [X] Sıkıştırma veya LZ0 yok
 - [X] RSA
 - [X] DH Anahtarı
 - [X] AES-CBC
 - [X] tls-auth
 - [X] İstemciniz <2.3.3 ise, `/etc/openvpn/server.conf` ve `.ovpn` dosyalarınızdan `tls-version-min 1.2`yi kaldırın.

### 9. IPv6, Hetzner sanal makinemde çalışmıyor
- Bu onların tarafında bir sorun. Bkz. <https://stanislas.blog/2019/08/fix-ipv6-hetzner-cloud/>

### 10. DNS, Linux istemcimde çalışmıyor
- "DNS sızıntılarını nasıl düzeltirim?" konusuna bakın.

### 11. Komut dosyası tarafından hangi syctl ve iptables değişiklikleri yapılır ?
- Iptables kuralları `/etc/iptables/openvpn-kural-ekle.sh` ve `/etc/iptables/openvpn-kural-sil.sh` dosyalarına kaydedilir. `/etc/systemd/system/iptables-openvpn.service` hizmeti tarafından yönetilirler.
- Sysctl seçenekleri `/etc/sysctl.d/20-openvpn.conf` konumunda bulunur

### 12. Aynı OpenVPN sunucusuna bağlı diğer istemcilere nasıl erişebilirim ?
- `server.conf` dosyanıza `client-to-client` ayarını ekleyin

### 13. Yönlendiricim bağlanamıyor
- `Options error: No closing quotation (") in config.ovpn:46` :
 - [X] Şifreleme ayarlarını özelleştirmeniz istendiğinde "evet" yazın ve "tls-auth" öğesini seçin
- `Options error: Unrecognized option or missing parameter(s) in config.ovpn:36: tls-version-min (2.3.2)` :
 - [X] "Bir OpenVPN 2.3 istemcisi kullanabilir miyim?" sorusuna bakın.

### 14. Bilgisayarlara OpenVPN sunucusunun uzak LAN'ında nasıl erişebilirim ?
- Uzak ağın alt ağıyla `/etc/openvpn/server.conf` dizinine bir ayar ekleyin ve openvpn'yi yeniden başlatın. Örnek: sunucunun LAN'ı '192.168.1.0/24' ise `push "route 192.168.1.0 255.255.255.0"`

### 15. Gelecekteki istemciler için oluşturulan varsayılan `.ovpn` dosyasını nasıl değiştiririm ?
- `.ovpn` dosyalarının oluşturulduğu şablonu, `/etc/openvpn/client-template.txt` dosyasından düzenleyebilirsiniz.

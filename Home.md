# Microsoft 8.x-Sıkılaştırma-Kılavuzu

###Etki Tanımı

####Seviye1

* Pratik ve Akılcı

* Güvenlik konusunda net bir fayda sağlayacaktır

* Uygulamaya geçirilmesi mevcut teknolojiler dahilinde zor değil

####Seviye2

* Güvenliğin herşeyden önemli olduğu ortamlarda veya kullanım durumları için tasarlanmıştır

* Derinlemesine Güvenlik prensibine göre çalışır 

* Kurulu teknolojilerin performansında düşüklüğe yol açabilir

##1.ÖNERİLER

###1.1 Temel Ayarlar

Bu bölümde temel Web Sunucu düzeyinde öneriler vardır

####1.1.1 Web İçeriğinin Sistem Bölümü Üzerinde Olmadığından Emin Olun

####Etkileri

* Level 1 - IIS 8.0

* Level 1 - IIS 8.5

####Tanımı

IIS de, tüm web kaynakları diskteki fiziksel alanlara sanal dizinler yoluyla eşleştirilir. Tavsiye edilen sanal dizinlerin Sistem Disk Volume üzerine bir yerlere gelmeyecek şekilde map etmesidir.

#####Nedeni

Web içeriği ile Sistem dosyalarının izole edilmesi aşağıdaki durumların oluşma ihtimalini azaltabilir.

* Web siteleri/uygulamaları sistem disk alanını işgal etmez

* Web sitelerindeki/uygulamalarındaki girdi-çıktılardan dolayı oluşabilen açıklıklardan, sistem dosyalarının bütünlük ve gizliliklerinin etkilenmesinin önüne geçilebilir.

####Denetim 

Sistem bölümüne herhangi bir sanal dizinin map etmediğinden emin olmak için aşağıdaki komutu çalıştırabilirsiniz

%systemroot%\system32\inetsrv\appcmd list vdir

#####Geliştirme
* _C:\inetpub\wwwroot\_ ın içine göz atın
* Web içeriğini D:\webroot\ gibi kısıtlanmış ve sistem sürücüsü içermeyen bir alana kesin ya da kopyalayın.
* Tüm uygulamalar ve sanal dizinlerin yeni alana map etmesini sağlayaın.

Varsayılan web sitesinin içinde bulunan app1 isimli uygulamanın "mapping" ayarlarını yapmak için aşağıdaki işlemler yapılmalıdır, IIS meneger ı açın

1. Expand the server node
2. Expand Sites
3. Expand Default Web Site
4. app1 uygulamasına tıklayın
5. Actions panelinde temel (Basic) ayarlar bölümüne tıklayın
6. Fiziksel yol kısmında, yeni yol olarak örnekteki gibi _D:\wwwroot\app1_ olarak tanımlayın

#####Referanslar
1. [http://technet.microsoft.com/en-us/library/cc179961.aspx](http://technet.microsoft.com/en-us/library/cc179961.aspx)
2. [http://blogs.iis.net/thomad/archive/2008/02/10/moving-the-iis7-inetpub-directory-to-a-different-drive.aspx](http://blogs.iis.net/thomad/archive/2008/02/10/moving-the-iis7-inetpub-directory-to-a-different-drive.aspx)

####1.1.2 Tüm Siteler İçin Host Başlıklarını Zorunlu Kıl


####Etkileri

* Level 1 - IIS 8.0

* Level 1 - IIS 8.5

####Tanımı

Sunucu başlıkları aynı IP adresi ve port üzerinde birden fazla web sitelerini barındırma yeteneği sağlar.Sunucu başlıklarının tüm siteler için yapılandırılmış olması tavsiye edilir.

#####Nedeni

Tüm siteler için bir sunucu başlığını zorunlu kılmak aşağıdaki durumların oluşabilme olasılığını azaltabilir

* DNS rebinding saldırılarının başarıyla site verilerini yada işlevlerini tehlikeye atması

* IP tabanlı taramaların başarılı bir şekilde IIS in üstündeki hedef uygulamanın bulunması ya da etkileşime geçilmesi

####Denetim

Aşağıdaki komutun çalıştırılması ile host başlıklarının zorunlu kılınmadığı siteler belirlenebilir

`%systemroot%\system32\inetsrv\appcmd list sites`

Tüm siteler aşağıdakiler gibi sıralanacaktır.
_SITE "Default Web Site" (id:1,bindings:http/*:80:test.com,state:Started) SITE "badsite" (id:3,bindings:http/*:80:,state:Started)_

SSL olmayan tüm siteler için IP:port:host üçlüsünün olduğundan emin olun.

####Geliştirme

%systemroot%\system32\inetsrv\appcmd list sites`` ile tüm sitelerin bir listesini elde edin.

Host Headerların ayarlarını yapmak için aşağıdaki işlemler yapılmalıdır.

1. IIS Menegerı açın

2. Bağlantılar (connections) sekmesinde Expand Sites Node u ve Varsayılan Web Sitesini seçin.

3. Actions sekmesinde Bağlayıcılar (Bindings) ı tıklayın

4. Site bağlayıcıları (Bindings) diyalog kutusunda hangi host header larının ayarlanacağını seçin

5. Düzenle yi tıklayın

6. Host name altında, sitelerin FQDN lerini girin. `örn:<www.examplesite.com>`

7. Tamam'ı tıklayın ve kapatın


####Referanslar
1. [http://technet.microsoft.com/en-us/library/cc753195%28WS.10%29.aspx](http://technet.microsoft.com/en-us/library/cc753195%28WS.10%29.aspx)

2. [http://crypto.stanford.edu/dns/dns-rebinding.pdf](http://crypto.stanford.edu/dns/dns-rebinding.pdf)

3. [http://www.sslshopper.com/article-ssl-host-headers-in-iis-7.html](http://www.sslshopper.com/article-ssl-host-headers-in-iis-7.html)

4. [http://blogs.iis.net/thomad/archive/2008/01/25/ssl-certificates-on-sites-with-host-headers.aspx](http://blogs.iis.net/thomad/archive/2008/01/25/ssl-certificates-on-sites-with-host-headers.aspx)

#### 1.1.3 Dizin Taramayı Devre Dışı Bırak

####Etkileri

* Level 1 - IIS 8.0
* Level 1 - IIS 8.5

####Tanımı

Dizin tarama, bir dizinin içeriğini bir web kullanıcısının isteği üzerine görüntüleyebilmesine olanak sağlar.Dizin tarama IIS içinde etkinleştirilirse kullanıcılar aşağıdaki iki koşulu sağlayarak dizindeki içeriğe erişebilirler.

* URL den hiçbir özel dosya isteği yapılamaz.

* Standart belge özelliği IIS içinde kapalıdır. Eğer açık ise de IIS varsayılan belge listesindeki isimlerle dosya dizinindeki isimleri eşleştiremezler.
 
Dizin taramanın devre dışı bırakılması tavsiye edilir.

####Nedeni

IIS üzerinden dizin taramanın devre dışı bırakılması ile IIS üzerinden hassas içeriklere yanlışlıkla erişilip ifşa edilme ihtimalini azaltır.

####Denetim

Server seviyesinde dizin taramaya izin verilmediğini aşağıdaki komut ile doğrulayın.

`%systemroot%\system32\inetsrv\appcmd list config /section:directoryBrowse`

Eğer tavsiye edilen duruma uygun ise aşağıdaki mesaj oluşacaktır

_<system.webServer>_
 _<directoryBrowse enabled="false" />_
 _<system.webServer>_


####Geliştirme

appcmd.exe yi çalıştırarak kolay bir şekilde kullanıcı arayüzünden ya da konfigrasyon dosyasını el ile düzenleyerek dizin taraması ayarlanabilir. appcmd.exe dosyası komutu olarak aşağıdaki kod ile dizin tarama engellenebilir.

%systemroot%\system32\inetsrv\appcmd set config /section:directoryBrowse /enabled:false

####Referanslar

1. [http://technet.microsoft.com/en-us/library/cc725840%28WS.10%29.aspx](http://technet.microsoft.com/en-us/library/cc725840%28WS.10%29.aspx)

2. [http://technet.microsoft.com/en-us/library/cc731109%28WS.10%29.aspx](http://technet.microsoft.com/en-us/library/cc731109%28WS.10%29.aspx)

#### Uygulama Havuzu Kimliğini Kullanmak İçin Tüm Uygulama Havuzlarının Yapılandırılması

####Etkileri

* Level 1 - IIS 8.0

* Level 1 - IIS 8.5

####Tanımı

Uygulama havuzu çalışan işlemlerde gerçek kullanıcıları/yetkilileri tanımlar. Doğru kullanıcıyı yetkilendirmek uygulamanın düzgün şekilde çalışmasına katkıda bulunabilir. Ayrıca bu yetkilendirmeler sistemde güvenliği daha ileri boyuta taşır. Tüm uygulama havuzlarının kendine has bir kimlik altında çalıştırılması önerilir.
IIS 8.0 uygulama havuzları kullanımında da ek olarak _mümkün olan en az yetki hakkı_ prensibine uygun yapı vardır. Ağ servisi dışındakilerde varsayılan uygulama havuzu kimliklerinin en az yetki prensibine göre değiştirilmesi tavsiye edilir.

IIS 8.0 da izolasyonu sağlamak için uygulama havuzları ayrı ayrı tanımlanabilir. Eğer web sitesi için herhangi bir anonim kullanıcı konfigürasyonu yapılmamış ise hiçbir IIS otomatik olarak uygulama havuzu kimliği kullanmak üzere yapılandırılabilir. Bu web sitesi için kullanıcı hesaplarının sayısının şişmesinin büyük ölçüde önüne geçer ve hesapların yönetimini kolaylaştırır. Uygulama havuzun kimliklerinde anonim kullanıcı tanımlaması yapılması tavsiye edilir.

Uygulama Havuzu kimlikleri Windows Server 2008 ile kullanıma geçti. Kullanıcı havuzlarını tamamen özel son kullanıcı tanımları gerektirmediği sürece uygulama havuzlarının ApplicationPoolIdentity şeklinde çalıştırılması tavsiye edilir. Buna örnek olarak "Kerberos" kimlik doğrulaması kullanan web uygulamalarını örnek verebiliriz.

####Denetim 

_ApplicationPoolIdentity_' nin altında bu tanımların yapılması olası zararları minimuma indirir. Buna ek olarak hesap yöneticisi ve uygulma havuzları ayarlarını basitleşirir bu tanımlar.

#####Geliştirme

Uygulama havuzlarının ApplicationPoolIdentity altında çalıştığından emin olmak için

1. IIS Managerı aç

2. Machine nodeunun altındaki Application Pools nodunu açın, uygulama havuzu seçimi doğrulanacak

3. Application Pool'a sağ tıklayın ve gelişmiş seçeneklere gelin

4. Process Model'in altında ApplicationPoolIdentity nin ayarlanmış olduğundan emin olun

Bu ayarlar _applicationHost.config _dosyasının içinde kaydedilir. ApplicationPoolIdentity nin içinde değişik (yeni) bir kullanım durumunun varlığını kontrol etmek için aşağıdaki komutu çalıştırın.

%systemroot%\system32\inetsrv\appcmd list config /section:applicationPools``


#####Geliştirme

Varsayılan uygulama havuzu tanımlayıcıları varsayılan olarak AppCmd.exe tanımıyla çalışıyor olabilir. Bunu ApplicationPoolIdentity değiştirmek için aşağıdakiler yapılmalıdır.

1. IIS Manger GUI yi açın

2. Bağlantılar (Connections) sekmesinde server nodu expand edin ve Application pools'u tıklayın

3. Application Pools sayfasında DefaultAppPool u seçin ve Actions bölümünden gelişmiş ayarları seçin.

4. Düzgün bir şekilde tanımlayabilmek için '...' bölümüne tıklayın ve ve Application Pool Identity dialog boxı açın

5. Built-in account kısmına gelin ve ApplicationPoolIdentity seçeneğini seçin, ya da bu amaçla yapılmış özel bir kullanıcı uygulamasıda seçebilirsiniz.

6. IIS i yeniden başlatın

AppCmd.exe kullanarak _ApplicationPool _ dan _ApplicationPoolIdentity _e geçirmek için aşağıdaki komutu kullanın.

%systemroot%\system32\inetsrv\appcmd set config /section:applicat``ionPools /[name='<your apppool>'].processModel.identityType:ApplicationPoolIdentity

#####Referanslar

1. [http://technet.microsoft.com/en-us/library/cc771170%28WS.10%29.aspx](http://technet.microsoft.com/en-us/library/cc771170%28WS.10%29.aspx)

2. [http://learn.iis.net/page.aspx/140/understanding-built-in-user-and-group-accounts-in-iis-7/](http://learn.iis.net/page.aspx/140/understanding-built-in-user-and-group-accounts-in-iis-7/)

3. [http://learn.iis.net/page.aspx/624/application-pool-identities/](http://learn.iis.net/page.aspx/624/application-pool-identities/)

4. [http://learn.iis.net/page.aspx/202/application-pool-identity-as-anonymous-user/](http://learn.iis.net/page.aspx/202/application-pool-identity-as-anonymous-user/)

5. [http://blogs.iis.net/tomwoolums/archive/2008/12/17/iis-7-0-application-pools.aspx](http://blogs.iis.net/tomwoolums/archive/2008/12/17/iis-7-0-application-pools.aspx)

####1.1.5 Siteler İçin Özel Uygulama Havuzları Olmasını Sağlayın

####Etkileri

* Level 1 - IIS 8.0

* Level 1 - IIS 8.5

####Tanımı

IIS 8.0 ile Application Pool Identities denilen yeni bir güvenlik kavramı geldi. Bunun sayesinde uygulama havuzları yeni bir lokal ya da domain kullanıcısına gerek olmaksızın özel hesaplar altından yürütülebiliyor. Tüm sitelerin özel olarak tanımlanmış Application Poolların altında koşması öneriliyor.

#####Nedeni

Bu tanımlamaların yapılması sayesinde yoğun kaynaklı uygulamalar kendi application poolarına atanacaklardır ve bu da server ve uygulama üzerinde performans artmasını sağlayabilir. Bunun yanı sıra uygulama erişilebilirliğine de olumlu katkısı olabilir. Eğer bir pooldaki uygulama çökerse başka pooldaki uygulamalar bu çökmeden etkilenmeyeceklerdir. Son olarak da izole edilme işlemini sağlayacaktır ve bir uygulamadan diğer uygulmanın verilerinin ele geçirilmesinin önüne geçecektir.

####Denetim

Aşağıdaki appcmd.exe komutu ile konfigüre edilmiş tüm uygulamaların listeleri çıkar. Bunun içinde hangi sitelerin içlerinde olduğu hangi poolun onlara servis verdiğini ve hengi uygulama havuz tanımının altında çalıştıpı vardır.

`%systemroot%\system32\inetsrv\appcmd list app`

Bu komutun çıktısı aşağıdaki gibidir.

_APP "Default Web Site/" (applicationPool:DefaultAppPool)_

Yukarıdaki komutun çalıştırılıp tüm siteler için özel application poolun atandığından emin olun.

#####Geliştirme

1. IIS Managerı açın

2. Machine node un altındaki siteleri açın

3. Değiştirilecek siteyi seçin

4. Actions bölmesinde Temel (Basic) ayarları seçin

5. Seç i tıklayın (Application pool metin kutusunun yanında)

6. Uygulanmasını istediğiniz Application Poolu seçin

7. Seçtikten sonra TAMAM a tıklayın

#####Referanslar

1. [http://technet.microsoft.com/en-us/library/cc753449%28WS.10%29.aspx](http://technet.microsoft.com/en-us/library/cc753449%28WS.10%29.aspx)

2. [http://blogs.iis.net/tomwoolums/archive/2008/12/17/iis-7-0-application-pools.aspx](http://blogs.iis.net/tomwoolums/archive/2008/12/17/iis-7-0-application-pools.aspx)

3. [http://learn.iis.net/page.aspx/624/application-pool-identities/](http://learn.iis.net/page.aspx/624/application-pool-identities/)

####1.1.6 Anonim Kullanıcı Tanımları İçin Uygulama Havuzu Tanımlarını Kullanın

####Etkileri

* Level 1 - IIS 8.0

* Level 1 - IIS 8.5

####Tanımı

IIS 8 de izolasyonu sağlamak için, application poolları ayrı şekillerde tanımlanabilir. Eğer web sitesi için hiçbir anonim kullanıcı hesabı konfigüre edilmemiş ise IIS application poolu kullanarak otomatik olarak konfigüre edilebilir. Buda web sitesi için gerekli kullanıcı hesaplarının sayısını azaltır ve bunların yönetimini kolaylaştırır. Application pool da anonim kullanıcı tanımının kimliklendirilmesinin yapılması tavsiye edilir.

#####Nedeni

Bu tanımlamayı yapmak sitenin izolasyonun yapılmasına yardımcı olur. Minimum yetki prensibinin uygulanabilmesine katkıda bulunur. Bunlara ek olarak site yönetimini basitleştir.

####Denetim 

_applicationHost.config_ dosyasını açın _userName_ attributeunda boş stringde _anonymousAuthentication_ olduğundan emin olun. Uygulama/ web siteleri/ sanal dizinleri için yine aynı konfigürasyon dosyasının alt kısmında etrafında _<location path="path/to/resource">_ tagleri ile çevrilenmiş 

`<system.webServer> `

`<security> `

`<authentication>`

`<anonymousAuthentication userName="" /> `

`</authentication> </security>`

`</system.webServer>`

komutları olmalıdır.

#####Geliştirme

Anonymous User Identity IIS Manager GUI ile komut satırında AppCmd.exe ile, direkt olarak konfigürasyon dosyalarının düzenlenmesi ile ya da WMI script yazarak yapılabilir. _anonymousAuthentication_ kullanıcı ismini IIS Manager GUI de ekleyelim.

1. IIS Manger GUI yi açıp istediğimiz serverı ya da uygulamayı bulun

2. Özellikler (Features) görünümünde yetkilendirme (Authentication) kısmını bulup çift tıklayın

3. Anonim Yetkilendirme seçeneğini seçip eylemler kısmından Düzenleyi seçin

4. Application Pool kimliğini seçin ve tamam a basın

_anonymousAuthentication_ ı ayarlamak için _AppCmd.exe _ de kullanılacak komut aşağıdaki gibidir.

`%windir%\system32\inetsrv\appcmd set config -section:anonymousAuthentication /username:"" --password`

#####Referanslar

1. [http://learn.iis.net/page.aspx/202/application-pool-identity-as-anonymous-user/](http://learn.iis.net/page.aspx/202/application-pool-identity-as-anonymous-user/)

2. [http://learn.iis.net/page.aspx/624/application-pool-identities/](http://learn.iis.net/page.aspx/624/application-pool-identities/)

###1.2YETKİLENDİRMELERİN AYARLANMASI

Bu bölümde IIS ile farklı katmanlardaki yetkilendirme ayarları bulunmaktadır.

####1.2.1 Global Yetkilendirme Kısıtı Koyun (Not Scored))

####Etkileri

* Level 1 - IIS 8.0

* Level 1 - IIS 8.5

####Tanımı

IIS 7 ile URL yetkilendirme gelmişti ki bu ekstra güvenlik sağlamaktadır. Yetkilendirme kuralları server tarafında, web sitesi tarafında, klasöde (sanal dizinler dahil) ya da dosya seviyesinde tanımlanabilir. İçerideki ana URL yetkilendirmesi gelen tüm isteklere cevap dönmesi şeklindedir.

#####Nedeni

Global yetkilendirme kuralı sayfalardaki hiyerarşik kalıtım ile erişim kısıtı getirir. Eğer erişim kısıtında olan içerik başka bir yere kopyalanır ise yetkilendirme kuralı onunla birlikte devam eder. Bu özellik de mevcut ve gelecekte oluşabilecek kopya veriyi sadece yetkili kişilerin ulaşabilmesine yardımcı olur. Yanlışlıkla girilebilecek olan yetkisiz erişimlerin önüne geçilmesine katkıda bulunur.

####Denetim 

1. IIS Manager'a bağlanın

2. Yetkilendirmenin yapılmış olduğu siteyi ya da uygulamayı seçin

3. Yetkilendirme kurallarını seçin ve doğrulayın.

Bir uygulamayı/ içeriği/ siteyi _Administrators_ grubu hariç erişime kapatmak için web.config dosyasında aşağıdaki değişiklikler yapılmalıdır.

`<configuration>`

`<system.webServer>`

`<security>`

`<authorization>`

`<remove users="*" roles="" verbs="" />`

<add accessType="Allow" roles="administrators" />

</authorization>

</security> 

</system.webServer>

</configuration>``


#####Geliştirme

Server seviyesinde IIS Manger ile URL yetkilendirmesi yapılması için aşağıdakilerin yapılması gerekmektedir.

1. IIS Manager a bağlanın

2. Serverı seçin

3. Yetkilendirme kuralını seçin

4. "Tüm Kullanıcılara İzin Ver" kuralını kaldırın

5. Yeni izin kuralı ekleyi tıklayın

6. İstediğiniz kullanıcılara, gruplara, rollere göre istediğiniz tüm web sitelerine ve uygulamalara yetkilendirmeleri verin

#####Referanslar

1. [http://learn.iis.net/page.aspx/142/understanding-iis-70-url-authorization/](http://learn.iis.net/page.aspx/142/understanding-iis-70-url-authorization/)

2. [http://learn.iis.net/page.aspx/110/changes-between-iis6-and-iis7-security/](http://learn.iis.net/page.aspx/110/changes-between-iis6-and-iis7-security/)


####1.2.2 Hassas Site İçeriklerine Sadece Yetkilendirme Prensiplerine Göre Erişim Yapılabilsin (Not Scored)

####Etkileri

* Level 1 - IIS 8.0

* Level 1 - IIS 8.5

####Tanımı

IIS 8 hem challenge tabanlı hem de login redirection tabanlı yetkilendirmeleri destekler. Challenge tabanlı yetkilendirmelerde (örn: Entegre edilmiş Windows yetkilendirmesi) serverın başlattığı challenge'ı kullanıcının doğru şekilde yanıtlaması gerekmektedir. Login redirection tabanlı yetkilendirmeler (örn: Form tabanlı yetkilendirme) kimlik yetkilendirmesi prensibi ile hareket eder. Bu iki metoddan herhangi biri diğeri ile bağlanamaz.

Public serverlar/ siteler tipik olarak anonim yetkilendirmeye elverişli şekilde ayarlanmışlardır. Bu metod public kullanımlı içerikler için genel hatlarıyla işlevseldir. Ancak public olmayan siteler, uygulamalar ya da izerikler işin içine girdiği zaman daha düzgün bir yetkilendirme mekanizması gerekmektedir. Yetkilendirme kimin siteye, uygulamaya, içeriğe erişme yetkilerinin bulunduğunu doğrulamayı sağlar. IIS 7 varsayılan olarak aşağıdaki yetkilendirme modülleri ile gelir.

* **Anonim yetkilendirme**: Anonim kullanıcıların sitelere/ uygulamalara/ içeriklere girmesine izin verir

* **Integrated Windows Yetkilendirmesi**: Kullanıcıları NTLM ya da Kerberos kullanarak yetkilendirir.Aktif dizine bağlanmak için Kerberos v5 i zorunlu kılar.

* **ASP.NET Impersonation**: ASP.NET uygulamalarının default güvenlik ayarlarından farklı güvenlik contextinde çalıştırılmasını sağlar.

* **Form Tabanlı Yetkilendirm**: Kullanıcnın kullanıcı adı şifre girerek daha büyük veritabanları için yetkilendirilmesini sağlar

* **Temel Yetkilendirme**: Sadece kullanıcı adı şifre ikilisi ile yetikilendirmeyi sağlar

* **Kullanıcı Sertifikası İle Yetkilendirme**: SSL kullanarak kullanıcı sertifikası ile yetkilendirme yapar

* **Digest Authantication**: Erişim isteğinde bulunan kişi için Windows domain controllerı kullanır

Hassas bilgi, gizli veri içerein siteler ya da açık olmayan(non public) web servisleri için kimlik doğrulama tabanlı yetkilendirme sistemlerinin kullanılması tavsiye edilir.

#####Nedeni

Yetkilendirme işlemleri sayesinde yetkisiz kişilerin verilere ya da servislere erişimlerini engeller. Ayrıca bazı durumlarda sisteme verilebilecek olan potansiyel zararların da önüne geçebilir.

####Denetim 

Yetkilendirme işleminden emin olmak için _web.config_ dosyasını açın.Yetkilendirme yapılmasını garantilemek istedğiniz yerin çevresini _<authentication>_ tagları ile çevreleyin. Örnekte bir form  tabanlı yetkilendirme vardır, çerezler herzaman kullanılacaktır ve SSL zorunludurur.

`<system.web>`

`<authentication>`

`<forms cookieless="UseCookies" requireSSL="true" />`

`</authentication>`

`</system.web>`

#####Geliştirme

Yetkilendirme işlemi kullanıcı arayüzü ile, AppCmd.exe dosyası ile, konfigürasyon dosyasını manuel olarak değiştirerek, ya da WMI scriptleri yazılarak yapılabilir. IIS Manger GUI ile hassas verileri için yetkilendirme yapmak için:

1. IIS Mangerı açın ve hassas verilerin neler olduğunu belirleyin

2. Features görünümünde yetkilendirmeyi (Authentication) çift tıklayın

3. Yetkilendirme sayfasında authantication modüle ün açık olduğundan emin olun ayrıca anonim  yetkilendirme de açık olmalıdır.

4. Eğer gerekiyorsa istediğiniz yetkilendirme modülünü seçin ve sonra Actions panelinden aktifleştir tuşuna basın

#####Referanslar

1. [http://learn.iis.net/page.aspx/377/using-aspnet-forms-authentication/rev/1](http://learn.iis.net/page.aspx/377/using-aspnet-forms-authentication/rev/1)

2. [http://learn.iis.net/page.aspx/244/how-to-take-advantage-of-the-iis7-integrated-pipeline/](http://learn.iis.net/page.aspx/244/how-to-take-advantage-of-the-iis7-integrated-pipeline/)

3. [http://technet.microsoft.com/en-us/library/cc733010%28WS.10%29.aspx](http://technet.microsoft.com/en-us/library/cc733010%28WS.10%29.aspx)

4. [http://msdn.microsoft.com/en-us/library/aa480476.aspx](http://msdn.microsoft.com/en-us/library/aa480476.aspx)

####1.2.3 Form Tabanlı Yetkilendirmede SSL Zourunlu Kılın

####Etkileri

* Level 1 - IIS 8.0

* Level 1 - IIS 8.5

####Tanımı

Form tabanlı yetkilendirme yapıldığı sitede server ile kullanıcı arasındaki kimlik iletişimi açık metin olarak gidebilir. Bundan dolayı özellikle public şekilde erişebilir bir site ise SSl ile encrypt olarak iletişim kurulması önemlidir. Form tabanlı yetkilendirme yapan ve public olarak erişilebilen sitelerin her yerinde SSL kullanılması tavsiye edilir.

#####Nedeni

Form tabanlı yetkilendirmede SSL kullanılması login işlemi sırasında kimliklerin gizliliğinin korunması için önemlidir. Kimlik çalınması riskini azaltır.

####Denetim 

Sitede, hassas içerik olan yerde uygulamada SSl'i zorunlu kılmak için _web.config_ dosyasını açın ve _<forms requireSSL="true" />:_ taginin olduğundan emin olun.

`<system.web> `

`<authentication>`

`<forms requireSSL="true" />`

`</authentication>`

`</system.web>`

#####Geliştirme

1. IIS Mangerı açın ve uygun katmanı belirleyin

2. Features görünümünde yetkilendirmeyi çift tıklayın

3. Yetkilendirme sayfasında Forms Authantication'ı seçin

4. Actions panelinde düzenleyi tıklayın

5. Çerez (cookie) ayarları bölümünde Requires SSL checkbox a tıklayın, tamama basın

#####Referanslar

1. [http://technet.microsoft.com/en-us/library/cc771077(WS.10).aspx](http://technet.microsoft.com/en-us/library/cc771077(WS.10).aspx)

####1.2.4 Form Tabanlı Yetkilendirme İçin Çerez Kullanımını Ayarlayın

####Etkileri

* Level 2 - IIS 8.0

* Level 2 - IIS 8.5

####Tanımı

Form tabankı yetkilendirmede çerezlerle ya da URL kullanarak ziyaretçinin oturumunu tanımlamayı sağlayabilir. Çerezlerin kullanılması tavsiye edilir.

#####Nedeni

Çerez kullanımı oturum çalma girişimlerini önlemeye yardımcı olabilir. Oturum bilgisini URL de taşımak Proxy loğlarında, tarama gerçmişinde görülmesine neden olabilir ayrıca _document.location._la yazılacak script ile kullanıcı ulaşabilir.

####Denetim 

Ayarlanacak uygulama için olan _web.config _dosyasını açın. _<forms cookieless="UseCookies" />._ tagının varlığından emin olun.

`<system.web>`

 `<authentication>`

`<forms cookieless="UseCookies" requireSSL="true" timeout="30" />`

 `</authentication> `

`</system.web>`


#####Geliştirme

1. IIS Managerı açın ve Form tabanlı yetkilendirmenin olduğu yere gelin

2.  Features görünümünde yetkilendirmeyi çift tıklayın

3. Yetkilendirme sayfasında Forms Authantication'ı seçin

4. Actions panelinde düzenleyi tıklayın

5. Çerez ayarları bölümünde dropdown modu için çerezleri kullanı seçin.

#####Referanslar

1. [http://technet.microsoft.com/en-us/library/cc732830%28WS.10%29.aspx](http://technet.microsoft.com/en-us/library/cc732830%28WS.10%29.aspx)

####1.2.5 Form Tabanlı Yetkilendirme İçin Çerez Koruma Modunu Açın

####Etkileri

* Level 1 - IIS 8.0

* Level 1 - IIS 8.5

####Tanımı

Çerez koruma modu Form kimlik doğrulamasında çerezlerin verilmesi anlamına gelir. 4 şekilde tanımlanabilir çerez koruma modu vardır. Bunlar:

1. Encryption and validation - Uygulamanın çerezi korumak için veriyi hem şifrelemesi hem de doğrulaması anlamına gelir. Bu seçenek veri doğrulama algoritması (machine keye göre) ve şifreleme için 3-DES kullanır. Bu işlem eğer anahtar yeterli boyuttaysa yapılır

2. None- Hem şifreleme hem de doğrulama kullanılmaz. Bu durumda çerezler sadece oturumla ilgili küçük bilgileri tutar daha düşük güvenlik gereksinimleri ister.

3. Şifreleme - Bu modda çerez sadece şifrelenir. Şifreleme işlemi için 3-DES ya da DES kullanılabilir. Çerez üzerinde veri doğrulaması yapılmaz. Bu durumda çerezler açık metin saldırıları için kullanılabilir.

4. Doğrulama - Şifrelenmiş çerezin yolda değiştirilmediğini göstermeyi sağlar.

Çerez koruma modunun açık olması ve mümkün olduğu kadar şifreleme ve doğrulama modunda olması tavsiye edilir.

#####Nedeni

Çerezi şifreleyip doğrulayarak gizlilik ve bütünlüğü sağlama konusunda önemli bir adım atılır. Oturum çalma saldırısı ve başka biri gibi davranma durumlarının olma riskini azaltır.

####Denetim 

Hangi uygulamada yapacaksanız o uygulamanın _web.config_ dosyasını açın. _<forms protection="All" />._ taginin olduğundan emin olun.

`<system.web> `

`<authentication>`

`<forms cookieless="UseCookies" protection="All" />`

`</authentication>`

`</system.web>`


#####Geliştirme

Çerez koruma modu kullanıcı arayüzü ile, AppCmd.exe dosyası ile, konfigürasyon dosyasını manuel olarak değiştirerek, ya da WMI scriptleri yazılarak yapılabilir. IIS Managerı kullanarak:

1. IIS Managerı açın ve Form tabalı yetkilendirmenin olduğu yere gelin

2.  Features görünümünde yetkilendirmeyi çift tıklayın

3. Yetkilendirme sayfasında Forms Authantication'ı seçin

4. Actions panelinde düzenleyi tıklayın

5. Çerez (cookie) ayarları bölümünden aşağı doğru bakarak güvenlik modunun şifreleme ve doğrulama olarak ayarlandığından emin olun

#####Referanslar

1. [http://technet.microsoft.com/en-us/library/cc731804%28WS.10%29.aspx](http://technet.microsoft.com/en-us/library/cc731804%28WS.10%29.aspx)

####1.2.6 Şifreleme Sağlayıcılarının Kilitlenmesi

####Etkileri

* Level 2 - IIS 8.0
* Level 2 - IIS 8.5

####Tanımı

Şifrelenen şey her ne olursa olsun IIS 8.0 şifreleme işlemleri için _machine.config._ in içinde tanımlı olan _defaultProvider_ı kullanır. IIS WAS _LOCALSYSTEM _in altında çalışır ve uygulama havuzundaki şifrelere erişmesi gerekir. Default olarak _IIS_IUSRS_ grubunun okuma yetkisi vardır. Tavsiye edilen _IIS_IUSRS_ grubunun _iisWasKey_i okuma yetkisinin kaldırılmasıdır.

#####Nedeni

_iisWasKey_in sadece yöneticiler ve _SYSTEM_ taradından erişilebilir olması istenmektedir. Saldırganın buraya girmesi şifreleme anahtarlarına sahip olması anlamına gelir. Okuma haklarının IIS_IUSRS grubundan alınması ile saldırı yüzeyini küçültmüş oluruz ve gizlilik ile sistemin bütünlüğünü koruma altına almış oluruz.

####Denetim 

İzinlerin kaldırılması için

1. HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Cryptography i bulun

2. Kaldırıldığından emin olmak için komut kısmına gelin ve _icacls_ komutunu girin

_icacls_
_%ALLUSERSPROFILE%\Microsoft\Crypto\RSA\MachineKeys\76944fb33636aeddb9590521c2e8815a_<MachineGUID>_

#####Geliştirme

_iisWasKey_e erişim _aspnet_regiis.exe_ komutu ile yapılabilir. Komut aşağıdadır ancak kullanılan .NET versiyonuna göre değişiklik gösterebilir.

`%systemroot%\Microsoft.NET\Framework\\aspnet_regiis.exe -pr iisWasKey IIS_IUSRS`

Eğer 64 bitlik işlemci ise aşağıdakini de çalıştırın

`%systemroot%\Microsoft.NET\Framework64\v2.0.50727\aspnet_regiis.exe -pr iisWasKey IIS_IUSRS`

#####Referanslar

1. [http://learn.iis.net/page.aspx/141/using-encryption-to-protect-passwords/](http://learn.iis.net/page.aspx/141/using-encryption-to-protect-passwords/)

2. [http://support.microsoft.com/kb/977754](http://support.microsoft.com/kb/977754)

####1.2.7 Temel Yetkilendirme İçin SSL in Ayarlanması (Not Scored)

####Etkileri

* Level 1 - IIS 8.0

* Level 1 - IIS 8.5

####Tanımı

Temel yetkilendirme sırasında kimlik bilgileri açık metin olarak gider. Bundan dolayı özellikle public şekilde erişebilir bir site ise SSl ile encrypt olarak iletişim kurulması önemlidir. Temel yetkilendirme yapan ve public olarak erişilebilen sitelerin her yerinde SSL kullanılması tavsiye edilir.

#####Nedeni

Bilgiler açık metin olarak gittiği için art niyetli kişilerle/kodlarla etkileşmeleri kolaydır. SSL kullanılması ile bilgi çalınmas ihtimali zayıflatılır.

####Denetim

SSL zorunlu kılındığında bağlantılar sadece "https://" şeklinde olabilir, siteye "http://" şeklinde girmeyi deneyin.Eğer düzgün çalışıyorsa 403.4-Forbidden error dönmesi gerekir.

#####Geliştirme

Temel yetkilendirmeyi SSL ile yapmak için

1. IIS Managerı açın

2. Bağlantılar (Connections) kısmının sol tarafından işlem yapmak istedğiniz serverı seçin

3. Önce expand server yapın, sonra expand sites yapın ve işlem yapmak istedğiniz siteyi seçin

4. Actions panalinde bindingsi tıklayın, site bindings diyalog kutusu gelecek

5. Eğer HTTPS bağlantıları açık ise, "kapat"ı tıklayın ve "SSL gereklidir" yazısını görün

6. Eğer HTTPS bağlantıları açık değil ise aşağıdaki adımları uygulayın

HTTPS bağlantısı eklemek için 

1. Site bağlantıları diyalog kısmında ekle yi tıklayın.

2. Type ın altında httpsi seçin

3. SSL sertifikasının altından SSL sertifikasını seçin

4. Tamamı tıklayın ve kapatın


SSLi zorunlu kılmak için

1. Features görünümünden SSL ayarlarına çift tıklayın

2. Require SSL ve require 128-bit SSLi seçin

3. Actions panelinden Onaylayı tıklayın

#####Referanslar

1. [http://technet.microsoft.com/en-us/library/dd378853%28WS.10%29.aspx](http://technet.microsoft.com/en-us/library/dd378853%28WS.10%29.aspx)

####1.2.8 passwordFormat Bilgilerinin Açık Olmadığından Emin Olun

####Etkileri

* Level 1 - IIS 8.0

* Level 1 - IIS 8.5

####Tanımı

authentication elementine ait <creedentials> elementi IIS Manager kullanıcı hesaplarında opsiyonel isim ve şifre tanımlanabilmesini sağlıyor. Form tabanlı yetkilendirmede bunlar aynı zamanda kişilerin tanımlanmalırında da kullanılıyor. IIS Manager kullanıcıları eğer yönetici haklarına erişebilirlerse sitelerin ve uygulamaların yönetim arayüzlerine de erişebiliyorlar._passwordFormat_ ın _Clear_ dışında birşey yapılması önerilir (örn SHA1 MD5).

#####Nedeni

Yetkilendirme kimlikleri çalınmalara karşı herzaman korunmalıdır.

####Denetim 

Ayarlanacak uygulamanın config dosyasını açın, _credentials element_ in görünmediğinden emin olun.


`<configuration>`

 `<system.web>`

 `<authentication mode="Forms"> `

    `<forms name="SampleApp" loginUrl="/login.aspx">`

`<credentials passwordFormat="SHA1">`

 `<user`

   `name="UserName1" `

   `password="SHA1EncryptedPassword1"/>`

`<user `

`name="UserName2" `

`password="SHA1EncryptedPassword2"/>`

 `</credentials> `

`</forms> `

`</authentication>`

 `</system.web>`

 `</configuration>`

#####Geliştirme

Yetkilendirme modu; _machine.config_, root seviyesinde _web.config_ ya da  uygulama seviyesinde _web.config_ dosyaları altından düzenlenebilir.

1. Bilgilerin tutulduğu dosyayı açın

2. credentials elementini bulun

3. Eğer görünüyorsa passwordFormat ın "Clear" olarak tanımlanmadığından emin olun

4. Şifre formatını SHA1 ya da MD5 olarak değiştirin

#####Referanslar

1. [http://msdn.microsoft.com/en-us/library/e01fc50a.aspx](http://msdn.microsoft.com/en-us/library/e01fc50a.aspx)

2. [http://www.iis.net/ConfigReference/system.webServer/management/authentication/credentials](http://www.iis.net/ConfigReference/system.webServer/management/authentication/credentials)

3. [http://msdn.microsoft.com/en-us/library/bb422401%28VS.90%29.aspx](http://msdn.microsoft.com/en-us/library/bb422401%28VS.90%29.aspx)

####1.2.9 Kimliklerin Konigürasyon Dosyaları İçinde Olmadığından Emin Olun

####Etkileri

* Level 2 - IIS 8.0

* Level 2 - IIS 8.5

####Tanımı

authentication elementine ait <creedentials> elementi IIS Manager kullanıcı hesaplarında opsiyonel isim ve şifre tanımlanabilmesini sağlıyor. Form tabanlı yetkilendirmede bunlar aynı zamanda kişilerin tanımlanmalırında da kullanılıyor. IIS Manager kullanıcıları eğer yönetici haklarına erişebilirlerse sitelerin ve uygulamaların yönetim arayüzlerine de erişebiliyorlar._passwordFormat_ ın _Clear_ dışında birşey yapılması önerilir (örn SHA1 MD5).

#####Nedeni

Yetkilendirme kimlikleri çalınmalara karşı herzaman korunma altına alınmalıdır. Güvenlik nedenlerinden ötürü kullanıcı kimliklerinin IIS konfigürasyon dosyalarının içinde olmaması tavsiye edilir.

####Denetim 

Ayarlamak istediğiniz uygulamanın konfigürasyon dosyasını açın ve _credentials element_ in görülmediğinden emin olun.

<configuration>

<system.web>

<authentication mode="Forms">

<forms name="SampleApp" loginUrl="/login.aspx"> 

</forms>

</authentication>

</system.web>

</configuration>

#####Geliştirme

Yetkilendirme modu; _machine.config_, root seviyesinde _web.config_ ya da  uygulama seviyesinde _web.config_ dosyaları altından düzenlenebilir.

1. Kimliklerin tutulduğu dosyayı açın

2. credentials elementini bulun
3. Eğer görünüyorsa sectionı kaldırın

[http://msdn.microsoft.com/en-us/library/bb422401%28VS.90%29.aspx](http://msdn.microsoft.com/en-us/library/bb422401%28VS.90%29.aspx)

###1.3 ASP.NET AYARLARI

####1.3.1 Dağıtım Yöntemini Retail Olarak Ayarlayın 

####Etkileri

* Level 1 - IIS 8.0

* Level 1 - IIS 8.5

####Tanımı

deployment retail anahtarları IIS sunucuları tarafından kullanılmak üzere tasarlanmışlardır. Bu anahtarla uygulamalar olabilecek en iyi performans ile çalışır, güvenlik konusunda soru işaretleri oluşturabilecek bilgi kaçaklarını en aza indirir, son kullanıcılara ayrıntılı hata mesajlarını görüntülemeyi devre dışı bırakır. Genellikle anahtarlar ve seçenekler geliştirici odaklıdır; başarısız istek izleme ve hata ayıklama işlemleri aktif olarak geliştirildiği sırada yapılır. Tüm ürün serverlarının retail olarak ayarlanması tavsiye edilir.

#####Nedeni

IIS sunucularından ortaya çıkabilecek hayati sistem kaçaklarının önüne geçilmesini sağlar. 

####Denetim 

machine.config dosyasını açın ve _<deployment retail="true" />_ olduğundan emin olun ve buna IIS yeniden başlatıldıktan sonra birdaha bakın.

`<system.web>`

`<deployment retail="true" />`

`</system.web>`

#####Geliştirme

1. machine.config dosyasını açın (dosyanın yeri 32 bit %windir%\Microsoft.NET\Framework\<framework_version>\CONFIG   64 bit  %windir%\Microsoft.NET\Framework64\<framework_version>\CONFIG)

2.`<system.web> alanına <deployment retail="true" />` satırını ekleyin

#####Referanslar

1. [http://msdn.microsoft.com/en-US/library/ms228298%28VS.80%29.aspx](http://msdn.microsoft.com/en-US/library/ms228298%28VS.80%29.aspx)

####1.3.2 Hata Ayıklamayı Kapatın

####Etkileri

* Level 2 - IIS 8.0

* Level 2 - IIS 8.5

####Tanımı

Geliştiriciler genellikle ASP.NET geliştirmeleri sırasında debug modeu açık bırakırlar. Bu onların işini kolaylaştırır ancak compile debug lar son kullanıcılara gidebilir böyle bir açık bırakma durumunda ki bu da art niyetli kişilerin uygulama hakkında bilgi edinebilmesinin önünü açar.

Bu derinlemesine defans anlayışından yola çıkılan bir tavsiyedir. Aslında machine.config in altındaki <deployment retail="true" /> işlemi yapıldığı zaman tüm debug ayarlarını ezmesi beklenir ancak bunun yanı sıra yine de debugging in kapalı olması tavsiye edilir.

#####Nedeni

<compilation debug> u false yapmak uygulama hakkında önemli olabilecek bilgilerin yanlış ellere geçmesinin önüne geçer.

####Denetim 

İşlemi uygulayacağınız uygulamanın web.config dosyasını açın <compilation debug> kısmına bakın ve false olduğundan emin olun

<configuration>

<system.web>

<compilation debug="false" />

</system.web>

</configuration>

#####Geliştirme

Kullanıcı arayüzü ile şu şekilde yapılabilir.

1. IIS managerı açın ve ayarlayacağınız uygulama,server, siteyi bulun

2. Özellikler (Features) görünümünde .NET compile kısmına çift tıklayın

3. Compaliation sayfası Behavior sectionunda Debug alanının "False" olarak ayarlandığından emin olun

4. Actions panelinden onayala yı tıklayın

compilation debug anahtarı IIS Manager GUI ile ayarlanmadıysa ya da web.config dosyasına daha önce el ile eklenmediyse  web.config dosyasının içinde görülemez.

#####Referanslar

1.[http://technet.microsoft.com/en-us/library/cc725812%28WS.10%29.aspx](http://technet.microsoft.com/en-us/library/cc725812%28WS.10%29.aspx)

####1.3.3 Custom Hata Mesajlarının Kapalı Olmadığından Emin Olun

####Etkileri

* Level 2 - IIS 8.0

* Level 2 - IIS 8.5

####Tanımı

ASP.NET uygulamasında bir hata olduğunda ve HTTP/1.x 500 Internal Server hatası verdiğinde ya da ayarlamalar yüzünden sayfa kullanıcıya gösterilmediğinde hata mesajı oluşturulur. Yöneticiler hata mesajlarının gösterilip gösterilmeyeceğini, sadece localhosttakiler görebilir ya da daha detaylı mesaj görebilir gibi olasılıkları seçebilirler. web.config dosyasının içindeki _<customErrors>_ üç farklı modda olabilir.

1. **On**: Custom hataların açık olduğunu gösterir. defaultRedirect özelleştirilmemiş ise kullanıcı genel hatayı görür. Custom hatalar hem uzaktaki kullanıcıya hem de localhost a gösterilir.

2. **Off**: Custom hataların kapalı olduğunu gösterir. Detaylı ASP.NET hataları hem uzaktaki kullanıcıya hem de localhost a gösterilir.

3. **RemoteOnly**: Custom hataların sadece uzaktaki kullanıcıya gösterildiğini belirtir. Detaylı ASP.NET hataları localhost a gösterilir varsayılan olarak bu durum vardır. 

Bu derinlemesine defans anlayışından yola çıkılan bir tavsiyedir. Aslında machine.config in altındaki <deployment retail="true" /> işlemi yapıldığı zaman customErrors un Off olmasını ezer. Tavsiye edilen customErrors un On ya da RemoteOnly olmasıdır.

#####Nedeni

_customErrors_ On ya da RemoteOnly olduğunda dışarıya detaylı bilgi çıkartmaz. customErrors un off olmadığından emin olunması art niyetli kişilerin uygulama hataları ve server ayarları konusunda detaylı bilgi elde etmelerinin ihtimalini azaltır.

####Denetim

Hangi site/uygulama/server için yapılacaksa onun web.config dosyasını açın ve <customErrors mode="RemoteOnly" /> ya da <customErrors mode="On" /> tagını tanımlayın.

#####Geliştirme

customErrors server, site ya da uygulamaya ayarlanabilir. Bu ayarlamalar IIS Manager GUI, AppCmd.exe komutları,   konfigürasyon dosyasını manuel olarak değiştirerek, ya da WMI scriptleri yazılarak yapılabilir.IIS Manager GUI de şu şekilde yapılır.

1. IIS Manager GUI yi açın ve işlem yapacağınız siteyi bulun

2. Özellikler (Features)görünümünde .NET hata sayfaları ikonunu bulun ve çift tıklayın

3. Actions panalinde özellikler (Features)ayarına gelin düzenleye tıklayın

4. Mod ayarları kısmında On ya da Remote Only seçeneğini seçin

5. Tamamı tıklayın

#####Referanslar

1. [http://msdn.microsoft.com/en-us/library/h0hfz6fc.aspx](http://msdn.microsoft.com/en-us/library/h0hfz6fc.aspx)

2. [http://technet.microsoft.com/en-us/library/dd569096%28WS.10%29.aspx](http://technet.microsoft.com/en-us/library/dd569096%28WS.10%29.aspx)


####1.3.4 ASP.NET Yığın İzleme Kapatılmalı

####Etkileri

* Level 2 - IIS 8.0

* Level 2 - IIS 8.5

####Tanımı

_trace_ elementi ASP.NET kodunda sonuçşarın nasıl bir araya getirildiğini, depolandığını ve gösterildiğini ayarlar. Tracing aktif hale getirildiğinde sayfaların hepsi uygulama loğlarına düşecek şekilde trace mesajları oluşturmaya çalışacaklardır.

Bu derinlemesine defans anlayışından yola çıkılan bir tavsiyedir. Aslında machine.config in altındaki <deployment retail="true" /> işlemi yapıldığı zaman tüm trace ayarlarını ezmesi beklenir ancak bunun yanı sıra yine de ASP.NET stack tracingin kapalı olması tavsiye edilir.

#####Nedeni

Aktif web sitelerinde tracin kapalı olması gerekmektedir çünkü açık olması halinde hassas konfigürasyonları ve detaylı yığıt izlerini sayfayı görüntüleyene gösterir. Eğer lazımsa trace bilgilerini almak için _localOnly_ attribute'ü true olarak ayarlanabilir ve bununla sadece localhost görebilir.

####Denetim 

web.config dosyasından şu şekilde emin olabilirsiniz.

`<configuration>`

`<system.web>`
 
`<trace enabled=true>`

`</system.web>`

`</configuration>`

Birkaç farklı yerde yapılabilir.

1. Machine.config 

2. Root seviyesinde web.config 

3. Uygulama seviyesinde web.config

4. Sanal ya da fiziklsel directoryde web.config

#####Geliştirme

machine.config. altında <deployment retail=true /> olduğundan emin olun 

**Tüm sayfalarda teker teker kaldırmak için**

` Trace=true`

**Tüm uygulamalarda**

`<configuration>`

`<system.web>`

`<trace enabled=true>`

`</system.web>`

`</configuration>`

Varsayılan olarak traceing kapalıdır

#####Referanslar

1. [http://msdn.microsoft.com/en-us/library/94c55d08%28v=vs.100%29.aspx](http://msdn.microsoft.com/en-us/library/94c55d08%28v=vs.100%29.aspx)

2. [http://msdn.microsoft.com/en-us/library/0x5wc973%28v=vs.100%29.aspx](http://msdn.microsoft.com/en-us/library/0x5wc973%28v=vs.100%29.aspx)

####1.3.5 Oturum Durumları İçin Çerez Modunu Kullanın

####Etkileri

* Level 2 - IIS 8.0

* Level 2 - IIS 8.5

####Tanımı

Oturum çerezi kullanıcının o anki oturumu bilgisi ile alakalıdır ve oturum devam ettiği sürece durur. Kullanıcı ve server arasında olan tüm isteklerde HTTP başlığı içinde gider.

Oturum bilgisi aynı zamanda URL içinde de tutulabilir ancak bu durum oturum çalma gibi güvenlik zafiyetlerini destekler. Web uygulamalarında oturum çalmaya karşı tavsiye edilen session tokenlar için çerezlerin kullanılmasıdır. Bunun ayarlanabilmesi _cookieless_ attributenun sessionState nodundan _UseCookies _ ya da _False_ yapılmasıdır. Bu işlem ile URl de tutulmasının önüne geçilmiş olunur. Tavsiye edilenoturum bilgisinin _UseCookies _ olmasıdır.

#####Nedeni

Çerezlerin kullanılması oturum çalınmasının ihtimalini azaltır. Oturum bilgisinin URL e taşınması oturum IDlerinin Proxy kayıtlarında görünmesine yol açar ve kullanıcıların _document.location_ ile script yazmasıyla kullanıcılar bunlara erişebilir.

####Denetim 

Hangi uygulama/ site için yapacaksanız onun web.config dosyasını bulun _sessionState_ taginin cookies olarak ayarlandığından emin olun.

`<system.web>`

 `<sessionState cookieless="UseCookies" />`

 `</system.web>`

#####Geliştirme

SessionState i UseCookies olarak; IIS Manager GUI ile, komut satırında AppCmd.exe ile, direkt olarak konfigürasyon dosyalarının düzenlenmesi ile ya da WMI script yazarak yapılabilir. IIS Manager GUI de şu şekilde yapılır.

1. IIS Manager GUI yi açın düzenlemek istediğiniz server, site ya da uygulamayı bulun.

2. Özellikler (Features)görünümünde oturum bilgisi ikonunu tıklayın

3. Çerez (cookie) ayarları kısmında, çerezleri kullanı tıklayın

4. Actions panelinde onaylayı tıklayın

AppCmd.exe kullanarak;

`%windir%\system32\inetsrv\appcmd set config /commit:WEBROOT /section:sessionState /cookieless:UseCookies /cookieName:ASP.NET_SessionID /timeout:20`

Bu işlemi roottaki web.config dosyasında da yapmanız gerekmektedir.

#####Referanslar

1. http://technet.microsoft.com/en-us/library/cc770672%28WS.10%29.aspx[http://technet.microsoft.com/en-us/library/cc770672%28WS.10%29.aspx](http://technet.microsoft.com/en-us/library/cc770672%28WS.10%29.aspx)

2. [http://msdn.microsoft.com/en-us/library/h6bb9cz9%28VS.71%29.aspx](http://msdn.microsoft.com/en-us/library/h6bb9cz9%28VS.71%29.aspx)

####1.3.6 Çerezlerin HttpOnly Attribute İle Ayarlandığından Emin Olun

####Etkileri

* Level 2 - IIS 8.0

* Level 2 - IIS 8.5

####Tanımı

Eğer bu yapılırsa HttpOnly bayrağı işaretlenmiş durumdadır ve bu bayrak işaretli ise çerez kullanıcı tarafından script ile ulaşılamaz. httpOnlyCookies attributeunun "true" olarak ayarlanması tavsiye edilmektedir.

#####Nedeni

Eper çerezler HttpOnly bayrağı işaretlenmiş olurlarsa ise çerez kullanıcının tarayıcısı tarafından script ile ulaşılamaz. Bu da (Çapraz Site Betiklemesi) XSS saldırılarına karşı koruma getirir ve olma ihtimalini azaltır.

####Denetim 

Hangi uygulama için yapılacaksa o uygulamanın web.config dosyasını açın._httpOnlyCookies_ attribute'u "true" olarak ayarlanmış olmalıdır.

_<httpCookies httpOnlyCookies="true" />._

#####Geliştirme

1. Uygulamanın web.config dosyasını açın

2. system.web in altına httpCookies httpOnlyCookies=true tagini ekleyin

`<configuration>`

`<system.web>`

`<httpCookies httpOnlyCookies="true" />`

`</system.web>`

`</configuration>`


NOT: İnternet Explorerın sadece güncel sürümleri bu bayrağı tanımlayabiliyor, onun dışında sıradan çerez olarak algılıyor.

#####Referanslar

1. [http://authors.aspalliance.com/aspxtreme/aspnet/syntax/httpCookies.aspx](http://authors.aspalliance.com/aspxtreme/aspnet/syntax/httpCookies.aspx)

2. [http://www.asp101.com/tips/index.asp?id=160](http://www.asp101.com/tips/index.asp?id=160)

3. [https://tools.ietf.org/wg/httpstate/charters](https://tools.ietf.org/wg/httpstate/charters)

####1.3.7 MachineKey Onaylama Metodunu Aktifleştirin - Net 3.5

####Etkileri

* Level 1 - IIS 8.0

* Level 1 - IIS 8.5

####Tanımı

machineKey elementi ASP.NET in kullandığı algoritmaları ve şifreleri belirtir.Uygulamayı kullanabilenler için Üyelik, roller, gruplar Form tabanlı yekilendirme ve anonim kimliklendirmeler için değişik hash ve şifreleme algoritmaları kullanır.

Aşağıdaki modlar kullanılabilir:

* **Advanced Encryption Standard (AES)** : Implement etmesi kolaydır, düşük hafıza alanı isterler.128, 192 ve 256 bitlik anahtar uzunlukları vardır.

* **Message Digest 5 (MD5)** : Dijital imzalar için kullanılırlar.Orjinal verideki mesajları 128 bite düşürürler.

* **Secure Hash Algorithm (SHA1)** : MD5e göre daha güvenli olarak kabul deilir bunun nedeni mesaj boyutlarını 160 bite düşürürler.

* **Triple Data Encryption Standard (TripleDES)** : Data Encryption Standard (DES) in bir türüdür. Normal DES den 3 kat daha yavaştır ancak anahtar uzunluğu 192 bit olduğu için daha güvenli kabul edilir. Eğer ilk önceliğiniz performans değil ise 3DES i düşünebilirsiniz.

AES ya da SHA1 kullanılması tavsiye edilir

#####Nedeni

Bu ayarı AES ile yapmak gizlilik ve bütünlüğü sağlatır. Doğrulama özelliğini destekleyen en güçlü encryption algoritması AES dir. SHA1 i kullanmak bütünlüğü garantilemenizi sağlayacaktır. Doğrulama özelliğini destekleyen en güçlü özetleme algoritması AES dir.

####Denetim 

Machine Key encryption metodunu IIS Manager kullanarak doğrulamak için:

1. IIS Managerı açın ve yapmak istedğiniz yere gelin (WEBROOT ya da bu örnekteki gibi server...)

2. Özellikler (Features) görünümünden Machine Keyi çift tıklayın

3. Machine Key sayfasında Şifreleme metodu (Encryption method) kısmında SHA1 i seçin

#####Geliştirme

IIS Manager GUI ile, komut satırında AppCmd.exe ile, direkt olarak konfigürasyon dosyalarının düzenlenmesi ile ya da WMI script yazarak yapılabilir. appcmd.exe komutu ile aşağıdaki gibi yapılabilir.

`%systemroot%\system32\inetsrv\appcmd set config /commit:WEBROOT /section:machineKey /validation:SHA1 `

#####Referanslar

1. [http://technet.microsoft.com/en-us/library/cc772271%28WS.10%29.aspx](http://technet.microsoft.com/en-us/library/cc772271%28WS.10%29.aspx)

2. [http://technet.microsoft.com/en-us/library/cc772287%28WS.10%29.aspx](http://technet.microsoft.com/en-us/library/cc772287%28WS.10%29.aspx)

####1.3.8MachineKey Onaylama Metodunu Aktifleştirin - Net 4.5

####Etkileri

* Level 1 - IIS 8.0

* Level 1 - IIS 8.5

####Tanımı

machineKey elementi ASP.NET in kullandığı algoritmaları ve şifreleri belirtir.Uygulamayı kullanabilenler için Üyelik, roller, gruplar Form yetkilendirme ve anonim kimliklendirmeler için değişik hash ve şifreleme algoritmaları kullanır.

Aşağıdaki modlar kullanılabilir:

* **Advanced Encryption Standard (AES)** : Implement etmesi kolaydır, düşük hafıza alanı isterler.128, 192 ve 256 bitlik anahtar uzunlukları vardır.

* **Message Digest 5 (MD5)** : Dijital imzalar için kullanılırlar.Orjinal verideki mesajları 128 bite düşürürler.

* **Secure Hash Algorithm (SHA1)** : MD5e göre daha güvenli olarak kabul deilir bunun nedeni mesaj boyutlarını 160 bite düşürürler.

* **Triple Data Encryption Standard (TripleDES)** : Data Encryption Standard (DES) in bir türüdür. Normal DES den 3 kat daha yavaştır ancak anahtar uzunluğu 192 bit olduğu için daha güvenli kabul edilir. Eğer ilk önceliğiniz performans değil ise 3DES i düşünebilirsiniz.

* **Secure Hash Algorithm (SHA-2)** :Aynı aieden benzer 2 özet algoritmalarıdır ancak blok genişlikleri farklıdır. SHA256 32 bit Word kullanırken SHA512  64-bit words kullanır.

SHA2 metodlarının kullanılması tavsiye edilir.

#####Nedeni

Doğrulama özelliğini destekleyen en güçlü özetleme algoritması SHA-2 dir onun için Net 4.5. de doğrulama metodu olarak kullanılmalıdır.

####Denetim 

Machine Key encryption metodunu IIS Manager kullanarak doğrulamak için:

1. IIS Managerı açın ve yapmak istedğiniz yere gelin (WEBROOT ya da bu örnekteki gibi server...)

2. Özellikler (Features) görünümünden Machine Keyi çift tıklayın

3. Machine Key sayfasında Şifreleme metodu kısmında MACSHA256 yı seçin


#####Geliştirme

IIS Manager GUI ile, komut satırında AppCmd.exe ile, direkt olarak konfigürasyon dosyalarının düzenlenmesi ile ya da WMI script yazarak yapılabilir. appcmd.exe komutu ile aşağıdaki gibi yapılabilir.

`%systemroot%\system32\inetsrv\appcmd set config /commit:WEBROOT /section:machineKey /validation:HMACSHA256`

#####Referanslar

1. [http://www.iis.net/learn/get-started/whats-new-in-iis-8/iis-80-aspnet-configuration-management](http://www.iis.net/learn/get-started/whats-new-in-iis-8/iis-80-aspnet-configuration-management)

####1.3.9 Global .NET Güvenilirlik Seviyesini Uygulayın (Not Scored)

####Etkileri

* Level 1 - IIS 8.0

* Level 1 - IIS 8.5

####Tanımı

.NET 2.0 dan sonraki versiyonlar bu özelliği desteklememektedir. 

Uygulamaların güvenilirlik seviyeleri ASP.NET code access security (CAS) politikaları tarafından garanti altına alınmıştır. CAS güvenilirlik seviyelerini Tam güven ve Kısmi güven olmak üzere iki katagoriye ayırmıştır. Tam güven seviyesindeki uygulamalar serverdaki tüm kısıtlı operasyon kaynaklarına erişebilirler. Kısmı güvene sahip olanlar seviye seviye erişebilirler.

TrustSection alanındaki güvenlik seviyeleri:

**Tam** : ASP.NET uygulamasının tüm kısıtlı alanlara erişim yetkisi vardır. Tüm yetkilendirm işlemleri desteklenmektedir.

**Yüksek** : Aşağıdaki işlemleri yapamazlar

* Unmanage edilmemiş kodları çağırmak

* Servis verilen bileşenleri çağırmak

* Olay kaydı oluşturmak

* Microsoft Windows Message Queuing mesajlarına erişmek

* ODBC, OLD DB, or Oracle veri kaynaklarına erişme

**Orta** : Yükeseğe ek olarak aşağıdakileri de yapamaz

* Uygulama dizini haricindeki dosyalara erişmek

* Registrye erişmek

**Düşük** : Ortaya ek olarak aşağıdakileri de yapamaz

* Dosya sistemine yazma

* Kaynakların izinlerini genişletmek için System.Security.CodeAccessPermission.Assert metodunu çağıramaz

**Minimal** : En düşük güvenilirlik seviyesidir Uygulamanın sadece execute izni vardır.

Güvenilirlik seviyesinin orta ya da daha altı olarak ayarlanması tavsiye edilir

#####Nedeni

Güvenilirlik seviyesini minimalde tutmak uygulamanın kötücül kullanımı olabilmesi durumunda sisteme vereceği zararı minimuma indirir.

####Denetim 

Güvenilirlik ayarlarını IIS Manager ile ayarlamak için 

1. IIS Managerı açın ve seviyesini belirleyeceğiniz şeyi seçin (Bu örnekte server)

2. Özellikler (Features) görünümünde .NET Trust Levels e tıklayın

3..NET Trust Levels sayfasında, Güvenilirlik seviyesi alanında _Medium (web_mediumtrust.config)_ olduğunu görün

#####Geliştirme

IIS Manager GUI ile, komut satırında AppCmd.exe ile, direkt olarak konfigürasyon dosyalarının düzenlenmesi ile ya da WMI script yazarak yapılabilir. Güvenilirlik seviyesini orta olarak ayarlamak için AppCmd.exe komutu:

`%systemroot%\system32\inetsrv\appcmd set config /commit:WEBROOT /section:trust /level:Medium`

#####Referanslar

1. [http://technet.microsoft.com/en-us/library/cc772237(WS.10).aspx](http://technet.microsoft.com/en-us/library/cc772237(WS.10).aspx)

2. [http://msdn.microsoft.com/en-us/library/ms691448%28VS.90%29.aspx](http://msdn.microsoft.com/en-us/library/ms691448%28VS.90%29.aspx)

3. Professional IIS 7 by Ken Schaefer, Jeff Cochran, Scott Forsyth, Rob Baugh, Mike Everest, Dennis Glendenning

4. [http://support.microsoft.com/kb/2698981](http://support.microsoft.com/kb/2698981)

####1.3.10 HTTP Uzaktan Detaylı Hata Gösterimini Gizleyin

####Etkileri

* Level 1 - IIS 8.0

* Level 1 - IIS 8.5

####Tanımı

Web sitelerindeki hata sayfaları site geliştirilmesi ya da test edilmesi sırasında yakalayıp düzeltmek için ayarlanır. Yetkisiz kullanıcıların bu özel bilgileri görmemesi için bu sayfaların uzaktan erişim yapan kullanıcılardan gizlenmesi lazım. Bu ayarlar web siteleri için _errorMode_ attributeunun altında değiştirilebilir. _errorMode _attribute u varsayılan olarak _Web.config_ dosyasının içinde ayarlanmıştır. Custom hataların gizlenmesi önerilmektedir.

#####Nedeni

Hata mesajlarının içinde uygulamanın işlevini nasıl yaptığı bilgilerini barındırabilir ve bu da atak vektörlerinin önünü açar. Bu mesajların uzaktan gösterilmemesi, art niyetli kişilerin uygulama zayıflıklarını görmelerinin önüne geçer.

####Denetim 

web.config dosyasını açın ve _errorMode_ un _DetailedLocalOnly_ ya da _Custom_ olduğundan emin olun


`<system.web>`

`<system.webServer>`

`<httpErrors errorMode="DetailedLocalOnly">`

`</httpErrors>`

`</system.webServer>`

`</system.web>`

#####Geliştirme

Bir web sitesi için IIS Manager kullanarak şu şekilde değiştirilir.

1. IIS Managerı açın ve yönetimsel ayrıcalıklara gelin

2. Bağlantılar (Connections) panelinin sol kısmında, expand server yapın sonra expand sites folder yapın

3. Ayarlamak istediğiniz web sitesi ya da uygulamayı seçin

4. Özellikler (Features) görünümünde hata sayfalarını seçin

5. Actions panelinden özellikleri seçin

6. Hata sayfalarını düzenle de hata cevapları kısmında Custom error pages ya da Detailed errors for local requests and custom error pages for remote requests i seçin

7. Tamamı tıklayın

#####Referanslar

1. [http://technet.microsoft.com/en-us/library/dd391900%28WS.10%29.aspx](http://technet.microsoft.com/en-us/library/dd391900%28WS.10%29.aspx)

2. [http://www.iis.net/configreference/system.webserver/httperrors](http://www.iis.net/configreference/system.webserver/httperrors)

###1.4 İstek Filtreleme Ve Diğer Ayarlamalar

Sorgu filtreleme sayesinde kurallar ile serverlar, web siteleri ya da uygulamalar gelen istekleri kabul edebiliyor ya da red edebiliyorlar.

####1.4.1 maxAllowedContentLength Filtrsini Etkinleştirin (Not Scored)

####Etkileri

* Level 2 - IIS 8.0

* Level 2 - IIS 8.5

####Tanımı

maxAllowedContentLength filtresi kullanıcının servera yapacağı http isteğinde bytelarla çlçülen bir boyut kısıtı koymayı sağlar. Server, web sitesi, uygulama için uygun olan maksimum değerin kısıtlanması tavsiye edilir.

#####Nedeni

Bu şekilde bir kısıta gitmek web servisinin ya da uygulamanın erişilebilirliğinin devam etmesine yardımcı olur. Ayrıca Buffer doldurma saldırılarına karşı da bir tedbir sağlar.

####Denetim 

Eğer belirtilen değer aşılırsa IIS 404.13 statü kodunu döndürür.

Değeri değiştirmek için nerede uygulamak istiyorsanız o uygulamanın/serverın/ web sitesinin web.config dosyasını açın. _maxAllowedContentLength_ için değer atandığından emin olun. Bu örnekte maksimum olarak 28.6MB atanmıştır.

`<configuration>`

`<system.webServer>`

`<security>`

`<requestFiltering>`

`<requestLimits`

`maxAllowedContentLength="30000000" />`

`</requestFiltering>`

`</security>`

`</system.webServer>`

`</configuration>`

#####Geliştirme

MaxAllowedContentLength istek filtresi IIS Manager GUI ile, komut satırında AppCmd.exe ile, direkt olarak konfigürasyon dosyalarının düzenlenmesi ile ya da WMI script yazarak yapılabilir. IIS Manager GUI ile aşağıdaki gibi yapılır.

1. IIS Managerı açın

2. Bağlantılar (Connections) panalinde ayarı yapmak istediğiniz server/uygulama/ web sitesini seçin.

3. Ana sayfa panalinde Request Filtering kısmına gelin

4. Actions panalinden özellikleri düzenleyi seçin

5. İstek limiti kısmında byte olarak yazın (örn 30000000 yazın yaklaşık olarak 28.6MB)

#####Referanslar

1. [http://www.iis.net/ConfigReference/system.webServer/security/requestFiltering/requestLimits](http://www.iis.net/ConfigReference/system.webServer/security/requestFiltering/requestLimits)

2. [http://learn.iis.net/page.aspx/143/use-request-filtering/](http://learn.iis.net/page.aspx/143/use-request-filtering/)

###1.4.2 maxURL İstek Filtresini Ayarlayın

####Etkileri

* Level 2 - IIS 8.0

* Level 2 - IIS 8.5

####Tanımı

maxURL attributeu IIS in kabul edeceği URl içindeki maksimum lengthi belirler (Byte biçiminde). Yöneticilerin hangi boyutu kabul edeceğini belirlemelerini sağlar. URL lengthine limit konulması tavsiye edilir.

#####Nedeni

Bu işlemin düzgün bir şekilde yapılması sistemin erişilebilirliğini arttırır.

####Denetim 

Eğer URL boyutundan dolayı istek kötü istek olarak algılanırsa IIS 404.14 HTTP status döner.

Manuel olarak bu filtre aşağıdaki gibi uygulanır.

`<configuration> `

`<system.webServer> `

`<security>`

`<requestFiltering>`

`<requestLimits maxURL="4096" /> `

`</requestFiltering> `

`</security> `

`</system.webServer>`

`<configuration>`

#####Geliştirme

MaxURL istek filtresi IIS Manager GUI ile, komut satırında AppCmd.exe ile, direkt olarak konfigürasyon dosyalarının düzenlenmesi ile ya da WMI script yazarak yapılabilir. IIS Manager GUI ile:

1. IIS Managerı açın

2. Bağlantılar (Connections) panalinde ayarı yapmak istediğiniz server/uygulama/ web sitesini seçin.

3. Ana sayfa panalinde Request Filtering kısmına gelin

4. Actions panalinden özellikleri düzenleyi seçin

5. Request Limits sectionda, maximum URL uzunluğu olan yerde byte ı belirtin

#####Referanslar

1. [http://www.iis.net/ConfigReference/system.webServer/security/requestFiltering/requestLimits](http://www.iis.net/ConfigReference/system.webServer/security/requestFiltering/requestLimits)

2. [http://learn.iis.net/page.aspx/143/use-request-filtering/](http://learn.iis.net/page.aspx/143/use-request-filtering/)

###1.4.3 MaxQueryString İstek Filtresini Ayarlayın

####Etkileri

* Level 2 - IIS 8.0

* Level 2 - IIS 8.5

####Tanımı

MaxQueryString isteği web siteleri ve uygulamalar için gelecek querylerin büyüklüğünü sınırlandırır. Kuyruk dizisinde kabul edilebilinir büyüklükte olacak şekilde ayarlanması tavsiye edilir.

#####Nedeni

Bu ayarın düzgün yapılması ile uygulama havuzu hataları gibi istenmeyen uygulama hatalrının azaltılması sağlanır.

####Denetim 

Eğer maxQueryString boyutundan dolayı istek kötü istek olarak algılanırsa IIS 404.15 HTTP status döner.

Manuel olarak bu filtre aşağıdaki gibi uygulanır.

`<configuration> `

`<system.webServer> `

`<security>`

`<requestFiltering>`

`<requestLimits maxQueryString="2048" /> `

`</requestFiltering> `

`</security>`

`</system.webServer>`

`</configuration>`

#####Geliştirme

maxQueryString istek filtresi IIS Manager GUI ile, komut satırında AppCmd.exe ile, direkt olarak konfigürasyon dosyalarının düzenlenmesi ile ya da WMI script yazarak yapılabilir. IIS Manager GUI ile:

1. IIS Managerı açın

2. Bağlantılar (Connections) panalinde ayarı yapmak istediğiniz server/uygulama/ web sitesini seçin.

3. Ana sayfa panalinde Request Filtering kısmına gelin

4. Actions panalinden özellikleri (Feature Settings) düzenleyi seçin

5. Request Limits sectionda, güvenli üst rakamı  Maximum query string olan yerde byte olarak belirtin

#####Referanslar

1. [http://www.iis.net/ConfigReference/system.webServer/security/requestFiltering/requestLimits](http://www.iis.net/ConfigReference/system.webServer/security/requestFiltering/requestLimits)

2. [http://learn.iis.net/page.aspx/143/use-request-filtering/](http://learn.iis.net/page.aspx/143/use-request-filtering/)

####1.4.4 URL de ASCII Haricinde Karakter Bulunmasını Engelleyin

####Etkileri

* Level 2 - IIS 8.0

* Level 2 - IIS 8.5

####Tanımı

Bu filtre kullanılırsa URLlerde ASCII dışındaki karakterler engellenecektir. Bunun uygulanması eğer müsait ise high bit caracters diye adlandırılan ASCII karakterleri olmayan bu karakterlere izin verilmemesi tavsiye edilir.

#####Nedeni

Bu filtrenin uygulanması ile "canonicalization" saldırılarına karşı önlem alınmıasına katkı sağlanır ayrıca server/uygulam/ web sitesinde atak yapılabilinecek alanları da azaltmış olur.

####Denetim 

Bu filtreden ötürü ulaşım yapılamaz ise IIS kayıt defterine 404.12 HTTP status loglanır.web.config dosyası ile bu filtreyi uygulamak için aşağıdaki gibi false olmalıdır.

`configuration>`

 `<system.webServer>`

 `<security>`

 `<requestFiltering`

`allowHighBitCharacters="false">`

 `</requestFiltering> `

`</security> `

`</system.webServer>`

 `</configuration>`

#####Geliştirme

AllowHighBitCharacters filtresi IIS Manager GUI ile, komut satırında AppCmd.exe ile, direkt olarak konfigürasyon dosyalarının düzenlenmesi ile ya da WMI script yazarak yapılabilir. IIS GUI ile aşağıdaki gibi yapılır.

1. IIS Manager GUI yi açın

2. Bağlantılar (Connections) panelinden hangi siteyi,serverı ya da uygulamaya yapacaksanız seçin

3. Home panelinde Request Filtering kısmına çift tıklayın

4. Actions panelinden Özellik ayarlarını düzenleye gelin 

5. Genel (General) kısmında High bit characterse izin verin tikini kaldırın.

Bu işlem sitelerin uluslar arası dil desteğine negatif etkisi olabilir.

#####Referanslar

1. [http://learn.iis.net/page.aspx/143/use-request-filtering/ ](http://learn.iis.net/page.aspx/143/use-request-filtering/ )

2. [http://learn.iis.net/page.aspx/936/urlscan-1-reference/](http://learn.iis.net/page.aspx/936/urlscan-1-reference/)

3. Professional IIS 7 by Ken Schaefer, Jeff Cochran, Scott Forsyth, Rob Baugh, Mike Everest, Dennis Glendenning

####1.4.5 Double-Encoded İsteklerin Red Edildiğinden Emin Olun

####Etkileri

* Level 1 - IIS 8.0

* Level 1 - IIS 8.5

####Tanımı

Bu filtre sayesinde eğer saldırgan çift encoded edilmiş istek yollarsa IIS tarafından iki iterasyonla normalize etmeye çalışır. Eğer ilk normalizasyonun sonucusu ikinciden farklı çıkarsa isetek düşürülür ve 404.11 statüsü ile loglanır. Çift encode edilmiş isteklerin düşürlmesi tavsiye edilir.

#####Nedeni

Bu filtre sayesinde saldırganlar tarafından iki kez encode edilmiş istekle yollanarak saldırıların önüne geçilmiş olur.

####Denetim 

Eğer çift encode edilmeden dolayı isetek düşürülürse 404.11 statüsü ile IIS kayıt defterinde loglanır.

Web sitesi ya da uygulama için bu filtreyi uygulamak istiyorsak web.config dosyası ile _allowDoubleEscaping_ i _false_ yaparak bunu uygulayabiliriz.

`<configuration>`

` <system.webServer>`

 `<security>`

 `<requestFiltering`

   `allowDoubleEscaping="false">`

 `</requestFiltering>`

 `</security>`

 `</system.webServer>`

 `</configuration>`

#####Geliştirme

_allowDoubleEscaping_ filtresi serverlarda, uygulamalarda ve web sitelerinde IIS Manager GUI ile, komut satırında AppCmd.exe ile, direkt olarak konfigürasyon dosyalarının düzenlenmesi ile ya da WMI script yazarak yapılabilir.IIS Manager GUI ile aşağıdaki gibi yapılabilir:


1. IIS Manager GUI yi açın

2. Bağlantılar (Connections) panelinden hangi siteyi,serverı ya da uygulamaya yapacaksanız seçin

3. Home panelinde Request Filtering kısmına çift tıklayın

4. Actions panelinden Özellik ayarlarını (Feature Settings) düzenleye gelin 

5. Genel (General) kısmında double escapinge izin verin tikini kaldırın.

Eğer URLi içeren dosya adı "+" karakterini barındırıyor ise bu özellik true olarak kalmalıdır.

#####Referanslar

1. [http://www.iis.net/ConfigReference/system.webServer/security/requestFiltering/requestLimits](http://www.iis.net/ConfigReference/system.webServer/security/requestFiltering/requestLimits)

2. [http://learn.iis.net/page.aspx/143/use-request-filtering/](http://learn.iis.net/page.aspx/143/use-request-filtering/)

####1.4.6 Listelenmemiş Dosya Uzantılarına İzin Verme

####Etkileri

* Level 1 - IIS 8.0

* Level 2 - IIS 8.5

####Tanımı

_FileExtensions_ filtresi ile yöneticiler istedikleri ya da istemedikleri dosya uzantılarını seçebilirler. _allowUnlisted_ un altında tüm dosya uzantıları bulunur. Genellikle _.config, .bat, .exe_ gibi uzantılar izin verilmez. Mümkün olduğu kadar sadece işinizi yüretecek kadar dosya uzantısına izin vermeniz tavsiye edilir.

#####Nedeni

Sadece işinizi yürütmenizi sağlayacak uzantılara izin verip geri kalanlarına izin vermemek atak yüzeyini oldukça azaltır.

####Denetim 

Eğer IIS uzantıdan dolayı engelleme yaparsa 404.7 kodu ile kayıt altına alır. _web.config_ dosyası ile web sitesinde ya da uygulamada bu özelliği kullanabilirsiniz. Bu dosyada <fileExtensions allowUnlisted="false"> tagini girdikten sonra sadece sonra el ile ekledikleriniz geçiş yapabilecektir. Bu örnekte uzantılarına göre sadece .asp, .aspx, ya da .html uzantılılar geçebilir.

`<configuration>`

 `<system.webServer>`

 `<security>`

 `<requestFiltering>`

 `<fileExtensions allowUnlisted="false">`

 `<add fileExtension=".asp" allowed="true" />`

 `<add fileExtension=".aspx" allowed="true" />`

 `<add fileExtension=".html" allowed="true" />`

 `</fileExtensions> `

`</requestFiltering>`

 `</security>`

 `</system.webServer>`

 `</configuration>`

#####Geliştirme

_allowUnlisted_ filtresi serverlarda, uygulamalarda ve web sitelerinde IIS Manager GUI ile, komut satırında AppCmd.exe ile, direkt olarak konfigürasyon dosyalarının düzenlenmesi ile ya da WMI script yazarak yapılabilir. IIS Manager GUI ile aşağıdaki gibi yapılabilir:

1. IIS Manager GUI yi açın

2. Bağlantılar (Connections) panelinden hangi siteyi, serverı ya da uygulamaya yapacaksanız seçin

3. Home panelinde Request Filtering kısmına çift tıklayın

4. Actions panelinden Özellik ayarlarını düzenleye gelin 

5. Genel (General) kısmında listelenmemiş dosya uzantılarına izin verin tikini kaldırın.

#####Referanslar

1. [http://www.iis.net/ConfigReference/system.webServer/security/requestFiltering/requestLimits](http://www.iis.net/ConfigReference/system.webServer/security/requestFiltering/requestLimits)

2. [http://www.iis.net/learn/manage/configuring-security/configure-request-filtering-in-iis](http://www.iis.net/learn/manage/configuring-security/configure-request-filtering-in-iis)

####1.4.7 Handler'a script /Yürütme Ya Da Yazma Yetkisi Verilmediğinden Emin Olun

####Etkileri

* Level 1 - IIS 8.0

* Level 2 - IIS 8.5

####Tanımı

Handlerlar yapacakları işe göre okuma, yazma ya da çalıştırma gibi işlemleri yapacak şekilde ayarlanmış olabilirler. Tavsiye edilen handlerlara sadece yürütme/script ya da yazma yetkisi olmasıdır, ancak iki durumu birden yapabiliyor olmamaları lazım

#####Nedeni

Handlera verilecek yürütme/script yetkisinin üzerine bir de yazma yetkisi verilir ise handler  hedef server üzerinde zararlı kod çalıştırabilir. Bu iki yetkiye birden sahip olmaması server üzerinde zararlı kod çalıştırabilme riskini azaltır.

####Denetim 

%windir%\system32\inetsrv\config deki pplicationHost.config dosyasını açın. <handlers> sektörünü bulun ve accessPolicy attributeunun "Write" hakkına sahip iken "Script" ya da "Execute" barındırmadığından emin olun. Aşağıda kabul edilebilinir bir örnek vardır.

`<system.webserver>`

 `<handlers accessPolicy="Read, Script">`

 `</handlers>`

 `</system.webserver>`

#####Geliştirme

Server için işlem yapılıyorsa ApplicationHost.config Web sitesi için işlem yapılıyorsa web.config dosyalarında _accessPolicy_ içindeki <handlers> sektörü içinde eğer "Write" görünüyor ise  "Script" ya da "Execute" görünmemesi gerekmektedir. Örnek olarak ApplicationHost.config dosyasını el ile Notepadden düzenleyecek olursak:

1. Notepadi yönetici olarak açın

2. %windir%\system32\inetsrv\config da bulunan ApplicationHost.config dosyasını açın

3. <handlers> sektörü accessPolicy attributeunu Script ya da Execute görünürken Write olmayacak şekilde düzenleyin.

Bu ayar IIS Manager ile yapılamamaktadır.

#####Referanslar

1. [http://technet.microsoft.com/en-us/library/dd391910%28WS.10%29.aspx](http://technet.microsoft.com/en-us/library/dd391910%28WS.10%29.aspx)

2. [http://blogs.iis.net/thomad/archive/2006/11/05/quo-vadis-accessflags.aspx](http://blogs.iis.net/thomad/archive/2006/11/05/quo-vadis-accessflags.aspx)

####1.4.8 notListedIsapisAllowed Attribute'ünün "False" Olarak Ayarlandığından Emin Olun

####Etkileri

* Level 1 - IIS 8.0
* Level 1 - IIS 8.5

####Tanımı

notListedIsapisAllowed attributeu server seviyesinde ApplicationHost.config dosyasının içindedir. Bu da _<system.webServer> - <security> - <isapiCgiRestriction>_ ının içindedir. Bu özellik kapatılarak art niyetli kullanıcıların ISAPI binarylerini web serverlara kopyalayıp çalıştırmalarının önüne geçer._notListedIsapisAllowed_ un "false" olarak ayarlanaması tavsiye edilir.

#####Nedeni

Bu şekilde yapılan bir engelleme muhtemel zararlı ISAPI uzantılarının çalıştırılamamasını sağlayacaktır.

####Denetim 

%windir%\system32\inetsrv\config. yolunu izleyerek applicationHost.config dosyasını açın. <isapiCgiRestriction> elementinin içindeki _notListedIsapisAllowed_ attributeünün "false" olarak ayarlandığından emin olun.

`<system.webServer>`

 `<security>`

   `<isapiCgiRestriction notListedIsapisAllowed="false">`

  `</isapiCgiRestriction> `

 `</security>`

`</system.webServer>`

#####Geliştirme

IIS Manager ile notListedIsapisAllowed attributeünü "false" olarak ayarlamak için:

1. IIS Managerı yönetici olarak açın

2. Bağlantılar (Connections) panelinin sol kısmında istediğiniz serverı seçin

3. Özellikler (Features) görünümünde ISAPI ve CGI kısıtlamalarını seçin, Actions panelinde özellikleri açın

4. Actions panelinde özellik ayarlarını düzenleyi seçin

5. ISAPI ve CGI kısıtlamaları ayarları diyalog kutusunda belirtilmemiş ISAPI modüllerine izin ver (Allow unspecified ISAPI modules) eğer check boxde işaretli ise işaretini kaldırın.

6. Tamamı tıklayın

#####Referanslar

1. [http://technet.microsoft.com/en-us/library/dd378846%28WS.10%29.aspx](http://technet.microsoft.com/en-us/library/dd378846%28WS.10%29.aspx)

2. [http://www.iis.net/ConfigReference/system.webServer/security/isapiCgiRestriction](http://www.iis.net/ConfigReference/system.webServer/security/isapiCgiRestriction)

####1.4.9 notListedCgisAllowed Attributeunun "False" Olarak Ayarlandığından Emin Olun (Not Scored)

####Etkileri

* Level 1 - IIS 8.0

* Level 1 - IIS 8.5

####Tanımı

notListedCgisAllowed attributeu server seviyesinde ApplicationHost.config dosyasının içindedir. Bu da _<system.webServer> - <security> - <isapiCgiRestriction>_ ının içindedir. Bu özellik kapatılarak art niyetli kullanıcıların CGI binarylerini web serverlara kopyalayıp çalıştırmalarının önüne geçer._notListedCgisAllowed_ un "false" olarak ayarlanaması tavsiye edilir.

#####Nedeni

Bu şekilde yapılan bir engelleme listelenmemiş CGI uzantılarının çalıştırılamamasını sağlayacaktır. Bu da zararlı CGI yazılımlarının da olduğu bir grubu kapsamaktadır.

####Denetim 

_ applicationHost.config _dosyasını açın. <isapiCgiRestriction>> elementinin içindeki _notListedCgisAllowed_ attributeünün "false" olarak ayarlandığından emin olun.

`<system.webServer>`

`<security>`

`<isapiCgiRestriction notListedCgisAllowed="false">`

`</isapiCgiRestriction>`

`</security>`

`</system.webServer>`

#####Geliştirme

_notListedCgisAllowed_ attributeunu IIS Manager ile "false" olarak ayarlamak için:

1. IIS Managerı yönetici olarak açın

2. Bağlantılar (Connections) panelinin sol kısmında istediğiniz serverı seçin

3. Özellikler görünümünde ISAPI ve CGI kısıtlamalarını seçin, Actions panelinde özellikleri açın

4. Actions panelinde özellik ayarlarını düzenleyi seçin

5. ISAPI ve CGI kısıtlamaları ayarları diyalog kutusunda belirtilmemiş CGI modüllerine izin ver (Allow unspecified CGI modules) eğer check boxde işaretli ise işaretini kaldırın.

6. Tamamı tıklayın

#####Referanslar

1. [http://technet.microsoft.com/en-us/library/dd391919%28WS.10%29.aspx](http://technet.microsoft.com/en-us/library/dd391919%28WS.10%29.aspx)

####1.4.10 HTTP Trace Methodu Kapatın

####Etkileri

* Level 1 - IIS 8.0

* Level 1 - IIS 8.5

####Tanımı

HTTP TRACE metodu ile Trace cevabının içinde kullanıcının HTTP istekleri de döner. Saldırgan HTTP başlığında bulunabilecek olan yetkilendirme verisi ya da çerezler gibi hassas verilere erişebilir. HTTP TRACE metoduna izin verilmemesi tavsiye edilir.

#####Nedeni

Saldırgan HTTP TRACE metodu sayesinde HTTP başlıklarındaki hassas verilere erişebilirler. TRACE verblere izin verilmeyerek bu risk azaltılabilir.

####Denetim 

Eğer HTTP verb den dolayı bloklama olursa IIS 8 404.6 hatasını döner. El ile ayarlamak için web.config dosyasını açın.

`<configuration>`

 `<system.webServer>`

 `<security>`

 `<requestFiltering>`

 `<verbs> <add verb="TRACE" allowed="false" />`

 `</verbs>`

 `</requestFiltering>`

 `</security> `

`</system.webServer> `

`</configuration>`

#####Geliştirme

1. IIS Managerı açın

2. Bağlantılar (Connections) panelinden ayarlanmasını istediğiniz site, uygulama ya da yolu seçin

3. Request Filtering panelinde HTTP verbsü seçin ve Actions panelinde Verbleri yoksayı tıklayın

4. Deny Verb diyalog kutusuna TRACE yazın ve tamamı tıklayın

#####Referanslar

1. [http://www.kb.cert.org/vuls/id/867593](http://www.kb.cert.org/vuls/id/867593)

2.[http://www.iis.net/ConfigReference/system.webServer/security/requestFiltering/verbs](http://www.iis.net/ConfigReference/system.webServer/security/requestFiltering/verbs)

####1.4.11 Dinamik IP Adreslerinin Kısıtlanmasını Açın (Not Scored)

####Etkileri

* Level 1 - IIS 8.0

* Level 1 - IIS 8.5

####Tanımı

IIS 8 ile birlikte Dinamik IP adreslerini kısıtlayabilme özelliği geldi, bu da DDoS saldırıları için bir karşı tedbirdir. Bu özellik IISin içinde manuel olarak yapılabilen IP kısıtlamasından farklıdır. Kullanıcıya default olarak Forbidden (yasak) cevabı döner.

#####Nedeni

Dinamik IP adres filtreleme sayesinde yöneticiler eğer servera IPden belirtilen sayıdan fazla istek gelirse engelleme yetisine sahip olurlar. Engelleme işlemi yapıldıktan sonra yasak sayfasına eriştiğinden emin olun

####Denetim 

Yapılan ayara göre servera yeterli sayıda erişildiğinde bu filtre tetiklenmeli.

#####Geliştirme

1 IIS Managerı açın

2. IP Address and Domain Restrictionsı açın

3. Dinamik kısıtlama ayarlarını düzenleyi tıklayın

4. İstediğiniz sayıyı koşullara göre girin ve/veya değiştirin

Default olarak bu filtre kapalı olarak gelir.

#####Referanslar

1. [http://www.iis.net/learn/get-started/whats-new-in-iis-8/iis-80-dynamic-ip-address-restrictions](http://www.iis.net/learn/get-started/whats-new-in-iis-8/iis-80-dynamic-ip-address-restrictions)

###1.5 IIS Loglama Tavsiyeleri

Bu bölümde temel ayarlar sırasında ela alınmayan loglama önerileri vardır

####1.5.1 Default IIS Web Log Yerini Değiştirin

####Etkileri

* Level 1 - IIS 8.0

* Level 1 - IIS 8.5

####Tanımı

IIS gelen her isteği detaylı bir şekilde kayıt altında tutar. Bu kayıtlar güvenlik sorunun geriye dönük tespiti için çok önemlidir ve saldırıya en çok açık olan alandır. Saldırganlar yapmış oldukları aktiviteleri silmek isteyebilirler. Bu nedenden ötürü bu loğların sistem sürücüsü haricinde kısıtlı erişim olan bir yere taşınması tavsiye edilir.

#####Nedeni

Kayıtların sistem sürücüsü haricinde kısıtlı erişim olan bir yere taşınması kötü niyetli değiştirilmesine, kaldırılmasına ya da sistem sürücüsündeki hataların yok olmasına karşı bir tedbirdir.

####Denetim 

Windows explorerı açın ve loğlarınızın nerede tutulduğunu bulun (pathi) Aşağıdaki iki şekilde de yapılabilir.

1. .log dosyalarını içeren klasörler

2. rootta belirtilen yerdeki .log dosyaları

#####Geliştirme

Varsayılan loglama yeri IIS Manager UI ile ve AppCmd.exe ile kolayca yapılabilir. AppCmd.exe  kullanarak D:\LogFiles ta kayıtları tutmak için;

%windir%\system32\inetsrv\appcmd set config -section:sites -siteDefaults.logfile.directory:"D:\LogFiles"

Sistem sürücüsünde yada uygulamanın çalıştığı/ içeriklerinin bulunduğu yerde olmaması tavsiye edilir. Ayrıca konulacağı yere sadece SYSTEM ve Administrators un erişme yetkisi olması tavsiye edilir.

NOT: IIS loğları standart olarak IIS Manager ile taşınabilir ya da düzenlenebilir ancak Request Filtering ve IIS Advanced Logging gibi yönetim araçları ve/veya add-ons lar kullanmanız da tavsiye edilmektedir. Bu eklentileri intenet üzerinden Microsoftun sitesinden bulabilirsiniz.

#####Referanslar

1. [http://www.iis.net/learn/extensions/advanced-logging-module/advanced-logging-for-iis-custom-logging](http://www.iis.net/learn/extensions/advanced-logging-module/advanced-logging-for-iis-custom-logging)

2. [http://support.microsoft.com/kb/820729#1](http://support.microsoft.com/kb/820729#1)

####1.5.2 İleri IIS Loggingi Aktifleştirin

####Etkileri

* Level 1 - IIS 8.0

* Level 1 - IIS 8.5

####Tanımı

IIS Gelişmiş loglama logging requestte ve kullanıcı verisinde esneklik sağlar. Hangi alanların önemli olduğunu belirtebilir, yeni alanlar ekleyebilir, log dosyalarına ilişkin politikalar belirleyebilirsiniz. IIS yönetim konsalında yapacağınız küçük ayarlamalar ile HTTP istek/cevap başlıkları, server değişkenleri ve kullanıcı tarafındaki alanları kayıt altına alabilirsiniz. Advence Loggingin açılması ve iş gerekliliklerine göre loğların tanımlanması tavsiye edilmektedir.

#####Nedeni

İleri loglama uzantısı ile bir çok kayıt alanı gelir (boyuttan değil özellikten bahsedilmektedir) ancak gerçek zamanlı veriler elde edilemez. Geliştiriciler ve Güvenlik uzmanları bu ekstra sağlanan bilgileri kullanarak uygulama açıklıklarını/ saldırı modellerini tespit edebilir ve/veya düzeltebilirler.

####Denetim 

Yazılacağı yeri tanımlayın ve onaylayın. .log dosyaları oluşmaya başlayacaktır.Bu loğlar belirli zaman aralıklarında değil derhal yazılır.

#####Geliştirme

IIS Advanced Logging  serverlar, Web siteleri, and dizinler için kullanılabilirin IIS Manager.Advanced Loggingi kullanıcı arayüzü ile aktif hale getirmek için:

1. IIS(Internet Information Services) Managerı açın

2. Bağlantılar (Connections) panelinden severa tıklayın

3. Ana sayfadan Advanced Logging ikonuna çift tıklayın

4. Actions panelinde Advanced Logging i aktifleştiri tıklayın

Kayıt alanları Kayıt Alanlarını Düzenle (Edit Logging Fields) alanından isteğe göre değiştirilmelidir. Ayrıca standart kayıt dosyalarında yaptığımız gibi bu dosyalarında yeri değiştirilmelidir.

NOT: Yapılan ayarların içeriğine göre performans zayıflıkları oluşabilir.

#####Referanslar

1. [http://learn.iis.net/page.aspx/579/advanced-logging-for-iis-70---custom-logging#open](http://learn.iis.net/page.aspx/579/advanced-logging-for-iis-70---custom-logging#open)

2. [http://technet.microsoft.com/en-us/library/cc732826%28WS.10%29.aspx](http://technet.microsoft.com/en-us/library/cc732826%28WS.10%29.aspx)

####1.5.3 ETW Logging (Not Scored)

####Etkileri

* Level 1 - IIS 8.5

####Tanımı

IIS 8.5 in yeni olarak getirdiği bu kayıt metodu ile yöneticiler loglama bilgilerini Event Tracing for Windowsa (ETW : Windows için Olay İzleme) gönderebilirler.

#####Nedeni

IIS kayıt bilgileri ile diski çok hızlı bir şekilde doldurur. Bundan ötürü yöneticilerin IIS 8.5 öncesinde gerçek zamanlı kayıt erişimi yoktu. Text-based log dosyaları bazen çok karışık olabiliyor ve ayrıca çok zaman harcayıcı. ETW yi etkinleştirerek yöneticiler standart query araçları ile kayıt bilgilerine gerçek zamanlı olarak erişebiliyorlar.

####Denetim 

Message Analyzer kullanarak query i Microsoft-Windows-IIS-Logging için ayarlayın. Gerçek zamanlı olarak erişdiğinizi göreceksiniz.

#####Geliştirme

1. IIS Managerı açın

2. Uygulamak istediğiniz site ya da serverı seçin

3. Loggingi seçin

4. Kayıt formatının W3C olduğundan emin olun

5. Hem log dosyasını hem de ETW eventi seçin

6. Ayarları kaydedin

#####Referanslar

1. [http://www.iis.net/learn/get-started/whats-new-in-iis-85/logging-to-etw-in-iis-85](http://www.iis.net/learn/get-started/whats-new-in-iis-85/logging-to-etw-in-iis-85)

2. [http://blogs.technet.com/b/erezs_iis_blog/archive/2013/07/15/hook-me-up.aspx](http://blogs.technet.com/b/erezs_iis_blog/archive/2013/07/15/hook-me-up.aspx)

###1.6 FTP İstekleri

Bu bölümde kritik File Transfer Protocol (FTP) ayarları vardır.


####1.6.1 FTP İsteklerinin Şifrelenmesi (Not Scored)

####Etkileri

* Level 1 - IIS 8.0

* Level 1 - IIS 8.5

####Tanımı

FTP siteleri için SSL sertifikası ekleme geldi. FTPlerde SSL sertifikası kullanarak bilinen adı ile FTP-S ya da diğer bir deyişle SSL üzerinde çalışan FTP oldu. FTP-S RFC 4217 standartına göre dosya transferlerini güvenli (secure) şekilde yapmayı sağlar.

#####Nedeni

FTP-S kullanarak bir dosyanın diğer uca geçerken güvenli bir şekilde iletilmesini sağlar ve karşıya geçişine engel olunmasına karşı bir koruma sağlar.

####Denetim 

FTP-S i desteklemeyen ya da kullanmayan bir kullanıcıya dosya alışverişi deneyin. Eğer setup başarılı olursa istek başarısız olacaktır. Serverdan komut istemini açın ve _ftp localhost_ yazın kimlik bilgilerini girdikten sonra serverdan "Access is Denied" mesajını görmeniz beklenmektedir.

#####Geliştirme

Kullanılan FTP sitesini FTP-S haline getirmek için öncelikle sertifika sisteme yüklenmelidir. Ürün sistemleri herzaman VeriSign gibi third party güvenilir bir root sertifikası kullanırlar. Sertifika 1 kereye mahsus yüklendikten sonra aşağıdaki işlemler yapılmalıdır.

1. IIS Managerı açın,FTP serverı seçin ve özellikler görünümünden FTP SSL ayarlarını seçin

2. SSL sertifikası dropdownunda kullanmak istediğiniz ssl sertifikasını seçin

3. SSL policy sectionında radio buttonu "Require SSL connections" a doğru getirin

4. Actions panelinden onaylayı tıklayın

#####Referanslar

1. [http://www.windowsnetworking.com/articles_tutorials/IIS-FTP-Publishing-Service-Part3.html](http://www.windowsnetworking.com/articles_tutorials/IIS-FTP-Publishing-Service-Part3.html)

2. [http://learn.iis.net/page.aspx/304/using-ftp-over-ssl/#03](http://learn.iis.net/page.aspx/304/using-ftp-over-ssl/#03)

#### 1.6.2 FTP oturum Açma Girişimi Kısıtlamalarını Etkinleştirin (Not Scored)

####Etkileri

* Level 1 - IIS 8.0

* Level 1 - IIS 8.5

####Tanımı

IIS 8.0 ile FTP ye karşı olan kaba kuvvet saldırılarına karşı otomatik engel getirildi. Bu özellik örnek olarak kullanıcı tarafından yerel yönetici hesabına yapılan bir kaba kuvvet saldırısının başarılı olma riskini azaltıyor

#####Nedeni

FTP ye yapılan kaba kuvvet saldırısı başarılı olursa yetkisiz kişiler verilerde olmaması gereken değişiklikleri yapabilirler. Yapabileceklerini düşünecek olursak web sitesine zararlı bir yazılım ekleme, hatta sitenin fonksiyonunu değiştirip bir online ödeme sitesine dahi çevirebilir.

####Denetim

FTP serverınıza yönetici hesabınızla ulaşmaya çalışın ancak bunu yanlış parola ile yapın. Maximum giriş denemesi sayısına ulaştığınızada 'Connection closed by remote host' mesajı ile karşılaşacaksınız.

#####Geliştirme

1. IIS Managerı açın

2. Server seviyesinde FTP Giriş Denemesi Kısıtını açın

3. Hangi sürede ne kadar başarısız girme denemesi yapabilir bunu belirleyin ve IP adres tabanlı reddetmeyi aktif hala getirin

4. Onaylayı tıklayn

Default olarak FTP yüklendiğinde aktif değildir!

#####Referanslar

1. [http://www.iis.net/learn/get-started/whats-new-in-iis-8/iis-80-ftp-logon-attempt-restrictions](http://www.iis.net/learn/get-started/whats-new-in-iis-8/iis-80-ftp-logon-attempt-restrictions)


###1.7 Transport Encryption

Bu alanda IIS protokollerinin ve şifreleme protokolleri ile ilgili tavsiyeler vardır.

###1.7.1 PCT 1.0 ı Pasif Hale Getirin

####Etkileri

* Level 1 - IIS 8.0

* Level 1 - IIS 8.5

####Tanımı

Bu protokol kriptografik olarak güvenli kabul edilmemektedir. Pasif hale getirmeniz tavsiye edilir.

#####Nedeni

Zayıf protokolleri kullanım dışı bırakmak transit verilerin gizliliğini ve bütünlüğünü korumak için önemlidir.

####Denetim 

PCT 1.0 ı etkisiz kılmak için aşağıdakileri yapın.

1. Aşağıdaki keyin olmadığından emin olun, eğer varsa 0 olarak ayarlayın

HKLM\System\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\PCT 1.0\Server\Enabled

2. Aşağıdaki keyin olmadığından emin olun, eğer varsa 1 olarak ayarlayın

HKLM\System\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\PCT 1.0\Server\DisabledByDefault

#####Geliştirme

PCT 1.0 ı etkisiz kılmak için aşağıdakileri yapın.

1. Aşağıdaki keyin olmadığından emin olun, eğer varsa 0 olarak ayarlayın

HKLM\System\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\PCT 1.0\Server\Enabled

2. Aşağıdaki keyin olmadığından emin olun, eğer varsa 1 olarak ayarlayın

HKLM\System\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\PCT 1.0\Server\DisabledByDefault

Varsayılan olarak pasif haldedir!

#####Referanslar

1. [http://technet.microsoft.com/en-us/library/dn786433.aspx](http://technet.microsoft.com/en-us/library/dn786433.aspx)

2. [http://msdn.microsoft.com/en-us/library/aa374757%28v=vs.85%29.aspx](http://msdn.microsoft.com/en-us/library/aa374757%28v=vs.85%29.aspx)

3. [https://www.owasp.org/index.php/Testing_for_SSL-TLS_%28OWASP-CM-001%29](https://www.owasp.org/index.php/Testing_for_SSL-TLS_%28OWASP-CM-001%29)

4. [http://technet.microsoft.com/en-us/library/dn786419.aspx](http://technet.microsoft.com/en-us/library/dn786419.aspx)

####1.7.2 SSLv2 yi Pasif Hale Getirin

####Etkileri

* Level 1 - IIS 8.0

* Level 1 - IIS 8.5

####Tanımı

Bu protokol kriptografik olarak güvenli kabul edilmemektedir. Pasif hale getirmeniz tavsiye edilir.Eğer kayıt defteri anahtarı görünmüyorsa pasif haldedir. Yapılan işlemlerin aktifleşmesi için reboot gereklidir.

#####Nedeni

Zayıf protokolleri kullanım dışı bırakmak transit verilerin gizliliğini ve bütünlüğünü korumak için önemlidir.

####Denetim 

SSL 2.0 ı pasif hale getirmek için aşağıdaki işlemleri yapın

1. Eğer kayıt defteri anahtarı görünmüyorsa pasif haldedir

HKLM\System\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\SSL 2.0

2. Aşağıdaki anahtarın 1 olması gerekmektedir.

HKLM\System\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\SSL 2.0\Server\DisabledByDefault

3. Aşağıdaki anahtarın 0 olması gerekmektedir.

HKLM\System\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\SSL 2.0\Server\Enabled

#####Geliştirme

SSL 2.0 ı pasif hale getirmek için aşağıdaki işlemleri yapın

1. Eğer kayıt defteri anahtarı görünmüyorsa pasif haldedir

HKLM\System\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\SSL 2.0

2. Aşağıdaki anahtarı 1 yapın

HKLM\System\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\SSL 2.0\Server\DisabledByDefault

3. Aşağıdaki anahtarı 0 yapın.

HKLM\System\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\SSL 2.0\Server\Enabled

Varsayılan olarak Aktiftir!

#####Referanslar

1. [http://technet.microsoft.com/en-us/library/dn786419.aspx](http://technet.microsoft.com/en-us/library/dn786419.aspx)

2. [http://technet.microsoft.com/en-us/library/dn786433.aspx](http://technet.microsoft.com/en-us/library/dn786433.aspx)

3. [http://msdn.microsoft.com/en-us/library/aa374757%28v=vs.85%29.aspx](http://msdn.microsoft.com/en-us/library/aa374757%28v=vs.85%29.aspx)

4. [https://www.owasp.org/index.php/Testing_for_SSL-TLS_%28OWASP-CM-001%29](https://www.owasp.org/index.php/Testing_for_SSL-TLS_%28OWASP-CM-001%29)

####1.7.3 SSLv3 ü Pasif Hale Getirin

####Etkileri

* Level 1 - IIS 8.0

* Level 1 - IIS 8.5

####Tanımı

Bu protokol kriptografik olarak güvenli kabul edilmemektedir. Pasif hale getirmeniz tavsiye edilir.

#####Nedeni

Zayıf protokolleri kullanım dışı bırakmak transit verilerin gizliliğini ve bütünlüğünü korumak için önemlidir.

####Denetim 

SSL 3.0 ı pasif hale getirmek için aşağıdaki işlemleri yapın

1. Aşağıdaki anahtarın 1 olduğundan emin olun

HKLM\System\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\SSL 3.0\Server\DisabledByDefault

2. Aşağıdaki anahtarın 0 olduğundan emin olun

HKLM\System\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\SSL 3.0\Server\Enabled

#####Geliştirme

SSL 3.0 ı pasif hale getirmek için aşağıdaki işlemleri yapın

1. Aşağıdaki anahtarı 1 yapın

HKLM\System\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\SSL 3.0\Server\DisabledByDefault

2. Aşağıdaki anahtarı 0 yapın

HKLM\System\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\SSL 3.0\Server\Enabled

Varsayılan olarak Aktiftir!

#####Referanslar

1. [https://www.openssl.org/~bodo/ssl-poodle.pdf](https://www.openssl.org/~bodo/ssl-poodle.pdf)

2. [http://technet.microsoft.com/en-us/library/dn786419.aspx](http://technet.microsoft.com/en-us/library/dn786419.aspx)

3. [https://www.owasp.org/index.php/Testing_for_SSL-TLS_%28OWASP-CM-001%29](https://www.owasp.org/index.php/Testing_for_SSL-TLS_%28OWASP-CM-001%29)

4. [http://technet.microsoft.com/en-us/library/dn786433.aspx](http://technet.microsoft.com/en-us/library/dn786433.aspx)

5. [http://msdn.microsoft.com/en-us/library/aa374757%28v=vs.85%29.aspx](http://msdn.microsoft.com/en-us/library/aa374757%28v=vs.85%29.aspx)

####1.7.4 TLS1.2 yi Aktif Hale Getirin (Not Scored)

####Etkileri

* Level 1 - IIS 8.0

* Level 1 - IIS 8.5

####Tanımı

TLS 1.2 HTTP trafiğinde gizlilik ve bütünlüğü sağlayan en güncel ve olgun protokoldür. TLS 1.2 yi aktif hale getirmek tavsiye edilir. Kayıt defteri anahtarı görünmüyorsa varsayılan olarak aktiftir. Bu anahtarda herhangi bir değişiklik yapıldığında işleme geçmesi için reboot edilmesi gerekmektedir.

#####Nedeni

Bu protokolü aktif hale getirerek transit verilerin gizliliğini ve bütünlüğünü korumak için önemli bir adım atılmış olur.

####Denetim 

TLS 1.2 nin aktifliğini denetlemek için aşağıdaki adımları izleyin

1. Aşağıdaki anahtarın görünmediğinden emin olun eğer görünüyorsa 2. ve 3. adıma bakın

HKLM\System\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2\

2. Aşağıdaki anahtarın _0xFFFFFFFF_ olarak ayarlandığından emin olun

HKLM\System\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2\Server\Enabled

3. Aşağıdaki anahtarın _0_ olarak ayarlandığından emin olun

HKLM\System\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2\Server\DisabledByDefault

#####Geliştirme

TLS 1.2 nin aktifleştirmek için aşağıdaki adımları izleyin

1. Aşağıdaki anahtarın görünmediğinden emin olun eğer görünüyorsa 2. ve 3. adıma bakın

HKLM\System\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2\

2. Aşağıdaki anahtarın _0xFFFFFFFF_ olarak ayarlayın

HKLM\System\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2\Server\Enabled

3. Aşağıdaki anahtarın _0_ olarak ayarlayın

HKLM\System\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2\Server\DisabledByDefault

#####Referanslar

1. http://msdn.microsoft.com/en-us/library/aa374757%28v=vs.85%29.aspx[http://msdn.microsoft.com/en-us/library/aa374757%28v=vs.85%29.aspx](http://msdn.microsoft.com/en-us/library/aa374757%28v=vs.85%29.aspx)

2. [https://www.owasp.org/index.php/Testing_for_SSL-TLS_%28OWASP-CM-001%29](https://www.owasp.org/index.php/Testing_for_SSL-TLS_%28OWASP-CM-001%29)

3. [http://technet.microsoft.com/en-us/library/dn786419.aspx](http://technet.microsoft.com/en-us/library/dn786419.aspx)

4. [http://technet.microsoft.com/en-us/library/dn786433.aspx](http://technet.microsoft.com/en-us/library/dn786433.aspx)

####1.7.5 NULL Cipher Suiteleri Pasif Hale Getirin 

####Etkileri

* Level 1 - IIS 8.0

* Level 1 - IIS 8.0

####Tanımı

NULL şifreleme metodu veri gizliliğini ve bütünlüğünü sağlamamaktadır. Bu nedenden ötürü pasif hale getirilmesi tavsiye edilir.

#####Nedeni

NULL şifreleme metodunu pasif hale getirerek gizlilik ve bütünlüğü sağlama konusunda bir adım atılmış olur.

####Denetim 

NULL cipherın pasif olduğundan emin olmak için aşağıdaki anahtarın olmadığından ya da varsa bile 0 olarak set edildiğinden emin olun

HKLM\System\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Ciphers\NULL\Enabled

#####Geliştirme

NULL cipherın pasif olduğundan emin olmak için aşağıdaki anahtarın olmadığından ya da varsa bile 0 olarak ayarlayın

HKLM\System\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Ciphers\NULL\Enabled

#####Referanslar

1. [https://www.owasp.org/index.php/Testing_for_SSL-TLS_%28OWASP-CM-001%29](https://www.owasp.org/index.php/Testing_for_SSL-TLS_%28OWASP-CM-001%29)

2. [http://technet.microsoft.com/en-us/library/dn786419.aspx](http://technet.microsoft.com/en-us/library/dn786419.aspx)

3. [http://technet.microsoft.com/en-us/library/dn786433.aspx](http://technet.microsoft.com/en-us/library/dn786433.aspx)

4. [http://msdn.microsoft.com/en-us/library/aa374757%28v=vs.85%29.aspx](http://msdn.microsoft.com/en-us/library/aa374757%28v=vs.85%29.aspx)

####1.7.6 DES i Pasif Hale Getirin

####Etkileri

* Level 1 - IIS 8.0

* Level 1 - IIS 8.0

####Tanımı

DES zayıf bir simetrik anahtar şifreleme yöntemidir. Pasif hale getirilmesi tavsiye edilir.

#####Nedeni

DESin pasif duruma getirilmesi ile veri gizliliği ve bütünlüğü korunması konusunda adım atılır.

####Denetim 

DES 56/56 nın pasifliğini aşağıdaki anahtarın olmamasından ya da varsa dahi değerinin 0 olmasından anlayabiliriz.

HKLM\System\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Ciphers\DES 56/56

#####Geliştirme

Aşağıdaki anahtarın olmadığından emin olun ya da varsa dahi değerini 0 yapın

HKLM\System\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Ciphers\DES 56/56\Enabled

#####Referanslar

1. [https://www.owasp.org/index.php/Testing_for_SSL-TLS_%28OWASP-CM-001%29](https://www.owasp.org/index.php/Testing_for_SSL-TLS_%28OWASP-CM-001%29)

2. [http://technet.microsoft.com/en-us/library/dn786433.aspx](http://technet.microsoft.com/en-us/library/dn786433.aspx)

3. [http://technet.microsoft.com/en-us/library/dn786419.aspx](http://technet.microsoft.com/en-us/library/dn786419.aspx)

4. [http://technet.microsoft.com/en-us/library/dn786419.aspx](http://technet.microsoft.com/en-us/library/dn786419.aspx)

####1.7.7 RC2 Cipher Mekanizmasını Devre Dışı Bırakın

####Etkileri

* Level 1 - IIS 8.0

* Level 1 - IIS 8.0

#####Nedeni

RC2 zayıf bir blok şifreleme mekanizmasıdır. Pasif hale getirilmesi tavsiye edilir

#####Nedeni

* RC2 nin pasif duruma getirilmesi ile veri gizliliği ve bütünlüğü korunması konusunda adım atılır

####Denetim 

* RC2 40/128 in pasifliğini aşağıdaki anahtarın olmamasından ya da varsa dahi değerinin 0 olmasından anlayabiliriz

HKLM\System\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Ciphers\RC2 40/128\Enabled

* RC2 56/128 in pasifliğini aşağıdaki anahtarın olmamasından ya da varsa dahi değerinin 0 olmasından anlayabiliriz

HKLM\System\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Ciphers\RC2 56/128\Enabled

#####Geliştirme

* RC2 40/128 in pasifliği için aşağıdaki anahtarın olmadığından emin olun. Var ise değerini 0 olarak atayın

HKLM\System\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Ciphers\RC2 40/128\Enabled

* RC2 56/128 in için aşağıdaki anahtarın olmadığından emin olun. Var ise değerini 0 olarak atayın

HKLM\System\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Ciphers\RC2 56/128\Enabled

#####Referanslar

1. [http://technet.microsoft.com/en-us/library/dn786419.aspx](http://technet.microsoft.com/en-us/library/dn786419.aspx)

2. [http://technet.microsoft.com/en-us/library/dn786433.aspx](http://technet.microsoft.com/en-us/library/dn786433.aspx)

3. [http://msdn.microsoft.com/en-us/library/aa374757%28v=vs.85%29.aspx](http://msdn.microsoft.com/en-us/library/aa374757%28v=vs.85%29.aspx)

4. [https://www.owasp.org/index.php/Testing_for_SSL-TLS_%28OWASP-CM-001%29](https://www.owasp.org/index.php/Testing_for_SSL-TLS_%28OWASP-CM-001%29)

####1.7.8 RC4 Mekanizmasını Devre Dışı Bırakın

####Etkileri

* Level 1 - IIS 8.0

* Level 1 - IIS 8.0

####Tanımı

RC4 bazı ataklara karşı açıklığı bilinen bir stream cipherdır. Devre dışı bırakılması tavsiye edilir. RC4 128/1288 varsayılan olarak sadece Server 2012 ve 2012 R2 de aktif haldedir

#####Nedeni

RC4 kullanımı art niyetli kişilerin SSL/TLS ile gmnderilen hassas verileri okuyabilme ihtimalini arttırır, bu nedenden ötürü kapatılmalıdır.

####Denetim 

* RC4 40/128 in pasifliğini aşağıdaki anahtarın olmamasından ya da varsa dahi değerinin 0 olmasından anlayabiliriz

HKLM\System\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Ciphers\RC4 40/128\Enabled

* RC4 56/128 in pasifliğini aşağıdaki anahtarın olmamasından ya da varsa dahi değerinin 0 olmasından anlayabiliriz

HKLM\System\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Ciphers\RC4 56/128\Enabled

* RC4 64/128 in pasifliğini aşağıdaki anahtarın olmamasından ya da varsa dahi değerinin 0 olmasından anlayabiliriz

HKLM\System\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Ciphers\RC4 64/128\Enabled

* RC4 128/128 in pasifliğini aşağıdaki anahtarın değerinin 0 olmasından anlayabiliriz

HKLM\System\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Ciphers\RC4 128/128\Enabled

#####Geliştirme

* RC4 40/128 in pasifliği için aşağıdaki anahtarın olmadığından emin olun. Var ise değerini 0 olarak atayın

HKLM\System\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Ciphers\RC4 40/128\Enabled

* RC4 56/128 in için aşağıdaki anahtarın  boş olduğundan emin olun. Var ise değerini 0 olarak atayın

HKLM\System\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Ciphers\RC4 56/128\Enabled

* RC4 64/128 in için aşağıdaki anahtarın  boş olduğundan emin olun. Var ise değerini 0 olarak atayın

HKLM\System\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Ciphers\RC4 64/128\Enabled

* RC4 128/128 için aşağıdaki anahtarın değerini 0 olarak atayın

HKLM\System\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Ciphers\RC4 128/128\Enabled

#####Referanslar

1. [http://msdn.microsoft.com/en-us/library/aa374757%28v=vs.85%29.aspx](http://msdn.microsoft.com/en-us/library/aa374757%28v=vs.85%29.aspx)

2. [http://technet.microsoft.com/en-us/library/dn786433.aspx](http://technet.microsoft.com/en-us/library/dn786433.aspx)

3. [http://technet.microsoft.com/en-us/library/dn786419.aspx](http://technet.microsoft.com/en-us/library/dn786419.aspx)

4. [https://www.owasp.org/index.php/Testing_for_SSL-TLS_%28OWASP-CM-001%29](https://www.owasp.org/index.php/Testing_for_SSL-TLS_%28OWASP-CM-001%29)

####1.7.9 AES 256/256 yı Aktif Hale Getirin

####Etkileri

* Level 1 - IIS 8.0

* Level 1 - IIS 8.5

####Tanımı

AES 256/256 HTTP trafiğinde gizlilik ve bütünlüğü sağlayan en güncel ve olgun protokoldür. AES 256/256 yı aktif hale getirmek tavsiye edilir. Kayıt defteri anahtarı görünmüyorsa varsayılan olarak aktiftir. Server 2012 ve 2012 R2 de varsayılan olarak aktiftir.

#####Nedeni

AES 256/256 yı aktif hale getirmek akış halindeki verinin gizliliğini ve bütünlüğünü korumak adına önemli bir adımdır.

####Denetim 

AES 256/256 yı aktif hale getirmek için

1. Aşağıdaki anahtarın olmadığından emin olun. Eğer varsa silebilirsiniz ya da ikinci adımı uygulayabilirsiniz

HKLM\System\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Ciphers\AES 256/256\

2. Eğer aşağıdaki anahtar var ise _0xFFFFFFFF_ olarak ayarlandığından emin olun

HKLM\System\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Ciphers\AES 256/256\Enabled

#####Geliştirme

AES 256/256 yı aktif hale getirmek için

1. Aşağıdaki anahtarın olmadığından emin olun. Eğer varsa silebilirsiniz ya da ikinci adıma geçin

HKLM\System\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Ciphers\AES 256/256\

2. Eğer aşağıdaki anahtar var ise _0xFFFFFFFF_ olarak ayarlandığından emin olun

HKLM\System\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Ciphers\AES 256/256\Enabled

#####Referanslar

1. [http://technet.microsoft.com/en-us/library/dn786419.aspx](http://technet.microsoft.com/en-us/library/dn786419.aspx)

2. [http://msdn.microsoft.com/en-us/library/aa374757%28v=vs.85%29.aspx](http://msdn.microsoft.com/en-us/library/aa374757%28v=vs.85%29.aspx)

3. [https://www.owasp.org/index.php/Testing_for_SSL-TLS_%28OWASP-CM-001%29](https://www.owasp.org/index.php/Testing_for_SSL-TLS_%28OWASP-CM-001%29)

4. [http://technet.microsoft.com/en-us/library/dn786433.aspx](http://technet.microsoft.com/en-us/library/dn786433.aspx)

####1.7.10 TLS Cipher Suite Sıralanması

####Etkileri

* Level 1 - IIS 8.0

* Level 1 - IIS 8.5

####Tanımı

Cipher Suiteler isimlerini ağ bağlantılarındaki TLS protokolünde şifreleme, message authentication kodu ve anahtar değişim algoritmalarının kombinasyonundan alırlar. Kullanıcılar kendi cipher listesini ve bunun haricinde desteklediği şifreleri de serverın seçebilmesi için gönderir ve server bu listeden seçimi yapar.

#####Nedeni

Serverla client arasındaki iletişimin en güvenli şekilde olması için en güçlüden güçsüze doğru sıralanarak seçilmesi gerekmektedir.

####Denetim 

En güçlüden güçsüze doğru sıralandığını denetlemek için aşağıdaki anahtarın şu şekilde olduğundan emin olun.

TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384_P384

TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256_P256

TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA384_P256

TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA256_P256

TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA_P256

TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA_P256

TLS_RSA_WITH_AES_256_GCM_SHA384

TLS_RSA_WITH_AES_128_GCM_SHA256

TLS_RSA_WITH_AES_256_CBC_SHA256

TLS_RSA_WITH_AES_128_CBC_SHA256

TLS_RSA_WITH_AES_256_CBC_SHA

TLS_RSA_WITH_AES_128_CBC_SHA

TLS_RSA_WITH_3DES_EDE_CBC_SHA

#####Geliştirme

En güçlüden güçsüze doğru sıralandığından emin olmak için aşağıdaki anahtarın şu şekilde olmalıdır.

TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384_P384

TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256_P256

TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA384_P256

TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA256_P256

TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA_P256

TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA_P256

TLS_RSA_WITH_AES_256_GCM_SHA384

TLS_RSA_WITH_AES_128_GCM_SHA256

TLS_RSA_WITH_AES_256_CBC_SHA256

TLS_RSA_WITH_AES_128_CBC_SHA256

TLS_RSA_WITH_AES_256_CBC_SHA

TLS_RSA_WITH_AES_128_CBC_SHA

TLS_RSA_WITH_3DES_EDE_CBC_SHA
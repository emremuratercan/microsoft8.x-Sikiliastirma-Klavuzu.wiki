# Microsoft 8.x-Sıkılaştırma-Kılavuzu
##1.ÖNERİLER
###1.1 Temel Ayarlar
Bu bölümde temel Web Sunucu düzeyinde öneriler vardır
####1.1.1 Web İçeriğinin Sistem Bölümü Üzerinde Olmadığından Emin Olun
IIS de, tüm web kaynakları diskteki fiziksel alanlara sanal dizinler yoluyla eşleştirilir. Tavsiye edilen sanal dizinlerin Sistem Disk Volume üzerine bir yerlere gelmeyecek şekilde map etmesidir.

#####Web içeriği ile Sistem dosyalarının izole edilmesi aşağıdaki durumların oluşma ihtimalini azaltabilir.

* Web siteleri/uygulamaları sistem disk alanını işgal etmez

* Web sitelerindeki/uygulamalarındaki girdi-çıktılardan dolayı oluşabilen açıklıklardan, sistem dosyalarının bütünlük ve gizliliklerinin etkilenmesinin önüne geçilebilir.

Sistem bölümüne herhangi bir sanal dizinin map etmediğinden emin olmak için aşağıdaki komutu çalıştırabilirsiniz

%systemroot%\system32\inetsrv\appcmd list vdir``

######Geliştirme
* _C:\inetpub\wwwroot\_ ın içine göz atın
* Web içeriğini `D:\webroot`\ gibi kısıtlanmış ve sistem sürücüsü içermeyen bir alana kesin ya da kopyalayın.
* Tüm uygulamalar ve sanal dizinlerin yeni alana map etmesini sağlayaın.

Varsayılan web sitesinin içinde bulunan app1 isimli uygulamanın "mapping" ayarlarını yapmak için aşağıdaki işlemler yapılmalıdır, IIS meneger ı açın

1. Expand the server node
2. Expand Sites
3. Expand Default Web Site
4. app1 uygulamasına tıklayın
5. Aksiyonlar sekmesinde temel ayarlar bölümüne tıklayın
6. Fiziksel yol kısmında, yeni yol olarak örnekteki gibi _D:\wwwroot\app1_ olarak tanımlayın

#####Referanslar
1. [http://technet.microsoft.com/en-us/library/cc179961.aspx](http://technet.microsoft.com/en-us/library/cc179961.aspx)
2. [http://blogs.iis.net/thomad/archive/2008/02/10/moving-the-iis7-inetpub-directory-to-a-different-drive.aspx](http://blogs.iis.net/thomad/archive/2008/02/10/moving-the-iis7-inetpub-directory-to-a-different-drive.aspx)

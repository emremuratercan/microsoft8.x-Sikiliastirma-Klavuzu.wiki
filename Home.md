# Microsoft 8.x-Sıkılaştırma-Kılavuzu
##1.ÖNERİLER
###1.1 Temel Ayarlar
Bu bölümde temel Web Sunucu düzeyinde öneriler vardır
####1.1.1 Web İçeriğinin Sistem Bölümü Üzerinde Olmadığından Emin Olun
IIS de, tüm web kaynakları diskteki fiziksel alanlara sanal dizinler yoluyla eşleştirilir. Tavsiye edilen sanal dizinlerin Sistem Disk Volume üzerine bir yerlere gelmeyecek şekilde map etmesidir.

#####Web içeriği ile Sistem dosyalarının izole edilmesi aşağıdaki durumların oluşma ihtimalini azaltabilir.

* Web siteleri/uygulamaları sistem disk alanını işgal etmez

* Web sitelerindeki/uygulamalarındaki girdi-çıktılardan dolayı oluşabilen açıklıklardan, sistem dosyalarının bütünlük ve gizliliklerinin etkilenmesinin önüne geçilebilir.

...Sistem bölümüne herhangi bir sanal dizinin map etmediğinden emin olmak için aşağıdaki komutu çalıştırabilirsiniz

%systemroot%\system32\inetsrv\appcmd list vdir

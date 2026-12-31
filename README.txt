AYS Barkodlu Stok - Android Studio projesi

Bu klasör APK'nın kaynak projesidir; bu ortamda Android SDK bulunmadığı için imzalı APK derlenemedi.

APK oluşturma:
1. Android Studio kurulu bilgisayarda bu klasörü Open ile açın.
2. Gradle senkronizasyonunun bitmesini bekleyin (Android SDK Platform 35 gerekir).
3. Build > Build Bundle(s) / APK(s) > Build APK(s) seçin.
4. APK app/build/outputs/apk/debug/app-debug.apk konumunda oluşur.

Notlar:
- Kamera izni uygulama içinde istenir.
- Barkod kütüphanesi HTML içinden jsDelivr CDN'den yüklenir; tarama sırasında internet gerekir.
- HTML uygulamasının stok verileri cihazın kendi tarayıcı/WebView depolamasında kalır. İki telefonda otomatik ortak stok senkronizasyonu yoktur; JSON yedek/geri yükleme ile aktarım gerekir.

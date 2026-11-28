# Osmanlı: Son Kuşatma 24.4 — Android APK projesi

Bu proje, yüklediğin 24.4 HTML sürümünü Android WebView uygulaması içinde açacak şekilde paketler.

## APK oluşturma

1. ZIP içeriğini bir GitHub deposuna yükle.
2. Depoda **Actions** sekmesini aç.
3. Soldan **Android APK** iş akışını seç.
4. **Run workflow** düğmesine bas.
5. İşlem tamamlanınca sayfanın altındaki **Artifacts** bölümünden `Osmanli-Son-Kusatma-APK` dosyasını indir.
6. ZIP içindeki `app-debug.apk` dosyasını Android cihazına kur.

## Teknik notlar

- Oyun HTML dosyası `app/src/main/assets/index.html` içindedir.
- Three.js, derleme sırasında yerel varlık olarak indirilir ve oyun internet bağlantısı olmadan da bu kütüphaneyi bulabilir.
- WebView JavaScript ve DOM depolamasını etkinleştirir; oyun kayıtları için localStorage desteği vardır.
- Bu paket henüz Android SDK ile derlenmiş bir APK değildir. APK, GitHub Actions iş akışı çalıştırıldığında oluşturulur.
- Gerçek cihazda açılış, dokunmatik kontroller, kayıt/yükleme ve performans ayrıca test edilmelidir.

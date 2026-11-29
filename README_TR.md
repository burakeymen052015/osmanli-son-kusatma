# Osmanlı: Son Kuşatma — Android oyunu ve resmî site

## Resmî site ve APK indirme

**Resmî site:** https://burakeymen052015.github.io/osmanli-son-kusatma/

**Android APK v1.9:** https://github.com/burakeymen052015/osmanli-son-kusatma/releases/download/v1.9/app-debug.apk

Site artık tarayıcıdaki HTML oyununu ana oyun olarak açmaz. Ana indirme bağlantısı Android APK dosyasına gider.

## Android APK'yı kurma

1. Resmî sitedeki **Android APK İndir** düğmesine dokun.
2. İndirme tamamlanınca APK dosyasını aç.
3. Android'in gösterdiği kurulum ekranını takip et.
4. Uygulamayı açıp ana menüden seferi başlat.

## Proje yapısı

- `docs/index.html`: Android APK indirme ve tanıtım sitesi.
- `docs/oyun.html`: Ayrı tutulan tarayıcı sürümü.
- `index.html`: Ana oyun HTML kaynak dosyası.
- `app/src/main/assets/index.html`: Android uygulamasına gömülen oyun.
- `app/src/main/java/com/osmanli/sonkusatma/MainActivity.java`: Android WebView uygulaması.
- `.github/workflows/pages.yml`: Siteyi doğrular ve GitHub Pages'e yayınlar.
- `.github/workflows/build-apk.yml`: Android APK'yı derler, paket imzasını ve sürüm bilgisini doğrular, GitHub Release'e yükler.

## Android v1.7 değişiklikleri

- Joystick ve kamera alanı için ayrı çoklu dokunma kimlikleri.
- Joystick bırakıldığında hareketin takılı kalmasını önleyen iptal/yakalama temizliği.
- Koşma tuşunda parmak ekran dışına kayınca durumun takılı kalmasını önleyen kontrol.
- Daha büyük dokunmatik tuşlar ve daha geniş joystick.
- Kontrol alanlarında metin seçimi ve uzun basma seçim pencerelerini engelleyen ayarlar.
- Telefonlarda dikey ve yatay ekran dönüşünü destekleyen Android yapılandırması.
- Yatay ekranda 4 sütunlu kompakt tuş düzeni, daha küçük kamera alanı ve ekran yüksekliğine uyum.
- Ekran döndüğünde kamera oranını ve çözünürlüğü yeniden hesaplayan görünüm yenilemesi.
- Osmanlı temalı, animasyonlu yeni yükleme ekranı.
- Minecraft benzeri sol joystick ve sağda zıplama, hızlı koşma, kılıç, ok ve etkileşim tuşları.
- Hızlı koşma düğmesi basılı tutma yerine aç/kapat mantığıyla çalışır; at ve görünüm düğmeleri menüye taşınır.

## Test notu

GitHub Actions derlemesi APK'nın oluşturulduğunu ve imzalandığını doğrular. Gerçek Android cihazda oyun açılışı, dokunmatik kontrol hissi, kayıt/yükleme ve performans ayrıca denenmelidir. Gerçek cihaz testi yapılmadan kusursuz çalışma iddiasında bulunulmaz.


## v1.7 değişiklikleri

- Sancak gerektirmeyen görevler düşmanlar yenilince komutana dönüş aşamasına geçer.
- Kale savunması üç düşman dalgası ve aralıklı, önceden işaretlenen topçu efektleri içerir.
- Kamera, ayrı kamera alanı olmadan oyun ekranını sürükleyerek döndürülür.
- Dost ve düşman askerlerinin kıyafet renkleri ve görünüşleri çeşitlendirilir; okçuların yayları görünür.


## v1.7 değişiklikleri

- Sancak ele geçirme şartı olmayan görevler sancak istemeden tamamlanır.
- Kanije, kale avlusunda başlayan ve üç dalga süren özel savunma görevidir.
- Kamera, arayüz tuşlarına dokunmadan oyun alanını sürükleyerek çevrilir.
- Kara seferlerinde dost atlı muhafızlar görünür; askerlerin kıyafetleri ve birlik rolleri çeşitlendirilir.
- Kanije savunması, birlikler dağılırsa başarısız olabilir.


## v1.9 düzeltmeleri

- Önceki 26.0 ve 27.0 yamalarının ana oyun kapsamı dışında kalmasına neden olan kapanış hatası giderildi; yamalar artık oyun değişkenlerine erişebiliyor.
- Kamera alanı düğmesi kaldırıldı; arayüz tuşları dışındaki oyun ekranı sürüklenerek döndürülebilir.
- Ana görev artık görünür bir sancağa bağlı değildir; düşmanlar bitince komutana dönüş aşamasına geçer.
- Sancaklar yalnızca kuşatma haritalarında dekor olarak görünür; ana hedef işareti gizlidir.
- Dost ve düşman askerlerine belirgin başlık, zırh, omuzluk, kuşak ve kıyafet katmanları eklendi.

Otomatik JavaScript ve APK doğrulaması GitHub Actions üzerinde çalıştırılır. Gerçek cihazda dokunmatik kamera ve oyun içi görünüş kontrolü ayrıca yapılmalıdır.

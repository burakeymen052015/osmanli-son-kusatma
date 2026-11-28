# Osmanlı: Son Kuşatma — Web sitesi ve Android projesi

## Oyunu aç

**Web sitesi:** https://burakeymen052015.github.io/osmanli-son-kusatma/

**Doğrudan oyun:** https://burakeymen052015.github.io/osmanli-son-kusatma/oyun.html

Web sitesi tanıtım ve ana sayfadır. Oyun ayrı sayfada açılır. Oyun sürümü: **23.4 · Tarihî Komutanlar**.

## Android APK oluşturma

1. Depoda **Actions** sekmesini aç.
2. Soldan **Android APK** iş akışını seç.
3. **Run workflow** düğmesine bas.
4. İşlem tamamlanınca **Artifacts** bölümünden `Osmanli-Son-Kusatma-APK` dosyasını indir.
5. ZIP içindeki `app-debug.apk` dosyasını Android cihazına kur.

## Proje yapısı

- `docs/index.html`: GitHub Pages ana sitesi.
- `docs/oyun.html`: Tarayıcıda oynanan 23.4 oyun dosyası.
- `index.html`: Oyunun kaynak HTML dosyası.
- `app/src/main/assets/index.html`: Android WebView uygulamasına gömülen oyun.
- `.github/workflows/pages.yml`: Siteyi yayınlar; ana sayfa, oyun dosyası ve Three.js bağımlılığını kontrol eder.
- `.github/workflows/build-apk.yml`: Android APK derlemesini yürütür.

Oyun kayıtları tarayıcının `localStorage` alanında tutulur. Aynı tarayıcı ve site adresi kullanıldığında ana sayfadan oyuna geçmek kayıt alanını değiştirmez.

## Test notu

GitHub Actions dağıtımı başarılı olsa bile gerçek cihazda açılış, dokunmatik kontroller, kayıt/yükleme ve performans ayrıca kontrol edilmelidir. Derleme sonucu tek başına oyun içi test yerine geçmez.

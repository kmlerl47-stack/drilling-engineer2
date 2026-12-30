# DRILLING ENGINEER — APK Hazırlama Paketi (Beyaz & Mavi Tema)

Bu paket, uygulamanın **%100 çevrimdışı çalışan web/PWA kaynaklarını (`www/`)** ve **Capacitor Android yapılandırmasını (`android-capacitor/`)** içerir.

## Yöntem 1: Bilgisayarda 2 Komutta Yerel `.apk` Üretme (Önerilen)
1. Node.js ve Android Studio kurulu bir bilgisayarda `android-capacitor` klasörüne girin.
2. Şu komutları çalıştırın:
   ```bash
   npm install
   npx cap add android
   npx cap sync android
   npx cap open android
   ```
3. Android Studio açılınca: **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. Çıkan `app-debug.apk` dosyasını telefonunuza aktarıp kurun.

## Yöntem 2: PWABuilder ile Tarayıcıdan APK Üretme
1. `www/` klasöründeki dosyaları GitHub Pages, Netlify veya Vercel'e yükleyin.
2. Yayındaki HTTPS adresini `pwabuilder.com` adresine girin.
3. **Package for stores → Android** ile `.apk` paketini indirin.

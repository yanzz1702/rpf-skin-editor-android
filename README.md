# RPFSkinEditor — Proyek Android (APK)

Cara mendapatkan APK tanpa install Android Studio:
1. Buat repository baru di GitHub, upload SELURUH isi folder ini (termasuk folder `.github`).
2. Buka tab **Actions** → *Build RPFSkinEditor APK* → **Run workflow** (atau otomatis saat push).
3. Setelah hijau, unduh artifact **RPFSkinEditor-Android** → `RPFSkinEditor.apk`.

Rilis publik / Google Play (WAJIB pakai kunci milik Anda sendiri, simpan baik-baik):
```
keytool -genkeypair -v -keystore rpfskineditor.jks -alias rpfskineditor -keyalg RSA -keysize 2048 -validity 10000
base64 -w0 rpfskineditor.jks      # hasilnya masukkan ke Secret
```
Di GitHub → Settings → Secrets and variables → Actions, buat:
`KEYSTORE_BASE64`, `KEYSTORE_PASSWORD` (password store = password key), `KEY_ALIAS` (rpfskineditor).
Workflow lalu menghasilkan `RPFSkinEditor.apk` dan `RPFSkinEditor.aab` (untuk Play Store) bertanda tangan resmi.
Jangan ganti keystore antar versi, atau pengguna tidak bisa update.

Build lokal: `npm install && npx cap sync android && cd android && ./gradlew assembleRelease` (butuh JDK 21 + Android SDK).
Naikkan `versionCode` di `android/app/build.gradle` setiap rilis baru.

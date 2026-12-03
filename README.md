# Aplikasi Saya (Android APK Project)

Proyek ini dibuat secara otomatis menggunakan **Web2APK Studio**.

## Cara Mendapatkan File .APK (Tanpa Install Android Studio)

1. Buat repositori baru di [GitHub](https://github.com/new).
2. Unggah (upload) semua file dan folder dari proyek ini ke repositori GitHub tersebut (termasuk folder tersembunyi `.github`).
3. Buka tab **Actions** di halaman repositori GitHub Anda.
4. Klik workflow **Build Android APK** yang sedang berjalan dan tunggu sekitar 2 menit hingga centang hijau muncul.
5. Unduh file APK pada bagian **Artifacts** di bagian bawah halaman hasil build.
6. Pindahkan file `app-debug.apk` ke HP Android Anda dan langsung install!

## Cara Build Lokal di Komputer (Opsional)

Jika Anda sudah menginstal Node.js, Java JDK 17, dan Android SDK:

```bash
npm install
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug
```
File APK akan muncul di: `android/app/build/outputs/apk/debug/app-debug.apk`

# Smart Home Android App

Aplikasi Android WebView untuk Smart Home Dashboard (MQTT).

## Cara Build APK

### 1. Buka Project di Android Studio
- Buka Android Studio
- Pilih **File > Open**
- Arahkan ke folder `c:\smart\android`
- Klik **OK** dan tunggu Gradle sync selesai

### 2. Tambah Icon App (Opsional)
- Klik kanan folder `res` > **New > Image Asset**
- Pilih gambar icon yang kamu mau
- Klik **Next > Finish**

### 3. Build APK
- Menu **Build > Build Bundle(s) / APK(s) > Build APK(s)**
- Tunggu proses selesai
- Klik **locate** pada notifikasi untuk menemukan file APK

### 4. Install ke HP
- Pindahkan APK ke HP via USB / WhatsApp / Google Drive
- Di HP: **Pengaturan > Keamanan > Izinkan sumber tidak dikenal**
- Buka file APK dan install

## Lokasi APK
```
android/app/build/outputs/apk/debug/app-debug.apk
```

## Struktur Project
```
android/
├── app/
│   ├── src/main/
│   │   ├── assets/
│   │   │   └── index.html          ← Dashboard HTML (dari c:\smart\index.html)
│   │   ├── java/com/smarthome/app/
│   │   │   └── MainActivity.java   ← Activity utama WebView
│   │   ├── res/
│   │   │   ├── layout/activity_main.xml
│   │   │   ├── values/strings.xml
│   │   │   ├── values/themes.xml
│   │   │   └── values/colors.xml
│   │   └── AndroidManifest.xml
│   └── build.gradle
├── build.gradle
├── settings.gradle
└── gradle.properties
```

## Catatan
- App membutuhkan koneksi internet untuk MQTT WebSocket
- Minimum Android 5.0 (API 21)
- Status bar dan navigation bar berwarna gelap sesuai tema dashboard

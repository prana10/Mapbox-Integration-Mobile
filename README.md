# Mapbox Integration Project

Project ini adalah implementasi integrasi Mapbox untuk aplikasi mobile dengan dukungan Android dan iOS. Project ini mengikuti dokumentasi resmi Mapbox untuk "Getting Started" dan "User Location".

## 📋 Status Project

- ✅ **Setup Project** - Project structure sudah dibuat
- 🔄 **Getting Started** - Dalam proses implementasi
- 🔄 **User Location** - Dalam proses implementasi

## 🏗️ Struktur Project

```
MapboxIntegration/
├── android/                 # Android project
│   ├── app/
│   │   ├── build.gradle.kts
│   │   ├── src/main/
│   │   │   ├── AndroidManifest.xml
│   │   │   ├── java/id/co/garyle/mapbox/integration/android/
│   │   │   │   ├── MainActivity.kt
│   │   │   │   └── ui/theme/
│   │   │   └── res/
│   │   └── proguard-rules.pro
│   ├── build.gradle.kts
│   ├── gradle/
│   └── settings.gradle.kts
└── ios/                     # iOS project
    └── ios/
        ├── ios/
        │   ├── Assets.xcassets/
        │   ├── ContentView.swift
        │   ├── Info.plist
        │   └── iosApp.swift
        ├── ios.xcodeproj/
        ├── iosTests/
        └── iosUITests/
```

## 🚀 Getting Started

### Prerequisites

- **Android Development:**
  - Android Studio (latest version)
  - Android SDK (API level 21+)
  - Kotlin support
  - Gradle 8.0+

- **iOS Development:**
  - Xcode (latest version)
  - iOS 12.0+
  - Swift 5.0+

### Setup Mapbox

1. **Daftar akun Mapbox:**
   - Kunjungi [Mapbox](https://www.mapbox.com/)
   - Buat akun dan dapatkan access token

2. **Konfigurasi Access Token:**
   - Android: Tambahkan token di `android/app/src/main/res/values/strings.xml`
   - iOS: Tambahkan token di `ios/ios/Info.plist`

### Installation

#### Android

```bash
cd android
./gradlew build
```

#### iOS

```bash
cd ios
open ios.xcodeproj
```

## 📱 Features yang akan diimplementasi

### Phase 1: Getting Started
- [ ] Setup Mapbox SDK
- [ ] Konfigurasi access token
- [ ] Menampilkan peta dasar
- [ ] Konfigurasi style peta

### Phase 2: User Location
- [ ] Request permission lokasi
- [ ] Menampilkan lokasi user saat ini
- [ ] Update lokasi real-time
- [ ] Custom marker untuk lokasi user

## 🛠️ Development

### Android Development

```bash
# Build project
cd android
./gradlew assembleDebug

# Run tests
./gradlew test

# Clean build
./gradlew clean
```

### iOS Development

```bash
# Build project
cd ios
xcodebuild -project ios.xcodeproj -scheme ios build

# Run tests
xcodebuild -project ios.xcodeproj -scheme ios test
```

## 📚 Dokumentasi

- [Mapbox Android SDK](https://docs.mapbox.com/android/)
- [Mapbox iOS SDK](https://docs.mapbox.com/ios/)
- [Getting Started Guide](https://docs.mapbox.com/android/maps/guides/get-started/)
- [User Location Guide](https://docs.mapbox.com/android/maps/guides/location/)

## 🔧 Konfigurasi

### Android Configuration

Tambahkan dependencies di `android/app/build.gradle.kts`:

```kotlin
dependencies {
    implementation "com.mapbox.maps:android:10.x.x"
    implementation "com.mapbox.extension:maps:10.x.x"
}
```

### iOS Configuration

Tambahkan Mapbox SDK melalui Swift Package Manager atau CocoaPods.

## 📝 Notes

- Project ini menggunakan Kotlin untuk Android dan Swift untuk iOS
- Mengikuti best practices dari dokumentasi resmi Mapbox
- Struktur project sudah siap untuk development

## 🤝 Contributing

1. Fork project ini
2. Buat feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit perubahan (`git commit -m 'Add some AmazingFeature'`)
4. Push ke branch (`git push origin feature/AmazingFeature`)
5. Buat Pull Request

## 📄 License

Project ini menggunakan license yang sama dengan Mapbox SDK.

## 📞 Support

Untuk pertanyaan atau bantuan, silakan buat issue di repository ini atau konsultasi dokumentasi resmi Mapbox.

# Osei VPN - Android Application

A premium, futuristic VPN application for Android phones and tablets with a cyberpunk-inspired UI design.

## 🎨 Features

- ✨ **Futuristic Dark Neon UI** - Purple/Cyan theme with glassmorphism effects
- 🌍 **Multi-Server Support** - Ghana, US, UK, Germany, Singapore, Netherlands
- 📊 **Real-time Monitoring** - Download/Upload speeds, live connection timer
- 🛡️ **Security Features** - Kill switch, DNS protection, no-logs policy
- 🇬🇭 **Ghana Network Optimized** - MTN, Telecel, AT support with 4G/5G
- 📱 **Smooth Animations** - Professional glowing effects and transitions
- 🔐 **Biometric Security** - Fingerprint/PIN lock support
- ⚡ **Performance** - Fast startup, low RAM, battery optimized

## 🛠️ Tech Stack

- **Language**: Kotlin
- **UI Framework**: Jetpack Compose with Material 3
- **Architecture**: MVVM with Clean Architecture
- **Dependency Injection**: Hilt
- **Database**: Room
- **Async**: Kotlin Coroutines & Flow
- **Networking**: Retrofit + OkHttp
- **VPN**: Android VpnService API
- **Minimum SDK**: Android 8 (API 26)
- **Target SDK**: Android 14+ (API 34+)

## 📁 Project Structure

```
android/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/oseivpn/
│   │   │   │   ├── data/
│   │   │   │   │   ├── local/
│   │   │   │   │   │   ├── dao/
│   │   │   │   │   │   ├── database/
│   │   │   │   │   │   ├── entity/
│   │   │   │   │   │   └── pref/
│   │   │   │   │   ├── remote/
│   │   │   │   │   │   ├── api/
│   │   │   │   │   │   └── model/
│   │   │   │   │   └── repository/
│   │   │   │   ├── domain/
│   │   │   │   │   ├── models/
│   │   │   │   │   ├── repository/
│   │   │   │   │   └── usecase/
│   │   │   │   ├── di/
│   │   │   │   ├── ui/
│   │   │   │   │   ├── common/
│   │   │   │   │   │   ├── components/
│   │   │   │   │   │   ├── theme/
│   │   │   │   │   │   └── animation/
│   │   │   │   │   ├── features/
│   │   │   │   │   │   ├── home/
│   │   │   │   │   │   ├── servers/
│   │   │   │   │   │   ├── stats/
│   │   │   │   │   │   ├── settings/
│   │   │   │   │   │   └── nav/
│   │   │   │   ├── service/
│   │   │   │   │   └── VpnService.kt
│   │   │   │   └── utils/
│   │   │   ├── res/
│   │   │   │   ├── values/
│   │   │   │   ├── drawable/
│   │   │   │   └── mipmap/
│   │   │   └── AndroidManifest.xml
│   │   └── test/
│   ├── build.gradle.kts
│   └── proguard-rules.pro
├── build.gradle.kts
└── settings.gradle.kts
```

## 🚀 Getting Started

### Requirements

- Android Studio 2023.3 (Giraffe) or newer
- JDK 11 or higher
- Android SDK 26+ (API Level 26)
- Gradle 8.0+
- Minimum 4GB RAM

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/oseisolo39-bot/Osei-Vpn-.git
   cd android
   ```

2. **Open in Android Studio**
   - File → Open → Select `android` directory
   - Wait for Gradle sync to complete

3. **Build and Run**
   ```bash
   ./gradlew assembleDebug          # Build debug APK
   ./gradlew installDebug            # Install on device/emulator
   ./gradlew assembleRelease         # Build release APK
   ```

4. **Run on Device**
   - Connect Android phone (API 26+)
   - Enable USB Debugging
   - Run app from Android Studio

## 📱 UI Screens

### 1. Home Screen (Dashboard)
- Large glowing VPN connect button
- Animated connection status indicator
- Real-time speed monitoring (Download/Upload)
- Connection timer
- Current VPN IP display
- Quick access to servers and settings

### 2. Servers Screen
- Server cards with country flags
- Ping latency display
- Favorite/bookmark servers
- Connection status indicator
- Smooth card animations
- Search and filter functionality

### 3. Statistics Screen
- Daily usage charts
- Total data usage
- Session history
- Connection logs
- Peak hours analysis
- Export statistics

### 4. Settings Screen
- VPN protocols (OpenVPN, WireGuard)
- Kill switch toggle
- DNS protection settings
- Auto-reconnect options
- Biometric authentication
- App lock settings
- About and support

## 🎨 Design System

### Colors
- **Primary**: `#9D4EDD` (Neon Purple)
- **Secondary**: `#00F5FF` (Cyan Glow)
- **Background**: `#0A0E27` (Deep Space)
- **Surface**: `#1A1F3A` (Dark Card)
- **Error**: `#FF006E` (Neon Pink)

### Typography
- **Display**: Roboto Mono
- **Heading**: Roboto Bold
- **Body**: Roboto Regular

### Components
- Glassmorphism cards with blur effect
- Glowing animated borders
- Smooth state transitions
- Space-themed backgrounds
- Neon glow effects on interactive elements

## 🔐 Security Features

- **No-Logs Policy**: No activity/connection logs stored
- **Encrypted Storage**: Sensitive data encrypted using EncryptedSharedPreferences
- **Kill Switch**: Auto-disconnect if VPN drops
- **DNS Protection**: Prevents DNS leaks
- **Biometric Lock**: Fingerprint/Face authentication
- **Secure Tunnel**: Military-grade encryption

## ⚡ Performance Optimizations

- **Startup Time**: < 2 seconds
- **Memory Usage**: ~30-50MB
- **APK Size**: ~25-30MB (release build)
- **Battery**: Optimized with WorkManager for background tasks
- **Animation FPS**: Smooth 60fps
- **Network**: Efficient connection pooling

## 🌍 Ghana Network Support

Optimized for:
- **MTN Ghana** - Stable 4G/5G
- **Telecel Ghana** - Fast reconnection
- **AT Ghana** - Low latency

Features:
- Smart reconnect logic
- Low data mode
- Fast streaming optimization
- Gaming latency optimization

## 📝 Build Configuration

### Gradle Dependencies (Key)

```gradle
// Jetpack Compose
implementation("androidx.compose.ui:ui:1.6.0")
implementation("androidx.compose.material3:material3:1.1.0")

// Hilt
implementation("com.google.dagger:hilt-android:2.48")
kapt("com.google.dagger:hilt-compiler:2.48")

// Room
implementation("androidx.room:room-runtime:2.6.0")
kapt("androidx.room:room-compiler:2.6.0")

// Coroutines
implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.7.0")

// Retrofit
implementation("com.squareup.retrofit2:retrofit:2.10.0")

// VPN Service
implementation("androidx.vpn:vpn:1.0.0-alpha01")
```

## 🧪 Testing

```bash
# Run unit tests
./gradlew test

# Run instrumented tests
./gradlew connectedAndroidTest

# With coverage
./gradlew testDebugUnitTestCoverage
```

## 📦 Release Build

```bash
# Generate release APK
./gradlew assembleRelease

# Generate AAB (for Play Store)
./gradlew bundleRelease

# Sign release build
./gradlew assembleRelease -Pandroid.injected.signing.store.file=keystore.jks
```

## 🔄 CI/CD

- GitHub Actions workflow for automated builds
- Automated testing on every push
- APK generation on releases
- Beta distribution via GitHub releases

## 📄 License

CC0 1.0 Universal (Public Domain)

## 👥 Contributing

Contributions welcome! Please follow the code style and submit pull requests.

## 📞 Support

For issues and feature requests, open an issue on GitHub.

---

**Version**: 1.0.0  
**Last Updated**: 2024  
**Status**: In Development

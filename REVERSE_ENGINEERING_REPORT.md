# 🔬 Reverse Engineering Report: Manus AI (tech.butterfly.app)

## 📋 Application Overview

| Property | Value |
|----------|-------|
| **Package Name** | `tech.butterfly.app` |
| **App Name** | Manus |
| **Version** | 26.6.2 (versionCode: 366) |
| **Min SDK** | 24 (Android 7.0) |
| **Target SDK** | 36 (Android 16) |
| **Framework** | Flutter (Dart) |
| **Developer** | BUTTERFLY EFFECT PTE. LTD. |
| **APK Type** | XAPK Bundle (split APKs) |
| **Total Size** | ~126 MB |

---

## 🏗️ Architecture Analysis

### APK Structure
The application is distributed as an **XAPK bundle** containing:
- `tech.butterfly.app.apk` — Base APK (Dex code + resources)
- `config.arm64_v8a.apk` — ARM64 native libraries
- `config.hdpi.apk` — HDPI density resources

### DEX Files
The base APK contains **6 DEX files** (classes.dex through classes6.dex), indicating a large codebase with **35,024+ smali classes**.

### Flutter Framework
- Built with **Flutter 3.41.8** (stable channel)
- Git hash: `02085feb3f`
- Impeller rendering: **Disabled**
- Main Dart code compiled in `libapp.so` (25MB ARM64 ELF)
- Dart VM: `libflutter.so` (11MB)

---

## 🔐 Security Analysis

### Native Libraries Security

| Library | Size | Canary | NX | PIE | Stripped | Notes |
|---------|------|--------|-----|-----|----------|-------|
| `libapp.so` | 25MB | ❌ | ✅ | ✅ | ✅ | Flutter Dart code - NO stack canary! |
| `libflutter.so` | 11MB | ✅ | ✅ | ✅ | ✅ | Flutter engine |
| `libe568.so` | 1.3MB | ✅ | ✅ | ✅ | ✅ | Encryption/protection lib |
| `libsigner.so` | 1.1MB | ✅ | ✅ | ✅ | ✅ | Code signing |
| `libpairipcore.so` | 580KB | ✅ | ✅ | ✅ | ✅ | PairIP protection |
| `libfp.so` | 55KB | ✅ | ✅ | ✅ | ✅ | FingerprintJS Pro |
| `libsentry.so` | 719KB | ✅ | ✅ | ✅ | ✅ | Sentry error tracking |
| `libsentry-android.so` | 17KB | ✅ | ✅ | ✅ | ✅ | Sentry Android |
| `libpdfium.so` | 4.9MB | ✅ | ✅ | ✅ | ✅ | PDF rendering |
| `libpdfrx.so` | 347KB | ✅ | ✅ | ✅ | ✅ | PDF viewer |
| `libsqlite3.so` | 1.5MB | ❌ | ✅ | ✅ | ✅ | SQLite - NO stack canary! |
| `libdartjni.so` | 121KB | ✅ | ✅ | ✅ | ✅ | Dart JNI bridge |
| `libdatastore_shared_counter.so` | 51KB | ❌ | ✅ | ✅ | ✅ | NO stack canary! |

### ⚠️ Security Findings

1. **Stack Canary Missing in libapp.so** — The main Flutter compiled code lacks stack canary protection, making it potentially vulnerable to buffer overflow attacks.

2. **Stack Canary Missing in libsqlite3.so and libdatastore_shared_counter.so** — These libraries also lack stack canary protection.

3. **All libraries are stripped** — No debug symbols, which is good for security but makes reverse engineering harder.

4. **PairIP Protection** — The app uses Google Play's PairIP integrity protection (`com.pairip.application.Application`), which verifies the app hasn't been tampered with.

5. **FingerprintJS Pro** — Device fingerprinting is implemented via `libfp.so` and `com.fingerprintjs.android.fpjs_pro_internal`, used for bot detection and device identification.

6. **Sentry DSN Exposed** — The Sentry Data Source Name is hardcoded:
   ```
   https://0ad3e52dcf45eeaa1246f50a96d6f903@sentry.prod.ops.butterfly-effect.dev/50
   ```

---

## 🌐 Network & API Analysis

### API Endpoints Discovered

| Endpoint | Purpose |
|----------|---------|
| `https://api.manus.im` | Main API server |
| `wss://api.manus.im` | WebSocket connection (real-time) |
| `https://app-builder.manus.im` | App builder service |
| `https://open.manus.ai/docs/...` | API documentation |
| `https://manus.app/share/...` | Session sharing |
| `https://help.manus.im` | Help center |
| `https://vida.butterfly-effect.dev` | Internal service (Butterfly Effect) |
| `https://files.manuscdn.com/assets/...` | CDN assets |

### Deep Links & URL Schemes

| Scheme/Host | Purpose |
|-------------|---------|
| `manusapp://` | Primary deep link |
| `manusappim://` | Instant messaging deep link |
| `manusappim2://` through `manusappim5://` | Alternate IM links |
| `manusappcollab://` | Collaboration deep link |
| `manusappinvite://` | Invitation deep link |
| `https://applink.manus.im` | App Links (auto-verify) |
| `https://manus.go.link` | Branch.io deep links |
| `https://manus.im/webinstall/manus/` | Web install |
| `msauth://tech.butterfly.app` | Microsoft OAuth callback |

### Third-Party Services

| Service | Purpose |
|---------|---------|
| **Firebase** | Auth, Messaging, Analytics, Remote Config |
| **Microsoft Identity** | OAuth authentication (MSAL) |
| **Google OAuth** | Sign-in |
| **Facebook SDK** | Social features + advertising |
| **Sentry** | Error tracking & crash reporting |
| **Amplitude** | Product analytics |
| **RevenueCat** | In-app purchases & subscriptions |
| **FingerprintJS Pro** | Device fingerprinting |
| **Branch.io** | Deep linking & attribution |
| **Google Play Billing** | In-app purchases |
| **Google Play Integrity** | App tampering detection |
| **hCaptcha / Turnstile** | Bot protection |
| **Apache Tika** | File type detection & parsing |

### Firebase API Key
```
AIzaSyDB-hrawQmi-hyeAcMu8Bbz_X7Cm2RcZQI
```
> Note: Firebase API keys are designed to be public and are restricted via Firebase security rules.

---

## 📱 Permissions Analysis

| Permission | Risk Level | Purpose |
|------------|-----------|---------|
| `INTERNET` | 🟡 Standard | Network access |
| `ACCESS_NETWORK_STATE` | 🟢 Low | Check connectivity |
| `CAMERA` | 🔴 High | Photo/video capture |
| `RECORD_AUDIO` | 🔴 High | Voice input/recording |
| `FOREGROUND_SERVICE` | 🟡 Standard | Background tasks |
| `FOREGROUND_SERVICE_MICROPHONE` | 🔴 High | Background audio recording |
| `FOREGROUND_SERVICE_DATA_SYNC` | 🟡 Standard | Background data sync |
| `READ_MEDIA_IMAGES` | 🔴 High | Access photos (Android 13+) |
| `READ_MEDIA_VIDEO` | 🔴 High | Access videos (Android 13+) |
| `READ_MEDIA_VISUAL_USER_SELECTED` | 🟡 Standard | Partial photo access (Android 14+) |
| `WRITE_EXTERNAL_STORAGE` | 🟡 Standard | File storage (legacy, SDK ≤29) |
| `READ_EXTERNAL_STORAGE` | 🟡 Standard | File access (legacy, SDK ≤32) |
| `WAKE_LOCK` | 🟢 Low | Keep device awake |
| `POST_NOTIFICATIONS` | 🟢 Low | Push notifications |
| `VIBRATE` | 🟢 Low | Haptic feedback |
| `RECEIVE_BOOT_COMPLETED` | 🟢 Low | Auto-start on boot |
| `USE_BIOMETRIC` | 🟡 Standard | Biometric authentication |
| `USE_FINGERPRINT` | 🟡 Standard | Fingerprint auth |
| `NFC` | 🟡 Standard | NFC tag reading |
| `com.google.android.gms.permission.AD_ID` | 🟡 Standard | Advertising ID |
| `ACCESS_ADSERVICES_*` | 🟡 Standard | Ad services (Android 13+) |
| `com.android.vending.BILLING` | 🟡 Standard | In-app purchases |
| `com.google.android.c2dm.permission.RECEIVE` | 🟢 Low | FCM push notifications |

---

## 🔑 Components Analysis

### Activities (Exported)
1. **`tech.butterfly.app.MainActivity`** — Main launcher activity (Flutter)
2. **`tech.butterfly.app.ShareActivity`** — Handles incoming shares (all file types)
3. **`com.microsoft.identity.client.BrowserTabActivity`** — MSAL OAuth callback
4. **`com.linusu.flutter_web_auth_2.CallbackActivity`** — OAuth web callback

### Services
1. **`com.pravera.flutter_foreground_task.service.ForegroundService`** — Foreground task (microphone)
2. **`tech.butterfly.app.UploadKeepAliveService`** — Upload background service

### Content Providers
1. **`androidx.core.content.FileProvider`** — File sharing (cache + files dirs only)

### Broadcast Receivers
1. **`com.pravera.flutter_foreground_task.service.RebootReceiver`** — Boot completed + package replaced

---

## 🛡️ Protection Mechanisms

1. **Google Play Integrity (PairIP)** — Runtime app integrity verification
2. **FingerprintJS Pro** — Device fingerprinting for bot detection
3. **hCaptcha / Cloudflare Turnstile** — Anti-bot protection
4. **Code Obfuscation** — ProGuard/R8 applied (class names obfuscated)
5. **Flutter Compilation** — Dart code compiled to native (AOT), harder to decompile
6. **SSL Pinning** — Network security config enforces system CAs only in production
7. **Stack NX + PIE** — All native libraries use NX (non-executable stack) and PIE (position-independent)

---

## 🔧 Tools Used

| Tool | Version | Purpose |
|------|---------|---------|
| **apktool** | 2.10.0 | APK decompilation & resource extraction |
| **jadx** | 1.5.1 | DEX to Java decompilation |
| **radare2** | 6.1.5 | Native binary analysis |
| **strings** | GNU | String extraction |
| **androguard** | 4.1.3 | Python APK analysis |
| **binwalk** | — | Binary analysis |
| **APKiD** | 3.1.0 | Packer/protector detection |

---

## 📊 Summary

### App Stack
- **Frontend**: Flutter/Dart (AOT compiled)
- **Backend**: `api.manus.im` (REST + WebSocket)
- **CDN**: `files.manuscdn.com` (CloudFront)
- **Auth**: Firebase Auth + Google OAuth + Microsoft MSAL
- **Analytics**: Amplitude + Firebase Analytics
- **Payments**: RevenueCat + Google Play Billing
- **Security**: PairIP + FingerprintJS + hCaptcha + Sentry

### Risk Assessment
- **Overall Security**: 🟡 Moderate
- **Data Exposure**: 🟡 API keys hardcoded (Firebase, Sentry DSN)
- **Privacy**: 🟡 Extensive permissions (camera, microphone, media, NFC)
- **Anti-Tampering**: 🟢 Good (PairIP, FingerprintJS, code obfuscation)
- **Network Security**: 🟢 Good (system CA trust, HTTPS endpoints)
- **Native Security**: 🟡 libapp.so missing stack canary protection


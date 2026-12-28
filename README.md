# 🛡️ KidTube Guard (حارس الأطفال)

A lightweight, kid-safe Android YouTube controller wrapped in a hardened **WebView**. Parents control daily screen time, bedtime schedules, allowed content categories, and custom approved videos — while kids watch strictly **inside the app** without ever escaping to the YouTube app or external browser.

**Platform:** Android 8.0+ (API 26–35) • **Languages:** Arabic (RTL) & English (LTR) • **Default Parent PIN:** `1234`

## ✨ Key Features

| Feature | Description |
| :--- | :--- |
| **Strict In-App Playback** | Plays videos via privacy-enhanced `youtube-nocookie.com/embed` with no recommendation sidebar. Blocks `youtube.com/watch`, `youtu.be`, and `intent://` links so kids stay inside the app. |
| **PIN-Protected Parent Mode** | 4-digit PIN gate (default starter PIN: `1234`, changeable in Settings) separating Kid Mode from all controls. |
| **Multiple Kid Profiles** | Separate daily time limits, allowed categories, watch history, favorites, and reward stars per child. |
| **Screen Time & Bedtime Rules** | Daily limit slider (5–180 min), quick presets, optional allowed hours window, weekend bonus mode (+30 min), and "count only while watching" toggle. |
| **Eye-Break Reminders** | Configurable automatic rest breaks (every 15/20/30/45 min) that gently pause the timer while kids rest their eyes. |
| **Categories, Cartoons & Custom Topics** | 8 starter categories (including **Cartoons & Movies** and **Arabic Learning**) plus a custom category builder to create your own topics with emoji and color themes. |
| **Kid-Safe Search & Favorites** | Search works strictly inside approved videos; kids can heart favorite videos for quick replay. |
| **Bilingual RTL / LTR UI** | Full **Arabic (Cairo font)** and **English (Inter font)** interface with instant switching and responsive layouts for small phones, foldables, landscape video, and tablets. |
| **Safe-Area & Adaptive Icon** | Proper `WindowInsetsCompat` system-bar padding (no overlap with status bar or notch) plus a custom vector adaptive launcher icon. |

## 📦 Download & Install the APK

1. Open the **Actions** tab in this repository: https://github.com/ra2fet/KidTubeGuard-Android/actions
2. Click the latest green **Build Android APK** workflow run.
3. Download **`KidTubeGuard-debug-apk`** from **Artifacts**.
4. Unzip the file and install `app-debug.apk` on your Android phone or tablet (allow *Install unknown apps* when prompted).

> **Tip for Parents:** Enable **Android App Pinning** (*Settings → Security & privacy → App pinning*) after opening KidTube Guard so children cannot swipe out to other apps.

## ☁️ Automated Cloud Build (GitHub Actions)

This repository keeps the Android project inside `KidTubeGuard-Android.zip`. Whenever you push an updated `KidTubeGuard-Android.zip` to `main` (or manually trigger **Run workflow**), `.github/workflows/build-apk.yml` automatically:

1. Unzips `KidTubeGuard-Android.zip`
2. Sets up **JDK 17** and **Gradle 8.10.2**
3. Compiles `app/build/outputs/apk/debug/app-debug.apk`
4. Uploads the installable **`KidTubeGuard-debug-apk`** artifact

## 🛠️ Build Locally (Android Studio)

1. Unzip `KidTubeGuard-Android.zip`.
2. Open the extracted `KidTubeGuard-Android/` folder in **Android Studio**.
3. Wait for Gradle sync to finish.
4. Select **Build → Build Bundle(s) / APK(s) → Build APK(s)**.

## 📁 Project Structure (Inside `KidTubeGuard-Android.zip`)

```text
KidTubeGuard-Android/
├── app/
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml                  # Multi-screen & safe WebView config
│       ├── assets/kidtube_guard.html            # Kid Mode & Parent Controls UI
│       ├── java/com/kidtubeguard/app/
│       │   └── MainActivity.kt                  # Edge-to-edge insets & URL blocker
│       └── res/
│           ├── drawable/                        # Adaptive vector launcher icon
│           ├── mipmap-anydpi-v26/               # Adaptive icon definitions
│           ├── values/                          # Default strings & theme
│           └── values-ar/strings.xml            # Arabic app name (حارس الأطفال)
├── build.gradle.kts
├── gradle.properties
└── settings.gradle.kts
```

## 🔒 Privacy & Local Storage

All profiles, custom PINs, allowed categories, watch logs, and added videos are stored **locally on the device** (`localStorage` inside Android WebView). No accounts, servers, or external tracking are required.

## 🇸🇦 ملخص سريع

تطبيق أندرويد آمن للتحكم في يوتيوب للأطفال داخل مشغّل مدمج بالكامل يمنع الخروج إلى تطبيق يوتيوب. يتيح للأهل تحديد وقت المشاهدة اليومي، جدول ساعات الاستخدام، تفعيل أو إيقاف أفلام الكرتون، إنشاء تصنيفات مخصصة، تفعيل استراحة العين التلقائية، وإضافة روابط يوتيوب معتمدة — بواجهة عربية وإنجليزية متوافقة مع جميع أحجام الشاشات. الرمز الافتراضي للوحة الأهل: **`1234`**.

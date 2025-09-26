# Kindle IoT (barebones)

Barebones Android app (Kotlin + Jetpack Compose). Package: `com.summerlandsoftware.iot.kindle`

## Build requirements
- Android Studio (Hedgehog+ recommended)
- Android Gradle Plugin 8.5.x
- Kotlin 2.0.x
- **SDKs**: Android SDK Platform 35 (Android 15). If you don't have 35 yet, set `compileSdk`/`targetSdk` to 34 in `app/build.gradle.kts`.

## Build & run
1. Open the folder in Android Studio and let it sync (it will generate the Gradle wrapper).
2. Select **Run ▶** to install on a connected device or emulator.

### CLI (after Studio generates the wrapper)
```bash
./gradlew :app:assembleDebug
./gradlew :app:installDebug
```

## Kindle Fire (Amazon Fire) deployment
1. On the Fire device: **Settings → Device Options → About**; tap `Serial Number` 7× to enable **Developer Options**.
2. In **Developer Options**: enable **ADB** (and optionally **Apps from Unknown Sources**).
3. Connect via USB; on your Linux host:
   ```bash
   adb devices
   adb install -r app/build/outputs/apk/debug/app-debug.apk
   ```
   If `adb` is not found, install `android-tools-adb` (Debian/Ubuntu) or your distro equivalent.

## Notes
- Internet permission is declared by default.
- Single-Activity, Jetpack Compose, Material3.
- If SDK 35 isn't installed yet, temporarily change:
  ```kotlin
  compileSdk = 34
  targetSdk = 34
  ```
  in `app/build.gradle.kts`.

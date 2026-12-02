# NEON RIFT Android project

This is a native Android wrapper for the existing NEON RIFT HTML game.

## Project layout
- `settings.gradle` and root `build.gradle`: Android Gradle project configuration.
- `app/build.gradle`: Android application module.
- `app/src/main/AndroidManifest.xml`: launcher activity and app permissions.
- `app/src/main/java/com/neonrift/game/MainActivity.kt`: Android WebView activity.
- `app/src/main/assets/index.html`: original NEON RIFT game.

## Build
Use JDK 17 and Android Gradle Plugin 8.7.3 (Gradle 8.9), with Android SDK platform 35 installed.
Build the debug APK with `gradle :app:assembleDebug` or the builder's Android/Gradle build action.
The APK output is `app/build/outputs/apk/debug/app-debug.apk`.

Important: import/extract the ZIP so `settings.gradle` is at the project root. Do not upload the ZIP as a single source file, and do not leave the project nested inside an extra folder.

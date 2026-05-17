# Namma-Vastra Android Project

Production-ready starter for a VTU internship portfolio app built with Kotlin, Jetpack Compose, Firebase-ready data wiring, image upload flow, gallery, trend board, WhatsApp inquiry, price calculator, and bottom navigation.

## What Is Included

- Jetpack Compose Material 3 UI
- MVVM-style state management with `AppViewModel`
- Gallery with demo projects and user-added image projects
- Upload screen using Android photo picker
- Trend board for technology demand tracking
- WhatsApp inquiry intent using `wa.me`
- Price calculator with rate, hours, and complexity
- Firebase Firestore and Storage dependencies
- Firebase upload repository scaffold in `FirebasePortfolioRepository`

## Run In Android Studio

1. Open this folder in Android Studio:
   `C:\Users\Sachin\Downloads\project intern`
2. Let Gradle sync.
3. Run the `app` configuration on an emulator or Android device.

## Firebase Setup

The app runs immediately with local demo data. To connect real Firebase upload storage:

1. Create a Firebase Android app with package name `com.mindmatrix.vtu`.
2. Download `google-services.json`.
3. Place it in `app/google-services.json`.
4. Add this line to the plugins block in `app/build.gradle.kts`:

```kotlin
id("com.google.gms.google-services")
```

5. Replace the local `addPortfolioItem` flow with `FirebasePortfolioRepository.uploadPortfolioImage(...)`.

## Main Files

- `app/src/main/java/com/mindmatrix/vtu/MainActivity.kt`
- `app/src/main/java/com/mindmatrix/vtu/ui/MindMatrixApp.kt`
- `app/src/main/java/com/mindmatrix/vtu/ui/AppViewModel.kt`
- `app/src/main/java/com/mindmatrix/vtu/data/FirebasePortfolioRepository.kt`
- `app/src/main/java/com/mindmatrix/vtu/model/PortfolioItem.kt`
- `app/src/main/java/com/mindmatrix/vtu/model/TrendItem.kt`

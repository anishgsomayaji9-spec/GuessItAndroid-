# Guess it — Android project

This project wraps your uploaded Guess it HTML game in an Android WebView and adds native Android accelerometer support for tilt controls.

## Build the APK
1. Extract `GuessItAndroid-Project.zip`.
2. Open the `GuessItAndroid` folder in Android Studio.
3. Allow Gradle sync and install any Android SDK components requested.
4. Select **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. Android Studio will show a **locate** link. The APK is normally at `app/build/outputs/apk/debug/app-debug.apk`.

## Phone-only build
Open the extracted Gradle project in an Android IDE that supports Android Gradle projects, or upload it to a cloud Android build service.

## Included
- Original Guess it game HTML, styling, categories and game flow.
- Native Android accelerometer bridge for tilt-up = Correct and tilt-down = Pass.
- Existing swipe controls remain available.
- App ID: `com.example.guessit`

The device needs an accelerometer for tilt controls. Swipe controls remain available without one.

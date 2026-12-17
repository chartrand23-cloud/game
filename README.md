# Zombie Airlift

A 2D side-scrolling helicopter rescue game. Fly over a zombie-overrun city, bomb the undead, rescue survivors, and return them to base before your fuel runs out.

## Play in a browser

Open `index.html` in a modern browser. Use **WASD / arrow keys** to fly and **Space** to drop bombs; touch controls are shown on mobile.

## Android APK

The Android app wraps the game in a fullscreen, landscape WebView and works offline. The current debug APK is saved at [`dist/zombie-airlift.apk`](dist/zombie-airlift.apk). The APK is rebuilt automatically on pushes to `main` and is also available from the **Build Android APK** workflow's artifacts.

To build locally, install JDK 17, Gradle 8.9, and Android SDK platform 35/build-tools 35.0.0, then run:

```sh
gradle --no-daemon assembleDebug
```

The APK is written to `app/build/outputs/apk/debug/app-debug.apk`.

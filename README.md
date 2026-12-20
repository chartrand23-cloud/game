# Zombie Airlift 3D

An offline-capable, WebGL helicopter rescue game. Fly over a foggy city at dusk, rescue survivors from the streets, avoid the infected, and return to the helipad to refuel, repair, and upgrade your aircraft. The original 2D game is preserved on this branch as [`classic.html`](classic.html); the `main` branch is unchanged.

## Play

Open `index.html` in a modern browser with WebGL enabled. Use **A/D** or the arrow keys to strafe, **W/S** or up/down to climb and descend, **Space** to drop a rescue flare, and **H** to toggle altitude hold. Touch flight controls are available on phones.

## Android APK

The Android app loads the same self-contained game from `app/src/main/assets/index.html`; it uses no network-hosted libraries or assets and works offline. To build locally, install JDK 17, Gradle 8.9, and Android SDK platform 35/build-tools 35.0.0, then run:

```sh
gradle --no-daemon assembleDebug
```

The APK is written to `app/build/outputs/apk/debug/app-debug.apk`. The **Build Android APK** workflow runs on pushes to `main`; to build this feature branch, select it when manually running that workflow in GitHub Actions.

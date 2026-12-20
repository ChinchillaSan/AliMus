# AliMus

Dark offline-first Android music player prototype built with Kotlin and Jetpack Compose.

## Features in this starter
- Local audio library scan using Android MediaStore
- Play/pause playback
- Search local tracks
- Favorites for the current app session
- Dark UI, bottom navigation and mini-player
- GitHub Actions debug APK build

## Build
Push the project to the `main` branch or run **Build AliMus APK** manually in the GitHub Actions tab.

Download the APK:
1. Open the repository's **Actions** tab.
2. Open the latest successful **Build AliMus APK** run.
3. In **Artifacts**, download `AliMus-debug-apk`.
4. Extract the ZIP and install `app-debug.apk` on your Android phone.

## Notes
This is the first working foundation. Playlist persistence, background playback service, lyrics, visualizer, equalizer and full player screen are planned next.

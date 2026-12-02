# FootyPredict Android prototype

This is a native Android app prototype built with Kotlin + Jetpack Compose.

## Important status

The app UI is implemented, but the fixtures and probabilities shown are explicitly sample/demo content. It is **not yet connected to live fixture feeds, historical match data, xG or bookmaker odds**, so do not use the sample cards to place bets.

## Screens included
- Picks: sample ranked selection cards
- Fixtures: sample fixture list
- Performance: empty tracking overview
- Settings: data-source and prototype status

## Build APK (automated cloud build)
The project includes `.github/workflows/build-apk.yml` for a GitHub Actions build. When this project is pushed to a GitHub repository on the `main` branch, the workflow builds a debug APK and uploads it as an Actions artifact named `FootyPredict-debug-apk`.


## Local build
With Android Studio installed and SDK setup, open this folder as a project and run `gradle assembleDebug` or use Android Studio's Build > Build APK(s).


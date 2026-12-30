# Realm Wardens — PICO Vibe Lab Build

This repository contains the Android Gradle export for the Realm Wardens Unity application. The Unity source project remains in [SpatialSurvivorUnity](https://github.com/ultimetamr/SpatialSurvivorUnity).

This export uses a new application ID for the new Vibe Lab listing. Before generating a future export from the Unity source project, set its Android application identifier to `com.ultimetamr.realmwardens` so subsequent builds keep the same package name.

## Build configuration

- Application ID: `com.ultimetamr.realmwardens`
- App version: `2.7.5` (`versionCode` 26)
- Android Gradle Plugin: `8.10.1`
- Gradle Wrapper: `8.11.1`
- Java: 17
- Architecture: ARM64

The Gradle project root is the repository root. Run the wrapper from this directory, not from `AndroidCloud`.

```powershell
.\gradlew.bat --no-daemon :launcher:assembleRelease
```

```sh
./gradlew --no-daemon :launcher:assembleRelease
```

The APK is generated at `AndroidCloud/launcher/build/outputs/apk/release/launcher-release.apk`.

PICO runtime artifacts are pinned by URL and SHA-256 in `AndroidCloud/snapshot.json`. The root Gradle settings restore and verify those artifacts during configuration.

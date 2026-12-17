# FirstWave Music

A native Android YouTube Music client built with Kotlin, Jetpack Compose, Material 3 Expressive, Liquid Glass UI, and a C++/Oboe audiophile audio pipeline.

## Download

- **[Download from GitHub Releases](https://github.com/subhashmalaviya/Firstwave/releases/latest)** (`FirstWave-v5.4.1.apk`, `com.firstwave.music`, Android 7.0+ / API 24+, signed release build, ~39.3 MB)
  - Direct file: [FirstWave-v5.4.1.apk](https://github.com/subhashmalaviya/Firstwave/releases/download/v5.4.1/FirstWave-v5.4.1.apk)
  - SHA-256: `edb04e8eaa644b693103745d7bc031eff87b20f72b7c31e1b374a168aae4f2d1`

## Features

- **Streaming & Library:** YouTube Music browsing, search, playlist sync, offline downloads, and local device audio playback.
- **Audio Engine:** 15-band parametric EQ, AutoEQ headphone presets, Automix transitions, loudness normalization, and Bit-Perfect USB DAC output.
- **Lyrics & Visuals:** Real-time millisecond-synced lyrics, dynamic artwork theming, Liquid Glass chrome, and Spotify Canvas support.
- **Integrations:** Android Auto, Wear OS companion (`:wear`), Google Cast, Last.fm / ListenBrainz / Libre.fm scrobbling, Discord Rich Presence, and home-screen widgets.

## Building

### Debug APK

No signing key is required for debug builds:

```bash
./gradlew :app:assembleDebug
```

### Release APK

Release variants (`release` and `rawRelease`) require signing credentials provided via environment variables, `local.properties`, Gradle properties (`-PNAME=value`), or `.env` at the repository root:

- `SIGNING_KEY` (base64-encoded keystore), **or**
- `RELEASE_STORE_FILE`, `RELEASE_STORE_PASSWORD`, `RELEASE_KEY_ALIAS`, and `RELEASE_KEY_PASSWORD`

Build a universal Android 7.0+ (API 24+) release APK:

```bash
./gradlew :app:assembleRelease -PminSdk=24
```

### Unit Tests

```bash
./gradlew :app:testDebugUnitTest
```

## License

This project is licensed under the **GNU General Public License v3.0 (GPL-3.0)** — see [LICENSE](LICENSE).

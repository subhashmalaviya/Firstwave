# FirstWave Music

A customized Android YouTube Music client forked from [LastWave-Native](https://github.com/Clash-Projects/LastWave-Native), rebranded as **FirstWave Music** (`com.firstwave.music`).

## Changes in This Fork

- **Package & Branding:** Rebranded app name, widgets, export folders (`FirstWave`), deep-link scheme (`firstwave://`), and `applicationId` (`com.firstwave.music`).
- **Telemetry & Updater:** Upstream Sentry DSN defaults are cleared (`SENTRY_DSN` env var opts in), and the in-app updater defaults to disabled (`UPDATE_REPO` Gradle property / env var opts in) so builds are not overwritten by upstream releases.
- **Community Promos:** Removed upstream Telegram/Discord/donation popups while keeping full GPL-3.0 upstream attribution in Settings → About.

## Building

Debug build (no signing key required):

```bash
./gradlew :app:assembleDebug
```

Run unit tests:

```bash
./gradlew :app:testDebugUnitTest
```

Release builds require signing credentials via environment variables, `local.properties`, or `.env` (see `.env.example`):

- `SIGNING_KEY` (base64 keystore), or
- `RELEASE_STORE_FILE`, `RELEASE_STORE_PASSWORD`, `RELEASE_KEY_ALIAS`, `RELEASE_KEY_PASSWORD`

## License & Attribution

This project is licensed under the **GNU General Public License v3.0 (GPL-3.0)** — see [LICENSE](LICENSE).

Derived from [Clash-Projects/LastWave-Native](https://github.com/Clash-Projects/LastWave-Native) by the LastWave Authors, which builds upon [Metrolist](https://github.com/MetrolistGroup/Metrolist), [SimpMusic](https://github.com/maxrave-dev/SimpMusic), [InnerTune](https://github.com/z-huang/InnerTune), [Decent USB Audio Driver](https://github.com/silva96/decent-usb-audio-driver), [AutoEQ](https://github.com/jaakkopasanen/AutoEq), [NewPipe](https://github.com/TeamNewPipe/NewPipeExtractor), [SponsorBlock](https://sponsor.ajay.app/), and [LRCLIB](https://lrclib.net/). See [docs/credits.md](docs/credits.md).

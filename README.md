# Rin

<p align="center">
  <img src="app/src/main/res/mipmap-xxxhdpi/ic_launcher.png" width="120" alt="Rin icon" />
</p>

**Rin** is an Android anime & manga tracker, player and reader with a Liquid
Glass inspired interface. It is a rebranded fork of
[ReDantotsu](https://github.com/AsrOfficialDev/ReDantotsu), which itself is a
remake of [Dantotsu](https://github.com/ReDantotsu/Dantotsu).

This repository is the full application source: the Compose/View UI, the
AniList/MyAnimeList integration, the ExoPlayer-based video player, the manga and
novel readers, downloads, tracking, widgets, and the Aniyomi/Dantotsu-compatible
extension loader.

## What changed from upstream

Rin is a **rebrand**, not a rewritten app. Functional behaviour is retained so
that the existing extension ecosystem keeps working:

- Application name changed to **Rin** and a new launcher icon was added.
- `applicationId` changed to `app.rin` so it installs alongside the original.
- Root project and APK output names changed to `Rin`.
- README/NOTICE updated with upstream attribution.

The internal Kotlin namespace (`ani.dantotsu`), preference keys, OAuth scheme
(`redantotsu://`) and extension package conventions are intentionally left
unchanged for compatibility. See [NOTICE.md](NOTICE.md).

## Features

- Track anime and manga with AniList (and MyAnimeList ratings).
- Stream anime with a Media3/ExoPlayer based player (HLS, DASH, casts,
  subtitles, gestures, PiP).
- Read manga, light novels and local EPUB/MOBI/CBZ/FB2 files.
- Install third-party extensions to add sources.
- Downloads, notifications, widgets, backups and statistics.
- Liquid Glass UI with real-time blur, spring animations and dark/light themes.

## Extensions

Rin does **not** bundle any content sources. Extensions are separate APKs
published by third parties. Rin keeps the upstream extension loader so
compatible Aniyomi/Dantotsu extensions can be installed and managed from inside
the app. Rin hosts no anime or manga content.

## Building

Requirements:

- JDK 17+ (JDK 21 works)
- Android SDK Platform 35 and Build-Tools 35
- Gradle 8.11.1 (a wrapper is included)

```bash
# point Gradle at your SDK
echo "sdk.dir=/path/to/android-sdk" > local.properties

# build the F-Droid flavour (no Google/Firebase services needed)
./gradlew :app:assembleFdroidAlpha
```

The APK is written to `app/build/outputs/apk/fdroid/alpha/`.

The `google` flavour additionally needs a `google-services.json` for Firebase
Crashlytics/Analytics, so the `fdroid` flavour is recommended for local builds.

## License

Rin is distributed under the same **Unabandon Public License (UPL)** as the
upstream project. The UPL incorporates and extends the
[GNU General Public License v3.0](https://www.gnu.org/licenses/gpl-3.0.html),
and requires that the complete source code of distributed builds be publicly
available. See [LICENSE.md](LICENSE.md).

Because Rin is a derivative work, the original copyright notices and license
must be preserved. See [NOTICE.md](NOTICE.md) for full attribution.

## Disclaimer

Rin is a tracker/player front-end. It does not host, upload or distribute any
anime, manga or other copyrighted media. All metadata comes from public APIs
(AniList, MyAnimeList, Kitsu). Any media links are provided by third-party
extensions that are not affiliated with Rin. You are responsible for complying
with the laws of your country.

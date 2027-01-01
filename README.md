# Jellyfix

Personal patched build of [jellyfin-androidtv](https://github.com/jellyfin/jellyfin-androidtv):

- SRT/text subtitles without explicit positions render across the whole screen, so they can sit in the letterbox bars on 21:9 / 2.35:1 movies.
- Bundled `ChironGoRoundTC-300L.ttf` subtitle font (toggle in Settings → Customization → Subtitles), with font-metric compensation so the subtitle position matches the built-in font.
- App name is **Jellyfix**; package stays `org.jellyfin.androidtv.debug`, so it installs alongside the official app and updates in place.
- Release build (R8 minified, non-debuggable) for smooth poster-wall scrolling; the package still ends in `.debug` and is signed with a fixed keystore so updates install in place.
- Home-screen scroll optimizations: backdrop loading is debounced until scrolling settles, backdrops are decoded at 1920×1080 instead of full resolution, identical backdrop sets are skipped, and the row view cache is scaled with device RAM (low-RAM/<1.5 GB → 2, 2 GB → 4, 2.5 GB+ → 8) to reduce row rebinding while staying safe on low-RAM boxes. Poster images for the next rows are prefetched after the selection settles, using the exact card size so the Coil memory cache hits, to smooth the first scroll.
- Version name: `<upstream>-jellyfix.<workflow run number>` (for example `0.20.3-jellyfix.15`); versionCode is the upstream release code plus the Jellyfix build number, so newer builds always install over older ones.

## Files

- `jellyfix.patch` — cumulative patch against `jellyfin-androidtv` tag `v0.20.3`.
- `font/ChironGoRoundTC-300L.ttf` — copied into `app/src/main/res/font/chiron_go_round_tc_300l.ttf` during the build.
- `.github/workflows/build.yml` — builds and publishes the APK.

## How to build

Actions → **Build Jellyfix** → *Run workflow* → enter the upstream tag (e.g. `v0.20.3`).

The workflow:

1. checks out `jellyfin/jellyfin-androidtv` at the requested tag;
2. applies `jellyfix.patch` and copies the font;
3. builds `:app:assembleRelease` with `-Pjellyfin.version=<tag>`;
4. uploads the APK as a workflow artifact and attaches it to the GitHub Release `jellyfix-<tag>`.

A weekly schedule also builds the latest upstream release. If the patch no longer applies, the workflow fails — update `jellyfix.patch` for the new tag, then re-run.

## Signing

The release APK is signed with the keystore stored in the repository secrets:

- `KEYSTORE_BASE64` — base64 of `debug.keystore`
- `KEYSTORE_PASSWORD`
- `KEY_ALIAS`
- `KEY_PASSWORD`

The same keystore must be used for every build so the APK can update an installed Jellyfix in place. The patch makes `app/build.gradle.kts` use the supplied keystore when the `-Pkeystore.*` properties are set, and uses the `.debug` application id suffix for the release build too.

## License / disclaimer

- This is an unofficial personal build, not affiliated with or endorsed by the Jellyfin project. The app is renamed **Jellyfix** and keeps the upstream package suffix `.debug`.
- The patch and build workflow are licensed under **GPL-2.0**, the same license as [jellyfin-androidtv](https://github.com/jellyfin/jellyfin-androidtv). The APK is built from the upstream tag named in each release plus `jellyfix.patch` in this repository, which together are the corresponding source for the modifications.
- The bundled `ChironGoRoundTC-300L.ttf` font is licensed under the **SIL Open Font License 1.1**, © 2014-2025 Adobe (http://www.adobe.com/). The license text is in `font/OFL.txt` and is also packaged inside the APK (`assets/fonts/chiron_go_round_tc_OFL.txt`).

## Install

```
adb install -r Jellyfix-v0.20.3.apk
```

or download the APK from the repository's Releases page.

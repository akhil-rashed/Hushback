# Hushback

Plays back whatever your phone hears, a couple of seconds late. Loud people hear themselves and go quiet.

Based on the original **STFU** by [@the2ndfloorguy](https://x.com/the2ndfloorguy) ([discussion](https://x.com/the2ndfloorguy/status/2011734249871954188)), inspired by [Tim Darcet's version](https://tim.darcet.fr/shutthefuckup/). Made with spite and the Web Audio API. Do whatever you want with it.

## What's inside

| Path | What it is |
|---|---|
| `index.html` | The whole web app (liquid-glass UI, 2 themes, audio engine). Single source of truth. |
| `app/` | Android wrapper (WebView) that bundles `index.html` into an APK |
| `.github/workflows/release.yml` | Builds a signed `release.apk` and attaches it to a GitHub Release on every `v*` tag |
| `.github/workflows/build.yml` | Builds a test APK on every push / PR |

## Run in the browser

The mic needs a secure page (HTTPS or localhost):

```
python3 -m http.server 8000
```

Open http://localhost:8000

## Publish `release.apk` on GitHub

1. Create a repo and push this folder to `main`.
2. (Recommended) add signing secrets once, so every release is signed with the same key and users can update in place. Generate a key:
   ```
   keytool -genkeypair -v -keystore release.jks -alias hushback -keyalg RSA -keysize 2048 -validity 10000
   base64 -w0 release.jks     # macOS: base64 -i release.jks
   ```
   In **Settings → Secrets and variables → Actions** add: `KEYSTORE_BASE64` (the base64 output), `KEYSTORE_PASSWORD`, `KEY_ALIAS` (`hushback`), `KEY_PASSWORD`. Keep `release.jks` private and backed up.
   Skip this step and the workflow signs with a throwaway key, which installs fine but can't be updated over a later release.
3. Tag and push:
   ```
   git tag v1.0.0
   git push origin v1.0.0
   ```
4. Open the **Releases** page: `release.apk` is attached. You can also run **Actions → Release APK → Run workflow** and download it from that run's artifacts.

## Build locally

Open the folder in Android Studio (JDK 17), or with Gradle 8.7 installed: `gradle :app:assembleRelease`. To get a `./gradlew` wrapper: `gradle wrapper --gradle-version 8.7`.

The Android app is a thin shell: mic permission, links open in the browser, and system bars follow the selected theme. All UI changes happen in `index.html`.

## Themes

Sky (light royal blue, default) and Cream (light yellow), switchable from the nav. Hover colours stay mint `#9FD8CB` (left) and coral `#E86A4A` (right) in both.

## Developer

Designed and built by **Akhil Rashed** — [github.com/akhil-rashed](https://github.com/akhil-rashed)

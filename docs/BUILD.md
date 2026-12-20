# Building the APK

The project is an Android app (Java + a WebView interface + the Media3 player). You do not need to install anything if you build on GitHub.

## Requirements
- Android Gradle Plugin 8.7.3, Gradle 8.9, JDK 17, `compileSdk 35`, `minSdk 26`, Media3 1.7.1 (the GitHub workflow sets all of this up).
- For Android Studio: a recent version (Ladybug or newer).

## Method A: GitHub Actions (nothing to install)
1. Create a repository (keep it **Public**; the app reads the public Releases list) and upload the project files, including the hidden `.github` folder.
2. Add the signing secrets once (see [`UPDATING.md`](UPDATING.md)).
3. Open **Actions**; the *Build APK* workflow runs by itself on every push (not for documentation-only changes) or from **Run workflow**.
4. The signed `AllDebrid.apk` appears under **Releases**.

Without the signing secrets the workflow still builds a *debug* APK (artifact `AllDebrid-APK`), but it cannot update an installed app and no Release is created.

## Method B: Android Studio
1. **Open** the project folder and wait for the Gradle sync.
2. **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
3. The APK is at `app/build/outputs/apk/debug/app-debug.apk`.

## Project layout
| Path | What it is |
|---|---|
| `app/src/main/assets/index.html` | The whole interface (HTML, CSS, JavaScript) |
| `app/src/main/java/com/alldebrid/mobile/` | `MainActivity` (WebView + bridge), `PlayerActivity` (video player), `DownloadEngine` / `DownloadService` (downloads), `ResumableDownload` (HTTP Range logic), `CastOptionsProvider` |
| `.github/workflows/build-apk.yml` | Build, sign and publish a Release |
| `RELEASE_NOTES.md`, `CHANGELOG.md` | Text of the next Release / history |
| `docs/` | README images and documentation |

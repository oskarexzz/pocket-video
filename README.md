# Pocket Video

Pocket Video is an Android app I built to make saving videos for offline viewing less frustrating.

I started it because many video-downloader websites are crowded with aggressive ads, pop-ups, redirects and misleading download buttons. I wanted a simpler way to save a video from my phone and watch it later without having to deal with those pages.

## What it does

- Accepts video links shared to the app or pasted into it.
- Offers available download-quality options when the source provides them.
- Downloads videos for offline viewing.
- Keeps saved videos in a local library and includes a built-in player.
- Supports importing videos already stored on the device.
- Does not require an account and does not display ads.

The exact sources and available formats depend on each platform and can change when a platform changes its service. Pocket Video is intended for content you own or are allowed to save. Always follow the relevant platform terms and copyright rules.

## Project status

Pocket Video is an independently developed Android project. The repository currently contains versioned source archives:

- `PocketVideo-source-1.1.0.zip`
- `PocketVideo-source-1.1.1.zip`

The GitHub Actions workflow in `.github/workflows/build.yml` selects the newest source archive, checks its version and application ID, builds the APK, verifies its signature and publishes the build as a workflow artifact and GitHub Release.

## Building

The automated build is started from **Actions → Pocket Video - BUILD APK → Run workflow**. A push to `main` that changes a `PocketVideo-source-*.zip` file also starts the workflow.

The current build uses Java 17, Android SDK 36 and Gradle 8.11.1. The application ID is `pl.pocketvideo.app.v2`.

## Security

Signing keys, passwords, API tokens and local configuration files must not be committed to a public repository.

The build workflow supports these repository Actions secrets:

- `POCKET_SIGNING_KEY_B64` — the signing keystore file encoded as Base64.
- `POCKET_SIGNING_PASSWORD` — the keystore password.

The workflow can reconstruct the keystore from `POCKET_SIGNING_KEY_B64` during a build. The current repository still contains a legacy signing file and historical release references that must be removed or migrated before changing visibility to Public. Keep this repository private until that cleanup is complete.

## License

A license has not been added yet. Until the project has an explicit open-source license, do not assume that the code may be redistributed or reused.

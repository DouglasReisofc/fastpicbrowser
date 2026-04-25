# FastPic Browser Releases

This repository hosts APK releases for the FastPic Browser updater.

## Release convention

- Repository: `DouglasReisofc/fastpicbrowser`
- Recommended tag format: `v<chromium-version>-r<revision>`
- Examples:
  - `v146.0.7680.111-r1`
  - `v146.0.7680.111-r2`

## APK asset names

Upload release assets using these filenames:

- `arm64_ChromePublic.apk`
- `x64_ChromePublic.apk`

The app checks GitHub Releases on startup and matches the asset name to the current device CPU.

## Notes

- `arm64_ChromePublic.apk` is the main device target.
- `x64_ChromePublic.apk` is useful for emulator validation.
- Keep releases public so the app can check and download them without authentication.

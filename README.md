# LUFO — Ludo

A mobile-friendly, local pass-and-play Ludo game built with HTML, CSS and JavaScript, with an Android WebView wrapper.

## Play on the web
Enable **Settings → Pages → Deploy from a branch → main → /(root)**.

## Build Android APK
Every push to `main` runs **Build LUFO Android APK** in GitHub Actions. When the workflow succeeds, open the run and download the `LUFO-debug-apk` artifact ZIP. Extract it to get `app-debug.apk`.

## Game
- Four local players: Red, Green, Yellow and Blue.
- Roll a 6 to bring a token out.
- Tap a highlighted token to move.
- Capture opponents and race all four tokens home.

The APK is a debug build for personal testing, not a Play Store release.

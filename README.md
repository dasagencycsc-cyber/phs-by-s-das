# PHS by S Das — GitHub Actions Android APK Build

This extracted folder contains your GitHub Actions workflow, Capacitor 7 config, PWA assets, launcher icons, and update guide for **PHS by S Das**.

## Quick Steps
1. Make sure `index.html` (renamed from `johnson-bathware-studio.html`) is in the root folder.
2. Push this extracted folder to GitHub via **GitHub Desktop** or `git push` so `.github/workflows/build-apk.yml` is preserved.
   - Do NOT upload the raw `.zip` file — GitHub does not unzip files automatically.
   - Phone / Browser only: Upload visible root files, then tap **Add file -> Create new file**, name it `.github/workflows/build-apk.yml`, and paste its contents.
3. Open **Actions** tab -> wait ~3-5 minutes -> download **`PHS-by-S-Das-Android-APK`** from **Artifacts** -> unzip to get your **`.apk`**.

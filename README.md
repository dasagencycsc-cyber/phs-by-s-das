# PHS by S Das — GitHub Actions Android APK Build

This extracted folder contains your GitHub Actions workflow, Capacitor 7 config, PWA assets, launcher icons, and update guide for **PHS by S Das**.

## Quick Steps
1. Make sure `index.html` (renamed from the latest `johnson-bathware-studio.html`) is present in the root folder.
2. Push this extracted folder to GitHub using **GitHub Desktop** or `git push` so `.github/workflows/build-apk.yml` is preserved.
   - *Warning:* Do NOT upload the raw `.zip` file — GitHub does not unzip files automatically.
   - *Phone / Browser only:* Upload all visible root files, then tap **Add file -> Create new file**, name it `.github/workflows/build-apk.yml`, and paste its contents.
3. Open the **Actions** tab on GitHub — the workflow compiles your Android `.apk` in ~3-5 minutes.
4. Open the completed run -> scroll to **Artifacts** -> download **`PHS-by-S-Das-Android-APK`** -> unzip to get your **`.apk`**.

## Default Demo Logins
- **Admin:** `admin` / `admin123` (Full control including per-salesman Sales Statistics access toggle)
- **Salesman:** `sales1` / `sales123`
*(Change default passwords inside Admin -> Users & Salesmen after signing in.)*

## Update Without Losing Data (Permanent Signing)
See `UPDATE_WITHOUT_DATA_LOSS.md` inside this folder for the 4 GitHub repository secrets that generate a permanently signed `-release.apk` (`ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD`).

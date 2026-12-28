# How to Update PHS by S Das Without Losing Any Data

Android keeps all saved data (`localStorage` + `IndexedDB`) intact **when you install the new `.apk` directly on top of the old one — NEVER uninstall first**.

## The 4 Golden Rules
1. **Same Signing Key (`.jks` Keystore):** Always sign updates with the exact same 4 GitHub Actions secrets.
2. **Same Package ID & Scheme:** Keep `"appId": "in.phsbysdas.app"` and `"androidScheme": "https"` in `capacitor.config.json`.
3. **Higher `versionCode`:** `build-apk.yml` auto-increases `versionCode` using `${{ github.run_number }}`.
4. **Tap Update, Never Uninstall:** Never clear app storage before installing the new APK.

## Debug APK vs. Signed Release APK
- **Without keystore secrets (`-debug.apk`):** GitHub creates a new temporary debug key on every run, so Android blocks updating over an older Debug APK.
- **With keystore secrets (`-release.apk`):** Every run uses your permanent signing key so updates install cleanly over the old app with zero data loss.

## One-Time Keystore Setup
Run on a PC with Java installed:
```bash
keytool -genkey -v -keystore phs-release.jks -keyalg RSA -keysize 2048 -validity 10000 -alias phskey
```
Convert to single-line Base64:
- **Windows PowerShell:** `[Convert]::ToBase64String([IO.File]::ReadAllBytes("phs-release.jks")) | Set-Clipboard`
- **Mac / Linux / Git Bash:** `base64 -w 0 phs-release.jks`

Add these 4 secrets under **GitHub Repo -> Settings -> Secrets and variables -> Actions**:
1. `ANDROID_KEYSTORE_BASE64`
2. `ANDROID_KEYSTORE_PASSWORD`
3. `ANDROID_KEY_ALIAS` (e.g., `phskey`)
4. `ANDROID_KEY_PASSWORD`

Keep `phs-release.jks` and both passwords safely backed up outside GitHub.

## Updating Later (Once Secrets Are Set)
1. Replace `index.html` in your repo root and commit.
2. Wait 3-5 min in **Actions** -> download `PHS-by-S-Das-Android-APK` -> extract `-release.apk`.
3. Tap the APK on Android -> **Update**. All users, orders, settings, logo, cropped SKU photos, and Multi-FY reports stay untouched.

## PWA / GitHub Pages Update
1. Replace `index.html` in the repo root.
2. Edit `sw.js` and bump `CACHE_NAME` (`v1` -> `v2`, `v3`, etc.).
3. Commit changes.

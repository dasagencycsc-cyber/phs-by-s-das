# How to Update PHS by S Das Without Losing Any Data

Android keeps all saved data (`localStorage` + `IndexedDB`) intact when you install the new `.apk` directly on top of the old one — NEVER uninstall first.

## Required GitHub Secrets (for Signed `-release.apk`)
1. `ANDROID_KEYSTORE_BASE64`
2. `ANDROID_KEYSTORE_PASSWORD`
3. `ANDROID_KEY_ALIAS`
4. `ANDROID_KEY_PASSWORD`

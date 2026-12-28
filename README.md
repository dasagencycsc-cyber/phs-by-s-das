# PHS by S Das — GitHub Actions Android APK Build

This extracted folder is ready to push straight to a **GitHub** repository (Private or Public).

## Quick Steps
1. Make sure `index.html` (your latest **PHS by S Das** HTML file) is in this root folder.
2. Push this folder to GitHub using **GitHub Desktop** or `git push` so `.github/workflows/build-apk.yml` is preserved.
   - *Warning:* Do NOT upload the un-extracted `.zip` file, and note GitHub's web uploader skips hidden `.github/` folders unless you create `.github/workflows/build-apk.yml` manually via **Add file -> Create new file**.
3. Open the **Actions** tab on GitHub — the workflow compiles your Android `.apk` in ~3-5 minutes.
4. Open the completed run -> scroll to **Artifacts** -> download **`PHS-by-S-Das-Android-APK`** -> unzip to get your **`.apk`**.

## Default Demo Logins
- **Admin:** `admin` / `admin123` (Full control including per-salesman Sales Statistics access toggle)
- **Salesman:** `sales1` / `sales123`
*(Change default passwords inside Admin -> Users & Salesmen after signing in.)*

## Update Without Losing Data (Permanent Signing)
Add these 4 repository secrets **once** under **Settings -> Secrets and variables -> Actions**:
- `ANDROID_KEYSTORE_BASE64`
- `ANDROID_KEYSTORE_PASSWORD`
- `ANDROID_KEY_ALIAS`
- `ANDROID_KEY_PASSWORD`

With those 4 secrets set, every future run produces a permanently signed `-release.apk` that updates cleanly over the old app with zero uninstall and zero data loss.

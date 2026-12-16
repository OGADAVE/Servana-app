# servana.top/download: publishing the Android app

The page is live as soon as you deploy `download.html`. Until you give it a file it shows a disabled button and "coming soon", so nothing is broken in the meantime.

## 1. Build the APK (from the mobile project)
Prerequisites: `eas init` done, `google-services.json` in the project, logged in with `eas login`.
Optional but recommended: in `eas.json`, add `"autoIncrement": true` to the `preview` profile so every build gets a higher version number (Android refuses to install over a newer or equal build if it conflicts).
```
eas build --platform android --profile preview
```
When it finishes, open the build page on expo.dev and download the `.apk`. Rename it, for example `servana-1.0.0.apk`.

## 2. Test it before anyone else sees it
Install it on two Android phones and check: sign-up, booking, chat, a push alert, commission window, Delete Account.

## 3. Get the checksum (lets users verify the file)
PowerShell, in the folder with the file:
```
Get-FileHash .\servana-1.0.0.apk -Algorithm SHA256
```
Copy the long hash.

## 4. Host the file (pick one)
**A. GitHub Releases (recommended; free, big files, no cost to your site)**
GitHub → your repo → Releases → Draft a new release → tag `v1.0.0` → drag in the APK → Publish. Right-click the APK link and copy the address.
**B. Your own site:** save the file as `downloads/servana-1.0.0.apk` in the website repo (under 100 MB) and use `"/downloads/servana-1.0.0.apk"` as the link. Every download uses your Netlify bandwidth.

## 5. Edit the one settings block
Open `download.html`, find `const APP = { ... }` near the bottom and fill it in:
```js
const APP = {
  apkUrl:  "https://github.com/YOUR-USER/YOUR-REPO/releases/download/v1.0.0/servana-1.0.0.apk",
  version: "1.0.0",
  sizeMB:  "62 MB",
  updated: "24 Nov 2026",
  sha256:  "paste-the-64-character-hash-here"
};
```
Only `https://` links (or a path starting with `/`) are accepted. Anything else keeps the button disabled.

## 6. Publish and check
Commit and push. Then open `servana.top/download`:
- On an **Android phone**: the Download button works and the install steps show.
- On an **iPhone**: the APK is hidden and the Add-to-Home-Screen steps lead.
- On a **computer**: a tip says to open the page on your phone.

## Releasing an update
Build a new APK, repeat steps 3 to 6 with the new version, file name and date. Users must download and install it again (sideloaded apps don't update by themselves).

## Good to know
- The page tells users to uninstall this version once the Google Play version is live: Google re-signs apps, so the two versions can't update each other.
- Support email shown on the page is `hello@servana.top`. Make sure that mailbox exists.
- Anything uploaded to a third-party app marketplace (such as the one you found) is optional. Make your own page the main download so people learn to trust `servana.top`.

# RTB Mobile – installable app (PWA)

This folder is the phone app. It contains **no project data**: no documents, objects, images or templates.
The project reaches the phone only through the live link (end-to-end encrypted) or through a pack file.

Files: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`.

## Why an https address

Chrome installs an app and opens the live camera only from an **https** address. A file opened from the phone
(`content://…`) can do neither.

## Option A – GitHub Pages

1. github.com → **New repository**, e.g. `rtb-mobile`. On a free account it must be **Public**: the folder holds no data.
2. **Add file → Upload files** → drop the 6 files of this folder → **Commit**.
3. **Settings → Pages** → Source: *Deploy from a branch*, branch `main`, folder `/ (root)` → **Save**.
4. About one minute later the address is `https://<your-user>.github.io/rtb-mobile/`.

## Option B – company web server (intranet, https)

Copy the 6 files into a folder served over https. `sw.js` must be at the same level as `index.html`.

## Install on the phone

1. Open the address in **Chrome** → menu ⋮ → **Install app** (or *Add to home screen*).
2. The **RTB** icon opens the app full screen. It also works without network: the procedures and runs stay on the phone.

## Link once with the PC

1. PC → RTB → **📱 Phone → Settings** → paste the https address → **Save**.
2. **📱 Phone → ▶ Link a phone**: a QR code appears.
3. Scan it with the phone camera or with RTB Mobile → **Scan the QR code**. The app opens and links itself.

## Updates

After a new build, upload the new `index.html` and `sw.js`. The phone loads the new version at its next start with network.

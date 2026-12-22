# Awais Media Hub — Media Station X

A lightweight MSX launcher designed for an older Android TV (Android 5.1.1, 512 MB RAM, 720p).
It uses plain JSON, no custom JavaScript, no remote images, and no animation-heavy layout.

## Files
- `start.json` — MSX start object
- `data/menu.json` — main launcher and its built-in content pages

## Publish with GitHub Pages (one-time setup)
1. Sign in to GitHub and create a **public** repository named exactly `msx`.
2. Upload `start.json` and the `data` folder to the repository root (not inside another folder).
3. In the repository, open **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
5. Wait for GitHub Pages to publish. Your start file should be:
   `https://YOUR-GITHUB-USERNAME.github.io/msx/start.json`
6. Open `start.json` in GitHub and edit the menu URL, replacing `YOUR-GITHUB-USERNAME` with your GitHub username. Save.
7. Test the menu URL in a phone browser:
   `https://YOUR-GITHUB-USERNAME.github.io/msx/data/menu.json`

## Enter it on the TV
1. Open Media Station X → Settings → Start Parameter → Setup.
2. Enter `YOUR-GITHUB-USERNAME.github.io` as the host.
3. Enable the lock icon (HTTPS).
4. Confirm and load the portal.

## Notes
- The menu is a launcher, not a bundle of streaming subscriptions or channels.
- External services may not support the TV's old browser; some may refuse playback or require sign-in.
- The Photos & USB page explains the limitation: MSX cannot directly browse local USB storage unless a compatible player/app is available on the TV.
- If you want to revert, use Settings → Start Parameter → Reset.
- The TV has very little RAM and only about 1 GB internal storage, so keep the portal simple.

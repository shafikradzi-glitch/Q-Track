# Balloon Maths

A multiplication and division game for ages 10 to 12. Everything is in this folder; there is no build step.

## Play it straight away

Open `index.html` in any modern browser. It works from a USB stick or a shared drive with no internet (the text just uses a plainer font).

## Install it as an app

Installing needs the folder to be served from a web address that starts with `https://` (any static web host, a school web server, or GitHub Pages). Then:

- **Android / Chromebook / Windows / Mac (Chrome or Edge):** open the address and tap **Install this app** on the game's first screen, or use the browser menu and choose *Install*.
- **iPhone / iPad (Safari):** open the address, tap *Share*, then *Add to Home Screen*.

After the first visit the game is saved on the device and opens without internet.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole game |
| `manifest.webmanifest` | App name, colours and icons used when installing |
| `sw.js` | Saves the game on the device so it works offline |
| `icon-*.png` | App icons |

When you change `index.html`, also change the `CACHE` name at the top of `sw.js` (for example `balloon-maths-v2`) so installed copies pick up the new version.

Progress (scores, the times table map, badges) is stored in the browser on each device.

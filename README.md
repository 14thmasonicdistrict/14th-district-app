# 14th Masonic District of Ohio — Mobile Hub

**Current version:** 4.3  
**Public app:** https://14thmasonicdistrict.github.io/14th-district-app/  
**GitHub repository:** https://github.com/14thmasonicdistrict/14th-district-app

## About This App

The 14th Masonic District Mobile Hub is a free, installable web app donated to the 14th Masonic District of Ohio by **R&J Bardon Printing & Graphics — America’s Masonic Print Shop**.

The app makes publicly available District resources easier to find on a phone, including the District calendar, searchable lodge directory, *The Ashlar* newsletters, Masonic education, inspections, and District officers. The original District website remains the source for official updates, and this app does **not** modify or replace it.

The app requires no paid app-store listing or member sign-in. It contains no private member directory or account database. Links to external resources may require an internet connection and may be subject to those websites’ own access rules.

**Created and donated by:** R&J Bardon Printing & Graphics  
**America’s Masonic Print Shop:** https://rjbardon.com/  
**Phone:** 614-457-5500

## Install the app

- **iPhone:** Open the [public app](https://14thmasonicdistrict.github.io/14th-district-app/) in Safari, choose **Share → Add to Home Screen**, and enable **Open as Web App** if offered.
- **Android:** Open the app in Chrome, choose **Install app** or **Add to Home screen** from the browser menu.

## Features

- Navy-and-gold mobile dashboard and approved 14th Masonic District artwork
- Official District emblem on the welcome screen and app icon
- Searchable listing of 21 lodges, with convenience links for directions and verification
- Links to the District calendar, education portal, inspection page, officers, and *The Ashlar*
- Offline access to the app's basic interface; external District links require network access
- Dedicated **About This App** section with a link to R&J Bardon
- Original approved R&J Bardon circular logo displayed in the footer

Meeting times, addresses, and public information may change. Confirm details with the original District website before relying on them.

## Update and deploy

1. Open the [District-owned repository](https://github.com/14thmasonicdistrict/14th-district-app).
2. Upload updated app files directly to the repository root, replacing files with the same names, and commit.
3. Keep the existing `.nojekyll` file if present.
4. Under **Settings → Pages**, use **Deploy from a branch**, branch `main`, folder `/ (root)`.
5. After deployment completes, open https://14thmasonicdistrict.github.io/14th-district-app/ and verify the updated content.
6. If an installed app shows old content, reopen it online. If necessary, remove and reinstall the home-screen shortcut.

The included `sw.js` uses cache name `district-v4-3` to refresh the app shell.

## Files

- `index.html` — mobile interface and app interactions
- `manifest.webmanifest` — installable app information
- `sw.js` — service worker for app shell caching
- `icon-192.png`, `icon-512.png` — app icons
- `district-logo-main.png` — approved District circular artwork
- `line-art-faith-hope-charity.png` — supporting District artwork
- `NewRJBLogo.jpg` — approved R&J Bardon circular footer logo

## Stewardship

For long-term maintenance, the District should retain administrative ownership of the GitHub organization and authorize trusted maintainers. The app is hosted separately from the District's main website and does not require editing that website.

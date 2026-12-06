# 14th Masonic District Mobile Hub – Version 2

A free, independent mobile portal for the 14th Masonic District, donated by R&J Bardon Printing & Graphics, America's Masonic Print Shop.

## Upgrade existing GitHub Pages app

Use repository https://github.com/nbolyard87/14th-district-app (do not create a new repository).

Upload all files in this package to the repository ROOT, replacing files with matching names:
- index.html
- manifest.webmanifest
- sw.js
- icon-192.png
- icon-512.png

Do not create a new folder. Keep the existing `.nojekyll` and existing Settings > Pages (main, root) unchanged. After committing, check Actions for completed deployment. Refresh the app in Safari/Chrome. Installed PWA icon appearance may require removal and reinstallation because iOS can cache home-screen icon artwork.

## What changes

- Redesigned mobile layout, navy and gold
- Searchable 21-lodge directory with city, public meeting information, address, directions and official verification links
- Responsive resource tiles and better bottom navigation
- Footer credit and R&J Bardon contact information
- PWA manifest/icon path correction: repository uses root-level icons, not `icons/` folder
- Refreshable offline app shell; external district links still require internet

All lodge information is a snapshot checked December 2026; official directory is authoritative. No member database, authentication, or push notifications. The “14” icon is an intentionally neutral placeholder, not an official emblem. Obtain district leadership approval before public distribution.

# PWA Icons

This directory should contain the PWA icon files referenced in `manifest.webmanifest`.

## Required Icon Sizes

- icon-72x72.png
- icon-96x96.png
- icon-128x128.png
- icon-144x144.png
- icon-152x152.png
- icon-192x192.png
- icon-384x384.png
- icon-512x512.png

## Generating Icons

You can use online tools like:
- [PWA Icon Generator](https://www.pwabuilder.com/imageGenerator)
- [Real Favicon Generator](https://realfavicongenerator.net/)

Or use npm packages:
```bash
npm install -g @angular/pwa
ng add @angular/pwa
```

This will generate all required icons automatically from a source image.

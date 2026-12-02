# NATURALABS CAMERA CONFIG 1.1.0

A local cinematic prompt builder for the web/PWA and Windows desktop (Electron).

## Features
- Expanded camera body library (ARRI, RED, Sony, Canon, Blackmagic, Panavision, and film cameras).
- Expanded spherical, anamorphic, vintage, and zoom lens library.
- Sensor/format, aspect ratio, focal length, aperture, frame rate, shutter, ISO/EI, and white balance controls.
- Focus, camera support/movement, color science, texture/grain, contrast curve, and highlight controls.
- Cinematic prompt generator, copy, local saving, presets, configurations, and history.
- JSON setup import and export.
- Installable PWA; data persists locally in the browser.

## Requirements
Node.js 20 or later and npm.

## Development
```bash
npm install
npm run dev
```

## Build the web app/PWA
```bash
npm run build
npm run preview
```
Deploy the contents of `dist/` to an HTTPS host to enable PWA installation and the service worker.

## Windows app
On Windows:
```bash
npm install
npm run dist:win
```
The NSIS installer is generated in `release/`. The `.github/workflows/build-windows.yml` workflow can also build it through GitHub Actions.

## Data
Configurations, presets, and history are stored in the browser/device's local storage. Export JSON setups to back them up or transfer them.

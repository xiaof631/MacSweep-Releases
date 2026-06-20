# MacSweep

MacSweep is a macOS disk cleaning utility focused on developer workstations. It
helps review local caches, dependency artifacts, downloads, AI model files, and
other space-heavy locations before cleanup.

This repository hosts public release artifacts only.

## Screenshots

![MacSweep app overview](screenshots/macsweep-app-overview.png)

![Safe cleanup workflow](screenshots/macsweep-safe-cleanup.jpg)

![Built for developers and everyday Mac users](screenshots/macsweep-developer-everyday.jpg)

## Download

Latest version: **0.1.0**

[Download MacSweep-0.1.0.dmg](https://github.com/xiaof631/MacSweep-Releases/releases/download/v0.1.0/MacSweep-0.1.0.dmg)

Release page:

[MacSweep 0.1.0](https://github.com/xiaof631/MacSweep-Releases/releases/tag/v0.1.0)

## Install

1. Download `MacSweep-0.1.0.dmg`.
2. Open the disk image.
3. Drag `MacSweep.app` into `/Applications`.
4. Launch MacSweep from Applications.

The app is signed with Apple Developer ID and notarized by Apple.

## Verify

Expected SHA256:

```sh
abc8a375d1841f9985e3fce1fd371a3dae60a37076c0c940bf391af145b5b1d3
```

Verify after download:

```sh
shasum -a 256 MacSweep-0.1.0.dmg
spctl -a -vv -t open --context context:primary-signature MacSweep-0.1.0.dmg
xcrun stapler validate MacSweep-0.1.0.dmg
```

Expected Gatekeeper result:

```text
accepted
source=Notarized Developer ID
```

## Release Details

- Artifact: `MacSweep-0.1.0.dmg`
- Platform: macOS
- Signing: `Developer ID Application: Binbin Ding (N8DPJ5CW97)`
- Notarization: Apple notarized and stapled
- Size: 4.56 MB

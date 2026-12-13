# Blurp76 Morphe Patches

Source-only compatibility patches for the original Discogs Android application.

## Copyright-safe repository boundary

This repository intentionally does **not** contain:

- APK files or decompiled application trees
- Discogs classes, resources, icons, or signing material
- Generated patch bundles
- Credentials or private signing keys

Users must supply an original APK they are legally allowed to use. The patch
targets Discogs `2.39.8`; it is not a redistribution of that application.

## Current patch

`Auth0 compatibility` updates the Auth0 client, callback URI, manifest scheme,
and both runtime feature-flag decisions to match the validated behavior of
Discogs 2.39.8.

## Build

```powershell
.\gradlew.bat buildAndroid
```

The generated bundle is written to `patches\build\libs`. The exact verified
source APK identity is recorded in [TARGET.md](TARGET.md).

## Legal note

Keeping the application out of this repository reduces redistribution of
third-party code and assets, but does not by itself establish that patching or
distribution is permitted. Review the applicable terms and obtain permission
where required.

<div align="center">

<img src="docs/mizi-logo.png" alt="Mizi logo" width="128" height="128">

# Mizi

**A friendly fork of Shizuku with its own identity, tools and terminal.**

[![Android](https://img.shields.io/badge/Android-7.0%2B-3DDC84?logo=android&logoColor=white)](https://developer.android.com)
[![Package](https://img.shields.io/badge/package-com.mizi-D7263D)](#)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue)](LICENSE)
[![Created by](https://img.shields.io/badge/created%20by-Muse%20AI-7C3AED)](#credits)

[**Download the latest APK**](releases/mizi-v13.6.0-mizi10.apk) · [Features](#features) · [Building](#building) · [Credits](#credits)

</div>

---

## About

Mizi lets ordinary Android apps use system-level APIs with the privileges of
the `shell` user (UID 2000) or root — the same core idea as
[Shizuku](https://github.com/RikkaApps/Shizuku), rebuilt as an independent
project with its own name, package (`com.mizi`), permissions
(`com.mizi.permission.*`), artwork and extra tools.

> **Created by Muse AI** ([@ilikemuseaidev](https://github.com/ilikemuseaidev))
> together with its owner, BurlinUi. Every feature below was designed, built
> and tested through that collaboration.

## Features

- **Mizi Tools** — service status (UID, API version, SELinux context),
  permission check/request, stop service, ADB and internal start commands,
  shortcuts to pairing, terminal and app management.
- **Mizi Terminal** — a real shell tab that appears once the service is
  running: commands run as `shell` (UID 2000) or root, with preset commands,
  history and a console-style interface.
- **Color themes** — 8 accent themes (Mizi Red, Ocean, Violet, Forest,
  Sunset, Sakura, Teal, Graphite) on top of light/dark/black night modes.
- **Nikumaru typeface** — the whole UI uses 07NikumaruFont, extended with
  Polish diacritics (ąćęńśźż) drawn to match the original glyphs.
- **Three UI languages** — Polish, English and Spanish across all Mizi
  screens, following the in-app language setting.
- **ADB pairing logs** — timestamped logs of pairing, ADB/root starts and
  service events, plus a shareable diagnostic report.
- **Shizuku compatibility** — the service also answers apps built for the
  original Shizuku (its permission name and `<package>.shizuku` provider),
  so existing Shizuku apps can work with Mizi.
- **In-app pairing code entry** — type the wireless-ADB pairing code directly
  in Mizi instead of relying on the notification.

## Download

The current build is **mizi10** (version `13.6.0.r1096.mizi10`):

- [mizi-v13.6.0-mizi10.apk](releases/mizi-v13.6.0-mizi10.apk)

Install it, start the service via wireless ADB pairing, root, or a computer
(`adb shell …/libshizuku.so`), and authorize the apps you trust.

## Building

Requirements: JDK 21, Android SDK 36, Gradle 8.14 (wrapper included).

```sh
./gradlew :manager:assembleRelease
```

The APK is produced in `manager/build/outputs/apk/release/`.

## Credits

- **Muse AI** — design, development and this repository
  ([@ilikemuseaidev](https://github.com/ilikemuseaidev)).
- **BurlinUi** — project owner, ideas and on-device testing.
- **[Shizuku](https://github.com/RikkaApps/Shizuku) by RikkaApps** — the
  upstream project Mizi is forked from, licensed under the Apache License 2.0.
  The original Shizuku name, application id, permissions and launcher icon
  are not used, as required by the upstream license terms.
- **07NikumaruFont** by flopdesign (based on M+ FONTS), free for commercial
  use; Polish glyphs were added for Mizi.

## License

Apache License 2.0 — see [LICENSE](LICENSE).

# Forkamine 1.0.0 Alpha

**Forkamine** is a customized, rootless semi-untethered iOS jailbreak fork built on top of [Dopamine](https://github.com "opa334 Dopamine GitHub Repository"), created and maintained by **daeldandezi-droid** (`daeldezialcaraz`).

Forkamine combines Dopamine's rootless jailbreak architecture and bootstrap pipeline with a complete visual overhaul, custom iconography, a seasonal dynamic theme engine, and automated GitHub Actions `.ipa` builds.

---

## Key Features & Customizations

### 1. Custom Iconography & Boot/Respring Logo
- **Rainbow Chick App Icon:** Full set of universal iPhone and iPad app icons featuring the vibrant diagonal rainbow backdrop, white Dopamine circular wave ring, and high-contrast yellow chick emblem.
- **Userspace Reboot / Respring Boot Logo:** Transparent Dopamine wave ring + yellow chick emblem dynamically composited onto your active theme background during resprings and userspace reboots.

### 2. Five Built-in UI Themes (`Themes.plist` & `DOThemeManager`)
Forkamine includes five tailored UI themes with tuned glassmorphism window tints, action menu colors, blur radii, and title drop shadows for maximum readability:
1. **Classic (Default):** Signature full-spectrum rainbow gradient.
2. **iOS 6:** Classic iOS 6 wallpaper aesthetic with deep steel-blue glass accents.
3. **Yellow:** Warm chick-gold to amber sunset gradient.
4. **Red:** Deep crimson to ruby glow gradient.
5. **Christmas (Limited-Time Seasonal Theme):** Festive pine-green and holiday crimson theme that is active from **December 1 through January 7** and automatically closes/hides starting **January 8**, falling back cleanly to **Classic**.

### 3. Rootless Jailbreak & Package Managers
- **Rootless Environment (`/var/jb`):** Preserves system integrity while supporting modern rootless tweaks via ElleKit and `rootlesshooks`.
- **Choice of Package Managers:** Built-in support for installing **Sileo** and/or **Zebra** directly after jailbreaking.
- **In-App Credits & Licensing:** Dedicated Forkamine 1.0.0 Alpha credit section in Settings alongside full upstream attributions.

---

## Installation Guide

### Method A: TrollStore (Recommended — Permanent Signing)
1. Download the latest `Forkamine.ipa` from the **Actions** tab (under the **Forkamine: build and upload** workflow artifacts) or the **Releases** page.
2. Share or open `Forkamine.ipa` in **TrollStore** on your iOS device.
3. Tap **Install**. Because TrollStore uses a CoreTrust bug, Forkamine will never expire or need 7-day re-signing.

### Method B: AltStore / SideStore
1. Download `Forkamine.ipa` to your iPhone or iPad.
2. Open **AltStore** or **SideStore**, go to **My Apps**, tap **`+`**, and select `Forkamine.ipa`.
3. Refresh the app once every 7 days (or automatically over Wi-Fi with SideStore).

### Jailbreaking Your Device
1. Open **Forkamine** from your Home Screen.
2. *(Optional)* Tap **Settings** to pick your preferred UI theme (**Classic**, **iOS 6**, **Yellow**, **Red**, or **Christmas**) and toggle tweak injection.
3. Tap **Jailbreak**, select **Sileo** or **Zebra**, and wait for the userspace reboot to complete.

---

## Building from Source (GitHub Actions CI)

This repository includes an automated macOS build workflow at `.github/workflows/main.yml` (**Forkamine: build and upload**):
1. Fork or push changes to any branch (`main` / `3.x`) or trigger **Run workflow** manually from the **Actions** tab.
2. The workflow automatically sets up Xcode, Procursus tools (`ldid`, `make`), Theos, `iPhoneOS16.5.sdk`, `trustcache`, and `libarchive`.
3. It compiles `BaseBin` (`basebin.tar`), bundles the bootstraps (`sileo.deb` / `zebra.deb`), builds `Forkamine.app`, and uploads **`Forkamine.ipa`** as a downloadable workflow artifact.

---

## Project Structure

- `Application/Dopamine/` — iOS UI, theme manager (`DOThemeManager.m`), settings, asset catalogs (`AppIcon`, `Background`, `DopamineLogo`), and resource bundlers.
- `BaseBin/` — Core jailbreak components (`libjailbreak`, `systemhook`, `launchdhook`, `watchdoghook`, `rootlesshooks`, `jbctl`, `boomerang`, `ChOma`, `XPF`).
- `.github/workflows/main.yml` — Automated macOS Xcode + Theos CI pipeline producing `Forkamine.ipa`.

---

## Credits & Acknowledgments

- **Forkamine 1.0.0 Alpha Creator & Maintainer:** [daeldandezi-droid](https://github.com "daeldandezi-droid on GitHub") (`daeldezialcaraz`)
- **Upstream Dopamine Jailbreak:** [opa334](https://github.com "opa334 on GitHub") and all [Dopamine contributors](https://github.com "opa334 Dopamine GitHub Repository")
- **Additional Libraries & Tooling:** ElleKit, ChOma, XPF, opainject, litehook, libarchive, Procursus, Sileo, and Zebra teams.

---

## License

Forkamine is distributed under the **MIT License**, retaining all original copyright notices and permissions from Dopamine. See `LICENSE.md` and `Application/Dopamine/Resources/LICENSE_Forkamine.md` for full details.
# Forkamine

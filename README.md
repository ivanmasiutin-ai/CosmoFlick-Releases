# CosmoFlick

Your apps, one flick away. A radial launcher for Windows 10 and 11.

Open the wheel at your pointer with a keyboard shortcut or a side mouse button. Aim at an app; the magnetic puck follows your direction. Flick outward or click to launch, or bring an already open app to the front.

[Website](https://cosmoflick.app) · [Releases](https://github.com/ivanmasiutin-ai/CosmoFlick-Releases/releases) · [Support](https://cosmoflick.app/#support)

<img src="images/wheel.png" width="560" alt="CosmoFlick wheel with example app shortcuts and the magnetic puck pointing toward a shortcut">

## Features

- Launch apps from a wheel wherever you are working.
- Add apps with fast search, including installed Steam games.
- Use a keyboard shortcut, a side mouse button or number keys.
- Adjust the magnet, gesture distance and sound to suit your hand.
- Choose click-only launch by turning off Launch by movement.
- Drag shortcuts directly to reorder them; lock shortcuts to prevent accidental moves.
- With Pro, drop a shortcut onto another in the main wheel to create a subwheel.
- Reorder shortcuts in a subwheel with a smooth insertion preview, or drag them inward to the main wheel.
- Use the interface in English, Russian or Romanian.

| Free | Pro |
| --- | --- |
| One wheel with up to 8 shortcuts | Unlimited shortcuts |
| Magnet, flick gesture, search and sound | Actions, commands and text |
| Aurora theme | All themes, subwheels and app wheels |
| Cursor hidden while aiming in the wheel | Contour cursor in CosmoFlick windows, menus and on + |

Pro keeps working offline after activation. Starting with 1.1.10, paste the short code from the website or Telegram into **Settings → Wheel → Open Pro**. Existing long keys and saved activation remain valid. See the [website](https://cosmoflick.app/#pro) for current availability and terms.

<img src="images/search.png" width="700" alt="Add to wheel search with example app results">

## Install

Download the [CosmoFlick 1.1.15 Stable installer](https://github.com/ivanmasiutin-ai/CosmoFlick-Releases/releases/tag/key-v1.1.15) for Windows 10 and 11. This release is available through both Stable and Dev update channels.

**The app and installer do not have Windows Authenticode signatures. Windows may show an unknown publisher or a SmartScreen warning. Clients older than 1.1.12 must install a compatible version manually once to enable updates verified by CosmoFlick's own pinned key.** Read the release notes and limitations before testing.

The installer installs for your Windows account without administrator access. Close CosmoFlick from the tray before installing. Uninstalling keeps your settings, wheels and Pro activation.

For this first update from an older version, close CosmoFlick from the tray and run the new installer in the same installation folder. Settings, wheels and Pro activation are kept. Starting with 1.1.12, compatible future releases can be downloaded and installed using **Settings → System → Update**, followed by an automatic restart. Installation starts when you click Update. The app checks the release's RSA signature and the signed version, file sizes and SHA-256 hashes before installing; installation or startup failure triggers rollback.

After starting, open CosmoFlick from the tray to configure its shortcut and mouse button. The new installer starts with an empty wheel: choose **+** to add your first app. Example shortcuts in the screenshots are not bundled.

## Dev and Stable

**Stable** is the default update channel for tested releases. **Dev** includes Stable releases and GitHub pre-releases for testing upcoming versions. Both channels currently offer 1.1.15 Stable. Choose a channel in **Settings → System**. Clients older than 1.1.12 do not discover the new `key-v` releases; use the release page above for the one-time manual update. The older `manual-v` releases remain available.

Stable publication requires testing and the owner's decision. Starting with 1.1.9, Settings shows the installed build's Dev or Stable identity next to its version. Selecting another update channel does not change that identity. Published installers and tags are immutable; a changed package gets a new version.

The new `key-v<version>` releases include `key-release.json`, signed with a dedicated RSA-3072/SHA-256 update key whose public part is pinned in the app. This authenticates the release for CosmoFlick; it is not Windows Authenticode signing and does not remove Windows warnings. Older unsigned manual releases use `manual-v<version>` and `unsigned-release.json`; they remain ineligible for installation from the app. The separate Authenticode format (`v<version>` / `release.json`) retains its trusted publisher checks.

## Support

Email [support@cosmoflick.app](mailto:support@cosmoflick.app) with your Windows version, CosmoFlick version, what you expected and what happened. Do not include license keys, payment details, private shortcuts or clipboard contents.

[Restore Pro](https://cosmoflick.app/restore) · [Privacy](https://cosmoflick.app/privacy) · [License terms](https://cosmoflick.app/license-terms)

This repository hosts public downloads and release information. CosmoFlick source code is maintained separately.

<p align="center"><img src="handheld.png" width="900" alt="PYXEL POCKET — Discover. Collect. Play. Android handheld illustration"></p>
<p align="center"><strong>English</strong> · <a href="README.ja.md">日本語</a></p>

<h1 align="center">PYXEL POCKET</h1>
<p align="center"><strong>Discover. Collect. Play.</strong><br>An unofficial Android frontend for Pyxel games.<br>by athumb24</p>

<p align="center"><a href="https://github.com/athumb24/pyxel-pocket/releases/download/v0.4.0-beta.4/PYXEL-POCKET-v0.4.0-beta.4.apk"><strong>⬇ Download Android APK</strong></a><br>Public Beta 4 · v0.4.0-beta.4 · Build 60 · Android 8.0+<br><a href="https://github.com/athumb24/pyxel-pocket/releases/tag/v0.4.0-beta.4">Release notes</a> · <a href="https://github.com/athumb24/pyxel-pocket/releases/download/v0.4.0-beta.4/SHA256SUMS.txt">SHA-256 checksum</a> · <a href="https://github.com/athumb24/pyxel-pocket/releases">All releases</a></p>
<p align="center"><strong>Free · No ads · No in-app purchases · Non-commercial</strong></p>

Take your favorite Pyxel games with you. Discover new titles, build a personal library and play on your Android handheld with touch or physical controls where supported.

[Features](#discover-collect-play) · [Getting started](#getting-started) · [What's new](#whats-new-in-public-beta-4) · [Compatibility](#compatibility--known-limitations)

## Discover. Collect. Play.

### Discover — find your next game

<p align="center"><img src="samples.png" width="800" alt="Find Games screen showing the official Pyxel samples"><br><sub>Find Games → Samples · development screenshot; current layout may differ.</sub></p>

Browse the seven official Pyxel samples and discover community titles. Search by title or creator, then follow the available download, web or source link. Catalog games are obtained from their original distribution sources rather than bundled with the app.

### Collect — make your own library

Add games to your library, mark favorites and return to titles you enjoy. In Public Beta 4, arrange cards in your preferred order: clear search, disable the Favorites filter, hold a card for about 0.5 seconds, drag and release to save its position.

### Play — designed for Android handhelds

<p align="center"><a href="menu.png"><img src="menu.png" width="280" alt="Web game quick menu with resume, display and input options"></a> <a href="buttons.png"><img src="buttons.png" width="280" alt="Per-game physical controller button mapping"></a><br><sub>Quick Menu (left) · Physical button settings (right). English development screenshots; current labels, icons and layout may differ. Select an image to enlarge.</sub></p>

- **Quick Menu:** resume play and adjust display orientation, on-screen controls or other available game options.
- **Physical controller:** use buttons and directional inputs on supported titles; configure bindings per game.
- **Display:** adjust game presentation to suit the screen where supported.
- **Save management:** back up and restore supported save data; preserve important backups before updating.

## What will you play next?

<p align="center"><img width="32%" src="https://raw.githubusercontent.com/kitao/pyxel/5d8e7b4f37c106684c1e91692772569a32a5e3d4/python/tests/references/apps/megaball_f90.png" alt="Megaball"> <img width="32%" src="https://raw.githubusercontent.com/kitao/pyxel/5d8e7b4f37c106684c1e91692772569a32a5e3d4/python/tests/references/apps/space_rescue_f60.png" alt="Space Rescue"> <img width="32%" src="https://raw.githubusercontent.com/kitao/pyxel/5d8e7b4f37c106684c1e91692772569a32a5e3d4/python/tests/references/apps/vortexion_f200.png" alt="Vortexion"><br><sub>Megaball · Space Rescue · Vortexion — official sample screenshots from the <a href="https://github.com/kitao/pyxel">Pyxel repository</a>.</sub></p>

Find these titles in **Samples**. The handheld at the top is an illustration, not an actual device or gameplay screenshot.

## Getting started

1. **Download:** get the [Public Beta 4 APK](https://github.com/athumb24/pyxel-pocket/releases/download/v0.4.0-beta.4/PYXEL-POCKET-v0.4.0-beta.4.apk) from GitHub. Optionally verify the [SHA-256 checksum](https://github.com/athumb24/pyxel-pocket/releases/download/v0.4.0-beta.4/SHA256SUMS.txt).
2. **Install:** open the APK on Android 8.0 or later. If Android asks for permission to install apps from that source, allow it only for the trusted installer and turn it off when finished.
3. **Discover:** open **Find Games → Samples** and choose a game.
4. **Play:** select **Add & Play** to download from the original source. Open **Library** to play again.

The app interface supports **English and Japanese** (select a language in Settings). Games keep their original language.

<p align="center"><a href="settings.png"><img src="settings.png" width="300" alt="Language selection and settings screen"></a><br><sub>Settings · Japanese development screenshot.</sub></p>

### Updating an existing installation

Back up important saves, then install the new APK **over the existing app** without uninstalling it. Direct updating and startup from Public Beta 3 were checked on an Android 14 emulator. If an update fails, keep the app installed and contact support with the error message. Uninstalling or clearing app data may erase saves.

### Optional — Obtainium

1. In Obtainium, add an app with the source URL: https://github.com/athumb24/pyxel-pocket.
2. Use the repository URL rather than a single release tag. Check that the detected release is Public Beta 4 or a newer public version before installing.
3. Follow the normal update process. Do not install an older public APK over a newer internal test build.

An owner-reported Obtainium update to Public Beta 4 succeeded on AYN Thor. This is not a guarantee of every update path or device. Manual APK installation remains available.

## What's new in Public Beta 4

- Library card rearrangement with persistent order.
- Consistent icons and clearer labels in Web and downloaded-game Quick Menus; improved physical input after swapping X and Y in web games.
- Selected downloaded packages automatically use Pyxel 3.0.5 alongside existing 2.x runtimes, depending on package and version.
- Stronger backup ZIP validation before restoring saves.

[Read the full release notes](https://github.com/athumb24/pyxel-pocket/releases/tag/v0.4.0-beta.4)

## Compatibility & known limitations

- Android 8.0 is the minimum requirement, not a guarantee of compatibility with every device or game.
- Internal builds were tested on AYN Thor (Android 13). Device-specific coverage for this public APK is not comprehensive. Retroid Duo Lite has not been tested.
- Web games require an internet connection. Controls, audio and performance vary by title; the Samples heading may wrap on small screens.
- If the downloaded version of DOTAN encounters a Mat4 error, try the web version.
- This is a public beta, not a stable v1.0 release.

## Media & support

<p align="center"><img src="logo.png" width="88" alt="PYXEL POCKET app icon"></p>

**For media:** [Key visual](handheld.png) · [App icon](logo.png) · [English gallery](gallery.png) · [Japanese gallery](gallery-ja.png) · [Quick Menu](menu.png) · [Controller settings](buttons.png). The key visual is illustrative; the UI images are development screenshots. Credit PYXEL POCKET / athumb24 and the respective game creators. Contact us for press materials or clarification on image use; no separate rights to third-party game artwork are granted.

**Contact:** [athumb24.support@gmail.com](mailto:athumb24.support@gmail.com)

For bug reports, include your device, Android and app versions, game title, launch method and steps to reproduce. Creators can request credit corrections, image removal or delisting by email, with the title, public URL or listing number and requested change. No public post is needed.

Thanks to Takashi Kitao for [Pyxel](https://github.com/kitao/pyxel) and to the creators who share their games. PYXEL POCKET is an independent, unofficial project. Each work belongs to its creator. Previews load from the original URLs. We do not redistribute catalog games. Please follow each creator's terms.

<p align="center"><a href="https://github.com/athumb24/pyxel-pocket/releases/download/v0.4.0-beta.4/PYXEL-POCKET-v0.4.0-beta.4.apk"><strong>⬇ Download PYXEL POCKET</strong></a> · <a href="README.ja.md">日本語</a></p>

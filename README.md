# Dragslate

Dragslate translates any text you can see on your Mac's screen. Drag over an area, and the translation appears in place.

![Dragslate showing an English translation over a Japanese page](docs/screenshots/main-light.png)

This repository is used for distribution only. It contains no source code. Installers (DMG) are published under [Releases](https://github.com/linus-ground/dragslate/releases), and the website and update feed are served from [GitHub Pages](https://linus-ground.github.io/dragslate/).

## Requirements

- A Mac with Apple silicon (M1 or later)
- macOS 26.4 or later

Intel-based Macs are not supported.

## Installation

1. Download `Dragslate-x.y.z.dmg` from the [latest release](https://github.com/linus-ground/dragslate/releases/latest).
2. Open the disk image and drag Dragslate into the Applications folder.
3. Launch Dragslate from the Applications folder. It appears in the menu bar, not in the Dock.
4. When asked, turn on Dragslate under **Screen Recording** in **System Settings > Privacy & Security**, then reopen the app.

## Usage

1. Press **Shift-Command-2**, or choose **Translate Area** from the menu bar icon. The screen freezes so you can also catch menus and subtitles.
2. Drag over an area, or click a window to select its visible part. Press **Esc** to cancel.
3. Read the translation in place. The toolbar lets you change languages, show the original, switch to a list, or copy the text. Press **Esc** to close it.

## Languages

- **From** is detected automatically for each paragraph, or you can choose a language.
- **To** follows your macOS language, or you can choose a language.

The available languages are those supported by macOS. If a language is not installed, Dragslate offers to download it through macOS.

**Faster** is the default translation mode. **Higher Quality** can take several times longer for a full screen of text.

## Settings

Choose **Settings…** from the menu bar icon to open Dragslate at login, change the shortcut, choose languages, and control updates.

## Privacy

Text recognition and translation run on your Mac. Captured images are kept in memory only, and are discarded when you close the translation. Dragslate itself connects to the internet only to check for and download updates.

## Limitations

- Video protected by DRM may be captured as a black area and cannot be translated.
- Tilted text, such as text on paper in a photo, is shown in the list view only.
- Very short labels without context may be translated inaccurately.

## Updates

Dragslate checks for updates once a day using [Sparkle](https://sparkle-project.org). When a new version is available, choosing **Install Update** downloads, verifies, and installs it, then relaunches the app. To check manually, choose **Check for Updates…** from the menu bar icon. You can turn off automatic checks, or have updates installed automatically, in **Settings > Updates**. Settings are preserved across updates.

## License

Dragslate is distributed under the [PolyForm Perimeter License 1.0.0](LICENSE.md). You may use and share it for any purpose, including commercial use, except to provide others with a product that competes with Dragslate.

Third-party components and their licenses are listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## Repository contents

| Path | Description |
|------|-------------|
| `docs/index.html` | Website (GitHub Pages) |
| `docs/screenshots/` | Screenshots for the website. They show a made-up sample page. |
| `docs/appcast.xml` | Update feed read by the app. Each release is signed with an EdDSA key, and the app installs only updates whose signature matches. |
| `LICENSE.md` | License |
| `THIRD-PARTY-NOTICES.md` | Third-party notices |

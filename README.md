<p align="center">
  <img src="images/banner.svg" alt="Makk Mali Native banner" width="100%">
</p>

<h1 align="center">Makk Mali Native</h1>

<p align="center">
  A console-style edition of Peanuts Native, optimized for MediaTek / Mali devices.
</p>

<p align="center">
  <img alt="release 0.2.2.24" src="https://img.shields.io/badge/release-0.2.2.24-00bedc">
  <img alt="license" src="https://img.shields.io/badge/license-GPL--3.0--or--later-blue">
  <img alt="platform" src="https://img.shields.io/badge/platform-Android-green">
</p>

<p align="center">
  <a href="#screenshots">Screenshots</a> | <a href="#features">Features</a> | <a href="#requirements">Requirements</a> | <a href="#download">Download</a> | <a href="#install">Install</a> | <a href="#changelog">Changelog</a> | <a href="#credits">Credits</a>
</p>

## Screenshots

| Home | Game details |
|---|---|
| ![Home](images/home.svg) | ![Details](images/details.svg) |

| Gameplay HUD | Themes |
|---|---|
| ![HUD](images/gameplay-hud.svg) | ![Themes](images/themes.svg) |

| Benchmark | Controller styles |
|---|---|
| ![Benchmark](images/benchmark.svg) | ![Controller](images/controller.svg) |

## Features

- PS5-style console home: squircle game icons, animated HD background art, Play / Details / Benchmark buttons, live clock, profile avatar, Wi-Fi / mobile data indicator
- Auto HD background and game details (description and story) fetched by title name and cached for offline use
- 11 console themes: 5 Liquid Glass, Liquid Glass Ultra, and 5 Gaming themes
- Nothing Dot default font with a whole-app font picker (Apple-style, Samsung-style, Orbitron, Rajdhani, Exo 2, Chakra Petch, Space Grotesk)
- 9 HUD styles including Nothing Dot, with original FPS and frame-generation FPS
- 12 on-screen controller styles (shape-based, not just recolors)
- Console startup animation with sound, and low-latency UI sounds
- Per-game benchmark: estimated FPS range, recommended cap, resolution, driver, and heat risk before you play
- Makk Benchmark with CPU, memory, and a 15-second FPS render test
- Fast game build and fast shader preparation
- 200-game catalog, including Jump Force, World War Z (experimental), and Tomb Raider: Definitive Edition
- Lossless Scaling frame generation support (bring your own Lossless.dll)

## Requirements

- MediaTek device with Mali GPU (Dimensity / Helio), Android 12 or newer, arm64
- Generic ARMv8 tuning, system Mali driver only (Turnip is Adreno-only)
- MediaTek preset with chip-tier detection, Mali texture compression, shader cache, and thermal guard
- RAM saver on by default on 8 GB and below
- Heavy games default to conservative stable settings

## Download

Get the latest APK from the [Releases](../../releases) page.

## Install

1. Download the APK and install it. It installs side by side with the original app and the other Makk editions.
2. Import your own game dumps, updates, `prod.keys`, `title.keys`, and firmware dumped from your own Switch.
3. Pick a game, build it once, and play. Updates install over the previous version and keep your data.

No games, keys, or firmware are included. You must dump them from your own console and your own copies of games.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for every version, change, and optimization.

## Credits

- Based on [Peanuts Native](https://github.com/igawa6/peanuts-native) by igawa6 and contributors, licensed under GPL-3.0-or-later.
- Jump Force profile from community PR #890 by 0ore.
- World War Z bring-up based on community work by Ravi9733 (experimental).
- Tomb Raider: Definitive Edition profile from community PR #1831.
- Bundled fonts are open-license (OFL); see the in-app licenses.

## License

GPL-3.0-or-later, same as upstream. See [LICENSE](LICENSE).

Makk Mali Native by Dreedxxz.

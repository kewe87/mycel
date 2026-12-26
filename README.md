# Mycel

[Deutsch](README.de.md)

Mycel is an unofficial graphics mod for **The Last of Us Part I** and **The Last of Us Part II** on PC with DLSS 5 Neural Rendering.

**The core: ready-made settings for both games, measured on an RTX 5080 at 4K and 120 Hz, switched on with one choice.** Press **F10** in the game, then
**Frame rate**, **Profile**, **RTX 5080**. The profile sets both the mod **and** the game's own graphics settings. **Custom** brings back the settings from before.

## What you get on an RTX 5080

| | Part I | Part II |
|---|---|---|
| Real frames with Frame Generation 2x | 52 to 58 FPS | 58 FPS |
| Frames shown on screen | about 104 to 116 FPS | about 116 FPS |
| Neural Rendering | fixed at 50% | up to 100%, 75% in heavy scenes, adjusts itself |
| DLSS mode | Quality | Quality |
| Other graphics | highest level | highest level |

Measured on 24 and 25 December 2026 at 4K, 120 Hz. "Real frames" are the ones the game calculates itself; Frame Generation adds one more for each of them.
Other places in the games may be slower.

## Before and after (Part I)

There are comparison pictures from Part I only. The same frozen frame, once without and once with Neural Rendering (style “Standard”, 50%). All other settings are identical.
Taken in 4K in the photo mode of the game, shown as crops. Click to enlarge.

| Neural Rendering off | Neural Rendering on |
|---|---|
| ![Ellie, off](docs/vergleich/ellie-off.jpg) | ![Ellie, on](docs/vergleich/ellie-on.jpg) |
| ![Joel, off](docs/vergleich/joel-off.jpg) | ![Joel, on](docs/vergleich/joel-on.jpg) |
| ![Sam, off](docs/vergleich/sam-off.jpg) | ![Sam, on](docs/vergleich/sam-on.jpg) |
| ![Joel hugging Tommy, off](docs/vergleich/joel-tommy-off.jpg) | ![Joel hugging Tommy, on](docs/vergleich/joel-tommy-on.jpg) |
| ![Joel in the prologue, off](docs/vergleich/prolog-joel-off.jpg) | ![Joel in the prologue, on](docs/vergleich/prolog-joel-on.jpg) |
| ![Sarah in the prologue, off](docs/vergleich/prolog-sarah-off.jpg) | ![Sarah in the prologue, on](docs/vergleich/prolog-sarah-on.jpg) |

The pictures are from The Last of Us Part I. All rights to them belong to their owners, see [Legal](#legal).

## The settings in detail

This is what the profile **RTX 5080** sets. The names are the ones you read in the menu.

### In the mod

| Setting | Part I | Part II |
|---|---|---|
| DLSS mode | Quality, 67% | Quality, 67% |
| Neural Rendering | On | On |
| Neural Rendering: Style | Standard | Standard |
| Neural Rendering: Resolution | 50% | 100% |
| Dynamic quality | On | On |
| Frame Generation | 2x | stays with the game (see below) |
| Frame cap | Automatic (58 FPS at 120 Hz with Frame Generation) | Automatic |
| Sun shadows | 8192 | 8192 |
| Character shadows | 4096 | 4096 |
| Shadow distance | Very far | Very far |
| Lamp shadows | Very far | Very far |
| Reflections: Distance | Very far | Very far |
| Reflections: Precision | Quadruple | Quadruple |
| Distant occlusion | Very far | Very far |
| Fine contact shadows | Very fine | Very fine |
| Details: Characters, Objects, Environment | Very far | Very far |

### In the game's own graphics settings

**Part I**

- At the highest level: texture filtering and sampling, shadows (ambient, sun, lamp and point light shadows, shadow range, contact shadows), lighting including bounce light,
  ambient occlusion, reflections (also real-time reflections), refraction, depth of field, lens flares, particles, draw distance and the detail levels of objects,
  characters and environment.
- Anti-aliasing is set to a fixed value.
- **Set yourself in the game menu:** set textures and fog quality to Ultra. Mycel does not change these two.

**Part II**

- At the highest level: detail levels, textures (objects, characters, environment, effects), texture filtering, terrain, hair, shadows, reflections, ambient occlusion,
  lighting, fog, particles and particle lighting, refraction, depth of field, lens flares and water effects.
- Switched on: the game's Frame Generation (measured at 2x), NVIDIA Reflex and Async Compute. Anti-aliasing is set to a fixed value.
- The one exception downwards: the sharpening for FSR is set to 0. The profile uses DLSS, not FSR.
- Some of these settings apply only after restarting the game.

### What the profile leaves alone on purpose

These are a matter of taste or depend on your equipment: screen resolution, monitor, refresh rate, VSync, HDR and brightness, contrast, field of view, motion blur,
film grain, color fringes, vignette, bloom, lens dirt, camera shake, the HDR and image effect options of the mod, and the DLSS model (it follows the DLSS mode).

## Why these values

### Frame rates in Part I

Measured on 25 December 2026 with Frame Generation 2x: suburb 56 FPS; financial district, giraffes, rifle scene and snow 58 FPS each.

For comparison without Frame Generation, measured on 24 December 2026 with 4K, the game set to Ultra, a 120 Hz screen, a freshly started game and Neural Rendering at 50%:

| Scene | Without Frame Generation | With Frame Generation 2x |
|---|---|---|
| Boston, in front of the State House | 83 FPS | 58 FPS |
| Snow scene with the horse | 69 FPS | 58 FPS |
| Suburb in the woods | 68 FPS | 52 to 57 FPS |

These are averages at one fixed spot per scene (4 seconds each). All values are real frames.
In the suburb, the result depends on how much video memory other programs are using. Close what you do not need.

### Frame rates in Part II

Measured on 25 December 2026 (4K, DLSS Quality, Frame Generation 2x): 11 heavy scenes ran at 58 real FPS each, with Neural Rendering at 75% there,
a load of 82 to 95% and a 1% low (frame rate of the slowest hundredth of the frames) of 51 to 56 FPS. In calm scenes dynamic quality raises Neural Rendering up to 100%.

### What costs more

Measured in Part I in the suburb scene on 24 December 2026:

- Neural Rendering at 100% instead of 50% costs about 5 ms per frame (68 FPS drops to 51 FPS).
- Full resolution instead of DLSS Quality does not fit into the 16 GB of video memory. The game drops to about 5 FPS.
- After such an overflow the game can stay slower. Restarting the game helps.

### Neural Rendering: 50% or 100%?

In Part I the big step is from off to 50%. At 100% little more changes, but it costs about 5 ms per frame and about 1 GB of video memory.

| Off | 50% | 100% |
|---|---|---|
| ![Joel in the prologue, Off](docs/vergleich/prolog-joel-off.jpg) | ![Joel in the prologue, 50%](docs/vergleich/prolog-joel-on.jpg) | ![Joel in the prologue, 100%](docs/vergleich/prolog-joel-100.jpg) |
| ![Sarah in the prologue, Off](docs/vergleich/prolog-sarah-off.jpg) | ![Sarah in the prologue, 50%](docs/vergleich/prolog-sarah-on.jpg) | ![Sarah in the prologue, 100%](docs/vergleich/prolog-sarah-100.jpg) |

## A different graphics card?

Only the RTX 5080 has been tested. You can still choose the profile. If your card cannot do Neural Rendering or Frame Generation, the profile leaves those values out.
NVIDIA officially supports Neural Rendering on GeForce RTX 50 only. Frame Generation needs a GeForce RTX 40 or newer.
If it runs too slowly, save here first: Neural Rendering (lower resolution or off), then the DLSS mode (Performance instead of Quality saves 1.8 to 4 ms per frame,
measured in Part I on an RTX 5080 at 4K).

## Installation

You need one of the two games or both, Windows 10 or 11 (64 bit) and an NVIDIA GeForce RTX with a current driver. One zip file serves both games.

1. [Download Mycel](https://github.com/kewe87/mycel/releases/latest), close the game and extract the whole zip file.
2. Double-click `install.cmd`. The setup finds both games in Steam. If both are installed, choose one by number, or "Both".
3. Put the NVIDIA files into the folder `mycel\nvidia` inside the game folder.
4. Double-click `check-components.cmd`, start the game and press **F10**.

The package contains no DLL files by NVIDIA, and Mycel does not download any. A small part of NVIDIA's developer kits is built into Mycel,
see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

- **Part I** needs eight files, **Part II** only two (`nvngx_dlss.dll` and `nvngx_dlssnr.dll`), because it brings Frame Generation itself.
- All but `nvngx_dlssnr.dll` come from NVIDIA's official Streamline package: [releases](https://github.com/NVIDIA-RTX/Streamline/releases),
  zip without `aarch64` and `arm64ec` in the name (we tested version 2.14.16), folder `bin\x64`.
- `nvngx_dlssnr.dll` is not in that package (as of 24 December 2026) and we do not include it. It ships with games that support DLSS 5:
  if you own one, copy (do not move) the file from there. Without it everything works except Neural Rendering.

Step by step, file list, checksums, installation by hand and help with problems: [docs/installation-en.md](docs/installation-en.md).
What the games can do without and with Mycel: [docs/features.md](docs/features.md).

## Removing

Close the game and run `uninstall.cmd`. NVIDIA files you added stay where they are. In Part II the profile changes the game's own graphics settings:
to get the old ones back, choose **Custom** under Profile in the mod menu **before** removing. The uninstaller warns you about this.

## License

Mycel is free of charge. You may use it and show it in videos and streams; selling it, re-uploading it or passing it on is not allowed without written permission.
Full terms: [LICENSE.md](LICENSE.md). Parts by NVIDIA: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## Legal

**Not affiliated.** Mycel is an unofficial, private fan project. It is not affiliated with, endorsed, reviewed or supported by
Sony Interactive Entertainment, Naughty Dog or NVIDIA.

Copyright, trademarks, warranty and liability: [docs/rechtliches.md](docs/rechtliches.md)

# What the game can do and what Mycel adds

This page compares The Last of Us Part I and Part II (PC) without and with the Mycel mod. The "Game alone" column, the measured values and the costs further below come from Part I unless stated otherwise. Whatever works in Part I only is marked "(Part I only)"; everything else exists in both games. Mycel adds its own menu to the game, but it does not replace all of the game's settings. It is tuned for an RTX 5080 and a 4K screen at 120 Hz (Hz = how often per second the screen shows a picture); other graphics cards have not been tested. Where it says "not measured yet", the game's value has not been looked up so far.

**Marks behind an option name**

- **new:** not found in the game.
- **more:** adds something on top of the value the game is currently using, or sets a minimum. How far this goes beyond the highest value in the game's menu has not been measured yet.
- **different:** can be set or switched off in a way that differs from the game.
- **comfort:** does not change the picture.

**Requirements:** Neural Rendering needs a GeForce RTX 50 card and files from NVIDIA. NVIDIA plans to add the RTX 40 series later, without a date so far (as of 24 December 2026, [source](https://www.nvidia.com/en-us/geforce/news/dlss-5-3d-guided-neural-rendering/)). Mycel does not include these files.

## Overview

| Area | Game alone, at most (Part I) | With Mycel | In which game |
|---|---|---|---|
| Neural Rendering (an AI reworks the finished picture) | not found | DLSS 5, with style and resolution | Part I and II |
| Upscaling the picture | FSR or the game's DLSS, or full resolution | plus newer DLSS models to choose from | Part I and II |
| Frame rate | own frame cap, VSync, Frame Generation; maximum values not measured yet | own frame caps, DLSS mode, dynamic quality | Part I and II |
| Frame Generation and VSync | own switches | Frame Generation 2x to 4x, VSync | Part I only; in Part II both stay with the game |
| Chapters | not measured yet | jump to chapters and checkpoints | Part I and II |
| HDR | own HDR, no control for highlights found | highlights and their color adjustable | Part I and II |
| Shadows | own controls, maximum values not measured yet | higher resolution and distance | Part I and II |
| Reflections | own controls, maximum values not measured yet | distance, precision, strength | Part I and II |
| Light and fog | not measured yet | occlusion, light bounce, fog, flashlight | Part I and II |
| Details | own controls, maximum values not measured yet | full detail up to a greater distance | Part I and II |
| Image effects | some own controls | can be switched off one by one | Part I and II |
| Performance display and measuring | not measured yet | overlay, recording, case display | Part I and II |
| Stutter search | not measured yet | records where the time went during stalls | Part I only |

DLSS is NVIDIA's technology that enlarges a picture calculated at a smaller size. FSR is a comparable technology that the game also offers.

## Neural Rendering

Switching it on and off applies instantly. The resolution can also be changed while playing. Whether the style applies instantly is not confirmed. If a DLSS mode is missing for it, the menu tells you.

| Option | Game alone | Choices with Mycel | What you see |
|---|---|---|---|
| Neural Rendering (new) | not found | On, Off | Light, skin and materials look different. Costs performance and video memory. |
| Style (new) | not found | Standard, Natural, Cinematic | A matter of taste: Cinematic is soft and film-like, Standard has the strongest effect. |
| Resolution (new) | not found | 50%, 75%, 100% | Share of the 4K output that Neural Rendering works at (1080p, 1620p, 2160p). More costs much more performance and video memory. |

## Frame rate

FPS means frames (pictures) per second. VSync matches the frames to the screen's timing so the picture does not tear. Frame cap, DLSS mode and VSync apply instantly; changing the DLSS mode causes a short pause. For DLSS model and Frame Generation this is not confirmed in every case. Some changes only apply from the next start, and the menu says so. Mycel remembers the DLSS level and frame cap you choose here or through a profile and restores them after the start; if you change them later in the game's menu, the new value counts. What you never chose in Mycel stays up to the game.

| Option | Game alone | Choices with Mycel | What you see |
|---|---|---|---|
| Profile (new) | not found | Custom, RTX 5080 | Sets many options at once, see below. Default "Custom": nothing is changed on its own. |
| Adapt when video memory is full (new, Part I only) | not found | Off, On (default Off) | If video memory runs out, Mycel turns graphics down for a while and back up once there is room. |
| Frame cap (different) | own frame cap or uncapped; available values not measured yet | None, 28 FPS, 38 FPS, 58 FPS, 116 FPS, Automatic | Smoother running. "Automatic" follows your screen and Frame Generation. |
| DLSS mode (different) | Quality, Balanced, Performance or full resolution | Quality 67%, Balanced 59%, Performance 50%, Full resolution 100% | How much the game renders itself. Less leaves headroom for higher detail. |
| DLSS model (new) | the game's DLSS (older version 3.1.2) | As in the game, Model M, Model K, Model L, Model J | Which of NVIDIA's DLSS models enlarges the picture. |
| Dynamic quality (new) | not found | Off, On | Renders Neural Rendering at a lower resolution in heavy scenes and afterwards as chosen again, never higher. Does nothing without Neural Rendering. |
| VSync (different, Part I only) | own switch, on or off | On, Off | Prevents tearing. Overrides the switch in the game. |
| Frame Generation (different, Part I only) | present in the game menu; highest level not measured yet | Off, 2x, 3x, 4x | NVIDIA generates frames between the real ones: for each real frame, two, three or four are shown (measured in our own test scene). Frame Generation in the game menu must be off. |

With Frame Generation, NVIDIA Reflex (reduces the delay of your controls) keeps the frame cap. At 120 Hz, 2x turns 58 FPS into 116 FPS.

**Profile "RTX 5080" in Part II:** It sets DLSS Quality, Neural Rendering on (Standard, 100%), dynamic quality, the frame cap "Automatic", the highest levels for shadows, reflections and details, and many of the game's graphics settings, including its Frame Generation. Measured on 25 December 2026 (4K, DLSS Quality, Frame Generation 2x): 11 heavy scenes at 58 real FPS each, with Neural Rendering at 75% there, a load of 82 to 95% and a 1% low of 51 to 56 FPS. With dynamic quality, up to 100% in calm scenes. "Custom" restores the settings from before; choose it before removing Mycel if you want the old graphics settings back.

**Profile "RTX 5080" in Part I:** Measured on an RTX 5080 at 4K and 120 Hz: 52 to 58 real FPS with Frame Generation, 68 to 83 FPS without. It sets DLSS Quality, Neural Rendering on (Standard, 50%), Frame Generation 2x with the frame cap "Automatic" (58 FPS at 120 Hz), and the highest or a high level for shadows, reflections, distant occlusion, contact shadows and details. HDR, image effects, overlay, VSync and the DLSS model stay as you have them. When you change an option from the profile, it shows "Custom" again. When you choose "Custom" yourself, the settings from before the profile come back, even after a restart. If the card cannot do Neural Rendering or Frame Generation, the profile leaves these values out. There is no profile for other cards yet, because nothing has been measured there.

**Adapt when video memory is full (Part I only):** The steps come one after another, each followed by three seconds of measuring: full resolution to Quality, Neural Rendering 100 to 75 to 50%, DLSS Quality to Balanced to Performance. Only what you had set higher; Neural Rendering is never turned off completely, shadows and textures stay. It goes back up only after there has been enough free memory for 30 seconds, preferably while loading. Your choice stays saved; the menu then shows for example "Quality, temporarily Balanced".

**DLSS model:** When you change the DLSS mode, in Mycel's menu or in the game's menu, Mycel picks the model NVIDIA intends for it: K for Quality, Balanced and full resolution, M for Performance. You can then choose another one; it stays until the next change of the mode. "As in the game" is never changed. The models need a newer DLSS file (version 310 or later), see the installation instructions. If the NVIDIA App is set to force a model for the game, that model runs whatever you choose here; the menu then says so and where to change it.

## Chapters

**Warning:** A jump overwrites the autosave. Back it up first. Jumps, restart and the steps back and forward load the section.

| Option | Game alone | Choices with Mycel | What you see |
|---|---|---|---|
| Chapters (comfort) | not measured yet | list of chapters | Choose the chapter first, then the checkpoint. |
| Checkpoint (comfort) | not measured yet | list of locations | The location within the chapter. |
| Jump there (comfort) | not measured yet | Jump | Loads the selected checkpoint. |
| Restart section (comfort) | not measured yet | Restart | The current section starts over. |
| Previous section (comfort) | not measured yet | Back | One step back, including steps that are not in the list. |
| Next section (comfort) | not measured yet | Next | One step forward, including steps that are not in the list. |

## HDR

HDR shows a wider range between dark and bright. Nits are the unit of brightness. Highlights apply instantly.

| Option | Game alone | Choices with Mycel | What you see |
|---|---|---|---|
| Highlights (new) | no control found; brightest spots in the main menu about 1550 nits | Original, Medium, Soft, Very bright | How glaring bright spots are. "Medium" gave about 775 nits and suits TVs with roughly 600 to 800 nits. "Soft" is lower, "Very bright" is higher. |
| Highlight color (new) | not measured yet | Original, Slightly less | Glaring lights lose some color. A matter of taste. |

## Shadows

Change the shadow resolution only before a restart: each change while playing takes up additional video memory.

| Option | Game alone | Choices with Mycel | What you see |
|---|---|---|---|
| Sun shadows (more) | own control; maximum not measured yet | Original, 4096, 8192 (at least this value) | Sharper shadows outdoors. |
| Character shadows (more) | not measured yet | Original, 2048, 4096 (at least this value) | Sharper shadows on the main characters. |
| Shadow distance (more) | own control; maximum not measured yet | Original, Far, Very far | Sun shadows reach further away (about 1.6 times with "Very far"). |
| Lamp shadows (more) | control for sharpness exists; distance not measured yet | Original, Far, Very far | Lamps still cast shadows at 1.5 or 2 times the distance. |

## Reflections

The options on this page act while you play.

| Option | Game alone | Choices with Mycel | What you see |
|---|---|---|---|
| Distance (more) | own controls for reflections; maximum not measured yet | Original, Far, Very far | Objects further away are reflected too (1.5 or 2 times). |
| Precision (more) | not measured yet | Original, Double, Quadruple | More steps per reflection ray, so more accurate reflections. |
| Strength (different) | not measured yet | Original, Soft, Strong | Reflections are weaker or more visible. A matter of taste. |

## Light and fog

The options on this page act while you play. "Occlusion" means the soft shadows that appear where little light gets in.

| Option | Game alone | Choices with Mycel | What you see |
|---|---|---|---|
| Ambient occlusion (different) | not measured yet | Original, Soft, Strong | Weaker or stronger shadows in corners and gaps. A matter of taste. |
| Distant occlusion (more) | not measured yet | Original, Far, Very far | These shadows stay visible further into the distance. |
| Directional occlusion (different) | is on | Original, Strong, Off | Shadows take the direction of the light into account. |
| Fine contact shadows (more) | is on | Original, Finer, Very fine, Off | Small shadows where objects touch. |
| Light bounce (more) | own switch; strength not measured yet | Original, More, Much more | More indirect light from lit surfaces. A matter of taste. |
| Fog (different) | control for quality; density not measured yet | Original, Less, More | Thinner or thicker fog. A matter of taste. |
| Flashlight (more) | not measured yet | Original, Larger, Very large | A larger and wider light cone. |

## Details

The options on this page act while you play. In the distance a game shows simplified models. These options push that boundary further back.

| Option | Game alone | Choices with Mycel | What you see |
|---|---|---|---|
| Characters (more) | own control; maximum not measured yet | Original, Far, Very far | Characters keep full detail at 1.5 or 2 times the distance. |
| Objects (more) | own control; maximum not measured yet | Original, Far, Very far | Objects keep full detail at 1.5 or 2 times the distance. |
| Environment (more) | own control; maximum not measured yet | Original, Far, Very far | The environment keeps full detail at 1.5 or 2 times the distance. |

## Image effects

The options on this page act while you play. Almost all of them are a matter of taste.

| Option | Game alone | Choices with Mycel | What you see |
|---|---|---|---|
| Film grain (different) | control not measured yet | Original, Off | No film-like noise. Neural Rendering gets a cleaner image. |
| Chromatic aberration (different) | control not measured yet | Original, Off | No color fringes towards the screen edges. |
| Vignette (different) | control not measured yet | Original, Off | The screen edges are no longer darkened. |
| Game sharpening (different) | control not measured yet | Original, Off | The picture looks more natural but softer. |
| Motion blur (different) | own control | Original, Off | A clearer picture when turning and running, better for Neural Rendering and Frame Generation. |
| Depth of field (different) | own control for quality | Original, Off | The background stays sharp too, also in cutscenes, where the blur is often intended. |
| Bloom (different) | control not measured yet | Original, Half, Off | Less glow around bright areas. |
| Lens dirt (different) | control not measured yet | Original, Off | No spots like on a camera lens against bright light. |

## Overlay

The performance overlay can be switched instantly with F9.

| Option | Game alone | Choices with Mycel | What you see |
|---|---|---|---|
| Performance overlay (comfort) | not measured yet | Off, Compact, Detailed | FPS and load on screen. "Detailed" also shows the "Bottleneck" line, which says what is holding things back. |
| Position (comfort) | not measured yet | Top right, Top left, Bottom right, Bottom left | Which corner the overlay sits in. |
| Record measurements (comfort) | not measured yet | On, Off | Saves FPS, memory and location every second to `mycel\captures` in the game folder. |
| Case display (comfort) | not measured yet | Off, On | Shows the values through the CaseHUD program on a display in the PC case instead of in the game. |
| Stutter search (comfort, Part I only) | not measured yet | Off, Basic, Precise | On stalls, writes to a file where the time went. Everything stays on this PC. |
| Warn when video memory is full (new) | not found | On, Off (default On) | If video memory runs out, a yellow bar with a warning triangle slides out of the top edge of the screen: "Warning: VRAM overcommitted, 1.3 GB in RAM". The number is what was additionally moved to system memory. |
| Warn when something is not running (new, Part I only) | not found | On, Off (default On) | If DLSS, Neural Rendering or Frame Generation are switched on but not running for a lasting reason (locked, file missing, start failed, card cannot do it, Frame Generation keeps reporting an error), the same bar says so once per game start, only inside a game section and not on the title screen: "Warning: Frame Generation is not running". The menu shows the reason. |

## Comparing before and after

| Key | What it does |
|---|---|
| F8 (new) | Switches between the picture as without Mycel and with Mycel. Your settings stay as they are. |
| Ctrl + F8 (new) | Saves a pair of pictures, without and with Mycel, to `mycel\captures` in the game folder. |

## What the options cost

Measured in Part I on an RTX 5080 at 4K, each at one fixed spot. The number is the extra time per frame; it can differ elsewhere and on other cards.

| Option | Extra per frame |
|---|---|
| Neural Rendering 75% instead of 50% | 2.0 ms |
| Neural Rendering 100% instead of 50% | 5.0 ms and about 1 GB of video memory |
| DLSS Quality instead of Performance | 1.8 to 4 ms |
| Lamp shadows Far / Very far | 0.14 / 0.27 ms |
| Environment (level of detail) | 0.1 ms |
| Other picture options | 0.05 ms at most |
| Full resolution | Video memory overflows, the game slows down badly |

Shadows were measured at a spot with little sun; no difference could be seen there.

## Headroom for stronger cards

Only the RTX 5080 has been tested. If you have a stronger card, you can try these higher levels. Whether they run smoothly there has not been checked.

- Neural Rendering: resolution 75% or 100%
- Sun shadows: 8192
- "Very far" for shadow distance, lamp shadows, reflections, occlusion and details
- "Quadruple" for reflection precision
- a higher DLSS mode, meaning Quality or full resolution

Whether Neural Rendering and Frame Generation work is reported by the graphics card and driver. If they refuse, the feature stays off.

## What Mycel does not change

- The settings in the game's menu remain. For example, Mycel has no choice of its own for FSR, draw distance, fog quality or real-time reflections.
- Mycel does not add ray tracing (lighting calculated by tracing rays).
- Mycel contains no game files, does not overwrite original files and does not circumvent copy protection.
- "Reset picture quality" sets HDR, shadows, reflections, light, details and image effects back to the original. Neural Rendering, frame rate and overlay stay as they are.

## Not measured yet

- The highest values in the game's menu have not been looked up yet.---

Mycel is an unofficial fan project and is not affiliated with Sony, Naughty Dog or NVIDIA. More in the [legal notice](rechtliches.md).

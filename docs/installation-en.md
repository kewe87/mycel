# Installing Mycel

[Deutsch](installation.md)

Mycel is an unofficial graphics mod for The Last of Us Part I and The Last of Us Part II on PC. In the game, press **F10** to open its menu.

## What you need

- The Last of Us Part I or Part II for PC (or both). The setup finds Steam installations on its own.
- Windows 10 or 11 (64 bit) and an NVIDIA GeForce RTX with a current driver. Mycel is tuned for an RTX 5080 and 4K at 120 Hz.
- For Frame Generation: GeForce RTX 40 or newer, with "Hardware-accelerated GPU scheduling" turned on in Windows.
- For Neural Rendering (DLSS 5): **GeForce RTX 50**. NVIDIA officially supports it on these cards only. It has been announced for RTX 40, without a date ([NVIDIA announcement](https://www.nvidia.com/en-us/geforce/news/dlss-5-3d-guided-neural-rendering/)).
- Microsoft's Visual C++ runtime. It is usually there already. If it is missing, the setup tells you: https://aka.ms/vs/17/release/vc_redist.x64.exe

## Installing Mycel

1. **Close the game** and **extract the whole zip file** (right-click it, "Extract All"). Do not start anything from inside the zip.
2. Double-click **`install.cmd`**. No administrator rights are needed.
3. Add the NVIDIA files (next section), then verify them with **`check-components.cmd`**.
4. Start the game and press **F10**.

If the setup finds both games, choose one by number, or "Both", for installing as well as for checking and removing. If it finds none, choose the folder that
contains `tlou-i.exe` (Part I) or `tlou-ii.exe` (Part II). The setup tells the games apart by this file. The setup speaks German or English, following your Windows language.

### What Windows may show

Mycel is not digitally signed. Because the files come from the internet, Windows may ask on the first start:

- "Open File - Security Warning": click **Run**.
- "Windows protected your PC": click **More info**, then **Run anyway**.

Only do this if you got the zip from the page where Mycel was published. All scripts are readable text: you can open them in Notepad first.
The setup does not change any Windows settings.

### By hand, without the setup

In the extracted package, open the folder `game-folder\part1` (Part I) or `game-folder\part2` (Part II) and drag its **contents** into that game's folder.
Never use the folder of the other game. In Steam you find it by right-clicking the game, "Manage", "Browse local files".

- **The first time**, Windows must not ask about any file. If it asks whether to replace `version.dll`, another mod is already there: cancel and remove that mod first.
  The same applies if there is a `winmm.dll` in the game folder.
- **When updating**, replace `version.dll` and `mycel.core.dll`. Skip `rules.cfg` (your rules) and your own `casehud.png`.

## The NVIDIA files

No DLL files by NVIDIA come with Mycel, and it does not download any: you add them yourself. A small part of NVIDIA's developer kits
is built into Mycel, see [THIRD-PARTY-NOTICES.md](../THIRD-PARTY-NOTICES.md).
They go into **one** folder inside the game folder: `mycel\nvidia`. Nothing from NVIDIA goes next to the game's files.

- **Part I:** all eight files (seven from the Streamline package and `nvngx_dlssnr.dll`).
- **Part II:** only two, `nvngx_dlss.dll` (from the Streamline package) and `nvngx_dlssnr.dll`. The game brings Frame Generation and Streamline itself.

### Seven files from the Streamline package

The repository `NVIDIA-RTX/Streamline` is NVIDIA's official one: an account verified by GitHub, linked from https://developer.nvidia.com/rtx/streamline

1. Open https://github.com/NVIDIA-RTX/Streamline/releases
2. Under "Releases" there are three zips. Take the one **without** `aarch64` and `arm64ec` in the name. We tested version **2.14.16** (16 October 2026): `streamline-sdk-v2.14.16.zip`.
3. Extract it. The DLLs are in `bin\x64`. Do **not** use the folder `bin\x64\development`.
4. Copy into `mycel\nvidia`: for Part I these seven files: `nvngx_dlss.dll`, `nvngx_dlssg.dll`, `sl.interposer.dll`, `sl.common.dll`, `sl.dlss_g.dll`, `sl.reflex.dll`, `sl.pcl.dll`; for Part II only `nvngx_dlss.dll`.

NVIDIA's license applies to these files. A newer version may work; we just have not tested it.
Always take the five `sl.` files from the same zip.

### nvngx_dlssnr.dll (Neural Rendering)

NVIDIA currently does not offer this file in the Streamline package (as of 24 December 2026). For legal reasons we do not include it either.
It ships with games that support DLSS 5: if you own such a game, copy the file from there into `mycel\nvidia`.
**Copy it, do not move it**, or the other game will be missing it. Without it everything works except Neural Rendering.

It can be deep inside subfolders. Open that game's folder and type `nvngx_dlssnr.dll` into the search box at the top right of Explorer.

## The finished folder

```
The Last of Us Part I\          game folder
├─ tlou-i.exe                   [game]
├─ nvngx_dlss.dll               [game]    the game's old version, leave it as it is
├─ version.dll                  [Mycel]
└─ mycel\                       [Mycel]
   ├─ mycel.core.dll            [Mycel]
   ├─ rules.cfg                 [Mycel]   your rules
   ├─ casehud.png               [Mycel]
   └─ nvidia\                   Mycel creates this folder empty
      ├─ nvngx_dlss.dll         [NVIDIA]
      ├─ nvngx_dlssg.dll        [NVIDIA]
      ├─ sl.interposer.dll      [NVIDIA]
      ├─ sl.common.dll          [NVIDIA]
      ├─ sl.dlss_g.dll          [NVIDIA]
      ├─ sl.reflex.dll          [NVIDIA]
      ├─ sl.pcl.dll             [NVIDIA]
      └─ nvngx_dlssnr.dll       [NVIDIA]  from your own DLSS 5 game
```

For Part II:

```
The Last of Us Part II\         game folder
├─ tlou-ii.exe                  [game]
├─ version.dll                  [Mycel]
└─ mycel\                       [Mycel]
   ├─ mycel.core.dll            [Mycel]
   ├─ rules.cfg                 [Mycel]   your rules
   ├─ casehud.png               [Mycel]
   └─ nvidia\                   Mycel creates this folder empty
      ├─ nvngx_dlss.dll         [NVIDIA]
      └─ nvngx_dlssnr.dll       [NVIDIA]  from your own DLSS 5 game
```

While you play, Mycel creates further files in the `mycel` folder (settings and logs).

## Checking

Double-click **`check-components.cmd`**. It checks the third-party components from NVIDIA; it only reads and changes nothing. For each file your game needs (Part I: eight, Part II: two) it shows one message. Further files in `mycel\nvidia` do no harm in Part II;
for Frame Generation it says there "comes with the game itself".

| Message | Meaning |
|---|---|
| OK, tested version | exactly the file we tested |
| Genuine NVIDIA file, but version X is untested (tested: Y) | not an error; X is newer, older or a different build |
| Do not use: the file has been changed or is not from NVIDIA | no valid signature: delete it and get it again |
| Do not use: a different NVIDIA file under this name | the file was mixed up or renamed |
| Missing | with what will not work and where to find it |

If the `sl.` files have different versions, the check reports that separately.

### Checksums

| File | Bytes | Version | SHA-256 |
|---|---|---|---|
| `nvngx_dlss.dll` | 58956912 | 310.9.16 | `d00b5b0ab29c3ca101b70c3a5ecb3a01b7ef33766a3383a28a18623083e6123e` |
| `nvngx_dlssg.dll` | 7506544 | 310.9.16 | `8d59d49b36410dd6b62fef2503a5871d347415bd85d943fa0848563a95dd50c7` |
| `sl.interposer.dll` | 652928 | 2.14.16 | `b1d7395aebd7b9722841d64dcf7433680020b6a8e421f851c16d5ba0c2182edf` |
| `sl.common.dll` | 843904 | 2.14.16 | `38eea3b4209afc455636ea372b5933d65fcc13becec6c84d101dcfc4d8648f75` |
| `sl.dlss_g.dll` | 637056 | 2.14.16 | `3ed9538df724993bea8a050195a6a78b9c8c8a566d5b05ade477aab3c390e90f` |
| `sl.reflex.dll` | 388736 | 2.14.16 | `443577e869352436ff7ec8f4d9c90418d3e95368436ce219261e0f4f07a38122` |
| `sl.pcl.dll` | 360064 | 2.14.16 | `5698c38e722318681f215c9fe68e45b9bedd51378acc699d8eee26e961e57770` |
| `nvngx_dlssnr.dll` | 266424944 | 310.9.16 | `2bc19bc09a7b89dd44f73e2ac0108fcc586e2154bdd0830f242f4f040e28789f` |

The package contains the same values in `checksums.txt`. To compute them yourself: open the folder `mycel\nvidia`, type `powershell` into the address bar,
press Enter, then run `Get-FileHash *.dll | Format-List`. Upper or lower case of the checksum does not matter.

## What is missing without which file

| Missing | What will not work in Part I | What will not work in Part II |
|---|---|---|
| `nvngx_dlss.dll` | the new DLSS models | the new DLSS models |
| `nvngx_dlssg.dll` or one of the five `sl.` files | Frame Generation | not needed, the game brings it itself |
| `nvngx_dlssnr.dll` | Neural Rendering | Neural Rendering |

Everything else in Mycel works without any NVIDIA files.

## Updating

Close the game, extract the new zip and run `install.cmd` again. Your settings and the files in `mycel\nvidia` are kept.

## Removing

Close the game and run **`uninstall.cmd`**. It asks whether to keep your settings and only removes what belongs to Mycel, including the link
`nvngx_dlssnr.dll` that Mycel puts next to the program file while you play.

If you used a profile in **Part II**, it has changed graphics settings of the game. If you want the old ones back, choose in the mod menu (F10) under Frame rate,
Profile: Custom **before** removing. The setup points this out and asks whether to remove anyway. In Part I the game's own settings file applies again after removal.

The NVIDIA files you added stay in `mycel\nvidia`: delete that folder yourself if you no longer need them.

If you installed by hand, remove by hand: `version.dll`, the `mycel` folder and, if present, the `nvngx_dlssnr.dll` that Mycel created next to the program file.

## Common problems

**The menu does not open (F10).**
Is `version.dll` right next to `tlou-i.exe` or `tlou-ii.exe`, is it the build for this game, and is `mycel.core.dll` in the `mycel` folder? Is the Visual C++ runtime installed (link above)?
Did your antivirus remove a file? The log is in `mycel\mycel.log`.

**Frame Generation is greyed out (Part I).**
Run `check-components.cmd`. Also check: RTX 40 or newer, "Hardware-accelerated GPU scheduling" on, current driver. Then restart the game.

**Neural Rendering is greyed out.**
Do you have a GeForce RTX 50? It will probably not work on other cards: NVIDIA officially supports it there only.
Is `nvngx_dlssnr.dll` in `mycel\nvidia`, and what does `check-components.cmd` say about it? Is your driver current?

**Something stopped working after a game update.**
Remove Mycel and check that the game runs without it. An update can break Mycel until there is a new version.

**The setup says the game is still running.**
Close the game. If necessary, check in Task Manager whether `tlou-i.exe` or `tlou-ii.exe` is still running.

## Legal

Mycel is an unofficial fan project, not affiliated with Sony Interactive Entertainment, Naughty Dog or NVIDIA. It contains no game files, and no DLL files by NVIDIA come with it;
a small part of NVIDIA's developer kits is built in ([notices](../THIRD-PARTY-NOTICES.md)). Terms of use: [LICENSE.md](../LICENSE.md).
Use at your own risk and back up your save files first. See the [legal notice](rechtliches.md) for details.

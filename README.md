# PlayVision

A fullscreen look for [Playnite](https://playnite.link): your games as real, rendered game cases on a dark glass stage.

**[Download PlayVision 1.0](https://github.com/salahdinmouk-source/PlayVision/releases/latest)**: get `PlayVision_1.0.zip`.

## What it does

- Your games sit in one row of game cases. The cases were pre-rendered in Blender and play frame-exact on your graphics card, and each game's own cover is drawn onto its case live.
- Select opens the case: the booklet shows the cover and the game's description, and the disc sits on the right. Select again plays the launch animation and starts the game. Back closes the case.
- A short intro plays once each time Playnite starts in fullscreen.
- PS2 games (`.iso` disc images) get their real case scan and disc art automatically.

## What's in the zip

| File | What it is |
|---|---|
| `PlayVision_1.0.pext` | The add-on. It draws the stage (132 MB, almost all of it the animation clips). |
| `PlayVision_Theme_1.0.pthm` | The fullscreen theme that puts the stage on screen. |

You need **both**. The theme alone shows an empty screen, and the add-on alone shows nothing.

## Install

1. Close Playnite.
2. Double-click `PlayVision_1.0.pext`, then `PlayVision_Theme_1.0.pthm` (or drag each onto the Playnite window). Playnite asks you to confirm each one.
3. Start Playnite in fullscreen mode. Open the main menu, then **Settings > Visuals > Theme**, and pick **PlayVision**.
4. Restart Playnite.

## Needs

- Playnite 10 (fullscreen mode).
- Windows 10 or 11 with the built-in video codecs. On "N" editions of Windows, install the Media Feature Pack.
- A graphics card that supports DirectX 9 pixel shaders. Any card from the last 15 years does.
- About 800 MB of memory for Playnite while PlayVision runs.
- The clips are 1080p. They're scaled up cleanly on a 4K screen and look best at 60 Hz.

## PS2 covers and disc art

For PS2 games whose game file is an `.iso`, PlayVision reads the serial (for example `SLES-52822`) from the disc.

- Case scans come from the community collection [xlenore/ps2-covers](https://github.com/xlenore/ps2-covers).
- Disc art comes from the LaunchBox Games Database. This is a one-time 111 MB download. PlayVision checks again at most once a week, and only when a disc is still missing.

Both are saved on your PC in Playnite's `ExtensionsData` folder. Nothing is uploaded. Other games use the cover Playnite already has for them.

## Remove

Pick another fullscreen theme first. Then go to **Add-ons > Installed**, uninstall PlayVision, and delete the theme under **Settings > Visuals**.

## Credits and licenses

- PlayVision is **free and non-commercial**. Don't sell it, and don't sell anything made from it. The reason is the memory card model below, which is licensed for non-commercial use only.
- Memory card shape: "playstation 2 memory card" by PrintChallenge on [Thingiverse](https://www.thingiverse.com/thing:5878074), licensed Creative Commons Attribution-NonCommercial. The materials, wear and lighting were made for PlayVision.
- The theme is built on Playnite's Default fullscreen theme (MIT License). The notice is in `LICENSE-Playnite.txt` inside the theme package.
- Case scans: the xlenore/ps2-covers collection. Disc art: the LaunchBox Games Database. Neither is included; both are downloaded on your own PC.
- All sounds in PlayVision were synthesized for it. They contain no samples.
- PlayStation and PS2 are trademarks of Sony Interactive Entertainment. PlayVision is a fan-made theme and is not affiliated with or endorsed by Sony or by Playnite.

By Salah Eddine El Moukhtari

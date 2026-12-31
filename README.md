# Yuni's Quest

A 3D action-platformer built in Unity. You play as **Yuni T.**, an ambitious young woman taking her first steps toward becoming a legendary adventurer. Living on the edge of a quiet rim village, Yuni has spent her whole life looking at the distant mountain peaks, dreaming of joining the Guild.

> Course project for CSELEC3B (4CSB) by Paul Christian A. Tura.

<!-- Add 2-3 screenshots or a GIF here, for example:
![Gameplay](docs/screenshot1.png)
-->

## Download and play (Windows)

1. Go to the **[Releases](../../releases)** page of this repository.
2. Download `YunisQuest-Windows.zip`.
3. Extract the whole zip (do not run the game from inside the zip).
4. Run `YunisQuest.exe`.

## Controls

| Key | Action |
| --- | --- |
| W A S D | Move |
| Space | Jump / double jump / triple jump |
| Shift | Sprint |
| Left click | Attack (sword combo) |
| E | Interact |
| D F J K | Rhythm minigame lanes |

The double jump is unlocked by the Mountain Potion. The triple jump (Super Jump) is unlocked by collecting all the gems.

## Features

- Three levels with their own objectives and a boss fight in Level 3
- Rhythm minigame triggered by talking to an NPC
- Sword combat unlocked in the Level 3 cutscene
- Hazards, moving platforms, spinning blades and crushing walls
- Home screen with How to Play, scrolling Credits and Exit, plus a loading screen between scenes

## Playtest

The game was playtested and a reflection was written about the results. Main findings: controls, camera, UI and performance worked well; Level 2 needs checkpoints; the goal and story of Level 1 need to be clearer.

## Built with

- Unity 6 (6000.3.10f1), Universal Render Pipeline
- Cinemachine, Timeline, TextMeshPro

## Opening the project

1. Install Unity 6000.3.10f1 from Unity Hub.
2. Clone this repository and add the folder in Unity Hub.
3. Open `Assets/Scenes/Bootstrap` and press Play.

Scene order in Build Settings: Bootstrap, MainMenu, Level1, RhythmMinigame, Level2, Level3.

## Credits

All assets are licensed from the Unity Asset Store and are also credited in the in-game Credits screen:

AureDevGames, BitGem, BenjaTheMaker, Serhat's Marketplace, Haon, Polytope Studio, Gigel3d, Ninfea L.M., Dr.Game, Unity Technologies.

Paid asset packs must not be redistributed on their own. The source project is shared for coursework; please do not extract and reuse the licensed assets.

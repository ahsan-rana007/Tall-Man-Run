# Tall Man Run

▶️ **[Play the WebGL demo](https://ahsan-rana007.github.io/Tall-Man-Run/)**

A hyper-casual 3D runner built in Unity. Your character runs down a track, passes through gates that grow or shrink his body, and must reach the finish tall enough to win the level.

## Gameplay / Features

- Gate-based grow/shrink mechanics that change the runner's height and body (`Gates`, `Botcontroller`)
- 10 hand-built levels plus a level-loader scene, with level number display and next/restart/skip flow
- Win/fail panels, particle effects and grow/shrink sound feedback
- Mobile hyper-casual GUI, sounds and follow camera
- AdMob banner, interstitial and rewarded ads integrated via an `AdManager`

## Tech Stack

- Unity 2021.3.12f1
- C#
- Google Mobile Ads (AdMob)
- Animation Rigging package
- TextMesh Pro / uGUI

## Project Structure

- `Assets/Scripts/` — player/bot controller, gates, camera, UI and ad logic
- `Assets/Scenes/` — `Level 1` to `Level 10` and `LevelLoader`
- `Assets/prefabs/`, `Assets/Materials/`, `Assets/Animations/`, `Assets/Sounds/` — level content
- `Packages/manifest.json` — package dependencies

## Getting Started

1. Clone this repository.
2. Open the project folder in Unity Hub using the Unity version listed above (or a compatible newer 2021/2022 LTS release).
3. Let Unity import the assets and resolve packages from `Packages/manifest.json`.
4. Open the main scene listed in the project structure and press Play in the Editor.
5. For a device build, switch the platform in Build Settings (Android is the primary target for these mobile projects) and build as usual.

## Notes

- AdMob / Unity Ads / Google API identifiers in this repository were replaced with placeholders (for example `YOUR_ADMOB_APP_ID`); add your own IDs before publishing a build.

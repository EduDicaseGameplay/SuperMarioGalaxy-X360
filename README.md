# Super Mario Galaxy for Xbox 360

**English** | [Português](README.pt-BR.md)

An unofficial native port of Super Mario Galaxy to the Xbox 360 (RGH/JTAG consoles). It is not an emulator: the game's program is statically recompiled and runs as an Xbox 360 executable.

**Status: work in progress.** There is no download yet.

## Screenshots

Captured on a real Xbox 360, version 0.3.0.

| | |
|---|---|
| ![Title screen](screenshots/01-title.jpg) | ![Castle gardens](screenshots/02-castle-gardens.jpg) |
| ![Lake](screenshots/03-lake.jpg) | ![Star Festival](screenshots/04-star-festival.jpg) |
| ![Story movie](screenshots/05-story-movie.jpg) | ![Toad Town](screenshots/06-toad-town.jpg) |

## Features

- Native 1280x720 rendering, with lower resolutions available in the menu
- 60 FPS target; one 7.5-minute console session had a median of 59.7 FPS
- Xbox 360 controls and button prompts, with remappable buttons
- The Wii Remote spin and pointer adapted to the controller
- English, Spanish, French and Brazilian Portuguese
- Saving, vibration and an in-game settings menu

## What has been tested

- **On a real console:** the opening part of the game.
- **In an emulator (Xenia):** all 116 missions load and run in short automated tests.
- A full playthrough has not been done yet.

## Game files

This repository contains no game files and no executable. The port is based on the USA version, and you will need files from your own copy of the game.

## Credits

- [Petari](https://github.com/SMGCommunity/Petari): Super Mario Galaxy decompilation, used for names and formats (CC0)
- sms_gx and sms_audio: graphics and audio base, SoftwareAura LLC (MIT)
- mkdd-nx: base for the movie player, digdat0 (MIT)
- Aileron: settings menu font (CC0)

Super Mario Galaxy belongs to Nintendo. This project is not affiliated with or endorsed by Nintendo or Microsoft.

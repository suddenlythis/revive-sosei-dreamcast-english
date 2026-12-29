# Revive... - Sosei (Dreamcast) English translation v1.0

An unofficial fan translation patch for **Revive... Sosei** (Revive... - Sosei / REVIVE... 〜蘇生〜).
It contains only the changes to the game's files, not the game. You need your own copy of
**Revive... - Sosei (Japan)** (T-1301M), the Redump version.

Revive... Sosei is a horror adventure game from Data East, released in Japan in 1999 for the Sega Dreamcast. It is the follow-up to Doukoku Soshite... on the Saturn. It is told in the first person, in text over painted pictures with Japanese voices, and it plays as a search of one building, room by room, with deadly traps, romance routes and more than twenty endings. This release has the full game in English.

One summer evening a seventeen-year-old boy breaks into a sealed marine research institute with his classmate Nao. His sister Kiharu went in there after a letter claiming that her dead mother is alive. The building's emergency shutters have come down behind them. Inside are a handful of strangers, a silent little girl and a hidden project called Alchemy, and the night is only beginning.

**[Download the patch (v1.0)](https://github.com/suddenlythis/revive-sosei-dreamcast-english/releases/tag/v1.0)**
 · [How to install](INSTALL.md) · [Checksums](SHA1SUMS.txt)

<p align="center">
  <img src="screenshots/01_title.png" alt="The title screen">
</p>

## Progress

Version 1.0: the whole game in English, from the prologue and every room to the menus, the save screen, the endings and the staff roll.

| Area | Status | Details |
|---|---|---|
| English text system | Done | A proportional English font, word wrapped to the text window, with speaker tags and the hero's name in the text |
| Story | Done | All 128 scene files, every room, every choice and every ending, and the prologue |
| Menus and system text | Done | Title menu, command bar, item names and descriptions, settings, the save and load screens and the memory card messages |
| Name entry | Done | Latin letters, typed one at a time, up to eight letters for each part of the name |
| Pictures with text | Done | The title menu, the settings, name entry and save sheets, the room plates of the map, the ending cards, the staff roll and three close-ups with lettering |
| Voices | Done | Every voiced line has its English text on screen |
| Tested on | Flycast | |

## About the game

| | |
|---|---|
| Released | 28 October 1999, Japan only |
| Genre | Adventure |
| Players | 1 |
| Publisher | Data East |
| Developer | Data East |
| Character design | Yukinori Umetsu |
| Copyright | 1999 Data East Corp. and Yukinori Umetsu |
| Platform | Dreamcast |
| Product code | T-1301M |

It was never released outside Japan.

One summer evening a seventeen-year-old boy breaks into a sealed marine research institute with his classmate Nao. His sister Kiharu went in there after a letter claiming that her dead mother is alive. The building's emergency shutters have come down behind them. Inside are a handful of strangers, a silent little girl and a hidden project called Alchemy, and the night is only beginning.

## Screenshots

| | |
|---|---|
| ![The prologue. Kiharu comes to live with the hero's family](screenshots/02_prologue.png) | ![The lobby of the sealed research institute](screenshots/03_lobby.png) |
| ![The command bar: Items, Talk and Move](screenshots/04_command_bar.png) |   |

## How to patch

Short version: patch your `Revive... - Sosei (Japan) (Track 3).bin` with the `.xdelta` file and open the result
in a Dreamcast emulator such as Flycast, or a console with an optical drive emulator. Only Track 3 is patched. Put Revive... - Sosei (English).cue from the zip next to the patched file and your untouched Track 1 and Track 2, renamed Revive... - Sosei (English) (Track 1).bin and (Track 2).bin, and open that cue.

Full instructions, with the checksums to verify your files and the result, are in [INSTALL.md](INSTALL.md).

A save state made on the Japanese game keeps the old program and text in memory, so boot the game fresh after patching.

## About this translation

- The story is told by the hero, and the English keeps his voice. Every character speaks in their own voice.
- Names are given name first in the story, such as Kiharu Ogawa and Nao Mizutani. The player names the hero on the name entry screen.
- Honorifics are kept, so the characters say Onii-chan, Nao-chan, Reiko-san and so on.
- Chihiro speaks of herself in the third person, as she does in the Japanese.

## What is in English

- All 128 scene files, every room, every choice and every ending.
- The prologue and the endings.
- The title menu, the command bar, the item names and descriptions.
- Settings, the save and load screens and the memory card messages.
- The name entry screen, in Latin letters.
- The room plates of the map, the ending cards and the staff roll.
- Three close-ups with lettering: a door plate, a book cover and a staff file.

## What was changed in the game

English takes more room than Japanese, so besides the words the patch changes how the game draws its
text. Nothing about the story, the events or the rules was changed.

- A proportional English font, and the code that draws it word wrapped in the text window, with speaker tags.
- The name entry screen takes Latin letters one at a time, up to eight for each part of the name. The default name is Akitsuki Minoru.
- The endings that the game keeps inside its program were rebuilt in English.
- Files that grew in English were moved to the unused area of the data track. Track 3 keeps its original size.
- The pictures with text listed above were redrawn in English in the style of the original.
- The title screen has a translation credit line above the copyright line.

## Not translated

- The voices. The spoken lines stay in Japanese, with the English in the text window.
- The opening movie. Its theme song is sung in Japanese, without subtitles.
- The title logo, which keeps its Japanese subtitle as part of the art.
- Japanese lettering painted into the scenery, such as signs, graves and a milk carton.

## Known issues

- The patch is made for the Redump dump of the disc. Another dump may not match it.

If you find a problem, please open an issue and say where in the game it happened.

## Version history

| Version | Date | Notes |
|---|---|---|
| v1.0 | 2026-12-29 | First release. The whole game in English. |

---

This is an unofficial, non-commercial fan work. Revive... Sosei and everything in it belong to their
owners. The patch contains no game data that can be used without an original copy of the game.

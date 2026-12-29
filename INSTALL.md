# Installing Revive... Sosei, the English translation (v1.0)

The download contains only the changes to the game's files, not the game. You need your own copy of
**Revive... - Sosei (Japan)** (T-1301M), the Redump version.

## What you need

- The Japanese game as in the Redump version. The file that gets patched must be exactly:

  | File | Size | SHA-1 |
  |---|---|---|
  | `Revive... - Sosei (Japan) (Track 3).bin` | 1,185,760,800 bytes | `b325f2595735c63b7feb3d088d2058c29b90add2` |

  Your file may have another name. What matters is the size and the checksum. With any other file
  the patch refuses to apply.
- xdelta3, or a front end for it such as Delta Patcher or xdelta UI. Rom Patcher JS in a web browser also applies `.xdelta` files. The download does not include a patching program.
- A Dreamcast emulator such as Flycast, or a console with an optical drive emulator. Only Track 3 is patched. Put Revive... - Sosei (English).cue from the zip next to the patched file and your untouched Track 1 and Track 2, renamed Revive... - Sosei (English) (Track 1).bin and (Track 2).bin, and open that cue.

## What is in the zip

| File | What it is |
|---|---|
| `ReviveSosei-EN-v1.0.xdelta` | The patch |
| `Revive... - Sosei (English).cue` | Goes next to the patched file |
| `README.txt` | The release notes, with these steps |

## How to apply

### With Delta Patcher

1. Original file = your `Revive... - Sosei (Japan) (Track 3).bin`
2. XDelta patch = `ReviveSosei-EN-v1.0.xdelta`
3. Tick "Backup original file" in the settings, then Apply patch.
4. Rename the patched file to `Revive... - Sosei (English) (Track 3).bin`.

### With the command line

```
xdelta3 -d -s "Revive... - Sosei (Japan) (Track 3).bin" "ReviveSosei-EN-v1.0.xdelta" "Revive... - Sosei (English) (Track 3).bin"
```

To check the result, the patched file must be:

| File | Size | SHA-1 |
|---|---|---|
| `Revive... - Sosei (English) (Track 3).bin` | 1,185,760,800 bytes | `3faa99f34072997841453ec205143f38068ac6db` |

## After patching

- A save state made on the Japanese game keeps the old program and text in memory, so boot the game fresh after patching.

## Problems

- "The patch does not apply" or a checksum error: your file is not the Redump version, or it was already
  patched. Start again from an untouched copy.
- The game shows Japanese text after loading a save state: the state was made with the Japanese game.
  Boot the game fresh.

If something else goes wrong, open an issue on the project page and say which file you patched and what
happened.

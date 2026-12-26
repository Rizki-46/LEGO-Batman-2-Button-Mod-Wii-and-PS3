<div align="center">

# 🎮 LEGO Batman 2 — PS3 Buttons on PC

Show PlayStation 3 button icons in the PC version. Wii buttons are an option too.

![Platform](https://img.shields.io/badge/Windows-x86-0078D6?style=flat-square)
![Loaders](https://img.shields.io/badge/Bundled%20tools-MIT-brightgreen?style=flat-square)
![Assets](https://img.shields.io/badge/Game%20assets-not%20included-red?style=flat-square)

</div>

---

*LEGO Batman 2: DC Super Heroes* still ships the console button textures inside `GAME.DAT`. This guide uses **LEGO Mods** to make the PC game load the PS3 one instead of its default. You don't edit any images. You copy one file out of the game, rename it, and drop it in a folder. Your original game archives stay untouched.

## What's Included

- `game-root/` — `dinput8.dll` (Ultimate ASI Loader), `LegoMods.asi` (LEGO Mods), `LegoMods.ini` (x86)
- `tools/TTGames-Explorer-Rebirth/` — archive browser/extractor, with its original license files
- Docs and license notices

**Not included:** any `.ft2` file, `.dds` / `.tex` files, `GAME.DAT` contents, or any other TT Games asset. You extract the button file from your own legally owned copy of the game.

## Requirements

- *LEGO Batman 2: DC Super Heroes* (PC, GOG or Steam, x86)

## Quick Setup

1. Copy everything from `game-root/` into your game folder, next to `LEGOBatman2.exe`:

   ```text
   LEGO Batman 2\
   ├── LEGOBatman2.exe
   ├── dinput8.dll
   ├── LegoMods.asi
   └── LegoMods.ini
   ```

2. Optional: turn on logging in `LegoMods.ini`:

   ```ini
   [Logging]
   Enabled=1
   ```

3. Make sure there is no duplicate `LegoMods.asi` in a `scripts` subfolder.

## Get PS3 Buttons

### 1. Extract the PS3 file

Open `GAME.DAT` with TTGames Explorer Rebirth executable file and go to `framework-data\gui\font\`. Extract:

```text
buttons_ps3_nxg.ft2
```

### 2. Rename it

Rename the extracted file so the PC game picks it up:

```text
buttons_ps3_nxg.ft2   →   buttons_pc_nxg.ft2
```

### 3. Put it in the mods folder

LEGO Mods loads loose files from a `mods` folder that mirrors the internal archive path. Create this exact structure:

```text
LEGO Batman 2\
└── mods\
    └── framework-data\
        └── gui\
            └── font\
                └── buttons_pc_nxg.ft2   ← your renamed PS3 file
```

### 4. Verify

Launch the game, then look in `LegoMods.log` for a line like this:

```text
mods open: ...\LEGO Batman 2\mods\framework-data\gui\Font\buttons_PC_NXG.ft2; bytes=...
```

If `mods open:` points at your `mods` folder, your file is loading and you should see PS3 buttons in game.

To go back to the default buttons, delete `buttons_pc_nxg.ft2` from the `mods` folder.

## Want Wii Buttons Instead?

Same steps, different source file. Extract this one instead:

```text
buttons_wii_nxg.ft2
```

Rename it to `buttons_pc_nxg.ft2` and put it in the same `mods\framework-data\gui\font\` folder. Only one file can be named `buttons_pc_nxg.ft2` at a time, so swap the file to switch between PS3 and Wii.

> [!WARNING]
> Don't use `buttons_wii_pc.fnt`. It is a different format and won't work as the override.

## Troubleshooting

- **Buttons didn't change:** the folder path and filename must match exactly, including the final name `buttons_pc_nxg.ft2`.
- **Game crashes:** remove other `.asi` mods and make sure you're using x86 binaries.
- **Mod not detected:** `dinput8.dll` and `LegoMods.asi` must sit beside `LEGOBatman2.exe`, not in `scripts`.
- **Still the old buttons:** make sure you renamed the file rather than just copying it, and that you picked `_ps3_` (or `_wii_`), not `_360_`.
- **No log file:** check that `[Logging]` and `Enabled=1` are in `LegoMods.ini`.

> [!CAUTION]
> Never upload any `.ft2` file, original or renamed, to this repository. It is a TT Games asset.

## Licenses

| Component | License |
|---|---|
| Ultimate ASI Loader | MIT |
| LEGO Mods | MIT |
| TTGames Explorer Rebirth | MIT (its own `LICENSE` and `THIRDPARTY.md` are kept in its folder) |
| Game assets | © TT Games / Warner Bros. Entertainment Inc. — not included |

See [`THIRD-PARTY-LICENSES.md`](THIRD-PARTY-LICENSES.md) for details.

<sub>Unofficial project. Not affiliated with or endorsed by TT Games, Warner Bros., or the LEGO Group.</sub>

# MSME Player

**English** · [Nederlands](README.nl.md)

**Play classic fruit machines on your computer.**

MSME is an emulator for Dutch and British AWP fruit machines. It emulates the real hardware of the
machine at the chip level: the processor, the sound chips, the reels, lamps, displays and buttons.
The original game program runs unchanged, exactly as it did in the cabinet in the café or arcade.

The Player edition loads a layout and lets you play it. It is free to use.

## Download

Get the latest version from the **[Releases page](https://github.com/MSME-Emulator/MSME-Player/releases/latest)**.

| System | Download |
| --- | --- |
| Windows 10/11 (64-bit) | `MSME.Player-win-Setup.exe` |
| Linux (x64) | `MSME.Player.AppImage` |
| macOS, Apple silicon (M1 and later) | `MSME.Player-osx-arm64-Setup.pkg` |
| macOS, Intel | `MSME.Player-osx-x64-Setup.pkg` |

Prefer not to install? Each platform also has a `Portable.zip`. A portable copy does not update itself.

### First start

MSME Player is not code-signed yet, so your system warns once:

- **Windows:** "Windows protected your PC" → click **More info** → **Run anyway**.
- **macOS:** the app is "from an unidentified developer". Right-click the app → **Open** → **Open**,
  or allow it under System Settings → Privacy & Security.
- **Linux:** make the AppImage executable (`chmod +x MSME.Player.AppImage`) and start it. It needs
  FUSE 2 (`libfuse2`).

### Updates

An installed Player checks for a new version a few seconds after it starts. When one is available it
asks whether to download it and restart; your machine's saved state is kept. You can turn the check
off under Settings → Updates.

## Playing a machine

MSME Player opens a **layout**: the picture of the machine with its reels, lamps and buttons. It reads:

- MSME's own layouts (`.lay`);
- MFME layouts (`.fml`, with their `.gam` file beside them);
- BFMulator layouts (`.gam`, or a `.zip`).

The machine's **ROM files** go in the same folder as the layout. MSME Player does not include any
ROMs or layouts. The meters and the machine's battery-backed memory are saved next to the layout,
so a machine remembers its credits and settings between sessions.

The app is available in English and Dutch.

## Supported boards

MSME emulates the motherboard, not one particular game, so every machine built on a supported board
can run. These boards currently play:

| Manufacturer | Boards |
| --- | --- |
| Barcrest | MPU2, MPU3, MPU4, MPU4 Video, MPU5 |
| Bell-Fruit | Scorpion 1, Scorpion 2, Scorpion 4, Scorpion 5, System 83, System 85 |
| JPM | MPS2, System 5, System 80, Impact, SRU |
| Heber | Pluto 1, Pluto 5, Pluto 6 |
| Maygay | M1, Epoch, MV1 |
| ACE | System One, SP.ACE, ACE 8035 |
| Astra | IO3 |
| Project Coin | Proconn |
| Others | ADP, Novomatic Z80, NSM MPU-95, Rouvoet, Rouvoet 68000, Summit Coin, Trident, Triple M, Unidesa |

Not every game on a board has been tried, and some machines need extra settings or hardware that is
still being worked on. If a machine does not run, please open an issue.

## Questions and problems

Found a bug or a machine that does not run correctly? Open an
[issue](https://github.com/MSME-Emulator/MSME-Player/issues) and mention the machine, the layout
and what you expected to happen.

## Legal

- **No ROMs are included.** The game programs (ROMs) of these machines are copyrighted by their
  manufacturers or current rights holders. Only use ROM files you are legally entitled to use, for
  example dumps of machines you own. Do not ask for ROMs here; issues asking for them are closed.
- **Not affiliated.** MSME is an independent hobby project. It is not affiliated with, endorsed by or
  connected to any manufacturer. All names of manufacturers, machines and trademarks belong to their
  respective owners and are used only to identify the hardware being emulated.
- **For entertainment and preservation only.** MSME does not involve real money. It is meant to
  preserve and enjoy historic machines, not for gambling.
- **No warranty.** MSME Player is provided "as is", without warranty of any kind. Use it at your own
  risk.

MSME Player is free to download and use; its source code is not public.

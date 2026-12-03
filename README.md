<p align="center"><img src="docs/images/icon.png" width="128" alt="MSME logo"></p>

<h1 align="center">MSME Player</h1>

<p align="center"><b>Play classic Dutch fruit machines on your computer.</b></p>

<p align="center">
  <a href="https://github.com/MSME-Emulator/MSME-Player/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/MSME-Emulator/MSME-Player?label=release&color=f5b942"></a>
  <a href="https://github.com/MSME-Emulator/MSME-Player/releases/latest"><img alt="Downloads" src="https://img.shields.io/github/downloads/MSME-Emulator/MSME-Player/total?color=5fb3d9"></a>
  <img alt="Windows, Linux and macOS" src="https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS-8a93a8">
</p>

<p align="center"><b>English</b> · <a href="README.nl.md">Nederlands</a></p>

![Six Dutch fruit machines running in MSME](docs/images/machines.jpg)
<p align="center"><sub>Layouts shown: Dami and Patje.</sub></p>

MSME is an emulator for fruit machines, made in the first place for **Dutch** machines. It emulates the real hardware of the
machine at the chip level: the processor, the sound chips, the reels, lamps, displays and buttons.
The original game program runs unchanged, exactly as it did in the cabinet in the café or arcade.

The Player edition loads a layout and lets you play it. It is free to use.

Some **British, German and Czech** machines run as well. Like the British ones, the German and Czech
machines have never been properly tested, so expect the odd problem there.

> [!TIP]
> For an explanation of the emulator, how to use it and the machines it plays, see
> **[fruitemu.nl](https://fruitemu.nl)**.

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

<img src="docs/images/space2000.gif" width="300" align="right" alt="Space 2000 running in MSME">

MSME Player opens a **layout**: the picture of the machine with its reels, lamps and buttons. It reads:

- MSME's own layouts (`.lay`);
- MFME layouts (`.fml`, with their `.gam` file beside them);
- BFMulator layouts (`.gam`, or a `.zip`).

The machine's **ROM files** go in the same folder as the layout. MSME Player does not include any
ROMs or layouts. The meters and the machine's battery-backed memory are saved next to the layout,
so a machine remembers its credits and settings between sessions.

The app is available in English and Dutch.
<br clear="right">

## Supported boards

MSME emulates the motherboard, not one particular game, so every machine built on a supported board
can run. These boards currently play:

<table>
  <tr><td>ACE 8035</td><td>MPU4 Video</td><td>Rouvoet 68000</td><td>System 80</td></tr>
  <tr><td>ADP</td><td>MPU5</td><td>Scorpion 1</td><td>System 83</td></tr>
  <tr><td>Epoch</td><td>MV1</td><td>Scorpion 2</td><td>System 85</td></tr>
  <tr><td>Impact</td><td>Novomatic Z80</td><td>Scorpion 4</td><td>System One</td></tr>
  <tr><td>IO3</td><td>NSM MPU-95</td><td>Scorpion 5</td><td>Trident</td></tr>
  <tr><td>M1</td><td>Pluto 1</td><td>SP.ACE</td><td>Triple M</td></tr>
  <tr><td>MPS2</td><td>Pluto 5</td><td>SRU</td><td>Unidesa</td></tr>
  <tr><td>MPU2</td><td>Pluto 6</td><td>Stella 68000</td><td></td></tr>
  <tr><td>MPU3</td><td>Proconn</td><td>Summit Coin</td><td></td></tr>
  <tr><td>MPU4</td><td>Rouvoet</td><td>System 5</td><td></td></tr>
</table>

Not every game on a board has been tried, and some machines need extra settings or hardware that is
still being worked on. If a machine does not run, please open an issue.

## Questions and problems

Questions about using MSME are often answered on [fruitemu.nl](https://fruitemu.nl). Found a bug or a machine that does not run correctly? Open an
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

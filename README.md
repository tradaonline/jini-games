# Jini Store

Free games and apps for retro handhelds. Pick one, press A, and it gets its own icon on your Ports shelf.

[Tiếng Việt](README.vi.md)

Jini Store is free, with no ads, accounts or purchases. It comes with 19 games and UR Muse, a music player.

| | |
| --- | --- |
| **Handhelds** | TrimUI Smart Pro S, Anbernic RG SP |
| **System** | Retronos, a fork of [ZyperOS](https://zyperos.com/) (for the stock TrimUI system, see [Jini Games](#stock-trimui-system-jini-games) below) |
| **Needs** | Wi-Fi to download. Installed games play offline. |

## Install

1. Download [Jini-Store-Retronos.zip](https://github.com/tradaonline/jini-games/releases/download/jini-games-v2.0.1/Jini-Store-Retronos.zip).
2. Unzip it to the root of your SD card. If your computer asks, merge it with the `Roms` folder already there.
3. Put the card back, turn on Wi-Fi and open **Ports → Jini Store**.

Downloads use HTTPS, so the handheld's date and time must be right.

If you had the older Jini Games on Retronos, your games and saves move to the Ports shelf the first time you open Jini Store.

## Use

| Button | In the store |
| --- | --- |
| **D-pad** | Browse |
| **A** | Get, open or update the selected app |
| **X** | Details |
| **Y** | Updates |
| **L1 / R1** | All, Games, Apps, Installed |
| **B** | Back or exit |

Removing a game keeps its saves, and they come back if you install it again. Jini Store also updates itself.

## What's inside

**App**

- **UR Muse**: YouTube Music with offline songs

**Games**

- **Arcade**: Tetrix, Skyhop, Bobble Pop, Tank Combat, Froggit
- **Puzzle**: 2048, Match Three, Sokoban, Sudoku, Lines 98
- **Board and cards**: Chess, Checkers, Reversi, Tic-Tac-Toe, Klondike
- **Sports**: Pool, Mini Golf
- **Strategy and adventure**: Reef Raiders, Papertrails

## Status

This is a test release. The store runs on both handhelds, but not every game has been tested on real hardware yet. Found a problem? [Open an issue](https://github.com/tradaonline/jini-games/issues) with the game's name and your handheld.

## ZyperOS

[ZyperOS](https://zyperos.com/) is the firmware Retronos is forked from, and it also runs on the TrimUI Smart Pro S. Jini Store does not start on ZyperOS yet: the current packages only recognize handhelds running Retronos. The two systems have a lot in common, so support may come later.

## Stock TrimUI system: Jini Games

For the **TrimUI Smart Pro S (TG5050)** on its stock system there is the older Jini Games. It comes with 2048 and downloads the other games over Wi-Fi. No firmware changes are needed.

1. Download [Jini-Games-TG5050.zip](https://github.com/tradaonline/jini-games/releases/download/jini-v1.0.0/Jini-Games-TG5050.zip).
2. Copy `Apps/jini-games/` from the zip into `Apps/` on the microSD card.
3. Restart and open **Apps → Jini Games**. Press `+` to get more games.

When you update, keep `Apps/jini-games/saves/` and `Apps/jini-games/library/`: they hold your saves and downloaded games.

To install a single game without Jini Games, download the file ending in `-TG5050-standalone.zip` from its [release](https://github.com/tradaonline/jini-games/releases) and copy its folder into `Apps/`. Keep your old saves when you upgrade. This version is also a test release.

## Thanks

To Tarik Caramanico and everyone behind [ZyperOS](https://zyperos.com/), which Retronos is built on. Jini Store is an independent project, not an official part of ZyperOS.

## License

Jini Store and UR Muse are GPL-3.0, with source code attached to each release. The games carry their own licenses inside their packages.

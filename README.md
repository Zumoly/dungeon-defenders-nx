# Dungeon Defenders NX

An unofficial Nintendo Switch homebrew port of the Xbox 360 Xbox Live Arcade edition of Dungeon Defenders (title ID 58410B6D).

Download the Switch ZIP from the [releases page](https://github.com/Zumoly/dungeon-defenders-nx/releases). The port source archive is attached to the same release.

## Install

1. Extract the release ZIP to the root of your SD card.
2. Extract your own Xbox 360 copy into `switch/dundef/game/`. Keep `default.xex` and `UDKGame/` directly inside `game/`.
3. Extract your matching Xbox 360 title update (0.0.2.4) into `switch/dundef/update/`, preserving its directory structure. Keep its `default.xexp` in `update/` and beside the original `default.xex` in `game/`.
4. Open hbmenu in title takeover mode and launch Dungeon Defenders NX.

The release does not bundle the Xbox 360 game package, title update, DLC, or saves.

## v0.1.0

- Fixes the black screen at startup.
- Expands the embedded shader library to 17,993 entries, including shader coverage for enemy models.
- Disables automatic graphics captures.
- Uses the build without the experimental cheats menu and combat hooks.

See THIRD_PARTY_NOTICES.md for upstream credits and licenses.

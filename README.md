# Dungeon Defenders NX

An unofficial Nintendo Switch homebrew port of the Xbox 360 Xbox Live Arcade edition of Dungeon Defenders (title ID 58410B6D).

Download the Switch ZIP from the [releases page](https://github.com/Zumoly/dungeon-defenders-nx/releases). The port source archive is attached to the same release.

## Install

1. Extract the release ZIP to the root of your SD card.
2. Extract your own Xbox 360 copy into `switch/dundef/game/`. Keep `default.xex` and `UDKGame/` directly inside `game/`.
3. Extract your matching Xbox 360 title update (0.0.2.4) into `switch/dundef/update/`, preserving its directory structure. Keep its `default.xexp` in `update/` and beside the original `default.xex` in `game/`.
4. Open hbmenu in title takeover mode and launch Dungeon Defenders NX.

The release does not bundle the Xbox 360 game package, title update, DLC, or saves.

## DLC

The clean Switch build supports Xbox 360 Marketplace DLC for title ID `58410B6D`. Copy your own intact DLC package files into `switch/dundef/dlc/`, next to `dundef.nro`, and relaunch the game. The loader searches subfolders and reads package contents in place. Keep the DLC as Xbox 360 packages.
 
## v0.1.0
- Fixed the startup black screen in the deko3d renderer.
- Expanded the shader library to 17,993 entries, including the shaders identified during enemy rendering tests.
- Disabled automatic frame captures in the release configuration.

## Credits

- **Zumoly** for the Dungeon Defenders Switch adaptation, hardware testing, and release. [GitHub profile](https://github.com/Zumoly)
- **Trendy Entertainment** for the original Dungeon Defenders. **Epic Games** for Unreal Engine 3. [Dungeon Defenders development feature](https://www.unrealengine.com/blog/dungeon-defenders)
- **ChanseyIsTheBest** for the Renut Ultimate porting base, Switch renderer adaptations, and shader tooling. [Renut Ultimate base](https://github.com/ChanseyIsTheBest/renut_nx_ultimate_base) · [renut-nx](https://github.com/ChanseyIsTheBest/renut-nx)
- **masterspike52 and the reNut contributors** for the Direct3D-level renderer. [reNut](https://github.com/masterspike52/reNut)
- **Tom Clay and the ReXGlue contributors**, building on work by **Ben Vanik and the Xenia contributors**, for static recompilation and Xbox 360 runtime support. [ReXGlue SDK](https://github.com/rexglue/rexglue-sdk) · [Xenia](https://xenia.jp/)
- **hedge-dev and the XenosRecomp contributors** for Xbox 360 shader translation. [XenosRecomp](https://github.com/hedge-dev/XenosRecomp)
- **StevensND and the nfsmw-nx contributors** for the Switch SDK layer, tooling, and profiling work. [nfsmw-nx](https://github.com/StevensND/nfsmw-nx)
- **fincs, devkitPro, and switchbrew** for deko3d, uam, devkitA64, and libnx. [devkitPro](https://devkitpro.org/) · [libnx](https://github.com/switchbrew/libnx) · [deko3d](https://github.com/devkitPro/deko3d)

Both release archives include `THIRD_PARTY_NOTICES.md` with the full acknowledgements and license information. [Release downloads](https://github.com/Zumoly/dungeon-defenders-nx/releases/tag/v0.1.0)

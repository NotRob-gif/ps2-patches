# PS2 patches

60 FPS, widescreen, and control fixes for PS2 games running in [PCSX2](https://pcsx2.net/), plus a mod that brings the Wii version's motion executions to Manhunt 2 on PS2.

Most of these didn't exist for the US versions of these games, so I dug through each game's code to find what to change. I've played every game on this list with its patches on.

## Games

Your copy has to match the serial and CRC. In PCSX2, right-click the game, pick **Properties**, and look at the **Summary** page.

| Game | Serial and CRC | Patches |
|---|---|---|
| Call of Duty: World at War: Final Fronts | [SLUS-21746 BFF3DBCB](patches/SLUS-21746_BFF3DBCB.pnach) | 60 FPS, widescreen |
| Enter the Matrix (v2.00) | [SLUS-20454 2A968F81](patches/SLUS-20454_2A968F81.pnach) | 60 FPS |
| Grand Theft Auto: San Andreas (v3.00) | [SLUS-20946 2C6BE434](patches/SLUS-20946_2C6BE434.pnach) | Remove heat haze |
| Manhunt 2 | [SLUS-21613 3B0ADBEF](patches/SLUS-21613_3B0ADBEF.pnach) | Wii motion executions, PC-style score screen, and 6 more. [Details](manhunt-2/README.md) |
| The Sopranos: Road to Respect | [SLUS-21388 7C006C52](patches/SLUS-21388_7C006C52.pnach) | 60 FPS |
| Tony Hawk's Underground | [SLUS-20731 538ABF5D](patches/SLUS-20731_538ABF5D.pnach) | 60 FPS, widescreen |
| Tony Hawk's Underground 2 | [SLUS-20965 4F0010A7](patches/SLUS-20965_4F0010A7.pnach) | 60 FPS, widescreen |
| True Crime: Streets of LA | [SLUS-20550 2E3BD869](patches/SLUS-20550_2E3BD869.pnach) | 60 FPS, widescreen, no invert on foot, no invert aiming |
| The Warriors | [SLUS-21215 B99A75DE](patches/SLUS-21215_B99A75DE.pnach) | 60 FPS |

## Install

1. Open the file for your game and click **Download raw file**.
2. Put it in PCSX2's `patches` folder. Don't rename it.
3. In PCSX2, right-click the game, pick **Properties**, then **Patches**, and tick what you want.
4. Restart the game.

If a game can't hold 60, raise **EE Cycle Rate** in the game's properties. Each 60 FPS patch says how much it needs.

PCSX2 already comes with widescreen patches for The Sopranos, Enter the Matrix, and The Warriors, and a 60 FPS patch for Manhunt 2. Those still show up in the list, so I didn't repeat them here.

## Wii controls on PS2

The Wii version of Manhunt 2 makes you swing and shake the Remote during executions. The PS2 version never had that. I took the Wii's move timings, turned each motion into a right stick move, and wrote code that slows the game down and shows an arrow when a move is due. It covers 99 executions and 269 moves.

[How I converted it](manhunt-2/README.md#how-the-wii-controls-became-ps2-controls)

## Credits

- **PeterDelta:** the 60 FPS patches for True Crime and The Warriors are based on [his European ones](https://github.com/PeterDelta/PCSX2). His Enter the Matrix patch is also where I started, though mine works a different way.
- **Gabominated:** found the [60 FPS fix for Final Fronts](https://github.com/Gabominated/PCSX2). I added the 50 Hz line. He also has his own 60 FPS patch for The Sopranos. I made mine separately, and one line came out the same.
- Manhunt 2 credits are on [its page](manhunt-2/README.md#credits).

**Author:** Jacob Borton | **Tools:** Ghidra, PCSX2, Dolphin | **AI tools:** Claude

There are no game files here, only patches. You need your own copy of each game.

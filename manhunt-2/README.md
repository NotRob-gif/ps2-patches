# Manhunt 2

I adapted Wii motion controls and rebuilt the PC-style episode scoring system for the US PS2 release. The [PCSX2 patch](../patches/SLUS-21613_3B0ADBEF.pnach) contains the MIPS code. The [disc builder](Build-AO-ISO.ps1) installs the converted animations and menu data from a local build. I also maintain [six Dolphin patches](#wii-patches) for the Wii release.

| Component | How it works |
| --- | --- |
| Motion input | 99 animation sequences map to 269 right-stick actions. Two hooks handle timing and HUD drawing. |
| Episode scoring | A frame hook tracks the run. A menu hook shows the results once before the save prompt. |
| Disc layout | The builder verifies input hashes, relocates files that grew and updates their entries in the disc's file table. |

## PS2 patches

For the US version, SLUS-21613, CRC 3B0ADBEF. Get [the patch file](../patches/SLUS-21613_3B0ADBEF.pnach) and follow the [install steps](../README.md#install).

| Patch | What it does | Works on a normal disc |
|---|---|---|
| Head Explosions (All Weapons) | Every weapon can pop heads, not just guns | Yes |
| No Movement Camera Shake | No camera sway while standing, sneaking, running, sprinting, or crawling | Yes |
| No Execution Camera Shake | No camera shake during executions | Yes |
| No Film Grain | Turns off the grain overlay | Yes |
| No VHS Glitch | Stops the random VHS distortion | Yes |
| No Noise Effect | Turns off the static overlay each level uses | Yes |
| Wii Motion Executions (Right Stick) | The Wii's motion moves, done with the right stick | Needs the AO Mod disc. The moves are timed to the Wii's animations. |
| PC-Style Episode Score Screen | Brings back the PC version's score and star rating after each episode | Needs the AO Mod disc |

## How the Wii controls became PS2 controls

On the Wii, an execution is a short series of moves with the Remote and Nunchuk. On the PS2 you hold Square and the kill just plays. This patch puts the moves back.

**1. Get the timing.** The Wii disc has a file, `WiiExecutionData.txt`, that lists which motion each execution wants and on which frames. I matched it to the PS2's own list of executions. That gave me 99 executions with 269 moves.

**2. Turn each motion into a stick move.**

| Wii motion | PS2 right stick | Moves |
|---|---|---|
| Up | Push up | 66 |
| Down | Push down | 94 |
| Left | Push left | 45 |
| Right | Push right | 24 |
| Two directions at once | Push diagonally | 6 |
| Shake | Wiggle left and right | 19 |
| Saw | Wiggle up and down | 4 |
| Moves with no direction | Click the stick (R3) | 11 |

**3. Know when a move is due.** Every frame, the patch checks which execution the player is in and how far the animation has played. Then it looks up whether a move is due.

**4. Give the player time to react.** Most of the Wii's moves have to land within 5 animation frames, about a sixth of a second. That works when you're swinging a Remote, but it's too fast for reading an arrow and pushing a stick. So the game drops to about 16% speed until you make the move, which gives you around a second.

**5. Show the move.** The patch also hooks the code that draws the HUD. It draws white arrows that turn blue when you get the move right.

You can't fail. If you miss a move, the kill still finishes.

It started on the left stick with the PS2's d-pad icons as prompts. After playing it, I moved it to the right stick and drew plain arrows instead.

The whole thing is about 730 MIPS instructions sitting in unused memory, connected to the game at two points. The slow motion speed, arrow size, and arrow colors are labeled in the patch file, so you can change them.

## Score screen

I built a results page for the PS2 release using two hooks. `ScoreFrame` tracks time and execution counts. `PageRedirect` shows the [custom menu page](score-screen-page.txt) once at episode completion, then hands control back to the save screen. I tested that sequence in PCSX2 and adjusted the layout in AO Mod v3.4.

| Execution type | Hasty | Violent | Gruesome | Jump | Environmental |
| --- | ---: | ---: | ---: | ---: | ---: |
| Style points | 4 | 5 | 6 | 5 | 6 |

The total earns up to three style stars against an episode-specific target. Beating the par time earns one more, and Insane difficulty earns another. The display ranges from one to five stars. Pausing stops the timer. Restarting from a checkpoint rolls back the later kills but keeps the elapsed time.

The targets and par times are my own estimates. I kept them in an editable table in the [patch](../patches/SLUS-21613_3B0ADBEF.pnach). The score screen needs the extra menu page and text in the v3.4 disc build.

## AO Mod

The AO Mod is a modded PS2 disc with content from the Wii version:

- Execution animations, cameras, timing, props, and wound marks
- The manhole kill in the Old House
- Bloody Danny in the asylum outfit
- Blood hit effects
- The mace, razor, and milk bottle
- The new score screen page and text

[`Build-AO-ISO.ps1`](Build-AO-ISO.ps1) puts it all on the disc. It checks every file by its SHA-256 hash before it writes anything, moves files that got bigger to the end of the ISO, and updates the disc's file table.

**The script won't run by itself.** It needs the converted game files, and I can't share those because they belong to Rockstar.

Known problems:

- The mace, razor, and milk bottle haven't shown up in game yet.
- Environmental kills in the Nightclub level are broken.

## Wii patches

[`RHTE54.ini`](RHTE54.ini) has six patches for the US Wii version in Dolphin: no execution filter, no execution camera shake, no movement camera shake, no film grain, no VHS glitch, and head explosions with every weapon.

1. Put the file in `%APPDATA%\Dolphin Emulator\GameSettings`. If you already have a `RHTE54.ini` there, copy the patches into it instead.
2. In Dolphin, right-click the game, pick **Properties**, then **Patches**, and tick what you want.

## Credits

Jacob Borton developed and play-tested the mod with assistance from Claude. OpenAI Codex helped document the implementation.

- **[ConnorrrGaming](https://github.com/ConnorrrGaming/Manhunt_2_AO_Edition_For_Wii):** made the AO Edition for Wii. Head Explosions is the same change, redone for the PS2 and the US Wii version.
- **sm98:** made the Wii cheat code that No Execution Filter is based on.

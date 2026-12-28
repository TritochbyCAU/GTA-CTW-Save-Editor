# GTA Chinatown Wars Save Editor

Two offline, browser-based save editors for **Grand Theft Auto: Chinatown Wars** on **Android** and **Nintendo DS**, by [Tritoch](#credits).

Find the last security camera on an interactive map, check which side missions still need gold medals, or edit the vehicles in your garages. Each editor is a standalone HTML file. Your save stays in your browser.

| Platform | Editor | Save files |
| --- | --- | --- |
| Android | [Android v2.0](./android.html) | Game saves such as `savegame0` |
| Nintendo DS | [NDS v7.0](./nds.html) | `.sav`, `.dsv`, `.duc` |

**On GitHub**, open the file for your platform, click **Download raw file**, then open the downloaded HTML in a browser. **On GitHub Pages**, the same links launch the editors directly.

> **Back up your original save before editing.** Keep the backup outside the game folder until you have loaded the edited save and verified your progress.

## Quick start

1. Close the game or emulator so it cannot overwrite your changes.
2. Open the editor for your platform. Drag a copy of your save into the page or use the file picker. Choose the save itself, not an APK, ROM, ZIP archive or emulator save state.
3. On Nintendo DS, check which save slot is active. Change one or two values for your first test. If a panel has an **Apply** button, use it before switching panels or slots.
4. Select **Export save** on Android or **Save & download** on Nintendo DS.
5. Restore the original filename and extension before putting the edited copy back. Load it in the game and check the result.

## Explore Liberty City

Both editors include **315 mapped locations**. Search by name or number, filter for missing entries, and select a marker to inspect the corresponding save record.

| Map layer | Locations |
| --- | ---: |
| Security cameras | 100 |
| Unique stunt jumps | 30 |
| Drug dealers | 81 |
| Rampages | 30 |
| Vehicle triggers with fixed locations | 28 |
| On-foot triggers | 46 |

**Looking for your last gold medal?** Open **Liberty City map**, select **Side medals**, and turn on **Hide gold**. When several events share an entrance, its marker shows the lowest medal earned there. Select it to see each event separately.

The editors cover **85 side medals** and **62 story replay medals**, with **34 route images** for time trials, checkpoint races and street races. Taxi, Vigilante and Paramedic missions start in eligible vehicles and have no fixed map marker.

## What you can edit

- **Player** — cash, health, armor, weapons, ammo and game time.
- **Garages** — vehicle models, colors, bulletproof flags and exit orientation. Shortcuts include Polmav (3), Defender (45) and Sparrow (95).
- **Progress** — collectibles, safehouse ownership, mission flags, replay times, medals and side activities.
- **Dealing** — bag and stash quantities, dealer discovery and trophies.
- **Advanced tools** — raw data, byte comparisons, undo and change review.

### Android v2.0

Compare your current save with a second save of the same size. Import selected groups or export a CSV of byte differences. Story flags are locked by default.

### Nintendo DS v7.0

Inspect both slots, compare timestamps, transfer selected categories and export garage presets. The editor recalculates both checksums and preserves the original save container. It also includes Social Club flags and options for the Xin mission email on supported builds.

## Compatibility and testing

| Version | Coverage |
| --- | --- |
| Android 4.4.221 | Based on the ARM64 save layout. A standard save is 3,505 bytes. The English build was checked with synthetic data. Other Android builds are unverified. |
| Nintendo DS Europe (YGXP) | Build 534. A real 512 KB save exported byte-for-byte unchanged with no edits. A camera flag edit and undo were also checked. |
| Nintendo DS USA (YGXE) | Shares the build 534 layout. No separate US save was tested for this release. |
| Nintendo DS Japan (YGXJ) | Build 570. Support is based on static analysis and simulated headers. A real Japanese save still needs testing. Xin email injection is disabled. |

These checks cover editor behavior. In-game testing is still needed. This release covers Android and Nintendo DS only.

## Before making advanced edits

- **Discovery, times and medals are separate.** Marking an entrance as discovered does not set a record or award a medal. Editing progress flags can skip events the game needs to run.
- **A vehicle ID does not unlock a garage.** Use an assigned garage. Special vehicles may fail to spawn or leave the garage.
- **Check the raw time values.** Some NDS time conversions use assumptions from the mobile version. Route images and district names are references, and exact positions can vary.
- **Moving between NDS builds?** Create a save in the destination game first. Open it as the target, then use **Compare & transfer** to import supported categories from the source. Keep a backup of both files.

## Report a problem

Please include the platform, game version or region, save format and size, browser, emulator if applicable, and the steps to reproduce the problem. Mention whether the issue occurs while opening, editing, exporting or loading the save in game.

For a map issue, include the layer and marker number. For a garage issue, include the garage row and vehicle ID. Please leave game ROMs and APKs out of reports.

## Credits

Created by **Tritoch**. This is an unofficial fan project, unaffiliated with Rockstar Games or Nintendo. All trademarks belong to their respective owners.

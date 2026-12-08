# Getting started with Genshin Lab

[← Back to the overview](../README.en.md) · [Italiano](GUIDA.it.md)

## 1. Choose the right file

Open the [latest release](https://github.com/PsyMus607/genshin-lab-releases/releases/latest).

- **Linux:** the `.AppImage` file, for x86_64 processors.
- **Windows:** the `x64-Setup.exe` file, for 64-bit Windows 10/11.

You only need one. `update.json` and `update.json.sig` are read by the app. GitHub’s automatically generated “Source code” archives are not installers.

### Linux

Place the AppImage in a writable folder you intend to keep. Allow it to run as a program through its file properties, then open it. Alternatively, in that folder:

```bash
chmod +x Genshin-Lab-2.9.15-x86_64.AppImage
./Genshin-Lab-2.9.15-x86_64.AppImage
```

If FUSE is unavailable, run the same file without downloading another tool:

```bash
./Genshin-Lab-2.9.15-x86_64.AppImage --appimage-extract-and-run
```

The app creates **GenshinLab-dati** next to the AppImage. Keep this folder: it contains your personal data. Move it along with the app if you change folders.

### Windows

Run the installer and follow its instructions. Installation is per user and does not require administrator privileges. Data is kept in `%APPDATA%\GenshinLab`; uninstalling preserves it.

The installer has no Authenticode signature. Testing on native Windows remains pending; validation so far covers cross-building and package structure.

## 2. Set up the sections you want

The home screen has four destinations. The top navigation also opens characters, beta updates, team testing, acquisition and **Inventory** directly:

![Home](images/en/home.jpg)

**Archive and beta:** open the Character archive and choose **Refresh archive** to download pages and artwork. The progress bar shows the current stage and count: character pages become available before all artwork finishes. The initial download may take a few minutes. Content is saved across app restarts and is not downloaded on every launch. Refresh reuses valid cached images and lets you retry errors. Beta revisions have their own section. Original comparison text may remain in English.

**Team testing:** open **Team testing → Install and open team testing**. Download, verification, activation and opening the lab run automatically. No Settings detour or manual reload is needed. The original calculation components come from their source, not this repository. Updating the Yatta catalog is a separate action.

Change language from the header and theme from **Settings → Appearance**. Settings separates app updates from data; **Manage components and catalog** holds advanced controls and sources. Downloaded data remains available offline.

## 3. Explore a character

The archive’s search field is immediately visible: search for a name, select release or beta data, and open the page. The sidebar scrolls to the chosen section without hiding the others.

![Character archive](images/en/archive.jpg)

- The character slider changes the displayed stats at the selected level.
- Each talent slider changes its displayed attributes.
- The materials calculator totals cached ascension and talent costs over your chosen interval. Its note identifies excluded costs, such as character-level EXP and Mora when the source curve is unavailable.
- Artwork, background and elemental colors follow the selected character.

## 4. Bring your artifacts into the app

To browse previously imported artifacts, open **Inventory** from the top navigation. Search by set, artifact or owner and filter by slot and status. You can import an existing GOOD file without starting the scanner.

To acquire new readings, open Genshin’s **Inventory → Artifacts** and select the item where you want to start. Then open **Acquire artifacts** in Genshin Lab.

![Artifact acquisition](images/en/scanner.jpg)

1. Choose **Maximum level** (5★ +20 and 4★ +16), **Unleveled** (+0), or **All levels**. For maximum-level scanning, also enable the game’s “Max Level” filter.
2. Choose a mode. **Read only** is the default: you select each item. **Automatic** selects and scrolls for you.
3. Select the Genshin window, check the preview and set the countdown.
4. Start scanning and switch to the game. In automatic mode, leave the mouse and keyboard alone.
5. Use **Stop** or **Ctrl+Shift+X** to stop. Previously saved readings remain available.
6. Review the results before confirming import. Import replaces the app inventory and retains a copy of the previous one.

Scanning starts at your current selection, so it excludes earlier items and anything hidden by filters. Moving the pointer pauses automatic scanning. Keep ordering and filters unchanged before resuming; uncertain readings should be reviewed rather than treated as reliable.

Automatic mode is not approved by HoYoverse and cannot guarantee freedom from account penalties. Linux capture currently requires X11/XWayland, rather than native Wayland windows. UID/Enka cannot provide your full artifact inventory. You can also import an existing GOOD file instead of using the scanner.

## 5. Test and compare builds

Open a laboratory or saved configuration from **Team testing**. Select a character to change equipment and stats. Lineups are customizable, but DPS requires a compatible calculation model.

![Team testing](images/en/teams.jpg)

With **Build / edit team**, choose one of the four slots and search for the character to add. **Save** keeps the lineup; **Use this team** opens it in the laboratory. Saved teams are in their own expandable panel. The message below the gallery explains when a compatible calculation model is required.

The inventory can search for equipment combinations for the selected character. Changes are applied only after you confirm. Searches over large inventories are heuristic and do not guarantee the global optimum; consider Energy Recharge requirements and the model’s rotation assumptions too.

## 6. Update without losing your work

Open **Settings → Check for app updates** and follow the update flow. Let the app finish replacing the program. For data, use **Data and components → Check for data updates**. Expand **Manage components and catalog** to install calculation formulas or update Yatta. The archive has its own refresh control: these are separate, manual operations.

Keep your data folder. When sharing the app, send a release link rather than your personal inventory or configuration folders.

<!-- CURRENT-GUIDANCE:START -->
## Current usage tips

### The new build review page

In **Team testing**, click **Review build**. It opens a dedicated local page rather than the optimizer dialog. Select one of the four portraits to see that character, weapon, standing stats and five actual artifacts. **What to improve** bars show theoretical team DPS gained from one roll, not a build score. The artifact suggested for comparison first has the lowest measured substat contribution; this does not prove it is useless, because unmodeled healing and energy recovery are excluded.

The **Akasha comparison** tab keeps the same character and loads compatible reference data on request. **Back to team** closes the review without applying anything. With manual stats, stored artifacts are not presented as the source of those stats; unavailable comparisons are explicitly excluded. The page adapts to the window and has a single scrolling surface.

### Compare your build with Akasha

Open **Review build → Akasha comparison**, select a character, category and conditions, then click **Load reference**. Only categories with the same character, weapon and refinement are offered. Expand the conditions to read Akasha’s reference team, constellations and rotation, which may differ from yours. This comparison does not assign a personal rank or change DPS or rotation. The top 1% average is a statistical reference, not a mandatory target. Average ER does not establish the energy required for every rotation. Requests happen only when opening the comparison and loading a reference; local copies last 24 hours. If the source is unavailable, the previous copy is labeled with its original date. No UID, inventory or personal stats are uploaded to Akasha.

In build analysis, **Your five artifacts** measures team damage with each piece’s substats virtually removed, keeping its main stat and set. A low contribution invites inspection; it does not prove a piece is useless, because this measure does not assess energy or healing.

### Review build priorities

**Review current build** analyzes the open configuration. After search, **Proposal analysis · not applied** refers to the proposed artifacts, not the current build. Recommendations check scaling, main stats and sets from the active model and measure expected team damage gains for a theoretical stat increment. They do not invent ATK requirements for an EM- or HP-scaling role. These are not universal thresholds and do not prove that the inventory contains such an upgrade. Roll comparisons are unavailable with manually entered total stats.

**Energy Recharge: requirement unverified** reflects an actual calculation limit: burst cost and panel ER alone cannot establish burst availability every rotation. Verify it in game; particles and energy recovery are not fully simulated.

### Find an artifact in game

Use **Find in game** beside a proposed item or inventory card. The card includes artwork, name, set, slot, rarity, level, main stat and substats, plus owner and lock state when present in the file. **Copy item details** copies them to the clipboard. Filter the game by set and slot first, then match the values. Identical-stat copies are flagged: imported files provide no unique item identifier visible in game. The app does not click or equip items.

### Choose the right scan

| Goal | Setting |
| --- | --- |
| Only calculation-ready items | **Maximum level**, with the game’s Max Level filter enabled: 5★ +20 and 4★ +16 |
| New, unenhanced pieces | **Unleveled**: +0 |
| Capture every level | **All levels**, starting at the selected item |

Earlier items and pieces hidden by filters are excluded. Non-maxed pieces remain visible in the inventory, but current calculations use only 5★ +20 and 4★ +16 items with supported sets.

**Read only** is the default. For automatic scanning, check the preview, set the countdown and switch to the game before it ends. Leave mouse, keyboard and RustDesk alone while automatic scanning runs. When pausing, retain ordering and filters to resume a verified checkpoint. If the position cannot be verified, readings remain usable but automatic resume is not offered.

**Started a trial by mistake?** Use **Discard current readings**. It preserves imported inventory and previously saved scans. **Save diagnostic** exports the card and OCR text to investigate interruptions; a pause does not mean a complete scan. Review what you are sharing before sending a diagnostic.

### Optimize one team without losing the others

Open the intended team and choose **Optimize with my artifacts**. Search considers sets, scaling and useful 2+2 alternatives. Each physical artifact appears once inside a team; it may be reused across alternative teams, each with its own build.

**Recalculate from scratch** searches without favoring the previous assignment. Review **Exclude locked pieces**, **Exclude artifacts equipped outside the team or with unverified ownership** and Energy Recharge constraints: restrictive filters may leave few candidates. Removing a protection permits a theoretical comparison; check in-game equipment before applying. A proposal only changes the local build after confirmation; it does not equip items in the game.

### Keep the program and data current

- **Program:** Settings → Check for app updates → Download and restart.
- **Archive and portraits:** Character archive → Refresh archive. Existing downloads are reused.
- **Formulas and catalog:** Settings → Manage components and catalog. These are separate from program updates.

After verified startup, recognized old copies and duplicate shortcuts are removed. Unknown files and newer versions are retained. Keep **GenshinLab-dati** and saved data when replacing the AppImage.

**Windows:** use Borderless window and verify the preview. **Linux:** use X11/XWayland for this capture mode. The game can stay in Italian: recognition supports both English and Italian.
<!-- CURRENT-GUIDANCE:END -->

## Reporting a problem

Include app version, operating system, language, section and reproduction steps. For scanner issues, also specify Windows or X11/XWayland and whether capture, scrolling or recognition failed. Do not include passwords or personal inventories unless you intend to share them.
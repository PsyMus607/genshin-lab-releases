# Genshin Lab — User guide

[English](GUIDE.en.md) · [Italiano](GUIDA.it.md)

<!-- CURRENT-GUIDANCE:START -->
## Current usage tips

### Italian translation in Teyvat Analytics

Select **Italiano** in Settings to localize menus, search and controls and automatically translate viewed page text. The bundled OPUS-MT model runs on the PC with two CPU threads: no accounts, keys or subscriptions. Browsing the original archive still requires Internet; translation does not send text online.

The first visit takes translation time, with an on-page indicator. Later visits reuse the SSD cache when source text, model and glossary match. **Mostra originale** restores the source; **Mostra italiano** resumes translation. Selecting English restores the English source. Links, citations and numbers are retained. Names without a verified Italian equivalent can remain in their original form.

This is **unofficial machine translation**, not editorial verification of the source. Text inside images and protected code/formulas are not translated. Rejected passages remain in the original with an explicit partial-translation notice and retry control. Complex inline formatting can produce less natural wording.

![Teyvat Analytics in English](images/en/teyvat-analytics.jpg)

### Teyvat Analytics: search and linked details

Open **Teyvat Analytics** in the sidebar. The online archive preloads at startup without opening windows or covering other sections. Its isolated cache survives restarts; a ready page opens or resumes without another download. Opening immediately on a cold startup still depends on the connection.

The six icons are centered and aligned with search, without empty cells. The title is **Teyvat Analytics**. Central search remains; the duplicate top-right Search and menu controls are removed. World, Story, Lore, Database, Timeline, Graph and Useful sites remain available. External links open your browser. Original content and citations are not certified as universal canonical truth.

**One Characters/Weapons entry point.** Use the app catalogs. Details have **Data & builds** and **Story & lore**, opening the narrative page for the same entry with a return to technical data. Verified mappings cover127characters and253weapons. Entries without a verified link say so and retain existing in-game story text. Non-playable figures and materials without technical records remain accessible through archive search, world and graph; no stats are invented. Inline citations retain their targets.

**Version background.** Version7.2 uses artwork from the official Hour of Ruin collection, edited at the user’s request to remove text and logos. It is not a collage thumbnail and does not change game data. Official Now Available announcements update the detected version; trailers and preinstallation notices are ignored. If a later release lacks a verified clean illustration, the previous artwork stays with a pending notice instead of automatically displaying a collage or uncertain image.

The online page remains sandboxed without inventory, scanner or local-file APIs. Settings temporarily hide it and restore the page with updated theme and font. Network failures offer **Retry**. Repeated reopening of the same entry during page initialization has been fixed.

### App update notice

At desktop startup the app checks signed release metadata for a newer version. If one is available, a banner offers **Download now** with an **X on the far right**. Nothing is downloaded or installed without your click. The notice reserves space rather than covering the page heading.

**Download now** opens the same Settings update flow and begins the verified download; when ready it saves configuration and installs/restarts. **X** hides only that version for this application session: navigation and page reload keep it hidden, the next app launch can show it again, and a newer release reopens the notice. Dismissal does not change preferences or disable updates.

Metadata is checked again every 15 minutes while the app stays open, without blocking startup or downloading catalogs/components. Offline or up-to-date installations show no blocking alert. **Settings → Check for app updates** keeps its existing controls. The home screenshots illustrate a simulated update offer with no personal data.

### Custom names and adaptive waiting

The scanner rereads an unknown **Equipped** footer. If there is no exact catalog match but the stats are valid, it preserves the artifact as **Equipped — character to verify**, together with the observed name. It never assumes the artifact is free or maps a nickname to a guessed character. Such artifacts remain protected from optimization and automatic application even when exclusion filters are disabled. Missing, ambiguous or impossible numeric values still stop reading.

After a click, reading may start before 350 ms only when the expected cell is selected, the card has changed and two consecutive captures contain identical card pixels. Identical-looking or animated cards retain the conservative wait. Pixel data is reused within the same capture, never across captures. Visual selection, strict stats, per-item saving and Stop remain active. Actual speed depends on the computer; instant scanning is not promised.

### Start and Resume

**Start scan** in **Automatic** mode selects the first artifact in the first fully visible row, then confirms its selected border before reading. It no longer inherits the selection left by a previous scan. It does not automatically scroll to the top of Inventory: move the game list to the top first to scan from its beginning.

**Resume** continues from the saved checkpoint after checking the page, sorting and filters. If selection cannot be confirmed within the bounded wait, scanning stops without skipping the artifact.

### Automatic artifact scrolling

In **Acquire → Automatic**, the scanner first measures grid motion from one wheel step. Small steps are then batched (up to eight per command), avoiding a separate capture and wait for every single step. Predicted distance stays within one row and reserves space for the next unread row.

Every displacement is still verified visually. Uncertain alignment, stationary scrolling or passing an unread row pauses the scan; this does not certify the end of the inventory. Actual speed also depends on capture and recognition of individual artifacts. No setting changes are required.

**Windows preview and clicks:** switch to the game during the countdown, with Inventory open in Borderless window mode. Capture reads the visible desktop at the Genshin client position. Inventory is recognized before moving the cursor and click coordinates come from the current grid. No click is sent if capture is black or the window moves. Keep window, sorting and filters unchanged when resuming.

**Weapon archive:** every named source weapon remains visible, including Quartz, The Flagstaff, Amber Bead and Ebony Bow. Missing artwork never removes a weapon. When the source provides no artwork, the card uses the authentic weapon-type symbol and states this explicitly; available names, stats and refinements remain accessible.

**Windows scanner:** if the game has higher permissions, scanning stops before sending input. Choose “Restart with Windows permissions” and approve UAC: Acquire reopens with saved data/readings preserved. Cancelling UAC keeps the app open. Use Borderless window, open Inventory and keyboard/mouse. No click is sent without confirmed cursor movement; Save diagnostic retains target/observed coordinates, clipping and integrity levels.

**Windows updates:** Settings → Check for app updates. The helper uses a temporary copy of bundled Python outside the installation being replaced. The app closes only after the helper is ready; installation and restart are automatic. If an older updater (such as 2.10.12) cannot start at all, one initial repair is needed by installing this version in the same folder without uninstalling. This is not the normal process for subsequent updates.

**Windows preview:** press Check preview and switch to Genshin during the countdown. Keep Inventory → Artifacts open. Capture is rejected if the game is covered; after an error, Save diagnostic works even before the first OCR read.

**Weapon icons:** weapon-type symbols ship with the app. Update the program to receive this fix; updating only the archive is not enough. The icons are available without downloaded component files.

**Dialog space:** the sidebar is excluded from the usable content area. Calculator pickers and native dialogs adapt to expanded or collapsed navigation; team groups wrap when space is limited.

**Team testing:** the title is in the top band; Save build, Load build, Export report and Optimize character sit below, directly in the page. Back to teams opens the initial selection. My artifacts is no longer duplicated in the command bar.

### Your personal team ranking

1. Open **Team testing**, select a team and configure characters, weapons, constellations, artifacts and rotation options.
2. Press **Save to ranking**, check the result and give it a name. The current configuration and result are saved as a separate snapshot.
3. Open **My team ranking**, also available from the Team testing landing page. **Sort by** switches between **DPS** and **Total damage**. Both values and rotation duration remain visible. Gold, silver and bronze crowns mark the first three positions for the selected metric.
4. **Open team** restores the configuration in the calculator. **Delete** removes only that entry after confirmation, preserving your inventory, existing builds and saved teams.

Ranked scores are saved results: they do not change when you edit a team and are not automatically recalculated after formula updates. Opening an entry recalculates through the currently installed model. Entry details include calculation conditions, date and model version. Different enemies, critical-hit modes or versions can produce different results; this ranking compares the results you chose to save. Data stays on the device.

The ranking file is included in **Teams and builds** when using selective data retention during Windows uninstall.

### Uninstall on Windows

Open **Settings → Uninstall**. The initial mode retains every selected category: preferences, inventory and history, teams/builds, scans/calibration, exports, downloaded archives and components. Uncheck only the data you want removed. **Uninstall everything** also deletes Genshin Lab saved data. Both modes remove the program and cache. A native confirmation lists what will be kept; Cancel starts nothing.

The command uses the included Windows uninstaller and only operates on Genshin Lab directories, without following links to other folders. Selected data stays in place and is found again when reinstalling with the same data location. Do not start updates simultaneously. This new command is not available in the AppImage edition. Native Windows removal remains to be verified; retention tests use isolated copies.

Windows updates distinguish process startup from installer preflight verification. Early exit is reported immediately with its code and log path. A launch trace is written before starting PowerShell and preflight errors are reported even before acquiring installation ownership. Expired sessions stop without closing the app.

Home includes splash art for Skirk, Yae Miko and Furina and verified catalog portraits. They do not require a previously downloaded archive. Replaced characters retain their own identity and never receive another character’s artwork.

A single whitespace-separated bar after the % terminator of a complete substat is recognized as border noise. The observed value remains unchanged and rolls must validate.

The Windows scanner can move through SendInput when SetCursorPos fails. Actual pointer position, focus, session authorization and stop state are checked before a click; blocked input produces a specific error instead of blind clicking. Independent header OCR may confirm the main stat if the numeric crop loses a digit. Expected values are never inserted as observed readings.

This version fixes weapon refreshes when the Italian record returns an empty name or other localized text. Recovery uses only the English record from the same branch, ID and content hash; existing Italian text stays unchanged. Windows and Linux ship the same reader.

### Six-column catalogs

On desktop, **Characters** and **Weapons** show six cards per row both at the top and after scrolling. Filters move to the left and cards become narrower to make room. Smaller screens retain a responsive column count.

In **Weapons**, below the weapon-type icons, use **1 ★, 2 ★, 3 ★, 4 ★, 5 ★** to filter rarity. Click the selected button again to clear it. The Rarity dropdown and **Clear filters** stay synchronized.

![Characters](images/en/catalog-characters.jpg)

![Weapons](images/en/catalog-weapons.jpg)

### Start from home

Use the sidebar to choose one of six sections. On narrow displays, open it with the menu button. Previously downloaded archive data remains available offline; the first calculation-component download requires Internet access.

| Section | What you can do |
| --- | --- |
| **Characters** | Search by name, element, weapon and rarity. Sort by release date or 4★/5★. Open talents, constellations, materials and stats. |
| **Weapons** | Search by name or ID; filter with weapon-type icons and rarity. Sort by name, rarity or available release date. Open stats, refinements and materials supplied by the saved source. |
| **Beta updates** | Open a revision, compare before/after and select a portrait for character details. Beta data may change. |
| **Team testing** | Open a supported laboratory, select a team and compare equipment and damage. If components are missing, open Settings → Updates. |
| **Acquire** | Choose scope, mode, window and countdown. Check the preview before starting. |
| **Inventory** | Search saved artifacts. Scroll down to load more: there are no pages to switch. |

### Home, Back and Settings

**Home** is in the sidebar and opens the starting screen. Screens do not repeat an inline Home button. **Back** appears only in character and weapon details and restores the previous view, filters and scroll position. Use the sidebar for rosters, inventory, acquisition and team screens. Character and weapon filters use element and weapon-type icons; accessible labels and tooltips retain their names.

**Settings** sits at the bottom left inside the sidebar, including on detail pages. Its icon and tooltip remain reachable on narrow displays. It opens above the current screen: closing it restores the details, filters and position. Change language only in Settings.

### Browse and refresh weapons

Open **Weapons** from the sidebar. Combine search, type and rarity; sort by name, oldest/newest release or rarity. Release dates are shown only when supplied by the source: undated entries stay at the end in both date orders.

Details show base ATK with its stated level, secondary stat, a selectable passive from **R1 to R5**, ascension materials and story supplied by the saved source. Selecting a refinement updates the displayed passive. Missing data or images are identified; stats and dates are never invented.

Cosmetic weapon skins are separate from weapons with combat stats: the **26 current skin records, including Stygian skins,** retain distinct **4★ and 5★ versions**. Available elemental appearances depend on the individual source record; completeness across seven images is not claimed for every record. Artwork for the current skins is included in the package; images of other elements are never substituted.

To download new records or refresh the catalog, open **Settings → Updates → Update characters, weapons and beta archive**, including on first use. Individual screens have no Refresh buttons. Opening saved details does not start a download.

### Update data or cancel

All update controls are in **Settings → Updates**: the character, weapon and beta archive, Yatta catalog, calculation components and app updates. Data updates open a progress window that blocks other controls. **Cancel** requests a stop: the window remains open until the worker has finished and new temporary files have been removed. Previous data is retained. Cancellation becomes unavailable during final application; wait until it completes. These updates do not have a Pause feature. A canceled notice disappears after **five seconds**; use **X** to dismiss it sooner, including in Settings. This timeout only applies to cancellation notices; it does not hide active progress or errors.

If the service cannot be reached, the window stays blocking and lets you retry reading its status. Errors are shown before closing. On startup, the app may resume displaying an existing local operation; that status check never starts a new download.

### Personalize home and preview outfits

Select one of the three featured portraits and press **Choose character**. Search for the character to display: the choice is saved and only changes home, not your team. **Characters to explore** opens a character directly; **Latest changes** opens its beta comparison already expanded.

On a character page, **Dressing room** previews the selected outfit in that lower section. The main splash artwork stays unchanged. **Outfit story** opens the complete text.

### Personalize Settings

- **Theme:** Dark, Light or System.
- **Application font:** Outfit, Fraunces or Space Grotesk; immediate preview and automatic persistence throughout the app.
- **Home animations:** Active, Reduced or Follow system.
- **Language:** available only here under Appearance: Italian or English, including available translated content.
- **Updates → Check for app updates:** downloads the signed version and restarts. Builds, teams, inventory and settings are preserved.
- **Updates:** groups controls for the character, weapon and beta archive, Yatta catalog, calculation components and program. Open Manage components and catalog for calculation data. Each control starts only the selected operation.

Scrollbars are hidden. Use the wheel or touchpad; normal keyboard navigation remains available.

### Acquire artifacts while preserving readings

**Read only** is the default: you select each item. **Automatic** selects and scrolls in the game. Select the first artifact to start from and choose:

| Scope | Includes |
| --- | --- |
| **Maximum level** | 5★ +20 and 4★ +16. Enable the game’s Max Level filter too. |
| **Unleveled** | +0 items. |
| **All levels** | Every level, starting at the selected artifact. |

Verify the window and preview, set Start in, and switch to the game before the countdown ends. Leave mouse, keyboard and RustDesk alone during automation. **Ctrl+Shift+X** or **Stop** interrupts. An unverified-reading pause does not mean the inventory is complete. If an error occurs, **Save diagnostic** now retains a grid crop and selection details alongside the last card. New labels are handled only when the border and overlap can be verified; ambiguous selections remain blocked.

Substats explicitly marked **unactivated**, including a marker wrapped onto the next line, are previews and are not added to active stats. The parser requires explicit, compatible values: it does not repair missing numbers or accept orphan or duplicate markers.

In the verified **DEF 21 → 2]** case, the border entered the OCR crop. The crop now excludes that border. This fix adds no OCR passes or retries and never reconstructs missing stats. Verification used saved screenshots; it was not a new live scan.

**Discard current readings** only discards the current trial. Imported inventory and previously saved scans remain intact. **Import these readings** replaces the app inventory and retains its previous copy. It does not change artifacts in the game.

On Windows use **Borderless window**. On Linux the current capture mode uses **X11/XWayland**. Recognition supports English and Italian. Automatic mode sends input to the game: no guarantee of zero account risk is made.

### Saved teams, examples and exports

Opening **Team testing** normally restores saved configuration and variants. Sample teams open a temporary trial separate from ordinary autosave; a page message identifies this mode. Use **Save build** to keep a variant and **Open build** to load it again. If components are missing, install them from Settings → Updates; the lab requires successful activation. Canceling is never treated as completed setup.

In the desktop app, downloaded reports, JSON and diagnostics are collected in the app’s **esportazioni** export folder; check the path shown when the export finishes. An external browser uses its own download folder. Exporting does not replace saved inventory or builds.

### Use artifacts in your teams

Open **Optimize with my artifacts** for the intended team. Each physical piece appears once inside a team; alternative teams can reuse it and retain separate builds. Search considers sets, scaling and 2+2 alternatives. Review protections for locked items and artifacts equipped outside the team or with unverified ownership.

**Recalculate from scratch** removes preference for the previous proposal. Only Apply changes the local build; nothing is equipped in the game. **Find in game** shows the set, slot, main stat and substats to compare. Akasha averages are references for a specific category, not mandatory targets or a guaranteed rank.

### Read the refreshed overview and compare changes

Home counts all artifacts in the imported GOOD file, including +0, and refreshes the total when you return. Desktop inventory previews show six cards per row and sample teams show four. Narrower screens adapt the layout.

Screens load shared styles, fonts and appearance preferences before their first paint; the opaque 76-pixel top bar matches the sidebar color. Beta revisions remain separate, without an extra frame around the page. Open a comparison: Before and After span the content width and use both labels and distinct colors, including in the light theme.

OCR diagnostic 11 was reproduced and corrected on saved images: the verified panel edge is excluded from the card body while numeric validation remains strict. Offline validation does not replace a new in-game or native Windows runtime test. Archive data and images download only through the explicit control in Settings → Updates.

### Weapon skins without an image cache

Version 2.10.5 includes artwork for the 26 current skins and their elemental appearances. Valid downloaded images remain preferred; missing or damaged images use the verified packaged copy. Update the app and reopen Weapons to use the fix. No scanner run or inventory replacement is needed.

### Catalog filters and colors

Characters and Weapons group search, selectors and Clear filters in the initial toolbar. Element and weapon-type icons are separate from dropdowns and apply the same filters. On wide windows, once the entire toolbar has scrolled out of view, controls move into a reserved column between the main sidebar and catalog. Scrolling back restores their original position; narrow windows retain a wrapping horizontal layout. Elemental symbols and table rows use element colors while cards retain subtle backgrounds.

### Startup, filters and comparisons

A single loading view is shown while home initializes. The page appears after restoring the selected character, font and essential images. If loading cannot complete, use Reload. Archives no longer require a Stable/Beta selection: beta profiles remain accessible through Beta changes. Docked filters sit near the edges in reserved space. Comparisons highlight only genuinely changed words in blue in both texts.

### Weapons of every rarity

The package includes Italian and English data and verified artwork for the current catalog: weapons, appearances and materials. One through five-star weapons use white, green, blue, purple and gold. Basic weapons without a secondary stat or passive say so. Sword of Descension, Kagotsurube Isshin and Predator only show R1 as supplied by the source; Exaiphanes Blade lists no ascension costs in the source. Refinements and materials are never invented.

### Automatic Linux scrolling

Scanning reuses the wheel device for the session: second and later commands no longer repeat the initial device registration. Stop closes it; window and selection guards remain active. Post-scroll visual stability checks and OCR remain unchanged. All commands and repeated inputs remain active. The saving concerns native waits; total time still depends on the computer and images.

### Read values and changes

Weapon effect percentages, durations and quantities are green. Highlighting preserves the exact source value; available refinement selections update those same values. Beta comparisons use an exact algorithm to distinguish changed words even in long passages. Panels remain neutral and only differing segments are blue. A processing-budget limit is identified without marking entire blocks as changed.

Wheel direction, step count, order and consecutive identical commands remain intact. Reusing the device avoids repeated registration; it does not remove scrolling actions. Each command retains 100 ms of native waiting and 450 ms of visual stabilization, plus capture and processing. Instant scrolling is not promised without in-game measurements.
<!-- CURRENT-GUIDANCE:END -->

![Settings](images/en/settings.jpg)

![Acquire](images/en/scanner.jpg)


![Weapons](images/weapons-en.jpg)

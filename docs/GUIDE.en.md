# Genshin Lab — User guide

[English](GUIDE.en.md) · [Italiano](GUIDA.it.md)

<!-- CURRENT-GUIDANCE:START -->
## Current usage tips

### Start from home

Use the sidebar to choose one of six sections. On narrow displays, open it with the menu button. Previously downloaded archive data remains available offline; the first calculation-component download requires Internet access.

| Section | What you can do |
| --- | --- |
| **Characters** | Search by name, element, weapon and rarity. Sort by release date or 4★/5★. Open talents, constellations, materials and stats. |
| **Weapons** | Search by name or ID; filter with weapon-type icons and rarity. Sort by name, rarity or available release date. Open stats, refinements and materials supplied by the saved source. |
| **Beta updates** | Open a revision, compare before/after and select a portrait for character details. Beta data may change. |
| **Team testing** | Open a supported laboratory, select a team and compare equipment and damage. If components are missing, install them with the button on that page. |
| **Acquire** | Choose scope, mode, window and countdown. Check the preview before starting. |
| **Inventory** | Search saved artifacts. Scroll down to load more: there are no pages to switch. |

### Home, Back and Settings

**Home**, on the left, opens the starting screen. **Back**, on the right, restores the previous view and its scroll position. Character and weapon filters use element and weapon-type icons; accessible labels and tooltips retain their names.

**Settings** stays at the top right, including on detail pages. It opens above the current screen: closing it restores the details, filters and position. Change language only in Settings.

### Browse and refresh weapons

Open **Weapons** from the sidebar. Combine search, type and rarity; sort by name, oldest/newest release or rarity. Release dates are shown only when supplied by the source: undated entries stay at the end in both date orders.

Details show base ATK with its stated level, secondary stat, refinements and ascension materials when available. Missing data or images are identified; stats and dates are never invented. **Refresh archive** downloads data, including on first use. Opening saved details does not start a download.

### Update data or cancel

Archive, beta, Yatta catalog and calculation-component updates open a progress window that blocks other controls. **Cancel** requests a stop: the window remains open until the worker has finished and new temporary files have been removed. Previous data is retained. Cancellation becomes unavailable during final application; wait until it completes. These updates do not have a Pause feature.

If the service cannot be reached, the window stays blocking and lets you retry reading its status. Errors are shown before closing. On startup, the app may resume displaying an existing local operation; that status check never starts a new download.

### Personalize home and preview outfits

Select one of the three featured portraits and press **Choose character**. Search for the character to display: the choice is saved and only changes home, not your team. **Characters to explore** opens a character directly; **Latest changes** opens its beta comparison already expanded.

On a character page, **Dressing room** previews the selected outfit in that lower section. The main splash artwork stays unchanged. **Outfit story** opens the complete text.

### Personalize Settings

- **Theme:** Dark, Light or System.
- **Application font:** Outfit, Fraunces or Space Grotesk; immediate preview and automatic persistence throughout the app.
- **Home animations:** Active, Reduced or Follow system.
- **Language:** available only here under Appearance: Italian or English, including available translated content.
- **Check for app updates:** downloads the signed version and restarts. Builds, teams, inventory and settings are preserved.
- **Data and components:** check for new data or open Manage components and catalog. The program, archive and calculation components update separately.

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

**Discard current readings** only discards the current trial. Imported inventory and previously saved scans remain intact. **Import these readings** replaces the app inventory and retains its previous copy. It does not change artifacts in the game.

On Windows use **Borderless window**. On Linux the current capture mode uses **X11/XWayland**. Recognition supports English and Italian. Automatic mode sends input to the game: no guarantee of zero account risk is made.

### Saved teams, examples and exports

Opening **Team testing** normally restores saved configuration and variants. Sample teams open a temporary trial separate from ordinary autosave; a page message identifies this mode. Use **Save build** to keep a variant and **Open build** to load it again. If components are missing, the button on that page installs them and opens the lab only after successful activation. Canceling is never treated as completed setup.

In the desktop app, downloaded reports, JSON and diagnostics are collected in the app’s **esportazioni** export folder; check the path shown when the export finishes. An external browser uses its own download folder. Exporting does not replace saved inventory or builds.

### Use artifacts in your teams

Open **Optimize with my artifacts** for the intended team. Each physical piece appears once inside a team; alternative teams can reuse it and retain separate builds. Search considers sets, scaling and 2+2 alternatives. Review protections for locked items and artifacts equipped outside the team or with unverified ownership.

**Recalculate from scratch** removes preference for the previous proposal. Only Apply changes the local build; nothing is equipped in the game. **Find in game** shows the set, slot, main stat and substats to compare. Akasha averages are references for a specific category, not mandatory targets or a guaranteed rank.
<!-- CURRENT-GUIDANCE:END -->

![Settings](images/en/settings.jpg)

![Acquire](images/en/scanner.jpg)


![Weapons](images/weapons-en.jpg)

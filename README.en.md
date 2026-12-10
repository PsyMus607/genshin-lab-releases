<div align="center">
<img src="docs/images/paimon.png" width="80" alt="Paimon · Genshin Lab">
<h1>Genshin Lab</h1>
<p><strong>Your personal Genshin laboratory</strong></p>
<p><a href="README.md">Italiano</a> · <a href="README.en.md">English</a></p>
</div>

Explore characters and weapons, follow beta changes, compare teams and make your artifact inventory useful — in one local app.

![Genshin Lab](docs/images/en/home.jpg)

## Download

| Linux x86_64 | Windows 10 / 11 x64 |
| :---: | :---: |
| [AppImage](https://github.com/PsyMus607/genshin-lab-releases/releases/download/v2.10.33/Genshin-Lab-2.10.33-x86_64.AppImage) | [Installer .exe](https://github.com/PsyMus607/genshin-lab-releases/releases/download/v2.10.33/Genshin-Lab-2.10.33-x64-Setup.exe) |

Already installed? **Settings → Check for app updates**. Your saved data stays on your device.

## New in 2.10.33

Italian interface and automatic translation of viewed pages with a free local engine and SSD cache.

- Italian Teyvat Analytics menus, search and controls, with original text available at any time.
- Articles translated on the PC without accounts, API keys or sending text to external services; model included.
- Persistent cache, glossary names and number/reference guards; failures retain the original and are reported.

## Six sections

**Characters · Weapons · Beta updates · Team testing · Acquire · Inventory.** Switch sections using the responsive sidebar.

| Character archive | Beta updates |
| :---: | :---: |
| ![Archive](docs/images/en/archive.jpg) | ![Beta](docs/images/en/beta.jpg) |

### Weapon archive

Search and filter by type and rarity; inspect available stats, refinements and materials. Missing release dates remain explicit.

![Weapons](docs/images/weapons-en.jpg)

| Team testing | Acquire artifacts |
| :---: | :---: |
| ![Teams](docs/images/en/teams.jpg) | ![Scanner](docs/images/en/scanner.jpg) |

### Your inventory, without page switching

Filter your pieces and keep scrolling. Icons and stats stay together. Synthetic demonstration data is shown below.

![Inventory](docs/images/en/inventory.jpg)

### Make it yours

Pick a theme, choose an app-wide font and control animations in Settings.

![Settings](docs/images/en/settings.jpg)

## Customizable home and Dressing room

Choose your featured characters freely. Browse and preview outfits in the Dressing room without changing the character page’s main splash artwork.

| Choose character | Dressing room |
| --- | --- |
| ![Home](docs/images/en/featured.jpg) | ![Outfits](docs/images/en/outfits.jpg) |

<!-- USAGE-TIPS:START -->
## Useful settings and tips

- **Translation:** narrative pages are translated locally in Italian mode. Use Mostra originale to compare the source; machine translation does not verify its claims.
- **Teyvat Analytics:** requires Internet and preloads in the background. Characters and Weapons stay in the app catalogs; switch Data & builds / Story & lore inside details. Missing identity matches are stated, never guessed.
- The far-right X hides that version until the next app launch; navigation and reload do not reopen it.
- A newer release reopens the notice; updating from Settings remains available as before.
- Artifacts with an unknown owner are saved as equipped and awaiting verification; no character is guessed.
- These items remain protected and excluded from automatic proposals even when exclusion filters are disabled.
- **Scanner starting point:** Start automatic scan begins with the first artifact in the first fully visible row. Move the game list to the top first to scan from the beginning of Inventory. Resume uses the saved checkpoint.
- **Windows preview and clicks:** switch to the game during the countdown, with Inventory open in Borderless window mode. Capture reads the visible desktop at the Genshin client position. Inventory is recognized before moving the cursor and click coordinates come from the current grid. No click is sent if capture is black or the window moves. Keep window, sorting and filters unchanged when resuming.
- **Weapon archive:** every named source weapon remains visible, including Quartz, The Flagstaff, Amber Bead and Ebony Bow. Missing artwork never removes a weapon. When the source provides no artwork, the card uses the authentic weapon-type symbol and states this explicitly; available names, stats and refinements remain accessible.
- **Windows updates:** Settings → Check for app updates. The helper uses a temporary copy of bundled Python outside the installation being replaced. The app closes only after the helper is ready; installation and restart are automatic. If an older updater (such as 2.10.12) cannot start at all, one initial repair is needed by installing this version in the same folder without uninstalling. This is not the normal process for subsequent updates.
- **Windows preview:** press Check preview and switch to Genshin during the countdown. Keep Inventory → Artifacts open. Capture is rejected if the game is covered; after an error, Save diagnostic works even before the first OCR read.
- **Weapon icons:** weapon-type symbols ship with the app. Update the program to receive this fix; updating only the archive is not enough. The icons are available without downloaded component files.
- **Dialog space:** the sidebar is excluded from the usable content area. Calculator pickers and native dialogs adapt to expanded or collapsed navigation; team groups wrap when space is limited.
- **Team testing:** the title is in the top band; Save build, Load build, Export report and Optimize character sit below, directly in the page. Back to teams opens the initial selection. My artifacts is no longer duplicated in the command bar.
- **Personal ranking:** open a calculator in Team testing and press Save to ranking. Name the result. “My team ranking” lists four members, rotation duration and both metrics, sortable by DPS or total damage. Entries stay local and do not change when you edit the current build.
- **Recommended version:** use 2.10.14 or newer for the new Uninstall command. Review added rejection of redirected data paths and native-uninstaller directories before removal.
- **Windows uninstall:** Settings → Uninstall. Remove everything or keep selected categories: preferences, inventory, teams/builds, scans, exports and downloaded data. Full removal deletes saved data; a final confirmation lists what remains. The ordinary Windows uninstaller still preserves data as before.
- **Windows scanner:** if the game has higher permissions, scanning stops before sending input. Choose “Restart with Windows permissions” and approve UAC: Acquire reopens with saved data/readings preserved. Cancelling UAC keeps the app open. Use Borderless window, open Inventory and keyboard/mouse. No click is sent without confirmed cursor movement; Save diagnostic retains target/observed coordinates, clipping and integrity levels.
- **Weapon archive:** when an Italian source translation is absent, the verified English source text for the same weapon is used. Translations, stats, dates and refinements are never invented. This applies to every ID, not only 11506.
- **Navigation:** Home is in the sidebar. Screens no longer repeat an inline Home button; Back appears only in character and weapon details and restores the previous view.
- **Settings:** use the button at the bottom left, inside the sidebar; the compact sidebar retains its icon and tooltip. Closing Settings restores the same screen, filters and scroll position. Change language only here.
- **Weapons:** search by name or ID and filter by type and rarity. Details include selectable R1–R5 passives, materials and story where provided by the source. Missing data is identified.
- **Dates:** sort oldest/newest only where the source provides a release date. Undated weapons stay at the end; dates are never inferred from IDs.
- **Updates:** open Settings → Updates for the character, weapon and beta archive, Yatta catalog, calculation components and program. Cancel waits for worker shutdown and cleanup; previous data is retained. A canceled notice disappears after five seconds or can be dismissed with X.
- **Team testing:** opening the normal lab restores your saved setup. Sample teams are temporary trials: use Save build to retain a variant.
- **Exports:** in the desktop app, files are saved in the app’s export folder; check the path displayed when the export finishes.
- **Appearance:** Theme, Application font and Home animations are available in Settings and remain saved.
- **App version:** Settings → Updates → Check for app updates. Program, archive and component controls share this section and remain separate operations.
- **Home inventory:** the total includes every artifact in the imported GOOD file, including +0. Returning home refreshes the count. Desktop previews use six columns and sample teams use four; narrower displays reduce the column count.
- **Weapon archive:** every named source weapon remains visible, including Quartz, The Flagstaff, Amber Bead and Ebony Bow. Missing artwork never removes a weapon. When the source provides no artwork, the card uses the authentic weapon-type symbol and states this explicitly; available names, stats and refinements remain accessible.
- **Scanner:** verified panel borders are excluded before OCR. An isolated bar after a complete “unactivated / non attivato” marker is treated as edge noise; ambiguous digits and impossible values remain rejected. Brackets and letters are never automatically converted into digits.
- **Weapon skins:** artwork for the 26 current skins is included in the package. Reopen Weapons after updating: these images do not require a full archive download. The 4★/5★ versions remain separate and available elemental appearances follow the source.
- **Archive filters:** Characters and Weapons no longer show Stable/Beta selectors. Dropdowns and icons stay synchronized; on wide windows the scrolling filters sit near the left edge in reserved space. Open beta profiles through Beta changes.
- **Offline weapons:** verified artwork and details are included, including 1★, 2★ and 3★ weapons. White, green and blue identify these rarities. Weapons without a passive say so; weapons supporting only R1 do not invent R2–R5.
- **Weapon effects:** numeric effect values are green at every available refinement. Select R1–R5 for the corresponding values: text and calculations remain unchanged.
- **Beta comparison:** only genuinely changed words are blue in Before and After. If an unusually complex comparison exceeds the processing budget, text stays neutral with a notice instead of fabricated highlights.
<!-- USAGE-TIPS:END -->

## Get started

[Read the English guide](docs/GUIDE.en.md) for first setup, scanning, optimization and settings.

<details>
<summary>Sources, accuracy and compatibility</summary>

Character and beta data: Gachabase and Yatta. Calculation models: Computing Studio. Build references: Akasha. Release dates: [Remls/GenshinChars](https://github.com/Remls/GenshinChars). Font licenses are included with the app. New catalog entries require a compatible calculation model before DPS can be evaluated. Simulations depend on the configured rotation and model assumptions. Windows must still be validated on a native machine. This is a fan-made app, not affiliated with HoYoverse.

</details>

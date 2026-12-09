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
| [AppImage](https://github.com/PsyMus607/genshin-lab-releases/releases/download/v2.10.2/Genshin-Lab-2.10.2-x86_64.AppImage) | [Installer .exe](https://github.com/PsyMus607/genshin-lab-releases/releases/download/v2.10.2/Genshin-Lab-2.10.2-x64-Setup.exe) |

Already installed? **Settings → Check for app updates**. Your saved data stays on your device.

## New in 2.10.2

**Offline weapons, consistent navigation and cancellable data updates.**

- Responsive sidebar, icon filters and a new weapon archive with details and sorting.
- Archive, catalog and component updates show blocking progress; Cancel waits for new temporary files to be cleaned up.
- Fixed wrapped inactive substats in the scanner; clearer sample teams, saved setups, exports and navigation.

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

- **Navigation:** use the sidebar and collapse it with the menu button. Home opens the starting screen; Back restores the previous view.
- **Settings:** the button stays at the top right. Closing Settings returns to the same details, filters and scroll position. Change language only here.
- **Weapons:** search by name or ID, then filter with weapon-type icons and rarity. Refresh archive downloads data; saved weapon details remain available offline.
- **Dates:** sort oldest/newest only where the source provides a release date. Undated weapons stay at the end; dates are never inferred from IDs.
- **Data updates:** the progress window blocks other controls until the operation ends. Cancel waits for the worker and new temporary files to be cleaned up; previous data is retained.
- **Team testing:** opening the normal lab restores your saved setup. Sample teams are temporary trials: use Save build to retain a variant.
- **Exports:** in the desktop app, files are saved in the app’s export folder; check the path displayed when the export finishes.
- **Appearance:** Theme, Application font and Home animations are available in Settings and remain saved.
- **Scanner:** a substat marked unactivated, including a marker wrapped onto the next line, stays excluded from active stats. Missing or ambiguous values stop the reading.
- **App version:** Settings → Check for app updates. The program, archive and calculation components have separate controls.
<!-- USAGE-TIPS:END -->

## Get started

[Read the English guide](docs/GUIDE.en.md) for first setup, scanning, optimization and settings.

<details>
<summary>Sources, accuracy and compatibility</summary>

Character and beta data: Gachabase and Yatta. Calculation models: Computing Studio. Build references: Akasha. Release dates: [Remls/GenshinChars](https://github.com/Remls/GenshinChars). Font licenses are included with the app. New catalog entries require a compatible calculation model before DPS can be evaluated. Simulations depend on the configured rotation and model assumptions. Windows must still be validated on a native machine. This is a fan-made app, not affiliated with HoYoverse.

</details>

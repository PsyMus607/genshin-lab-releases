<div align="center">
  <img src="docs/images/paimon.png" width="112" alt="Paimon, the Genshin Lab mascot">
  <h1>Genshin Lab</h1>
  <p><strong>Characters, artifacts and teams. Your Genshin workspace.</strong></p>
  <p>A desktop app in English and Italian: explore character details, follow beta changes<br>and experiment with builds, with your work saved on your own computer.</p>
  <p><a href="README.md">Italiano</a> · <strong>English</strong></p>
  <p><a href="#download">Download</a> · <a href="#four-sections-one-app">Explore</a> · <a href="docs/GUIDE.en.md">Quick start</a> · <a href="#updates">Updates</a></p>
</div>

![Genshin Lab home with quick navigation](docs/images/en/home.jpg)

## Download

**Choose just one file for your operating system.** The app’s private runtimes and interface components are included.

| Linux x86_64 | Windows 10 / 11 x64 |
| :---: | :---: |
| **[Download AppImage](https://github.com/PsyMus607/genshin-lab-releases/releases/download/v2.9.14/Genshin-Lab-2.9.14-x86_64.AppImage)** | **[Download .exe installer](https://github.com/PsyMus607/genshin-lab-releases/releases/download/v2.9.14/Genshin-Lab-2.9.14-x64-Setup.exe)** |
| Make the file executable, then open it. | Open the file and follow the per-user installation. |

[What’s new in 2.9.14](https://github.com/PsyMus607/genshin-lab-releases/releases/tag/v2.9.14) · [All releases](https://github.com/PsyMus607/genshin-lab-releases/releases)

<details>
<summary>Do I also need update.json and update.json.sig?</summary>

No. The app reads these files to check for updates and verify the signature. You only need the Linux or Windows application file. No extra scripts, source archives or manual downloads are required for installation.

</details>

## New in 2.9.14

**Review your build directly from the team page.**

- New Review build button beside the optimizer opens all four character analyses directly.
- Imported artifact details heading is now translated into English and Italian.
- Akasha comparison remains accessible in the same window without changing your build.

## Four sections, one app

| | |
| :--- | :--- |
| **Character archive**<br>Talents, constellations, stats and materials. Continuous character pages with original artwork, individual backgrounds, elemental colors and values you can inspect at different levels.<br><br>[![Kamisato Ayaka’s character archive](docs/images/en/archive.jpg)](docs/images/en/archive.jpg) | **Beta changes**<br>Compare revisions and open the affected character pages. Beta data is provisional; original comparisons may remain in English.<br><br>[![Beta revision comparisons](docs/images/en/beta.jpg)](docs/images/en/beta.jpg) |
| **Team testing**<br>Choose a lineup and compare equipment, constellations and artifacts. Preset teams remain available as starting points.<br><br>[![Team testing workspace](docs/images/en/teams.jpg)](docs/images/en/teams.jpg) | **Acquire artifacts**<br>Read artifact cards from the game in English or Italian. Read-only mode is the default; automatic mode is optional, and saved readings let you resume later.<br><br>[![Artifact acquisition page](docs/images/en/scanner.jpg)](docs/images/en/scanner.jpg) |

I started this project to bring together the tools I use to understand characters and experiment with teams, while keeping my configurations between sessions. **Genshin Lab is a personal project by PsyMus.**

## Get started in three steps

1. **Install the app** using the file for your system.
2. **Download the data you need.** For calculations: Team testing → Install and open team testing. Download, activation and navigation run automatically. For character pages: Character archive → Refresh archive.
3. **Choose a section from the home screen.** Browse characters, read changes, configure a team or acquire your artifacts.

The first archive download shows its stage and progress. Characters appear as soon as their data is ready, while artwork continues downloading. Reopening uses saved data without downloading everything again.

Archive portraits are also shared with the team selector and calculation pages.

Downloaded data is available offline. Initial downloads and updates require Internet access.

**[Read the complete quick-start guide →](docs/GUIDE.en.md)**

**Scanner on Windows:** run Genshin in **Borderless window**, rather than Exclusive fullscreen. Before starting, select **Check preview**: both the game and the artifact card should be visible. Exclusive fullscreen may prevent window capture or interaction. On Linux, keep the display mode that already works on your system. Check the installed version in **Settings** before reporting an issue.

## Your inventory, across the whole team

Open **Inventory** from the top navigation, including on the home screen. Search by set, artifact or owner, and filter by slot and status. Browse imported artifacts with their icons, stats, level and owner. Level-zero and calculation-excluded pieces remain visible with the reason for their exclusion.

Open **Team testing → Optimize with my artifacts** to search for a joint assignment for all four characters: each physical piece is used only once. Review the proposal and DPS before applying it to the local build. The search is heuristic; it does not change the game.

![Artifact inventory with icons and stats](docs/images/en/inventory.jpg)

The orange 🍊 in the selector marks a character found only in beta data. It disappears when the refreshed archive includes that character in the live version.

If a card cannot be verified, the scanner preserves the checkpoint without skipping that item. **Save diagnostic** exports that card’s crop, recognized text and calibration so the error can be investigated. You do not need a complete scan to report a problem.

Search now respects **complete sets and character scaling**: suitable main stats are filtered before comparing team DPS. Suitable four-piece and 2+2 builds are compared automatically, accounting for artifacts shared across the team. Missing suitable pieces produce an explanation. Every physical artifact remains unique across the team.

Each alternative team keeps its own build. Artifacts may be reused across different teams, with no duplicates inside a single team. **Recalculate from scratch** searches without favoring the previous assignment; applying the proposal remains explicit. **Discard current readings** clears the scanner trial while preserving imported inventory and saved scans.

## Updates

Open **Settings → Check for app updates** when you want to look for a new version. Choose **Download and restart**: once verified, the update installs and the app reopens automatically. If an older version leaves the app closed during updating, install the latest package once over your existing installation; saved data is preserved. The app chooses your platform’s package and verifies its signature before installation.

- No automatic online check at startup.
- Builds, teams, inventory and settings are preserved.
- App updates, game data and the character archive have separate update controls. In Settings, expand **Manage components and catalog** for advanced controls and sources.

<!-- BUILD-TOOLS:START -->
## Understand builds and find artifacts

**Review current build** shows priorities measured through the team’s formulas. After search, the analysis is labeled as an **unapplied proposal**. ER requirements are not invented: energy recovery is not fully simulated.

![Build analysis](docs/images/advice-en.jpg)

**Find in game** opens an item card with artwork, set, slot, main stat, substats and owner. The examples use synthetic data.

![Artifact lookup](docs/images/locator-en.jpg)
**Compare with Akasha** shows top 1% averages for matching character, weapon and refinement categories. Check the conditions: this is not a personal rank or an Energy Recharge requirement. Requests are manual and your build stays local.

![Akasha en](docs/images/akasha-en.jpg)
**Review build** is directly on the team page beside the optimizer. It opens current build advice without starting a search or applying artifacts.

![Build review entry en](docs/images/build-entry-en.jpg)
<!-- BUILD-TOOLS:END -->

<!-- USAGE-TIPS:START -->
## Useful settings and tips

- **Updates:** use **Settings → Check for app updates**. After verified startup, downloaded update files, backups and recognized old copies are removed. The archive and catalog have separate refresh controls.
- **Archive and beta:** the first download stays saved; you do not need to repeat it at every launch. If portraits are missing, use **Refresh archive**, which reuses existing artwork. The orange 🍊 marks beta-only characters and updates with the archive.
- **Before scanning:** select the starting artifact, choose **Maximum level**, **Unleveled** or **All levels**, verify the preview and set the countdown. For maxed items, also enable the game’s Max Level filter: **5★ +20 and 4★ +16**.
- **Trials and pauses:** **Read only** leaves item selection to you; **Automatic** sends clicks and scrolling. **Ctrl+Shift+X** stops scanning; **Discard current readings** clears only the trial. A pause caused by unconfirmed movement or recognition does not mean the inventory is finished.
- **Teams and artifacts:** each team keeps its own build. **Optimize with my artifacts** compares sets, scaling and useful 2+2 alternatives without assigning one piece twice inside a team. **Recalculate from scratch** removes preference for the previous proposal; review protection filters and Energy Recharge before applying.
- **Compatibility:** use **Borderless window** on Windows. Linux capture currently uses **X11/XWayland**. The scanner reads English and Italian. Adding catalog data or a character does not automatically add a DPS model.
- **Build review:** in Team testing, use **Review build**. Search also shows an analysis of the unapplied proposal. Stat gains are theoretical and rotation-dependent. Sufficient Energy Recharge is not certified: energy recovery is not fully simulated.
- **Locate an artifact:** click **Find in game** beside a proposed item or an inventory card. Filter the game by set and slot, then match the main stat and substats. Owner and lock state help distinguish identical copies.
- **Akasha:** use **Compare with Akasha** for a real average matched to character, weapon and refinement. Check category conditions: it is not a personal rank, and average ER is not an energy requirement.
<!-- USAGE-TIPS:END -->

## Things to know

- **Calculations:** DPS requires a compatible team model. A character appearing in the catalog or beta archive does not automatically add calculation formulas. The optimizer uses recognized, supported artifacts; large-inventory searches are heuristic and do not guarantee a global optimum.
- **Scanner:** read-only mode sends no clicks; automatic mode sends clicks and scrolling. It is not approved by HoYoverse, and freedom from account penalties cannot be guaranteed. Linux capture currently requires X11/XWayland; native Wayland windows are not supported by this mode.
- **Windows:** the installer is cross-built and structurally checked; testing on native Windows remains pending. App update signatures are separate from Authenticode, which the installer does not have.
- **Materials:** the archive calculator totals cached ascension and talent costs; it excludes character-level EXP and Mora when the source curve is unavailable.

## Data and credits

Inventory and configurations are processed locally. This repository distributes the application packages and documentation; **it does not contain personal inventories, saved games or the third-party calculation engine**. Original calculation components are downloaded from their source through Settings.

Sources: [Computing Studio / Gensri](https://cs.gensri.wiki/) for calculation models, [Gachabase](https://gi.gachabase.net/) for the archive and revisions, and [Yatta](https://gi.yatta.moe/) for the catalog. Genshin Impact artwork and content belong to their respective owners; the home illustrations were generated for this app. Genshin Lab is not affiliated with HoYoverse or these projects.
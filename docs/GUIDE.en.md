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
chmod +x Genshin-Lab-2.9.4-x86_64.AppImage
./Genshin-Lab-2.9.4-x86_64.AppImage
```

If FUSE is unavailable, run the same file without downloading another tool:

```bash
./Genshin-Lab-2.9.4-x86_64.AppImage --appimage-extract-and-run
```

The app creates **GenshinLab-dati** next to the AppImage. Keep this folder: it contains your personal data. Move it along with the app if you change folders.

### Windows

Run the installer and follow its instructions. Installation is per user and does not require administrator privileges. Data is kept in `%APPDATA%\GenshinLab`; uninstalling preserves it.

The installer has no Authenticode signature. Testing on native Windows remains pending; validation so far covers cross-building and package structure.

## 2. Set up the sections you want

The home screen has four destinations:

![Home](images/en/home.jpg)

**Archive and beta:** open the Character archive and choose **Refresh archive** to download pages and artwork. The progress bar shows the current stage and count: character pages become available before all artwork finishes. The initial download may take a few minutes. Content is saved across app restarts and is not downloaded on every launch. Refresh reuses valid cached images and lets you retry errors. Beta revisions have their own section. Original comparison text may remain in English.

**Team testing:** open **Team testing → Install and open team testing**. Download, verification, activation and opening the lab run automatically. No Settings detour or manual reload is needed. The original calculation components come from their source, not this repository. Updating the Yatta catalog is a separate action.

Change language from the header and theme from Settings. Downloaded data remains available offline.

## 3. Explore a character

Search for a name, select release or beta data, and open the page. The sidebar scrolls to the chosen section without hiding the others.

![Character archive](images/en/archive.jpg)

- The character slider changes the displayed stats at the selected level.
- Each talent slider changes its displayed attributes.
- The materials calculator totals cached ascension and talent costs over your chosen interval. Its note identifies excluded costs, such as character-level EXP and Mora when the source curve is unavailable.
- Artwork, background and elemental colors follow the selected character.

## 4. Bring your artifacts into the app

Open Genshin’s **Inventory → Artifacts** and select the item where you want to start. Then open **Acquire artifacts** in Genshin Lab.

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

The inventory can search for equipment combinations for the selected character. Changes are applied only after you confirm. Searches over large inventories are heuristic and do not guarantee the global optimum; consider Energy Recharge requirements and the model’s rotation assumptions too.

## 6. Update without losing your work

Open **Settings → Check for app updates** and follow the update flow. Let the app finish replacing the program. Data and archive updates have separate controls.

Keep your data folder. When sharing the app, send a release link rather than your personal inventory or configuration folders.

## Reporting a problem

Include app version, operating system, language, section and reproduction steps. For scanner issues, also specify Windows or X11/XWayland and whether capture, scrolling or recognition failed. Do not include passwords or personal inventories unless you intend to share them.

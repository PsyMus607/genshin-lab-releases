<div align="center">
<img src="https://raw.githubusercontent.com/PsyMus607/genshin-lab-releases/main/docs/images/paimon.png" width="64" alt="Paimon · Genshin Lab">
<p><strong>Personaggi, armi, manufatti e squadre. Il tuo laboratorio per Genshin.</strong></p>
<p><a href="https://github.com/PsyMus607/genshin-lab-releases#readme">Scopri l’app</a> · <a href="https://github.com/PsyMus607/genshin-lab-releases/blob/main/docs/GUIDA.it.md">Guida italiana</a> · <a href="https://github.com/PsyMus607/genshin-lab-releases/blob/main/README.en.md">English</a></p>
</div>

### Scarica per il tuo sistema

| Linux x86_64 | Windows 10 / 11 x64 |
| :---: | :---: |
| **[Scarica AppImage](https://github.com/PsyMus607/genshin-lab-releases/releases/download/v2.10.4/Genshin-Lab-2.10.4-x86_64.AppImage)** | **[Scarica installer .exe](https://github.com/PsyMus607/genshin-lab-releases/releases/download/v2.10.4/Genshin-Lab-2.10.4-x64-Setup.exe)** |

Ti basta **il file del tuo sistema**. Hai già l’app? **Impostazioni → Controlla aggiornamenti dell’app.**

### Cosa cambia

**La home conta tutti i manufatti importati e le schermate sono più leggibili fin dall’apertura.**

- Tutti i manufatti GOOD, inclusi i +0, nel conteggio della home aggiornato al ritorno; sei schede inventario e quattro squadre di esempio per riga su desktop.
- Aspetto e caratteri pronti all’apertura, barre opache uniformi; personaggi dai colori elementali più visibili e confronti beta ampi con Prima/Dopo distinti.
- Immagini di armi, aspetti e materiali complete nelle verifiche; scanner corretto sui bordi che generavano barre spurie, senza indovinare cifre.

**Build, squadre, inventario e impostazioni vengono conservati.**

<details>
<summary><strong>English · What’s new & how to update</strong></summary>

**Home counts every imported artifact, with clearer screens from the first paint.**

- Home counts all GOOD artifacts, including +0, and refreshes on return; six inventory cards and four sample teams per desktop row.
- Appearance and fonts ready on opening, with consistent opaque bars; stronger character element colors and wide beta comparisons with distinct Before/After panels.
- Weapon, appearance and material images verified complete; scanner crops the border that generated stray bars without guessing digits.

Update through **Settings → Check for app updates**. [English guide](https://github.com/PsyMus607/genshin-lab-releases/blob/main/docs/GUIDE.en.md).

</details>

<details>
<summary>Note complete, verifiche e file tecnici / Full release notes</summary>

Validation: 658 JavaScript tests and 148 Python tests passed. Browser checks cover all six section bars at 76px with a sidebar-matched opaque surface; six inventory columns and four sample-team columns on desktop; 375px weapon detail without horizontal overflow; loaded The Catch material icons; stronger elemental cards, full-width beta comparisons and shared fonts. A demo inventory with 72 raw GOOD records and zero usable pieces showed 72 on home. Stylesheets now occur in head, saved font/theme are present in the initial response, and direct team entry does not first expose the home hub. Italian and English screenshots were renewed with an isolated synthetic demo profile. Package and publication checks are recorded separately. Native Windows runtime and a new live game scan remain unverified.

Inventory and presentation: home totals include all artifacts from imported GOOD data, including +0, and refresh when returning home. The desktop layout targets six artifact preview cards and four sample-team cards per row with responsive reductions. Shared CSS, fonts and server-provided appearance preferences are preloaded for first paint. The opaque top bar is 76 pixels high and matches the sidebar. Character cards use stronger elemental colors and Clear filters is visibly colored. Beta has no extra outer page frame; revision/source grouping remains, and expanded comparisons span the content width. Before/After use explicit text labels as well as red/green panels with light-theme variants. The accepted home gradient and global application font remain the visual reference.

Private read-only weapon cache audit: 279 weapon records per language, with zero missing main icons, including 1-star, 2-star and 3-star weapons; 2,742 material-image usages with zero missing images; 140 elemental appearances with zero missing images; 658 unique icon files validated. These are counts of the audited records, usages, appearances and unique icons, not a claim that every cosmetic record has seven appearances. No private inventory was replaced by the audit. Missing source data or images must remain explicit rather than using another appearance as fallback. Downloading source records and images requires an explicit archive update under Settings → Updates; browsing saved details remains local.

Scanner: offline Tesseract.js replay confirmed that the diagnostic 11 edge can add a vertical bar after either an inactive marker or the active ATK 5.3% line. Preprocessing removes exactly two source pixels per verified side only for a full-width 1000px body crop whose three full-height columns match the measured opaque, monotone panel-edge profile. Otherwise the earlier guarded one-pixel behavior remains. No percentage crop, recoloring of glyphs, dictionary-number repair or fuzzy numeric substitution was introduced. Diagnostic 11 produced exact valid compact reads in 3/3 replays, with body OCR median 140.3ms versus about 502ms for the previous failed compact plus full fallback. Diagnostic 9 remained valid in 3/3 replays, and all 69 saved-card regressions remained valid. These are body OCR measurements on saved cards, excluding header, level, footer, transport and game input; they are not total-inventory timing estimates. The parser additionally allows a single separated bar only after a complete inactive marker; ambiguous active numeric text such as DEF+2] stays rejected. Negative tests cover invalid numbers, missing markers, repeated bars and gray glyphs near the edge. No additional OCR pass, game input or live scan was performed.

Data updates retain blocking progress and transactional cancellation: accepted cancellation waits for worker shutdown and staging cleanup, preserves previously activated data, and is unavailable after the commit boundary. Active progress and errors are not hidden by the five-second canceled-notice timer. A local status check does not start a new download. Saved builds, team variants, imported inventory and settings are preserved. Damage formulas are unchanged by this presentation work.

Native Windows runtime and live game behavior remain unverified. Structural checks, offline image replay and cross-build packaging do not substitute for native runtime or live game tests. Documentation screenshots and browser QA were completed on the isolated demo profile.

The app handles update.json and update.json.sig. You do not need to download them manually.

</details>

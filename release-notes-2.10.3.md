<div align="center">
<img src="https://raw.githubusercontent.com/PsyMus607/genshin-lab-releases/main/docs/images/paimon.png" width="64" alt="Paimon · Genshin Lab">
<p><strong>Personaggi, armi, manufatti e squadre. Il tuo laboratorio per Genshin.</strong></p>
<p><a href="https://github.com/PsyMus607/genshin-lab-releases#readme">Scopri l’app</a> · <a href="https://github.com/PsyMus607/genshin-lab-releases/blob/main/docs/GUIDA.it.md">Guida italiana</a> · <a href="https://github.com/PsyMus607/genshin-lab-releases/blob/main/README.en.md">English</a></p>
</div>

### Scarica per il tuo sistema

| Linux x86_64 | Windows 10 / 11 x64 |
| :---: | :---: |
| **[Scarica AppImage](https://github.com/PsyMus607/genshin-lab-releases/releases/download/v2.10.3/Genshin-Lab-2.10.3-x86_64.AppImage)** | **[Scarica installer .exe](https://github.com/PsyMus607/genshin-lab-releases/releases/download/v2.10.3/Genshin-Lab-2.10.3-x64-Setup.exe)** |

Ti basta **il file del tuo sistema**. Hai già l’app? **Impostazioni → Controlla aggiornamenti dell’app.**

### Cosa cambia

**Impostazioni nella barra laterale, armi più complete e ritaglio OCR corretto.**

- Impostazioni in basso a sinistra e aggiornamenti riuniti; Indietro solo nei dettagli, avvisi di annullamento con X e chiusura dopo 5 secondi.
- Armi con passivi R1–R5, materiali e storia; aspetti Stygian 4★/5★ distinti con sette varianti elementali.
- Il bordo della scheda non entra più nel ritaglio OCR: correzione offline di DIF 21 letto come 2], senza letture aggiuntive o valori inventati.

**Build, squadre, inventario e impostazioni vengono conservati.**

<details>
<summary><strong>English · What’s new & how to update</strong></summary>

**Sidebar Settings, richer weapon details and a corrected OCR crop.**

- Bottom-left Settings with updates in one section; Back only in details, and canceled notices with X and a five-second timeout.
- Weapon passives at R1–R5, materials and story; separate 4★/5★ Stygian skins with seven elemental appearances.
- The card border no longer enters the OCR crop: an offline fix for DEF 21 read as 2], without extra recognition or invented values.

Update through **Settings → Check for app updates**. [English guide](https://github.com/PsyMus607/genshin-lab-releases/blob/main/docs/GUIDE.en.md).

</details>

<details>
<summary>Note complete, verifiche e file tecnici / Full release notes</summary>

Validation: 615 JavaScript tests and 141 Python tests passed. Offline Tesseract.js replay reproduced diagnostic 9 three times before and after the crop correction. All 69 saved-card regressions and 20 synthetic bilingual substat cases retained valid results. On that single difficult card, body OCR median fell from 548.4 ms (compact plus failed full fallback) to 143.9 ms (compact only); header, level, footer, transport and game input are excluded from this measurement. No extra OCR passes are introduced. Browser QA covered selectable R1/R5 effects, loaded Stygian Anemo/Pyro images, separate 4-star/5-star records, global font preferences, bottom-left Settings, and a 375-pixel viewport without Settings overflow. Italian and English presentation screenshots were renewed on an isolated demo profile. Package and publication checks are recorded separately. Native Windows runtime and a new live game scan remain unverified.

Navigation and presentation: Settings is at the bottom left inside the persistent responsive sidebar. Inline Home controls are absent from the visible screens; hidden guarded close actions remain available to the sidebar so scanner/inventory cleanup cannot be bypassed. Visible Back is limited to character and weapon details. Settings preserves the underlying view, filters and scroll. Archive, beta, Yatta, component and program update controls are grouped in Settings → Updates; the signed native program updater retains its own behavior. Header typography follows the selected application font. Cancellation notices in archive and Settings have an X and a five-second lifetime; polling does not restart this lifetime, and active progress/errors cancel the notice timer. Queued close events are scoped to their original dialog and cannot remove or invalidate a newer one.

Weapon records: source-backed R1–R5 passive selection, ascension materials and story; 26 Stygian cosmetic entries retain separate 4-star and 5-star records and seven elemental appearances per skin (Anemo, Cryo, Dendro, Electro, Geo, Hydro, Pyro). Cosmetic records do not fabricate combat stats or refinements. A missing appearance image does not fall back to another appearance. These records and their image cache require explicit archive refresh from Settings; saved entries are read locally. Release dates remain source-backed, with undated entries ordered last.

Scanner: saved diagnostic evidence identified a card border inside the OCR crop as the cause of DEF 21 being read as 2]. The fix only adjusts cropping to exclude the border. It does not add OCR passes, retries or guessed-stat repair, relax parser validation, replace inventory, or initiate a live scan. The prior inactive/wrapped substat protections remain in effect. No claim of zero account risk or absence of sanctions is made.

Data updates retain blocking progress and transactional cancellation: accepted cancellation waits for worker shutdown and staging cleanup, preserves previously activated data, and is unavailable after the commit boundary. Connection failures keep the operation blocked rather than pretending it has ended. No pause/resume-download feature is promised.

Saved builds, team variants, imported inventory and settings are preserved. Exporting does not replace them. Damage formulas were not changed by the navigation/presentation work. No live game scan was performed for this release work. Native Windows runtime validation must be reported separately; structural packaging or a cross-build is not equivalent to a native runtime test.

The app handles update.json and update.json.sig. You do not need to download them manually.

</details>

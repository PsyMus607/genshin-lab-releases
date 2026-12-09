<div align="center">
<img src="https://raw.githubusercontent.com/PsyMus607/genshin-lab-releases/main/docs/images/paimon.png" width="64" alt="Paimon · Genshin Lab">
<p><strong>Personaggi, armi, manufatti e squadre. Il tuo laboratorio per Genshin.</strong></p>
<p><a href="https://github.com/PsyMus607/genshin-lab-releases#readme">Scopri l’app</a> · <a href="https://github.com/PsyMus607/genshin-lab-releases/blob/main/docs/GUIDA.it.md">Guida italiana</a> · <a href="https://github.com/PsyMus607/genshin-lab-releases/blob/main/README.en.md">English</a></p>
</div>

### Scarica per il tuo sistema

| Linux x86_64 | Windows 10 / 11 x64 |
| :---: | :---: |
| **[Scarica AppImage](https://github.com/PsyMus607/genshin-lab-releases/releases/download/v2.10.2/Genshin-Lab-2.10.2-x86_64.AppImage)** | **[Scarica installer .exe](https://github.com/PsyMus607/genshin-lab-releases/releases/download/v2.10.2/Genshin-Lab-2.10.2-x64-Setup.exe)** |

Ti basta **il file del tuo sistema**. Hai già l’app? **Impostazioni → Controlla aggiornamenti dell’app.**

### Cosa cambia

**Armi offline, navigazione coerente e aggiornamenti dati annullabili.**

- Barra laterale adattabile, filtri a icone e nuovo archivio armi con schede e ordinamenti.
- Archivio, catalogo e componenti mostrano avanzamento bloccante; Annulla attende la pulizia dei nuovi file temporanei.
- Scanner corretto sulle secondarie inattive a capo; squadre d’esempio, salvataggi, esportazioni e navigazione più chiari.

**Build, squadre, inventario e impostazioni vengono conservati.**

<details>
<summary><strong>English · What’s new & how to update</strong></summary>

**Offline weapons, consistent navigation and cancellable data updates.**

- Responsive sidebar, icon filters and a new weapon archive with details and sorting.
- Archive, catalog and component updates show blocking progress; Cancel waits for new temporary files to be cleaned up.
- Fixed wrapped inactive substats in the scanner; clearer sample teams, saved setups, exports and navigation.

Update through **Settings → Check for app updates**. [English guide](https://github.com/PsyMus607/genshin-lab-releases/blob/main/docs/GUIDE.en.md).

</details>

<details>
<summary>Note complete, verifiche e file tecnici / Full release notes</summary>

Validation: 586 JavaScript tests and 136 Python tests passed, including queued-dialog-close regressions, offline weapon records, transaction cancellation and rollback. Windows structural packaging checks passed. Browser checks cover sidebar navigation, Settings context, icon filters, weapon search/details, sample teams, saved home artwork and blocking cancellation. Screenshots were renewed in Italian and English using a separate demo profile and synthetic inventory. Package self-tests and publication are checked separately in the release log.

Changes: responsive persistent sidebar and consistent Home/Back navigation; top-right Settings preserves the underlying view; icon filters; offline weapon roster and detail API with source-backed stats, refinements, materials, local images and explicit missing release dates. Opening saved archive records performs local reads only. Explicit refresh includes weapon records.

Archive, beta, Yatta catalog and component updates share one blocking job surface and job identity. Cancellation is accepted before the commit boundary; the UI waits for running:false after worker join and staging cleanup. A 409 during committing is not displayed as a successful cancellation. Previous activated data remains intact after accepted cancellation. Status connection failures keep the surface blocked with retry/cancel controls. These data updates have no pause/resume-download promise. The native program updater remains a separate flow.

Scanner regression: the saved diagnostic 8 OCR is parsed offline; an explicit inactive marker on the immediately following line qualifies that substat before any active GOOD insertion. Orphan/repeated markers, impossible values and markers in the main header remain rejected. Bilingual stat types and realistic 4-star/5-star level cases are covered. This parser fix does not imply a new live scan or any guarantee against account sanctions.

Normal team entry restores saved configuration and per-team variants. Explicit sample-team entry suppresses ordinary autosave until a build is saved deliberately. Desktop exports use the application export folder; exporting does not replace saved inventory or builds. No damage formulas were changed by the presentation work.

No live game scan was performed and damage formulas were unchanged. Native Windows runtime validation remains unverified; a cross-build is not equivalent to a native test. The obsolete V1.5 program copy and its launchers were removed, preserving saved data and configuration.

The app handles update.json and update.json.sig. You do not need to download them manually.

</details>

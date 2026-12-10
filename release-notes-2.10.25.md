<div align="center">
<img src="https://raw.githubusercontent.com/PsyMus607/genshin-lab-releases/main/docs/images/paimon.png" width="64" alt="Paimon · Genshin Lab">
<p><strong>Personaggi, armi, manufatti e squadre. Il tuo laboratorio per Genshin.</strong></p>
<p><a href="https://github.com/PsyMus607/genshin-lab-releases#readme">Scopri l’app</a> · <a href="https://github.com/PsyMus607/genshin-lab-releases/blob/main/docs/GUIDA.it.md">Guida italiana</a> · <a href="https://github.com/PsyMus607/genshin-lab-releases/blob/main/README.en.md">English</a></p>
</div>

### Scarica per il tuo sistema

| Linux x86_64 | Windows 10 / 11 x64 |
| :---: | :---: |
| **[Scarica AppImage](https://github.com/PsyMus607/genshin-lab-releases/releases/download/v2.10.25/Genshin-Lab-2.10.25-x86_64.AppImage)** | **[Scarica installer .exe](https://github.com/PsyMus607/genshin-lab-releases/releases/download/v2.10.25/Genshin-Lab-2.10.25-x64-Setup.exe)** |

Ti basta **il file del tuo sistema**. Hai già l’app? **Impostazioni → Controlla aggiornamenti dell’app.**

### Cosa cambia

**Avvia scansione parte sempre dalla prima riga interamente visibile; Riprendi conserva il punto salvato.**

- Una nuova scansione seleziona il primo manufatto visibile, senza ereditare la selezione lasciata dalla sessione precedente.
- Il bordo della selezione viene verificato dopo il clic, con attesa limitata se è momentaneamente poco visibile.
- Ripresa, letture salvate e scorrimento adattivo conservati.

**Build, squadre, inventario e impostazioni vengono conservati.**

<details>
<summary><strong>English · What’s new & how to update</strong></summary>

**Start scan consistently begins at the first fully visible row; Resume keeps the saved checkpoint.**

- A new scan selects the first visible artifact instead of inheriting the selection left by the previous session.
- The selected border is verified after the click, allowing a bounded wait when it is temporarily faint.
- Resume, saved readings and adaptive scrolling are preserved.

Update through **Settings → Check for app updates**. [English guide](https://github.com/PsyMus607/genshin-lab-releases/blob/main/docs/GUIDE.en.md).

</details>

<details>
<summary>Note complete, verifiche e file tecnici / Full release notes</summary>

New automatic scans now target row 0 / column 0 of the freshly detected fully visible grid, instead of requiring a single pre-click observation of the previously selected card. Existing post-click unique selection/alignment verification and its bounded retries are retained; failure still pauses before OCR or advancing. Explicit Resume still uses the validated saved cursor. Supplied diagnostic grid images replayed locally: both had zero initial selection candidates, reproduced the live 1920×1080 8×4 grid, and the corrected automatic path selected its first cell. No host/game input was emitted by replay/tests; user media and OCR text were not published. Focused start/traversal/session/stop/resume/live-grid tests: 37 passed; vision/controller/lease/stop-watch tests: 87 passed. Manual scan remains based on the selected item. Existing standalone selection detector thresholds were not relaxed. Full live-game scan has not been run as part of this verification. Help and scope hints updated in Italian and English; primary controls and layout unchanged.

The app handles update.json and update.json.sig. You do not need to download them manually.

</details>

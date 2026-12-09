<div align="center">
<img src="https://raw.githubusercontent.com/PsyMus607/genshin-lab-releases/main/docs/images/paimon.png" width="64" alt="Paimon · Genshin Lab">
<p><strong>Personaggi, armi, manufatti e squadre. Il tuo laboratorio per Genshin.</strong></p>
<p><a href="https://github.com/PsyMus607/genshin-lab-releases#readme">Scopri l’app</a> · <a href="https://github.com/PsyMus607/genshin-lab-releases/blob/main/docs/GUIDA.it.md">Guida italiana</a> · <a href="https://github.com/PsyMus607/genshin-lab-releases/blob/main/README.en.md">English</a></p>
</div>

### Scarica per il tuo sistema

| Linux x86_64 | Windows 10 / 11 x64 |
| :---: | :---: |
| **[Scarica AppImage](https://github.com/PsyMus607/genshin-lab-releases/releases/download/v2.10.8/Genshin-Lab-2.10.8-x86_64.AppImage)** | **[Scarica installer .exe](https://github.com/PsyMus607/genshin-lab-releases/releases/download/v2.10.8/Genshin-Lab-2.10.8-x64-Setup.exe)** |

Ti basta **il file del tuo sistema**. Hai già l’app? **Impostazioni → Controlla aggiornamenti dell’app.**

### Cosa cambia

**Valori degli effetti in verde su ogni affinamento; nei confronti beta, solo le parole cambiate in blu.**

- Percentuali, durate e quantità degli effetti delle armi evidenziate in verde, da R1 a R5 dove disponibili.
- Confronto preciso anche nei testi lunghi: le parti invariate restano neutre, senza colorare intere frasi.
- Verificati direzione, passi, ordine e ripetizioni della rotella: nessun comando eliminato.

**Build, squadre, inventario e impostazioni vengono conservati.**

<details>
<summary><strong>English · What’s new & how to update</strong></summary>

**Green effect values at every refinement; beta comparisons highlight only changed words in blue.**

- Weapon effect percentages, durations and quantities highlighted in green, from R1 to R5 where available.
- Accurate comparisons even in long passages: unchanged text stays neutral without entire-sentence highlights.
- Wheel direction, steps, order and repeated commands verified: no scrolling commands removed.

Update through **Settings → Check for app updates**. [English guide](https://github.com/PsyMus607/genshin-lab-releases/blob/main/docs/GUIDE.en.md).

</details>

<details>
<summary>Note complete, verifiche e file tecnici / Full release notes</summary>

Presentation fixes only; scanner production code is unchanged from 2.10.7. Weapon descriptions highlight numeric values in green at all available refinements, preserving source text and escaping markup. Percentages, decimals, durations, signed values and thousands separators are covered.

The previous beta word comparison switched to one marked block above a matrix-size threshold, which incorrectly colored unchanged phrases in long stories. Replaced with exact Myers token edits and neutral panels. Changed words on both sides are blue. Edit depth and work are bounded; pathological inputs are left unmarked with an explicit notice rather than approximated. Regression includes the cached Nahida story, unchanged Akasha paragraph, sparse edits in 3,000 repeated sentences, Italian, punctuation, numeric changes, XSS and budget exhaustion. Independent review additionally verified 20,000 random pairs against a reference edit-distance implementation.

Scanner audit added tests only. A mixed sequence [1,-2,3,-8,8,1,1] emits exactly the corresponding signed wheel events and one SYN per command, in order, preserving identical repeated commands. STOP blocks later input and errors are not replayed. Native wheel waits remain 1 second for initial registration, then 100 ms per command plus the unchanged 450 ms UI stabilization and capture/processing. No live game performance or instantaneous scrolling claim is made.

Validation: 695 JavaScript tests and 165 Python tests passed. Browser checks verified green R1/R5 values (including 16% and 20%) in Italian and English, blue changed words in the Nahida story, and unchanged prose remaining unmarked. Weapon and beta screenshots refreshed in both languages in a separate preview configuration. No real-game input was sent. Native Windows and live Linux game scanning remain unverified. Inventory, builds, teams, settings and calculation formulas are preserved. Package manifests, self-test and publication are checked separately.

The app handles update.json and update.json.sig. You do not need to download them manually.

</details>

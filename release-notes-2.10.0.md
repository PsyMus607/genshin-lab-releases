<div align="center">
<img src="https://raw.githubusercontent.com/PsyMus607/genshin-lab-releases/main/docs/images/paimon.png" width="64" alt="Paimon · Genshin Lab">
<p><strong>Personaggi, manufatti e squadre. Il tuo laboratorio per Genshin.</strong></p>
<p><a href="https://github.com/PsyMus607/genshin-lab-releases#readme">Scopri l’app</a> · <a href="https://github.com/PsyMus607/genshin-lab-releases/blob/main/docs/GUIDA.it.md">Guida italiana</a> · <a href="https://github.com/PsyMus607/genshin-lab-releases/blob/main/README.en.md">English</a></p>
</div>

### Scarica per il tuo sistema

| Linux x86_64 | Windows 10 / 11 x64 |
| :---: | :---: |
| **[Scarica AppImage](https://github.com/PsyMus607/genshin-lab-releases/releases/download/v2.10.0/Genshin-Lab-2.10.0-x86_64.AppImage)** | **[Scarica installer .exe](https://github.com/PsyMus607/genshin-lab-releases/releases/download/v2.10.0/Genshin-Lab-2.10.0-x64-Setup.exe)** |

Ti basta **il file del tuo sistema**. Hai già l’app? **Impostazioni → Controlla aggiornamenti dell’app.**

### Cosa cambia

**Un laboratorio più chiaro, personale e continuo.**

- Nuova home e cinque sezioni coordinate: sfumature, colori degli elementi e icone animate.
- Tre caratteri selezionabili per tutta l’app, archivio ordinabile per uscita e inventario a scorrimento continuo.
- Migliorata la lettura del valore principale nello scanner; formule di danno e salvataggi conservati.

**Build, squadre, inventario e impostazioni vengono conservati.**

<details>
<summary><strong>English · What’s new & how to update</strong></summary>

**A clearer, more personal laboratory with continuous browsing.**

- A new home and five coordinated sections: gradients, element colors and animated icons.
- Three app-wide fonts, release-date sorting and an inventory that loads as you scroll.
- Improved scanner main-stat recognition; damage formulas and saved data are preserved.

Update through **Settings → Check for app updates**. [English guide](https://github.com/PsyMus607/genshin-lab-releases/blob/main/docs/GUIDE.en.md).

</details>

<details>
<summary>Note complete, verifiche e file tecnici / Full release notes</summary>

417 JavaScript tests passed. Continuous inventory tested through all 666 entries without duplicates, including filter resets. All 150 stable archive entries have release-date metadata, including Traveler forms. Main-stat OCR regression reproduced offline on a saved diagnostic and corrected numeric crop reads 7.0% instead of 1.0%. Existing damage-calculation modules unchanged; rendered Skirk damage, DPS and rotation time matched before/after the presentation change. No live game scanning performed. Public screenshots use a separate demonstration profile and synthetic artifact data. Windows is cross-built and structurally checked; native Windows validation remains unverified.

The app handles update.json and update.json.sig. You do not need to download them manually.

</details>

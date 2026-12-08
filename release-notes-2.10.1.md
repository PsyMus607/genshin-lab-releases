<div align="center">
<img src="https://raw.githubusercontent.com/PsyMus607/genshin-lab-releases/main/docs/images/paimon.png" width="64" alt="Paimon · Genshin Lab">
<p><strong>Personaggi, manufatti e squadre. Il tuo laboratorio per Genshin.</strong></p>
<p><a href="https://github.com/PsyMus607/genshin-lab-releases#readme">Scopri l’app</a> · <a href="https://github.com/PsyMus607/genshin-lab-releases/blob/main/docs/GUIDA.it.md">Guida italiana</a> · <a href="https://github.com/PsyMus607/genshin-lab-releases/blob/main/README.en.md">English</a></p>
</div>

### Scarica per il tuo sistema

| Linux x86_64 | Windows 10 / 11 x64 |
| :---: | :---: |
| **[Scarica AppImage](https://github.com/PsyMus607/genshin-lab-releases/releases/download/v2.10.1/Genshin-Lab-2.10.1-x86_64.AppImage)** | **[Scarica installer .exe](https://github.com/PsyMus607/genshin-lab-releases/releases/download/v2.10.1/Genshin-Lab-2.10.1-x64-Setup.exe)** |

Ti basta **il file del tuo sistema**. Hai già l’app? **Impostazioni → Controlla aggiornamenti dell’app.**

### Cosa cambia

**Scanner corretto sui manufatti «New» e navigazione più diretta.**

- Lo scanner riconosce il bordo coperto dalla targhetta New; diagnostica con immagine della griglia e controlli sulle selezioni ambigue.
- Personaggi in evidenza personalizzabili e accesso diretto dalla home alle schede e ai confronti beta.
- Lingua solo nelle Impostazioni, ritorno alla home più chiaro e anteprima degli abiti nella sezione Camerino.

**Build, squadre, inventario e impostazioni vengono conservati.**

<details>
<summary><strong>English · What’s new & how to update</strong></summary>

**Fixed selection of “New” artifacts and more direct navigation.**

- The scanner recognizes borders overlapped by New labels; diagnostics include the grid image while ambiguous selections remain rejected.
- Customizable featured characters and direct home links to character profiles and beta comparisons.
- Language selection lives in Settings; clearer home navigation and outfit previews inside the Dressing room.

Update through **Settings → Check for app updates**. [English guide](https://github.com/PsyMus607/genshin-lab-releases/blob/main/docs/GUIDE.en.md).

</details>

<details>
<summary>Note complete, verifiche e file tecnici / Full release notes</summary>

446 JavaScript tests passed. Real user screenshot reproduced failure before the fix (zero selected candidates); the fixed detector uniquely identifies row 0, column 6. The New label obscures about half the top edge; recognition requires positively observed gold pixels above that edge, the visible white segment and three stronger remaining borders. Tests retain rejection of ambiguous selections, missing borders and gold artwork below a missing edge, plus 1080p/1440p/4K coverage. Diagnostic evidence now includes the inventory grid from the existing failed capture, geometry and per-edge scores; stale candidates and disabled export before the first OCR were corrected. Character navigation skips catalog rendering, beta links expand their matching comparison, and outfit selection only affects the lower Dressing room preview. No damage formulas were changed. No live game scan was performed. Screenshots use a separate demo profile and synthetic artifact data. Linux package self-test passed. Windows is cross-built and structurally verified; native Windows validation remains unverified.

The app handles update.json and update.json.sig. You do not need to download them manually.

</details>

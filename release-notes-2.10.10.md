<div align="center">
<img src="https://raw.githubusercontent.com/PsyMus607/genshin-lab-releases/main/docs/images/paimon.png" width="64" alt="Paimon · Genshin Lab">
<p><strong>Personaggi, armi, manufatti e squadre. Il tuo laboratorio per Genshin.</strong></p>
<p><a href="https://github.com/PsyMus607/genshin-lab-releases#readme">Scopri l’app</a> · <a href="https://github.com/PsyMus607/genshin-lab-releases/blob/main/docs/GUIDA.it.md">Guida italiana</a> · <a href="https://github.com/PsyMus607/genshin-lab-releases/blob/main/README.en.md">English</a></p>
</div>

### Scarica per il tuo sistema

| Linux x86_64 | Windows 10 / 11 x64 |
| :---: | :---: |
| **[Scarica AppImage](https://github.com/PsyMus607/genshin-lab-releases/releases/download/v2.10.10/Genshin-Lab-2.10.10-x86_64.AppImage)** | **[Scarica installer .exe](https://github.com/PsyMus607/genshin-lab-releases/releases/download/v2.10.10/Genshin-Lab-2.10.10-x64-Setup.exe)** |

Ti basta **il file del tuo sistema**. Hai già l’app? **Impostazioni → Controlla aggiornamenti dell’app.**

### Cosa cambia

**Personaggi e armi mantengono sei schede per riga sul desktop, anche scorrendo.**

- Cataloghi a tutta larghezza con margini laterali costanti e filtri a sinistra durante lo scorrimento.
- Nuovi pulsanti 1 ★–5 ★ sotto i tipi di arma, sincronizzati con il filtro rarità.
- Schede più compatte quando compare la colonna dei filtri; vista adattata su schermi piccoli.

**Build, squadre, inventario e impostazioni vengono conservati.**

<details>
<summary><strong>English · What’s new & how to update</strong></summary>

**Characters and weapons keep six cards per desktop row, including while scrolling.**

- Full-width catalogs with consistent side margins and filters on the left while scrolling.
- New 1 ★–5 ★ buttons below weapon types, synchronized with the rarity selector.
- Cards become more compact beside the filter rail; small screens retain a responsive layout.

Update through **Settings → Check for app updates**. [English guide](https://github.com/PsyMus607/genshin-lab-releases/blob/main/docs/GUIDE.en.md).

</details>

<details>
<summary>Note complete, verifiche e file tecnici / Full release notes</summary>

Desktop roster layout fixes only: shared full-width catalog main, explicit six-column grids from 1100px, responsive square portraits, synchronized weapon rarity buttons. Browser regression reproduced the original scroll reflow before the fix. Verified at 1280/1440/1920px, top/scroll/return, 900/420px responsiveness, rarity toggle/dropdown/reset; Italian and English served UI. 56 focused Node tests passed. No catalog/game data, builds, inventory or preferences changed. Windows visual behavior verified through shared browser code; native Windows launch was not tested.

The app handles update.json and update.json.sig. You do not need to download them manually.

</details>

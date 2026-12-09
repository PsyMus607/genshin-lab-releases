<div align="center">
<img src="https://raw.githubusercontent.com/PsyMus607/genshin-lab-releases/main/docs/images/paimon.png" width="64" alt="Paimon · Genshin Lab">
<p><strong>Personaggi, armi, manufatti e squadre. Il tuo laboratorio per Genshin.</strong></p>
<p><a href="https://github.com/PsyMus607/genshin-lab-releases#readme">Scopri l’app</a> · <a href="https://github.com/PsyMus607/genshin-lab-releases/blob/main/docs/GUIDA.it.md">Guida italiana</a> · <a href="https://github.com/PsyMus607/genshin-lab-releases/blob/main/README.en.md">English</a></p>
</div>

### Scarica per il tuo sistema

| Linux x86_64 | Windows 10 / 11 x64 |
| :---: | :---: |
| **[Scarica AppImage](https://github.com/PsyMus607/genshin-lab-releases/releases/download/v2.10.6/Genshin-Lab-2.10.6-x86_64.AppImage)** | **[Scarica installer .exe](https://github.com/PsyMus607/genshin-lab-releases/releases/download/v2.10.6/Genshin-Lab-2.10.6-x64-Setup.exe)** |

Ti basta **il file del tuo sistema**. Hai già l’app? **Impostazioni → Controlla aggiornamenti dell’app.**

### Cosa cambia

**Filtri di Personaggi e Armi riordinati, disponibili anche durante lo scorrimento.**

- Comandi allineati e icone separate per elementi e tipi di arma.
- Filtri in una colonna dedicata quando scorri oltre i comandi, senza coprire il catalogo.
- Carte dai colori più delicati, simboli elementali evidenti e righe della tabella più riconoscibili.

**Build, squadre, inventario e impostazioni vengono conservati.**

<details>
<summary><strong>English · What’s new & how to update</strong></summary>

**Character and weapon filters reorganized and available while scrolling.**

- Aligned controls and separate element and weapon-type icons.
- Filters move into a dedicated column after scrolling past them, without covering the catalog.
- Subtle card backgrounds, clearer elemental symbols and more recognizable table rows.

Update through **Settings → Check for app updates**. [English guide](https://github.com/PsyMus607/genshin-lab-releases/blob/main/docs/GUIDE.en.md).

</details>

<details>
<summary>Note complete, verifiche e file tecnici / Full release notes</summary>

UI-only archive adjustments. Character and weapon rosters use a single live filter form that moves into a reserved 205px content rail after the original toolbar passes the fixed header. Docking is disabled below 1000px of content width. Dropdowns and icon controls remain synchronized. Reparenting preserves keyboard focus and the text selection without scrolling. Navigation and detail return restore filter state; docking listeners are disposed on close and page changes. Header intros use a middle dot; detail pages keep their section title. Card backgrounds return to the previous subtle treatment while elemental symbols and table rows use clearer colors.

Includes the 2.10.5 packaged weapon skin image fallback. Scanner behavior, artifact data, calculation formulas, personal inventory, saved teams and settings remain unchanged.

Validation: 669 JavaScript tests and 152 Python tests passed. Browser checks covered Characters and Weapons, dropdown/icon synchronization, a reserved dock without content/sidebar overlap, the responsive horizontal fallback at 1100px and 700px, detail navigation, table colors and keyboard focus across docking. Character and weapon roster screenshots were renewed in Italian and English using a separate preview configuration. Native Windows runtime remains unverified; no live game scan was performed. Package and publication checks are performed separately.

The app handles update.json and update.json.sig. You do not need to download them manually.

</details>

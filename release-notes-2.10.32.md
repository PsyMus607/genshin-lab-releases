<div align="center">
<img src="https://raw.githubusercontent.com/PsyMus607/genshin-lab-releases/main/docs/images/paimon.png" width="64" alt="Paimon · Genshin Lab">
<p><strong>Personaggi, armi, manufatti e squadre. Il tuo laboratorio per Genshin.</strong></p>
<p><a href="https://github.com/PsyMus607/genshin-lab-releases#readme">Scopri l’app</a> · <a href="https://github.com/PsyMus607/genshin-lab-releases/blob/main/docs/GUIDA.it.md">Guida italiana</a> · <a href="https://github.com/PsyMus607/genshin-lab-releases/blob/main/README.en.md">English</a></p>
</div>

### Scarica per il tuo sistema

| Linux x86_64 | Windows 10 / 11 x64 |
| :---: | :---: |
| **[Scarica AppImage](https://github.com/PsyMus607/genshin-lab-releases/releases/download/v2.10.32/Genshin-Lab-2.10.32-x86_64.AppImage)** | **[Scarica installer .exe](https://github.com/PsyMus607/genshin-lab-releases/releases/download/v2.10.32/Genshin-Lab-2.10.32-x64-Setup.exe)** |

Ti basta **il file del tuo sistema**. Hai già l’app? **Impostazioni → Controlla aggiornamenti dell’app.**

### Cosa cambia

Teyvat Analytics riunisce ricerca, illustrazione panoramica e schede collegate, con icone finalmente centrate.

- Sei icone centrate sotto la ricerca, senza lo spazio vuoto della vecchia voce Personaggi.
- Illustrazione panoramica pulita e nuove icone a tema; Story conserva il suo simbolo.
- Precaricamento all’avvio e schede Personaggi/Armi collegate tra Dati e build e Storia e lore.

**Build, squadre, inventario e impostazioni vengono conservati.**

<details>
<summary><strong>English · What’s new & how to update</strong></summary>

Teyvat Analytics brings together search, panoramic artwork and linked details, with properly centered icons.

- Six icons centered below search, without the empty space left by the former Characters entry.
- Clean panoramic artwork and new themed icons; Story keeps its original symbol.
- Startup preload and linked Characters/Weapons details for Data & builds and Story & lore.

Update through **Settings → Check for app updates**. [English guide](https://github.com/PsyMus607/genshin-lab-releases/blob/main/docs/GUIDE.en.md).

</details>

<details>
<summary>Note complete, verifiche e file tecnici / Full release notes</summary>

The hidden Characters hero list item is removed from layout, not only its anchor. Navigation matches the central search width and wraps on narrow displays. Real rendered geometry checked at 1100, 690 and 430 pixels, no horizontal overflow; original Story artwork retained. Hidden preload and persistent isolated sandbox cache, no Node or local-file APIs in the remote page. Current clean decorative 7.2 artwork is derived from official artwork; future releases require qualified artwork, with an explicit pending state otherwise. Entity matching uses exact verified source names, with unsupported entries identified explicitly. Native Linux integration tested; Windows installer built but not exercised on Windows. Public screenshots use actual host and child WebContents captures at their recorded bounds. Personal inventory, scans, builds, teams and preferences are preserved.

The app handles update.json and update.json.sig. You do not need to download them manually.

</details>

<div align="center">
<img src="https://raw.githubusercontent.com/PsyMus607/genshin-lab-releases/main/docs/images/paimon.png" width="64" alt="Paimon · Genshin Lab">
<p><strong>Personaggi, armi, manufatti e squadre. Il tuo laboratorio per Genshin.</strong></p>
<p><a href="https://github.com/PsyMus607/genshin-lab-releases#readme">Scopri l’app</a> · <a href="https://github.com/PsyMus607/genshin-lab-releases/blob/main/docs/GUIDA.it.md">Guida italiana</a> · <a href="https://github.com/PsyMus607/genshin-lab-releases/blob/main/README.en.md">English</a></p>
</div>

### Scarica per il tuo sistema

| Linux x86_64 | Windows 10 / 11 x64 |
| :---: | :---: |
| **[Scarica AppImage](https://github.com/PsyMus607/genshin-lab-releases/releases/download/v2.10.5/Genshin-Lab-2.10.5-x86_64.AppImage)** | **[Scarica installer .exe](https://github.com/PsyMus607/genshin-lab-releases/releases/download/v2.10.5/Genshin-Lab-2.10.5-x64-Setup.exe)** |

Ti basta **il file del tuo sistema**. Hai già l’app? **Impostazioni → Controlla aggiornamenti dell’app.**

### Cosa cambia

**Corrette le immagini delle skin delle armi, anche quando manca la cache scaricata.**

- Incluse nell’app 146 immagini: tutte le 26 skin attuali e le loro 140 varianti elementali.
- Immagine principale e varianti restano disponibili offline, anche con una cache mancante o danneggiata.
- Versioni 4★ e 5★ mantenute separate; nessuna modifica a scanner, calcoli o impaginazione.

**Build, squadre, inventario e impostazioni vengono conservati.**

<details>
<summary><strong>English · What’s new & how to update</strong></summary>

**Weapon skin images now work even when the downloaded cache is missing.**

- 146 images included in the app: all 26 current skins and their 140 elemental appearances.
- Main artwork and variants remain available offline, including with a missing or damaged image cache.
- Separate 4★ and 5★ versions retained; no scanner, calculation or layout changes.

Update through **Settings → Check for app updates**. [English guide](https://github.com/PsyMus607/genshin-lab-releases/blob/main/docs/GUIDE.en.md).

</details>

<details>
<summary>Note complete, verifiche e file tecnici / Full release notes</summary>

Scope: weapon skin image delivery only. The previous checks used a private populated image cache; the real local installation had 26 skin records and no main skin images. The 146 missing source-backed PNGs were restored to the actual asset directory through a transaction. No personal JSON file, inventory, build, team, setting, scanner behavior, damage formula or layout was changed.

The package now contains 146 verified PNGs referenced by a manifest of icon identities, filenames, source URLs and SHA-256 digests. A missing or invalid downloaded skin image falls back to the matching packaged image. Only the exact local weapon-skins path and a 32-character hexadecimal PNG filename are accepted by the renderer. No skin is aliased by name to another weapon or to another element. Both 4-star and 5-star records remain separate. Existing valid downloads remain preferred.

Validation: 659 JavaScript tests and 152 Python tests passed. The full catalog audit found all 26 skin main images and all 140 elemental appearances present in both languages in the real installation. A second audit with no downloaded image cache resolved every skin and variant from the bundle. Browser checks loaded the real installation’s 5-star Serpent Devourer Sublimation Pyro artwork and the 4-star Cryo version from the bundle with an empty image cache. Weapon screenshots were renewed in English and Italian without changing personal language settings. Package manifests and publication are checked separately. Native Windows runtime remains unverified. No live game scan was performed.


The app handles update.json and update.json.sig. You do not need to download them manually.

</details>

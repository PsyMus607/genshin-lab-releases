<div align="center">
<img src="https://raw.githubusercontent.com/PsyMus607/genshin-lab-releases/main/docs/images/paimon.png" width="64" alt="Paimon · Genshin Lab">
<p><strong>Personaggi, armi, manufatti e squadre. Il tuo laboratorio per Genshin.</strong></p>
<p><a href="https://github.com/PsyMus607/genshin-lab-releases#readme">Scopri l’app</a> · <a href="https://github.com/PsyMus607/genshin-lab-releases/blob/main/docs/GUIDA.it.md">Guida italiana</a> · <a href="https://github.com/PsyMus607/genshin-lab-releases/blob/main/README.en.md">English</a></p>
</div>

### Scarica per il tuo sistema

| Linux x86_64 | Windows 10 / 11 x64 |
| :---: | :---: |
| **[Scarica AppImage](https://github.com/PsyMus607/genshin-lab-releases/releases/download/v2.10.26/Genshin-Lab-2.10.26-x86_64.AppImage)** | **[Scarica installer .exe](https://github.com/PsyMus607/genshin-lab-releases/releases/download/v2.10.26/Genshin-Lab-2.10.26-x64-Setup.exe)** |

Ti basta **il file del tuo sistema**. Hai già l’app? **Impostazioni → Controlla aggiornamenti dell’app.**

### Cosa cambia

**Un nome equipaggiato letto male viene riletto dal suo ritaglio, prima di interrompere la scansione.**

- Rilettura locale della sola dicitura del personaggio quando il nome non è riconosciuto.
- Nessuna correzione a intuito: serve una corrispondenza esatta con i personaggi del catalogo.
- Statistiche, conferma della selezione, arresto e letture già salvate restano protetti.

**Build, squadre, inventario e impostazioni vengono conservati.**

<details>
<summary><strong>English · What’s new & how to update</strong></summary>

**An unreadable equipped-character name gets a targeted optical reread before the scan pauses.**

- Local OCR rereads only the equipped-character footer when its name is unknown.
- No spelling guesses: the new optical reading must match a catalog character exactly.
- Artifact stats, selection verification, Stop and saved readings remain protected.

Update through **Settings → Check for app updates**. [English guide](https://github.com/PsyMus607/genshin-lab-releases/blob/main/docs/GUIDE.en.md).

</details>

<details>
<summary>Note complete, verifiche e file tecnici / Full release notes</summary>

Adds a single targeted equipped-footer OCR fallback (existing detected footer rectangle, grayscale threshold 170, single-line PSM 7). It activates for UNKNOWN_EQUIPPED_CHARACTER and replaces only one explicit equipment line; absent, multiple or contaminated footer lines remain rejected. The original source footer is cloned, and all other card text is retained and validated through the unchanged exact parser. No fuzzy name aliases, inventory-owner inference or numeric repair was added. Owner-only errors avoid an unrelated full-body OCR retry. Saved supplied diagnostic replayed locally with installed Tesseract eng+ita: original color footer produced an unknown name, dedicated contrast reread produced the exact canonical name; all four substats, main stat, rarity and level passed unchanged. User media/text stayed local. Tests: 144 focused parser/fallback tests and 34 integration/start/stop/traversal tests passed (overlapping suites; not a distinct total). Cancellation, unknown/ambiguous/multiline footer and invalid numeric cases remain denied. No game input or whole-inventory scan was performed. No visual UI changes; existing bilingual screenshots remain applicable.

The app handles update.json and update.json.sig. You do not need to download them manually.

</details>

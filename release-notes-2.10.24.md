<div align="center">
<img src="https://raw.githubusercontent.com/PsyMus607/genshin-lab-releases/main/docs/images/paimon.png" width="64" alt="Paimon · Genshin Lab">
<p><strong>Personaggi, armi, manufatti e squadre. Il tuo laboratorio per Genshin.</strong></p>
<p><a href="https://github.com/PsyMus607/genshin-lab-releases#readme">Scopri l’app</a> · <a href="https://github.com/PsyMus607/genshin-lab-releases/blob/main/docs/GUIDA.it.md">Guida italiana</a> · <a href="https://github.com/PsyMus607/genshin-lab-releases/blob/main/README.en.md">English</a></p>
</div>

### Scarica per il tuo sistema

| Linux x86_64 | Windows 10 / 11 x64 |
| :---: | :---: |
| **[Scarica AppImage](https://github.com/PsyMus607/genshin-lab-releases/releases/download/v2.10.24/Genshin-Lab-2.10.24-x86_64.AppImage)** | **[Scarica installer .exe](https://github.com/PsyMus607/genshin-lab-releases/releases/download/v2.10.24/Genshin-Lab-2.10.24-x64-Setup.exe)** |

Ti basta **il file del tuo sistema**. Hai già l’app? **Impostazioni → Controlla aggiornamenti dell’app.**

### Cosa cambia

**Lo scanner scende alla riga successiva con meno attese e verifiche ripetute.**

- Dopo uno scatto di misura, raggruppa automaticamente gli scatti di rotella in base allo spostamento osservato.
- Mantiene la sovrapposizione della griglia e si ferma se rischia di oltrepassare una riga non letta.
- Arresto, controlli della selezione, salvataggio e ripresa restano disponibili.

**Build, squadre, inventario e impostazioni vengono conservati.**

<details>
<summary><strong>English · What’s new & how to update</strong></summary>

**The scanner reaches the next artifact row with fewer repeated waits and captures.**

- After a single-step probe, wheel steps are batched automatically using confirmed visual displacement.
- Keeps grid overlap and pauses if scrolling passes an unread row.
- Stop controls, selection checks, saved readings and resume remain available.

Update through **Settings → Check for app updates**. [English guide](https://github.com/PsyMus607/genshin-lab-releases/blob/main/docs/GUIDE.en.md).

</details>

<details>
<summary>Note complete, verifiche e file tecnici / Full release notes</summary>

Scanner traversal performance: calibrated wheel batches use the largest confirmed pixels-per-step, one-row distance budget, 25% prediction margin, half the remaining unread-row visibility margin and the existing native 1–8-step bound. First/unknown motion remains a single-step probe. An excessive observed displacement invalidates the checkpoint and pauses before skipping unread rows. Alignment ambiguity, stationary-motion rules, native focus/lease/input guards and OCR selection verification are preserved. Tests: 28 session/traversal/speed tests, 32 controller/stop/resume/worker tests and 9 offline native wheel tests passed. Real automatic traversal exercised with pixel-signature matching over synthetic motion and verified every position exactly once. No game input was emitted by these tests. End-to-end speed in the user’s running game has not been measured. No visual UI changes; existing bilingual screenshots remain applicable.

The app handles update.json and update.json.sig. You do not need to download them manually.

</details>

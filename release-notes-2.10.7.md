<div align="center">
<img src="https://raw.githubusercontent.com/PsyMus607/genshin-lab-releases/main/docs/images/paimon.png" width="64" alt="Paimon · Genshin Lab">
<p><strong>Personaggi, armi, manufatti e squadre. Il tuo laboratorio per Genshin.</strong></p>
<p><a href="https://github.com/PsyMus607/genshin-lab-releases#readme">Scopri l’app</a> · <a href="https://github.com/PsyMus607/genshin-lab-releases/blob/main/docs/GUIDA.it.md">Guida italiana</a> · <a href="https://github.com/PsyMus607/genshin-lab-releases/blob/main/README.en.md">English</a></p>
</div>

### Scarica per il tuo sistema

| Linux x86_64 | Windows 10 / 11 x64 |
| :---: | :---: |
| **[Scarica AppImage](https://github.com/PsyMus607/genshin-lab-releases/releases/download/v2.10.7/Genshin-Lab-2.10.7-x86_64.AppImage)** | **[Scarica installer .exe](https://github.com/PsyMus607/genshin-lab-releases/releases/download/v2.10.7/Genshin-Lab-2.10.7-x64-Setup.exe)** |

Ti basta **il file del tuo sistema**. Hai già l’app? **Impostazioni → Controlla aggiornamenti dell’app.**

### Cosa cambia

**Armi e materiali disponibili offline, confronti beta leggibili e meno attese nello scorrimento Linux.**

- Completate immagini e schede delle armi, incluse 1★–3★ e materiali di ascensione; rarità con i colori corretti.
- Home mostrata dopo il ripristino iniziale; filtri vicini ai bordi e parole cambiate evidenziate nei confronti beta.
- La rotella Linux riutilizza il dispositivo durante la scansione, mantenendo Stop e controlli di sicurezza.

**Build, squadre, inventario e impostazioni vengono conservati.**

<details>
<summary><strong>English · What’s new & how to update</strong></summary>

**Offline weapons and materials, readable beta comparisons and less Linux wheel overhead.**

- Completed weapon artwork and details, including 1★–3★ and ascension materials, with correct rarity colors.
- Home appears after initialization; edge-aligned filters and changed words highlighted in beta comparisons.
- Linux wheel input reuses its device during a scan while retaining Stop and safety checks.

Update through **Settings → Check for app updates**. [English guide](https://github.com/PsyMus607/genshin-lab-releases/blob/main/docs/GUIDE.en.md).

</details>

<details>
<summary>Note complete, verifiche e file tecnici / Full release notes</summary>

Root causes and fixes: the initial HTML exposed the provisional home before deferred modules restored language, sidebar, selected character and artwork. Home now uses one startup view until initialization, font readiness and essential image loading finish; an explicit reload state handles a bounded startup failure. A failed hero image waits for its fallback. Catalog docking no longer retains the centered 1100px main container: it reserves a left rail 12px from the global sidebar/header and removes the separate dark panel. Stable/Beta selectors were removed; beta profiles remain accessible from Beta changes. Beta comparisons escape original text and highlight changed word spans, with bounded diff work and long text open by default.

The real weapon installation used yatta.json but lacked optional source files for low-rarity weapons and some material images. Added a reproducible Yatta-backed portable catalog: 279 records in Italian and English, 512 regular weapon/material PNGs, preserving the previous 146 skin PNGs. All 558 localized records were checked with the optional source cache absent. Main images, positive base ATK, source refinement ranks and available materials verified. All 658 PNGs passed SHA-256, CRC/IDAT and external decoding checks. Source exceptions retained: Sword of Descension, Kagotsurube Isshin and Predator only provide R1; Exaiphanes Blade provides no ascension costs. No missing costs or passives were fabricated.

Linux wheel latency came from spawning Python and creating/registering uinput for every wheel command. The device is now reused within one scan lease and destroyed on STOP/revocation. Foreground, geometry, pointer and lease checks remain active for every command; failed commands are never replayed. Offline fake-IO benchmark for four commands: 4.4 seconds of fixed native wait before; 1.4 seconds for the initial batch and 0.4 seconds for a warm batch. These timings exclude OCR/capture and are not an end-to-end live-game performance promise. Post-scroll visual stabilization and OCR validation remain unchanged. Native Wayland remains unsupported; the guarded XTest fallback remains available as before.

Verification: 689 JavaScript tests and 162 Python tests passed. Browser checks covered startup with a simulated five-second preference delay, restored home identity, 1/2/3-star imagery and white/green/blue rarity colors, Apprentice details, Peak Patrol Song material image loading and R5 selection, left rail geometry, separate beta navigation and inline word changes. Archive, beta and weapon screenshots renewed in Italian and English using a separate preview configuration. No real-game input was sent; native Windows and live Linux game scanning remain unverified. Personal inventory, teams, builds and settings are preserved. Package manifests, Linux self-test, Windows structural checks and publication are checked separately.

The app handles update.json and update.json.sig. You do not need to download them manually.

</details>

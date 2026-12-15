# Genshin Lab — Illustrated guide 2.10.75

[Italiano](GUIDA.it.md) · [Overview](../README.en.md)

<!-- CURRENT-GUIDANCE:START -->
## Current usage tips

## Start here

Version 2.10.75 brings together the archive, acquisitions, calculations, advice, materials and Teyvat Analytics. Screenshots with accounts, inventories and goals use demonstration data, not a published user's account.

**First run:** open the app → browse Characters and Weapons → acquire or review your data → open Helpful advice → choose a team and plan materials. Recommendations never equip items or spend in-game resources.

| I want to… | Go to |
| --- | --- |
| Read stats and material requirements | Characters / Weapons |
| Compare saved beta data | Beta changes |
| Explore stories and places | Teyvat Analytics |
| Try a build or team | Team testing |
| Decide what to improve or wish for | Helpful advice |
| Import what I own | Acquire |
| Find saved artifacts | Inventory |
| Change language, appearance or update | Settings |

## 1. Installation and updates

Download **one installer for your operating system** from [release 2.10.75](https://github.com/PsyMus607/genshin-lab-releases/releases/tag/v2.10.75). You do not need to download the technical `update.json` or `.sig` files manually.

- **Linux x86_64:** save the AppImage, allow execution in file properties and launch it. Existing users should prefer the in-app update and keep using their usual shortcut.
- **Windows x64:** run the `.exe` installer and follow its steps. Do not remove personal data folders to update. Automatic weapon and character acquisition remains a Linux preview, not a verified Windows scanner.

### Updating from the app, step by step

1. Open **Settings** in the sidebar.
2. Under **App updates**, choose **Check for app updates**.
3. When a new version appears, choose **Download and restart**. Wait for the download, signature verification and restart; do not shut down during installation.
4. If a previously interrupted download is already verified, choose **Install and restart**.
5. After restarting, check the installed version and your builds, teams, inventory and settings. The startup banner offers the same update; dismissing it does not remove updates from Settings.

![Current settings, captured from Linux 2.10.75 without account data](images/settings-2.10.75-en.jpg)

**Program updates and data updates are different.** The former updates the app; **Update character, weapon and beta archive** refreshes catalog data. **Manage components and catalog** handles calculation components, not your personal acquisitions.

### Why the download is smaller

The Linux core is **436.7 MiB**, the Windows core **303.0 MiB**. The Italian translation model is a separate **212.1 MiB** component retained across app updates. A fresh machine also needs that download: first-install traffic is greater than the core installer alone.

An existing model is verified and recovered from the previous installation. When missing, the app downloads it from GitHub. Once prepared, **translation works offline**. No text is sent to a translation service. Online Teyvat Analytics pages still require a network connection to load. Do not delete the components folder as if it were disposable cache.

## 2. Characters, weapons and beta changes

**Characters:** use search, filters and portraits to open a page and browse available stats, talents, constellations and materials. A catalog entry does not establish account ownership.

**Weapons:** filter by type and rarity and inspect stats and refinements. Account recommendations use acquired copies, including unequipped ones, retaining level and refinement. 1★ and 2★ weapons are not recommended equipment.

![Weapon archive](images/weapons-en.jpg)

**Beta changes:** choose Characters, Weapons or Artifacts, then open an entry and compare **Before / After**. Section navigation jumps to changed content. Removed text alone does not establish a nerf; beta data is not an official release confirmation.

![Beta change comparison](images/en/beta-weapons-2.10.59.png)

## 3. Acquire: four separate workflows

Open **Acquire**, then choose **Artifacts**, **Weapons**, **Characters** or **Materials**. **Back** returns to the chooser; active acquisition must actually stop before returning.

![The four acquisition workflows](images/acquire-workspace-en.png)

Before scanning, open the required game screen and follow the app's instructions. Automation uses mouse and keyboard: leave the controls free during acquisition. **Stop** or **Ctrl+Shift+X** interrupts. If an error appears, choose **Save diagnostics** and share it privately, not as a public GitHub attachment.

- **Artifacts:** acquires pieces for Inventory. This release does not replace the existing artifact scanner or its checks.
- **Weapons:** reads copies with level and refinement; the ordered scan stops when it encounters a 2★ weapon. An equipped weapon's name alone does not represent every owned copy.
- **Characters:** reads level, constellations and three talents from overview pages. A new scan uses the account visible at startup; resuming remains bound to that session's account. Do not switch accounts during a scan.

![Acquired characters, demonstration data](images/acquire-characters-en.png)

Use **Edit data without a new scan** for manual corrections. Enter base talent levels 1–10; constellation bonuses are handled internally. Original readings remain preserved, and uncertainty must not be turned into certainty. **Plan materials** opens the character's planner.

## 4. Inventory and build testing

In **Inventory**, search and filter saved artifacts to find pieces. In **Team testing**, open an available model and configure characters, constellations, talents, weapons, sets and stats. Compare results with consistent rotations.

![Inventory with demonstration data](images/en/inventory.jpg)

Calculations run locally and depend on the available model. A character in the catalog does not imply a complete damage formula. Bounded searches offer useful alternatives, not a proof of the global optimum. Nothing is automatically applied to the game.

## 5. Helpful advice: from your account to teams

Open **Helpful advice → My account**. Review portraits, levels, constellations, talents and weapon copies. Choose **Analyze my account** or **Recalculate account** after data changes. Progress shows the actual calculation stage; **Stop** ends it.

![Account advice with demonstration data](images/account-workspace-en.jpg)

Owned-equipment teams require distinct valid weapon copies and artifacts; one copy cannot be assigned to two teammates. Theoretical references are separate from inventory-supported results. **View upgrades** compares supported investments; **Plan materials** reuses the planner. Percentages require compatible assumptions and rotations.

## 6. Current and future banners; constellation or R1

In **Helpful advice → Banners**, choose the correct official server, then **Current banners** or **Future banners**. **Refresh banners** checks announcements; errors preserve an older copy with an outdated-source label. Shared 4★ characters in the same period are not needlessly repeated.

![Banners and account advice](images/account-banners-en.jpg)

Choose **Calculate priorities** to read priorities, available teammates and account-specific reasons. Saving wishes can also be a valid result. The alternatives comparison and considered weapon-copy details explain the context.

**Constellation or weapon?** compares the next constellation with the proposed R1 weapon when compatible modeled scenarios exist. You can also open it for an off-banner character under **Rotations and videos**. It does not confirm current weapon availability, guarantee results or estimate a guaranteed wish cost. C6 never becomes a proposed C7. Unconfirmed announcements and unmodeled mechanics remain explicitly uncertain.

## 7. Rotations and videos

Open **Helpful advice → Rotations and videos**, select a **Character**, and choose **All recommended teams** or **With my characters**. The latter requires four acquired identities; it does not by itself establish weapons, sets or other variant conditions.

![Numbered rotations and video references](images/account-guides-en.jpg)

Numbered cards show character and action order. Read **Variant requirements** before using a sequence, then open videos to view the source example. Instructions are documented references, not automated gameplay or a guaranteed rotation for every build.

## 8. Materials and farming: create a goal

1. Open **Acquire → Materials**, or **Plan materials** from a character.
2. Select a character portrait and target levels and talents.
3. Create a goal from local data and enter existing stock. Check uncertain quantities in the game.
4. Under **Characters and materials shown in HUD**, activate goals and select only the materials you want displayed.

![Material planner](images/materials-en.png)

Multiple characters share actual stock: your quantity is not duplicated for each goal. **Saved goal** selects the goal to edit without automatically deactivating others. Checkboxes control visibility; the trash button deletes a goal after confirmation while preserving stock and history.

### Alchemy: actual stock and craftable quantities

With **Alchemy bonus**, a counter may include stock plus craftable quantities from lower-rarity surplus. A label distinguishes the potential total. Progress bars and actual stock do not become crafted items: three green pieces do not mean a blue item has already been crafted. Disable Alchemy bonus to show actual stock alone. No in-game crafting is performed.

## 9. In-game HUD: position, size and reading

In **HUD position and size**, drag the HUD over the example Genshin gameplay screen. Side handles change width or height separately; corner handles change both. Choose **Save position**. **Center at top** restores automatic layout. You can prepare it with the game closed.

![HUD editor using a gameplay screen](images/hud-editor-en.png)

Set **Show names**, **Progress bars**, **Alchemy bonus** and **Show completed**. Under **While playing**, select the Genshin window and desired visibility; **Keep HUD visible** enables continuous display. Start reading **before** collecting and check that the correct window is detected.

The local reader observes on-screen notifications; it does not read game memory or files. It is not an omniscient inventory: spent materials, missed notifications and ambiguous digits may need manual corrections. A saved goal alone does not start reading. **Refresh list** searches again; restore a minimized game window. Advanced options and **Save diagnostics** remain collapsible.

On Linux, free positioning uses X11/XWayland. Windows material reading also requires Microsoft Visual C++ x64 Runtime. Goals, stock and settings persist across restarts.

## 10. Teyvat Analytics and panoramas

Open **Teyvat Analytics** for search, stories, lore, timeline and graph. Online content requires a connection; Italian translation uses the previously prepared local model. Translation is automatic: check important names and passages and consult the original when needed.

![Teyvat Analytics](images/en/teyvat-analytics.jpg)

In the tour, select a region and then a location from its list. 360° points allow looking around; a location with one still image does not become a complete panorama. **Fullscreen** hides controls and leaves the view; **Esc** returns to the window. Keyboard arrows move between places. This is not a continuous navigable reconstruction of the entire world.

![Local tour](images/en/local-tour.jpg)

## 11. Appearance, data and troubleshooting

In **Settings**, choose language, theme, font and animations. Home lets you change featured characters and browse the Dressing room. These preferences are saved.

| Problem | What to do |
| --- | --- |
| Game not detected | Restore it, refresh the list and check the selected window |
| Scan stopped or uncertain data | Stop, save diagnostics and review the data instead of repeating random inputs |
| HUD missing | Check active goals, visible materials, visibility mode and detected window |
| Calculation unavailable | Check model support; catalog data and formulas are separate |
| Translation not ready | Let the first model download finish; translation needs no network after setup |
| Update failed | Preserve data and diagnostics; do not delete personal folders manually |

## 12. Verification for this release

Linux: installed AppImage startup, 13 screens, local data loading, one bounded calculation, settings and local translation. Signatures, hashes and the update path were checked in an isolated environment. No private account data is included in this release. The artifact scanner is unchanged.

**Windows:** the installer was built and extracted and its payload and metadata verified. Native Windows installation, update and gameplay have not been tested. Publication is authorized with that limitation disclosed; it does not substitute for testing on a Windows PC. Linux checks do not certify every team, video or live scan.

<details>
<summary>Technical details and acquisition corrections</summary>

### Persistent translation model

Translation uses the same local model. An existing matching model is verified and imported from the previous installation. On a new installation, first use downloads the signed model from GitHub; translation then works offline. The archive can be retained in the dedicated cache for offline reinstallation. App updates do not delete the model. No account or subscription is required.

## Acquisition and materials

**Acquire** provides four illustrated choices: **Artifacts**, **Weapons**, **Characters**, **Materials**. Every section has **Back**. Returning waits for an active or starting scan to stop.

![Acquire](images/acquire-workspace-en.png)

**Characters** shows portraits, levels, constellations and three talents. **Edit without rescanning** preserves original readings; enter invested base talent levels 1–10 when editing. Constellation bonuses are calculated internally. **Plan materials** opens the planner with acquired values.

**Materials & farming:** find a character by portrait and choose target levels and talents. Material cards use genuine images, requirements and editable stock. Shared stock is never duplicated between characters. Hiding an item in the HUD neither deletes nor stops tracking it.

![Materials](images/materials-en.png)

**Overlay position and size** uses a genuine locally saved Genshin gameplay screenshot with its minimap, party and controls visible. Drag the HUD, resize width or height with its sides, or both with the corners and select **Save position**. It works with the game closed and uses the same renderer as the actual HUD. Choose **Show names**, **Progress bars**, **Alchemy bonus** and **Show completed**. Alchemy indicates what surplus materials could craft, not actual owned stock.

![HUD editor](images/hud-editor-en.png)

**While playing:** select Genshin and start reading before collecting. **Refresh list** enumerates available windows again. An empty list is retried every three seconds, only while this page is open and reading is stopped. Restore the game if minimized. Detection errors are shown, never replaced with invented windows. Selection is locked while enumerating or reading to avoid unintended target changes. The local reader observes notifications without inspecting game memory or files. **Stop** or **Ctrl+Shift+X** ends reading. The last reading area, history and **Save diagnostic** are in **Diagnostics and advanced settings**. Spent materials and ambiguous amounts require manual review.

Stock, goals and layout persist across restarts. This release verifies UI and isolated local persistence; it does not claim a new full-roster trial or a native Windows run. Automatic weapon/character acquisition remains a Linux preview. Windows material reading also requires Microsoft Visual C++ x64 Runtime.


### Visible goal and HUD shape

**Saved goal** chooses the plan to view or edit without disabling other characters. The command directly below displays **Not in HUD · show…** for an inactive plan. Characters can remain active together and share stock.

**While playing** displays the visibility mode. **Keep HUD visible** explicitly switches to continuous visibility. After-pickup visibility remains available.

The editor has eight handles: N/S change height, E/W change width, and corners change both. Content fits without stretching icons. **Save position** preserves both dimensions. Old layouts remain valid; **Center at top** restores automatic sizing.

On Linux with DISPLAY, the AppImage uses X11/XWayland for freely positioned overlays. It does not change the desktop session or game files.


- **Acquired filters:** search by name or ID, element, weapon type and rarity; adjust sorting, view or reset filters.
- **Beta changes:** Show separates Characters, Weapons and Artifacts. Unverified rarity stays neutral; removed text is not automatically a nerf.

## Beta changes

Open an entry to compare Before and After. Section navigation jumps to changed content; parameters and original fields stay collapsible. This view shows saved changes: a missing field does not establish that an ability is absent.

![Beta changes](images/en/beta-weapons-2.10.59.png)


**HUD alchemy bonus:** the counter shows owned plus craftable quantities and labels alchemy totals. Progress bars and saved inventory still represent actual owned materials. Disable Alchemy bonus to display only real stock.


### Delete a material plan

In **Characters and materials shown in HUD**, the trash button beside each plan turns red on hover. Choose **Delete** to confirm or **Cancel**. The checkbox only controls visibility. Deleting a plan removes that collection’s requirements while keeping shared stock, history and acquired data. All test plans can be removed; after the final plan, the page remains ready to create another. Save or reload pending quantity edits before deleting a plan.

![Delete material plan](images/material-plan-delete-en.png)



## Advice for your account

Open **Helpful advice → My account**. The workspace contains **My account**, **Banners**, and **Rotations and videos**, and works without an open calculator.

![Account advice](images/account-workspace-en.jpg)

**Analyze my account** reads saved characters, weapons, artifacts and teams. Installed models run sequentially in isolated contexts without changing the open team or its saves. **Stop** or **Close** terminates calculation. Every acquired character remains visible even when no supported formula exists.

Owned-equipment rankings require four distinct weapon copies and twenty distinct valid artifacts. All qualified3/4/5★ copies are considered, including unequipped weapons, retaining refinement, level and ascension:80/80 differs from80/90. A teammate’s weapon is never duplicated; swaps must be compatible. Proposals are never automatically applied to the game.

Theoretical references and beta/future models are separate from current-version recommendations. Joint artifact searches have a1000-evaluation budget per team and are bounded, not a global-optimum guarantee. Unsupported characters or mechanics remain explicitly unmodeled.

**View upgrades** compares characters at level90 and base talents10/10/10 while preserving selected weapons and artifacts. Priorities separate character and individual-talent contributions. **Plan materials** reuses the planner. Percentages require comparable rotations/durations; Energy recovery, survival and execution are not fully simulated.

## Refreshable banners

![Banners](images/account-banners-en.jpg)

The official service is queried without accounts or UIDs. Choose Europe, America, Asia orTW/HK/MO. Opening the tab refreshes a cache older than one hour; **Refresh banners** checks explicitly. Errors preserve an older copy with an outdated-source label. Times use the indicated official server’s explicitUTC offset.

Active banners appear before future announcements. Weapon banners, Chronicled Wish and unconfirmed start dates are separated. Official availability does not establish Yuuki banners.

5★/4★ cards distinguish ownership, uncertain readings and absence established only from complete coverage. They show available teammates, modeled roster opportunities and source-backed conditional synergies. Completing a hypothetical roster does not establish owned equipment or a damage gain.

**Constellation or weapon?** uses supported modeled scenarios, normalizing weapons to90 and the proposed weaponR1. This differs from maximum farming, which preserves current weapons. C6 never becomesC7; changed rotations receive no like-for-like percentage. Server/announcement changes invalidate old comparisons. No spending, pull probability or specific4★ guarantee is inferred.

## Rotations and videos

![Rotations and videos](images/account-guides-en.jpg)

Choose an analyzed team or a documented variant. Requirements check four character IDs, the lead, constellations, weapons, sets and axes when the source needs them. Opaque model versions are not automatically equated to official patches.

The catalog contains13 documented variants. Every one of34 preset entries receives an explicit beta/external/related status; not every entry has complete verified instructions. Sequences come from original sources, never simulated hit times or video titles. Videos retain author, coverage and requirements; metadata was checked, videos were not watched.

Recalculate after editing acquired data or components. Calculations remain limited to supported models: this update does not add a verified formula for every game character. Native Windows gameplay tests remain separate work.


### Helpful advice, in the sidebar

Open **Helpful advice** directly from the sidebar. **My account** shows portraits, saved levels, constellations and talents. **Analyze my account** uses the same local models without changing equipment. Calculation progress shows the actual stage, completed models and elapsed time.

**Banners** displays official announcement artwork with character roles and conditions. Shared4★ characters in banners with the same period appear once; different featured characters remain with their banners. **Rotations and videos** provides team search, illustrated selection and numbered steps. Requirements stay visible; sources and technical details can be expanded.


### Priorities for your wishes

In **Helpful advice → Banners**, choose **Current banners** or **Future banners**, then **Calculate priorities**. The result explains who to prioritize, the reference team and why; saving wishes can also be the recommendation. A missing model is not evidence that a character is weak. **Compare other characters and weapons** contains alternatives; **Weapon copies considered** shows separate copies and real refinements.

Upgrade comparisons start from the best supported owned alternative at hypothetical level90 with its actual refinement; the new weapon is simulatedR1. Current levels remain visible. Numeric results require four distinct physical weapons and twenty artifacts; acquisitions without verified damage remain composition judgments. Percentages are contextual to available models, not universal rankings or wish-cost estimates.4★ characters are secondary benefits, not guaranteed targets.

![Future banners](images/account-future-en.jpg)

Additional public sources include HoyoBuild and gacha.fyi; projections from other sources remain labeled. Forecast refresh preserves the earlier copy as stale if a site changes format or the lineup cannot be corroborated. A fresh source cannot make a different stale source fresh. Unannounced4★ lineups and weapons are not invented.

### Find teams for a character

In **Rotations and videos**, use the **Character** selector: it also finds teams where the chosen character is a support. **All recommended teams** combines existing presets, guide variants and computed account teams; it does not enumerate every theoretical combination. **With my characters** keeps rosters with four verified acquired identities and excludes future/beta teams. Missing or unverified teammates are indicated; constellations, weapons, sets and variant conditions remain a separate check.


### Constellation or weaponR1, even off-banner

In **Rotations and videos**, select a character/team and choose **Compare constellation and R1**. Both cards compare the next constellation and proposed weaponR1 with the same owned baseline; level90 is a weapon-potential projection with the acquired refinements. C6 never produces a proposedC7. The proposed weapon is the model reference, not a banner-availability confirmation or a wish-cost guarantee. Results remain conditional on the build.

An actual action-rotation change or unavailable alternative prevents a direct winner. In the verified SkirkC0→C1 case, the five added automatic hits are not new player inputs: a source-pinned model check establishes unchanged actions. Unknown effects do not inherit this exception. C0–C1 guide requirements describe applicability only.


### Account identity for a new character scan

A new scan uses the account visible at startup, without binding it to Yuuki or the preceding scan. Official UID glyphs are separated on the native frame before image reduction and require two agreeing complete readings. Ambiguous digits are never repaired using the preceding account. A real in-scan account switch remains blocked; resume remains bound to its original session and account.

This fix is verified against locally saved frames from the interrupted scan and account-transition tests, without controlling the game. It is not a new complete live scan. The artifact scanner is unchanged.


### Constellations and advanced levels

Acquisition distinguishes padlocks from active nodes without opening each constellation. An empty panel is not proof ofC0. Levels up to100 and caps95/100 are supported; uncertain digits are never replaced with an expected value. Manual edits preserve original scan evidence.

Renamed profiles are bound only when visible profile text and the frozen local source identify exactly one character. Textually indistinguishable profiles remain separate and are not matched by resemblance. One uncertain talent no longer erases verified results for the other two. Colored normal attacks may include external bonuses: invested levels remain unknown when the overview cannot establish them.


### Saving levels95/100

The acquisition journal also accepts character levels up to100. After a prior **Invalid level** error, reopen Genshin Lab and start a new scan. Weapon level90 remains unchanged. Local verification covers observations, disk journal, reopening, prefix replay and results returned to the Characters page without modifying the account or original sessions.


### UID obscured by visual effects

When a UID reading differs from the initial identity, input is held while fresh frames are checked. Recovery requires two consecutive readings matching the initially bound account. At most18 samples are checked and cancellation remains active; digits are not repaired and the bound account is never replaced. A persistent different or unverifiable identity stops scanning. Normal matching checks retain one capture with no added per-character wait.


### First weapon row

Thin pale footers could exclude the first and fourth rows despite the scrollbar being at the top. Eight-column spacing, measured row pitch, initial position, account and cancellation checks remain required. Verified on saved frames, not a new live game trial.

</details>
<!-- CURRENT-GUIDANCE:END -->

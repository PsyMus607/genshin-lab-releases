# Genshin Lab 2.9.7

## Italiano

Corretto l’ottimizzatore dei manufatti: prepara build complete con set consigliati e principali coerenti con scaling e ruolo, poi confronta il DPS della squadra con le formule del modello. Le build da quattro pezzi e le combinazioni 2+2 utili allo scaling vengono confrontate automaticamente, anche quando il set da quattro pezzi serve a un altro compagno. Le alternative complete vengono valutate insieme, senza riutilizzare lo stesso artefatto su due personaggi.

Per i supporti il cui danno non è incluso nel modello, a parità di DPS contano le statistiche utili al loro scaling. Se mancano pezzi compatibili con set, principali o protezioni, la ricerca lo segnala. Il riepilogo «Set e statistiche adatti ai personaggi» mostra i criteri usati.

Rifai la ricerca per ottenere una nuova proposta. Build, squadre, inventario e letture sono conservati; nessun equipaggiamento viene cambiato nel gioco. Ricerca euristica, senza garanzia di ottimo globale.

Corretto anche il caso OCR in cui una riga spuria «0» prima del bonus percentuale faceva rifiutare un manufatto valido. Il parser usa il valore realmente letto e conserva i controlli su valori errati, unità e ambiguità. Tradotti fin dal primo caricamento il testo di attesa e i messaggi di errore dei dati.

## English

Corrected artifact optimization: complete builds with recommended sets and main stats suited to each character’s scaling and role are prepared before team DPS is compared through the model’s formulas. Suitable four-piece and 2+2 builds are compared automatically, including when another teammate benefits more from the scarce four-piece set. Complete alternatives are evaluated together, without assigning one physical artifact to two characters.

For supports whose damage is not modeled, useful scaling stats break otherwise equal DPS results. Missing suitable sets, main stats or protected pieces are reported. “Character sets and stats” shows the criteria used.

Run the search again for a new proposal. Saved builds, teams, inventory and readings are preserved; no in-game equipment is changed. Heuristic search, not a guarantee of global optimality.

Also fixed an OCR case where a stray “0” before a percentage caused a valid artifact to be rejected. The parser uses the observed value and retains checks for wrong values, missing units and ambiguity. Initial loading text and data-loading error messages are now localized.

## Validation

332 JavaScript and 110 Python tests passed, including thirteen focused optimizer regressions and twelve scanner noise cases. Character scaling, complete sets, automatic 2+2 alternatives and unique team-wide assignment were covered. Offline UI checks covered both reported teams in Italian and English, twenty unique physical artifact IDs, and unchanged local calculation state. Original calculation formulas were preserved. Native Windows testing remains pending.

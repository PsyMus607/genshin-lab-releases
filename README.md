<div align="center">
<img src="docs/images/paimon.png" width="80" alt="Paimon · Genshin Lab">
<h1>Genshin Lab</h1>
<p><strong>Il tuo laboratorio per Genshin</strong></p>
<p><a href="README.md">Italiano</a> · <a href="README.en.md">English</a></p>
</div>

Esplora personaggi e armi, segui le novità beta, confronta squadre e usa i tuoi manufatti: tutto in un’app locale.

![Genshin Lab](docs/images/home.jpg)

## Scarica

| Linux x86_64 | Windows 10 / 11 x64 |
| :---: | :---: |
| [AppImage](https://github.com/PsyMus607/genshin-lab-releases/releases/download/v2.10.33/Genshin-Lab-2.10.33-x86_64.AppImage) | [Installer .exe](https://github.com/PsyMus607/genshin-lab-releases/releases/download/v2.10.33/Genshin-Lab-2.10.33-x64-Setup.exe) |

Hai già l’app? **Impostazioni → Controlla aggiornamenti dell’app**. I dati salvati restano sul tuo dispositivo.

## Novità della 2.10.33

Interfaccia italiana e traduzione automatica delle pagine consultate con motore locale gratuito e cache sull’SSD.

- Menu, ricerca e comandi di Teyvat Analytics in italiano; ripristino del testo originale sempre disponibile.
- Articoli tradotti sul PC, senza account, chiavi API o invio del testo a servizi esterni; modello incluso.
- Cache persistente, nomi dal glossario e controlli su numeri e riferimenti: gli errori conservano l’originale e vengono segnalati.

## Sei sezioni

**Personaggi · Armi · Novità beta · Test squadre · Acquisisci · Inventario.** Passa da una sezione all’altra dalla barra laterale, adattabile allo schermo.

| Archivio personaggi | Novità beta |
| :---: | :---: |
| ![Archive](docs/images/archive.jpg) | ![Beta](docs/images/beta.jpg) |

### Archivio armi

Cerca e filtra per tipo e rarità; consulta statistiche, affinamenti e materiali disponibili. Le date sconosciute restano dichiarate.

![Armi](docs/images/weapons-it.jpg)

| Test squadre | Acquisisci manufatti |
| :---: | :---: |
| ![Teams](docs/images/teams.jpg) | ![Scanner](docs/images/scanner.jpg) |

### Il tuo inventario, senza cambiare pagina

Filtra i pezzi e continua a scorrere. Icone e statistiche restano insieme. Qui sotto sono mostrati dati dimostrativi sintetici.

![Inventory](docs/images/inventory.jpg)

### Personalizzalo

Scegli il tema, il carattere per tutta l’app e le animazioni dalle Impostazioni.

![Settings](docs/images/settings.jpg)

## Home personalizzabile e Camerino

Scegli liberamente i personaggi in evidenza. Le skin si consultano e si selezionano nel Camerino, senza cambiare la splash art della scheda.

| Scegli personaggio | Camerino |
| --- | --- |
| ![Home](docs/images/featured.jpg) | ![Outfits](docs/images/outfits.jpg) |

<!-- USAGE-TIPS:START -->
## Impostazioni e consigli utili

- **Traduzione:** le pagine narrative vengono tradotte sul PC. Usa Mostra originale per confrontare la fonte. La traduzione automatica non è una conferma delle affermazioni del sito.
- **Teyvat Analytics:** richiede Internet. Si prepara in background all’avvio. Personaggi e Armi restano nei cataloghi dell’app; nelle schede passa da Dati e build a Storia e lore. Una corrispondenza mancante viene dichiarata, non indovinata.
- La X a destra nasconde quella versione fino al prossimo avvio: navigazione e ricarica non la fanno ricomparire.
- Una versione successiva riapre l’avviso; l’aggiornamento dalle Impostazioni resta disponibile come prima.
- I manufatti con proprietario non riconosciuto vengono salvati come equipaggiati da verificare, senza inventare il personaggio.
- Questi pezzi restano protetti ed esclusi dalle proposte automatiche anche disattivando i filtri di esclusione.
- **Partenza scanner:** Avvia scansione automatica parte dal primo pezzo della prima riga interamente visibile. Per partire dall’inizio dell’inventario, porta la lista in alto nel gioco. Riprendi usa il checkpoint salvato.
- **Anteprima e clic Windows:** passa al gioco durante il conto alla rovescia, con Inventario aperto e Finestra senza bordi. La cattura legge il desktop visibile nella posizione del client Genshin. Prima di muovere il puntatore viene riconosciuto l’inventario; le coordinate derivano dalla griglia attuale. Se la cattura è nera o la finestra si sposta, non viene inviato alcun clic. Per riprendere mantieni invariati finestra, ordine e filtri.
- **Archivio armi:** tutte le armi presenti nella fonte restano visibili, comprese Quartz, The Flagstaff, Amber Bead ed Ebony Bow. Nessuna arma viene esclusa perché manca un’immagine. Quando la fonte non fornisce l’illustrazione, la scheda usa il simbolo autentico del tipo di arma e lo dichiara; nome, statistiche e affinamenti disponibili restano consultabili.
- **Aggiornamento Windows:** Impostazioni → Controlla aggiornamenti dell’app. L’helper usa una copia temporanea del runtime Python incluso, fuori dalla cartella da sostituire. L’app si chiude solo quando l’helper è pronto; installazione e riavvio sono automatici. Se un updater precedente (come quello della 2.10.12) non riesce nemmeno ad avviarsi, serve una prima riparazione installando questa versione nella stessa cartella, senza disinstallare. Non è il percorso richiesto per ogni aggiornamento successivo.
- **Anteprima Windows:** premi Controlla anteprima e passa a Genshin durante il conto alla rovescia. Mantieni aperto Inventario → Manufatti. La cattura viene rifiutata se il gioco è coperto; dopo un errore puoi usare Salva diagnosi anche senza una prima lettura OCR.
- **Icone delle armi:** i simboli del tipo di arma sono inclusi nell’app. Per ricevere questa correzione aggiorna il programma; non basta aggiornare soltanto l’archivio. I simboli vengono mostrati anche senza la cartella dei componenti scaricati.
- **Spazio delle finestre:** la barra laterale è esclusa dall’area utilizzabile. I selettori del calcolatore e le finestre native si adattano alla barra aperta o ridotta; i gruppi dei team passano su più righe quando lo spazio diminuisce.
- **Test squadre:** il titolo è nella barra superiore; Salva build, Apri build, Esporta report e Ottimizza personaggio sono sotto, direttamente nella pagina. «Torna ai team» riapre la selezione iniziale. «I miei manufatti» non è più duplicato nella barra dei comandi.
- **Classifica personale:** in Test squadre apri un calcolatore e premi Salva in classifica. Dai un nome al risultato. «Classifica dei miei team» mostra la lista ordinabile per DPS o danno totale, con durata e quattro membri. Le voci restano locali e non vengono modificate cambiando la build corrente.
- **Versione consigliata:** usa 2.10.14 o successiva per il nuovo comando Disinstalla. La revisione ha aggiunto il rifiuto di cartelle reindirizzate nel percorso dei dati e nel disinstallatore nativo, prima di qualsiasi rimozione.
- **Disinstallazione Windows:** Impostazioni → Disinstallazione. Scegli tutto oppure conserva le categorie selezionate: preferenze, inventario, squadre/build, scansioni, esportazioni e dati scaricati. La rimozione completa elimina i dati salvati; una conferma finale elenca cosa resta. Il normale disinstallatore di Windows continua a preservare i dati come prima.
- **Scanner Windows:** se il gioco ha permessi superiori, la scansione si ferma prima di inviare input. Premi «Riavvia con permessi Windows» e conferma UAC: si riapre Acquisisci, mantenendo dati e letture. Se annulli UAC l’app resta aperta. Usa Finestra senza bordi, Inventario aperto e mouse/tastiera. Un puntatore non confermato non riceve clic; Salva diagnosi conserva coordinate attese/osservate, vincoli e livelli di integrità.
- **Archivio armi:** se una traduzione italiana manca nella fonte, viene usato il testo originale inglese verificato della stessa arma. Non vengono inventate traduzioni, statistiche, date o affinamenti. Il controllo riguarda tutti gli ID, non soltanto 11506.
- **Navigazione:** Home è nella barra laterale. Le schermate non ripetono un pulsante Home; Indietro nei dettagli ripristina la vista precedente; nei calcolatori «Torna ai team» apre la selezione iniziale.
- **Impostazioni:** apri il pulsante in basso a sinistra, dentro la barra laterale; nella barra ridotta trovi l’icona con suggerimento. Chiudendo le impostazioni ritrovi la stessa schermata, i filtri e lo scorrimento. La lingua si cambia soltanto qui.
- **Armi:** cerca nome o ID e filtra per tipo e rarità. I dettagli includono passivi selezionabili R1–R5, materiali e storia disponibili nella fonte. I dati mancanti vengono dichiarati.
- **Date:** ordina per uscita crescente/decrescente solo dove la fonte fornisce una data. Le armi senza data restano in fondo; non si ricavano date dall’ID.
- **Aggiornamenti:** apri Impostazioni → Aggiornamenti. Qui trovi archivio personaggi, armi e beta, catalogo Yatta, componenti e programma. Annulla attende l’arresto e la pulizia; i dati precedenti restano conservati. L’avviso di annullamento si chiude dopo 5 secondi oppure con X.
- **Test squadre:** il normale laboratorio ripristina la configurazione salvata. Le squadre di esempio sono prove temporanee: usa Salva build per conservarne una variante.
- **Esportazioni:** nell’app desktop i file vengono salvati nella cartella esportazioni dell’app; controlla il percorso indicato al termine.
- **Aspetto:** Tema, Carattere dell’app e Animazioni della home si regolano nelle Impostazioni e restano salvati.
- **Versione dell’app:** Impostazioni → Aggiornamenti → Controlla aggiornamenti dell’app. I comandi per programma, archivio e componenti sono raccolti nella stessa sezione e restano distinti.
- **Inventario nella home:** il totale comprende tutti i manufatti del file GOOD importato, anche i +0. Tornando alla home il conteggio viene aggiornato. Su desktop le anteprime occupano sei colonne; le squadre di esempio quattro. Le colonne si riducono sui display stretti.
- **Immagini delle armi:** apri Impostazioni → Aggiornamenti → Aggiorna archivio personaggi, armi e beta per scaricare esplicitamente dati e immagini. Le varianti disponibili provengono dalla fonte: una variante mancante viene dichiarata, senza mostrare un’altra immagine al suo posto.
- **Scanner:** i bordi verificati vengono esclusi dall’immagine prima dell’OCR. Una barra isolata dopo un marcatore completo «unactivated / non attivato» viene riconosciuta come rumore; cifre ambigue o valori impossibili restano rifiutati. Nessuna conversione automatica di parentesi o lettere in numeri.
- **Skin delle armi:** le immagini delle 26 skin attuali sono incluse nel pacchetto. Dopo l’aggiornamento riapri la sezione Armi: non serve riscaricare l’intero archivio per queste immagini. Le versioni 4★/5★ rimangono distinte e gli aspetti elementali disponibili sono quelli della fonte.
- **Filtri degli archivi:** Personaggi e Armi non mostrano più Stabile/Beta. I menu e le icone restano sincronizzati; scorrendo su finestre larghe i filtri si sistemano vicino al bordo sinistro, in una colonna riservata. Le schede beta si aprono da Novità beta.
- **Armi offline:** immagini e dettagli verificati sono inclusi nel pacchetto, anche per 1★, 2★ e 3★. Bianco, verde e blu ne distinguono le rarità. Le armi prive di passiva lo dichiarano; le armi con un solo affinamento non inventano R2–R5.
- **Effetti delle armi:** i numeri degli effetti sono verdi su ogni affinamento disponibile. Seleziona R1–R5 per leggere i valori corrispondenti: il testo e i calcoli restano invariati.
- **Confronto beta:** soltanto le parole effettivamente cambiate sono blu in Prima e Dopo. Se un confronto eccezionalmente complesso supera il limite di elaborazione, il testo resta neutro e appare un avviso: le differenze non vengono inventate.
<!-- USAGE-TIPS:END -->

## Da dove iniziare

[Leggi la guida italiana](docs/GUIDA.it.md) per primo avvio, scansione, ottimizzazione e impostazioni.

<details>
<summary>Fonti, precisione e compatibilità</summary>

Dati personaggi e beta: Gachabase e Yatta. Modelli di calcolo: Computing Studio. Riferimenti build: Akasha. Date di uscita: [Remls/GenshinChars](https://github.com/Remls/GenshinChars). Le licenze dei caratteri sono incluse nell’app. Un nuovo personaggio nel catalogo richiede un modello compatibile per calcolarne il DPS. Le simulazioni dipendono dalla rotazione e dalle ipotesi del modello. Windows resta da verificare su una macchina nativa. App creata da fan, non affiliata a HoYoverse.

</details>

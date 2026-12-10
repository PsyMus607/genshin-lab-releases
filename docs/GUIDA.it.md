# Genshin Lab — Guida all’uso

[English](GUIDE.en.md) · [Italiano](GUIDA.it.md)

<!-- CURRENT-GUIDANCE:START -->
## Consigli per la versione attuale

### Italiano automatico in Teyvat Analytics

Con **Italiano** nelle Impostazioni, menu, ricerca e comandi vengono localizzati e i testi delle pagine consultate vengono tradotti automaticamente. Il modello OPUS-MT è incluso nell’app e lavora sul PC, con due thread CPU: non occorrono account, chiavi o abbonamenti. La consultazione dell’archivio originale richiede ancora Internet; la traduzione non invia il testo online.

La prima lettura richiede il tempo di traduzione, indicato nella pagina; le visite successive riutilizzano la cache sull’SSD quando testo, modello e glossario non sono cambiati. **Mostra originale** ripristina la fonte; **Mostra italiano** riattiva la traduzione. Scegliendo English nelle Impostazioni ritorna la fonte inglese. Link, citazioni e valori numerici vengono preservati. Nomi senza un equivalente italiano verificato possono restare nella forma originale.

È una **traduzione automatica non ufficiale**, non una revisione editoriale dei contenuti. Testo nelle immagini e contenuti protetti come codice/formule non vengono tradotti. Se un brano non supera i controlli, rimane originale e compare un avviso di traduzione parziale; **Riprova** permette un nuovo tentativo. I paragrafi con formattazione complessa possono avere una resa meno naturale.

![Teyvat Analytics in italiano](images/teyvat-analytics.jpg)

![Articolo con traduzione automatica e riferimenti preservati](images/teyvat-entity.jpg)

### Teyvat Analytics: ricerca e schede collegate

Apri **Teyvat Analytics** nella barra laterale. L’archivio online si prepara in background all’avvio, senza aprire finestre o coprire altre sezioni. La cache isolata rimane tra un avvio e l’altro; quando la pagina è già pronta, entrare o tornare alla sezione non richiede un altro download. Una prima apertura immediata continua a dipendere dalla connessione.

Le sei icone sono centrate e allineate alla ricerca, senza celle vuote. Il titolo è **Teyvat Analytics**. La ricerca grande centrale rimane; Search e il menu duplicato in alto a destra sono rimossi. Mondo, Storia, Approfondimenti, Archivio, Cronologia, Grafo e Siti utili restano disponibili. I link esterni aprono il browser. Le fonti e il contenuto originale non sono certificati come verità canonica universale.

**Un solo accesso a Personaggi e Armi.** Usa i cataloghi dell’app. Le schede hanno **Dati e build** e **Storia e lore**: quest’ultima apre la pagina narrativa della stessa voce, mantenendo il ritorno alla scheda tecnica. Le corrispondenze verificate coprono127personaggi e253armi. Le voci senza collegamento verificato lo dichiarano e conservano le storie del gioco già presenti. Figure non giocabili e materiali senza scheda tecnica rimangono consultabili tramite ricerca, mondo e grafo dell’archivio; non vengono inventate statistiche. Le citazioni interne conservano i propri riferimenti.

**Sfondo della versione.** La7.2 usa l’illustrazione della raccolta ufficiale Hour of Ruin, ritoccata su richiesta per eliminare scritte e loghi. Non è una miniatura a collage e non altera i dati del gioco. Gli annunci ufficiali Now Available aggiornano la versione rilevata; trailer e preinstallazioni non la anticipano. Una versione successiva senza un’illustrazione pulita verificata mantiene lo sfondo precedente e segnala l’attesa: nessuna sostituzione automatica con collage o immagini di provenienza incerta.

La pagina online rimane sandboxed, senza API di inventario, scanner e file locali. Le Impostazioni nascondono temporaneamente la vista online e la ripristinano con tema e font aggiornati. L’assenza di rete offre **Riprova**. Corretto il ciclo di riapertura di una stessa scheda durante l’inizializzazione della pagina.

### Avviso degli aggiornamenti del programma

All’avvio dell’app desktop viene controllata la disponibilità di una nuova versione attraverso i metadati firmati della release. Se c’è un aggiornamento appare un banner con **Scarica ora** e una **X a destra**. Non viene scaricato o installato nulla senza il tuo clic. Il banner riserva il suo spazio e non copre il titolo della pagina.

**Scarica ora** apre il medesimo flusso delle Impostazioni e avvia il download verificato; quando pronto salva la configurazione e procede con installazione e riavvio. La **X** nasconde solo quella versione per la sessione corrente: il banner resta chiuso navigando o ricaricando la pagina, torna al prossimo avvio dell’app e riappare se viene rilevata una versione successiva. La chiusura non modifica le preferenze e non disabilita gli aggiornamenti.

Il controllo dei metadati viene ripetuto ogni 15 minuti mentre l’app resta aperta; non blocca l’avvio e non scarica cataloghi o componenti. Offline o senza una versione più recente non viene mostrato un errore bloccante. **Impostazioni → Controlla aggiornamenti dell’app** rimane disponibile con gli stessi comandi. Le immagini della home illustrano un’offerta simulata di aggiornamento, senza dati personali.

### Nomi personalizzati e attesa adattiva

Lo scanner rilegge la dicitura **Equipped / Equipaggiato** quando il nome non è riconosciuto. Se non trova una corrispondenza esatta, ma le statistiche sono valide, conserva il pezzo con **Equipaggiato — personaggio da verificare** e il nome osservato. Non presume che sia libero e non attribuisce il soprannome a un personaggio: rimane protetto nell’ottimizzatore e non può essere applicato automaticamente, nemmeno togliendo le esclusioni. Valori mancanti, ambigui o impossibili continuano a fermare la lettura.

Dopo un clic, lo scanner può iniziare prima dei 350 ms soltanto se la selezione è quella attesa, la scheda è diversa da quella precedente e due catture consecutive hanno gli stessi pixel della scheda. Se è identica alla precedente o ancora animata mantiene l’attesa prudenziale. I dati pixel della stessa cattura vengono riutilizzati, senza riutilizzare quelli di una cattura precedente. Restano conferma visiva, controlli delle statistiche, salvataggio per pezzo e arresto. La velocità effettiva dipende dal computer: non è promessa una scansione istantanea.

### Avvia e Riprendi

**Avvia scansione** in modalità **Automatica** seleziona il primo manufatto della prima riga interamente visibile, poi conferma il bordo selezionato prima della lettura. Non usa più la selezione lasciata da una scansione precedente. Non torna automaticamente in cima all’inventario: per acquisire dall’inizio, porta prima la lista in alto nel gioco.

**Riprendi** continua invece dal punto salvato, dopo i controlli su pagina, ordine e filtri. Se il bordo non viene confermato entro l’attesa prevista, lo scanner si ferma senza saltare il pezzo.

### Scorrimento automatico dei manufatti

In **Acquisisci → Automatica**, lo scanner misura prima quanto si muove la griglia con uno scatto di rotella. Se gli scatti sono piccoli, raggruppa i successivi (massimo otto per comando), invece di ripetere cattura e attesa per ciascuno scatto. La distanza prevista rimane entro una riga e lascia spazio alla prossima riga non letta.

Ogni spostamento viene ancora verificato visivamente. Se l’allineamento è incerto, la griglia non si muove o una riga da leggere viene oltrepassata, la scansione va in pausa: non certifica la fine dell’inventario. I tempi effettivi dipendono anche dalla cattura e dal riconoscimento del singolo manufatto. Non serve cambiare impostazioni.

**Anteprima e clic Windows:** passa al gioco durante il conto alla rovescia, con Inventario aperto e Finestra senza bordi. La cattura legge il desktop visibile nella posizione del client Genshin. Prima di muovere il puntatore viene riconosciuto l’inventario; le coordinate derivano dalla griglia attuale. Se la cattura è nera o la finestra si sposta, non viene inviato alcun clic. Per riprendere mantieni invariati finestra, ordine e filtri.

**Archivio armi:** tutte le armi presenti nella fonte restano visibili, comprese Quartz, The Flagstaff, Amber Bead ed Ebony Bow. Nessuna arma viene esclusa perché manca un’immagine. Quando la fonte non fornisce l’illustrazione, la scheda usa il simbolo autentico del tipo di arma e lo dichiara; nome, statistiche e affinamenti disponibili restano consultabili.

**Scanner Windows:** se il gioco ha permessi superiori, la scansione si ferma prima di inviare input. Premi «Riavvia con permessi Windows» e conferma UAC: si riapre Acquisisci, mantenendo dati e letture. Se annulli UAC l’app resta aperta. Usa Finestra senza bordi, Inventario aperto e mouse/tastiera. Un puntatore non confermato non riceve clic; Salva diagnosi conserva coordinate attese/osservate, vincoli e livelli di integrità.

**Aggiornamento Windows:** Impostazioni → Controlla aggiornamenti dell’app. L’helper usa una copia temporanea del runtime Python incluso, fuori dalla cartella da sostituire. L’app si chiude solo quando l’helper è pronto; installazione e riavvio sono automatici. Se un updater precedente (come quello della 2.10.12) non riesce nemmeno ad avviarsi, serve una prima riparazione installando questa versione nella stessa cartella, senza disinstallare. Non è il percorso richiesto per ogni aggiornamento successivo.

**Anteprima Windows:** premi Controlla anteprima e passa a Genshin durante il conto alla rovescia. Mantieni aperto Inventario → Manufatti. La cattura viene rifiutata se il gioco è coperto; dopo un errore puoi usare Salva diagnosi anche senza una prima lettura OCR.

**Icone delle armi:** i simboli del tipo di arma sono inclusi nell’app. Per ricevere questa correzione aggiorna il programma; non basta aggiornare soltanto l’archivio. I simboli vengono mostrati anche senza la cartella dei componenti scaricati.

**Spazio delle finestre:** la barra laterale è esclusa dall’area utilizzabile. I selettori del calcolatore e le finestre native si adattano alla barra aperta o ridotta; i gruppi dei team passano su più righe quando lo spazio diminuisce.

**Test squadre:** il titolo è nella barra superiore; Salva build, Apri build, Esporta report e Ottimizza personaggio sono sotto, direttamente nella pagina. «Torna ai team» riapre la selezione iniziale. «I miei manufatti» non è più duplicato nella barra dei comandi.

### La classifica dei tuoi team

1. Apri **Test squadre**, scegli una squadra e imposta personaggi, armi, costellazioni, manufatti e opzioni della rotazione.
2. Premi **Salva in classifica**, controlla il risultato e assegna un nome. Viene conservata una copia della configurazione e del risultato corrente.
3. Apri **Classifica dei miei team**, disponibile anche dalla pagina iniziale di Test squadre. Il menu **Ordina per** alterna **DPS** e **Danno totale**. Entrambi i valori e la durata restano visibili. Le prime tre posizioni del criterio selezionato ricevono una corona oro, argento e bronzo.
4. **Apri team** ripristina la configurazione nel calcolatore. **Elimina** rimuove soltanto quella voce, dopo conferma: inventario, build e squadre già salvati restano intatti.

I punteggi in classifica sono risultati salvati: non cambiano modificando il team e non vengono aggiornati automaticamente dopo un aggiornamento delle formule. Aprendo una voce, il calcolatore ricalcola con il modello attualmente installato. Nei dettagli della voce trovi condizioni, data e versione del modello. Nemici, modalità critici o versioni diverse possono dare risultati diversi: la classifica confronta i risultati che hai scelto di salvare. I dati restano sul dispositivo.

Il salvataggio della classifica è incluso nella categoria **Squadre e build** della disinstallazione Windows con conservazione selezionata.

### Disinstallare su Windows

Apri **Impostazioni → Disinstallazione**. La modalità iniziale conserva tutte le categorie selezionate: preferenze, inventario e copie precedenti, squadre/build, scansioni/calibrazione, esportazioni, archivi e componenti scaricati. Deseleziona soltanto ciò che vuoi eliminare. **Disinstalla tutto** elimina anche i dati salvati di Genshin Lab. In entrambi i casi programma e cache sono rimossi. Una conferma nativa mostra cosa verrà conservato; Annulla non avvia nulla.

Il comando usa il disinstallatore Windows incluso e opera soltanto sulle cartelle di Genshin Lab, senza seguire collegamenti verso altre cartelle. I dati selezionati rimangono nella stessa posizione e vengono ritrovati reinstallando con la stessa posizione dei dati. Non avviare operazioni di aggiornamento contemporaneamente. Il nuovo comando non è disponibile nell’edizione AppImage. La rimozione reale nativa Windows resta da verificare: i test di conservazione sono eseguiti su copie isolate.

L’aggiornamento Windows distingue l’avvio del processo dalla verifica preliminare dell’installer. Un’uscita anticipata viene riportata subito, con codice e percorso del log. La traccia di avvio è scritta prima di lanciare PowerShell; gli errori preliminari sono segnalati anche prima di acquisire il blocco dell’installazione. Una sessione scaduta viene fermata senza chiudere l’app.

La Home include le splash art di Skirk, Yae Miko e Furina e i ritratti verificati del catalogo. Non richiedono un archivio già scaricato. I personaggi sostituiti conservano la propria identità: non vengono mostrati con l’immagine di un altro personaggio.

Una barra isolata e separata da spazi dopo il simbolo % di una substat completa viene riconosciuta come rumore di bordo. Il valore letto resta invariato; i roll devono essere validi.

Lo scanner Windows dispone di un movimento alternativo SendInput quando SetCursorPos fallisce. La posizione reale, il focus, l’autorizzazione della sessione e l’arresto vengono verificati prima del clic; se Windows blocca l’input, compare un errore specifico invece di procedere alla cieca. La lettura OCR indipendente dell’intestazione può confermare la statistica principale quando il ritaglio numerico perde una cifra. I valori attesi non vengono inseriti come letture.

Questa versione corregge l’aggiornamento armi quando la scheda italiana restituisce un nome o altro testo vuoto. Il recupero usa esclusivamente la scheda inglese dello stesso ramo, ID e hash dei contenuti; i testi italiani presenti restano invariati. Windows e Linux includono lo stesso codice di lettura.

### Cataloghi a sei colonne

Nella vista desktop, **Personaggi** e **Armi** mostrano sei schede per riga sia in alto sia dopo lo scorrimento. I filtri passano a sinistra e le schede si restringono per lasciare loro spazio. Su schermi piccoli il numero di colonne si adatta.

In **Armi**, sotto le icone dei tipi trovi **1 ★, 2 ★, 3 ★, 4 ★, 5 ★**: premi un pulsante per filtrare la rarità e premilo ancora per toglierlo. Il menu Rarità e **Azzera filtri** restano sincronizzati.

![Characters](images/catalog-characters.jpg)

![Weapons](images/catalog-weapons.jpg)

### Parti dalla home

Usa la barra laterale per scegliere una delle sei sezioni. Sui display stretti aprila con il pulsante menu. Archivio e dati già scaricati restano disponibili offline; il primo download dei componenti di calcolo richiede Internet.

| Sezione | Cosa puoi fare |
| --- | --- |
| **Personaggi** | Cerca per nome, elemento, arma e rarità. Ordina per uscita crescente/decrescente o 4★/5★. Apri talenti, costellazioni, materiali e statistiche. |
| **Armi** | Cerca per nome o ID; filtra per tipo con le icone e per rarità. Ordina per nome, rarità o data disponibile. Apri statistiche, affinamenti e materiali presenti nella fonte locale. |
| **Novità beta** | Apri una revisione, confronta prima/dopo e seleziona il ritratto per la scheda del personaggio. I dati beta possono cambiare. |
| **Test squadre** | Apri un laboratorio supportato, scegli la squadra e confronta equipaggiamento e danni. Se mancano i componenti, apri Impostazioni → Aggiornamenti. |
| **Acquisisci** | Scegli ambito, modalità, finestra e conto alla rovescia. Controlla l’anteprima prima di iniziare. |
| **Inventario** | Cerca tra i manufatti salvati. Scorri verso il basso per caricare altri pezzi: non ci sono pagine da cambiare. |

### Home, Indietro e Impostazioni

**Home** si trova nella barra laterale e torna alla schermata iniziale. Le schermate non ripetono il pulsante Home. **Indietro** compare soltanto nei dettagli di personaggi e armi: torna alla vista precedente conservandone filtri e scorrimento. Gli elenchi, l’inventario, l’acquisizione e le pagine delle squadre si raggiungono dalla barra laterale. Le icone nei filtri di Personaggi e Armi indicano elemento o tipo di arma; il nome rimane disponibile nell’etichetta accessibile e nel suggerimento.

**Impostazioni** si trova in basso a sinistra, dentro la barra laterale, anche nelle schede. Sui display stretti resta raggiungibile con la sua icona e il suggerimento. Si apre sopra la schermata corrente: chiudendola ritrovi scheda, filtri e posizione. La lingua si sceglie solo nelle Impostazioni.

### Consulta e aggiorna le armi

Apri **Armi** dalla barra laterale. Combina ricerca, tipo e rarità; ordina per nome, uscita crescente/decrescente o rarità. Una data di uscita compare solo se fornita dalla fonte: le voci senza data restano in fondo a entrambi gli ordinamenti cronologici.

La scheda mostra ATT base con il livello indicato, statistica secondaria, passivo selezionabile da **R1 a R5**, materiali di ascensione e storia presenti nella fonte locale. Cambiare affinamento aggiorna il testo del passivo mostrato. Dati o immagini mancanti sono dichiarati; non vengono inventate statistiche o date.

Gli aspetti cosmetici delle armi sono distinti dalle armi con statistiche di combattimento: le **26 skin attualmente presenti, comprese quelle Stygian,** mantengono separate le versioni **4★ e 5★**. Le varianti elementali disponibili dipendono dalla singola voce della fonte; non tutte le voci sono dichiarate complete di sette immagini. Le immagini delle skin attuali sono incluse nel pacchetto; non vengono sostituite con immagini di altri elementi.

Per ottenere nuove schede o aggiornare il catalogo apri **Impostazioni → Aggiornamenti → Aggiorna archivio personaggi, armi e beta**, anche al primo utilizzo. Non ci sono pulsanti Aggiorna nelle singole schermate. Aprire una scheda salvata non avvia download.

### Aggiorna i dati o annulla

Tutti i comandi sono raccolti in **Impostazioni → Aggiornamenti**: archivio personaggi, armi e beta, catalogo Yatta, componenti di calcolo e aggiornamenti dell’app. Gli aggiornamenti dei dati aprono una finestra con avanzamento che blocca gli altri comandi. **Annulla** richiede l’arresto: la finestra rimane aperta finché il lavoro è terminato e i nuovi file temporanei sono stati rimossi. I dati precedenti restano conservati. Durante l’applicazione finale l’annullamento non è più disponibile; attendi il completamento. Non è prevista una funzione Pausa per questi aggiornamenti. L’avviso di annullamento si chiude automaticamente dopo **5 secondi**; premi **X** per chiuderlo prima, anche nelle Impostazioni. La scadenza riguarda soltanto l’avviso di annullamento: avanzamento attivo ed errori non vengono nascosti da questo timer.

Se il servizio non risponde, la finestra conserva il blocco e permette di riprovare la lettura dello stato. Un errore viene mostrato prima della chiusura. All’avvio l’app può ritrovare un’operazione locale già in corso; questo controllo non avvia un nuovo download.

### Personalizza la home e consulta gli abiti

Seleziona uno dei tre ritratti in evidenza e premi **Scegli personaggio**. Cerca il personaggio da mostrare: la scelta è salvata e cambia solo la home, non la squadra. Le schede in **Personaggi da esplorare** aprono direttamente il personaggio; **Ultime modifiche** apre il suo confronto beta già espanso.

Nella scheda, **Camerino** mostra l’abito selezionato nella parte inferiore. La splash art principale resta invariata. **Storia dell’abito** apre i testi completi.

### Personalizza le Impostazioni

- **Tema:** Scuro, Chiaro o Sistema.
- **Carattere dell’app:** Outfit, Fraunces o Space Grotesk; anteprima immediata e salvataggio automatico per tutta l’app.
- **Animazioni della home:** Attive, Ridotte o Segui il sistema.
- **Lingua:** disponibile solo qui, nella sezione Aspetto: italiano o inglese. Cambia interfaccia e contenuti tradotti disponibili.
- **Aggiornamenti → Controlla aggiornamenti dell’app:** scarica la versione firmata e riavvia. Build, squadre, inventario e impostazioni vengono conservati.
- **Aggiornamenti:** raccoglie i comandi per archivio personaggi, armi e beta, catalogo Yatta, componenti di calcolo e programma. Apri Gestisci componenti e catalogo per le operazioni sui dati di calcolo. Ogni comando avvia soltanto l’operazione scelta.

Le barre di scorrimento sono nascoste. Usa rotellina o touchpad; rimangono disponibili anche i normali comandi da tastiera.

### Acquisisci senza perdere le letture

**Solo lettura** è la modalità iniziale: selezioni tu i pezzi. **Automatica** seleziona e scorre nel gioco. Seleziona il primo manufatto da cui partire e scegli:

| Ambito | Cosa include |
| --- | --- |
| **Livello massimo** | 5★ +20 e 4★ +16. Attiva il filtro Livello massimo anche nel gioco. |
| **Non livellati** | Pezzi +0. |
| **Tutti i livelli** | Tutti i livelli, dall’artefatto selezionato. |

Verifica finestra e anteprima, imposta Partenza tra e passa al gioco prima della fine del conto alla rovescia. Non usare mouse, tastiera o RustDesk durante l’automazione. **Ctrl+Maiusc+X** oppure **Ferma** interrompono. Una pausa per lettura non confermata non significa che l’inventario sia finito. Se si verifica un errore, **Salva diagnosi** conserva ora anche il ritaglio della griglia e i dettagli della selezione, oltre all’ultima scheda letta. La targhetta New viene gestita soltanto quando il bordo e la sovrapposizione sono verificabili; selezioni ambigue restano bloccate.

Le secondarie indicate come **non attivate**, anche con l’indicatore a capo, sono anteprime e non vengono aggiunte alle statistiche attive. Il parser richiede valori espliciti e compatibili: non corregge numeri mancanti né accetta indicatori isolati o duplicati.

Nel caso verificato **DIF 21 → 2]**, il bordo entrava nel ritaglio destinato all’OCR. Il ritaglio ora esclude quel bordo. Questa correzione non aggiunge passaggi OCR o tentativi di lettura e non ricostruisce statistiche mancanti. La verifica riguarda schermate già salvate: non è una nuova scansione live.

**Scarta letture correnti** elimina soltanto la prova corrente. Inventario importato e scansioni già salvate restano conservati. **Importa queste letture** sostituisce l’inventario dell’app, mantenendo la copia precedente. Non modifica gli artefatti nel gioco.

Su Windows usa **Finestra senza bordi**. Su Linux la cattura attuale usa **X11/XWayland**. Lo scanner legge italiano e inglese. La modalità automatica invia input al gioco: non viene promessa assenza di rischio per l’account.

### Squadre salvate, esempi ed esportazioni

Il normale accesso a **Test squadre** ripristina configurazione e varianti salvate. Le squadre di esempio aprono una prova temporanea separata dal salvataggio automatico ordinario: il messaggio nella pagina lo segnala. Usa **Salva build** per conservare una variante e **Apri build** per ricaricarla. Se mancano i componenti, installali da Impostazioni → Aggiornamenti; il laboratorio richiede un’attivazione riuscita. Annullare non viene trattato come un’installazione completata.

Nell’app desktop, report, JSON e diagnosi scaricati vengono raccolti nella cartella **esportazioni** dell’app; controlla il percorso mostrato al termine. In un browser esterno vale la sua cartella di download. Esportare non sostituisce inventario o build salvate.

### Usa i manufatti nelle squadre

Apri **Ottimizza con i miei manufatti** nella squadra desiderata. Ogni pezzo fisico compare una sola volta nella squadra; squadre alternative possono riutilizzarlo e conservano build separate. La ricerca considera set, scaling e alternative 2+2. Controlla le protezioni per pezzi bloccati, equipaggiati fuori squadra o con proprietario non verificato.

**Ricalcola da zero** toglie la preferenza per la precedente proposta. Una proposta cambia la build locale solo dopo Applica; non equipaggia oggetti nel gioco. **Trovalo nel gioco** mostra set, slot, principale e secondarie da confrontare. Le medie Akasha sono riferimenti di una categoria specifica, non requisiti obbligatori o una classifica garantita.

### Leggi il riepilogo aggiornato e confronta le novità

La home conta tutti i manufatti presenti nel GOOD importato, inclusi i +0, e aggiorna il totale quando vi ritorni. Le anteprime inventario mostrano sei schede per riga su desktop; le squadre di esempio quattro. Su schermi più stretti la disposizione si adatta.

Le schermate caricano stili condivisi, caratteri e preferenze di aspetto prima della prima visualizzazione; la barra superiore opaca resta alta 76 pixel e riprende il colore della barra laterale. Nelle Novità beta le revisioni restano separate, senza una cornice aggiuntiva intorno alla pagina. Apri un confronto: Prima e Dopo occupano la larghezza del contenuto e si distinguono con etichette e colori, anche nel tema chiaro.

Il diagnostico OCR 11 è stato riprodotto e corretto su immagini salvate: il bordo verificato viene escluso dal corpo della scheda e le cifre restano soggette a validazione rigorosa. La verifica offline non sostituisce un nuovo test nel gioco o una prova nativa Windows. Dati e immagini dell’archivio si scaricano soltanto tramite il comando esplicito in Impostazioni → Aggiornamenti.

### Skin delle armi senza cache

La versione 2.10.5 include le immagini delle 26 skin attuali e dei loro aspetti elementali. Le immagini scaricate valide restano prioritarie; se mancano o sono danneggiate, viene usata la copia verificata inclusa nell’app. Per vedere questa correzione aggiorna il programma e riapri Armi. Non serve avviare lo scanner o sostituire l’inventario.

### Filtri e colori del catalogo

Personaggi e Armi raccolgono ricerca, selettori e Azzera filtri nella barra iniziale. Le icone degli elementi e dei tipi di arma sono separate dai menu e applicano gli stessi filtri. Su finestre larghe, dopo aver superato tutta la barra scorrendo, i comandi passano in una colonna riservata tra il menu principale e il catalogo. Tornando in alto riprendono la posizione iniziale; le finestre strette mantengono il layout orizzontale adattabile. I simboli elementali e le righe della tabella richiamano i colori degli elementi, mentre le carte mantengono uno sfondo delicato.

### Avvio, filtri e confronti

Durante il ripristino della home appare un caricamento unico. La pagina viene mostrata dopo aver ripristinato il personaggio selezionato, il carattere e le immagini essenziali. Se il caricamento non si completa, usa Ricarica. Negli archivi non serve selezionare Stabile/Beta: le schede beta restano accessibili dalla sezione Novità beta. I filtri laterali sono vicini ai bordi e conservano spazio dedicato. Nei confronti, soltanto le parole effettivamente cambiate sono evidenziate in blu in entrambi i testi.

### Armi di tutte le rarità

Il pacchetto include dati in italiano e inglese e immagini verificate per il catalogo attuale: armi, aspetti e materiali. Le armi da una a cinque stelle usano bianco, verde, blu, viola e oro. Le armi di base senza statistica secondaria o passiva lo dichiarano. Sword of Descension, Kagotsurube Isshin e Predator riportano soltanto R1 come nella fonte; Exaiphanes Blade non elenca costi di ascensione nella fonte. Non vengono inventati affinamenti o materiali.

### Scorrimento automatico Linux

La scansione riutilizza il dispositivo della rotella per la durata della sessione: il secondo e i successivi comandi non ripetono la registrazione iniziale. Stop chiude il dispositivo; i controlli sulla finestra e sulla selezione restano attivi. La verifica della stabilità dopo lo scorrimento e l’OCR restano invariati. Tutti i comandi e le ripetizioni restano attivi. Il risparmio riguarda le attese native; il tempo totale dipende anche dal computer e dalle immagini.

### Leggere i valori e le modifiche

Negli effetti delle armi, percentuali, durate e quantità sono verdi. Il colore viene applicato al valore originale della fonte senza modificarlo; gli affinamenti disponibili aggiornano gli stessi valori. Nei confronti beta un algoritmo esatto distingue le parole cambiate anche nei testi lunghi. I pannelli restano neutri e solo i segmenti diversi sono blu. Un eventuale limite di elaborazione è dichiarato, senza evidenziare interi blocchi come se fossero cambiati.

La rotella mantiene direzione, numero di passi, ordine e comandi identici consecutivi. Il riutilizzo del dispositivo evita la registrazione ripetuta; non elimina l’azione. Restano 100 ms nativi e 450 ms di stabilizzazione visiva per comando, oltre a cattura ed elaborazione. Non viene promesso uno scorrimento istantaneo senza misure nel gioco.
<!-- CURRENT-GUIDANCE:END -->

![Settings](images/settings.jpg)

![Acquire](images/scanner.jpg)


![Armi](images/weapons-it.jpg)

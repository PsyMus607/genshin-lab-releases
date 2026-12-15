# Genshin Lab — Guida illustrata 2.10.75

[English](GUIDE.en.md) · [Presentazione](../README.md)

<!-- CURRENT-GUIDANCE:START -->
## Consigli per la versione attuale

## Inizia qui

La 2.10.75 riunisce archivio, acquisizioni, calcoli, consigli, materiali e Teyvat Analytics. Le immagini con account, inventari e obiettivi sono esempi dimostrativi, non dati pubblicati di un utente.

**Primo utilizzo:** apri l’app → consulta Personaggi e Armi → acquisisci o controlla i tuoi dati → apri Consigli utili → scegli una squadra e pianifica i materiali. Le proposte non equipaggiano oggetti e non spendono risorse nel gioco.

| Voglio… | Dove andare |
| --- | --- |
| Consultare statistiche e materiali | Personaggi / Armi |
| Leggere le differenze dei dati beta | Novità beta |
| Esplorare storia e luoghi | Teyvat Analytics |
| Provare una build o una squadra | Test squadre |
| Capire cosa migliorare o per chi pullare | Consigli utili |
| Importare ciò che possiedo | Acquisisci |
| Cercare i manufatti salvati | Inventario |
| Cambiare lingua, aspetto o aggiornare | Impostazioni |

## 1. Installazione e aggiornamento

Scarica **un solo installer per il tuo sistema** dalla [release 2.10.75](https://github.com/PsyMus607/genshin-lab-releases/releases/tag/v2.10.75). Non serve scaricare manualmente i file tecnici `update.json` e `.sig`.

- **Linux x86_64:** salva l’AppImage, abilita l’esecuzione nelle proprietà del file e avviala. Se hai già Genshin Lab, preferisci l’aggiornamento dall’app e continua a usare il collegamento abituale.
- **Windows x64:** apri l’installer `.exe` e segui la procedura. Non eliminare le cartelle dei dati per aggiornare. L’acquisizione automatica di armi e personaggi rimane un’anteprima Linux; non viene presentata come scanner Windows verificato.

### Aggiornare dall’app, passo per passo

1. Apri **Impostazioni** dal menu laterale.
2. In **Aggiornamenti dell’app**, premi **Controlla aggiornamenti dell’app**.
3. Se compare una nuova versione, premi **Scarica e riavvia** e attendi download, verifica della firma e riavvio. Non chiudere il computer durante l’installazione.
4. Se trovi un download già pronto dopo una precedente interruzione, premi **Installa e riavvia**.
5. Dopo il riavvio controlla la versione e ritrova build, squadre, inventario e impostazioni. Il banner di avvio offre lo stesso aggiornamento; chiuderlo non elimina la possibilità di aggiornare dalle Impostazioni.

![Impostazioni attuali, catturate dalla 2.10.75 Linux senza dati account](images/settings-2.10.75-it.jpg)

**Aggiornare l’app e aggiornare i dati sono due cose diverse.** Il primo aggiorna il programma; **Aggiorna archivio personaggi, armi e beta** aggiorna i cataloghi. **Gestisci componenti e catalogo** riguarda i componenti dei calcoli, non le tue acquisizioni personali.

### Perché il download è più piccolo

Il core Linux pesa **436,7 MiB**, quello Windows **303,0 MiB**. Il modello italiano è un componente separato di **212,1 MiB**, conservato tra gli aggiornamenti. Il primo utilizzo su una macchina senza modello richiede anche questo download: il totale iniziale non coincide con il solo installer.

Il modello già presente viene verificato e recuperato dall’installazione precedente. Quando manca, l’app lo scarica da GitHub; una volta preparato, **la traduzione funziona offline**. Nessun testo viene inviato a un servizio di traduzione. Le pagine online di Teyvat Analytics richiedono comunque Internet per essere caricate. Non eliminare la cartella dei componenti pensando che sia una cache inutile.

## 2. Personaggi, armi e novità beta

**Personaggi:** usa ricerca, filtri e ritratti per aprire una scheda; consulta statistiche, talenti, costellazioni e materiali disponibili. Il catalogo descrive il gioco: non prova che tu possieda il personaggio.

**Armi:** filtra tipo e rarità, poi consulta statistiche e rifiniture. I consigli basati sul tuo account usano le copie acquisite, comprese quelle non equipaggiate, mantenendo livello e rifinitura. Le armi 1★ e 2★ non sono proposte come equipaggiamento consigliato.

![Archivio armi](images/weapons-it.jpg)

**Novità beta:** scegli Personaggi, Armi o Manufatti; apri una voce e confronta **Prima / Dopo**. L’indice porta alla parte modificata. Un testo rimosso non dimostra da solo un nerf, e dati beta non equivalgono a una conferma ufficiale.

![Confronto delle novità beta](images/it/beta-weapons-2.10.59.png)

## 3. Acquisisci: quattro percorsi separati

Apri **Acquisisci**, poi scegli **Artefatti**, **Armi**, **Personaggi** oppure **Materiali**. **Indietro** torna alla scelta; con un’acquisizione attiva, attendi prima l’arresto reale.

![Le quattro scelte di Acquisisci](images/acquire-workspace-it.png)

Prima di una scansione apri la schermata richiesta nel gioco e segui le indicazioni dell’app. L’automazione usa mouse e tastiera: lasciali liberi durante la prova. **Ferma** o **Ctrl+Maiusc+X** interrompe l’acquisizione. Se compare un errore, usa **Salva diagnostica**: inviala privatamente, non come allegato pubblico di GitHub.

- **Artefatti:** acquisisce i pezzi per l’Inventario. I controlli e lo scanner esistenti non vengono sostituiti da questa release.
- **Armi:** legge le copie con livelli e rifiniture; la scansione ordinata si ferma incontrando un’arma 2★. Non basta il nome dell’arma equipaggiata per rappresentare tutte le copie possedute.
- **Personaggi:** legge livello, costellazioni e i tre talenti dai riepiloghi. Una nuova scansione usa l’account visibile all’avvio; riprendere una sessione resta legato all’account di quella sessione. Non cambiare account durante la scansione.

![Dati dei personaggi acquisiti, esempio dimostrativo](images/acquire-characters-it.png)

Per correggere un dato usa **Modifica dati senza nuova scansione**. Inserisci il livello base dei talenti 1–10: i bonus delle costellazioni sono gestiti internamente. Le letture originali restano conservate; un dato incerto non deve essere trasformato in una certezza. **Pianifica materiali** apre il planner del personaggio.

## 4. Inventario e prove delle build

In **Inventario** cerca e filtra i manufatti salvati per trovare i pezzi. In **Test squadre** apri un modello disponibile, configura personaggi, costellazioni, talenti, armi, set e statistiche; confronta i risultati mantenendo coerente la rotazione.

![Inventario con dati dimostrativi](images/inventory.jpg)

I calcoli sono locali e dipendono dal modello disponibile. Un personaggio nel catalogo non implica una formula di danno completa. Una ricerca delimitata propone alternative utili, ma non dimostra il miglior equipaggiamento fra ogni combinazione possibile. Nessuna modifica viene applicata automaticamente al gioco.

## 5. Consigli utili: dal tuo account alle squadre

Apri **Consigli utili → Il mio account**. Controlla ritratti, livelli, costellazioni, talenti e copie delle armi; premi **Analizza il mio account** o **Ricalcola account** quando i dati cambiano. Il calcolo mostra fase e avanzamento reale; **Interrompi** termina il lavoro.

![Consigli utili con dati dimostrativi](images/account-workspace-it.jpg)

Le squadre con equipaggiamento posseduto richiedono copie arma e manufatti distinti validi: una stessa copia non può essere assegnata a due compagni. I riferimenti teorici sono distinti dai risultati sostenuti dall’inventario. **Vedi miglioramenti** confronta gli investimenti supportati; **Pianifica materiali** riusa il planner. Le percentuali sono confrontabili soltanto con ipotesi e rotazioni compatibili.

## 6. Banner attuali, futuri e costellazione oppure R1

In **Consigli utili → Banner**, scegli il server ufficiale corretto, poi **Banner attuali** oppure **Banner futuri**. **Aggiorna banner** controlla gli annunci; in caso di errore la copia precedente rimane segnalata come non aggiornata. I 4★ condivisi nello stesso periodo non vengono ripetuti inutilmente.

![Banner e consigli](images/account-banners-it.jpg)

Premi **Calcola chi conviene** per leggere priorità, compagni disponibili e ragioni legate al tuo account. Anche conservare i desideri può essere un risultato sensato. **Confronto con gli altri personaggi e armi** e **Copie arma considerate** permettono di capire il contesto.

**Costellazione o arma?** confronta la prossima costellazione con l’arma proposta R1 quando esistono scenari modellati confrontabili. Puoi aprirlo anche da un personaggio in **Rotazioni e video**, fuori dai banner. Non significa che l’arma sia ora disponibile, né garantisce un risultato o un costo dei desideri. C6 non genera una proposta C7. Annunci non confermati e meccaniche non calcolabili restano tali.

## 7. Rotazioni e video

Apri **Consigli utili → Rotazioni e video**, seleziona un **Personaggio** e scegli **Tutti i team consigliati** oppure **Con i miei personaggi**. Il secondo filtro richiede le quattro identità acquisite: non certifica da solo armi, set o altre condizioni della variante.

![Rotazioni numerate e riferimenti video](images/account-guides-it.jpg)

Le schede numerate indicano l’ordine dei personaggi e delle azioni. Leggi i **Requisiti della variante** prima di usare la sequenza; apri i video per vedere l’esempio della fonte. Le istruzioni sono riferimenti documentati, non una riproduzione automatica nel gioco o una rotazione garantita per ogni build.

## 8. Materiali e farming: creare un obiettivo

1. Apri **Acquisisci → Materiali** oppure **Pianifica materiali** da un personaggio.
2. Scegli il personaggio tramite ritratto e imposta livello e talenti desiderati.
3. Crea l’obiettivo dai dati locali e inserisci le scorte già possedute. Se il valore è incerto, controllalo nel gioco.
4. In **Personaggi e materiali da mostrare nell’HUD**, attiva i piani e spunta soltanto i materiali che vuoi vedere.

![Planner materiali](images/materials-it.png)

Più personaggi condividono le stesse scorte: non vengono create copie separate della tua quantità per ogni piano. **Obiettivo salvato** sceglie cosa modificare, senza disattivare automaticamente gli altri. La spunta gestisce la visibilità; il cestino elimina un piano dopo conferma, conservando scorte e storico.

### Alchimia: scorte e materiali creabili

Il numero con **Bonus alchimia** può mostrare posseduti più creabili dalle eccedenze delle rarità inferiori. La dicitura distingue il potenziale. La barra e le scorte reali non diventano materiali creati: averne tre verdi non significa aver già fabbricato un blu. Disattiva Bonus alchimia per leggere soltanto il posseduto. Non vengono eseguite conversioni nel gioco.

## 9. Barra nel gioco: posizione, dimensioni e lettura

Nell’editor **Posizione e dimensione della barra**, trascina la barra sulla schermata di esempio Genshin. I lati cambiano larghezza o altezza separatamente; gli angoli entrambe. Premi **Salva posizione**. **Centra in alto** ripristina il formato automatico. Puoi preparare il layout anche a gioco chiuso.

![Editor della barra su una schermata di gioco](images/hud-editor-it.png)

Scegli **Mostra nomi**, **Barre di avanzamento**, **Bonus alchimia** e **Mostra completati**. In **Durante il gioco** seleziona la finestra Genshin e la visibilità desiderata; **Tieni visibile la barra** abilita la presenza continua. Avvia la lettura **prima** di raccogliere e verifica che la finestra sia rilevata.

Il lettore locale osserva le notifiche sullo schermo: non legge memoria o file del gioco. Non è un inventario onnisciente: materiali spesi, notifiche mancate o cifre ambigue possono richiedere una correzione manuale. Un obiettivo salvato, da solo, non avvia il lettore. **Aggiorna elenco** riprova la ricerca delle finestre; se il gioco è minimizzato ripristinalo. Le opzioni avanzate e **Salva diagnostica** sono richiudibili.

Su Linux il posizionamento libero usa X11/XWayland. Su Windows la lettura materiali richiede anche Microsoft Visual C++ x64 Runtime. Piani, scorte e impostazioni sono salvati per i riavvii.

## 10. Teyvat Analytics e panorami

Apri **Teyvat Analytics** per ricerca, storia, approfondimenti, cronologia e grafo. I contenuti online richiedono rete; la traduzione italiana usa il modello locale preparato in precedenza. La traduzione è automatica: controlla nomi e passaggi importanti, e usa l’originale quando necessario.

![Teyvat Analytics](images/teyvat-analytics.jpg)

Nel tour scegli una regione, poi un luogo nel relativo elenco. I punti 360° permettono di ruotare la visuale; una località con una sola immagine non diventa un panorama completo. **Schermo intero** nasconde i comandi e lascia la visuale; **Esc** torna alla finestra. Le frecce della tastiera passano fra i luoghi. Non è una ricostruzione navigabile continua dell’intero mondo.

![Tour locale](images/local-tour.jpg)

## 11. Aspetto, dati e piccoli problemi

In **Impostazioni** scegli lingua, tema, carattere e animazioni. La home permette di cambiare i personaggi in evidenza e consultare il Camerino. Queste preferenze restano salvate.

| Problema | Cosa fare |
| --- | --- |
| Gioco non rilevato | Ripristina la finestra, premi Aggiorna elenco e controlla la finestra selezionata |
| Scansione ferma o dato incerto | Ferma, salva la diagnostica e controlla il dato; non ripetere comandi a caso |
| Barra assente | Controlla piani attivi, materiali visibili, modalità di visibilità e finestra rilevata |
| Calcolo non disponibile | Verifica se esiste un modello compatibile; catalogo e formule sono distinti |
| Traduzione non pronta | Lascia completare il primo download del modello; dopo la preparazione non serve rete per tradurre |
| Aggiornamento fallito | Conserva dati e diagnostica; non cancellare manualmente le cartelle personali |

## 12. Cosa è stato verificato per questa release

Linux: avvio dell’AppImage installata, 13 schermate, lettura dei dati locali, un calcolo delimitato, impostazioni e traduzione locale. Verificati firma, hash e percorso di aggiornamento in ambiente isolato. Nessun dato account viene incluso nella release. Lo scanner degli artefatti rimane intatto.

**Windows:** installer compilato ed estratto, integrità del contenuto e metadati verificati. Non è stata eseguita una prova nativa Windows di installazione, aggiornamento o gioco. La pubblicazione è autorizzata con questo limite dichiarato; non sostituisce il test sul PC Windows. Le prove Linux non certificano ogni squadra, video o scansione dal vivo.

<details>
<summary>Approfondimenti tecnici e correzioni delle acquisizioni</summary>

### Modello di traduzione permanente

La traduzione usa lo stesso modello locale. Se il modello è già presente nella vecchia installazione viene verificato e recuperato. In una nuova installazione, il primo utilizzo della traduzione scarica il modello firmato da GitHub; una volta installato non serve una connessione per tradurre. L’archivio può essere conservato nella cache dedicata per una reinstallazione senza rete. Gli aggiornamenti dell’app non cancellano il modello. Nessun account o abbonamento è richiesto.

## Acquisisci e materiali

La pagina **Acquisisci** contiene quattro scelte illustrate: **Artefatti**, **Armi**, **Personaggi**, **Materiali**. Ogni sezione dispone di **Indietro**. Con una scansione in avvio o attiva, il ritorno attende l’arresto reale.

![Acquisisci](images/acquire-workspace-it.png)

**Personaggi** mostra ritratto, livello, costellazioni e tre talenti. **Modifica dati senza nuova scansione** conserva le letture originali; per modificare l’investimento nei talenti inserisci il livello base 1–10. Il bonus delle costellazioni viene calcolato internamente. **Pianifica materiali** apre il planner con i dati acquisiti.

**Materiali e farming:** cerca il personaggio fra i ritratti, scegli livelli e talenti obiettivo. Le schede mostrano le immagini reali, il fabbisogno e le quantità modificabili. Le quantità condivise non vengono duplicate fra personaggi. Nascondere un materiale nell’HUD non lo elimina e non ferma il tracking.

![Materiali](images/materials-it.png)

**Posizione e dimensione della barra** usa una vera schermata di gioco Genshin salvata in locale, con minimappa, squadra e comandi visibili. Trascina l’HUD, usa i lati per cambiare larghezza o altezza separatamente, oppure gli angoli per entrambe e premi **Salva posizione**. Funziona anche a gioco chiuso; la barra di esempio usa lo stesso renderer dell’HUD. Mantieni **Mostra nomi**, **Barre di avanzamento**, **Bonus alchimia**, **Mostra completati** secondo necessità. Il bonus alchimia indica materiali creabili da scorte eccedenti, non quantità già possedute.

![Editor HUD](images/hud-editor-it.png)

**Durante il gioco:** seleziona la finestra Genshin e avvia la lettura prima di raccogliere. **Aggiorna elenco** cerca di nuovo le finestre disponibili. Se l’elenco è vuoto, la ricerca riparte automaticamente ogni tre secondi, soltanto con lettore fermo e pagina aperta. Ripristina il gioco se ridotto a icona. Errori di rilevamento sono visibili; non vengono inventate finestre. Durante aggiornamento o lettura il selettore è bloccato per non cambiare destinazione per errore. Il lettore locale osserva le notifiche; non legge la memoria del gioco o i suoi file. **Ferma** o **Ctrl+Maiusc+X** interrompe la lettura. Riquadro letto, storico e **Salva diagnostica** si trovano in **Diagnostica e impostazioni avanzate**. Materiali spesi e quantità ambigue richiedono controllo manuale.

Quantità, piani e posizione rimangono al riavvio. La verifica di questa versione riguarda UI, persistenza e dati locali isolati; non introduce una nuova prova completa su tutti i personaggi o una prova nativa Windows. L’acquisizione automatica armi/personaggi rimane un’anteprima Linux. Su Windows il lettore materiali richiede anche Microsoft Visual C++ x64 Runtime.


### Piano visibile e forma della barra

**Obiettivo salvato** seleziona il piano da consultare o modificare; non disattiva gli altri personaggi. Il comando subito sotto indica **Non è nell’HUD · mostra…** per un piano inattivo: premilo per mostrarlo. I personaggi possono rimanere attivi insieme e condividono le scorte.

**Durante il gioco** indica anche la modalità di visibilità. **Tieni visibile la barra** passa esplicitamente alla visibilità continua. La modalità dopo una raccolta resta disponibile.

Nell’editor usa le otto maniglie: N/S modificano l’altezza, E/O la larghezza e gli angoli entrambe. Contenuto e icone si adattano senza deformazioni. **Salva posizione** conserva entrambe le dimensioni. Le vecchie impostazioni restano valide; **Centra in alto** ripristina il formato automatico.

Su Linux con DISPLAY l’AppImage utilizza X11/XWayland, necessario per il posizionamento libero dell’HUD. Nessuna modifica alla sessione grafica o ai file di Genshin.


- **Filtri acquisiti:** cerca per nome o ID, elemento, tipo di arma e rarità; puoi cambiare ordinamento, vista o azzerare i filtri.
- **Novità beta:** Mostra separa Personaggi, Armi e Manufatti. I dati senza rarità verificata restano neutri; una descrizione rimossa non equivale automaticamente a un nerf.

## Novità beta

Apri una voce per confrontare Prima e Dopo. L’indice porta alle sezioni interessate; i parametri e i campi originali restano richiudibili. Sono mostrate le modifiche salvate: un campo mancante non dimostra l’assenza di un’abilità.

![Novità beta](images/it/beta-weapons-2.10.59.png)


**Bonus alchimia nell’HUD:** il numero mostra posseduti più creabili, con la dicitura **con alchimia**. La barra e le scorte salvate restano riferite ai materiali realmente posseduti. Disattivando Bonus alchimia il numero mostra solo le scorte reali.


### Eliminare un piano materiali

In **Personaggi e materiali da mostrare nell’HUD**, il cestino accanto a ogni piano diventa rosso al passaggio del mouse. Premi **Elimina** per confermare oppure **Annulla**. La spunta gestisce solo la visibilità. Eliminare un piano rimuove i requisiti di quella raccolta, conservando scorte condivise, storico e acquisizioni. Puoi eliminare anche tutte le prove: dopo l’ultimo piano la pagina resta pronta per crearne uno nuovo. Salva o ricarica eventuali quantità modificate prima di eliminare un piano.

![Eliminazione piano](images/material-plan-delete-it.png)



## Consigli per il tuo account

Apri **Consigli utili → Il mio account**. La schermata contiene **Il mio account**, **Banner**, **Rotazioni e video** e funziona anche senza una squadra già aperta.

![Consigli account](images/account-workspace-it.jpg)

**Analizza il mio account** legge personaggi, armi, inventario e squadre salvate. I modelli installati vengono elaborati uno alla volta in contesti separati; la squadra aperta e i suoi salvataggi non cambiano. **Interrompi** o **Chiudi** termina il calcolo. Ogni personaggio acquisito resta consultabile, anche se non dispone di una formula supportata.

La classifica basata sull’equipaggiamento posseduto richiede quattro copie arma e venti manufatti distinti validi. Sono considerate le copie qualificate3/4/5★, anche non equipaggiate, mantenendo raffinamento, livello e ascensione:80/80 e80/90 sono distinti. Le copie occupate da un compagno non vengono duplicate; uno scambio deve essere compatibile. Le proposte non si applicano automaticamente al gioco.

I riferimenti teorici e i modelli beta/futuri sono separati dai consigli per la versione attuale. Le ricerche congiunte dei manufatti hanno un massimo di1000 valutazioni per squadra e sono delimitate; non garantiscono l’ottimo globale. Personaggi o meccaniche non modellati restano esplicitamente non calcolabili.

**Vedi miglioramenti** confronta i personaggi al livello90 e i talenti base10/10/10, conservando armi e manufatti selezionati. Le priorità separano contributi del personaggio e talenti. **Pianifica materiali** riusa il planner. Le percentuali richiedono rotazione e durata confrontabili; recupero energia, sopravvivenza ed esecuzione non sono completamente simulati.

## Banner aggiornabili

![Banner](images/account-banners-it.jpg)

Il servizio ufficiale viene consultato senza account o UID. Puoi scegliere Europa, America, Asia oTW/HK/MO. La scheda controlla una cache più vecchia di un’ora; **Aggiorna banner** esegue un controllo esplicito. Un errore conserva la copia precedente, etichettata come non aggiornata. Gli orari sono quelli del server ufficiale indicato, con offsetUTC esplicito.

I banner attivi compaiono prima degli annunci futuri. Armi, Desiderio delle cronache e annunci con date ancora non numeriche sono consultabili separatamente. La fonte ufficiale non conferma i banner di Yuuki.

Le schede5★/4★ distinguono posseduto, lettura incerta e assenza verificabile soltanto con copertura completa. Indicano compagni disponibili, opportunità nei template modellati e sinergie condizionali basate su fonti. Una squadra teoricamente completata non dimostra l’equipaggiamento posseduto o un guadagno di danno.

**Costellazione o arma?** usa soltanto gli scenari modellati disponibili, normalizzando le armi a90 e l’arma propostaR1. Non è lo stesso scenario del farming massimo: qui la normalizzazione è dichiarata. C6 non produceC7; nessuna percentuale a rotazione cambiata. Se server o annunci cambiano, i vecchi confronti vengono invalidati. Non vengono stimate spese, probabilità o garanzie di ottenere uno specifico4★.

## Rotazioni e video

![Rotazioni e video](images/account-guides-it.jpg)

Scegli una squadra analizzata oppure consulta le varianti documentate. I requisiti controllano i quattro personaggi, il protagonista, costellazioni, armi, set e assi quando richiesti dalla fonte. La versione opaca del modello non viene equiparata automaticamente alla patch ufficiale.

Il catalogo comprende13 varianti documentate. Le34 voci preset ricevono uno stato esplicito: beta, riferimento esterno o guida correlata. Non tutte hanno un ordine completo verificato. Le sequenze vengono da fonti originali, non dai tempi dei colpi simulati o dal titolo di un video. I collegamenti video conservano autore, copertura e requisiti; i metadati sono stati verificati, i video non visionati.

Ricalcola dopo avere modificato i dati acquisiti o i componenti. I risultati numerici sono limitati ai modelli disponibili: questo aggiornamento non aggiunge una formula verificata per ogni personaggio del gioco. Le correzioni dei12 casi dello scanner personaggi e le prove nativeWindows restano interventi distinti.


### Consigli utili, nel menu laterale

Apri **Consigli utili** direttamente dal menu. **Il mio account** presenta ritratti, livelli, costellazioni e talenti salvati. **Analizza il mio account** usa gli stessi modelli locali e non cambia equipaggiamenti. Durante il calcolo sono visibili fase, modelli completati e tempo trascorso.

**Banner** mostra le immagini degli annunci ufficiali con ruolo e condizioni dei personaggi. I4★ condivisi fra banner con lo stesso periodo compaiono una volta sola; quelli diversi restano nel rispettivo banner. **Rotazioni e video** contiene ricerca squadra, selezione illustrata e passaggi numerati. Requisiti restano visibili; fonti e dettagli tecnici sono richiudibili.


### Priorità per i tuoi desideri

In **Consigli utili → Banner**, scegli **Banner attuali** o **Banner futuri**, poi premi **Calcola chi conviene**. Il risultato spiega a chi dare priorità, in quale squadra e perché; può anche consigliare di conservare i desideri. Non scambia l’assenza di un modello per una dimostrazione che un personaggio sia scarso. **Confronto con gli altri personaggi e armi** contiene le altre opzioni; **Copie arma considerate** mostra anche rifiniture e copie distinte.

Il confronto dei potenziamenti parte dalla migliore alternativa posseduta supportata al potenziale livello90, con il suo vero raffinamento; la nuova arma è simulataR1. Il livello corrente rimane indicato. I risultati numerici richiedono quattro armi reali distinte e venti manufatti; le nuove acquisizioni senza un danno verificato restano valutazioni di composizione. Le percentuali sono contestuali ai modelli disponibili, non una classifica universale o una stima del costo dei desideri. I4★ sono vantaggi secondari, non bersagli garantiti.

![Banner futuri](images/account-future-it.jpg)

Le fonti pubbliche aggiuntive sono HoyoBuild e gacha.fyi; le proiezioni riportate da altre fonti restano etichettate. L’aggiornamento delle previsioni conserva la copia precedente come obsoleta se il sito cambia formato o la lista non è corroborata. Una fonte fresca non rende fresca un’altra fonte scaduta. Le formazioni4★ o le armi non annunciate non vengono inventate.

### Trova i team di un personaggio

In **Rotazioni e video**, scegli un nome nel selettore **Personaggio**: trovi anche le squadre in cui quel personaggio è un supporto. **Tutti i team consigliati** unisce i preset esistenti, le varianti guida e le analisi del tuo account; non enumera tutte le combinazioni teoriche del gioco. **Con i miei personaggi** mantiene le squadre con quattro identità acquisite e verificate, escludendo quelle future/beta. I compagni mancanti o non verificati sono indicati; costellazioni, arma, set e condizioni della variante restano un controllo distinto.


### Costellazione oppure arma R1, anche fuori banner

Scegli il personaggio in **Rotazioni e video**, seleziona la composizione e premi **Confronta costellazione e R1**. Le due schede confrontano la costellazione successiva e l’arma propostaR1 con la stessa alternativa posseduta di riferimento; livello90 è una proiezione delle armi con le rifiniture realmente acquisite. Se sei giàC6, non viene proposta una C7. L’arma proposta è quella di riferimento del modello, non una conferma di disponibilità nel banner né una garanzia di costo in desideri. I risultati restano stime condizionali alla build.

Un cambio effettivo della rotazione o un’alternativa non calcolabile impediscono un vincitore diretto. Nel caso specifico verificato di Skirk C0→C1, i cinque colpi automatici aggiunti non sono nuovi comandi: una verifica del sorgente del modello attesta le azioni invariate. Altri effetti sconosciuti non ereditano questa eccezione. I requisiti C0–C1 delle guide descrivono soltanto la loro applicabilità.


### Identità della nuova scansione personaggi

Una nuova scansione usa l’account visibile all’avvio, senza vincolarlo a Yuuki o alla scansione precedente. La lettura dell’UID ufficiale separa le cifre sul fotogramma nativo prima di ridurre l’immagine e richiede due letture complete concordi. Cifre ambigue non vengono corrette usando l’account precedente. Un vero cambio account durante la scansione resta bloccato; la ripresa resta vincolata alla sessione e all’account originali.

La verifica della correzione usa i fotogrammi locali della scansione interrotta e test delle transizioni di account, senza controllare il gioco. Non equivale a una nuova scansione completa dal vivo. Nessuna modifica allo scanner degli artefatti.


### Costellazioni e livelli avanzati

La scansione distingue i lucchetti dai nodi accesi senza aprire ogni costellazione. Un riquadro vuoto non provaC0. Sono supportati livelli fino a100 e limiti95/100; una cifra dubbia non viene sostituita con il valore atteso. Le modifiche manuali conservano la scansione originale.

I profili rinominati sono associati al catalogo soltanto quando il testo del profilo e la fonte locale identificano un unico personaggio. Profili testualmente indistinguibili restano separati e non vengono assegnati per somiglianza. La lettura di un talento incerto non cancella i risultati verificati degli altri due. Un attacco normale colorato può includere bonus esterni: il livello base resta sconosciuto quando il riepilogo non basta.


### Salvataggio dei livelli95/100

Anche il registro della scansione accetta i livelli dei personaggi fino a100. Dopo un precedente errore **Invalid level**, riapri Genshin Lab e scegli una nuova scansione. Il limite90 delle armi rimane invariato. La verifica locale passa dai dati letti al registro su disco, dalla riapertura alla rilettura del prefisso e infine ai risultati restituiti alla pagina Personaggi. Non modifica l’account o le sessioni originali.


### UID disturbato da effetti luminosi

Se una lettura dell’UID differisce da quella iniziale, il controllo sospende gli input e acquisisce soltanto nuovi fotogrammi. Riparte dopo due letture consecutive concordi con l’identità iniziale. Il tentativo è limitato a18 campioni e rimane interrompibile; non corregge cifre e non cambia l’account di riferimento. Se l’identità resta diversa o non verificabile, la scansione si ferma. Il percorso ordinario con UID concorde mantiene una sola acquisizione, senza nuove attese per ogni personaggio.


### Prima riga delle armi

Corretto il rilevamento dei footer chiari sottili, che poteva scartare prima e quarta riga anche con la barra in cima. Le distanze delle otto colonne e delle righe, la posizione iniziale, i controlli di account e annullamento restano richiesti. Verifica sui fotogrammi salvati, non una nuova prova nel gioco.

</details>
<!-- CURRENT-GUIDANCE:END -->

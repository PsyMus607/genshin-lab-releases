# Genshin Lab — Guida all’uso

[English](GUIDE.en.md) · [Italiano](GUIDA.it.md)

<!-- CURRENT-GUIDANCE:START -->
## Consigli per la versione attuale

### Parti dalla home

Usa la barra laterale per scegliere una delle sei sezioni. Sui display stretti aprila con il pulsante menu. Archivio e dati già scaricati restano disponibili offline; il primo download dei componenti di calcolo richiede Internet.

| Sezione | Cosa puoi fare |
| --- | --- |
| **Personaggi** | Cerca per nome, elemento, arma e rarità. Ordina per uscita crescente/decrescente o 4★/5★. Apri talenti, costellazioni, materiali e statistiche. |
| **Armi** | Cerca per nome o ID; filtra per tipo con le icone e per rarità. Ordina per nome, rarità o data disponibile. Apri statistiche, affinamenti e materiali presenti nella fonte locale. |
| **Novità beta** | Apri una revisione, confronta prima/dopo e seleziona il ritratto per la scheda del personaggio. I dati beta possono cambiare. |
| **Test squadre** | Apri un laboratorio supportato, scegli la squadra e confronta equipaggiamento e danni. Se mancano i componenti, usa il pulsante di installazione nella stessa pagina. |
| **Acquisisci** | Scegli ambito, modalità, finestra e conto alla rovescia. Controlla l’anteprima prima di iniziare. |
| **Inventario** | Cerca tra i manufatti salvati. Scorri verso il basso per caricare altri pezzi: non ci sono pagine da cambiare. |

### Home, Indietro e Impostazioni

**Home**, a sinistra, torna alla schermata iniziale. **Indietro**, a destra, ripristina la vista precedente e il suo scorrimento. Le icone nei filtri di Personaggi e Armi indicano elemento o tipo di arma; il nome rimane disponibile nell’etichetta accessibile e nel suggerimento.

**Impostazioni** resta in alto a destra, anche nelle schede. Si apre sopra la schermata corrente: chiudendola ritrovi scheda, filtri e posizione. La lingua si sceglie solo nelle Impostazioni.

### Consulta e aggiorna le armi

Apri **Armi** dalla barra laterale. Combina ricerca, tipo e rarità; ordina per nome, uscita crescente/decrescente o rarità. Una data di uscita compare solo se fornita dalla fonte: le voci senza data restano in fondo a entrambi gli ordinamenti cronologici.

La scheda mostra ATT base con il livello indicato, statistica secondaria, affinamenti e materiali di ascensione quando disponibili. Dati o immagini mancanti sono dichiarati; non vengono inventate statistiche o date. **Aggiorna archivio** scarica i dati anche al primo utilizzo. Aprire una scheda salvata non avvia download.

### Aggiorna i dati o annulla

Gli aggiornamenti di archivio, novità beta, catalogo Yatta e componenti di calcolo aprono una finestra con avanzamento che blocca gli altri comandi. **Annulla** richiede l’arresto: la finestra rimane aperta finché il lavoro è terminato e i nuovi file temporanei sono stati rimossi. I dati precedenti restano conservati. Durante l’applicazione finale l’annullamento non è più disponibile; attendi il completamento. Non è prevista una funzione Pausa per questi aggiornamenti.

Se il servizio non risponde, la finestra conserva il blocco e permette di riprovare la lettura dello stato. Un errore viene mostrato prima della chiusura. All’avvio l’app può ritrovare un’operazione locale già in corso; questo controllo non avvia un nuovo download.

### Personalizza la home e consulta gli abiti

Seleziona uno dei tre ritratti in evidenza e premi **Scegli personaggio**. Cerca il personaggio da mostrare: la scelta è salvata e cambia solo la home, non la squadra. Le schede in **Personaggi da esplorare** aprono direttamente il personaggio; **Ultime modifiche** apre il suo confronto beta già espanso.

Nella scheda, **Camerino** mostra l’abito selezionato nella parte inferiore. La splash art principale resta invariata. **Storia dell’abito** apre i testi completi.

### Personalizza le Impostazioni

- **Tema:** Scuro, Chiaro o Sistema.
- **Carattere dell’app:** Outfit, Fraunces o Space Grotesk; anteprima immediata e salvataggio automatico per tutta l’app.
- **Animazioni della home:** Attive, Ridotte o Segui il sistema.
- **Lingua:** disponibile solo qui, nella sezione Aspetto: italiano o inglese. Cambia interfaccia e contenuti tradotti disponibili.
- **Controlla aggiornamenti dell’app:** scarica la versione firmata e riavvia. Build, squadre, inventario e impostazioni vengono conservati.
- **Dati e componenti:** controlla novità o apri Gestisci componenti e catalogo. Il programma, l’archivio e i componenti si aggiornano separatamente.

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

**Scarta letture correnti** elimina soltanto la prova corrente. Inventario importato e scansioni già salvate restano conservati. **Importa queste letture** sostituisce l’inventario dell’app, mantenendo la copia precedente. Non modifica gli artefatti nel gioco.

Su Windows usa **Finestra senza bordi**. Su Linux la cattura attuale usa **X11/XWayland**. Lo scanner legge italiano e inglese. La modalità automatica invia input al gioco: non viene promessa assenza di rischio per l’account.

### Squadre salvate, esempi ed esportazioni

Il normale accesso a **Test squadre** ripristina configurazione e varianti salvate. Le squadre di esempio aprono una prova temporanea separata dal salvataggio automatico ordinario: il messaggio nella pagina lo segnala. Usa **Salva build** per conservare una variante e **Apri build** per ricaricarla. Se mancano i componenti, il pulsante nella pagina li installa e apre il laboratorio solo dopo l’attivazione riuscita. Annullare non viene trattato come un’installazione completata.

Nell’app desktop, report, JSON e diagnosi scaricati vengono raccolti nella cartella **esportazioni** dell’app; controlla il percorso mostrato al termine. In un browser esterno vale la sua cartella di download. Esportare non sostituisce inventario o build salvate.

### Usa i manufatti nelle squadre

Apri **Ottimizza con i miei manufatti** nella squadra desiderata. Ogni pezzo fisico compare una sola volta nella squadra; squadre alternative possono riutilizzarlo e conservano build separate. La ricerca considera set, scaling e alternative 2+2. Controlla le protezioni per pezzi bloccati, equipaggiati fuori squadra o con proprietario non verificato.

**Ricalcola da zero** toglie la preferenza per la precedente proposta. Una proposta cambia la build locale solo dopo Applica; non equipaggia oggetti nel gioco. **Trovalo nel gioco** mostra set, slot, principale e secondarie da confrontare. Le medie Akasha sono riferimenti di una categoria specifica, non requisiti obbligatori o una classifica garantita.
<!-- CURRENT-GUIDANCE:END -->

![Settings](images/settings.jpg)

![Acquire](images/scanner.jpg)


![Armi](images/weapons-it.jpg)

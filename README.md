<div align="center">
  <img src="docs/images/paimon.png" width="112" alt="Paimon, la mascotte di Genshin Lab">
  <h1>Genshin Lab</h1>
  <p><strong>Personaggi, manufatti e squadre. Il tuo laboratorio per Genshin.</strong></p>
  <p>Un’app desktop in italiano e inglese: esplora i personaggi, segui le modifiche beta<br>e prova le tue build, con i dati salvati sul tuo computer.</p>
  <p><strong>Italiano</strong> · <a href="README.en.md">English</a></p>
  <p><a href="#scarica">Scarica</a> · <a href="#quattro-spazi-ununica-app">Scopri l’app</a> · <a href="docs/GUIDA.it.md">Guida rapida</a> · <a href="#aggiornamenti">Aggiornamenti</a></p>
</div>

![La home di Genshin Lab con la navigazione rapida](docs/images/home.jpg)

## Scarica

**Scegli un solo file, quello per il tuo sistema.** Runtime e componenti dell’interfaccia sono già inclusi.

| Linux x86_64 | Windows 10 / 11 x64 |
| :---: | :---: |
| **[Scarica AppImage](https://github.com/PsyMus607/genshin-lab-releases/releases/download/v2.9.14/Genshin-Lab-2.9.14-x86_64.AppImage)** | **[Scarica installer .exe](https://github.com/PsyMus607/genshin-lab-releases/releases/download/v2.9.14/Genshin-Lab-2.9.14-x64-Setup.exe)** |
| Rendi il file eseguibile e aprilo. | Apri il file e segui l’installazione per il tuo utente. |

[Novità della versione 2.9.14](https://github.com/PsyMus607/genshin-lab-releases/releases/tag/v2.9.14) · [Tutte le versioni](https://github.com/PsyMus607/genshin-lab-releases/releases)

<details>
<summary>Vedo anche update.json e update.json.sig: devo scaricarli?</summary>

No. Servono al controllo degli aggiornamenti e alla verifica della firma: li legge direttamente l’app. Per installare Genshin Lab basta il file Linux oppure Windows. Non occorrono script, archivi del codice sorgente o altri download manuali.

</details>

## Novità della 2.9.14

**Valuta la build direttamente dalla pagina della squadra.**

- Nuovo tasto Valuta la build accanto all’ottimizzatore: apre subito l’analisi dei quattro personaggi.
- Corretto il titolo dei manufatti importati in italiano e inglese.
- Confronto Akasha accessibile nella stessa finestra, senza modificare la build.

## Quattro spazi, un’unica app

| | |
| :--- | :--- |
| **Archivio personaggi**<br>Talenti, costellazioni, statistiche e materiali. Una scheda continua con l’illustrazione e lo sfondo del personaggio, colori legati all’elemento e valori consultabili per livello.<br><br>[![Archivio e sfondo di Kamisato Ayaka](docs/images/archive.jpg)](docs/images/archive.jpg) | **Modifiche beta**<br>Confronta le revisioni e apri le schede dei personaggi interessati. I dati beta sono provvisori; i confronti originali possono essere in inglese.<br><br>[![Confronto delle modifiche beta](docs/images/beta.jpg)](docs/images/beta.jpg) |
| **Test squadre**<br>Scegli una composizione, modifica armi, costellazioni e manufatti e confronta i risultati. Le squadre preimpostate restano disponibili come punto di partenza.<br><br>[![Il laboratorio delle squadre](docs/images/teams.jpg)](docs/images/teams.jpg) | **Acquisisci artefatti**<br>Leggi le schede dall’inventario del gioco in italiano o inglese. Sola lettura predefinita, modalità automatica selezionabile e letture salvate per riprendere il lavoro.<br><br>[![La pagina di acquisizione dei manufatti](docs/images/scanner.jpg)](docs/images/scanner.jpg) |

Il progetto nasce per riunire strumenti che uso per conoscere i personaggi e provare le squadre, senza perdere le configurazioni tra una sessione e l’altra. **Genshin Lab è un progetto personale di PsyMus.**

## Inizia in tre passi

1. **Installa l’app** con il file del tuo sistema.
2. **Scarica i dati che ti servono.** Per il calcolatore: Test squadre → Installa e apri Test squadre. Download, attivazione e apertura avvengono automaticamente. Per le schede: Archivio personaggi → Aggiorna archivio.
3. **Scegli una sezione dalla home.** Puoi esplorare l’archivio, leggere le novità, configurare un team oppure acquisire i tuoi manufatti.

Il primo download dell’archivio mostra una barra con fase e conteggio. I personaggi compaiono appena le schede sono pronte, mentre le immagini continuano a scaricarsi. Alla riapertura vengono usati i dati salvati: non si riscarica tutto.

I ritratti scaricati nell’archivio sono condivisi anche con il selettore delle squadre e i calcolatori.

Una volta scaricati, i dati locali sono consultabili offline. I download iniziali e gli aggiornamenti richiedono Internet.

**[Apri la guida con i passaggi completi →](docs/GUIDA.it.md)**

**Scanner su Windows:** usa Genshin in **Finestra senza bordi**, invece di schermo intero esclusivo. Prima di avviare premi **Controlla anteprima**: devono essere visibili il gioco e la scheda del manufatto. Lo schermo intero esclusivo può impedire la cattura o l’interazione con la finestra. Su Linux questa indicazione non cambia la modalità che funziona già sul tuo sistema. Controlla la versione installata in **Impostazioni** prima di segnalare un problema.

## Il tuo inventario, per tutta la squadra

Apri **Inventario** dalla barra in alto, anche dalla home. Cerca per set, pezzo o proprietario e filtra per slot e stato. Sfoglia i manufatti importati con icone, statistiche, livello e proprietario. Anche i pezzi +0 o esclusi dal calcolo restano visibili, con il motivo dell’esclusione.

Da **Test squadre → Ottimizza con i miei manufatti** puoi cercare un’assegnazione congiunta per i quattro personaggi: ogni pezzo fisico viene usato una sola volta. Controlla la proposta e il DPS prima di applicarla alla build locale. La ricerca è euristica; il gioco non viene modificato.

![Inventario con icone e statistiche](docs/images/inventory.jpg)

L’arancia 🍊 nel selettore segnala un personaggio presente soltanto nei dati beta. Il contrassegno sparisce quando l’archivio aggiornato lo include nella versione pubblicata.

Se una lettura non viene verificata, lo scanner conserva il punto di pausa senza saltare il pezzo. **Salva diagnosi** esporta il ritaglio di quella scheda, il testo riconosciuto e la calibrazione per analizzare l’errore. Nessuna scansione completa è necessaria per segnalare un problema.

La ricerca rispetta ora i **set completi e lo scaling del personaggio**: le principali vengono filtrate prima del confronto DPS. Confronta automaticamente build da quattro pezzi e combinazioni 2+2 utili al personaggio, tenendo conto dei pezzi condivisi dalla squadra. Se mancano pezzi adatti, compare una spiegazione. Le assegnazioni restano uniche per tutta la squadra.

Ogni squadra alternativa conserva la propria build. Puoi riutilizzare gli stessi manufatti in squadre diverse: restano vietati i duplicati dentro la stessa squadra. **Ricalcola da zero** ripete la ricerca senza favorire la precedente assegnazione; la proposta va applicata esplicitamente. **Scarta letture correnti** svuota la prova dello scanner conservando inventario importato e scansioni salvate.

## Aggiornamenti

Apri **Impostazioni → Controlla aggiornamenti dell’app** quando vuoi cercare una nuova versione. Premi **Scarica e riavvia**: dopo la verifica l’app installa e si riapre automaticamente. Se usi una versione precedente alla 2.9.3 e l’aggiornamento lascia l’app chiusa, installa una volta il nuovo pacchetto sopra quello esistente; i dati vengono conservati. Il programma seleziona il pacchetto del tuo sistema e ne verifica la firma prima dell’installazione.

- Nessun controllo online automatico all’avvio.
- Build, squadre, inventario e impostazioni vengono conservati.
- Dati del gioco, archivio e programma hanno controlli di aggiornamento distinti. Nelle Impostazioni, espandi **Gestisci componenti e catalogo** per i comandi e le fonti avanzate.

<!-- BUILD-TOOLS:START -->
## Capisci la build e ritrova i manufatti

**Controlla la build attuale** mostra le priorità misurate con le formule della squadra. Dopo la ricerca, l’analisi è etichettata come **proposta non applicata**. La ricarica necessaria non viene inventata: il recupero energia non è simulato completamente.

![Build analysis](docs/images/advice-it.jpg)

**Trovalo nel gioco** apre la scheda del pezzo: icona, set, slot, principale, secondarie e proprietario. I valori nell’esempio sono sintetici.

![Artifact lookup](docs/images/locator-it.jpg)
**Confronta con Akasha** mostra la media del top 1% per categorie con personaggio, arma e raffinamento compatibili. Controlla le condizioni: non è una posizione personale né un requisito di ricarica. Le richieste sono manuali e la tua build resta locale.

![Akasha it](docs/images/akasha-it.jpg)
**Valuta la build** è direttamente nella pagina della squadra, accanto all’ottimizzatore. Apre l’analisi della build attuale senza avviare una ricerca o applicare pezzi.

![Build review entry it](docs/images/build-entry-it.jpg)
<!-- BUILD-TOOLS:END -->

<!-- USAGE-TIPS:START -->
## Impostazioni e consigli utili

- **Aggiornamenti:** cerca nuove versioni da **Impostazioni → Controlla aggiornamenti dell’app**. Dopo l’avvio verificato vengono rimossi download, backup e vecchie copie riconosciute. Archivio e catalogo hanno comandi di aggiornamento separati.
- **Archivio e beta:** il download iniziale resta salvato; non serve rifarlo a ogni avvio. Se mancano ritratti, premi **Aggiorna archivio**: riutilizza le immagini presenti. L’arancia 🍊 distingue i personaggi presenti solo nei dati beta; si aggiorna con l’archivio.
- **Prima della scansione:** seleziona l’artefatto da cui iniziare, scegli **Livello massimo**, **Non livellati** o **Tutti i livelli**, verifica l’anteprima e imposta il conto alla rovescia. Per i massimi attiva anche il filtro del gioco: **5★ +20 e 4★ +16**.
- **Prove e pause:** **Solo lettura** lascia a te la selezione; **Automatica** invia clic e scorrimento. **Ctrl+Maiusc+X** interrompe; **Scarta letture correnti** cancella soltanto la prova. Una pausa per scorrimento o lettura non confermata non significa che l’inventario sia finito.
- **Squadre e manufatti:** ogni squadra mantiene la propria build. **Ottimizza con i miei manufatti** confronta set, scaling e alternative 2+2, senza duplicare un pezzo dentro la squadra. **Ricalcola da zero** toglie la preferenza per la precedente proposta; controlla filtri di protezione e ricarica prima di applicare.
- **Compatibilità:** su Windows usa **Finestra senza bordi**; su Linux la cattura attuale usa **X11/XWayland**. Lo scanner legge italiano e inglese. Aggiungere dati o un personaggio al catalogo non aggiunge automaticamente un modello DPS.
- **Analisi build:** in Test squadre premi **Valuta la build**; dopo la ricerca trovi anche l’analisi della proposta non applicata. Il guadagno per statistica è teorico e dipende dalla rotazione. La ricarica sufficiente non è certificata: il motore non simula interamente il recupero energia.
- **Ritrova il pezzo:** premi **Trovalo nel gioco** accanto a un manufatto proposto o nell’inventario. Restringi il set e lo slot nel gioco, poi confronta principale e secondarie. Proprietario e lucchetto aiutano a distinguere copie identiche.
- **Akasha:** usa **Confronta con Akasha** per una media reale compatibile con personaggio, arma e raffinamento. Verifica le condizioni: non è un ranking personale e la ricarica media non è un requisito energetico.
<!-- USAGE-TIPS:END -->

## Da sapere

- **Calcoli:** il DPS è disponibile per le composizioni con un modello compatibile. Aggiungere un personaggio al catalogo o all’archivio beta non crea automaticamente le sue formule. L’ottimizzazione usa i pezzi riconosciuti e supportati; su inventari grandi la ricerca è euristica, senza garanzia di ottimo globale.
- **Scanner:** la sola lettura non invia clic; l’automatica invia clic e scorrimento. Non è uno strumento approvato da HoYoverse e non è possibile garantire assenza di sanzioni. Su Linux la cattura attuale richiede X11/XWayland; le finestre Wayland native non sono supportate da questa modalità.
- **Windows:** installer compilato e controllato strutturalmente; la verifica su Windows reale è ancora da completare. La firma degli aggiornamenti dell’app è distinta dalla firma Authenticode, che l’installer non possiede.
- **Materiali:** il calcolatore dell’archivio usa i costi salvati di ascensione e dei talenti; non include EXP e Mora per i livelli del personaggio quando manca la curva della fonte.

## Dati e fonti

L’inventario e le configurazioni sono elaborati localmente. Questo repository distribuisce i pacchetti dell’app e la documentazione: **non contiene inventari personali, salvataggi o il motore di calcolo di terzi**. I componenti originali si scaricano dalla fonte tramite le Impostazioni.

Fonti: [Computing Studio / Gensri](https://cs.gensri.wiki/) per i modelli di calcolo, [Gachabase](https://gi.gachabase.net/) per l’archivio e le revisioni, [Yatta](https://gi.yatta.moe/) per il catalogo. Immagini e contenuti di Genshin Impact appartengono ai rispettivi titolari; le illustrazioni della home sono state generate per l’app. Genshin Lab non è affiliato a HoYoverse né ai progetti citati.
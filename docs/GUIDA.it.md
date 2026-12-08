# Primi passi con Genshin Lab

[← Torna alla presentazione](../README.md) · [English](GUIDE.en.md)

## 1. Scegli il file giusto

Apri la [release più recente](https://github.com/PsyMus607/genshin-lab-releases/releases/latest).

- **Linux:** il file che termina in `.AppImage`, per processori x86_64.
- **Windows:** il file che termina in `x64-Setup.exe`, per Windows 10/11 a 64 bit.

Basta uno dei due. I file `update.json` e `update.json.sig` sono per l’app; gli archivi “Source code” sono generati da GitHub e non servono per installarla.

### Linux

Metti l’AppImage in una cartella scrivibile che vuoi conservare. Dalle proprietà del file consenti l’esecuzione, poi aprilo. In alternativa, dalla cartella del file:

```bash
chmod +x Genshin-Lab-2.9.17-x86_64.AppImage
./Genshin-Lab-2.9.17-x86_64.AppImage
```

Se manca FUSE, puoi avviare lo stesso file senza scaricare un altro programma:

```bash
./Genshin-Lab-2.9.17-x86_64.AppImage --appimage-extract-and-run
```

Accanto all’AppImage viene creata **GenshinLab-dati**. Conserva questa cartella: contiene i dati personali. Se sposti l’app, sposta anche la cartella dati.

### Windows

Apri l’installer e segui la procedura. L’installazione è per il tuo utente e non richiede privilegi amministrativi. I dati sono in `%APPDATA%\GenshinLab`; la disinstallazione li conserva.

L’installer non ha firma Authenticode. La verifica su Windows reale è ancora da completare; i controlli finora eseguiti riguardano compilazione e struttura del pacchetto.

## 2. Attiva le parti che vuoi usare

La home presenta quattro scelte. La barra in alto permette di passare direttamente a personaggi, novità beta, test squadre, acquisizione e **Inventario**:

![Home](images/home.jpg)

**Archivio e beta:** entra nell’Archivio personaggi e premi **Aggiorna archivio** per scaricare schede e immagini. La barra mostra la fase e il conteggio: le schede diventano consultabili prima che finiscano tutte le immagini. Il download iniziale può richiedere alcuni minuti. Il contenuto resta salvato anche chiudendo l’app; non viene riscaricato a ogni avvio. Il comando di aggiornamento riutilizza le immagini valide già presenti e permette di riprovare eventuali errori. Le modifiche beta si aprono dalla sezione dedicata. I testi di confronto originali possono restare in inglese.

**Test squadre:** apri **Test squadre → Installa e apri Test squadre**. Attendi: download, verifica, attivazione e apertura del laboratorio avvengono automaticamente. Non serve aprire le Impostazioni o ricaricare a mano. I componenti si scaricano dal sito sorgente: non vengono distribuiti nel repository. L’aggiornamento del catalogo Yatta è un comando distinto.

Puoi cambiare lingua dalla testata e tema da **Impostazioni → Aspetto**. Le Impostazioni separano aggiornamenti dell’app e dati; **Gestisci componenti e catalogo** raccoglie i comandi avanzati e le fonti. I dati già scaricati sono disponibili anche offline.

## 3. Esplora un personaggio

Il campo di ricerca è subito visibile nell’Archivio: cerca un nome, scegli stabile o beta e apri la scheda. La navigazione laterale scorre alla sezione scelta; non chiude le altre sezioni.

![Archivio](images/archive.jpg)

- Il cursore delle statistiche mostra i valori al livello scelto.
- Il cursore di ogni talento cambia gli attributi visualizzati.
- Il calcolatore materiali somma i costi salvati di ascensione e dei talenti nell’intervallo selezionato. La nota sotto i risultati indica i costi esclusi, come EXP e Mora dei livelli del personaggio quando manca la curva della fonte.
- Lo sfondo e i colori seguono il personaggio selezionato.

## 4. Porta i tuoi manufatti nell’app

Per consultare pezzi già importati, apri **Inventario** nella barra in alto. Cerca set, pezzo o proprietario e usa i filtri per slot e stato. Puoi importare un file GOOD già disponibile senza avviare lo scanner.

Per acquisire nuove letture, apri Genshin su **Inventario → Manufatti** e seleziona il pezzo da cui vuoi partire. Poi entra in **Acquisisci artefatti**.

![Acquisizione](images/scanner.jpg)

1. Scegli **Livello massimo** (5★ +20 e 4★ +16), **Non livellati** (+0) oppure **Tutti i livelli**. Per la prima opzione, attiva anche il filtro del gioco “Livello massimo”.
2. Scegli la modalità. **Solo lettura** è predefinita: selezioni tu i pezzi. **Automatica** seleziona e scorre per te.
3. Seleziona la finestra Genshin, controlla l’anteprima e imposta il conto alla rovescia.
4. Premi **Avvia scansione**, passa al gioco e, in modalità automatica, lascia liberi mouse e tastiera.
5. Usa **Ferma** o **Ctrl+Maiusc+X** per interrompere. Le letture già salvate restano disponibili.
6. Controlla i risultati e conferma l’importazione: sostituisce l’inventario dell’app, mantenendo una copia del precedente.

La scansione parte dalla selezione corrente: non include pezzi precedenti o nascosti dai filtri. Se intervieni col mouse, l’automatica si mette in pausa; per riprendere non cambiare ordine o filtri. Non importare letture dubbie come se fossero certe.

La modalità automatica non è approvata da HoYoverse e non può garantire assenza di sanzioni. Su Linux la cattura attuale usa X11/XWayland, non finestre Wayland native. Un UID/Enka non fornisce l’inventario completo. Puoi anche usare un file GOOD già disponibile: lo scanner non è obbligatorio.

## 5. Prova e confronta le build

In **Test squadre** apri un laboratorio o una configurazione salvata. Seleziona un personaggio per cambiare equipaggiamento e statistiche. Le composizioni sono personalizzabili, ma il DPS richiede un modello di calcolo compatibile.

![Test squadre](images/teams.jpg)

Con **Componi / modifica squadra**, scegli uno dei quattro slot e cerca il personaggio da inserire. **Salva** conserva la composizione; **Usa questa squadra** la apre nel laboratorio. Le squadre salvate sono nel pannello espandibile dedicato. Il messaggio sotto la galleria indica se il calcolo richiede un modello compatibile.

Nell’inventario puoi cercare combinazioni per il personaggio selezionato. Le modifiche si applicano solo dopo la tua conferma. La ricerca su inventari grandi è euristica; non garantisce la migliore combinazione in assoluto. Confronta anche i vincoli di ricarica e le ipotesi della rotazione.

## 6. Aggiorna senza perdere il lavoro

Apri **Impostazioni → Controlla aggiornamenti dell’app**. Segui la proposta di aggiornamento e lascia completare la sostituzione del programma. Per i dati, usa **Dati e componenti → Controlla novità dei dati**. Espandi **Gestisci componenti e catalogo** per installare le formule o aggiornare Yatta. L’archivio conserva il proprio comando di aggiornamento: sono operazioni distinte e manuali.

Non cancellare la cartella dati e non condividere la tua cartella inventario/configurazioni quando invii l’app a un amico: basta il collegamento alla release.

<!-- CURRENT-GUIDANCE:START -->
## Consigli per la versione attuale

### Obiettivi realistici per i cinque manufatti

In **Test squadre → Valuta la build**, scegli il personaggio. Il confronto Akasha rimane nella stessa pagina, con categoria, fonte, data e condizioni. Il grafico confronta tutte le statistiche con la media del top 1%; ogni asse usa il proprio riferimento come 100%. Una statistica più alta non è sempre migliore. Quando il riferimento è zero l’asse è N/A, senza un rapporto inventato.

**Come avvicinare il riferimento** affianca valori attuali, media top 1% e pannello con gli esempi. Sotto, ogni carta mostra quali secondarie cercare, il loro valore **attuale → esempio** e il contributo alle statistiche del personaggio. I pezzi da mantenere sono indicati. Tutti gli esempi vanno letti insieme: alcuni spostano i roll da un pezzo a un altro, mantenendo i valori complessivi pertinenti e la ricarica attuale. Le statistiche inutili per lo scaling non diventano obiettivi solo perché presenti nella media.

Gli esempi sono manufatti futuri da cercare: quattro secondarie distinte, nessuna identica alla principale, stesso set e principale. Usano roll intermedi consentiti dal gioco: 8–9 roll per 5★ +20, 7 per 4★ +16. Nove roll richiedono un 5★ nato con quattro secondarie. Apri **Verifica dei roll** per leggere la composizione. La ricerca è limitata e non prova l’ottimo globale; segnala le carenze che rimangono. Il risultato è ricontrollato nel motore attivo e scartato se riduce il danno atteso della squadra o statistiche pertinenti attuali. Il recupero energia non è simulato.

**Raggiungere le medie non garantisce il top 1%.** Il ranking dipende dal calcolo della categoria, non da una soglia universale di statistiche. Squadra, costellazioni e rotazione possono differire. Il confronto non assegna un ranking personale, non carica la tua build su Akasha e non modifica i manufatti salvati. Le medie Akasha si caricano quando apri l’analisi; niente controllo all’avvio. Dati in cache per 24 ore.

Senza riferimento compatibile, con statistiche manuali, pezzi non massimi o errori di verifica, il piano numerico non viene inventato. Rimangono le indicazioni locali quando disponibili. **Torna alla squadra** conserva configurazione e rotazione.

### Trova il manufatto nel gioco

Premi **Trovalo nel gioco** nella proposta o nel browser dell’inventario. La scheda mostra immagine, nome, set, slot, rarità, livello, principale e secondarie, oltre a proprietario e blocco se presenti nel file. **Copia la scheda** conserva questi dettagli negli appunti. Filtra prima per set e slot nel gioco, poi confronta i valori. Le copie con statistiche identiche sono segnalate: il file importato non fornisce un identificatore unico visibile nel gioco. L’app non invia clic e non equipaggia oggetti.

### Scegli la scansione giusta

| Obiettivo | Impostazione |
| --- | --- |
| Solo pezzi pronti per il calcolo | **Livello massimo**, con filtro del gioco attivo: 5★ +20 e 4★ +16 |
| Pezzi nuovi non potenziati | **Non livellati**: +0 |
| Acquisizione di tutti i livelli | **Tutti i livelli**, partendo dal pezzo selezionato |

I pezzi precedenti o nascosti dai filtri non vengono acquisiti. I pezzi non massimizzati restano consultabili nell’inventario, ma il calcolo attuale usa soltanto 5★ +20 e 4★ +16 con set supportati.

La modalità predefinita è **Solo lettura**. Per l’automatica, controlla l’anteprima, imposta il conto alla rovescia e passa al gioco prima che finisca. Non usare mouse, tastiera o RustDesk durante la scansione automatica. Se interrompi, conserva ordinamento e filtri per riprendere da un checkpoint verificato. Se la posizione non è verificabile, le letture restano utilizzabili ma la ripresa automatica non viene proposta.

**Prova iniziata per errore?** Premi **Scarta letture correnti**: non elimina l’inventario importato né le scansioni già salvate. **Salva diagnosi** esporta la scheda e il testo OCR per capire un’interruzione; una pausa non va confusa con una scansione completa. Controlla cosa stai condividendo prima di inviare la diagnosi.

### Ottimizza una squadra senza perdere le altre

Apri la squadra desiderata e scegli **Ottimizza con i miei manufatti**. La ricerca considera set, scaling e alternative 2+2; ogni artefatto fisico può comparire una sola volta nella stessa squadra. Può essere riutilizzato in squadre alternative, ciascuna con la propria build.

**Ricalcola da zero** cerca una proposta senza favorire la precedente assegnazione. Controlla **Escludi pezzi bloccati**, **Escludi equipaggiati fuori squadra o con proprietario non verificato** e i vincoli di ricarica: filtri molto restrittivi possono lasciare pochi candidati. Togliere una protezione permette un confronto teorico; verifica gli equipaggiamenti nel gioco prima di applicare. La proposta cambia la build locale solo dopo la tua conferma; non equipaggia oggetti nel gioco.

### Mantieni aggiornati programma e dati

- **Programma:** Impostazioni → Controlla aggiornamenti dell’app → Scarica e riavvia.
- **Archivio e ritratti:** Archivio personaggi → Aggiorna archivio. Il contenuto già scaricato viene riutilizzato.
- **Formule e catalogo:** Impostazioni → Gestisci componenti e catalogo. Sono distinti dall’aggiornamento del programma.

Dopo un avvio verificato vengono eliminate soltanto le vecchie copie riconosciute e i collegamenti duplicati. I file sconosciuti o più nuovi vengono conservati. **GenshinLab-dati** e i dati salvati non vanno cancellati quando si sostituisce l’AppImage.

**Windows:** usa Finestra senza bordi e verifica l’anteprima. **Linux:** mantieni X11/XWayland per questa modalità di cattura. Non è necessario cambiare l’italiano del gioco: la lettura supporta italiano e inglese.
<!-- CURRENT-GUIDANCE:END -->

## Se qualcosa non funziona

Quando segnali un problema, indica versione, sistema operativo, lingua, sezione e passaggi per riprodurlo. Per lo scanner specifica anche X11/XWayland o Windows e se il problema riguarda cattura, scorrimento o lettura. Non allegare password o inventari personali senza volerli condividere.

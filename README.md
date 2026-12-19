# AI Support

Panoramica di un'architettura modulare per coordinare attività con assistenti e agenti di intelligenza artificiale. L'obiettivo è trasformare una richiesta in un risultato verificabile, mantenendo distinti pianificazione, produzione, revisione e controllo.

## Architettura in breve

```text
Richiesta
   → interpretazione e criteri
   → piano e instradamento
   → pilastri e agenti specializzati
   → verifiche e revisione
   → risultato tracciabile
```

Il sistema non tratta ogni richiesta come una singola generazione di testo. Scompone il lavoro quando serve, assegna responsabilità circoscritte e verifica i risultati prima di considerarli conclusi. Per attività semplici il percorso resta leggero; per lavori articolati entrano in gioco pianificazione, dipendenze e controlli aggiuntivi.

## I quattro pilastri

I pilastri sono capacità di coordinamento che si attivano in base al compito e collaborano in sequenza:

1. **Organizzazione** — chiarisce obiettivo, contesto, vincoli e criteri di successo; individua le competenze necessarie e costruisce il piano.
2. **Creatività** — produce il contenuto o il deliverable richiesto, dalla bozza alla soluzione tecnica, rispettando il perimetro definito.
3. **Chiarezza** — controlla comprensibilità, coerenza, terminologia, struttura e aderenza alle informazioni disponibili.
4. **Efficienza** — valuta il processo, individua passaggi ridondanti e propone miglioramenti misurabili per i cicli successivi.

La separazione dei ruoli riduce il rischio che pianificazione, produzione e valutazione si confondano in un'unica risposta non verificata.

## Agenti specializzati e contratto comune

Quando il compito lo richiede, i pilastri coinvolgono agenti con un ambito definito, per esempio:

- sviluppo e manutenzione del software;
- analisi e interpretazione dei dati;
- comunicazione e integrazione tra sistemi;
- ricerca tecnica e confronto di componenti;
- documentazione, presentazioni e revisione editoriale;
- controllo qualità e valutazione dei risultati.

Ogni agente riceve un obiettivo circoscritto, i vincoli pertinenti e un formato di consegna. Un contratto comune stabilisce le regole trasversali: dichiarare dati mancanti o non verificati, rispettare i limiti di scrittura, non inventare evidenze e restituire risultati che possano essere controllati. L'agente specializzato esegue il proprio ambito; il coordinamento mantiene la visione complessiva e integra gli output.

## Orchestrazione dei lavori complessi

Per attività con dipendenze reali, il coordinatore rappresenta il lavoro come un grafo orientato aciclico (DAG): ogni nodo descrive un'attività e ogni collegamento indica un prerequisito. Questo consente di:

- eseguire in serie i passaggi che dipendono l'uno dall'altro;
- eseguire in parallelo i rami indipendenti;
- limitare il parallelismo quando più attività scriverebbero sugli stessi contenuti;
- controllare l'esito di ciascun passaggio prima di sbloccare i successivi.

I nodi hanno esiti espliciti: **PASS** (superato), **SOFT_FAIL** (problema correggibile) o **HARD_FAIL** (blocco che richiede una decisione o un nuovo piano). I tentativi non sono infiniti né ciechi: un nuovo tentativo deve cambiare strategia, input, competenza o strumento; se il blocco persiste, viene segnalato invece di essere nascosto.

## Ciclo di lavoro e controlli

Un'attività articolata attraversa in genere questi passaggi:

1. **Definizione** — obiettivo, perimetro, vincoli e criteri verificabili.
2. **Analisi critica** — ambiguità, assunzioni, rischi e informazioni mancanti.
3. **Pianificazione** — scelta delle competenze, dipendenze, sequenza e verifiche.
4. **Esecuzione** — agenti in serie o in parallelo secondo il piano.
5. **Validazione** — controllo del risultato e gestione esplicita degli errori.
6. **Chiusura** — sintesi, registrazione delle decisioni e punti ancora aperti.

Il livello di controllo cresce con la complessità e l'impatto dell'attività. Le azioni importanti o difficili da annullare richiedono approvazione esplicita; l'incertezza viene dichiarata, non trasformata in una certezza apparente. La scelta del modello e degli strumenti è guidata dal tipo di compito e dal rischio, non da una preferenza fissa per la soluzione più potente.

## Qualità e tracciabilità

La qualità è trattata come parte del flusso, non come un controllo facoltativo alla fine. Revisione linguistica e tecnica, controlli automatici, esiti dei nodi e registrazione delle decisioni rendono più semplice capire cosa è stato fatto, con quali evidenze e cosa resta da verificare.

## Perimetro pubblico

Questo repository pubblica solo questa panoramica. Prompt operativi, configurazioni degli agenti, script, registri, dati e altri materiali di lavoro non sono inclusi.

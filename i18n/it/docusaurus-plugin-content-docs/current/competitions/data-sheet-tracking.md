---
title: Tracciamento dei fogli di stand
---

# Tracciamento dei fogli di stand

Quando il tracciamento è attivo, ogni foglio di stand cartaceo viene seguito tramite il proprio numero dall'invio a una società fino all'inserimento dei risultati e alla restituzione. Il consumo e l'effettiva restituzione sono due informazioni distinte: la registrazione di un risultato non conferma che il foglio cartaceo sia stato restituito.

## Ambito del tracciamento e gruppi di turni

Nella scheda **Contabilità**, l'impostazione **Tracciamento delle schede di tiro** determina se il numero viene tracciato e per quali turni:

| Impostazione | Funzionamento |
| --- | --- |
| Disattivato | Non viene registrato un numero per ogni risultato; resta disponibile la precedente registrazione per quantità. |
| Per turno | Si registra un numero separato per ogni turno, tiratore e categoria. |
| Per competizione | Lo stesso numero viene usato in tutti i turni della competizione per lo stesso tiratore e la stessa categoria. |
| Per gruppo di turni | Lo stesso numero viene usato nei turni associati allo stesso gruppo di schede di tiro per lo stesso tiratore e la stessa categoria. |

Per scegliere **Per gruppo di turni**, apri **Turni** nella configurazione della competizione e inserisci lo stesso nome nel campo **Gruppo di schede di tiro** per ciascun turno da riunire. Un turno senza nome di gruppo resta indipendente. Quando l'ambito comprende più turni (**Per competizione** o **Per gruppo di turni**), inserisci prima il risultato del primo turno per ogni tiratore e categoria; il relativo numero verrà ripreso nei turni successivi. Le istruzioni dettagliate per invio, inserimento dei risultati e restituzione seguono qui sotto.

## Dove si registra ciascuna operazione?

| Attività | Sezione dell'applicazione | Responsabile |
| --- | --- | --- |
| Attivare o disattivare il tracciamento | **Società → Competizioni → Configurazione → Contabilità**, sezione Gestione dei fogli di stand | Amministrazione della competizione o amministrazione autorizzata della società organizzatrice |
| Assegnare numeri a una società | **Competizioni → competizione desiderata → Schede di tiro → Spedire le schede di tiro** | Amministrazione della competizione o di sistema |
| Associare un foglio di stand a un risultato | **Competizioni → competizione desiderata → Risultati**, finestra di inserimento o modifica | Persone autorizzate all'inserimento dei risultati o amministrazione della competizione |
| Segnalare un foglio compilato male o mancante | **Competizioni → competizione desiderata → Schede di tiro** | Persone autorizzate all'inserimento dei risultati o amministrazione della competizione |
| Registrare una restituzione | **Competizioni → competizione desiderata → Schede di tiro → Restituire le schede di tiro** | Amministrazione della competizione o di sistema, dopo aver controllato i fogli ricevuti |
| Controllare numeri e restituzioni | **Competizioni → competizione desiderata → Schede di tiro** | Amministrazione della competizione o persone autorizzate all'inserimento dei risultati, in base ai rispettivi accessi |

Le etichette dei campi possono variare a seconda della lingua dell'interfaccia. I fogli di stand sono i fogli di carta numerati: non sono l'elenco dei tiratori né la classifica.

## Ruoli e responsabilità

La panoramica seguente descrive i ruoli indicati senza autorizzazioni aggiuntive. Per i ruoli della società è determinante che siano assegnati presso la **società organizzatrice**; un ruolo presso una società partecipante non conferisce automaticamente diritti di gestione della competizione.

| Ruolo | Gestione del tracciamento e dell'invio/restituzione | Inserimento dei risultati con numero | Registrazione dei fogli compilati male/mancanti | Inventario dei numeri |
| --- | --- | --- | --- | --- |
| Amministrazione di sistema (`admin`) | Sì | Sì, per tutte le società | Sì | Tutte le società |
| Creatore della competizione a cui è ancora assegnata l'amministrazione della competizione | Sì | Sì, per tutte le società | Sì | Tutte le società |
| Amministrazione della competizione (`competitionAdmin`) | Sì | Sì, per tutte le società | Sì | Tutte le società |
| Amministrazione della società o gestione delle competizioni della società organizzatrice (`clubAdmin`, `clubCompetitionAdmin`) | Tracciamento: sì; invio/restituzione: solo con il ruolo aggiuntivo di amministrazione della competizione | Nell'ambito delle autorizzazioni per i risultati | Nell'ambito delle autorizzazioni per i risultati | Accesso di gestione; un ruolo aggiuntivo limitato per l'inserimento può restringere l'accesso ai numeri |
| Inserimento risultati della competizione senza limitazione alla società (`competitionResultScorer`) | No | Sì, per tiratori di società diverse | Sì, per società diverse | Tutte le società |
| Inserimento risultati della competizione limitato alla società (`competitionResultScorer`) | No | Solo per tiratori della propria società attualmente selezionata | Solo numeri di questa società | Solo questa società |
| Solo consultazione della competizione (`competitionViewer`) | No | No | No | Il solo ruolo di consultazione non dà accesso autonomo all'inventario dei fogli |

**Il ruolo di creatore della competizione non è un ruolo speciale aggiuntivo e permanente.** Alla creazione viene assegnato il ruolo di amministrazione della competizione. Le azioni successive dipendono dalle autorizzazioni attuali. Se mancano azioni di gestione, controlla l'assegnazione nella scheda **Utenti**.

Il solo ruolo della società per l'inserimento dei risultati non equivale alla gestione della competizione. Per collaborare a una competizione di un'altra società, chiedi che ti venga assegnato il ruolo appropriato per la competizione. La limitazione alla propria società si imposta per ogni utente della competizione nella scheda **Utenti**, non come impostazione globale per tutte le persone che inseriscono risultati.

Anche gli amministratori e chi inserisce risultati senza limitazioni possono selezionare per un risultato **solo i numeri della società a cui appartiene il tiratore nell'elenco dei tiratori della competizione**. La scelta del poligono di tiro o la società della persona che inserisce il risultato non cambia questa associazione. L'amministrazione di sistema e quella della competizione mantengono le autorizzazioni per tutte le società anche se è stato assegnato loro in aggiunta un ruolo limitato per l'inserimento dei risultati.

## 1. Preparare e attivare il tracciamento

**Prerequisito:** l'estensione per i fogli di stand deve essere disponibile nell'installazione. Se possibile, attiva il tracciamento prima del primo invio e, in ogni caso, prima di inserire i risultati.

1. Apri la configurazione della competizione da **Società → Competizioni**.
2. Seleziona **Contabilità** e la sezione Gestione dei fogli di stand.
3. In **Tracciamento delle schede di tiro**, scegli un ambito diverso da **Disattivato**.
4. Controlla la conferma prima di registrare le operazioni.
5. In **Utenti**, assegna i ruoli della competizione necessari e, se serve, imposta la limitazione alla propria società.

**Risultato:** per l'invio e la restituzione è necessario specificare i numeri; l'inserimento dei risultati richiede un numero secondo l'ambito scelto. Nei turni raggruppati il numero viene ripreso nei turni successivi.

Se sono già presenti registrazioni, l'applicazione controlla numeri, quantità e sovrapposizioni. Le registrazioni senza numeri validi, il consumo registrato manualmente o i risultati già esistenti possono impedire l'attivazione. I risultati esistenti non vengono completati automaticamente con numeri inventati; per la migrazione, contatta l'amministrazione.

Non è possibile disattivare il tracciamento finché esistono numeri a inventario o risultati associati a numeri. Senza tracciamento, l'amministrazione della competizione o di sistema gestisce le registrazioni per quantità, incluso il consumo manuale, nella pagina **Schede di tiro**; non è obbligatorio indicare il numero nel risultato.

## 2. Registrare l'invio e gli intervalli numerici

**Responsabile:** amministrazione della competizione, non chi si occupa soltanto dell'inserimento dei risultati.

1. Nella competizione apri **Schede di tiro** e scegli **Spedire le schede di tiro**.
2. Seleziona la società destinataria.
3. Inserisci numeri singoli, intervalli o una combinazione, ad esempio `1001-1050, 1060`.
4. Controlla la quantità calcolata automaticamente: l'esempio comprende **51 fogli di stand**.
5. Inserisci la data e, se necessario, una nota, quindi salva.

**Risultato:** nell'ambito della competizione, ogni numero indicato appartiene a una sola società destinataria. I numeri duplicati, gli intervalli sovrapposti e i numeri già assegnati vengono rifiutati.

Gli intervalli includono entrambi gli estremi. `1001-1003` indica `1001, 1002, 1003`. Usa numeri interi positivi e intervalli in ordine crescente. Ogni registrazione può contenere al massimo 10.000 numeri.

Quando il tracciamento è attivo, non è possibile registrare manualmente il consumo: questo viene determinato dal risultato salvato.

## 3. Inserire un risultato con il numero del foglio di stand

1. Nella competizione interessata, apri **Risultati**.
2. Imposta le preselezioni necessarie e apri il modulo di inserimento per il tiratore corretto.
3. Nel campo **Numero del foglio di stand**, seleziona il numero del foglio. Puoi usare la ricerca per restringere l'elenco.
4. Inserisci il turno, la categoria e gli altri campi risultato obbligatori.
5. Salva il risultato.

**Risultato:** il numero viene registrato come utilizzato e non è disponibile per un secondo risultato. Quando modifichi il risultato, il numero precedentemente assegnato resta invariato a meno che non lo cambi.

Per un nuovo risultato sono disponibili solo numeri non utilizzati e non ancora restituiti della società del tiratore. Non è possibile selezionare di nuovo numeri già utilizzati, compilati male, mancanti o restituiti. Durante la modifica è possibile mantenere il numero già assegnato anche se nel frattempo il foglio è stato restituito.

**Esempio:** la società A riceve `1001-1050`, la società B riceve `2001-2050`. Anche l'amministrazione della competizione non può selezionare un numero da `2001-2050` per un tiratore della società A.

Se non appare alcun numero, verifica che l'invio sia stato registrato per la società corretta e che l'associazione alla società sia corretta nell'elenco dei tiratori della competizione. Non inserire un numero di un'altra società come sostituto. Se si verifica un errore durante il caricamento dell'inventario, è necessario ricaricarlo.

## 4. Segnalare fogli compilati male o mancanti

Questo modulo funziona senza selezionare un tiratore e senza inserire un risultato.

1. Nella competizione apri la pagina **Schede di tiro**.
2. Seleziona la società. Chi ha accesso limitato può selezionare solo la propria società.
3. Scegli **Registrare una scheda danneggiata** o **Registrare una scheda persa**.
4. Seleziona un numero nella finestra e salva lo stato.

| Stato | Significato |
| --- | --- |
| Disponibile | Non ancora associato a un risultato; i numeri compilati male o mancanti possono essere resi nuovamente disponibili con una correzione autorizzata |
| Utilizzato | Associato a un risultato salvato; lo stato viene impostato durante l'inserimento del risultato |
| Compilato male | Il foglio è stato compilato in modo da renderlo inutilizzabile e non può essere usato per un nuovo risultato |
| Mancante | Un numero assegnato specifico è stato segnalato esplicitamente come mancante |

In modalità di correzione, è possibile riportare allo stato **Disponibile** solo i numeri non restituiti con stato **Compilato male** o **Mancante**. I numeri già disponibili non richiedono correzioni; il modulo non consente di modificare fogli utilizzati o restituiti. Per correggere un'associazione errata a un risultato, modifica il risultato e non inviare una segnalazione di stato. Se cambi il numero nel risultato o elimini il risultato, il numero precedentemente utilizzato viene reso disponibile; un'eventuale restituzione già registrata viene mantenuta.

## 5. Controllare e registrare la restituzione

**Responsabile:** amministrazione della competizione, dopo aver ricevuto e controllato i fogli cartacei. Chi inserisce i risultati segnala i fogli compilati male o mancanti, ma non registra la restituzione.

1. Nella competizione apri la pagina **Schede di tiro**.
2. Seleziona la società da cui sono stati restituiti i fogli.
3. Scegli **Restituire le schede di tiro**.
4. Seleziona i numeri effettivamente ricevuti, singolarmente o tutti insieme, e salva.

**Risultato:** la restituzione dei numeri selezionati viene registrata in un'unica operazione. Si possono restituire fogli disponibili, utilizzati o compilati male, ma non quelli persi. Ogni registrazione può contenere al massimo 10.000 numeri. La doppia registrazione della restituzione o la restituzione di un numero assegnato a un'altra società viene rifiutata.

I fogli utilizzati o compilati male non risultano restituiti automaticamente. Se sono stati effettivamente ricevuti, registra anche i relativi numeri. È preferibile registrare la restituzione dei fogli utilizzati dopo aver inserito i risultati, perché i numeri già restituiti non possono essere selezionati per un nuovo risultato.

Un foglio restituito, inutilizzato e senza risultato associato può essere assegnato nuovamente alla stessa società o a un'altra società con una nuova registrazione **Invio**. Le precedenti registrazioni di invio e restituzione vengono conservate e protette. Il numero appartiene poi alla nuova società destinataria; solo questo nuovo invio lo rende nuovamente disponibile per inserire un risultato. I fogli utilizzati, compilati male o mancanti non possono essere inviati nuovamente.

L'amministrazione della competizione o di sistema può annullare una restituzione errata con **Elimina** nei movimenti delle schede di tiro, purché nessuno dei numeri sia stato spedito nuovamente. Viene eliminata l'intera registrazione, non solo singoli numeri. I numeri restano assegnati alla società originaria; stati e risultati vengono conservati. È quindi possibile correggere i numeri dei risultati e registrare nuovamente i fogli effettivamente restituiti.

Se anche un solo numero è stato spedito nuovamente, l'eliminazione dell'intera restituzione è bloccata. Restano protette anche le registrazioni di invio con numeri utilizzati, compilati male, mancanti o già restituiti. In caso di registrazione protetta errata, contatta l'amministrazione; non creare una registrazione compensativa con numeri di un'altra società.

## 6. Statistiche e controllo finale

1. Apri **Statistiche** nella competizione.
2. Controlla i conteggi dei fogli di stand.
3. Se necessario, seleziona il **filtro per società** per limitare i conteggi.
4. Verifica in particolare le quantità **Mancanti** e **Vuote / restituite**.
5. Controlla i singoli numeri nella pagina **Schede di tiro** e fai verificare le restituzioni in sospeso.

| Statistica | Cosa viene conteggiato o elencato |
| --- | --- |
| Ricevuti | Tutti i numeri assegnati alle società selezionate |
| Utilizzati | Numeri associati a un risultato salvato |
| Compilati male | Numeri registrati come compilati male |
| Vuote / restituite | Numeri restituiti con stato disponibile (non utilizzati) |
| Mancanti | Numeri segnalati esplicitamente come mancanti |

Anche i fogli utilizzati o compilati male possono essere restituiti, ma non vengono conteggiati in **Vuote / restituite**.

Le statistiche numeriche vengono visualizzate anche quando non sono ancora presenti risultati. Il filtro per società include anche le società che hanno ricevuto fogli ma non hanno ancora registrato risultati. Altri filtri dei risultati, come turno o giornata di tiro, non associano retroattivamente i fogli inutilizzati a un turno o a una data.

Se per la competizione è disponibile **Contabilità in PDF**, la stampa include le quantità dei fogli di stand dell'inventario filtrato per società. Riporta **solo i conteggi, non gli elenchi dei numeri**. Consulta i numeri nella pagina **Schede di tiro**. L'azione PDF va abilitata separatamente nella configurazione **Contabilità**.

## Domande frequenti

- **Il ruolo è assegnato, ma manca un'azione:** controlla la società selezionata e la competizione interessata. Chiedi all'amministrazione della competizione di verificare l'assegnazione effettiva e l'eventuale limitazione alla società.
- **Un numero è già stato utilizzato:** controlla il risultato esistente. Lo stesso numero non può essere usato per più risultati nella stessa competizione.
- **Il tiratore appartiene alla società sbagliata:** correggi prima l'elenco dei tiratori. Il cambio di società potrebbe essere bloccato finché i risultati non sono associati a numeri della società precedente.
- **Il foglio cartaceo è arrivato, ma risulta ancora non restituito:** l'inserimento di un risultato o la segnalazione dello stato non sostituiscono la registrazione della restituzione. Chiedi all'amministrazione della competizione di registrare la restituzione effettiva.

Continua: [Configurare una competizione](competition-settings.md) · [Ruoli e autorizzazioni](../getting-started/roles.md) · [Inserire i risultati](../results/entering-results.md) · [Statistiche](../rankings/statistics.md)

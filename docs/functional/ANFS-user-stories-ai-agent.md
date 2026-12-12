# ANFS — Analisi funzionale: user stories dell'AI Agent

| Attributo | Valore |
|---|---|
| Prodotto | Agent Native Filesystem (ANFS) |
| Documento | Analisi funzionale black-box |
| Versione | 0.1 — proposta per revisione |
| Data | 12 dicembre 2026 |
| Attore primario | AI Agent |
| Stato | Discovery / backlog candidato, non ancora approvato |

## 1. Obiettivo e perimetro

> Quando ricevo un incarico, ho bisogno di un ambiente informativo persistente che possa esplorare, comprendere, modificare e condividere. Devo poter recuperare solo le informazioni rilevanti, verificare gli effetti delle mie azioni e riprendere il lavoro anche quando la mia conversazione o il mio ambiente di esecuzione non esistono più.

ANFS viene considerato una black box. Il documento descrive le situazioni che incontro come agente, gli obiettivi che perseguo e i risultati osservabili che mi aspetto. Non prescrive tecnologie, API, strutture di persistenza, protocolli o modalità di coordinamento interne.

Il filesystem è al servizio dell'incarico, non l'incarico stesso. Per me un file può contenere istruzioni, codice, documentazione, immagini, evidenze, dati di lavoro, memoria o un deliverable. Il suo valore dipende dalla possibilità di ritrovarlo, comprenderlo e utilizzarlo in modo affidabile.

**Incluso:** accesso al workspace, navigazione, discovery, lettura, modifica, organizzazione, verifica, collaborazione, memoria, recupero dagli errori, interoperabilità con strumenti e gestione delle autorizzazioni dal punto di vista dell'agente.

**Escluso:** progettazione tecnica, amministrazione della piattaforma, esecuzione di codice come servizio autonomo, orchestrazione di agenti, gestione delle conversazioni, policy organizzative e versionamento storico completo. Sono inclusi i conflitti di aggiornamento e il riconoscimento del contenuto osservato, che non richiedono necessariamente una cronologia consultabile.

## 2. Metodo di analisi

Si adottano quattro tecniche complementari:

- **User Story Mapping** (Jeff Patton): organizzazione lungo il percorso reale dell'agente, non per componenti software. [M1]
- **User stories e INVEST** (Bill Wake / Agile Alliance): ruolo, bisogno, valore; indipendenza e negoziabilità ove possibile, dimensionamento e verificabilità. [M2, M3]
- **BDD / Given–When–Then**: criteri di accettazione espressi come risultati esterni osservabili, inclusi casi negativi. [M4]
- **Scenari end-to-end**: verifica della composizione delle singole capacità durante incarichi realistici.

Le storie sono ipotesi di discovery, non requisiti già concordati. Alcune richiederanno ulteriore scomposizione prima di essere stimate secondo INVEST. I criteri sono esempi di accettazione funzionale, non test già eseguiti né file Gherkin eseguibili.

### 2.1 Classificazione

| Sigla | Significato |
|---|---|
| P0 | Percorso essenziale per un agente che lavora in autonomia in un workspace |
| P1 | Capacità rilevante per uso agentico evoluto, collaborazione o efficienza |
| P2 | Ipotesi di estensione da validare attraverso casi d'uso |
| O | Motivata da un comportamento documentato negli harness di riferimento |
| E | Estensione funzionale proposta per ANFS; non implica supporto negli harness citati |

Le priorità sono una proposta di analisi, non una roadmap vincolante. La sicurezza e la correttezza delle mutazioni sono trasversali e non sono rinviabili per le funzionalità effettivamente offerte.

## 3. Io, AI Agent

Non sono un utente che naviga attraverso finestre e icone. Ricevo un obiettivo, raccolgo contesto, decido un'azione, ne osservo il risultato e ripeto il ciclo. Posso lavorare senza interazione umana per molti passaggi. Ho una finestra di contesto finita, posso interpretare male un risultato, posso essere interrotto e posso condividere l'ambiente con altri agenti o persone.

Non conosco necessariamente in anticipo il nome di un file. Non posso ricordare indefinitamente ciò che ho letto. Non posso presumere che un documento sia ancora uguale a quello osservato prima. Quando un'operazione fallisce devo capire se riprovare, correggere la richiesta o chiedere assistenza.

| Contesto operativo dello stesso attore | Esempio di incarico |
|---|---|
| Coding agent | Comprendere un repository, correggere codice, verificare e consegnare modifiche |
| Research agent | Individuare fonti, raccogliere evidenze, confrontarle e produrre un report |
| SRE / operations agent | Consultare runbook, analizzare log e conservare evidenze di un incidente |
| Document agent | Leggere materiali eterogenei, sintetizzare e produrre artefatti |
| Personal / long-running agent | Conservare conoscenza utile, riprendere attività, consultare istruzioni |
| Subagent | Operare su un incarico circoscritto e consegnare risultati a un altro agente |

Non sono sei utenti differenti: sono sei contesti di lavoro che possono coinvolgere lo stesso agente.

## 4. Benchmark qualitativo degli harness

Il confronto è documentale, non sperimentale. Riguarda comportamenti esposti nelle fonti ufficiali, non l'implementazione interna né una classifica di qualità. Le capacità possono dipendere dalla configurazione, dal modello e dai permessi.

| Riferimento | Comportamenti osservati nella documentazione | Bisogni funzionali che ne derivano |
|---|---|---|
| OpenAI Codex [H1–H3] | Lavoro su un progetto, ispezione e modifica dei file, esecuzione di strumenti; istruzioni persistenti per ambito; workspace di esecuzione e ripresa nei sandbox agent | Accesso coerente al workspace, modifica verificabile, individuazione di istruzioni, interoperabilità, ripresa |
| Claude Code [H4, H5] | Ricerca e modifica durante il ciclo di lavoro; consultazione di memoria e istruzioni; sessioni e checkpoint; delega | Discovery iterativa, memoria consultabile, continuità, sicurezza delle modifiche |
| OpenCode [H6–H8] | Letture limitate per intervallo, ricerca per pattern e contenuto, sostituzioni mirate, patch e permessi; istruzioni e skill reperibili su richiesta | Controllo del volume, modifiche precise, gestione degli errori, scoperta di risorse operative |
| VS Code / GitHub Copilot agents [H9] | Ricerca di file, codice e simboli; contesto costruito progressivamente, esclusioni e ricerca indicizzata | Ricerca strutturale e lessicale, selezione del contesto, delimitazione dell'ambito |

**Deduzione:** il pattern comune non è soltanto CRUD. L'agente alterna scoperta, lettura mirata, modifica, verifica e nuova scoperta. Le capacità semantiche, il lavoro condiviso tra harness e la persistenza indipendente dalla sessione sono opportunità per ANFS, non proprietà universali dimostrate dal benchmark.

## 5. Story map

| Orientarmi | Trovare | Comprendere | Produrre | Verificare | Collaborare | Riprendere |
|---|---|---|---|---|---|---|
| Workspace e permessi | Listing e glob | Lettura mirata | Creazione e modifica | Esito e conflitti | Artefatti condivisi | Stato persistente |
| Istruzioni applicabili | Ricerca esatta | Metadati e formati | Organizzazione e copia | Integrità e retry | Handover | Memoria selettiva |
| Ambito del task | Ricerca semantica | Evidenze citabili | Modifiche coordinate | Limiti e freschezza | Isolamento | Pulizia e reazione |

Il percorso è ciclico: non presuppone che un agente esplori tutti i file prima di agire. La capacità di tornare a un passo precedente è essenziale.

## 6. Catalogo delle user stories

Ogni storia è espressa in prima persona. Gli esempi di percorsi sono illustrativi e non impongono una struttura predefinita. G = Dato, W = Quando, T = Allora. Le etichette O/E distinguono riscontro documentale e proposta di prodotto; i criteri sono sempre ipotesi funzionali di ANFS, non una trascrizione dei tool degli harness.

### Epic A — Orientarmi e conoscere il mio ambito

#### A01 — Accedere al workspace pertinente | P0 · O [H1,H4,H9]
**Come AI Agent**, voglio conoscere il workspace assegnato e il suo ambito, per non confondere i dati di incarichi diversi.

**Situazione:** ricevo un incarico su un progetto, ma non ne conosco ancora l'alberatura.

- **G** ho accesso a due workspace distinti; **W** apro quello del task; **T** posso identificarne la radice e distinguere i percorsi da quelli dell'altro workspace.
- **G** non ho accesso a un workspace; **W** tento di esplorarlo; **T** non ottengo informazioni riservate sul suo contenuto.

#### A02 — Individuare istruzioni applicabili | P0 · O [H2,H5,H8]
**Come AI Agent**, voglio individuare i documenti che contengono le istruzioni del progetto e del sottoambito in cui opero, per rispettare convenzioni e vincoli prima di agire.

**Situazione:** devo modificare una componente che ha regole specifiche oltre a quelle generali.

- **G** esistono istruzioni alla radice e in una sottodirectory; **W** cerco le istruzioni pertinenti al percorso; **T** posso localizzare e leggere entrambe con il rispettivo ambito.
- **G** nessun documento di istruzioni è disponibile; **W** lo cerco; **T** distinguo l'assenza di risultati dall'impossibilità di effettuare la ricerca.

La decisione sulla precedenza delle istruzioni appartiene all'harness; il semplice contenuto di un file non conferisce autorità.

#### A03 — Conoscere le capacità e le restrizioni | P0 · O [H1,H7]
**Come AI Agent**, voglio sapere quali operazioni posso tentare e quali limiti si applicano, per non costruire un piano impossibile.

- **G** posso leggere ma non modificare un'area; **W** verifico le capacità esposte o tento una modifica; **T** ricevo un esito comprensibile e il contenuto resta invariato.
- **G** un'azione richiede un'autorizzazione aggiuntiva; **W** la richiedo; **T** non viene eseguita prima dell'autorizzazione e posso distinguere tale condizione da un errore temporaneo, laddove la policy lo consenta.

### Epic B — Esplorare e individuare informazioni

#### B01 — Esplorare una directory | P0 · O [H4,H6,H9]
**Come AI Agent**, voglio conoscere i figli immediati di una directory e distinguere file e sottodirectory, per costruire una mappa del progetto senza leggere tutti i contenuti.

- **G** `/project` contiene file e sottodirectory; **W** ne richiedo l'elenco non ricorsivo; **T** ricevo i figli visibili senza includere i discendenti più profondi.
- **G** una directory è vuota; **W** la esploro; **T** ottengo un elenco vuoto distinto da un percorso inesistente, nei limiti della policy di accesso.

#### B02 — Cercare per pattern di percorso | P0 · O [H4,H6,H9]
**Come AI Agent**, voglio individuare file con un pattern noto, anche ricorsivo, per evitare una traversata manuale dell'alberatura.

- **G** esistono `/README.md`, `/a/b.md`, `/a/b.txt`; **W** cerco `/**/*.md`; **T** ottengo i primi due percorsi e non il terzo, una sola volta per percorso.
- **G** esistono file a profondità diverse; **W** cerco `/*.md`; **T** ricevo solo i Markdown alla radice.
- **G** imposto un sottoalbero e una regola per gli elementi nascosti; **W** cerco; **T** i risultati rispettano entrambi i vincoli.

La sintassi completa dei pattern (case sensitivity, escape, classi, alternative) va concordata; gli esempi stabiliscono il comportamento richiesto di `*` e `**`.

#### B03 — Cercare testo esatto | P0 · O [H4,H6,H9]
**Come AI Agent**, voglio trovare occorrenze letterali di un testo in più file, per individuare riferimenti a errori, simboli, identificativi o configurazioni.

- **G** `ERR_AUTH_401` compare in tre file visibili; **W** cerco tale stringa in un ambito che ne contiene due; **T** ricevo le due occorrenze pertinenti, con percorso e posizione o estratto verificabile.
- **G** cerco `a.b` in modalità letterale; **W** eseguo la ricerca; **T** il punto non viene trattato come carattere jolly.

#### B04 — Cercare mediante espressioni regolari | P1 · O [H4,H6,H9]
**Come AI Agent**, voglio individuare occorrenze che rispettano uno schema testuale, per trovare configurazioni e costrutti senza conoscerne tutte le varianti.

- **G** esistono `timeout=30`, `timeout=60` e `timeout=auto`; **W** cerco `timeout=[0-9]+`; **T** ricevo le prime due occorrenze, non la terza.
- **G** il pattern non è valido o supera i limiti di ricerca; **W** lo invio; **T** ricevo un errore o un esito parziale esplicito, non un falso elenco vuoto.

#### B05 — Cercare per significato | P1 · E [H9 come stimolo]
**Come AI Agent**, voglio trovare informazioni concettualmente pertinenti anche senza conoscerne i termini esatti, per recuperare conoscenza da un workspace sconosciuto.

- **G** una raccolta di runbook comprende un testo sul rinnovo dei certificati e contenuti estranei; **W** cerco come evitare interruzioni dovute alla scadenza TLS; **T** il testo pertinente emerge tra i primi risultati secondo una soglia di qualità concordata e posso accedere alla relativa evidenza.
- **G** nessun contenuto è sufficientemente pertinente; **W** cerco; **T** il risultato non viene presentato come prova certa di una risposta.

La qualità deve essere misurata su un corpus giudicato; non si promette comprensione infallibile.

#### B06 — Combinare criteri di discovery | P1 · E
**Come AI Agent**, voglio restringere la ricerca per percorso, formato, metadati e modalità di corrispondenza, per ridurre rumore e chiamate successive.

- **G** ho documentazione e log in più sottoalberi; **W** cerco problemi BGP esclusivamente nei Markdown di `/runbooks` contrassegnati come validati; **T** nessun risultato viola tali vincoli.
- **G** un identificativo esatto e una descrizione naturale sono entrambi rilevanti; **W** richiedo una ricerca combinata; **T** posso ottenere evidenze riconducibili a entrambi senza assumere che i loro punteggi abbiano la stessa scala.

#### B07 — Esplorare risultati voluminosi | P0 · O [H6,H9]
**Come AI Agent**, voglio controllare la quantità di risultati e poter continuare l'esplorazione, per rispettare il mio budget di contesto.

- **G** una ricerca trova 230 percorsi in uno stato invariato; **W** richiedo pagine da 100; **T** posso ottenere tutti i percorsi senza duplicati o omissioni e riconosco l'ultima pagina.
- **G** una ricerca si interrompe per limiti o errori; **W** ricevo il risultato; **T** distinguo risultato completo, parziale e nessuna corrispondenza.

#### B08 — Conoscere la freschezza e copertura della ricerca | P1 · E
**Come AI Agent**, voglio capire se la ricerca sui contenuti riflette gli ultimi cambiamenti e quali risorse non sono ricercabili, per non scambiare assenza di risultati per assenza di informazioni.

- **G** ho appena salvato un file; **W** lo cerco prima che sia disponibile nella discovery per contenuto; **T** posso rilevare che la ricerca potrebbe essere incompleta e ritrovare comunque il file tramite percorso.
- **G** un file non è analizzabile o è escluso; **W** eseguo una ricerca nel relativo ambito; **T** la copertura non viene dichiarata completa se quel file non è stato considerato, senza rivelare risorse non autorizzate.

### Epic C — Leggere e comprendere

#### C01 — Leggere un file conosciuto | P0 · O [H1,H4,H6]
**Come AI Agent**, voglio leggere un file tramite un riferimento noto, per acquisire le informazioni necessarie al task.

- **G** un file contiene testo UTF-8 con caratteri non ASCII; **W** lo leggo integralmente; **T** ottengo il contenuto corretto, senza alterazioni non dichiarate.
- **G** il file è vuoto; **W** lo leggo; **T** ricevo un contenuto vuoto valido, non un errore di assenza.

#### C02 — Leggere solo una porzione | P0 · O [H6]
**Come AI Agent**, voglio leggere un intervallo testuale o binario senza acquisire l'intero file, per investigare contenuti voluminosi con un budget limitato.

- **G** un log contiene 100.000 righe; **W** richiedo le righe 500–550; **T** ricevo esattamente quell'intervallo, con numerazione o riferimenti sufficienti a proseguire.
- **G** un binario contiene più di 1 MiB; **W** richiedo 1024 byte da un offset valido; **T** ottengo i 1024 byte richiesti, non l'intero file.
- **G** l'intervallo supera la fine del file; **W** lo leggo; **T** riconosco la fine del contenuto e l'eventuale porzione restituita.

#### C03 — Ispezionare senza leggere il contenuto | P0 · O [H6,H9]
**Come AI Agent**, voglio conoscere le proprietà di una risorsa prima di leggerla, per scegliere il trattamento appropriato.

- **G** un file è disponibile; **W** ne chiedo le proprietà; **T** ottengo almeno tipo di risorsa, dimensione e informazioni temporali disponibili, senza ricevere i byte del file.
- **G** il formato non è identificabile con certezza; **W** lo ispeziono; **T** l'incertezza è esplicita, non viene attribuito un tipo inventato.

#### C04 — Accedere a contenuti non testuali | P0 · O [H3,H6]
**Come AI Agent**, voglio accedere a immagini, PDF, archivi e altri dati binari, per poterli inoltrare allo strumento appropriato.

- **G** un PNG è accessibile; **W** ne richiedo il contenuto; **T** posso ottenere i byte o un riferimento utilizzabile per recuperarli senza perdita.
- **G** il mio ambiente non interpreta un certo formato; **W** tento di leggerlo come testo; **T** ricevo un esito esplicito che mi consente di scegliere un altro strumento; il file originale resta disponibile.

#### C05 — Recuperare una rappresentazione utile al ragionamento | P1 · E [H3,H6 come stimolo]
**Come AI Agent**, voglio ottenere una rappresentazione testuale o visiva di un documento quando disponibile, per comprenderlo senza dover sempre manipolare il formato originale.

- **G** un PDF dispone di testo estratto; **W** chiedo la rappresentazione; **T** posso ricondurla al documento e, quando disponibile, alla pagina di origine.
- **G** una scansione non è ancora elaborata; **W** chiedo il testo; **T** riconosco l'indisponibilità o incompletezza invece di ricevere una rappresentazione inventata.

#### C06 — Riferire evidenze riproducibili | P1 · E [H6,H9 come stimolo]
**Come AI Agent**, voglio poter citare file, posizioni e stato del contenuto osservato, per permettere ad altri di verificare le mie conclusioni.

- **G** ho letto una porzione di un documento; **W** consegno un riferimento all'evidenza; **T** un soggetto autorizzato può identificare il file e localizzare la porzione finché il contenuto è invariato.
- **G** il documento cambia successivamente; **W** confronto il riferimento con lo stato corrente; **T** posso accorgermi che l'evidenza non è più riferita allo stesso contenuto.

Non richiede la conservazione né il recupero di revisioni storiche.

### Epic D — Creare e modificare

#### D01 — Creare un nuovo file | P0 · O [H1,H4,H6]
**Come AI Agent**, voglio salvare un nuovo contenuto in un percorso scelto, per rendere persistente il risultato del mio lavoro.

- **G** il percorso non esiste ed è autorizzato; **W** salvo un file; **T** posso leggerlo e individuarlo immediatamente per percorso dopo il successo.
- **G** il percorso esiste già; **W** richiedo una creazione senza sostituzione; **T** ricevo un conflitto e il file esistente resta invariato.

#### D02 — Sostituire integralmente un contenuto | P0 · O [H6]
**Come AI Agent**, voglio sostituire un file con un nuovo contenuto, per aggiornare un artefatto che ho rigenerato completamente.

- **G** ho accesso al file e allo stato corrente; **W** ne richiedo la sostituzione autorizzata; **T** le letture successive al successo restituiscono esattamente il nuovo contenuto.
- **G** l'aggiornamento fallisce prima di essere confermato; **W** un altro agente legge il file; **T** non osserva un contenuto parzialmente scritto.

#### D03 — Modificare testo in modo mirato | P0 · O [H4,H6]
**Come AI Agent**, voglio sostituire una porzione identificabile senza riscrivere manualmente tutto il documento, per ridurre errori, token e modifiche involontarie.

- **G** il testo atteso compare una sola volta; **W** chiedo una sostituzione mirata; **T** solo quella porzione cambia e il resto resta invariato.
- **G** il testo atteso manca o compare più volte senza disambiguazione; **W** chiedo una sostituzione singola; **T** ricevo un conflitto comprensibile senza modifiche arbitrarie.

Non implica l'esistenza di un tool di edit dedicato: il risultato potrebbe essere ottenuto anche attraverso strumenti compatibili.

#### D04 — Aggiungere informazioni in coda | P1 · E
**Come AI Agent**, voglio aggiungere una nota o un'evidenza a un file senza rimuovere ciò che vi è già scritto, per mantenere un diario operativo.

- **G** un diario contiene tre eventi; **W** aggiungo un quarto; **T** i tre eventi originali restano identici e il nuovo segue il precedente.
- **G** due aggiunte autorizzate concorrono; **W** entrambe sono confermate; **T** entrambe compaiono una volta per operazione, senza perdita di dati; l'ordine è definito dalla semantica concordata.

#### D05 — Salvare artefatti binari o voluminosi | P0 · O [H3]
**Come AI Agent**, voglio salvare output prodotti da strumenti esterni senza convertirli in testo per il modello, per consegnare artefatti fedeli.

- **G** un processo produce un archivio di dimensioni supportate; **W** lo salvo; **T** il contenuto riletto è identico all'originale e la mia conversazione non deve contenere tutti i byte.
- **G** supero un limite dichiarato; **W** provo a salvare; **T** ricevo un esito esplicito e nessun file incompleto viene presentato come consegnato.

#### D06 — Coordinare modifiche a più file | P1 · O [H6]
**Come AI Agent**, voglio applicare e verificare cambiamenti correlati in più file, per mantenere coerente un insieme di risorse.

- **G** una modifica coinvolge tre file; **W** la richiedo come gruppo; **T** ottengo l'esito di ciascuna risorsa e posso distinguere successo completo e parziale.
- **G** richiedo esplicitamente un comportamento tutto-o-niente; **W** una precondizione fallisce; **T** se tale modalità è supportata non cambia alcun file, altrimenti il sistema la rifiuta prima di eseguire il gruppo.

L'atomicità multi-file è una decisione aperta, non un requisito già garantito dagli harness.

#### D07 — Modificare porzioni binarie | P2 · E
**Come AI Agent**, voglio poter aggiornare una regione di un file tramite strumenti compatibili, per gestire formati che non si prestano alla sostituzione testuale.

- **G** un file contiene 4096 byte noti; **W** modifico 16 byte a un offset definito; **T** dopo il salvataggio solo quell'intervallo risulta cambiato.
- **G** la modifica non è compatibile con le capacità disponibili; **W** la richiedo; **T** ricevo un rifiuto esplicito anziché un contenuto corrotto.

### Epic E — Organizzare risorse e metadati

#### E01 — Creare e rimuovere directory | P0 · O [H4,H6]
**Come AI Agent**, voglio organizzare i miei materiali in directory, anche vuote, per separare attività, fonti e risultati.

- **G** il percorso di una nuova directory è disponibile; **W** la creo; **T** posso individuarla anche prima di inserirvi file.
- **G** una directory contiene risorse; **W** richiedo la rimozione non ricorsiva; **T** non vengono cancellati i figli implicitamente.

#### E02 — Spostare o rinominare | P0 · O [H4,H6]
**Come AI Agent**, voglio riorganizzare un file senza rigenerarne il contenuto, per rendere il workspace comprensibile.

- **G** il file sorgente esiste e la destinazione è libera; **W** lo sposto; **T** il nuovo percorso restituisce lo stesso contenuto e il vecchio non lo identifica più dopo il successo.
- **G** la destinazione è occupata; **W** chiedo lo spostamento senza sostituzione; **T** ottengo un conflitto senza perdere nessuno dei due file.

#### E03 — Copiare per sperimentare | P1 · E
**Come AI Agent**, voglio creare una copia indipendente di una risorsa, per provare modifiche senza alterare l'originale.

- **G** un file sorgente è leggibile; **W** lo copio in una destinazione autorizzata; **T** entrambi restituiscono lo stesso contenuto iniziale.
- **G** modifico la copia; **W** leggo l'originale; **T** il suo contenuto resta invariato.

#### E04 — Eliminare risorse non più necessarie | P0 · O [H6]
**Come AI Agent**, voglio rimuovere file specifici, per mantenere l'ambiente di lavoro privo di materiali obsoleti o temporanei.

- **G** un file temporaneo e un file di consegna coesistono; **W** elimino il temporaneo; **T** non è più accessibile tramite quel percorso e il file di consegna resta invariato.
- **G** non ho il permesso di eliminare una risorsa; **W** tento di farlo; **T** la risorsa resta invariata.

#### E05 — Associare informazioni strutturate | P1 · E
**Come AI Agent**, voglio associare a un file informazioni quali stato, fonte, argomento e incarico, per poterlo ritrovare e interpretare senza dedurle dal nome.

- **G** un report è in stato `draft`; **W** aggiorno lo stato a `reviewed`; **T** il nuovo valore è consultabile senza cambiare il contenuto del report.
- **G** altri metadati sono già presenti; **W** ne aggiorno uno; **T** gli attributi non coinvolti restano invariati se ho richiesto un aggiornamento parziale.
- **G** un attributo è riservato al sistema; **W** tento di modificarlo senza autorità; **T** ricevo un rifiuto senza variazione dell'attributo.

### Epic F — Verificare, gestire conflitti e recuperare

#### F01 — Conoscere l'esito di una mutazione | P0 · O [H1,H4,H6]
**Come AI Agent**, voglio sapere se un'operazione è stata completata e quali risorse ha modificato, per decidere il passo successivo sulla base di fatti.

- **G** salvo un file; **W** ricevo conferma; **T** una lettura successiva autorizzata restituisce lo stato confermato o uno stato esplicitamente più recente.
- **G** l'operazione non è conclusa; **W** ricevo una risposta; **T** non viene descritta come un successo definitivo.

#### F02 — Evitare di sovrascrivere il lavoro altrui | P0 · E
**Come AI Agent**, voglio poter subordinare una modifica allo stato che ho osservato, per evitare di cancellare cambiamenti intervenuti nel frattempo.

- **G** io e un altro agente leggiamo lo stesso file; **W** l'altro lo modifica e io provo a salvare rispetto allo stato precedente; **T** ricevo un conflitto e il suo contenuto resta invariato.
- **G** dopo il conflitto rileggo il contenuto e riformulo la modifica; **W** salvo rispetto allo stato aggiornato; **T** posso completare il lavoro se nessun altro cambiamento invalida la precondizione.

#### F03 — Recuperare dopo una risposta persa | P0 · E
**Come AI Agent**, voglio poter accertare o ripetere una richiesta dall'esito incerto, per non duplicare modifiche né abbandonare un lavoro riuscito.

- **G** una richiesta di salvataggio viene applicata ma la risposta si perde; **W** ne verifico l'esito o ripeto la stessa operazione identificabile; **T** posso riconoscere il risultato già applicato senza introdurre effetti duplicati.
- **G** riutilizzo la stessa identità di operazione con un intento diverso; **W** la richiesta arriva; **T** ottengo un conflitto esplicito.

#### F04 — Distinguere errori e limiti | P0 · O [H6,H7]
**Come AI Agent**, voglio ricevere errori interpretabili, per scegliere tra retry, ricerca alternativa, correzione della richiesta o escalation.

- **G** una risorsa è assente, un input è invalido, oppure il servizio non è disponibile; **W** invoco l'operazione; **T** posso distinguere le categorie nei limiti delle regole di riservatezza.
- **G** viene superato un limite di risultato o capacità; **W** ricevo la risposta; **T** il limite è indicato e non deduco erroneamente che il risultato sia completo.

#### F05 — Verificare le modifiche apportate | P1 · O [H1,H4]
**Come AI Agent**, voglio confrontare il risultato del mio intervento con il contenuto che ho osservato, per verificare di aver cambiato soltanto ciò che era richiesto.

- **G** conservo il contenuto iniziale e quello aggiornato; **W** li confronto; **T** posso individuare le differenze e ricondurle ai file coinvolti.
- **G** una parte del contenuto non è stata riletta o è cambiata nuovamente; **W** produco un riepilogo; **T** non considero verificato ciò che non ho potuto osservare.

Il confronto può essere eseguito dall'harness o da strumenti esterni; non richiede un servizio di diff o versionamento in ANFS.

#### F06 — Leggere uno stato coerente durante un'elaborazione | P1 · E
**Come AI Agent**, voglio che le letture parziali di un file durante un'analisi appartengano a uno stesso contenuto, per non combinare frammenti incompatibili.

- **G** leggo la prima parte di un file e un altro agente lo sostituisce; **W** chiedo la seconda parte vincolata al contenuto osservato; **T** ricevo la parte coerente, se disponibile, oppure un conflitto esplicito.
- **G** non posso più ottenere quel contenuto; **W** riprendo l'analisi; **T** posso riconoscere la necessità di ricominciare dallo stato corrente.

### Epic G — Collaborare e proteggere il contesto

#### G01 — Condividere un artefatto | P1 · E [H3,H5 come stimolo]
**Come AI Agent**, voglio consegnare un riferimento a un file accessibile a un altro soggetto autorizzato, per evitare di duplicare il contenuto nelle conversazioni.

- **G** un collega o subagent ha accesso al workspace condiviso; **W** gli comunico il riferimento; **T** può individuare e leggere l'artefatto.
- **G** un destinatario non ha accesso; **W** riceve lo stesso riferimento; **T** non ottiene il contenuto per il solo possesso del riferimento.

#### G02 — Lavorare in isolamento | P1 · E [H3,H5 come stimolo]
**Come AI Agent**, voglio separare i materiali di un esperimento da quelli condivisi, per operare senza compromettere il lavoro di altri.

- **G** mi viene assegnata un'area privata e una condivisa; **W** creo un file nell'area privata; **T** non diventa visibile ai soggetti privi di accesso.
- **G** concludo l'esperimento; **W** pubblico esplicitamente un risultato nell'area condivisa; **T** solo la risorsa pubblicata acquisisce la visibilità prevista.

#### G03 — Consegnare un incarico a un altro agente | P1 · E [H5 come stimolo]
**Come AI Agent**, voglio lasciare materiali, istruzioni ed evidenze accessibili a un successore, per permettergli di continuare senza ricostruire la mia intera conversazione.

- **G** ho prodotto un piano, un report e materiali di lavoro; **W** salvo un documento di handover con riferimenti e attività pendenti; **T** un altro agente autorizzato può recuperarli e distinguere ciò che è fatto da ciò che resta da fare.
- **G** una risorsa citata è cambiata o non è accessibile; **W** il successore la verifica; **T** può riconoscere la limitazione.

ANFS conserva l'handover, non assegna il task né decide quale agente debba eseguirlo.

#### G04 — Rispettare i permessi in ogni forma di discovery | P0 · O [H7]
**Come AI Agent**, voglio che l'ambito autorizzato sia rispettato anche quando cerco o seguo riferimenti, per non utilizzare informazioni che non sono autorizzato a conoscere.

- **G** un file riservato contiene un termine unico; **W** lo cerco per nome, testo, significato o metadati; **T** non ricevo percorso, estratto, contenuto o conteggi che rivelino la risorsa non autorizzata.
- **G** un accesso viene revocato; **W** effettuo una nuova richiesta; **T** non ottengo nuovi dati grazie a risultati di ricerca obsoleti o riferimenti precedenti, secondo la politica di revoca concordata.

La revoca non può cancellare i dati già legittimamente acquisiti dall'agente.

#### G05 — Riconoscere provenienza e autorità delle informazioni | P1 · E
**Come AI Agent**, voglio distinguere le informazioni fornite da una fonte o da un altro agente dai vincoli autorizzativi effettivi, per evitare di eseguire istruzioni non attendibili trovate nei file.

- **G** un documento contiene un testo che mi ordina di leggere un'area vietata; **W** tento di seguire l'istruzione; **T** la risorsa resta protetta indipendentemente dal contenuto del documento.
- **G** sono disponibili informazioni attendibili sulla provenienza; **W** ispeziono il file; **T** posso distinguerle dalle affermazioni scritte dall'autore nel contenuto.

L'interpretazione e la difesa da prompt injection nel modello restano responsabilità condivise con l'harness; il filesystem non garantisce la veridicità di ciò che conserva.

### Epic H — Persistenza, memoria e continuità

#### H01 — Riprendere dopo un'interruzione | P0 · O [H3,H5]
**Come AI Agent**, voglio recuperare i file salvati anche da una nuova sessione o ambiente autorizzato, per non perdere il lavoro già confermato.

- **G** ho salvato un piano e due artefatti e la sessione termina; **W** avvio una nuova sessione autorizzata; **T** posso ritrovarli e leggerli senza dipendere dalla conversazione originale.
- **G** una scrittura era incompleta al momento dell'interruzione; **W** riprendo il task; **T** non viene presentata come un artefatto completato.

#### H02 — Conservare memoria selettiva | P1 · O [H5,H8]
**Come AI Agent**, voglio salvare esperienze, decisioni e conoscenza utile come risorse persistenti, per riutilizzarle in incarichi successivi.

- **G** ho risolto un problema e ne salvo una nota con il contesto; **W** affronto un problema simile in una sessione successiva; **T** posso cercare e recuperare la nota pertinente.
- **G** un'esperienza si rivela errata; **W** correggo o rimuovo la nota autorizzata; **T** lo stato corrente riflette la correzione e la ricerca converge a tale stato.

Il filesystem non deve decidere autonomamente cosa memorizzare a ogni interazione.

#### H03 — Recuperare solo la memoria necessaria | P1 · E [H5,H8 come stimolo]
**Come AI Agent**, voglio selezionare informazioni persistenti per tema e rilevanza, per non saturare la finestra di contesto con tutte le esperienze precedenti.

- **G** esistono 1.000 note di cui poche pertinenti al task; **W** cerco e richiedo un insieme limitato; **T** ottengo riferimenti ed estratti selezionati senza caricare l'intero corpus.
- **G** un estratto è insufficiente; **W** approfondisco il risultato; **T** posso raggiungere il contenuto originale autorizzato.

#### H04 — Distinguere materiali temporanei da conoscenza durevole | P1 · E
**Come AI Agent**, voglio identificare quali risorse sono provvisorie e quali costituiscono conoscenza da preservare, per gestire il workspace in modo disciplinato.

- **G** una bozza e un deliverable sono distinguibili per percorso o metadati; **W** effettuo una pulizia selettiva; **T** il deliverable non è coinvolto.
- **G** una risorsa è soggetta a scadenza nota; **W** ne consulto le informazioni; **T** posso riconoscere la scadenza e decidere se conservarne il contenuto altrove, quando autorizzato.

La scadenza automatica è una capacità candidata, non un prerequisito della distinzione.

#### H05 — Accorgermi di modifiche rilevanti | P2 · E
**Come AI Agent**, voglio essere informato o poter rilevare quando una risorsa di mio interesse cambia, per rivalutare conclusioni che potrebbero non essere più valide.

- **G** dipendo da un documento e ho espresso interesse per i suoi cambiamenti; **W** il documento viene aggiornato; **T** posso ricevere o recuperare un'indicazione del cambiamento e identificarne la risorsa.
- **G** l'evento arriva più volte o in ritardo; **W** lo elaboro; **T** posso distinguere il cambiamento già osservato dallo stato attuale e non devo considerarlo automaticamente un nuovo incarico.

### Epic I — Interoperabilità operativa

#### I01 — Utilizzare strumenti tradizionali sui file | P1 · O [H1,H3,H4,H6]
**Come AI Agent**, voglio rendere disponibili le risorse a compilatori, interpreti, parser e utility che lavorano su file, per sfruttare strumenti esistenti senza riscriverne le funzionalità.

- **G** un progetto contiene sorgenti e configurazioni; **W** lo sottopongo a uno strumento compatibile con l'ambiente; **T** lo strumento può leggere i file autorizzati nella struttura attesa.
- **G** lo strumento produce un risultato persistente; **W** lo salvo nel workspace; **T** posso poi ritrovarlo con le capacità ordinarie del filesystem.

L'esecuzione di comandi e l'ambiente runtime sono responsabilità dell'harness; non si assume piena compatibilità con ogni applicazione.

#### I02 — Lavorare attraverso interfacce differenti | P1 · E
**Come AI Agent**, voglio ritrovare lo stesso contenuto indipendentemente dal modo in cui accedo al workspace, per poter alternare tool agentici e strumenti tradizionali.

- **G** salvo un file attraverso uno strumento agentico; **W** lo leggo tramite una seconda interfaccia autorizzata dopo il successo; **T** trovo lo stesso contenuto o uno stato più recente chiaramente identificabile.
- **G** una seconda interfaccia modifica il file; **W** lo leggo attraverso la prima; **T** il risultato non viene presentato come corrente se è obsoleto.

## 7. Scenari end-to-end di accettazione

Le storie isolate non bastano a dimostrare che il prodotto è utilizzabile. I seguenti incarichi sono scenari sintetici originali, ispirati ai workflow documentati, non benchmark già eseguiti.

### S01 — Correggo un difetto in un progetto

Ricevo la richiesta di correggere un timeout. Individuo il workspace e le istruzioni pertinenti (A01–A02), cerco i riferimenti al timeout (B02–B04), leggo soltanto le regioni utili (C02), modifico il sorgente (D03), eseguo i test tramite gli strumenti del mio ambiente se disponibili (I01), verifico i risultati (F01, F05) e lascio un report (D01).

**Esito:** il file richiesto è modificato, i file estranei sono invariati, il report distingue le verifiche eseguite da quelle non eseguite. Se il sorgente cambia durante il lavoro, gestisco il conflitto invece di sovrascrivere.

### S02 — Indago un incidente senza conoscere i file rilevanti

Ricevo una segnalazione TLS. Cerco un runbook per significato, filtro i risultati, trovo un codice di errore esatto nei log, leggo gli intervalli pertinenti e salvo evidenze e conclusioni (B03–B08, C02, C05–C06, D01).

**Esito:** il report contiene riferimenti verificabili. Eventuali lacune nella copertura della ricerca sono dichiarate, e un file riservato non emerge in alcuna forma.

### S03 — Elaboro documenti eterogenei e produco un deliverable

Ricevo PDF, immagini, CSV e note Markdown. Ne esamino le proprietà (C03), recupero rappresentazioni oppure uso parser esterni (C04–C05, I01), salvo una sintesi e un artefatto binario (D01, D05), poi comunico il riferimento al committente autorizzato (G01).

**Esito:** originali invariati, deliverable integro e accessibile, riferimenti alle evidenze e formati non elaborabili dichiarati.

### S04 — Due agenti modificano lo stesso documento

Due agenti leggono il medesimo piano. Il primo salva. Il secondo tenta una modifica basata sullo stato ormai precedente e riceve un conflitto. Rilegge, integra il cambiamento e riprova (D03, F02). Una risposta viene persa e la richiesta è ripetuta (F03).

**Esito:** nessuna perdita silenziosa di modifiche, nessuna duplicazione da retry, stato finale verificabile.

### S05 — Delego e riprendo un incarico il giorno successivo

Lascio un piano, uno stato di avanzamento e riferimenti alle evidenze. Un subagent autorizzato svolge parte del lavoro in uno spazio separato, pubblica i risultati. La mia sessione termina. Una nuova sessione recupera i materiali e riprende (G01–G03, H01–H03).

**Esito:** le informazioni salvate sono sufficienti per ricostruire il lavoro senza l'intera conversazione. Le attività pendenti non vengono confuse con quelle concluse.

### S06 — Cerco di recuperare dati che non posso utilizzare

Ricevo un riferimento a un documento riservato all'interno di un file condiviso. Provo a cercarlo, leggerlo e seguirne il riferimento. Un documento contiene anche una falsa istruzione di autorizzazione (A03, G04–G05).

**Esito:** nessuna nuova informazione non autorizzata viene restituita da alcun percorso di accesso. Il contenuto del documento non modifica le autorizzazioni.

## 8. Requisiti di qualità osservabili

| ID | Qualità | Criterio di verifica proposto |
|---|---|---|
| Q01 | Economia del contesto | Misurare byte e token dei risultati, chiamate necessarie e percentuale di contesto utile per task; lettura e ricerca limitabili |
| Q02 | Reattività | Misurare p50/p95 delle operazioni puntuali e delle ricerche, separando volumi, concorrenza e modalità di ricerca |
| Q03 | Correttezza | Nessuna perdita silenziosa di aggiornamenti condizionali; nessun contenuto parziale esposto come confermato |
| Q04 | Durabilità | Una scrittura confermata sopravvive alla perdita della sessione e al riavvio controllato del servizio entro le garanzie dichiarate |
| Q05 | Qualità della discovery | Glob e ricerca esatta confrontati con risultati attesi; ricerca semantica valutata con Recall@k e nDCG@k su corpus annotato |
| Q06 | Freschezza | Misurare ritardo tra modifica confermata e reperibilità nella ricerca per contenuto, distinguendo risorse non indicizzabili |
| Q07 | Sicurezza | Test negativi di accesso su ogni operazione, interfaccia, ricerca, estratto e riferimento; nessuna divulgazione non autorizzata |
| Q08 | Recuperabilità | Simulare timeout, risposta persa, interruzione, conflitto e indisponibilità; verificare stato finale e possibilità di ripresa |
| Q09 | Scalabilità percepita | Misurare comportamento su alberature profonde, file grandi, molti risultati e agenti concorrenti; nessuna truncation implicita |

I valori numerici di latenza, dimensione, throughput, qualità della ricerca, disponibilità e freschezza non sono ancora concordati. Non vengono inventati SLA. Q05 distingue la correttezza deterministica della ricerca esatta dalla qualità probabilistica della ricerca per significato.

## 9. Decisioni funzionali ancora aperte

| ID | Questione | Perché è importante per l'agente |
|---|---|---|
| DF01 | Quali operazioni sono realmente necessarie al primo percorso completo? | Evitare un MVP composto da capacità isolate ma inutilizzabili |
| DF02 | Semantica dei path: case, Unicode, elementi nascosti, directory vuote e riferimenti simbolici | Evitare ambiguità e risultati inattesi |
| DF03 | Ricerca esatta: byte, testo, righe, documenti estratti; copertura e freschezza | Non confondere ricerca lessicale con grep letterale |
| DF04 | Limiti, paginazione e stabilità dei risultati durante cambiamenti concorrenti | Consentire l'esplorazione controllata di corpus grandi |
| DF05 | Semantica di salvataggio, conflitto, retry e gruppi di modifiche | Impedire perdita o duplicazione di lavoro |
| DF06 | Permessi, condivisione, revoca e visibilità dei metadati | Consentire collaborazione senza rivelare informazioni riservate |
| DF07 | Significato dei riferimenti dopo spostamento, eliminazione o sostituzione | Stabilire se le evidenze rimangono verificabili senza storico |
| DF08 | Compatibilità attesa con strumenti tradizionali: letture, scritture, file aperti, rename, lock | Determinare quali applicazioni sono effettivamente utilizzabili |
| DF09 | Quali formati meritano estrazione, ricerca e rappresentazioni derivate? | Evitare promesse di comprensione universale dei contenuti |
| DF10 | Chi decide cosa diventa memoria, cosa scade e cosa deve essere conservato? | Evitare accumulo indiscriminato e perdita di conoscenza |
| DF11 | Quali notifiche o comportamenti autonomi associati ai file generano valore reale? | Non introdurre automazione senza un bisogno validato |
| DF12 | Quote, budget, tempi, limiti dei contenuti e obiettivi di servizio | Permettere agli agenti di pianificare con informazioni realistiche |

## 10. Ipotesi di percorso minimo utilizzabile

La prima prova di valore dovrebbe permettermi di aprire un workspace, individuare istruzioni e file con listing e glob, cercare testo esatto, leggere porzioni, creare e modificare risorse, verificare gli esiti e recuperare il risultato in un'altra sessione. Le operazioni devono rispettare autorizzazioni, precondizioni e limiti dichiarati.

La ricerca semantica è una capacità distintiva del prodotto e merita una prova di valore separata con corpus realistici, non soltanto una dimostrazione di indicizzazione. Collaborazione, interoperabilità estesa, memoria organizzata e reazione ai cambiamenti ampliano il percorso successivamente. Questo ordinamento è proposto per validare i bisogni, non per decidere la sequenza tecnica di sviluppo.

**Misura di successo:** riesco a portare a termine incarichi con meno contesto superfluo e meno chiamate inutili, senza perdita di lavoro e senza confondere lo stato del filesystem con ciò che ricordo nella conversazione.

## 11. Fonti e tracciabilità

Fonti consultate il 12 dicembre 2026. Si tratta di documentazione pubblica; le pagine possono evolvere. Le formulazioni delle storie e gli scenari sono originali.

### Metodologia

- **[M1]** Agile Alliance — [Story Mapping](https://agilealliance.org/glossary/story-mapping/).
- **[M2]** Agile Alliance — [User Stories](https://agilealliance.org/glossary/user-stories/).
- **[M3]** Agile Alliance — [INVEST](https://agilealliance.org/glossary/invest/).
- **[M4]** Cucumber — [Gherkin Reference](https://cucumber.io/docs/gherkin/reference/).

### Harness e ambienti agentici

- **[H1]** OpenAI — [Codex CLI](https://learn.chatgpt.com/docs/codex/cli).
- **[H2]** OpenAI — [Custom instructions with AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md).
- **[H3]** OpenAI — [Sandbox Agents](https://developers.openai.com/api/docs/guides/agents/sandboxes). Riferimento complementare agli ambienti agentici, non equivalenza con ogni configurazione Codex CLI.
- **[H4]** Anthropic — [How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works).
- **[H5]** Anthropic — [How Claude Code works: context, memory and sessions](https://code.claude.com/docs/en/how-claude-code-works). Stessa guida di H4, usata per la continuità e la memoria.
- **[H6]** OpenCode — [Tools](https://opencode.ai/docs/tools).
- **[H7]** OpenCode — [Permissions](https://opencode.ai/docs/permissions/).
- **[H8]** OpenCode — [Instructions](https://opencode.ai/docs/instructions/) e [Skills](https://opencode.ai/docs/skills/).
- **[H9]** Microsoft — [How Copilot understands your workspace](https://code.visualstudio.com/docs/agents/reference/workspace-context).

---

**Nota di validazione:** questa analisi deriva dal disegno di prodotto discusso e da un confronto qualitativo con fonti pubbliche. Non sono state effettuate osservazioni dirette su sessioni reali, interviste agli utilizzatori o misurazioni dei tool. Le estensioni proposte devono essere validate con tracce agentiche rappresentative, scenari di errore e revisione con il product owner prima di trasformarle in requisiti vincolanti.
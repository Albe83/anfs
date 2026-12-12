# ANFS — Use Case Diagram: AI Agent

| Attributo | Valore |
|---|---|
| Versione | 0.1 — proposta per revisione |
| Documento sorgente | [ANFS — User stories dell'AI Agent](ANFS-user-stories-ai-agent.md) |
| Attore primario | AI Agent |
| Perimetro | ANFS come black box |
| Stato | Discovery |

## 1. Metodo

I casi d'uso sono derivati dalle 47 user stories del documento sorgente (blob `cf66017145cf56e3c748f5c6156c6dc008a9db1aaacc5bcdbb818992da1859a7`). Sono aggregati per obiettivi osservabili dell'agente, non per API, componenti interni o tecnologie. Le associazioni non rappresentano una sequenza temporale.

Coding agent, research agent, SRE agent, document agent e subagent sono contesti operativi dello stesso ruolo. Un secondo agente autorizzato può partecipare ai casi di collaborazione come ulteriore istanza di tale ruolo. Non vengono ancora modellati utenti umani o amministratori. I File Actor dell'architettura tecnica non sono attori UML esterni.

## 2. Diagramma generale

```mermaid
flowchart LR
    A["«actor» AI Agent"]
    subgraph ANFS["Agent Native Filesystem"]
        direction TB
        subgraph Discovery["Accesso e discovery"]
            U01([Accedere al workspace])
            U02([Esplorare il filesystem])
            U03([Cercare contenuti])
            U04([Ispezionare una risorsa])
            U05([Leggere contenuti])
        end
        subgraph Management["Gestione delle risorse"]
            U06([Creare file])
            U07([Modificare contenuti])
            U08([Modificare più file])
            U09([Organizzare il namespace])
            U10([Gestire metadati])
            U11([Verificare o recuperare un'operazione])
        end
        subgraph Collaboration["Collaborazione e continuità"]
            U12([Condividere artefatti])
            U13([Riprendere il lavoro])
            U14([Conservare e recuperare memoria])
            U15([Rilevare modifiche])
        end
    end
    A --- U01 & U02 & U03 & U04 & U05
    A --- U06 & U07 & U08 & U09 & U10 & U11
    A --- U12 & U13 & U14 & U15
```

Mermaid fornisce una rappresentazione leggibile su GitHub, non una notazione UML nativa per i casi d'uso. Il modello formale è mantenuto nel [sorgente PlantUML autonomo](ANFS-use-case-diagram.puml). La rappresentazione SVG sottostante è derivata dagli stessi 15 casi d'uso e associazioni; non è un export del renderer PlantUML. In caso di divergenza, fa riferimento il sorgente `.puml`.

![Diagramma UML formale — AI Agent](ANFS-use-case-diagram.svg)

Per rigenerare un export tramite PlantUML, da questa directory eseguire `plantuml -charset UTF-8 -tsvg ANFS-use-case-diagram.puml` con PlantUML installato.

<details>
<summary>Sorgente PlantUML</summary>

```plantuml
@startuml
left to right direction
actor "AI Agent" as A
rectangle "Agent Native Filesystem" {
  package "Accesso e discovery" {
    usecase "UC01 — Accedere al workspace" as U01
    usecase "UC02 — Esplorare il filesystem" as U02
    usecase "UC03 — Cercare contenuti" as U03
    usecase "UC04 — Ispezionare una risorsa" as U04
    usecase "UC05 — Leggere contenuti" as U05
  }
  package "Gestione delle risorse" {
    usecase "UC06 — Creare file" as U06
    usecase "UC07 — Modificare contenuti" as U07
    usecase "UC08 — Modificare più file" as U08
    usecase "UC09 — Organizzare il namespace" as U09
    usecase "UC10 — Gestire metadati" as U10
    usecase "UC11 — Verificare o recuperare un'operazione" as U11
  }
  package "Collaborazione e continuità" {
    usecase "UC12 — Condividere artefatti" as U12
    usecase "UC13 — Riprendere il lavoro" as U13
    usecase "UC14 — Conservare e recuperare memoria" as U14
    usecase "UC15 — Rilevare modifiche" as U15
  }
}
A -- U01
A -- U02
A -- U03
A -- U04
A -- U05
A -- U06
A -- U07
A -- U08
A -- U09
A -- U10
A -- U11
A -- U12
A -- U13
A -- U14
A -- U15
@enduml
```

</details>

## 3. Catalogo e tracciabilità

| ID | Obiettivo dell'agente | Risultato osservabile | User stories |
|---|---|---|---|
| UC01 | Accedere al workspace | Conosco ambito, capacità e restrizioni | A01, A03 |
| UC02 | Esplorare il filesystem | Individuo directory e percorsi tramite listing e glob, comprese le istruzioni applicabili | A02, B01, B02, B07 |
| UC03 | Cercare contenuti | Trovo occorrenze esatte, regex o risultati semantici, con filtri, limiti e copertura dichiarati | A02, B03, B04, B05, B06, B07, B08 |
| UC04 | Ispezionare una risorsa | Conosco proprietà, riferimenti, provenienza e informazioni disponibili senza leggere tutto | C03, C06, G05 |
| UC05 | Leggere contenuti | Ottengo tutto o parte del contenuto, anche non testuale o in rappresentazione derivata, con coerenza verificabile | A02, C01, C02, C04, C05, C06, F06 |
| UC06 | Creare file | Salvo un nuovo contenuto testuale, binario o voluminoso | D01, D05 |
| UC07 | Modificare contenuti | Sostituisco, modifico, aggiungo o aggiorno porzioni di contenuto | D02, D03, D04, D07, F02 |
| UC08 | Modificare più file | Coordino un gruppo di modifiche e ne conosco l'esito secondo le garanzie dichiarate | D06, F01, F02 |
| UC09 | Organizzare il namespace | Creo/rimuovo directory, sposto, rinomino, copio o elimino risorse | E01, E02, E03, E04 |
| UC10 | Gestire metadati | Associo e aggiorno informazioni strutturate utilizzabili per la discovery | E05, B06, C03 |
| UC11 | Verificare o recuperare un'operazione | Accerto il risultato, recupero da esiti incerti e posso confrontare gli stati osservati | F01, F02, F03, F04, F05 |
| UC12 | Condividere artefatti | Pubblico riferimenti accessibili a destinatari autorizzati, con isolamento e materiali di handover | G01, G02, G03 |
| UC13 | Riprendere il lavoro | Una nuova sessione recupera materiali confermati e comprende lo stato dell'incarico | H01, G03 |
| UC14 | Conservare e recuperare memoria | Registro conoscenza selettiva, la ritrovo per rilevanza e distinguo risorse temporanee e durevoli | H02, H03, H04 |
| UC15 | Rilevare modifiche | Posso osservare cambiamenti rilevanti e distinguerli da eventi già osservati | H05 |

UC13 e UC14 sono casi d'uso compositi orientati al valore dell'agente: riutilizzano le capacità di creazione, modifica, ricerca, lettura e metadati. Non implicano gestione delle sessioni, orchestrazione di agenti o un sottosistema di memoria autonomo. UC15 resta un'ipotesi P2; non presuppone uno specifico meccanismo di notifica.

## 4. Requisiti trasversali

| Story | Applicazione |
|---|---|
| G04 | Tutte le operazioni, incluse ricerca, listing e risoluzione di riferimenti, rispettano l'ambito autorizzato. |
| F01 | Le mutazioni rendono osservabile il proprio esito. |
| F02 | Le mutazioni condizionali impediscono la perdita silenziosa di aggiornamenti. |
| F03 | Le mutazioni con esito incerto possono essere verificate o ripetute secondo garanzie dichiarate. |
| F04 | Errori, indisponibilità e limiti sono distinguibili entro le regole di sicurezza. |
| I01, I02 | Le risorse possono essere utilizzate attraverso strumenti e interfacce differenti con le garanzie di coerenza dichiarate; non sono nuovi obiettivi di persistenza. |

**Copertura:** tutte le 47 storie sono rappresentate nel catalogo o nei requisiti trasversali. Le storie ripetute indicano riuso o applicazione in più casi d'uso, non nuovi requisiti.

## 5. Dettaglio funzionale di UC03 — Cercare contenuti

```mermaid
flowchart LR
    A["«actor» AI Agent"]
    subgraph ANFS["ANFS — Discovery"]
        S([Cercare contenuti])
        L([Cercare testo esatto])
        R([Cercare con regex])
        V([Cercare per significato])
        F([Combinare criteri e filtri])
        P([Esplorare ulteriori risultati])
    end
    A --- S
    L -->|generalizzazione| S
    R -->|generalizzazione| S
    V -->|generalizzazione| S
    F -.->|«extend»| S
    P -.->|«extend»| S
```

Le prime tre sono specializzazioni del caso di ricerca. Filtri aggiuntivi e ulteriori pagine sono estensioni condizionali quando richieste. La copertura e la freschezza dei risultati costituiscono garanzie osservabili della ricerca, non operazioni necessariamente separate. Il globbing appartiene a UC02: cerca percorsi, non contenuti. La ricerca ibrida è una possibile combinazione di criteri, non un requisito di implementazione.

## 6. Scenari end-to-end

| Scenario sorgente | Use case coinvolti (non sequenza obbligatoria) |
|---|---|
| S01 — Correggere un difetto | UC01, UC02, UC03, UC05, UC06, UC07, UC11 |
| S02 — Indagare un incidente | UC03, UC04, UC05, UC06 |
| S03 — Elaborare documenti e produrre un deliverable | UC04, UC05, UC06, UC12 |
| S04 — Due agenti modificano lo stesso documento | UC05, UC07, UC11 |
| S05 — Delegare e riprendere | UC06, UC12, UC13, UC14 |
| S06 — Tentare accesso non autorizzato | UC01, UC03, UC04, UC05; G04 trasversale |

## 7. Limiti e prossimi passi

Il diagramma non prescrive un flusso di esecuzione, l'atomicità multi-file, una specifica API o una roadmap. Non si aggiungono relazioni UML «include» in assenza di un comportamento obbligatorio dimostrato dalle storie; autorizzazione e correttezza rimangono condizioni trasversali. Il versionamento storico resta fuori perimetro come nel documento sorgente. Il modello è una proposta derivata per revisione, non ancora approvata. Il successivo approfondimento consiste nelle specifiche testuali dei casi d'uso (precondizioni, flusso principale, flussi alternativi, postcondizioni e criteri di accettazione).

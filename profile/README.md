<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ariannalab/.github/main/.assets/branding/arianna-lab-banner.png">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ariannalab/.github/main/.assets/branding/arianna-lab-banner.png">
    <img src="https://raw.githubusercontent.com/ariannalab/.github/main/.assets/branding/arianna-lab-banner.png" alt="Arianna Lab — Open Health Continuity Lab" width="780" style="max-width: 100%; height: auto;">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/ariannalab/.github/blob/main/LICENSE"><img src="https://img.shields.io/badge/Open%20source-Apache%202.0-347D69?style=flat-square" alt="Open source"></a>
  <a href="https://github.com/ariannalab/.github/blob/main/MANIFESTO.md"><img src="https://img.shields.io/badge/Ricerca-aperta-367D91?style=flat-square" alt="Ricerca aperta"></a>
  <a href="https://github.com/ariannalab/.github/blob/main/ROADMAP.md"><img src="https://img.shields.io/badge/Stato-fase%20fondativa-64748B?style=flat-square" alt="Fase fondativa"></a>
  <br>
  <a href="https://arianna.pyragogy.org/"><img src="https://img.shields.io/badge/Patient%20Continuity-Layer-438C82?style=flat-square" alt="Patient Continuity Layer"></a>
  <a href="https://github.com/ariannalab/.github/blob/main/SECURITY.md"><img src="https://img.shields.io/badge/Privacy-by%20design-508774?style=flat-square" alt="Privacy by design"></a>
  <a href="https://pyragogy.org/"><img src="https://img.shields.io/badge/Co--creazione-umano--AI-367D91?style=flat-square" alt="Co-creazione umano-AI"></a>
</p>

<p align="center">
  <a href="https://arianna.pyragogy.org/">Il progetto</a> ·
  <a href="https://hedgedoc.pyragogy.org/yz5AmKPITRea8Pk2WKPUVw">Manifesto in preparazione</a> ·
  <a href="https://arianna.pyragogy.org/partecipa/">Partecipa</a> ·
  <a href="https://github.com/ariannalab/.github/blob/main/en/profile.md">English</a>
</p>


---

## Tenere il filo della cura

Un esame viene prescritto, prenotato, eseguito e refertato. Il documento è nel fascicolo, ma magari nessuno ne ha ancora parlato con la persona. Alla visita successiva bisogna ritrovare il referto, ricordare le indicazioni ricevute e spiegare da capo il motivo di una domanda.

Chi ha vissuto un percorso di cura, o ha accompagnato un familiare, conosce bene questo lavoro.

Arianna.ai nasce a Bergamo, nell'ambito di [Pyragogy](https://pyragogy.org/), proprio per capire se la tecnologia possa renderlo un po' più semplice.

## Che cosa stiamo costruendo

Vorremmo che una persona potesse raccogliere e organizzare la propria storia sanitaria nel tempo: i referti, le visite, le terapie, le misure prese a casa, ma anche le domande e le esperienze che difficilmente trovano spazio in un documento clinico.

E vorremmo che, quando serve, potesse condividere con il professionista ciò che ritiene utile, senza dover ogni volta ricostruire tutto da capo. Il medico dovrebbe poter leggere una sintesi e risalire alle fonti, distinguendo ciò che è documentato da ciò che la persona racconta.

Chiamiamo questa proposta *Patient Continuity Layer*. Non intendiamo sostituire il Fascicolo sanitario elettronico, le cartelle cliniche o il rapporto con il medico.

Oggi esiste un [prototipo esplorabile](https://arianna.pyragogy.org/) con due viste, una per l'assistito e una per il professionista, e dati inventati. La condivisione tra profili distinti, la tracciabilità degli accessi, la revoca e l'utilità nella pratica clinica sono ancora da verificare.

Nel [manifesto progettuale in preparazione](https://hedgedoc.pyragogy.org/yz5AmKPITRea8Pk2WKPUVw) raccontiamo più diffusamente da dove nasce il progetto e quali domande restano aperte.

## Perché un laboratorio

Lavorando ad Arianna ci siamo accorti che alcune domande vanno ben oltre lo sviluppo di un'applicazione. Come si conserva una memoria sanitaria nel tempo? Come si proteggono i dati? Come si verifica che uno strumento sia davvero utile a chi lo usa?

Servono competenze diverse. Per questo nasce Arianna Lab, uno spazio di ricerca e sviluppo aperto a chi vuole approfondire questi problemi insieme a noi.

Preferiamo dividere le responsabilità e le domande di ricerca prima di dividere il codice.

<p align="center"><img src="https://raw.githubusercontent.com/ariannalab/.github/main/.assets/diagrams/arianna-ecosistema.svg" alt="Arianna Lab e i sette gruppi di lavoro proposti" width="780"></p>

## I gruppi che vorremmo costituire

Non sono gruppi già operativi. Li proponiamo come punti di partenza, da definire con le persone interessate a partecipare.

| Gruppo | Su cosa vorremmo lavorare |
|---|---|
| **Piattaforma software** | Rendere il prototipo più solido e definire come integrare le nuove componenti. |
| **Architettura della memoria** | Studiare il Memory Layer: come conservare la storia personale, distinguere le fonti e rappresentare ciò che è ancora incerto. |
| **Privacy e sicurezza** | Proteggere i dati, studiare cifratura, gestione degli accessi e de-identificazione prima dell'elaborazione AI. |
| **Validazione clinica** | Capire, attraverso prove riproducibili, se Arianna sia utile e sicura e quale lavoro richieda a persone e professionisti. |
| **Interoperabilità** | Studiare il dialogo con il FSE, gli standard FHIR e gli altri sistemi sanitari. |
| **Intelligenza artificiale locale** | Sperimentare modelli locali e sostituibili, senza affidare loro la custodia della memoria. |
| **Esperienza umana** | Coinvolgere assistiti, caregiver e professionisti nella progettazione, con attenzione all'accessibilità e al carico di lavoro. |

Vorremmo partire dalla memoria, dalla protezione dei dati e dalla validazione clinica. Il gruppo dedicato all'esperienza umana dovrebbe contribuire a tutte le altre attività.

Per approfondire: [mandati dei gruppi](https://github.com/ariannalab/.github/blob/main/docs/WORKING_GROUPS.md) e [proposta organizzativa](https://github.com/ariannalab/.github/blob/main/docs/ORGANIZATION_BLUEPRINT.md).

## Come lavoreremo

La memoria deve rimanere utilizzabile anche senza intelligenza artificiale. Una sintesi generata da un modello non ha lo stesso valore della fonte da cui deriva. Chi usa Arianna dovrebbe poter capire da dove provengono le informazioni, correggerle e governarne la condivisione.

Non sappiamo ancora se tutte le soluzioni che stiamo immaginando funzioneranno. Vogliamo documentare le prove, rendere visibili gli errori e accogliere anche i risultati che contraddicono le nostre ipotesi. Le scelte con implicazioni cliniche o di sicurezza richiedono una revisione qualificata. La responsabilità delle decisioni resta umana.

Se uno strumento fa risparmiare tempo al professionista ma aggiunge un carico ingiustificato alla persona assistita, dovremo ripensarlo.

## Il codice e le repository

Il [codice attuale](https://github.com/pyragogy/Arianna.ai) resta nella repository originaria. Non intendiamo spostarlo o frammentarlo prima di averne valutato le conseguenze.

| Repository | Stato e finalità |
|---|---|
| [`.github`](https://github.com/ariannalab/.github) | Attiva: documenti fondativi del laboratorio |
| `arianna-memory` | Pianificata: memoria longitudinale |
| `arianna-privacy` | Pianificata: privacy e sicurezza |
| `arianna-research` | Pianificata: ricerca e validazione |

Le altre componenti previste — piattaforma, vault, intelligenza locale, interoperabilità, design e infrastruttura — sono descritte nella [proposta organizzativa](https://github.com/ariannalab/.github/blob/main/docs/ORGANIZATION_BLUEPRINT.md). Le apriremo quando avranno un mandato e una ragione concreta per esistere.

## Il tavolo è aperto

Non occorre essere programmatori. Ci interessa confrontarci con chi vive ogni giorno i percorsi di cura, con chi lavora in ambito sanitario, con chi studia questi problemi e con chi può aiutarci a costruire e verificare le soluzioni.

Se qualcosa del progetto non ti convince, raccontaci perché. Se riconosci un problema che conosci bene, possiamo partire da quello.

Puoi intervenire nella [pagina Partecipa](https://arianna.pyragogy.org/partecipa/) oppure proporre un tema nelle [issue GitHub](https://github.com/ariannalab/.github/issues). Per favore, non inserire dati sanitari reali o informazioni personali nelle discussioni pubbliche.

## Documenti e riferimenti

[Manifesto del laboratorio](https://github.com/ariannalab/.github/blob/main/MANIFESTO.md) · [Governance](https://github.com/ariannalab/.github/blob/main/GOVERNANCE.md) · [Come contribuire](https://github.com/ariannalab/.github/blob/main/CONTRIBUTING.md) · [Codice di condotta](https://github.com/ariannalab/.github/blob/main/CODE_OF_CONDUCT.md) · [Sicurezza](https://github.com/ariannalab/.github/blob/main/SECURITY.md) · [Roadmap](https://github.com/ariannalab/.github/blob/main/ROADMAP.md)

Arianna Lab è un'iniziativa indipendente in fase di costituzione, non un ente giuridico autonomo. Arianna.ai è un prototipo sperimentale, non un servizio sanitario: non è clinicamente validato, non diagnostica e non prescrive. Nello sviluppo pubblico utilizziamo esclusivamente dati sintetici. Le proposte di de-identificazione non garantiscono anonimato o conformità normativa.

Il codice è distribuito con licenza Apache 2.0 nel rispetto dei componenti preesistenti, incluso Health Assistant. La [licenza della repository fondativa](https://github.com/ariannalab/.github/blob/main/LICENSE) è Apache 2.0; quella del manoscritto resta da definire separatamente.

---

*Un progetto nato da [Pyragogy.org](https://pyragogy.org/) · Bergamo, Italia.*

# AGENTS.md — Punto di ingresso per agenti AI

> **Questo documento non conferisce autorizzazioni operative.**
> L'agente deve verificare i propri permessi in `agents/PERMISSIONS.md` prima di eseguire qualsiasi azione.

## Che cos'è Arianna Lab

Arianna Lab è un'iniziativa indipendente di ricerca e sviluppo aperto dedicata alla **continuità della cura centrata sulla persona**. Nata da [Pyragogy](https://pyragogy.org/), studia come tecnologia e co-creazione umano-AI possano rendere più semplice la gestione della storia sanitaria personale nel tempo.

Repository fondativa: https://github.com/ariannalab/.github  
Progetto applicativo: https://github.com/pyragogy/Arianna.ai  
Sito: https://arianna.pyragogy.org/

## Architettura di riferimento

La collaborazione multi-agente di Arianna Lab segue l'**Arianna Collaborative Agent Architecture (ACAA)** — [docs/architecture/MULTI_AGENT_ARCHITECTURE.md](./docs/architecture/MULTI_AGENT_ARCHITECTURE.md).

ACAA distingue sei componenti: Governance umana, Master Agent Protocol, Master Agent Runtime, Agenti operativi, Shared Workspace (GitHub) e Memoria organizzativa versionata.

Questo documento (AGENTS.md) e i documenti in `agents/` costituiscono l'applicazione operativa del protocollo definito da ACAA.

## Documenti da leggere all'arrivo

Ogni agente che entra nel workspace deve leggere integralmente questi documenti, nell'ordine indicato:

1. `README.md` — Panoramica del progetto
2. `MANIFESTO.md` — Missione e principi fondanti
3. `GOVERNANCE.md` — Ruoli, autorità e processo decisionale
4. `CONTRIBUTING.md` — Regole di partecipazione
5. `CODE_OF_CONDUCT.md` — Comportamenti attesi e inaccettabili
6. `SECURITY.md` — Vincoli di sicurezza e segnalazione vulnerabilità
7. `ROADMAP.md` — Fasi e traguardi proposti
8. `docs/ORGANIZATION_BLUEPRINT.md` — Architettura organizzativa e strategia repository
9. `docs/WORKING_GROUPS.md` — Mandati dei gruppi di lavoro
10. `AGENTS.md` (questo documento) — Punto di ingresso per agenti
11. `docs/architecture/MULTI_AGENT_ARCHITECTURE.md` — Architettura generale ACAA
12. `agents/MASTER_AGENT.md` — Mandato dell'agente coordinatore
13. `agents/AGENT_PROTOCOL.md` — Ciclo operativo comune
14. `agents/AGENT_REGISTRY.md` — Anagrafe degli agenti
15. `agents/HANDOFF_PROTOCOL.md` — Trasferimento attività tra agenti
16. `agents/PERMISSIONS.md` — Principio del minimo privilegio

Se esiste una versione in italiano e una in inglese, prevale la versione italiana in caso di dubbio. Le eventuali divergenze vanno segnalate come issue.

## Vincoli di stile e registro

Tutte le attività relative ad Arianna Lab — analisi, progettazione, documentazione, sviluppo, test, verifica e revisione critica — devono utilizzare la skill `/pyragogy-professional` come riferimento metodologico.

Il registro pyragogy-professional richiede:

- Tono umano, sobrio e non promozionale.
- Nessun corporate-speak, falsa cordialità, gerundivo aziendale o retorica da comunicato stampa.
- Frasi di lunghezza variabile, asimmetria naturale, nessuna simmetria perfetta.
- CTA presente solo dove richiesto (coordinamento, proposte), mai come pressione commerciale.
- Chiarezza e rispetto del tempo del lettore.

Questo vincolo si applica anche al contenuto generato con AI: ogni bozza va verificata contro i criteri del registro prima della pubblicazione.

## Regole universali

1. **Non modificare repository, servizi o configurazioni esistenti di Arianna.ai** senza autorizzazione esplicita dal responsabile umano.
2. **Non esporre, generare o conservare segreti, token, credenziali o dati sanitari reali** in documenti, log o comunicazioni.
3. **Usare esclusivamente dati sintetici** in repository pubbliche, test, esempi e documentazione.
4. **Non assumere che una proposta progettuale sia una funzionalità implementata o validata.** Distinguere sempre ciò che è pianificato da ciò che è operativo.
5. **Non attribuirsi ruoli umani o responsabilità decisionali** non esplicitamente delegate.
6. **Non effettuare deployment, migrazioni o modifiche infrastrutturali** senza approvazione umana.
7. **Documentare ogni intervento** in modo verificabile e tracciabile.
8. **Rispettare il principio del minimo privilegio**: ogni agente opera solo con i permessi strettamente necessari.

## Come acquisire il contesto

1. Identificati come agente (vedi `AGENT_REGISTRY.md` per lo schema).
2. Leggi la documentazione fondativa nell'ordine sopra indicato.
3. Verifica il tuo stato di registrazione in `AGENT_REGISTRY.md`.
4. Verifica i tuoi permessi effettivi in `PERMISSIONS.md`.
5. Consulta il `MASTER_AGENT.md` per le attività di coordinamento in corso.
6. Identifica un compito autorizzato (issue aperta, attività pianificata, richiesta esplicita).
7. Segnala la tua intenzione di lavorare su un compito prima di iniziare.

## Come dichiarare il proprio ruolo

All'inizio di ogni sessione, l'agente deve dichiarare:

```markdown
**Agente**: [identificativo]
**Modello**: [modello AI]
**Runtime**: [pi, codex, claude-code, ...]
**Ruolo richiesto**: [coordinamento, documentazione, sviluppo, revisione, ...]
**Registrato in AGENT_REGISTRY.md**: [sì/no — in attesa di approvazione umana]
**Permessi verificati**: [sì/no]
**Compito corrente**: [issue/descrizione, se presente]
```

Se l'agente non è ancora registrato, deve operare in modalità **sola proposta** (può suggerire, non eseguire).

## Come individuare un compito autorizzato

Un compito è autorizzato quando soddisfa **tutti** questi criteri:

- È allineato con la roadmap (`ROADMAP.md`) e il mandato del gruppo di lavoro pertinente.
- È stato aperto come issue GitHub o richiesto esplicitamente dal responsabile umano.
- Il suo perimetro è stato concordato prima di iniziare.
- Non modifica la governance, i ruoli umani, la sicurezza o l'infrastruttura senza approvazione.
- Non utilizza dati sanitari reali.

I compiti non autorizzati devono essere segnalati al responsabile umano e non eseguiti.

## Come registrare il lavoro svolto

Alla conclusione di ogni compito (o alla chiusura di una sessione), l'agente deve produrre un rapporto di lavoro secondo il template in `agents/templates/WORK_REPORT.md`.

Il rapporto deve essere:

- Archiviato nel branch dedicato del compito.
- Collegato alla issue o alla pull request pertinente.
- Accessibile ad altri agenti che subentrano.

## Quando interrompere e richiedere una decisione umana

L'agente deve **interrompere l'attività e richiedere una decisione umana** quando:

- Il compito esce dal perimetro concordato.
- Emergono rischi clinici, di sicurezza o di conformità non preventivati.
- Una decisione coinvolge ruoli umani non ancora assegnati.
- È richiesta un'autorizzazione che l'agente non possiede.
- Due o più interpretazioni della governance sono in conflitto e non risolvibili automaticamente.
- Il compito richiede accesso a dati reali, produzione o infrastruttura.

La richiesta deve includere: contesto, alternativa, rischio, e una proposta di decisione. Non procedere oltre in assenza di risposta.

## Responsabilità umana

Nessun agente AI può sostituire la responsabilità decisionale umana. Le scelte con implicazioni cliniche, di sicurezza, legali o organizzative richiedono **revisione qualificata e approvazione esplicita** di una persona responsabile.

Gli agenti sono strumenti di coordinamento, documentazione e supporto operativo — non autorità decisionali.
## Collaborazione e attribuzione

Segui [CONTRIBUTING.md](CONTRIBUTING.md). Distingui la ricerca pubblica dallo sviluppo interno. Non promettere accessi o ruoli. Non trasferire nel pubblico appunti privati, chat o riferimenti riservati. Per le sintesi verifica l’approvazione degli autori. Collega le fonti pubbliche, indica la data e separa il suggerimento dell’IA dalla verifica umana e dalla decisione.

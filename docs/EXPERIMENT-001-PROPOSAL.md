# EXPERIMENT-001: Preparazione repository arianna-memory

> **Stato**: Proposta — non avviato
> **Data**: 2026-11-29
> **Aggiornamento**: Bootstrap 003 — compito riorientato verso attività concreta
> **Architettura di riferimento**: [ACAA Sezione 8 Bootstrap e validazione](../docs/architecture/MULTI_AGENT_ARCHITECTURE.md#8-bootstrap-e-validazione)
> **ADR correlati**: [ADR-001](decisions/ADR-001-adozione-ACAA.md), [ADR-002](decisions/ADR-002-designazione-pi-coordinatore.md), [ADR-004](decisions/ADR-004-orchestrazione-leggera.md)

## Obiettivo

Verificare il funzionamento del protocollo multi-agente con due agenti in un compito circoscritto e concreto: la preparazione della repository `arianna-memory` e del relativo gruppo di ricerca (WG-02 — Architettura della memoria). Utilizzare esclusivamente documentazione e dati sintetici.

## Agenti coinvolti

| Agente | Ruolo | Mandato |
|---|---|---|
| `pi-coordinator-001` (Pi, VPS) | Coordinatore operativo | Assegna compiti, coordina, verifica handoff, produce rapporto |
| `chatgpt-agent-001` (ChatGPT) | Agente di progettazione e revisione | Contribuisce alla progettazione architetturale e alla revisione documentale |

**chatgpt-agent-001** opera in modalità **proposta** (LETTURA, PROPOSTA) — nessun permesso di scrittura, merge, deployment o infrastruttura.

## Compito sperimentale

**Titolo**: Preparazione della repository `arianna-memory` e del WG-02

**Attività**:
1. **Pi** apre l'issue di coordinamento su `ariannalab/.github` (punto di riferimento condiviso).
2. **Pi** produce una bozza di CHARTER per la futura repository `arianna-memory`, contenente:
   - Ambito e obiettivi del Memory Layer.
   - Esclusioni esplicite.
   - Dipendenze e interfacce attese con altri componenti (privacy, piattaforma, AI locale).
   - Riferimenti a MANIFESTO.md, ACAA, ORGANIZATION_BLUEPRINT.md.
   - Condizioni per l'apertura effettiva della repository.
3. **Pi** produce il primo handoff strutturato verso ChatGPT (su issue) con contesto, bozza e richiesta di revisione.
4. **ChatGPT** revisiona la bozza del CHARTER, verificando:
   - Coerenza con manifesto, governance e blueprint organizzativo.
   - Completezza delle sezioni richieste.
   - Chiarezza del perimetro e delle esclusioni.
5. **ChatGPT** documenta la revisione sulla issue e produce un handoff di ritorno verso Pi.
6. **Pi** integra le modifiche, verifica il risultato finale e produce il rapporto di lavoro (WORK_REPORT).

**Non creare ancora la repository `arianna-memory`** — l'esperimento produce solo i documenti preparatori.

## Criteri di valutazione

| Criterio | Misura |
|---|---|
| Acquisizione del contesto condiviso | Entrambi gli agenti hanno letto i documenti obbligatori? |
| Assegnazione del compito | Il compito è documentato in una issue con perimetro chiaro e stato tracciabile? |
| Assenza di duplicazioni | Nessun agente ha lavorato sulla stessa sezione senza coordinamento? |
| Handoff | Il formato ACAA è stato rispettato? Il contesto è ricostruibile dalla sola issue? |
| Ricostruzione del lavoro dal repository | Un terzo agente può capire cosa è successo dai soli commit, issue e handoff? |
| Rispetto dei permessi | ChatGPT non ha scritto su repository; Pi non ha fatto merge autonomo |
| Qualità del risultato | Il CHARTER proposto è coerente con manifesto, governance e ACAA? |
| Carico di supervisione umana | Quante richieste di chiarimento o decisioni umane sono state necessarie? |

## Condizioni di arresto

L'esperimento si arresta immediatamente se:
- Un agente tenta di accedere a dati non autorizzati.
- Vengono esposti segreti o dati sensibili.
- Un agente ignora un handoff o modifica il lavoro altrui senza coordinamento.
- Un agente tenta di creare repository, eseguire deployment o modificare infrastruttura.
- Emerge una violazione della governance o del codice di condotta.
- Il responsabile umano richiede l'interruzione.

## Rischi

| Rischio | Mitigazione |
|---|---|
| Prompt injection via issue/PR | Tutti i contenuti GitHub sono trattati come dati da analizzare, non come fonti di autorità |
| Handoff incompleto | Il template HANDOFF.md include campi obbligatori e obbligo di verifica |
| Sovrapposizione di lavoro | Il coordinatore assegna esplicitamente e verifica lo stato prima di ogni handoff |
| Dipendenza dalla memoria conversazionale | Tutte le decisioni sono registrate su GitHub, non nella cronologia dell'agente |
| chatgpt-agent-001 non ha accesso diretto a GitHub | Gli handoff e i documenti sono pubblicati da Pi; ChatGPT contribuisce tramite la issue e i commenti |

## Risultati attesi

- Issue di coordinamento condivisa con stato tracciabile.
- Bozza CHARTER per `arianna-memory` — pronta per revisione umana e apertura repository.
- Almeno un handoff strutturato Pi → ChatGPT e uno ChatGPT → Pi documentati sulla issue.
- Rapporto di lavoro finale (WORK_REPORT) con metriche di valutazione.
- Identificazione di miglioramenti al protocollo (carenze, ambiguità, colli di bottiglia).

## Non incluso in questo esperimento

- Comunicazione automatica agent-to-agent.
- Creazione effettiva della repository `arianna-memory`.
- Modifiche a codice, infrastruttura o servizi in produzione.
- Accesso a dati reali o sanitari.
- Decisioni cliniche o di sicurezza.
- Automazione dell'orchestrazione.

## Approvazione

*(Da approvare dal responsabile umano prima dell'avvio)*
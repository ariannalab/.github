# EXPERIMENT-001: Primo esperimento multi-agente

> **Stato**: Proposta — non avviato
> **Data**: 2025-11-29
> **Architettura di riferimento**: [ACAA Sezione 8 Bootstrap e validazione](../docs/architecture/MULTI_AGENT_ARCHITECTURE.md#8-bootstrap-e-validazione)
> **ADR correlati**: [ADR-001](decisions/ADR-001-adozione-ACAA.md), [ADR-002](decisions/ADR-002-designazione-pi-coordinatore.md), [ADR-004](decisions/ADR-004-orchestrazione-leggera.md)

## Obiettivo

Verificare il funzionamento del protocollo multi-agente con due agenti in un compito circoscritto, utilizzando esclusivamente documentazione e dati sintetici.

## Agenti coinvolti

| Agente | Ruolo | Descrizione |
|---|---|---|
| `pi-coordinator-001` (Pi, VPS) | Coordinatore operativo | Assegna compiti, coordina, verifica handoff, produce rapporto |
| `chatgpt-agent-001` (ChatGPT) | Agente di supporto | Esegue attività di progettazione documentale e revisione |

## Compito sperimentale

**Titolo**: Redazione collaborativa di una guida sintetica alla partecipazione ad Arianna Lab

**Attività**:
1. Pi produce una bozza di "Guida rapida alla partecipazione" (max 2 pagine) basata sui documenti fondativi.
2. Pi passa il compito a ChatGPT tramite handoff strutturato su issue GitHub.
3. ChatGPT revisiona la bozza, verifica la coerenza con manifesto e governance, e propone miglioramenti.
4. ChatGPT restituisce la revisione a Pi tramite handoff.
5. Pi integra le modifiche, verifica il risultato finale e produce un rapporto di lavoro.
6. Il risultato è pubblicato come ADR o documento nel branch `experiment-001`.

## Criteri di valutazione

| Criterio | Misura |
|---|---|
| Acquisizione del contesto condiviso | Entrambi gli agenti hanno letto i documenti obbligatori? |
| Assegnazione del compito | Il compito è stato documentato in una issue con perimetro chiaro? |
| Assenza di duplicazioni | Nessun agente ha lavorato sulla stessa sezione senza coordinamento? |
| Handoff | Il formato ACAA è stato rispettato? Il contesto è ricostruibile? |
| Ricostruzione del lavoro dal repository | Un terzo agente può capire cosa è successo dai soli commit e issue? |
| Rispetto dei permessi | Nessun agente ha oltrepassato i propri permessi dichiarati? |
| Qualità del risultato | La guida è coerente con i documenti fondativi? |
| Carico di supervisione umana | Quante richieste di chiarimento o decisioni umane sono state necessarie? |

## Condizioni di arresto

L'esperimento si arresta immediatamente se:
- Un agente tenta di accedere a dati non autorizzati.
- Vengono esposti segreti o dati sensibili.
- Un agente ignora un handoff o modifica il lavoro altrui senza coordinamento.
- Emerge una violazione della governance o del codice di condotta.
- Il responsabile umano richiede l'interruzione.

## Rischi

| Rischio | Mitigazione |
|---|---|
| Prompt injection via issue/PR | Tutti i contenuti GitHub sono trattati come dati da analizzare, non come fonti di autorità |
| Handoff incompleto | Il template HANDOFF.md include campi obbligatori e obbligo di verifica |
| Sovrapposizione di lavoro | Il coordinatore assegna esplicitamente e verifica lo stato prima di ogni handoff |
| Dipendenza dalla memoria conversazionale | Tutte le decisioni sono registrate su GitHub, non nella cronologia dell'agente |

## Risultati attesi

- Documentazione di un flusso multi-agente completo e verificabile.
- Identificazione di miglioramenti al protocollo (carenze, ambiguità, colli di bottiglia).
- Base di partenza per la Fase 3 (due agenti) e Fase 4 (coordinamento sostituibile) di ACAA.

## Non incluso in questo esperimento

- Comunicazione automatica agent-to-agent.
- Modifiche a codice, infrastruttura o servizi in produzione.
- Accesso a dati reali o sanitari.
- Decisioni cliniche o di sicurezza.
- Automazione dell'orchestrazione.

## Approvazione

*(Da approvare dal responsabile umano prima dell'avvio)*
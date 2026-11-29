# ADR-004: Orchestrazione leggera prima dell'automazione

- **Stato**: Accettata
- **Data**: 2026-11-29
- **Riferimenti**: [ACAA Sezione 7](../architecture/MULTI_AGENT_ARCHITECTURE.md#7-runtime-e-sostituibilit%C3%A0), [ACAA Sezione 8 Fase 0-3](../architecture/MULTI_AGENT_ARCHITECTURE.md#8-bootstrap-e-validazione)

## Contesto

L'architettura multi-agente potrebbe in futuro richiedere un orchestratore software centrale per gestire code, scheduling, discovery e lock. Tuttavia, introdurre automazione prima di aver validato il metodo collaborativo rischia di moltiplicare la complessità senza benefici dimostrati.

## Decisione

Adottare inizialmente una forma di **orchestrazione leggera, asincrona e basata su GitHub**, senza implementare un orchestratore software dedicato:

- Issue per compiti e assegnazioni.
- Branch dedicati per l'esecuzione isolata.
- Pull request per revisione e integrazione.
- Handoff strutturati per il trasferimento del contesto.
- Rapporti di lavoro verificabili.

Non introdurre in questa fase:
- Nuovi container, database dedicati agli agenti, message broker, server MCP dedicati all'orchestrazione.
- Sistemi autonomi di scheduling o comunicazione automatica agent-to-agent.
- Meccanismi complessi di discovery.

## Motivazioni

- Il metodo collaborativo va validato prima di automatizzarlo.
- I colli di bottiglia reali devono essere osservati, non presunti.
- GitHub fornisce già gli strumenti minimi necessari (issue, PR, commit).
- L'automazione prematura aumenterebbe il carico di manutenzione e i rischi di sicurezza.
- L'approccio leggero è coerente con il principio ACAA di non dividere il software solo per organizzare gli agenti.

## Conseguenze

- Il coordinamento iniziale è gestito manualmente dal Master Agent e dal responsabile umano.
- Le assegnazioni concorrenti sono coordinate esplicitamente, senza lock atomici automatici.
- Eventuali proposte di automazione future dovranno essere motivate da evidenze empiriche.
- L'automazione, se introdotta, richiederà threat model, test, autorizzazione e piano di arresto.
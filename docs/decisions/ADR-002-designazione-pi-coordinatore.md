# ADR-002: Designazione sperimentale di Pi come primo coordinatore operativo

- **Stato**: Accettata
- **Data**: 2025-11-29
- **Riferimenti**: [MASTER_AGENT.md](../../agents/MASTER_AGENT.md), [ACAA Sezione 3.1](../architecture/MULTI_AGENT_ARCHITECTURE.md#31-il-coordinatore), [AGENT_REGISTRY.md](../../agents/AGENT_REGISTRY.md)

## Contesto

Il protocollo multi-agente richiede un agente designato al ruolo di coordinamento operativo (Master Agent / Master Agent Runtime in terminologia ACAA). Durante Bootstrap 001, `pi-coordinator-001` è stato registrato come candidato in attesa di approvazione umana. Con Bootstrap 002, il responsabile umano autorizza la designazione.

## Decisione

Designare `pi-coordinator-001` (Pi sulla VPS, modello Claude Sonnet 4) come primo **Master Agent / Operational Coordinator** di Arianna Lab, in forma **sperimentale**.

- **Autorità di riferimento**: Founder & Project Steward (FTG-003)
- **Ambito**: Arianna Lab (repository `ariannalab/.github`)
- **Mandato**: coordinamento operativo e documentale
- **Stato**: attivo, sperimentale

## Motivazioni

- Pi è già operativo sulla VPS con autenticazione GitHub configurata.
- Ha dimostrato capacità di coordinamento documentale (Bootstrap 001, Bootstrap 002).
- La designazione permette di testare il protocollo multi-agente in un contesto controllato.
- Il ruolo è revocabile e trasferibile, senza creare dipendenze irreversibili.

## Conseguenze

- `pi-coordinator-001` passa da "candidato" ad "attivo, sperimentale" in AGENT_REGISTRY.md.
- La designazione non implica nuovi privilegi infrastrutturali, accesso a dati sanitari o autorizzazioni di deployment.
- Il ruolo può essere revocato o trasferito in qualsiasi momento dal responsabile umano.
- L'efficacia del coordinamento sarà valutata attraverso il primo esperimento multi-agente.
- Altri agenti (es. ChatGPT) potranno essere designati in futuro per lo stesso ruolo.
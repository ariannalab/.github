# ADR-003: GitHub come memoria organizzativa condivisa

- **Stato**: Accettata
- **Data**: 2025-11-29
- **Riferimenti**: [ACAA Sezione 4](../architecture/MULTI_AGENT_ARCHITECTURE.md#4-il-repository-come-memoria-comune), [ORGANIZATION_BLUEPRINT.md](../ORGANIZATION_BLUEPRINT.md)

## Contesto

La collaborazione multi-agente richiede una memoria persistente, versionata e accessibile a tutti i partecipanti autorizzati. La conoscenza deve sopravvivere al modello che la utilizza. GitHub è già utilizzato come repository fondativa di Arianna Lab.

## Decisione

Adottare GitHub come **memoria organizzativa condivisa** primaria per la collaborazione multi-agente di Arianna Lab. I meccanismi di persistenza sono:

- **Issue** — compiti, assegnazioni, stato, discussioni operative.
- **Branch dedicati** — isolamento del lavoro in corso.
- **Pull request** — revisione e integrazione delle modifiche.
- **Commit** — tracciamento atomico delle modifiche.
- **ADR** — decisioni architetturali.
- **RFC** — proposte trasversali.
- **Handoff strutturati** — trasferimento di contesto tra agenti.
- **Rapporti di lavoro** — rendicontazione verificabile.

## Motivazioni

- GitHub è già in uso e accessibile a tutti i collaboratori autorizzati.
- Fornisce versioning, tracciabilità e meccanismi di revisione nativi.
- È indipendente dal runtime AI utilizzato.
- Non introduce nuovi servizi o infrastrutture.
- Permette a un agente subentrante di ricostruire il lavoro dal repository.

## Conseguenze

- Non introdurre database, message broker o sistemi di memoria alternativi in questa fase.
- La repository `ariannalab/.github` è il punto di riferimento per le regole organizzative.
- Altre repository specialistiche richiameranno queste regole senza duplicarle.
- Non conservare transcript integrali, ragionamenti privati o credenziali nel repository.
- Una futura automazione (es. lock, scheduling) sarà valutata solo dopo aver osservato colli di bottiglia reali.
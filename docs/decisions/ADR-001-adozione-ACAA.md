# ADR-001: Adozione iniziale dell'architettura ACAA

- **Stato**: Accettata
- **Data**: 2026-11-29
- **Riferimenti**: [ACAA v0.1](../architecture/MULTI_AGENT_ARCHITECTURE.md), [Bootstrap 001 PR #2](https://github.com/ariannalab/.github/pull/2)

## Contesto

Con Bootstrap 001 è stato proposto un protocollo operativo multi-agente. Successivamente, attraverso un altro agente (ChatGPT), è stata sviluppata e pubblicata l'architettura generale **Arianna Collaborative Agent Architecture (ACAA)** — un documento architetturale che definisce la struttura complessiva della collaborazione multi-agente di Arianna Lab (commit `02220299d93591d8c3cf1a2ef9a19c74493f4955`).

I due contributi sono complementari: ACAA fornisce la visione architetturale e i principi generali; Bootstrap 001 fornisce l'applicazione operativa (AGENTS.md, agent protocol, permessi, template).

## Decisione

Adottare ACAA v0.1 come **riferimento progettuale iniziale** per l'architettura multi-agente di Arianna Lab. ACAA descrive la struttura complessiva (sei componenti: Governance umana, Master Agent Protocol, Master Agent Runtime, Agenti operativi, Shared Workspace, Memoria organizzativa). I documenti operativi in `agents/` e `AGENTS.md` ne costituiscono l'implementazione del protocollo.

## Motivazioni

- ACAA fornisce una visione architetturale che mancava in Bootstrap 001 (schema logico, componenti, relazioni).
- Bootstrap 001 fornisce dettaglio operativo che manca in ACAA (ciclo in 9 fasi, template, matrice permessi).
- I due documenti sono coerenti nei principi e non presentano contraddizioni.
- L'integrazione evita duplicazioni e stabilisce una fonte canonica per ogni informazione.

## Conseguenze

- I documenti operativi in `agents/` riferiscono ACAA come architettura di riferimento.
- ACAA rimane il documento guida per la visione d'insieme; i documenti operativi ne dettagliano l'applicazione.
- Eventuali revisioni future di ACAA devono essere coordinate con i documenti operativi e viceversa.
- Questa adozione è **iniziale e sperimentale**: potrà essere rivista sulla base dell'esperienza pratica.
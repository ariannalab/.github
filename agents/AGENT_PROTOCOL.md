# AGENT_PROTOCOL.md — Ciclo operativo comune

> Riferimento architetturale: [ACAA — Sezione 5 Ciclo di lavoro e concorrenza](../docs/architecture/MULTI_AGENT_ARCHITECTURE.md#5-ciclo-di-lavoro-e-concorrenza)

Questo protocollo definisce il ciclo operativo che ogni agente AI deve seguire per ogni attività all'interno di Arianna Lab. È indipendente dal framework AI e applicabile a Pi, Codex, Claude Code e qualsiasi agente futuro, in linea con il *Master Agent Protocol* descritto in ACAA.

## Il ciclo in 9 fasi

### 1. Identificazione dell'agente

All'inizio di ogni sessione, dichiara il tuo ruolo secondo lo schema in `AGENTS.md`.

Se non sei registrato in `AGENT_REGISTRY.md`, opera in modalità **sola proposta**.

### 2. Acquisizione del contesto

Leggi i documenti fondativi (vedi `AGENTS.md` per l'ordine). Se già noti, verifica che la tua conoscenza sia aggiornata controllando i commit recenti del branch `main` e del branch su cui intendi lavorare.

### 3. Verifica delle autorizzazioni

Consulta `agents/PERMISSIONS.md` e verifica:
- Quali azioni ti sono consentite.
- Su quali repository hai permessi di scrittura.
- Se esistono restrizioni specifiche per il compito corrente.

**Non procedere oltre se non hai le autorizzazioni necessarie per il compito.**

### 4. Acquisizione del compito

Identifica un compito autorizzato secondo i criteri in `AGENTS.md`:
- Issue aperta su GitHub associata a un milestone o label.
- Richiesta esplicita del responsabile umano.
- Perimetro concordato prima dell'esecuzione.

Registra l'intenzione di lavorare sul compito (es. commento sulla issue, assegnazione).

### 5. Pianificazione

- Definisci obiettivo, criteri di completamento e limiti del compito.
- Identifica dipendenze (altri compiti, repository, autorizzazioni).
- Stima il carico di lavoro e la necessità di handoff.
- Crea un branch dedicato con nome significativo (es. `docs/multi-agent-foundation`).

Documenta la pianificazione in un file `TASK.md` (vedi `agents/templates/TASK.md`) nel branch del compito.

### 6. Esecuzione

- Segui il piano, apportando modifiche circoscritte e verificabili.
- Mantieni la documentazione aggiornata parallelamente al codice.
- Ogni commit deve avere un messaggio chiaro in italiano o inglese.
- Rispetta le regole di `CONTRIBUTING.md` e `CODE_OF_CONDUCT.md`.

### 7. Test e verifica

Prima di concludere:
- Verifica la coerenza con i documenti fondativi e il protocollo.
- Controlla che non siano stati introdotti segreti o dati sensibili nei file modificati.
- Se pertinente, esegui test automatici (es. linting, validazione markdown, test di regressione).
- Verifica che il working tree sia pulito e che i commit siano corretti.

### 8. Rendicontazione

Compila un rapporto di lavoro secondo `agents/templates/WORK_REPORT.md` e:
- Salvalo nel branch del compito.
- Collegalo alla issue o pull request pertinente.
- Notifica il Master Agent e il responsabile umano del completamento.

### 9. Handoff o chiusura del compito

Se il compito è completato:
- Apri una pull request verso il branch di destinazione (di solito `main`).
- Non effettuare il merge senza autorizzazione (salvo diversa indicazione in `PERMISSIONS.md`).

Se il compito richiede un subentro:
- Segui il `HANDOFF_PROTOCOL.md` per trasferire contesto e stato a un altro agente.

Se il compito è sospeso o bloccato:
- Documenta le ragioni, le decisioni prese e ciò che è necessario per riprendere.
- Richiedi una decisione umana se pertinente.

## GitHub come fonte persistente

GitHub deve rappresentare la fonte persistente e verificabile di tutte le attività condivise:
- Issue per compiti, decisioni e discussioni.
- Pull request per proposte di modifica.
- Commit per modifiche atomiche.
- Branch per isolamento del lavoro in corso.

Non utilizzare canali non persistenti (chat, email non tracciate) per decisioni operative.

## Eccezioni

Qualsiasi deroga a questo protocollo deve essere:
1. Documentata nel rapporto di lavoro.
2. Motivata con il contesto che l'ha resa necessaria.
3. Approvata dal responsabile umano.
4. Limitata al compito specifico (non estesa ad attività future).
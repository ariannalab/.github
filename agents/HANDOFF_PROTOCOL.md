# HANDOFF_PROTOCOL.md — Trasferimento attività tra agenti

> Riferimento architetturale: [ACAA — Sezione 5 Handoff](../docs/architecture/MULTI_AGENT_ARCHITECTURE.md#handoff)

Questo protocollo definisce il formato standard per trasferire un'attività da un agente a un altro senza perdita di contesto, in linea con i criteri ACAA. **Nessun handoff trasferisce automaticamente credenziali, privilegi o nuove autorizzazioni.**

## Quando usare l'handoff

- L'agente corrente non può completare il compito (es. limiti di contesto, runtime, competenze).
- Il compito richiede autorizzazioni che l'agente non possiede.
- È necessario un cambio di turno tra sessioni.
- Il compito ha dipendenze che richiedono l'intervento di un altro agente.
- Il responsabile umano richiede un cambio di agente.

## Struttura del documento di handoff

L'handoff è documentato in un file `HANDOFF.md` (usando il template in `agents/templates/HANDOFF.md`) salvato nel branch del compito. Può essere un commento su issue o PR se il contesto è semplice.

### Campi obbligatori

| Campo | Descrizione |
|---|---|
| `task_id` | Identificativo del compito (issue # o descrizione univoca) |
| `objective` | Obiettivo del compito (una frase) |
| `current_state` | Stato corrente: non iniziato, in corso, completato-parzialmente, bloccato, completato |
| `repository` | Repository in cui si lavora |
| `branch` | Branch di lavoro |
| `reference_commit` | Ultimo commit SHA (o "nessuno" se non ci sono commit) |
| `modified_files` | Elenco dei file modificati nel branch rispetto a main |
| `decisions` | Decisioni prese e relative motivazioni |
| `tests_results` | Test eseguiti e risultati (o "nessun test eseguito") |
| `open_issues` | Problemi aperti, dipendenze non risolte, domande in sospeso |
| `risks` | Rischi identificati (clinici, sicurezza, operativi) |
| `next_authorized_action` | Prossima azione che l'agente subentrante è autorizzato a compiere |

### Campi opzionali ma raccomandati

| Campo | Descrizione |
|---|---|
| `context_summary` | Riassunto del contesto rilevante per l'agente subentrante |
| `relevant_docs` | Riferimenti a documenti consultati (con percorso e righe) |
| `human_decisions_needed` | Decisioni umane ancora necessarie per procedere |
| `artifacts` | Collegamenti a file generati, log, output di test |
| `notes_for_successor` | Consigli operativi per chi subentra |

## Regole di handoff

1. **L'agente uscente produce il documento di handoff prima di terminare la sessione.**
2. **L'agente subentrante legge il documento di handoff prima di iniziare a lavorare.**
3. **L'agente subentrante verifica** che i permessi siano sufficienti per la prossima azione autorizzata.
4. **L'agente subentrante aggiorna** `AGENT_REGISTRY.md` se necessario (es. cambio di stato).
5. **Se il compito è bloccato da una decisione umana**, l'agente subentrante non forza il blocco.
6. **Se il contesto è insufficiente**, l'agente subentrante richiede chiarimenti prima di procedere.

## Handoff d'emergenza

In caso di interruzione improvvisa (es. timeout, crash), il Master Agent può:
1. Identificare l'ultimo commit o salvataggio disponibile.
2. Produrre un handoff minimo sulla base dello stato noto.
3. Assegnare un nuovo agente al compito.

## Catena di handoff

Se un compito passa attraverso più agenti, ogni handoff deve riferirsi al precedente e mantenere la cronologia delle decisioni. Non ricominciare da zero a ogni passaggio.
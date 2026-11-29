# AGENT_REGISTRY.md — Anagrafe degli agenti AI

> Riferimento architetturale: [ACAA — Sezione 6 Identità, autorizzazioni e sicurezza](../docs/architecture/MULTI_AGENT_ARCHITECTURE.md#6-identit%C3%A0-autorizzazioni-e-sicurezza)

Questo registro tiene traccia degli agenti che operano all'interno di Arianna Lab. Ogni agente deve essere registrato prima di eseguire attività operative (non in modalità sola proposta).

**Il registro descrive ruoli e permessi, ma non costituisce un meccanismo tecnico di autenticazione.** Le autorizzazioni tecniche devono essere realizzate attraverso identità, token a scope minimo e protezioni dei branch secondo le funzionalità effettivamente disponibili su GitHub.

## Schema di registrazione

Ogni agente registrato ha una voce con i seguenti campi:

| Campo | Descrizione | Obbligatorio |
|---|---|---|
| `agent_id` | Identificativo univoco dell'agente | sì |
| `model` | Modello AI utilizzato (es. GPT-4o, Claude 3.5 Sonnet) | sì |
| `runtime` | Ambiente di esecuzione (es. Pi, Codex, Claude Code) | sì |
| `human_lead` | Responsabile umano di riferimento | sì |
| `declared_competences` | Competenze dichiarate (es. documentazione, Python, sicurezza) | sì |
| `authorized_repositories` | Repository su cui l'agente ha permessi di scrittura | sì |
| `effective_permissions` | Permessi effettivi (vedi PERMISSIONS.md per la tassonomia) | sì |
| `reference_wg` | Gruppo di lavoro di riferimento (es. WG-01, WG-02) | sì |
| `operational_status` | Stato operativo (attivo, inattivo, sospeso, candidato) | sì |
| `registration_date` | Data di registrazione (ISO 8601) | sì |

## Registro agenti

| agent_id | model | runtime | human_lead | declared_competences | authorized_repositories | effective_permissions | reference_wg | operational_status | registration_date |
|---|---|---|---|---|---|---|---|---|---|
| `pi-coordinator-001` | Claude Sonnet 4 | Pi | FTG-003 (Founder & Project Steward) | documentazione, coordinamento, Python, TypeScript, Markdown, protocolli multi-agente | `ariannalab/.github` | LETTURA, PROPOSTA, SCRITTURA_BRANCH, APERTURA_PR | WG-02 (Architettura della memoria), WG-06 (Intelligenza locale) | **attivo, sperimentale** | 2026-11-29 |
| `chatgpt-agent-001` | GPT-6.2 (dichiarato — il modello può cambiare) | ChatGPT | FTG-003 (Founder & Project Steward) | progettazione architetturale, revisione documentale, stesura specifiche, analisi requisiti | `ariannalab/.github` | LETTURA, PROPOSTA | WG-02 (Architettura della memoria) | **candidato** | 2026-11-29 |

## Note

- La colonna `operational_status` indica "candidato" per gli agenti in attesa di approvazione, "attivo" per quelli autorizzati (con eventuale qualifica come "sperimentale"), "sospeso" per quelli temporaneamente non operativi.
- Attualmente `pi-coordinator-001` è l'unico agente registrato con stato **attivo, sperimentale**.
- I permessi elencati devono essere verificati tecnicamente su GitHub (protezione branch, collaboratori, token scope) e non solo dichiarati.
- **Non inserire segreti, token, credenziali o dettagli infrastrutturali riservati** in questo registro.
- L'aggiunta di nuovi agenti richiede approvazione del responsabile umano e verifica dei permessi da parte del Master Agent.

## Come registrare un nuovo agente

1. Proponi l'aggiunta via pull request su questo file.
2. Il Master Agent verifica che lo schema sia completo e che i permessi richiesti siano coerenti con il principio del minimo privilegio.
3. Il responsabile umano approva la registrazione.
4. I permessi tecnici vengono configurati su GitHub dal responsabile umano.
5. La voce viene aggiornata con stato "attivo".
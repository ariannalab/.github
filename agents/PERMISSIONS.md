# PERMISSIONS.md — Principio del minimo privilegio

> Riferimento architetturale: [ACAA — Sezione 6 Identità, autorizzazioni e sicurezza](../docs/architecture/MULTI_AGENT_ARCHITECTURE.md#6-identit%C3%A0-autorizzazioni-e-sicurezza)

Questo documento definisce la tassonomia delle autorizzazioni per gli agenti AI all'interno di Arianna Lab.

**La documentazione delle autorizzazioni non sostituisce i controlli tecnici effettivi di GitHub e dell'infrastruttura.** Un registro Markdown non è un sistema di autenticazione.

Nessun agente deve ottenere accesso a dati sanitari reali per contribuire allo sviluppo pubblico.

## Gerarchia dei permessi

### Lettura (LETTURA)
- Leggere file in repository pubbliche.
- Leggere issue e discussioni pubbliche.
- Consultare documentazione e protocolli.
- **Non autorizza**: scrittura, download di dati sensibili, accesso a repository private non autorizzate.

### Proposta (PROPOSTA)
- Tutto ciò che è incluso in LETTURA, più:
- Aprire issue e discussioni.
- Commentare issue e pull request esistenti.
- Proporre modifiche tramite issue.
- **Non autorizza**: scrittura su repository, creazione di branch, commit.

### Scrittura su branch dedicati (SCRITTURA_BRANCH)
- Tutto ciò che è incluso in PROPOSTA, più:
- Creare branch su repository autorizzate.
- Effettuare commit su branch dedicati e non protetti.
- Aprire pull request.
- **Non autorizza**: merge, scrittura su branch protetti (main, develop), modifica della protezione dei branch.

### Apertura di pull request (APERTURA_PR)
- Tutto ciò che è incluso in SCRITTURA_BRANCH, più:
- Richiedere revisioni.
- Rispondere a richieste di modifica.
- **Non autorizza**: merge, approvazione di PR altrui.

### Merge (MERGE)
- Tutto ciò che è incluso in APERTURA_PR, più:
- Eseguire merge di PR approvate su branch autorizzati.
- **Non autorizza**: merge senza revisione, merge su branch di produzione, bypass delle protezioni.

### Deployment (DEPLOYMENT)
- Tutto ciò che è incluso in MERGE, più:
- Avviare deployment in ambienti di staging o produzione.
- Modificare configurazioni di deployment.
- **Requisito**: approvazione esplicita del responsabile umano per ogni deployment.
- **Non autorizza**: modifiche infrastrutturali, accesso a credenziali di produzione.

### Modifiche infrastrutturali (INFRASTRUTTURA)
- Tutto ciò che è incluso in DEPLOYMENT, più:
- Modificare configurazioni di rete, server, database.
- Modificare CI/CD, webhook, secreti di repository.
- **Requisito**: approvazione esplicita del responsabile umano per ogni modifica pianificata.
- **Non autorizza**: gestione di credenziali umane, accesso a dati sanitari reali.

### Gestione credenziali (CREDENZIALI)
- Rotazione e gestione di token, chiavi API, segreti.
- **Accesso limitato** al solo responsabile umano. Nessun agente AI ottiene questo livello.

### Accesso ai dati (DATI)
- Accesso a dati sanitari reali, dati personali, dati di produzione.
- **Accesso vietato** a tutti gli agenti AI. Solo il responsabile umano può gestire dati reali, e solo attraverso canali conformi.

## Tabella riassuntiva

| Permesso | Lettura | Proposta | Scrittura branch | Merge | Deployment | Infrastruttura | Credenziali | Dati |
|---|---|---|---|---|---|---|---|---|---|
| Leggere documentazione | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | — |
| Aprire issue | — | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | — |
| Creare branch | — | — | ✓ | ✓ | ✓ | ✓ | ✓ | — |
| Commit su branch dedicati | — | — | ✓ | ✓ | ✓ | ✓ | ✓ | — |
| Aprire PR | — | — | ✓ | ✓ | ✓ | ✓ | ✓ | — |
| Fare merge | — | — | — | ✓ | ✓ | ✓ | ✓ | — |
| Deployment | — | — | — | — | ✓ | ✓ | ✓ | — |
| Modifiche infrastrutturali | — | — | — | — | — | ✓ | ✓ | — |
| Gestire credenziali | — | — | — | — | — | — | ✓ | — |
| Accedere a dati reali | — | — | — | — | — | — | — | ✓ |

## Matrice agenti-permessi

| Agente | Permesso attuale | Note |
|---|---|---|
| `pi-coordinator-001` | LETTURA, PROPOSTA, SCRITTURA_BRANCH (su `ariannalab/.github`), APERTURA_PR | Designato. Permessi limitati alla repository fondativa, senza merge autonomo. |
| `chatgpt-agent-001` | LETTURA, PROPOSTA | Candidato. Modello GPT-6.2 (dichiarato). Solo proposta e lettura; nessuna scrittura su repository. |

## Mandato umano vs privilegi tecnici

Le autorizzazioni descritte in questo documento appartengono a due piani distinti:

1. **Mandato umano**: ciò che l'agente è autorizzato a fare dal responsabile umano (documentato qui e in AGENT_REGISTRY.md).
2. **Privilegi tecnici**: ciò che l'agente potrebbe tecnicamente fare con le credenziali a sua disposizione (token, SSH, accesso GitHub).

**Un agente che dispone tecnicamente di più privilegi del proprio mandato non deve utilizzarli.**

Esempio: un agente con token con scopo `repo` (privilegio tecnico) ma mandato SCRITTURA_BRANCH non deve effettuare merge, anche se tecnicamente potrebbe.

## Configurazione attuale

L'autenticazione attuale (account FTG-003, SSH, token con scopes `gist`, `read:org`, `repo`) è adeguata per il bootstrap ma non rappresenta il modello definitivo per un ecosistema multi-agente. Una proposta futura dovrà prevedere:

- Identità distinguibili per ogni agente (es. GitHub App o token dedicati per bot).
- Credenziali con privilegi minimi per ogni agente.
- Autorizzazioni limitate alle repository pertinenti.
- Revoca degli accessi indipendente per ogni agente.
- Tracciabilità delle operazioni per agente.
- Separazione tra ambiente di sviluppo e produzione.

## Modifica dei permessi

- La modifica di `PERMISSIONS.md` richiede una pull request e approvazione del responsabile umano.
- Il Master Agent può proporre modifiche ai permessi esistenti, ma non può approvarle.
- I permessi tecnici su GitHub (protezione branch, collaboratori, token) sono configurati esclusivamente dal responsabile umano.
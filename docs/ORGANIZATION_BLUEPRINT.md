# Blueprint organizzativo e governance

*Versione 0.1 — proposta fondativa · [English](../en/docs/ORGANIZATION_BLUEPRINT.md)*

## Missione e struttura

Arianna Lab nasce da Pyragogy e studia la continuità della salute centrata sulla persona. Separare responsabilità e domande di ricerca prima di separare i servizi in esecuzione.

```mermaid
graph TD
 P[Pyragogy] --> L[Arianna Lab]
 L --> C[Piattaforma Core]
 L --> M[Architettura della memoria]
 L --> S[Privacy e sicurezza]
 L --> R[Ricerca clinica]
 L --> I[Interoperabilita]
 L --> A[Intelligenza locale]
 L --> H[Esperienza umana]
```

## Strategia delle repository

| Repository | Ambito | Fase |
|---|---|---|
| .github | Fondazione | Iniziale |
| arianna-memory | Tier e provenienza | Proposta successiva |
| arianna-privacy | De-identificazione e sicurezza | Proposta successiva |
| arianna-research | Protocolli e valutazione | Proposta successiva |
| arianna-core | Applicazione esistente, eventuale trasferimento | Differita |
| arianna-vault | Custodia e portabilità | Differita |
| arianna-local-ai | Inferenza locale | Differita |
| arianna-interoperability | Ricerca FSE e FHIR | Differita |
| arianna-design | UX e accessibilità | Differita |
| arianna-infrastructure | Deployment | Differita |

Mantenere l'applicazione esistente in pyragogy/Arianna.ai fino a decisione separata. Partire da un monolite modulare; estrarre servizi solo per necessità dimostrate. Definire contratti versionati e responsabilità prima dell'integrazione.

## Struttura standard

README, CHARTER, ROADMAP, CONTRIBUTING, SECURITY, LICENSE, CODEOWNERS quando i maintainer saranno assegnati; docs/architecture, docs/research, docs/decisions, specifications, prototypes e tests secondo necessità.

## Architettura di ricerca

Il Memory Layer proposto distingue memoria di fonte, di lavoro, episodica, semantica, riflessiva e condivisa. La memoria condivisa può essere una vista autorizzata anziché un deposito separato. L'AI riceve proiezioni minimizzate e de-identificate attraverso un gateway obbligatorio; non è proprietaria della memoria. Sono ipotesi, non implementazioni validate.

## Condizioni per la migrazione

Inventariare dipendenze, licenze upstream, hook di deployment, credenziali e accessi. Definire backup e rollback; testare in isolamento. Ottenere l'approvazione del titolare prima di modificare la produzione.

## Questioni aperte

Responsabili dei gruppi, struttura giuridica, autorialità scientifica, capacità di revisione clinica, governance dei dati e finanziamento.

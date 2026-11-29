# Politica di sicurezza

[English](en/SECURITY.md)

Arianna Lab è in fase di costituzione. Il software sperimentale non è validato per uso clinico.

## Segnalare una vulnerabilità

Utilizzare il sistema privato di segnalazione GitHub se abilitato nella repository interessata; altrimenti contattare privatamente un titolare attraverso un canale verificato. Non pubblicare dettagli di exploit, credenziali o dati sanitari nelle issue.

Indicare versione interessata, riproduzione minima con dati sintetici, impatto e possibile mitigazione. Non accedere a dati altrui né testare sistemi di produzione senza autorizzazione. Durante la costituzione non sono garantiti tempi di risposta.

## Requisiti di sviluppo

- Solo dati sintetici nelle repository pubbliche, nei test e negli esempi.
- Minimo privilegio, ambienti isolati e rotazione dei segreti.
- Modellazione delle minacce, revisione delle dipendenze, test di autorizzazione e auditabilità.
- Prompt, embedding, log, cache e dati derivati sono potenzialmente sensibili.
- I dati destinati all'AI devono attraversare un confine obbligatorio di minimizzazione e de-identificazione dopo il recupero; bloccare il flusso se i controlli falliscono o non sono disponibili.
- La pseudonimizzazione non garantisce l'anonimato. Nessun accesso diretto del modello alle fonti originali.
- Rivedere gli output prima della persistenza, preservando provenienza e incertezza.

In caso di sospetta esposizione, contenere gli accessi, conservare in sicurezza le evidenze pertinenti, valutare l'impatto e richiedere una revisione qualificata tecnica e legale. Non pubblicare materiale sensibile relativo all'incidente.

Versioni supportate, contatti e responsabilità di gestione degli incidenti devono essere definiti in ogni repository software prima del deployment esterno.

# ADR-005: Separazione tra memoria organizzativa e memoria sanitaria

- **Stato**: Accettata
- **Data**: 2026-11-29
- **Riferimenti**: [ACAA Sezione 1](../architecture/MULTI_AGENT_ARCHITECTURE.md#1-perch%C3%A9-una-collaborazione-multi-agente), [MANIFESTO.md](../../MANIFESTO.md), [SECURITY.md](../../SECURITY.md)

## Contesto

Arianna Lab sviluppa sia un'architettura di collaborazione multi-agente (ACAA) sia un Memory Layer per la memoria sanitaria personale (Arianna Memory Layer — AML). I due sistemi hanno requisiti diversi di autorizzazioni, riservatezza e ciclo di vita dei dati. Mescolarli creerebbe rischi di contaminazione e confusione di responsabilità.

## Decisione

La memoria organizzativa di Arianna Lab (repository, ADR, issue, documenti di coordinamento) rimane **rigorosamente separata** dalla memoria sanitaria personale progettata nell'Arianna Memory Layer.

La separazione opera su tre livelli:
1. **Identità**: autorizzazioni e credenziali diverse per i due sistemi.
2. **Dati**: nessun dato sanitario reale nella memoria organizzativa. Solo dati sintetici nello sviluppo pubblico.
3. **Infrastruttura**: repository e servizi distinti. La repository `ariannalab/.github` non contiene e non deve contenere dati sanitari.

## Motivazioni

- I principi fondativi (MANIFESTO) richiedono che l'AI sia sostituibile e che la memoria personale resti utilizzabile anche senza di essa.
- La SECURITY.md vieta l'uso di dati sanitari reali nelle repository pubbliche.
- ACAA esplicita che le due architetture devono restare separate per identità, autorizzazioni e dati.
- La separazione previene contaminazioni accidentali e semplifica la gestione dei permessi.

## Conseguenze

- Ogni agente che contribuisce alla memoria organizzativa non ha bisogno di accesso a dati sanitari reali.
- Le repository del Memory Layer (future: `arianna-memory`, `arianna-privacy`) avranno regole di accesso distinte.
- Questa separazione è verificabile e deve essere mantenuta in ogni attività.
- Eventuali future integrazioni tra i due sistemi richiederanno una RFC specifica e revisione di sicurezza.
# Arianna Lab

### Tenere il filo della cura

**Laboratorio aperto di ricerca e sviluppo per la continuità della salute e della cura.**

[Esplora Arianna.ai](https://arianna.pyragogy.org/) · [Manifesto progettuale in preparazione](https://hedgedoc.pyragogy.org/yz5AmKPITRea8Pk2WKPUVw) · [Partecipa](https://arianna.pyragogy.org/partecipa/) · [English](https://github.com/ariannalab/.github/blob/main/en/profile.md)

---

## Perché Arianna

Un esame viene prescritto, prenotato, eseguito e refertato. Il documento è disponibile, ma la persona ha ancora una domanda da discutere con il medico. Nel frattempo conserva misure, annotazioni e indicazioni ricevute in momenti diversi.

Nessuno deve necessariamente aver commesso un errore perché il filo della cura si perda. Spesso è la persona, o chi le sta accanto, a dover ricostruire il percorso.

**Possiamo alleggerire questo lavoro invisibile, senza trasferire nuove responsabilità cliniche all'assistito?**

Da questa domanda nasce Arianna.ai, un progetto indipendente avviato a Bergamo nell'ambito di [Pyragogy](https://pyragogy.org/).

## Il progetto: Arianna.ai

Arianna propone un *Patient Continuity Layer*: un livello di continuità informativa governato dalla persona, complementare ai sistemi sanitari esistenti. Non vuole sostituire il Fascicolo sanitario elettronico, le cartelle cliniche o la relazione con il professionista.

| Per la persona assistita | Per il professionista |
|---|---|
| Organizzare documenti, eventi e misure | Consultare un contesto sintetico e pertinente |
| Annotare esperienze, dubbi e domande | Distinguere le fonti dalle dichiarazioni personali |
| Preparare il prossimo incontro | Risalire alle informazioni originali |
| Riconoscere i passaggi ancora aperti | Chiarire insieme il prossimo passo |

Il **ponte** fra le due prospettive è un obiettivo di ricerca: la persona dovrebbe poter scegliere che cosa condividere, con chi e per quale finalità, verificare gli accessi e revocarli nei limiti applicabili.

```mermaid
graph LR
 A["Persona assistita"] --> M["Memoria personale"]
 M --> P["Ponte autorizzato"]
 P --> C["Professionista"]
 C --> N["Prossimo passo da chiarire insieme"]
 N -.-> A
```

*Percorso concettuale da costruire e verificare, non flusso clinico già validato.*

### A che punto siamo

Esiste un prototipo sperimentale con due viste esplorabili attraverso dati inventati: assistito e professionista. Il passaggio completo fra profili distinti, la condivisione tracciabile e revocabile e l'utilità nella pratica clinica restano da verificare. Il codice attuale è in [pyragogy/Arianna.ai](https://github.com/pyragogy/Arianna.ai).

## Il laboratorio: Arianna Lab

Arianna Lab nasce per dare uno spazio di lavoro comune alle diverse competenze necessarie. Vogliamo separare le responsabilità e le domande di ricerca, senza frammentare prematuramente il software.

```mermaid
graph TD
 L["Arianna Lab"] --> C["WG-01 Piattaforma"]
 L --> M["WG-02 Memoria"]
 L --> P["WG-03 Privacy e sicurezza"]
 L --> R["WG-04 Validazione clinica"]
 L --> I["WG-05 Interoperabilita"]
 L --> A["WG-06 Intelligenza locale"]
 L --> H["WG-07 Esperienza umana"]
```

## I gruppi di lavoro che vogliamo costituire

I gruppi seguenti sono **proposti, in fase di costituzione**. I mandati e i primi risultati attesi sono punti di partenza da discutere con i partecipanti, non incarichi già assegnati.

| Gruppo | Su cosa lavorerà | Primo risultato atteso |
|---|---|---|
| WG-01 · Piattaforma Core | Applicazione, flussi assistito e clinico, contratti di integrazione | Mappa delle dipendenze |
| **WG-02 · Architettura della memoria** | Memory Layer (AML), memoria longitudinale a tier, provenienza e incertezza | Specifica architetturale aperta |
| **WG-03 · Privacy e sicurezza** | Custodia dei dati, minimizzazione, de-identificazione, accessi e minacce | Threat model e test sintetici |
| **WG-04 · Validazione clinica** | Utilità, sicurezza, carico di lavoro e confronto con le pratiche esistenti | Protocollo di valutazione |
| WG-05 · Interoperabilità | FSE, FHIR, scambio di dati e semantica | Inventario di standard e interfacce |
| WG-06 · Intelligenza locale | Modelli sostituibili, inferenza locale e valutazione riproducibile | Benchmark con dati sintetici |
| WG-07 · Esperienza umana | Accessibilità, usabilità, bisogni di assistiti e caregiver | Piano di ricerca con gli utenti |

**Le prime priorità sono memoria, privacy e validazione clinica.** Le repository specialistiche previste sono `arianna-memory`, `arianna-privacy` e `arianna-research`; saranno aperte progressivamente. Consulta i [mandati dei gruppi](https://github.com/ariannalab/.github/blob/main/docs/WORKING_GROUPS.md) e il [Blueprint organizzativo](https://github.com/ariannalab/.github/blob/main/docs/ORGANIZATION_BLUEPRINT.md).

## Come vogliamo lavorare

La memoria deve restare utilizzabile anche senza AI. Un documento, un racconto della persona e un'inferenza non sono la stessa cosa. Privacy e sicurezza devono essere vincoli dell'architettura. Il vantaggio per il professionista non deve dipendere da un carico ingiustificato per assistiti e caregiver.

Le decisioni saranno documentate e aperte alla critica; le ipotesi saranno distinte dai risultati osservati. La co-creazione umano–AI non delega alle macchine la responsabilità delle decisioni. Le attività a rischio clinico o di sicurezza richiedono revisione qualificata.

## Il tavolo è aperto

Non cerchiamo soltanto programmatori. Cerchiamo persone disposte a mettere in discussione il progetto e a costruirlo insieme: assistiti, caregiver, medici, professionisti sanitari, ricercatori, esperti di sicurezza, progettisti e sviluppatori.

Puoi iniziare leggendo il [manifesto progettuale](https://hedgedoc.pyragogy.org/yz5AmKPITRea8Pk2WKPUVw), esplorando il [prototipo](https://arianna.pyragogy.org/), lasciando un contributo nella [pagina Partecipa](https://arianna.pyragogy.org/partecipa/) o proponendo un tema di lavoro nelle [issue GitHub](https://github.com/ariannalab/.github/issues). Non inserire informazioni personali o sanitarie nelle discussioni pubbliche.

## Documenti fondativi

[Manifesto del laboratorio](https://github.com/ariannalab/.github/blob/main/MANIFESTO.md) · [Governance](https://github.com/ariannalab/.github/blob/main/GOVERNANCE.md) · [Contribuire](https://github.com/ariannalab/.github/blob/main/CONTRIBUTING.md) · [Gruppi di lavoro](https://github.com/ariannalab/.github/blob/main/docs/WORKING_GROUPS.md) · [Roadmap](https://github.com/ariannalab/.github/blob/main/ROADMAP.md) · [Sicurezza](https://github.com/ariannalab/.github/blob/main/SECURITY.md) · [Codice di condotta](https://github.com/ariannalab/.github/blob/main/CODE_OF_CONDUCT.md)

> **Stato del progetto:** Arianna è un prototipo sperimentale, non un servizio sanitario. Non è clinicamente validato, non diagnostica né prescrive. Le proposte architetturali non dimostrano conformità normativa o anonimato. Nello sviluppo pubblico utilizziamo esclusivamente dati sintetici.

---

*Un'iniziativa nata da [Pyragogy.org](https://pyragogy.org/) · Bergamo, Italia*

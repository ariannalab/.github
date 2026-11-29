# Arianna Lab

### Quando la cura perde il filo nei passaggi

**Un laboratorio aperto di ricerca e sviluppo per la continuità della salute e della cura.**

[Il progetto Arianna.ai](https://arianna.pyragogy.org/) · [Pyragogy](https://pyragogy.org/) · [English](https://github.com/ariannalab/.github/blob/main/en/profile.md)

---

## Da dove nasce

Una persona attraversa visite, esami, terapie e servizi diversi. Ogni incontro lascia una traccia, ma ricostruire il percorso nel suo insieme può richiedere tempo e fatica, soprattutto a chi vive la malattia o assiste un familiare.

Arianna Lab nasce in Italia, nell'ambito di Pyragogy, da una domanda: **come aiutare la persona a conservare il filo della propria storia sanitaria e a condividerne le parti utili con chi la cura?**

Non vogliamo costruire un altro archivio di referti, né sostituire il professionista con un'intelligenza artificiale. Vogliamo studiare un possibile livello di continuità informativa centrato sulla persona (*Patient Continuity Layer*) e verificare se possa essere utile nella pratica.

## Che cosa stiamo costruendo

[Arianna.ai](https://arianna.pyragogy.org/) è il prototipo sperimentale da cui partiamo. Il [codice sorgente](https://github.com/pyragogy/Arianna.ai) rimane nella repository originaria durante la costituzione del laboratorio.

La ricerca riguarda tre elementi: la persona, che organizza documenti ed esperienze; la memoria personale, che preserva fonti, contesto e incertezza; il professionista, che può consultare informazioni pertinenti quando autorizzato.

```mermaid
graph TD
 A["Assistito"] --> M["Memoria sanitaria personale"]
 M --> V["Vista condivisa autorizzata"]
 V --> C["Professionista"]
 M --> G["De-identificazione e controlli"]
 G --> I["Elaborazione AI autorizzata"]
 I --> R["Revisione delle elaborazioni"]
 R --> M
```

*Schema concettuale, non rappresentativo di funzionalità già validate o integralmente implementate.*

## Le direzioni di ricerca

| Ambito | Domanda di ricerca |
|---|---|
| Memoria longitudinale (AML) | Come custodire e interrogare la storia sanitaria senza perdere fonti, contesto e incertezza? |
| Privacy e sicurezza | Come ridurre l'esposizione dei dati e rendere verificabili accessi e trasformazioni? |
| Validazione clinica | Come misurare utilità, sicurezza e carico di lavoro rispetto alle pratiche esistenti? |
| Interoperabilità | Come dialogare con sistemi e standard sanitari senza duplicare inutilmente i dati? |
| Intelligenza locale | Come usare modelli sostituibili senza accesso diretto alle fonti originali? |
| Esperienza umana | Come rendere il sistema accessibile anche a chi non possiede competenze digitali? |

I gruppi di lavoro sono in fase di costituzione. Le prime priorità sono memoria, privacy e ricerca clinica; non tutti gli ambiti dispongono ancora di una repository o di un responsabile.

## Un laboratorio, non soltanto un software

Arianna Lab propone una collaborazione tra assistiti, caregiver, professionisti sanitari, ricercatori, progettisti e sviluppatori. Non occorre saper programmare: una domanda ben formulata, una critica metodologica o una valutazione documentata possono contribuire quanto il codice.

Il metodo è aperto alla co-creazione umano–AI, ma la responsabilità delle decisioni rimane umana. Le ipotesi devono poter essere contestate, le evidenze controllate e gli errori riconosciuti.

## Da dove iniziare

| Se vuoi… | Leggi |
|---|---|
| Conoscere la visione | [Manifesto](https://github.com/ariannalab/.github/blob/main/MANIFESTO.md) |
| Capire come prendiamo decisioni | [Governance](https://github.com/ariannalab/.github/blob/main/GOVERNANCE.md) |
| Proporre un contributo | [Guida alla partecipazione](https://github.com/ariannalab/.github/blob/main/CONTRIBUTING.md) |
| Esplorare le attività | [Gruppi di lavoro](https://github.com/ariannalab/.github/blob/main/docs/WORKING_GROUPS.md) |
| Comprendere l'architettura | [Blueprint organizzativo](https://github.com/ariannalab/.github/blob/main/docs/ORGANIZATION_BLUEPRINT.md) |
| Seguire lo sviluppo | [Roadmap](https://github.com/ariannalab/.github/blob/main/ROADMAP.md) |

Per proporre un tema non sensibile puoi utilizzare le [issue della repository fondativa](https://github.com/ariannalab/.github/issues). Per vulnerabilità o questioni riservate, consulta la [politica di sicurezza](https://github.com/ariannalab/.github/blob/main/SECURITY.md).

## Stato e limiti

Arianna è un prototipo sperimentale, non un servizio sanitario. Non è clinicamente validato, non diagnostica e non prescrive. Le architetture proposte non costituiscono garanzie di anonimato o conformità normativa. Nelle repository pubbliche utilizziamo esclusivamente dati sintetici: **non pubblicare mai dati sanitari reali, documenti personali o credenziali.**

---

**La memoria appartiene alla persona. La tecnologia deve aiutarla a conservarne il filo.**

*Ricerca aperta · Tecnologia aperta · Continuità umana*

Un'iniziativa nata da [Pyragogy.org](https://pyragogy.org/).

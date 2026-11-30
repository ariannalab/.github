<p align="center">
  <img src="https://raw.githubusercontent.com/ariannalab/.github/main/.assets/branding/arianna-lab-banner.png" alt="Arianna Lab — Open Health Continuity Lab" width="780">
</p>

**Arianna Lab** is an open research and development lab exploring continuity of care. **Arianna.ai** is the first prototype from which this work begins.

<p align="center">
  <a href="https://github.com/ariannalab/.github/discussions">Discuss</a> · <a href="https://arianna.pyragogy.org/partecipa/">Get involved</a> · <a href="https://arianna.pyragogy.org/">Explore the prototype</a> · <a href="https://github.com/ariannalab/.github/issues">Issues</a> · <a href="../profile/README.md">Italiano</a>
</p>

## Project status in three lines

- **What exists today:** an [explorable prototype](https://arianna.pyragogy.org/) with patient and healthcare professional views, using synthetic data; and the lab's foundational documents.
- **What is being developed:** the memory architecture, privacy and security criteria, and clinical validation protocols.
- **Next milestone:** begin the work of the three priority groups and define the minimum specifications for the *Patient Continuity Layer*.

---

## Keeping track of care

A test is prescribed, booked, performed and reported. The report is in the health record, but perhaps nobody has discussed it with the patient yet. At the next appointment, the person needs to find the report, remember the advice they received and explain why they had a particular question.

Anyone who has been through a care journey, or supported a family member through one, knows this work.

Arianna.ai began in Bergamo, Italy, as part of [Pyragogy](https://pyragogy.org/), to explore whether technology could make it a little easier.

---

## What we are building

We would like people to be able to collect and organise their health history over time: reports, appointments, treatments, measurements taken at home, and questions and experiences that rarely find a place in a clinical document.

When needed, they should be able to share what they consider useful with a healthcare professional, without having to reconstruct everything from scratch. Professionals should be able to read a summary and trace it back to its sources, distinguishing documented information from the person's own account.

We call this proposal the **Patient Continuity Layer**. We want to design it from the outset to support interoperability across regional healthcare systems, so that a person's health history can follow them when they move between regions or care settings. The aim is to integrate with Italy's electronic health record (FSE) and existing systems, not replace them. Actual integrations remain to be studied and verified.

Another line of research concerns the role of artificial intelligence in continuity of care. We are not trying to build a virtual doctor, but rather to study how AI can help patients, caregivers and professionals better manage the complexity of health information.

**For patients and caregivers**, this means being able to organise documents, reconstruct their own health history, connect events and prepare for appointments with healthcare professionals.

**For general practitioners and other healthcare professionals**, it means exploring the possibility of generating advanced, contextualised longitudinal summaries of a patient's history while preserving source traceability, distinguishing documented facts from interpretations and making any uncertainties explicit.

The usefulness, reliability and safety of these applications will be the subject of study, experimentation and validation.

An explorable prototype already exists, with patient and healthcare professional views and synthetic data. Sharing between separate profiles, access logging, revocation and usefulness in clinical practice remain to be verified.

<p align="center">
  <img src="https://raw.githubusercontent.com/ariannalab/.github/main/.assets/screenshots/Confronto_viste.webp" alt="Arianna.ai — patient and healthcare professional views" width="780">
  <br><em>Arianna.ai — two perspectives on continuity of care.</em>
</p>

---

## Why a lab?

Working on Arianna has raised questions that go well beyond software development. How can we preserve a personal health history over time? How can we protect the data? How can we find out whether a tool is actually useful to the people using it?

These questions require different kinds of expertise. Arianna Lab is an open space for exploring them together.

<p align="center">
  <img src="https://raw.githubusercontent.com/ariannalab/.github/main/.assets/diagrams/arianna-gruppi.svg" alt="Arianna Lab and its seven proposed working groups, numbered as in the table below." width="660">
</p>

---

## The working groups we want to build

The seven groups represent the lab's overall organisational map. Their GitHub spaces have been created, but the groups are not yet operational.

| # | Group | Why it exists | What it will work on | Who can contribute |
|:---:|:---|:---|:---|:---|
| <img src="https://img.shields.io/badge/1-C94F55?style=flat-square" alt="1"> | **Core Platform** | Make Arianna reliable and easy to use. | Prototype development, integration and testing. | Developers, software architects, testers. |
| <img src="https://img.shields.io/badge/2-D88B43?style=flat-square" alt="2"> | **Memory Architecture** | Preserve the thread of a person's health history. | Memory Layer, connections between events, sources and uncertainty. | Researchers, computer scientists, knowledge management specialists. |
| <img src="https://img.shields.io/badge/3-C5A12B?style=flat-square" alt="3"> | **Privacy and Security** | Give people control over their own data. | Encryption, access controls, portability and de-identification. | Security, privacy and legal specialists. |
| <img src="https://img.shields.io/badge/4-469367?style=flat-square" alt="4"> | **Clinical Validation** | Find out whether Arianna helps and what risks it introduces. | Evaluation protocols, usefulness, safety and workload. | Clinicians, researchers, methodologists, statisticians. |
| <img src="https://img.shields.io/badge/5-4789C2?style=flat-square" alt="5"> | **Interoperability** | Avoid creating another isolated system. | Electronic health records (FSE), FHIR standards and data exchange across regional healthcare systems. | Health informatics and integration specialists. |
| <img src="https://img.shields.io/badge/6-6266AF?style=flat-square" alt="6"> | **Local AI** | Use AI while reducing reliance on cloud services. | Testing and comparing local models using synthetic data. | AI researchers, ML developers, local inference specialists. |
| <img src="https://img.shields.io/badge/7-9760AE?style=flat-square" alt="7"> | **Human Experience** | Build something people can and want to use. | Participatory design, accessibility, usability and workload. | Patients, caregivers, professionals, designers and social researchers. |

**Initially, we will concentrate on three groups:** 02 Memory Architecture, 03 Privacy and Security, and 04 Clinical Validation, with cross-cutting input from 07 Human Experience. Other groups will begin work when sufficient contributors and expertise are available to sustain their work and review it. The goal is shared: not seven separate products.

Further reading: [working group mandates](docs/WORKING_GROUPS.md) and [organisation blueprint](docs/ORGANIZATION_BLUEPRINT.md).

---

## How we will work

The memory must remain usable without artificial intelligence. A generated summary does not have the same standing as its source. People using Arianna should be able to understand where information comes from, correct it and control how it is shared.

We do not yet know whether all the solutions we are exploring will work. We want to document our tests, make errors visible and welcome findings that challenge our assumptions. Decisions with clinical or security implications require qualified review. Responsibility for decisions remains human.

If a tool saves a professional time but places an unjustified burden on the patient, we will need to rethink it.

---

## Code and repositories

The experimental prototype's source code is currently held in the private [Arianna.ai (`pyragogy/Arianna.ai`)](https://github.com/pyragogy/Arianna.ai) repository. It will be made available to Arianna Lab members in accordance with the lab's access arrangements. [`.github`](https://github.com/ariannalab/.github) contains governance, references to the [research notebook](https://hedgedoc.pyragogy.org/yz5AmKPITRea8Pk2WKPUVw) and the lab's coordination documents. Application code remains in its original repository.

---

## The table is open

You do not need to be a programmer or already know the project. If you have experienced a care journey, work in healthcare, or simply have an idea, a question or a criticism, we would like to hear from you.

Tell us about a problem you know through the [participation page](https://arianna.pyragogy.org/partecipa/). To contribute to research or code, join the conversation through [GitHub issues](https://github.com/ariannalab/.github/issues).

**Do not post real health data or personal information in public spaces.**

---

## Documents and references

[Manifesto](MANIFESTO.md) · [Research notebook](https://hedgedoc.pyragogy.org/yz5AmKPITRea8Pk2WKPUVw) · [Governance](GOVERNANCE.md) · [Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Security](SECURITY.md) · [Roadmap](ROADMAP.md) · [Licence](../LICENSE)

---

**Arianna Lab** is an independent initiative in its founding phase, not a separate legal entity.

**Arianna.ai** is an experimental prototype, not a healthcare service. It has not been clinically validated and does not diagnose or prescribe.

**Synthetic data:** we do not use real data in public development; de-identification does not guarantee anonymity or regulatory compliance.

---

[Italian version](../profile/README.md) · An initiative originating from [Pyragogy.org](https://pyragogy.org/) · Bergamo, Italy

<div align="center">

# Gut Sage

**Clinical Consultation Intelligence for Gut Microbiome Practice**

*Turn microbiome reports, blood panels, and patient histories into ready-to-deliver, phase-based treatment plans — drafted in seconds, refined by the doctor, exported as a branded PDF.*

[![Status](https://img.shields.io/badge/Status-Production--Ready-46E3B7?style=flat&logoColor=white)](#)
[![Designed For](https://img.shields.io/badge/Designed%20For-Clinical%20Use-0EA5E9?style=flat&logoColor=white)](#)
[![License](https://img.shields.io/badge/License-Source%20Available-blue.svg)](LICENSE)

</div>

---

## Overview

Gut Sage is a complete clinical workspace for gut-health practitioners. The doctor uploads a patient's documents — microbiome report, blood panel, medical history, prior consultations — and Gut Sage drafts a complete phase-by-phase treatment plan in under a minute. The doctor reviews, edits, and finalises the plan into a clinic-branded PDF the patient walks out with.

The system learns continuously from how the doctor edits its drafts. House-style preferences, patient-specific contraindications, and recurring clinical patterns become standing rules that shape every future draft — so the assistant gets sharper with use, not blander.

This isn't a chatbot bolted onto a PDF reader. It's an end-to-end consultation workflow — patient roster, document intake, drafting, safety review, finalisation, branded export — all in one calm, doctor-first interface.

---

## What it does

- **Drafts complete consultations from patient documents.** A full Phase 1 / Phase 2 / Phase 3 treatment plan covering diet, supplementation, probiotics, and exercises — generated in roughly 30 seconds from the documents already on file.
- **Reads anything the patient brings.** PDF, Excel, Word, scanned reports, microbiome panels — all parsed automatically into structured patient context.
- **Catches issues before the patient does.** A second-opinion review pass flags drug interactions, ingredient conflicts with documented intolerances, and contradictions with active rules — surfaced as concerns, never blocking the doctor.
- **Remembers everything.** Each consultation, chat, and edit persists to the patient's thread. Reload the browser a week later and the entire conversation, including the draft cards, comes back exactly as you left it.
- **Learns the clinic's house style.** Edits to the assistant's drafts are diffed and turned into standing rules and recurring patterns. The system asks for permission before promoting a pattern; senior clinicians approve.
- **Exports a branded, patient-ready PDF.** Every consultation finalises into a clean A4 document with the clinic's wordmark, contact strip, and tabular phase layout — ready to print or email.

---

## Features

### Document Intelligence

| Feature | What it does |
|---------|--------------|
| **Multi-format intake** | Drag-and-drop PDFs, Excel sheets, and Word documents straight into the chat. No pre-processing, no manual data entry. |
| **Automatic classification** | Detects the document type — microbiome report, blood panel, medical history, prior consultation — and routes it to the right extractor. |
| **Structured extraction** | Pulls intolerances, medications, comorbidities, lab flags, and microbiome markers into a patient profile that drives every future draft. |
| **Confidence scoring** | Every extraction shows a confidence indicator so the doctor knows when to spot-check. |
| **Document badges** | The patient header shows at-a-glance which document types are on file, and how recently each was uploaded. |

### Consultation Drafting

| Feature | What it does |
|---------|--------------|
| **Phase-based plans** | Drafts complete Phase 1 (anti-inflammatory baseline), Phase 2 (prebiotic + healing), and Phase 3 (expansion + maintenance) protocols. |
| **Four-pillar coverage** | Every plan covers diet, supplementation, probiotics, and exercises — with timing, dosage, purpose, and rationale on each item. |
| **Source-tagged recommendations** | Each suggestion shows whether it came from a similar past case, an active clinical rule, the clinic's product catalogue, or is a novel suggestion — colour-coded so new ideas are never invisible. |
| **Inline editing** | Edit any field in place. Tables resize, items reorder, phases adjust — all without leaving the draft. |
| **Citations** | Every draft cites which past cases and rules supported each section, so the reasoning trail is always one click away. |
| **Catalogue-aware** | When the clinic stocks specific products, the assistant prefers them over generic equivalents. |

### Safety + Review

| Feature | What it does |
|---------|--------------|
| **Second-opinion review** | An optional pre-finalise pass that checks the draft against the patient's intolerances, medications, comorbidities, and active rules. |
| **Severity grading** | Concerns are surfaced by severity — `critical` (direct conflicts), `concern` (sub-optimal), `info` (notes worth reading). |
| **Conflict detection** | Catches scenarios like *"patient is lactose intolerant but plan includes dairy"*, *"patient is on blood thinners but plan adds high-dose vitamin E"*, or *"active rule says never X for Y"* automatically. |
| **Doctor remains the authority** | The review surfaces; it never blocks. The doctor can override any concern with a single click and finalise. |
| **Manual fallback** | If the safety check is unavailable for any reason, the doctor sees a clear note prompting a manual pass — finalisation is never blocked. |

### Workflow + Memory

| Feature | What it does |
|---------|--------------|
| **Patient roster** | Sidebar with all active patients, sortable, with document counts at a glance. |
| **Persistent chat** | Every interaction with a patient — drafts, finalisations, free-form clinical chat — persists. Reload tomorrow, next week, or next year and pick up exactly where you stopped. |
| **Past chats rail** | Switch between conversation threads for the same patient with one click; consultation cards re-render in place, exactly as they were. |
| **Proactive questions** | When the assistant needs clarification to draft well, it asks — and the answer becomes part of the patient's reasoning trail. |
| **Active learning** | Edits to drafts are diffed and become candidate clinic rules at sufficient repetition. Senior clinicians review and promote. |

### Team + Permissions

| Feature | What it does |
|---------|--------------|
| **Role-based access** | Junior doctors, senior doctors, admins, and super-admins each see exactly what they need — nothing more. |
| **Rule curation gating** | Only senior roles can promote rules or delete patient records. The interface hides destructive controls from junior staff entirely. |
| **Per-clinician threads** | Each doctor's chat history with a patient is private to them, even when the patient is shared across the clinic. |
| **Audit trail** | Every rule change, finalisation, and patient deletion is timestamped and attributable. |

### Output + Export

| Feature | What it does |
|---------|--------------|
| **Branded PDF export** | Every consultation downloads as a clean A4 PDF with the clinic's wordmark, footer contact strip, and phase-tabular layout. |
| **Print-ready** | Tables wrap correctly, page chrome repeats on every page, the typography scales for clinic letterhead. |
| **One-click finalise** | The draft becomes a frozen, audit-trailed record the moment the doctor clicks Finalise. |
| **Patient-ready format** | Print, email, or hand over directly — the export is ready as-is. |

### Data Stewardship

| Feature | What it does |
|---------|--------------|
| **Right-to-erasure** | Delete a patient and every artefact — documents, consultations, chats, files on disk — disappears with them in one operation. |
| **Region-pinned AI** | Production deployments use Mumbai-region AI to keep patient data local. |
| **Audit-trailed mutations** | Rule changes, finalisations, and deletions all carry actor + timestamp. |
| **Defence-in-depth** | Real patient PDFs are excluded from any version-controlled artefact by default; only a synthetic sample is shipped publicly. |

---

## Screenshots

<div align="center">

<img src="Screenshots/1.png" alt="Login" width="780" />

*Single-source-of-truth login, ready for clinical staff.*

<br /><br />

<img src="Screenshots/2.png" alt="Patient sidebar with documents" width="780" />

*Patient roster with at-a-glance document badges — every uploaded report, sortable and searchable.*

<br /><br />

<img src="Screenshots/3.png" alt="Consultation draft" width="780" />

*Phase-by-phase treatment plan, fully editable in place — diet, supplementation, probiotics, exercises.*

<br /><br />

<img src="Screenshots/4.png" alt="Second opinion review" width="780" />

*Pre-finalise safety review surfaces concerns by severity without ever blocking the doctor.*

<br /><br />

<img src="Screenshots/5.png" alt="Past chats rail" width="780" />

*Chat history that survives the page refresh — drafts, conversations, and edits all return exactly as left.*

<br /><br />

<img src="Screenshots/6.png" alt="Rules and patterns admin" width="780" />

*Rules + patterns admin — the clinic's house style, in one place, with senior-role curation.*

<br /><br />

**Sample finalised output:** [`Screenshots/gutsage-Arman_Bhagwani-4aa31872.pdf`](Screenshots/gutsage-Arman_Bhagwani-4aa31872.pdf)

*A complete, branded, patient-ready PDF generated end-to-end from uploaded documents — synthetic patient data.*

</div>

---

## Designed for clinical use

- **Doctor-first interface.** No noise, no chrome, no developer tooling visible to clinical staff. The doctor sees patients, documents, drafts, and chat — nothing else.
- **Phased treatment is a first-class concept.** Plans are structured around Phase 1 / 2 / 3, not free-form prose, so the patient walks out with a clear protocol, not a wall of text.
- **Continuous learning, not retraining.** The system refines itself from how the doctor edits — no labelled datasets, no model fine-tuning, no engineering involvement.
- **Local data residency.** Production AI calls are pinned to the same region as the clinic; data never leaves the country it was collected in.
- **Branded outputs.** Every PDF carries the clinic's identity end-to-end — wordmark, contact strip, brand colours.
- **Safety by structure.** Critical safeguards (RBAC, audit trail, second-opinion review, cascade-aware deletes) are built into the workflow, not added as guard-rails after the fact.

---

## At a glance

| | |
|---|---|
| **Designed for** | Gut microbiome practitioners, integrative medicine clinics, functional health doctors |
| **Document formats** | PDF, Excel, Word, microbiome reports, scanned imagery |
| **Plan structure** | 3-phase (anti-inflammatory → prebiotic + healing → expansion + maintenance) |
| **Plan pillars** | Diet · Supplementation · Probiotics · Exercises |
| **Draft turnaround** | Under a minute |
| **Output** | Clinic-branded A4 PDF, print-ready |
| **Roles supported** | Junior doctor, senior doctor, admin, super-admin |
| **Data residency** | Region-pinned (Mumbai for India deployments) |

---

## Inquiries

To enquire about access, deployment, or a guided walkthrough:

**navnitamrutharaj1234@gmail.com**

---

## License

**Source Available — All Rights Reserved.** See [LICENSE](LICENSE) for full terms.

The source code is publicly visible for viewing and educational purposes. Any
use in personal, commercial, or academic projects requires explicit written
permission from the author.

To request permission: navnitamrutharaj1234@gmail.com

**Author:** Navnit Amrutharaj

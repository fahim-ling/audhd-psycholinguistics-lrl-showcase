# AuDHD Psycholinguistics in Low-Resource Languages (LRLs): Cognitive Processing, Tonogenesis, and Multilingual Alignment in Sylheti (syl)

**Repository Slug:** `audhd-psycholinguistics-lrl` (Showcase: `audhd-psycholinguistics-lrl-showcase`)  
**Dataset Title:** `AuDHD Psycholinguistics & Low-Resource Multilingualism Corpus (syl-bn-en-ru)`

> **Research Stage & Privacy Notice:** This repository is the public showcase for **`audhd-psycholinguistics-lrl`**. Raw observations, sensitive personal/contextual records, and full working datasets are not published here and remain strictly in separate private storage (`audhd-psycholinguistics-lrl-vault`). Public dataset releases or broader expansions are staged for later milestones once privacy and governance criteria are met.

This project investigates the intersection of **Autism & ADHD (AuDHD)** neurodivergence, **psycholinguistics**, **stylometry**, **tonogenesis / phonological perception**, and **low-resource languages (LRLs)**—anchored in **Sylheti (`syl`)** alongside **Bangla (`bn`)**, **English (`en`)**, and **Russian (`ru`)** (`multilingual` where mixed), with German (`de`) excluded at this stage to avoid conflating low L2/L3 proficiency with neurodivergent or physiological load.

---

## 1. Architecture, Data Boundaries & Repository Roles

- **One-Way Read-Only Reference Boundary:** Entries may optionally reference external base multilingual corpus items via structured IDs (`lXXXXX_vXX` / `sXXXXX_vXX`) or leave the reference cell blank; external canonical datasets, schemas, and quality scores are never modified or polluted by exploratory logs from this project.
- **Repository Separation:**
  - **Public Showcase (`audhd-psycholinguistics-lrl-showcase`):** Public project scope, architectural boundaries, and `v1.3` TSV schema specification.
  - **Private Vault (`audhd-psycholinguistics-lrl-vault`):** Restricted storage for working `.tsv` files, raw logs, and sensitive/contextual notes.

---

## 2. Core TSV Schemas (`v1.3`, UTF-8, Tab-Delimited, Blank for Missing/Unknown)

### A. `data/cognitive_events.tsv` (9 Columns)
1. `Index` (`cXXXXX_eXX`)
2. `Sylhex_Ref_ID` (`lXXXXX_vXX` / `sXXXXX_vXX` / blank)
3. `Source_Type` (`self_log`, `reddit`, `discord`, `other`)
4. `Setting_Context` (`Intl_Study_Work`, `Intl_Daily_Social`, `Home_Family_Kin`, `Home_Community_Work_Edu`, `Remote_Digital`, `Other`)
5. `Language_Code` (`syl`, `bn`, `en`, `ru`, `multilingual`)
6. `Physio_Cognitive_State` (`Baseline`, `Fatigue_Flare`, `Illness_Flare`, `Post_Exertion_Crash`, `Hyperfocus_Window`)
7. `Trigger_Stimulus` (concise context/stimulus or blank)
8. `Observed_Behavior` (observed linguistic/behavioral outcome or blank)
9. `Linguistic_Domain` (`Phonology`, `Morphology`, `Syntax`, `Lexicon`, `Pragmatics`, `Production`, `Comprehension`)

### B. `data/narrative_stylometry.tsv` (8 Columns)
1. `Index` (`nXXXXX_vXX`)
2. `Sylhex_Ref_ID` (`lXXXXX_vXX` / `sXXXXX_vXX` / blank)
3. `Source_Type` (`self_log`, `reddit`, `discord`, `other`)
4. `Setting_Context` (`Intl_Study_Work`, `Intl_Daily_Social`, `Home_Family_Kin`, `Home_Community_Work_Edu`, `Remote_Digital`, `Other`)
5. `Language` (`syl`, `bn`, `en`, `ru`)
6. `Text_Sample` (text segment or blank)
7. `Stylistic_Marker` (`Direct_Literal`, `Fragmented_Flow`, `Structured_Analytical`, `Code_Switched`, `Standard_Fluid`, `Other`)
8. `Domain_Code` (controlled domain code)

---

## 3. Epistemic Boundaries, Roadmap & Maintainer (`fahim-ling`)

- **Evidence Tiering:** Early-stage single-subject (`n=1`) observations support hypothesis generation, reflexive logging, and schema validation rather than broad statistical or clinical generalization.
- **Append-Only Evolution:** Future expansion (e.g., Reddit, Discord, or additional LRLs) appends columns at the end and increments schema versions without breaking existing column indices.
- **Staged Roadmap:** Phase 1 (Architecture & `v1.3` schema specification) → Phase 2 (Gradual private logging & validation) → Phase 3 (Evaluation of anonymized/approved public artifacts).
- **Maintainer:** **Fahim Ahmed** (`fahim-ling`) — LinkedIn: [https://www.linkedin.com/in/fahim-ahmed-41124332b](https://www.linkedin.com/in/fahim-ahmed-41124332b) (do not send unsolicited private or sensitive records via public channels).

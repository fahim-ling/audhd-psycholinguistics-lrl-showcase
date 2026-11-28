# AuDHD Psycholinguistics in a Low-Resource Language: Cognitive Processing, Tonogenesis, and Multilingual Alignment in Sylheti (`syl`)

**Dataset Title:** AuDHD Psycholinguistics & Low-Resource Multilingualism Corpus (`syl-bn-en-ru`)  
**Repository Slug:** `audhd-psycholinguistics-lrl`

> **Research Stage & Privacy Notice:** This repository is the public showcase for **`audhd-psycholinguistics-lrl`**. Raw observations, sensitive context, and full working datasets are kept strictly in a separate private vault and are not published here.

**`audhd-psycholinguistics-lrl`** investigates the intersection of **Autism & ADHD (AuDHD)** neurodivergence, **psycholinguistics**, **stylometry**, and **low-resource languages (LRLs)**—anchored in Sylheti (`syl`), Bangla (`bn`), English (`en`), and Russian (`ru`) (`multilingual` where mixed), with planned append-only extensibility for additional LRLs and external/community sources under explicit provenance and privacy controls.

---

## 1. Architecture, One-Way Boundary & Repository Roles

- **One-Way Read-Only Boundary:** May optionally link records to an external base corpus via structured reference IDs (`lXXXXX_vXX` / `sXXXXX_vXX`) or leave the reference cell blank; external canonical datasets, schemas, and quality scores are never modified or polluted by exploratory logs.
- **Repository Separation:**
  - **Public Showcase (`audhd-psycholinguistics-lrl-showcase`):** Public project scope, architectural boundaries, and `v1.3` TSV schema specification.
  - **Private Vault (`audhd-psycholinguistics-lrl-vault`):** Private storage for working `.tsv` files, raw logs, and sensitive/contextual notes.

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
- **Maintainer:** **Fahim Ahmed** (`fahim-ling`) — LinkedIn: [https://www.linkedin.com/in/fahim-ahmed-41124332b](https://www.linkedin.com/in/fahim-ahmed-41124332b)

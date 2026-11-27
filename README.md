# AuDHD Research Lab — `audhd-psycholinguistics-lrl` (Showcase)

> **Research Stage & Data Governance:** This repository serves as the public showcase for **AuDHD Research Lab** (`audhd-psycholinguistics-lrl`), an independent research module operating under the broader **SYLHEX Research** umbrella. Because early-stage work relies on single-subject (`n=1`) autoethnographic observations and personal/sensitive context that may carry privacy risks, **raw logs and full datasets are not published here** and remain in a separate private vault (`audhd-psycholinguistics-lrl-vault`). Public dataset releases or broader multi-source expansions are staged for later milestones once privacy and security criteria are met.

**`audhd-psycholinguistics-lrl`** (**AuDHD Research Lab**) investigates the intersection of **Autism & ADHD (AuDHD)** neurodivergence, **psycholinguistics**, **stylometry**, and **low-resource languages (LRLs)**—initially centered on Sylheti (`syl`), Bangla (`bn`), English (`en`), and Russian (`ru`), with planned extensibility for additional LRLs and community/multi-source contributions under explicit provenance and privacy controls.

---

## 1. Relationship to `SYLHEX Research` & Data Boundaries

- **Research Umbrella & Module:** Operates within the **SYLHEX Research** research umbrella as a dedicated module (**`AuDHD Research Lab`** / `audhd-psycholinguistics-lrl`).
- **One-Way Read-Only Data Boundary:** May reference `SYLHEX Research` (`syl-bn-en-ru-de`) items via structured IDs (`lXXXXX_vXX` / `sXXXXX_vXX` or empty `\t\t`) while keeping canonical `SYLHEX` datasets, schemas, and quality scores untouched by exploratory cognitive logs.
- **Repository Roles:**
  - **Showcase (`audhd-psycholinguistics-lrl-showcase`):** Public scope, schema architecture, data boundaries, and research vision.
  - **Private Vault (`audhd-psycholinguistics-lrl-vault`):** Restricted storage for working `.tsv` files, raw logs, and notes during staged development.

---

## 2. Core TSV Schema Design (v1.0, UTF-8, `\t\t` for Missing/Unknown)

- **`cognitive_events.tsv` (8 columns):** `Index`, `Sylhex_Ref_ID`, `Source_Type`, `Target_Language`, `Trigger_Stimulus`, `Observed_Behavior`, `Linguistic_Domain`, `Cognitive_Factor_Tag`
- **`narrative_stylometry.tsv` (8 columns):** `Index`, `Sylhex_Ref_ID`, `Source_Type`, `Language`, `Text_Sample`, `Stylistic_Marker`, `Domain`, `Register`

---

## 3. Staged Roadmap, License & Contact (`fahim-ling`)

- **Phase 1 (Current):** Architecture, `SYLHEX Research` data boundaries, and TSV schema specification.
- **Phase 2 (Staged / Scaling):** Gradual internal logging, human-in-the-loop validation, and expanded research capacity as hardware/tooling workflows scale.
- **Phase 3 (Future):** Evaluation of public `audhd-psycholinguistics-lrl` release, anonymized/approved samples, and licensing updates once security and privacy guarantees are in place.
- **License:** Restrictive initial license (`All Rights Reserved` or `CC BY-NC-ND 4.0` for showcase documentation; no raw personal data published), subject to revision at future milestones.
- **Researcher & Contact:** Maintained by **Fahim Ahmed** (`fahim-ling`) — LinkedIn: [https://www.linkedin.com/in/fahim-ahmed-41124332b](https://www.linkedin.com/in/fahim-ahmed-41124332b) (please do not send unsolicited private/sensitive medical or personal records via public channels).

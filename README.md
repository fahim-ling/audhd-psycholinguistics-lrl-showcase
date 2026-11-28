# AuDHD Psycholinguistics in a Low-Resource Language: Cognitive Processing, Tonogenesis, and Multilingual Alignment in Sylheti (`syl`)

**Principal Investigator:** **Fahim Ahmed** (*Ahmed, Fahim* · [`fahim-ling`](https://github.com/fahim-ling))  
**Project Slug:** `audhd-psycholinguistics-lrl` *(Public Research Showcase)*  
**Current Schema Standard:** `v1.4`  
**Status:** Long-Term Foundational Research Program *(Phase 1: Schema Validation & Longitudinal `n=1` Baseline)*

> [!NOTE]
> **Privacy, Scope & Research Horizon:** This repository is the **public showcase** for **`audhd-psycholinguistics-lrl`** led by **Fahim Ahmed (`fahim-ling`)**. It presents the research scope, methodological framework, high-level `v1.4` data architecture, and collaboration pathways. Raw personal observations, sensitive physiological/contextual notes, and full working datasets are kept strictly in private storage and are never published here.

---

## 1. Why This Research Exists

Most psycholinguistic and NLP research centers on **neurotypical speakers** of **high-resource languages** (primarily English). Almost no empirical or computational work examines how an **AuDHD (Autism + ADHD)** brain processes, switches between, and produces language when anchored in a **tonal, low-resource language (LRL)** such as **Sylheti (`syl`)**.

**`audhd-psycholinguistics-lrl`** bridges three underrepresented domains:
- **Neurodivergent Cognition (AuDHD):** How attentional shifts (hyperfocus, executive freeze), sensory load, and physiological flares affect real-time language processing.
- **Psycholinguistics & Stylometry:** How comprehension, spoken/written production, pragmatic framing, and stylistic flow diverge across cognitive states.
- **Low-Resource Multilingualism & Tonogenesis:** How tonal phonology, script variation, and code-switching behave across Sylheti (`syl`), Bangla (`bn`), English (`en`), and Russian (`ru`).

---

## 2. Methodological Rigor & Proficiency Control

### A. Autoethnography & First-Person Cognitive Methodology
This project adopts **Autoethnography** and **First-Person Cognitive Methodology** for its foundational phase—treating lived neurodivergent experience as structured, timestamped empirical data rather than anecdotal commentary. AI-assisted tooling is used strictly for structural organization, schema consistency, and literature synthesis, while all primary observations and analytical validations remain human-authored.

### B. Multilingual Proficiency Baseline (CEFR) & Confounder Control
To avoid mistaking low L2/L3 proficiency for neurodivergent or physiological load, analyses are anchored to an explicit baseline:

| Language | ISO 639 | Baseline Proficiency (CEFR) | Analytical Role |
| :--- | :--- | :--- | :--- |
| **Sylheti** | `syl` | **Native (`C1`)** | Primary LRL & tonogenesis anchor |
| **Bangla** | `bn` | **Native / Near-Native (`C1`)** | High-resource sibling & contact language |
| **English** | `en` | **Academic / Working (`B2`)** | International academic & digital medium |
| **Russian** | `ru` | **Immersion-Context L3 (`B1`)** | Daily environment (2+ years residence) |

**Within-Language Baseline Comparison:** Rather than comparing `ru` (`B1`) raw fluency directly against `syl` (`C1`), analyses compare **`Baseline` states within each language** against **`Fatigue_Flare`, `Illness_Flare`, or `Post_Exertion_Crash` states in that same language**. This isolates state-driven cognitive suppression (for example, intact mental recall paired with sudden spoken retrieval blocks) from static proficiency limits.

---

## 3. High-Level `v1.4` Data Architecture

The corpus is organized around two UTF-8, tab-delimited (`.tsv`) relational tables with append-only versioning and strict missing-value discipline (empty cells for unverified fields; no fabricated data):

| Table | Focus | Core Analytical Dimensions |
| :--- | :--- | :--- |
| **`cognitive_events.tsv`** | Event-level processing | Timestamp, anonymized `Participant_ID`, context, domain, `Language_Code` (singletons & code-switched pairs), `Physio_Cognitive_State` (`Primary;Secondary`), separated `Linguistic_Level` & `Processing_Modality`, trigger, and observed behavior |
| **`narrative_stylometry.tsv`** | Text & stylistic shifts | Timestamp, anonymized `Participant_ID`, linked event ID, context, domain, `Language_Code`, `Script_Notation` (including Syloti Nagri, Bangla, Scientific Roman, Cyrillic, IPA), `Stylistic_Marker`, and text sample |

- **External Corpus Linking:** Records may optionally carry read-only reference IDs (`lXXXXX_vXX` / `sXXXXX_vXX`) pointing to canonical parallel lexicon/sentence entries without modifying external datasets.

### Illustrative Anonymized Demo Rows (`v1.4` Structure)

```text
# cognitive_events.tsv (excerpt — key analytical columns)
c00001_e01 | 2026-11-27T11:20:00Z | P01_self | self_log | Intl_Study_Work | Education_Science | en | Fatigue_Flare;Executive_Freeze | Lexicon | Production | Oral recall under time pressure | Plot clear mentally; sudden spoken retrieval block

# narrative_stylometry.tsv (excerpt — key analytical columns)
n00001_v01 | 2026-11-27T11:25:00Z | P01_self | c00001_e01 | self_log | Intl_Study_Work | Education_Science | en | Latin_Standard | Fragmented_Flow | The story was clear in mind, yet spoken words stalled mid-sentence.

### License
- **Documentation, Framework & `v1.4` Schema:** Licensed under **CC BY-NC 4.0** *(Attribution–NonCommercial; please credit **Fahim Ahmed / `fahim-ling`** when referencing or adapting)*.
- **Raw Research Data & Private Logs:** **All Rights Reserved** *(strictly private; not published in this repository)*.

# AuDHD Psycholinguistics in a Low-Resource Language: Cognitive Processing, Tonogenesis, and Multilingual Alignment in Sylheti (`syl`)

**Researcher:** **Fahim Ahmed** (*Ahmed, Fahim* · [`fahim-ling`](https://github.com/fahim-ling))  
**Live Showcase:** [https://fahim-ling.github.io/audhd-psycholinguistics-lrl-showcase/](https://fahim-ling.github.io/audhd-psycholinguistics-lrl-showcase/)  
**Main Research Portal:** [https://fahim-ling.github.io/](https://fahim-ling.github.io/)  
**Project Slug:** `audhd-psycholinguistics-lrl` *(Public Research Showcase)*  
**Current Schema Standard:** `v1.4` *(Canonical Specification in Private Core Repository `audhd-psycholinguistics-lrl`)*  
**Status:** Long-Term Foundational Research Program *(Phase 1: Schema Validation & Exploratory `n=1` Baseline)*

> [!NOTE]
> **Privacy, Scope & Research Horizon:** This repository is the **public showcase** for **`audhd-psycholinguistics-lrl`** led by **Fahim Ahmed (`fahim-ling`)**. It presents the research scope, methodological framework, `v1.4` data architecture, serialization rules, and collaboration pathways. The canonical `v1.4` specification lives in the private core repository (`audhd-psycholinguistics-lrl`, Single Source of Truth), while sensitive physiological/contextual logs, participant mappings, and full working datasets remain strictly private and are never published here.

---

## 1. Scope, Language Profile & Repository Architecture

### A. Core Research Focus
Most psycholinguistic and NLP research centers on **neurotypical speakers** of **high-resource languages** (primarily English). Almost no empirical or computational work examines how **AuDHD (Autism + ADHD)** cognitive processing interacts with multilingual switching and language production when anchored in a **tonal, low-resource language (LRL)** such as **Sylheti (`syl`)**.

**`audhd-psycholinguistics-lrl`** investigates the intersection of **Autism & ADHD (AuDHD)** neurodivergence, **psycholinguistics**, **stylometry**, and **low-resource languages (LRLs)**—anchored in Sylheti (`syl`), Bangla (`bn`), English (`en`), and Russian (`ru`). Using an **Exploratory Single-Case (`n=1`) Pilot Methodology**, it examines how neurodivergent cognitive and physiological states (e.g., hyperfocus, sensory overload, fatigue flares, post-exertion crashes, executive freeze) interact with multilingual processing, code-switching, and Sylheti tonogenesis.

### B. Multilingual Proficiency Baseline & Confounder Control
To avoid mistaking low L2/L3 proficiency for neurodivergent or physiological load, analyses are anchored to an explicit language proficiency baseline:

| Language | ISO 639 | Baseline Proficiency | Analytical Role |
| :--- | :--- | :--- | :--- |
| **Sylheti** | `syl` | **Native (`L1`)** | Primary LRL & tonogenesis anchor |
| **Bangla** | `bn` | **Native / Near-Native (`L1`)** | High-resource sibling & contact language |
| **English** | `en` | **Academic / Working (`CEFR B2`)** | International academic & digital medium |
| **Russian** | `ru` | **Immersion-Context L3 (`CEFR B1`)** | Daily environment (2+ years residence) |

**Within-Language Baseline Comparison:** Rather than comparing `ru` (`CEFR B1`) or `en` (`CEFR B2`) raw fluency directly against `syl`/`bn` (`L1`), analyses contrast **`Baseline` states within each language** against **`Fatigue_Flare`, `Illness_Flare`, or `Post_Exertion_Crash` states in that same language**. This isolates cognitive and physiological suppression (such as intact mental recall paired with sudden spoken retrieval blocks) from static L2/L3 proficiency limits.

### C. Three-Repository Separation & `SYLHEX Research` Boundary
To prevent **document drift**, the private core repository **`audhd-psycholinguistics-lrl`** serves as the sole **Single Source of Truth (SSOT)** for the `v1.4` schema specification:

| Repository | Visibility | Role |
| :--- | :--- | :--- |
| **`audhd-psycholinguistics-lrl`** | Private *(Core SSOT)* | Canonical `v1.4` `.tsv` datasets, full schema specification, analytical findings, and confidential research logs |
| **`audhd-psycholinguistics-lrl-vault`** | Private *(App Backup)* | Automated metadata and snapshot backups from `SYLHEX Research` (**AuDHD Research Lab**) |
| **`audhd-psycholinguistics-lrl-showcase`** | Public *(Searchable)* | Public project overview, methodology, `v1.4` schema reference, sample demo rows, and collaboration guidelines |

- **One-Way Read-Only Boundary with `SYLHEX Research`:** Records may reference canonical items from the **[5-Way Sylheti Parallel Corpus](https://huggingface.co/datasets/fahim-ling/Sylheti-Bangla-English-Russian-German-Parallel-Corpus-for-NLP)** via `Sylhex_Ref_ID` (`lXXXXX_vXX` / `sXXXXX_vXX`) or remain empty. Canonical `SYLHEX` datasets, schemas, and quality scores are never modified or polluted by exploratory logs. Tonogenesis and Romanization standards are inherited directly from `SYLHEX Research` (*Scientific Romanization & Tonogenesis Guide*).

---

## 2. `v1.4` TSV Data Architecture & Serialization Rules

The corpus is organized around two UTF-8, tab-delimited (`.tsv`) relational tables with append-only versioning and strict missing-value discipline.

### Serialization & Field Tiers
- **Blank / Unverified Values:** Use an empty cell (`""` in JSON/TypeScript) for missing or unverified fields—never invent values.
- **Single-Line TSV Safety:** Keep free-text cells (`Trigger_Stimulus`, `Observed_Behavior`, `Text_Sample`) single-line with internal tabs normalized to spaces so TSV column alignment never breaks.
- **Multi-Value Ordering (`Primary;Secondary`):** When semicolon-separated (`;`) values co-occur, always place the primary state/level first (`Primary;Secondary`) so single-value queries can parse the first token cleanly.
- **Field Tiers:** `Auto` = populated automatically by `SYLHEX AuDHD Lab`; `Required` = core analytical fields; `Optional` = leave empty if unavailable or during high-fatigue logging.

### A. `data/cognitive_events.tsv` (14 Columns)

| # | Column | Tier | Allowed Values / Format |
| :--- | :--- | :--- | :--- |
| 1 | `Index` | `Auto` | Primary key (`cXXXXX_eXX`) |
| 2 | `Timestamp` | `Auto` | ISO-8601 (`YYYY-MM-DDTHH:MM:SSZ` or `YYYY-MM-DD`), or empty |
| 3 | `Participant_ID` | `Auto` | Defaults to `P01_self` (`n=1`) or anonymized external ID (`ext_XXX`) |
| 4 | `Sylhex_Ref_ID` | `Optional` | `lXXXXX_vXX` / `sXXXXX_vXX` (`;` separated if multiple), or empty |
| 5 | `Linked_Narrative_ID` | `Optional` | Foreign key to `narrative_stylometry.tsv` (`nXXXXX_vXX`, `;` if multiple), or empty |
| 6 | `Source_Type` | `Auto` | Defaults to `self_log` (`self_log`, `reddit`, `discord`, `other`) |
| 7 | `Setting_Context` | `Required` | `Intl_Study_Work`, `Intl_Daily_Social`, `Home_Family_Kin`, `Home_Community_Work_Edu`, `Remote_Digital`, `Other` |
| 8 | `Domain_Code` | `Optional` | `SYLHEX` 12 `OFFICIAL_DOMAINS`: `General`, `Daily_Life`, `Food_Hospitality`, `Nature_Environment`, `Travel_Geography`, `Culture_Folklore`, `Religion_Spirituality`, `Health_Medicine`, `Commerce_Economy`, `Education_Science`, `Governance_Law`, `Technology_Media`, or empty |
| 9 | `Language_Code` | `Required` | `syl`, `bn`, `en`, `ru`, `syl+bn`, `syl+en`, `syl+ru`, `bn+en`, `bn+ru`, `en+ru`, `multilingual` |
| 10 | `Physio_Cognitive_State` | `Required` | `Primary;Secondary` if co-occurring: `Baseline`, `Fatigue_Flare`, `Illness_Flare`, `Post_Exertion_Crash`, `Hyperfocus_Window`, `Sensory_Overload`, `Executive_Freeze` |
| 11 | `Linguistic_Level` | `Required` | `Primary;Secondary` if co-occurring: `Phonology_Tone`, `Morphology`, `Syntax`, `Lexicon`, `Pragmatics`, `Orthography_Script`, `Multimodal` |
| 12 | `Processing_Modality` | `Required` | `Comprehension`, `Production`, `Translation_Switching`, `Metalinguistic`, `Mixed` |
| 13 | `Trigger_Stimulus` | `Optional` | Concise context/stimulus, or empty |
| 14 | `Observed_Behavior` | `Optional` | Observed linguistic/behavioral outcome, or empty |

### B. `data/narrative_stylometry.tsv` (12 Columns)

| # | Column | Tier | Allowed Values / Format |
| :--- | :--- | :--- | :--- |
| 1 | `Index` | `Auto` | Primary key (`nXXXXX_vXX`) |
| 2 | `Timestamp` | `Auto` | ISO-8601 (`YYYY-MM-DDTHH:MM:SSZ` or `YYYY-MM-DD`), or empty |
| 3 | `Participant_ID` | `Auto` | Defaults to `P01_self` or `ext_XXX` |
| 4 | `Sylhex_Ref_ID` | `Optional` | `lXXXXX_vXX` / `sXXXXX_vXX` (`;` separated if multiple), or empty |
| 5 | `Linked_Event_ID` | `Optional` | Foreign key to `cognitive_events.tsv` (`cXXXXX_eXX`, `;` if multiple), or empty |
| 6 | `Source_Type` | `Auto` | Defaults to `self_log` (`self_log`, `reddit`, `discord`, `other`) |
| 7 | `Setting_Context` | `Required` | `Intl_Study_Work`, `Intl_Daily_Social`, `Home_Family_Kin`, `Home_Community_Work_Edu`, `Remote_Digital`, `Other` |
| 8 | `Domain_Code` | `Optional` | `SYLHEX` 12 `OFFICIAL_DOMAINS` (same closed set as Table A), or empty |
| 9 | `Language_Code` | `Required` | `syl`, `bn`, `en`, `ru`, `syl+bn`, `syl+en`, `syl+ru`, `bn+en`, `bn+ru`, `en+ru`, `multilingual` |
| 10 | `Script_Notation` | `Optional` | `Syloti_Nagri`, `Bangla_Script`, `Scientific_Roman`, `Latin_Standard`, `Cyrillic`, `IPA`, `Mixed_Script`, or empty |
| 11 | `Stylistic_Marker` | `Required` | `Direct_Literal`, `Fragmented_Flow`, `Structured_Analytical`, `Code_Switched`, `Standard_Fluid`, `Other` |
| 12 | `Text_Sample` | `Optional` | Text segment, or empty |

### Illustrative Anonymized Demo Rows (`v1.4` Structure)

```text
# cognitive_events.tsv (illustrative anonymized demo row — 14 columns)
c00001_e01 | 2026-11-27T11:20:00Z | P01_self |  | n00001_v01 | self_log | Intl_Study_Work | Education_Science | en | Fatigue_Flare;Executive_Freeze | Lexicon | Production | Oral recall under time pressure | Plot clear mentally; sudden spoken retrieval block

# narrative_stylometry.tsv (illustrative anonymized demo row — 12 columns)
n00001_v01 | 2026-11-27T11:25:00Z | P01_self |  | c00001_e01 | self_log | Intl_Study_Work | Education_Science | en | Latin_Standard | Fragmented_Flow | The story was clear in mind, yet spoken words stalled mid-sentence.
```

---

## 3. Epistemic Boundaries, Future Contributions & License

- **Single-Case Pilot & Epistemic Scope:** Exploratory (`n=1`) observations support hypothesis generation and schema validation rather than broad statistical or clinical generalization. Primary observations, analytical framing, and methodological validations remain human-authored.
- **Future External Contributions & Collaboration:** If mutual research interest or institutional/academic collaboration arises in later stages, the framework may expand into broader multi-case studies. Language scope spans both low-resource and higher-resource languages (such as `syl`, `bn`, `en`, `ru`, `de`, or other relevant language pairs), including contexts involving studying abroad or navigating international academic and daily environments (`Intl_Study_Work`, `Intl_Daily_Social`). External or community (`reddit`, `discord`, `other`) contributions use anonymized `ext_XXX` identifiers, `Source_Type` tracking, explicit consent where applicable, and strict privacy boundaries (`Participant_ID` mappings remain private). Researchers and multilingual contributors interested in neurodivergent psycholinguistics, cognitive stylometry, and low-resource language documentation are welcome to engage, without imposing rigid exclusion rules on broader academic or institutional collaborators.
- **Append-Only Evolution:** Future schema expansions append new columns at the end and increment schema versions without breaking existing column indices.

- **Maintainer:** **Fahim Ahmed** (`fahim-ling`) — [Research Portal](https://fahim-ling.github.io/) · [GitHub](https://github.com/fahim-ling) · [Hugging Face](https://huggingface.co/fahim-ling) · [LinkedIn](https://www.linkedin.com/in/fahim-ahmed-41124332b) · [Reddit](https://www.reddit.com/user/Hot_Caterpillar7343/)

### License
- **Documentation, Framework & `v1.4` Schema:** Licensed under **[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)** *(Attribution–NonCommercial; please credit **Fahim Ahmed / `fahim-ling`** when referencing or adapting)*.
- **Raw Research Data & Private Logs:** **All Rights Reserved** *(strictly private; not published in this repository)*.

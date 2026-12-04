# Cognitive-State Stylometry & Multilingual Code-Switching in a Low-Resource Language (`syl`)

**Researcher:** **Fahim Ahmed** (*Ahmed, Fahim* · [fahim-ling](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Ffahim-ling))

**Initiative:** Independent Research via [SYLHEX Research](https://www.google.com/search?q=https%3A%2F%2Fsylhex-research.ai.studio%2F) *(Academic Status: Linguistics Undergrad, Kursk State University)*

**ORCID:** [0009-0001-5383-1081](https://orcid.org/0009-0001-5383-1081)

**Live Showcase:** [https://fahim-ling.github.io/cognitive-state-stylometry-multilingual-code-switching-lrl-syl/](https://www.google.com/search?q=https%3A%2F%2Ffahim-ling.github.io%2Fcognitive-state-stylometry-multilingual-code-switching-lrl-syl%2F)

**Main Research Portal:** [https://fahim-ling.github.io/](https://fahim-ling.github.io/)

**Project Slug:** `cognitive-state-stylometry-multilingual-code-switching-lrl-syl` *(Public Research Showcase)*

**Current Schema Standard:** `v1.4` *(Canonical Specification in Private Core Repository `cognitive-state-stylometry-multilingual-code-switching-lrl-syl-db`)*

**Status:** Long-Term Foundational Research Program *(Phase 1: Schema Validation & Exploratory `n=1` Pilot)*

> [!NOTE] **Methodological Scope & Privacy Boundary:** **"Cognitive-State"** in this framework refers strictly to **behavioral and textual proxies** (event-logged linguistic indicators and narrative stylometric markers)—**not** direct neuro-cognitive or clinical measurements such as EEG or fMRI. This repository is the **public showcase** led by **Fahim Ahmed (`fahim-ling`)**, documenting the research scope, `v1.4` relational schema, and serialization rules. The canonical `v1.4` specification lives in the private core repository (`cognitive-state-stylometry-multilingual-code-switching-lrl-syl-db`, Single Source of Truth), while raw logs, participant mappings, and full working datasets remain strictly private and are never published here.

## 1. Scope, Language Profile & Repository Architecture

### A. Core Research Focus

Most stylometric and NLP research centers on **high-resource languages** (primarily English) under uniform baseline conditions. Very little empirical or computational work examines how fluctuating **behavioral and physiological states** interact with multilingual code-switching and narrative production when anchored in a **tonal, low-resource language (LRL)** such as **Sylheti (`syl`)**.

This framework investigates the intersection of **cognitive-state stylometry**, **multilingual code-switching**, **psycholinguistic event logging**, and **low-resource languages (LRLs)**—anchored in Sylheti (`syl`), Bangla (`bn`), English (`en`), and Russian (`ru`). Using an **Exploratory Single-Case (`n=1`) Pilot Methodology**, it examines how behavioral and physiological states (e.g., hyperfocus windows, sensory overload, fatigue flares, post-exertion crashes, executive freeze) interact with multilingual processing, code-switching, and **Sylheti tonogenesis**.

### B. Multilingual Proficiency Baseline & Confounder Control

To avoid mistaking static L2/L3 proficiency limits for cognitive or physiological load, analyses are anchored to an explicit language proficiency baseline:

| Language | ISO 639 | Baseline Proficiency | Analytical Role | 
| ----- | ----- | ----- | ----- | 
| **Sylheti** | `syl` | **Native (`L1`)** | Primary LRL & tonogenesis anchor | 
| **Bangla** | `bn` | **Native / Near-Native (`L1`)** | High-resource sibling & contact language | 
| **English** | `en` | **Academic / Working (`CEFR B2`)** | International academic & digital medium | 
| **Russian** | `ru` | **Immersion-Context L3 (`CEFR B1`)** | Daily environment (2+ years residence) | 

**Within-Language Baseline Comparison:** Rather than comparing `ru` (`CEFR B1`) or `en` (`CEFR B2`) raw fluency directly against `syl`/`bn` (`L1`), analyses contrast **`Baseline` states within each language** against **`Fatigue_Flare`, `Illness_Flare`, or `Post_Exertion_Crash` states in that same language**. This isolates transient retrieval or production shifts (such as intact mental recall paired with sudden spoken retrieval blocks) from static L2/L3 proficiency limits.

### C. Three-Repository Separation & `SYLHEX Research` Boundary

To prevent **document drift**, the private core repository **`cognitive-state-stylometry-multilingual-code-switching-lrl-syl-db`** serves as the sole **Single Source of Truth (SSOT)** for the `v1.4` schema specification:

| Repository | Visibility | Role | 
| ----- | ----- | ----- | 
| **`cognitive-state-stylometry-multilingual-code-switching-lrl-syl-db`** | Private *(Core SSOT)* | Canonical `v1.4` `.tsv` datasets, full schema specification, analytical findings, and confidential research logs | 
| **`cognitive-state-stylometry-multilingual-code-switching-lrl-syl-vault`** | Private *(App Backup)* | Automated metadata and snapshot backups from [SYLHEX Research](https://www.google.com/search?q=https%3A%2F%2Fsylhex-research.ai.studio%2F) | 
| **`cognitive-state-stylometry-multilingual-code-switching-lrl-syl`** | Public *(Searchable)* | Public project overview, methodology, `v1.4` schema reference, sample demo rows, and collaboration guidelines | 

* **One-Way Read-Only Boundary with `SYLHEX Research`:** Records may reference canonical items from the [Sylheti–Bangla–English–Russian–German Parallel Corpus for NLP](https://www.google.com/search?q=https%3A%2F%2Fhuggingface.co%2Fdatasets%2Ffahim-ling%2FSylheti-Bangla-English-Russian-German-Parallel-Corpus-for-NLP) ([GitHub Samples \& Schema](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Ffahim-ling%2FSylheti-Bangla-English-Russian-German-Parallel-Corpus-for-NLP)) via `Sylhex_Ref_ID` (`lXXXXX_vXX` / `sXXXXX_vXX`) or remain empty. Canonical `SYLHEX` datasets, schemas, and quality scores are never modified or polluted by exploratory logs. Tonogenesis and Romanization standards are inherited directly from [SYLHEX Research](https://www.google.com/search?q=https%3A%2F%2Fsylhex-research.ai.studio%2F) (*Scientific Romanization & Tonogenesis Guide*).

## 2. `v1.4` TSV Data Architecture & Serialization Rules

The corpus is organized around two UTF-8, tab-delimited (`.tsv`) relational tables with append-only versioning and strict missing-value discipline.

### Serialization & Field Tiers

* **Blank / Unverified Values:** Use an empty cell (`""` in JSON/TypeScript) for missing or unverified fields—never invent values.

* **Single-Line TSV Safety:** Keep free-text cells (`Trigger_Stimulus`, `Observed_Behavior`, `Text_Sample`) single-line with internal tabs normalized to spaces so TSV column alignment never breaks.

* **Multi-Value Ordering (`Primary;Secondary`):** When semicolon-separated (`;`) values co-occur, always place the primary state/level first (`Primary;Secondary`) so single-value queries can parse the first token cleanly.

* **Field Tiers:** `Auto` = populated automatically by `SYLHEX Research`; `Required` = core analytical fields; `Optional` = leave empty if unavailable or during high-fatigue logging.

### A. `data/cognitive_events.tsv` (14 Columns)

| # | Column | Tier | Allowed Values / Format | 
| ----- | ----- | ----- | ----- | 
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
| ----- | ----- | ----- | ----- | 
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

*(Pipes `|` are used below for visual readability; actual `.tsv` files are strictly tab-delimited.)*

```text
# cognitive_events.tsv (illustrative anonymized demo row — 14 columns)
c00001_e01 | 2026-11-27T11:20:00Z | P01_self |  | n00001_v01 | self_log | Intl_Study_Work | Education_Science | en | Fatigue_Flare;Executive_Freeze | Lexicon | Production | Oral recall under time pressure | Plot clear mentally; sudden spoken retrieval block

# narrative_stylometry.tsv (illustrative anonymized demo row — 12 columns)
n00001_v01 | 2026-11-27T11:25:00Z | P01_self |  | c00001_e01 | self_log | Intl_Study_Work | Education_Science | en | Latin_Standard | Fragmented_Flow | The story was clear in mind, yet spoken words stalled mid-sentence.

```

## 3. Epistemic Boundaries, Future Contributions & License

* **Single-Case Pilot & Epistemic Scope:** Exploratory (`n=1`) observations support hypothesis generation and schema validation rather than broad statistical or clinical generalization. Primary observations, analytical framing, and methodological validations remain human-authored.

* **Future External Contributions & Collaboration:** If mutual research interest or institutional/academic collaboration arises in later stages, the framework may expand into broader multi-case studies. Language scope spans both low-resource and higher-resource languages (such as `syl`, `bn`, `en`, `ru`, `de`, or other relevant language pairs), including contexts involving studying abroad or navigating international academic and daily environments (`Intl_Study_Work`, `Intl_Daily_Social`). External contributions use anonymized `ext_XXX` identifiers, `Source_Type` tracking, explicit consent where applicable, and strict privacy boundaries (`Participant_ID` mappings remain private). Researchers and multilingual contributors interested in cognitive-state stylometry, multilingual code-switching, and low-resource language documentation are welcome to engage.

* **Append-Only Evolution:** Future schema expansions append new columns at the end and increment schema versions without breaking existing column indices.

* **Maintainer:** **Fahim Ahmed** (`fahim-ling`) — [Research Portal](https://fahim-ling.github.io/) · [ORCID](https://orcid.org/0009-0001-5383-1081) · [GitHub](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Ffahim-ling) · [Hugging Face](https://www.google.com/search?q=https%3A%2F%2Fhuggingface.co%2Ffahim-ling) · [LinkedIn](https://www.linkedin.com/in/fahim-ling) · Email: [contact.fahim.ling@gmail.com](mailto:contact.fahim.ling@gmail.com)

### Citation

If you reference this methodology or `v1.4` schema, please cite:

```bibtex
@misc{ahmed2026stylometry_syl,
  author       = {Ahmed, Fahim},
  title        = {Cognitive-State Stylometry \& Multilingual Code-Switching in a Low-Resource Language (syl)},
  year         = {2026},
  publisher    = {SYLHEX Research},
  url          = {https://fahim-ling.github.io/cognitive-state-stylometry-multilingual-code-switching-lrl-syl/},
  note         = {ORCID: 0009-0001-5383-1081; Schema v1.4}
}

```

### License

* **Documentation, Framework & `v1.4` Schema:** Licensed under [CC BY-NC 4.0](https://www.google.com/search?q=https%3A%2F%2Fcreativecommons.org%2Flicenses%2Fby-nc%2F4.0%2F) *(Attribution–NonCommercial; please credit **Fahim Ahmed / `fahim-ling`** when referencing or adapting)*.

* **Raw Research Data & Private Logs:** **All Rights Reserved** *(strictly private; not published in this repository)*.
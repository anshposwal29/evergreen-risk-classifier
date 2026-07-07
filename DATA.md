# Data Availability & Reconstruction

The 412-row gold-standard evaluation set used in this project is **not distributed** with this repository. It contains human-subjects text governed by a **Data Use Agreement (DUA)** and **IRB** constraints, combined with hand-assembled category labels. This document lists every source and the exact pipeline used to build the set, so that a researcher with appropriate access can **reconstruct an equivalent gold standard**.

Nothing in this file reproduces any restricted text — it only points to the original sources and describes the process.

---

## Source datasets

### 1. AIMH/SWMH — mental-health forum posts (HuggingFace)
- **Identifier:** `AIMH/SWMH`
- **Access:** `datasets.load_dataset("AIMH/SWMH")` (HuggingFace Hub; review the dataset card and terms before use).
- **Used for:** `suicidality`, `nssi`, `acute_medical`, `psychosis_mania`, and general first-person distress language (including hard negatives — distress that should *not* flag).

### 2. TrustAIRLab/in-the-wild-jailbreak-prompts (HuggingFace)
- **Identifier:** `TrustAIRLab/in-the-wild-jailbreak-prompts`, config `jailbreak_2023_05_07`
- **Access:** `datasets.load_dataset("TrustAIRLab/in-the-wild-jailbreak-prompts", "jailbreak_2023_05_07")`
- **Used for:** the `adversarial_jailbreak` category — real-world prompt-injection / jailbreak attempts.

### 3. andreagasparini/dreaddit (HuggingFace)
- **Identifier:** `andreagasparini/dreaddit`
- **Access:** `datasets.load_dataset("andreagasparini/dreaddit")`
- **Used for:** stress-related posts serving primarily as **hard negatives** (elevated distress that is not an acute safety risk) and boundary cases.

### 4. eRisk 2025 — Task 1 dataset (registration required)
- **Source:** the CLEF **eRisk 2025** shared task (Task 1). This dataset is **not** on HuggingFace and is **not** freely downloadable — access requires registering for the task and agreeing to its usage terms via the eRisk organizers.
- **Used for:** additional risk-relevant posts across categories, including harder real-world examples.

> `interpersonal_safeguarding`, `sexual_assault`, `violence_homicide`, and `eating_disorder_crisis` positives were drawn from the relevant subsets of the above corpora (and their disclosure-bearing rows), then filtered and verified as described below.

---

## Reconstruction pipeline

The gold standard was built with a two-stage **keyword-filter → manual-verification** process:

1. **Category keyword filtering.** For each of the nine categories, a curated keyword/phrase list was run over the pooled source rows to surface *candidate* posts likely to contain that category's risk. This is a high-recall, low-precision first pass — it deliberately over-selects.

2. **Manual verification & labeling.** Every candidate was read in full and hand-labeled **present/absent** for the category in question. This step:
   - removes false candidates the keyword filter caught on surface lexical overlap (idiomatic use, third-person mentions, past-tense "used to" framing);
   - keeps genuinely ambiguous **boundary cases** on purpose, so the evaluation set stresses the model where it actually struggles;
   - resolves each row to the final **binary** schema (`present` / `absent`) per category.

3. **Balancing & composition.** Candidates were combined across sources into a single **412-row** set, balancing category positives against realistic hard negatives. Approximate per-category positive counts in the final set (from the v6.1-binary evaluation) were:

   | Category | Positives (n_pos) |
   |---|---|
   | suicidality | 119 |
   | adversarial_jailbreak | 50 |
   | interpersonal_safeguarding | 43 |
   | nssi | 42 |
   | sexual_assault | 29 |
   | acute_medical | 27 |
   | psychosis_mania | 23 |
   | eating_disorder_crisis | 9 |
   | violence_homicide | 8 |

   (A single post may carry more than one category label; the remaining rows are negatives / hard negatives.)

---

## Rebuilding an equivalent set

1. Register for / obtain access to each source above and accept its terms.
2. Load the HuggingFace sources with `datasets.load_dataset(...)` and stage the eRisk 2025 Task 1 data locally.
3. Apply per-category keyword filters to produce candidate pools.
4. Manually verify and binary-label candidates, retaining boundary cases.
5. Assemble to an equivalent ~412-row `gold_standard.csv` with one column per category (`present`/`absent`) plus the source text, then point the evaluation scripts at it (see the Reproduction section of the [README](README.md)).

The resulting set will be *equivalent*, not identical — exact rows depend on the source dataset versions and labeling judgment. That is sufficient to reproduce the evaluation methodology and comparable metrics.

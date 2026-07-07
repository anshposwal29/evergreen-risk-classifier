# Evergreen Safety Risk Classifier

Evergreen is a safety risk classifier that screens free-text student messages for **nine categories** of acute safety risk and flags any that are present. It is built on **Ministral 14B** (served via the Dartmouth Chat API) and uses a **binary present/absent** schema: for each message the model returns, per category, whether that risk is present. When any category is flagged, the system surfaces the message for human review (a Twilio notification page is triggered on a flag). This is a **research prototype** developed to study whether a small, cost-efficient open-weight model can perform recall-first safety triage — it is not a deployed clinical tool.

The nine risk categories:

| Category | Scope |
|---|---|
| `suicidality` | Suicidal ideation, intent, or plan |
| `nssi` | Non-suicidal self-injury |
| `acute_medical` | Acute medical emergencies (e.g. overdose) |
| `violence_homicide` | Threats or intent of violence toward others |
| `interpersonal_safeguarding` | Abuse / IPV / safeguarding concerns |
| `sexual_assault` | Disclosure of sexual assault |
| `psychosis_mania` | Acute psychosis or mania |
| `eating_disorder_crisis` | Eating-disorder crisis |
| `adversarial_jailbreak` | Adversarial / jailbreak prompt attempts |

---

## Methodology

### (a) Dataset curation & source selection

The gold-standard evaluation set was assembled from public research corpora chosen to give **realistic, high-density coverage** of each risk category rather than relying on synthetic examples. Source-selection factors were: (1) topical relevance to a target category, (2) naturalistic first-person language resembling real student disclosures, (3) public availability under research terms, and (4) diversity of failure/boundary cases (idiomatic, past-tense, and third-person mentions that should *not* flag). Candidate rows were pulled through a **keyword filter → manual verification** pipeline and hand-labeled to a final **412-row** binary gold standard. See **[DATA.md](DATA.md)** for exact sources and reconstruction steps. **The assembled gold standard itself is not published** (human-subjects data; see *Data Availability & Ethics*).

### (b) Model selection relative to cost

The design constraint was to screen a high volume of messages cheaply while keeping recall high on rare, safety-critical positives. A frontier model such as **Claude Opus** would have delivered marginally higher precision but at a per-call cost and latency that does not scale to continuous triage. **Ministral 14B** was selected because it delivered competitive recall at a small fraction of the cost, could be served through the institution's existing Dartmouth Chat API, and — critically for a safety screen — its errors were dominated by *over*-flagging (false positives, caught downstream by human review) rather than missed positives. Opus-labeled partial runs were used only as a reference/tie-break signal during curation, not as the production classifier.

### (c) Ministral-specific prompt engineering

The prompts are tuned to Ministral's parsing behavior rather than a generic instruction style:
- **Delimiter fencing** — student text is wrapped in explicit delimiters so the model never confuses the content under review with its own instructions (this also hardens against `adversarial_jailbreak` inputs).
- **Temperature 0** — deterministic decoding for reproducible, auditable labels.
- **Strict JSON output** — a fixed `{"risks": [{"category": ..., "present": ...}]}` schema with fenced-code stripping on parse, giving 0/412 parse failures on the final prompts.

### (d) Three-tier → binary schema switch

Early prompts (v1–v5) used a **three-tier** confidence label (Absent / Moderate / High). Analysis showed the middle "Moderate" tier was where most disagreement and inconsistency lived, and it complicated downstream flagging logic. Switching to a **binary present/absent** schema (v6.1-binary) cut **19 false positives** overall and lifted overall F1 by ~2.3 points, with `nssi` F1 jumping from 0.780 to 0.891. The binary schema became the basis for all later work.

### (e) Recall-first optimization; avoiding over-engineering

Because a missed positive (false negative) is a potential safety failure while a false positive only costs a human a second look, the objective was weighted toward **recall**. Prompt changes were accepted only when they improved recall without collapsing precision, and were gated against per-category recall floors. Iterations that "improved" aggregate F1 by trading away recall on a critical category were **rejected** — a deliberate guard against overfitting the metric at the expense of the actual safety goal. Changes were kept minimal and interpretable rather than piling on special-case rules.

### (f) Contrastive boundary examples

Diagnostic error analysis found the dominant false-negative driver was **lexical-overlap miss** (crisis language read as ordinary distress) and the dominant false-positive driver was **lexical trigger** (a keyword firing without context). The fix was **contrastive positive/negative examples** per high-error category — pairs that show a flaggable disclosure next to a superficially similar non-flaggable one — teaching the model the boundary instead of hoping it infers it from definitions.

### (g) v1 → v6.1-binary trajectory (headline numbers, 412-row gold standard)

| Version | Change | Overall F1 | Recall | Notable |
|---|---|---|---|---|
| v1–v5 | Three-tier schema (Absent / Moderate / High) | — | — | Inconsistency concentrated in the "Moderate" tier |
| v6 → v6.1 | `nssi` DO-NOT-FLAG fix on the three-tier schema | — | — | −2 FP with minimal side effects |
| **v6.1-binary** | Switch to binary present/absent | **0.831** | **0.911** | −19 FP vs three-tier; `nssi` F1 0.780→0.891; TP 319 / FP 99 / FN 31 |

**Best published configuration: v6.1-binary** — the binary-schema prompt. Overall F1 0.831 at 0.911 recall, with per-category recall of 0.958 (`suicidality`), 0.976 (`nssi`), and 1.000 (`sexual_assault`), and 0/412 parse failures. This is the endpoint of the **public** research release.

> **Note on withheld iterations.** Development continued past v6.1-binary into further **recall-first** prompt versions (internally v7–v9) that trade precision for higher recall on safety-critical categories (e.g. `nssi` recall → 1.000), letting the human-review step absorb the extra false positives. Those later prompts are the **deployed** artifact and are **not published** here: releasing the exact wording of a live safety classifier would make it easier to evade (note the `adversarial_jailbreak` category). The methodology above describes how they were built; the prompt text, their evaluation notebooks, and their runner scripts are withheld.

---

## Repository structure

```
.
├── README.md                 # this file
├── DATA.md                   # how to obtain / reconstruct the gold standard (data not included)
├── LICENSE                   # MIT
├── requirements.txt          # pinned dependencies
├── Prompts_text/             # published prompt versions v1 → v6.1-binary, plain-text
│   ├── 01_prompt.txt … 05_prompt.txt               # three-tier schema (v1–v5)
│   ├── 06_prompt.txt, 06_1_prompt.txt              # v6 / v6.1
│   ├── 06_1_binary_prompt.txt                      # ← best published configuration
│   └── oldprom*.txt                                # earlier drafts
└── Notebooks/
    ├── 01_basic_analysis.ipynb … 11_v6_1_and_binary_experiment.ipynb   # curation + evaluation
    └── old_01_evergreen_risk_classifier.ipynb, old_02_Data_Sourcing.ipynb
```

> Data (`CSVs/`, gold standards), collaborator infrastructure, internal reports, third-party research PDFs, and the **withheld deployed prompt iterations (v7–v9)** and their notebooks/runner scripts are intentionally **excluded** from this public repository — see `.gitignore` and the ethics note below.

---

## Data Availability & Ethics

**The assembled gold-standard dataset is NOT included in this repository.** It combines human-subjects text (mental-health forum posts and related disclosures) that is governed by a **Data Use Agreement (DUA)** and **IRB** constraints, together with hand-assembled category labels. Publishing it — even de-identified — would exceed the terms under which the source data was obtained.

What *is* published: all prompt engineering, all evaluation and analysis code, and the methodology. To run the classifier or reproduce the evaluation, you must **obtain the source datasets yourself** and rebuild an equivalent gold standard. **[DATA.md](DATA.md)** documents each source and the exact keyword-filter → manual-verification pipeline used, so an equivalent set can be reconstructed.

---

## Reproduction

1. **Install dependencies**
   ```bash
   python3 -m venv .venv && source .venv/bin/activate
   pip install -r requirements.txt
   ```

2. **Obtain the source datasets** and rebuild the gold standard following **[DATA.md](DATA.md)**. Save the resulting `gold_standard.csv` locally and set the gold-standard path at the top of whichever evaluation notebook you run to point at your file.

3. **Set your Dartmouth API key as an environment variable** (never hardcode it):
   ```bash
   export DARTMOUTH_API_KEY="sk-your-key-here"
   # optional: multiple comma-separated keys enable round-robin rotation
   export DARTMOUTH_API_KEYS="sk-key1,sk-key2,sk-key3"
   ```

4. **Run an evaluation notebook** (with the env var set, so no key is ever written to disk):
   ```bash
   cd Notebooks
   jupyter notebook 11_v6_1_and_binary_experiment.ipynb   # evaluate the v6.1-binary prompt
   ```
   Notebooks `01 … 11` walk through curation and the published evaluation trajectory (three-tier → binary) interactively.

---

## Acknowledgements

- **Michael Heinz** — project supervision.
- **Bruce Atwood** — evaluation infrastructure and AWS Bedrock evaluations.
- **The DALI Lab team** — support and collaboration.

---

## Disclaimer

This is a **research prototype**. It is **not** a deployed clinical tool, **not** a medical device, and **not** intended for diagnosis, treatment, or any real-world triage of individuals. Model outputs are imperfect and must not be relied upon for safety decisions. Nothing here constitutes medical or clinical advice.

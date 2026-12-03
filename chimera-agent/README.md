# CHIMERA-agent: Multimodal Prostate Cancer Decision-Making Dataset

> **DRAFT.** The data is not yet uploaded. Items marked `TODO` are not final.

This page describes how the CHIMERA-agent dataset is organized on Amazon S3 and what each file contains. For the challenge itself (tasks, rules, evaluation), see <https://chimera-agent.grand-challenge.org/>.

## Overview

CHIMERA-agent follows prostate cancer patients through three clinical decision points:

| Task | Decision point | Label |
| --- | --- | --- |
| Task 1 | Whether to biopsy after MRI | Biopsy decision (`"yes"` / `"no"`) and clinician reasoning |
| Task 2 | Which management to offer after biopsy | One of four management categories and clinician reasoning |
| Task 3 | Risk of biochemical recurrence after radical prostatectomy | Months to recurrence or last follow-up, with an event indicator |

The release contains the challenge training data, in the Phase 2 schema of the challenge.

TODO: number of cases per task, number of labelled cases per task, and total size.

## Access

The data is in a public S3 bucket. No AWS account is needed.

```sh
# List the bucket
aws s3 ls --no-sign-request s3://TODO_BUCKET_NAME/

# Download the JSON files only (no imaging) for Task 1
aws s3 sync --no-sign-request s3://TODO_BUCKET_NAME/data/task1/ ./task1/ --exclude "*" --include "*.json"

# Download one complete case
aws s3 sync --no-sign-request s3://TODO_BUCKET_NAME/data/task2/T2-001/ ./T2-001/
```

Region: TODO.

## Bucket layout

Data is organized by task, then by case. All files of a case, including the images, sit directly in the case folder.

```
s3://TODO_BUCKET_NAME/
└── data/
    ├── task1/
    │   └── T1-001/
    │       ├── structured-prompt.json
    │       ├── prostate-biopsy-decision-clinical-data.json
    │       ├── prostate-modality-level-neural-representations.json
    │       ├── prostate-biopsy-decision.json               (labelled cases only)
    │       ├── prostate-biopsy-decision-reasoning.json     (labelled cases only)
    │       ├── T1-001_t2w.mha
    │       ├── T1-001_adc.mha
    │       └── T1-001_hbv.mha
    ├── task2/
    │   └── T2-001/
    │       ├── structured-prompt.json
    │       ├── prostate-treatment-decision-clinical-data.json
    │       ├── prostate-modality-level-neural-representations.json
    │       ├── prostate-treatment-decision.json            (labelled cases only)
    │       ├── prostate-treatment-decision-reasoning.json  (labelled cases only)
    │       ├── T2-001_t2w.mha
    │       ├── T2-001_adc.mha
    │       ├── T2-001_hbv.mha
    │       ├── T2-001_biopsy_1.tiff
    │       └── T2-001_biopsy_2.tiff
    └── task3/
        └── T3-001/
            ├── structured-prompt.json
            ├── prostate-time-to-recurrence-or-last-follow-up-clinical-data.json
            ├── prostate-modality-level-neural-representations.json
            ├── prostate-time-to-recurrence-or-last-follow-up.json
            ├── T3-001_t2w.mha
            ├── T3-001_adc.mha
            ├── T3-001_hbv.mha
            ├── T3-001_biopsy_1.tiff
            └── T3-001_prostatectomy_1.tiff
```

Case folders are named `T1-<nnn>`, `T2-<nnn>` and `T3-<nnn>` for Tasks 1, 2 and 3. Image files are named after the case:

| File name | Content |
| --- | --- |
| `<case_id>_t2w.mha` | T2-weighted MRI |
| `<case_id>_adc.mha` | Apparent diffusion coefficient (ADC) map |
| `<case_id>_hbv.mha` | Diffusion-weighted MRI (DWI) |
| `<case_id>_biopsy_<n>.tiff` | Biopsy whole-slide image `n` (Tasks 2 and 3) |
| `<case_id>_prostatectomy_<n>.tiff` | Prostatectomy whole-slide image `n` (Task 3) |

The number of slides varies per case.

Each case folder is self-contained, so cases can be processed independently and in parallel. Files are stored as individual objects (no archives), so you can download only what you need. For example, experiments on the precomputed embeddings need only the small JSON files.

Modalities that are missing in routine care are not imputed: the image file is absent and the corresponding embedding list is empty.

## File formats

| Format | Used for | Suggested tools |
| --- | --- | --- |
| JSON | Structured prompt, clinical record, embeddings, labels, reasoning | Python `json`, pandas |
| MHA (MetaImage) | MRI volumes, one file per sequence (T2-weighted, ADC, DWI) | [SimpleITK](https://simpleitk.org/), ITK, 3D Slicer |
| Pyramidal TIFF | H&E whole-slide images of biopsies and prostatectomies | [tifffile](https://github.com/cgohlke/tifffile), [OpenSlide](https://openslide.org/), [ASAP](https://computationalpathologygroup.github.io/ASAP/), QuPath |

## Files in a case folder

### `structured-prompt.json`

The initial context given to an agent. In the Phase 2 schema, most clinical findings are **not** in this file: PI-RADS, prostate volume, PSA density, PSA values and the biopsy Gleason/ISUP results have to be retrieved from the clinical-data file (see next section).

Tasks 1 and 2 share one structure:

| Key | Type | Description |
| --- | --- | --- |
| `case_id` | string | Case identifier; equals the folder name |
| `age` | int | Age (years) |
| `psav` | float | PSA velocity (ng/mL/yr) |
| `dre` | string | Digital rectal exam result, e.g. `Normal`, `Abnormal`, `Suspicious`, `Nodus` |
| `bx` | string | Previous biopsy status, e.g. `Positive`, `None` |
| `ct` | string / null | Clinical T stage, e.g. `cT1c` |
| `active_treatment_flag` | int | Binary indicator (0/1) of whether the patient received any form of active treatment |
| `medhx` | string | Medical history |
| `meds` | string | Medication |
| `pmhx` | array of strings | Problem list / past medical history (recorded comorbid conditions) |
| `allergies` | array | Allergies |
| `vitals` | object | `weight`, `height`, `bmi`, `bp`, `hr`, `smoking`, `last_dental`, `flu_vax` |
| `enc_dept`, `enc_date`, `enc_ref`, `enc_type` | string | Encounter: department, date, referrer, type |
| `note_sections` | array of objects | Free-text note sections, each `{"s": <section title>, "t": <text>}`, e.g. Chief complaint, History, Physical examination |
| `occupation`, `marital`, `living`, `next_of_kin`, `alcohol`, `exercise` | string | Social history and lifestyle |
| `ipss` | string | International Prostate Symptom Score |
| `recent_other` | array of strings | Other recent care contacts |
| `admin` | string | Administrative note |
| `mri_hospital` | string | Hospital where the MRI was performed |

Task 3 has a minimal structured prompt:

| Key | Type | Description |
| --- | --- | --- |
| `case_id` | string | Case identifier; equals the folder name |
| `age` | int | Age (years) |
| `psa` | number | Preoperative serum PSA (ng/mL) |
| `dre` | string / null | DRE result and DRE-derived clinical T stage (free text) |
| `active_treatment_prior_to_surgery` | string / null | Neoadjuvant treatment indicator (often null) |

### `*-clinical-data.json`

The clinical record. In the challenge this file is withheld from the agent's initial context and each key is exposed only through an MCP tool call, so that an agent has to decide what to look up.

Task 1, `prostate-biopsy-decision-clinical-data.json`:

| Key | Type | Description |
| --- | --- | --- |
| `radiology_report` | string | MRI report (free text), including prostate volume, PI-RADS category and PSA density |
| `previous_notes` | array of objects | Prior clinical notes, each `{"date", "author", "text"}` |
| `psa_trend` | array of objects | PSA measurements over time, each `{"date", "val"}`, `val` in ng/mL |
| `laboratory_results` | array of objects | Laboratory panel, each `{"name", "val", "date", "flag"}`; `val` is a string with its unit, `flag` is `"H"`, `"L"` or empty |
| `family_history` | string | Family history |
| `cspca` | float | Deep-learning-generated case-level likelihood score for clinically significant prostate cancer on MRI (0–1). Uncalibrated; not a risk score. |

Task 2, `prostate-treatment-decision-clinical-data.json`, has the Task 1 keys plus:

| Key | Type | Description |
| --- | --- | --- |
| `pathology_report` | string | Biopsy pathology report (free text), including Gleason score and ISUP grade group |
| `AI_predicted_isup_grade_group` | int | ISUP grade group predicted by an AI model from the biopsy slides |

Task 3, `prostate-time-to-recurrence-or-last-follow-up-clinical-data.json`:

| Key | Type | Description |
| --- | --- | --- |
| `radiology_report` | string | Prostate volume, PSA density, PI-RADS |
| `pathology_report` | string | Biopsy findings (Gleason / ISUP) |
| `surgical_pathology_report` | string | Prostatectomy findings: Gleason / ISUP, pT stage, extraprostatic extension, surgical margins, seminal vesicle invasion, lymphovascular invasion, lymph node status |
| `previous_notes` | string / null | E.g. 5-ARI use, Charlson Comorbidity Index |
| `family_history` | string / null | Family history |
| `cspca` | float | As in Task 1 |
| `AI_predicted_isup_grade_group` | int / null | As in Task 2 |

### `prostate-modality-level-neural-representations.json`

Frozen foundation-model embeddings of each image.

| Key | Shape | Notes |
| --- | --- | --- |
| `"MRI image"` | 1 × 1024 | A single vector |
| `"Biopsy slide"` | 0–3 × 960 | One vector per slide |
| `"Prostatectomy slide"` | 0–3 × 960 | One vector per slide |

A missing modality is an empty list `[]`.

```json
{
  "MRI image": [[/* 1024 values */]],
  "Biopsy slide": [[/* 960 values */], [/* 960 values */]],
  "Prostatectomy slide": []
}
```

TODO: how the order of the slide vectors maps to the slide image files.

### Labels and reference reasoning

Label files sit in the same case folder as the inputs.

**Task 1.** `prostate-biopsy-decision.json` holds `"yes"` or `"no"`. `prostate-biopsy-decision-reasoning.json` holds the clinician's reasoning.

**Task 2.** `prostate-treatment-decision.json` holds one of `"active_surveillance"`, `"continued_surveillance"`, `"watchful_waiting"`, `"active_treatment"`. `prostate-treatment-decision-reasoning.json` holds the clinician's reasoning.

The reasoning files of Tasks 1 and 2 share one structure:

| Field | Values | Meaning |
| --- | --- | --- |
| `confidence` | `clear` / `borderline` / `uncertain` | Confidence in the decision |
| `variable_weights` | per variable: `not_used` / `noted` / `important` / `decisive` | Importance given to each variable |
| `reveal_sequence` | list of `family_history`, `previous_notes`, `laboratory_results`, `psa_trend`, `radiology_report` (and `pathology_report` in Task 2); `[]` if none | Clinical-data sections the clinician opened. Order has no meaning. |
| `free_text` | string | The main factors driving the decision |

Variables under `variable_weights`:

- Task 1: `age`, `fh` (family history of prostate cancer), `cspca`, `pirads`, `vol`, `psa`, `comorbidity` (conditions listed under `pmhx`), `psad`, `dre`, `bx`
- Task 2: `bx_gl_prim`, `pirads`, `bx_isup`, `ct`, `fh`, `comorbidity`, `psa`, `bx_gl_sec`, `age`, `psad`, `cspca`

Example of a Task 1 reasoning file:

```json
{
  "confidence": "clear",
  "variable_weights": {
    "psa": "important", "psad": "noted", "dre": "important", "fh": "noted", "vol": "noted",
    "cspca": "not_used", "bx": "important", "pirads": "decisive", "age": "important", "comorbidity": "noted"
  },
  "reveal_sequence": ["previous_notes", "psa_trend", "radiology_report"],
  "free_text": "PIRADS 4 in a young man with a rapid increasing PSA"
}
```

**Task 3.** `prostate-time-to-recurrence-or-last-follow-up.json` holds the outcome. `event` is 1 for observed biochemical recurrence and 0 for a censored observation. There is no reference reasoning for Task 3.

```json
{ "months_to_recurrence": 1.8, "event": 1 }
```

### Imaging

| Modality | Device | Protocol / resolution |
| --- | --- | --- |
| Multiparametric MRI | Siemens 3T/1.5T, Philips 3T | Axial T2w, ADC maps, DWI with multiple b-values |
| Biopsy WSI (H&E) | 3DHISTECH PANNORAMIC 1000 | 0.25 µm/pixel |
| Prostatectomy WSI (H&E) | 3DHISTECH PANNORAMIC 1000 | 0.25 µm/pixel |

Task 1 cases have MRI only. Task 2 cases have MRI and biopsy slides. Task 3 cases have MRI, biopsy slides and prostatectomy slides. Any of these can be missing for an individual case.

## Data origin

TODO: contributing centre(s).

The EHR-style context of each case is not original clinical text. The reports and notes, and contextual details such as the encounter, social history and administrative fields, were generated around the real clinical variables of the case.

For Tasks 1 and 2, clinicians (urologists or oncologists) reviewed each case in an EHR-style interface and provided the reference decision and the reasoning behind it. For Task 3, the label comes from clinical follow-up.

## Tutorial

[get-to-know-a-dataset.ipynb](get-to-know-a-dataset.ipynb) walks through listing the bucket, loading each file type, and a small baseline.

## Related resources

- Challenge website: <https://chimera-agent.grand-challenge.org/>
- Baseline agent: <https://github.com/DIAGNijmegen/chimera-agent-baseline>
- Evaluation pipeline: <https://github.com/DIAGNijmegen/CHIMERA-agent/tree/main/evaluation>

## License

The dataset is released under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).

## Contact

https://chimera-agent.grand-challenge.org/

# Thesis Progress Report

**Reporting Period:** December 9 – December 21, 2026\
**Student:** Aloyson De Costa

## Progress This Period

During this reporting period, I continued working on the thesis during the winter break and progressed from template alignment and field extraction into **end-to-end structured-field recognition and field-aware processing**.

The main work completed during this period includes:

- completion of the LayoutLM literature review,

- EXP005 — Structured Field Recognition,

- EXP006-A — Field-Aware Validation and Deterministic Normalization,

- final pipeline configuration and experiment freeze,

- and preparation of an expanded evaluation dataset using unseen handwritten forms.

---

## 1. LayoutLM Literature Review

I completed the literature review of **LayoutLM: Pre-training of Text and Layout for Document Image Understanding**.

The main takeaway relevant to the thesis is that document understanding involves more than recognizing text in isolation. Structured documents also provide information through spatial position, layout, and field identity.

This directly supports the current thesis direction because the fixed template already provides information such as:

```text
this region = NAME
this region = DATE OF BIRTH
this region = PHONE
this region = ZIP CODE
```

The review therefore helped motivate the transition from general handwritten text recognition toward field-aware structured-form processing.

---

## 2. EXP005 — Structured Field Recognition

Following EXP004, I connected the successfully aligned and extracted form fields with the TrOCR recognition pipeline.

The experiment evaluated 35 field cases:

```text
5 forms × 7 fields = 35 fields
```

The initial raw-field TrOCR baseline produced:

| Metric | Result |
| - | -: |
| Average CER | 33.39% |
| Average WER | 110.00% |
| Exact Fields | 2 / 35 |
| Exact Field Match | 5.71% |

I then evaluated preprocessing and template-artifact effects using four controlled conditions:

1. Raw field crop

2. Raw + Otsu

3. Template-border suppression

4. Template-border suppression + Otsu

The strongest overall configuration was:

```text
Template-Border Suppression
        ↓
Otsu
        ↓
TrOCR
```

with:

| Metric | Result |
| - | -: |
| Average CER | **25.61%** |
| Average WER | 112.14% |
| Exact Fields | **4 / 35** |
| Exact Field Match | **11.43%** |
| Exact Documents | **0 / 5** |

Compared with the raw field baseline, this produced approximately a **23.3% relative reduction in CER**.

However, recognition remained insufficient for reliable structured information extraction.

This established an important distinction:

```text
EXP004
35 / 35 fields successfully localized
        ↓
EXP005
only 4 / 35 fields exactly recognized
```

Therefore, successful template alignment and field localization did not automatically produce reliable field recognition.

---

## 3. EXP006-A — Field-Aware Validation and Normalization

The EXP005 results showed that many remaining recognition errors occurred in fields whose expected structure was already known from the template.

For example:

```text
DATE OF BIRTH
→ expected date structure

PHONE
→ expected phone-number structure

ZIP CODE
→ expected five digits

ID NUMBER
→ expected numeric format

NAME / CITY
→ primarily alphabetic text
```

This motivated **EXP006-A**, where I introduced deterministic field-aware normalization and format validation after TrOCR.

The method does not use ground truth to correct predictions and does not invent missing characters. It only applies predefined transformations when the required recognized content is already present.

Examples include:

```text
85432.
→ 85432

10/ 12/ 1997 -
→ 10/12/1997
```

The resulting comparison was:

| Metric | EXP005-C | EXP006-A |
| - | -: | -: |
| Average CER | 25.61% | **15.17%** |
| Average WER | 112.14% | **62.14%** |
| Exact Fields | 4 / 35 | **17 / 35** |
| Exact Field Match | 11.43% | **48.57%** |
| Exact Documents | 0 / 5 | 0 / 5 |

Paired analysis showed:

```text
Recovered Exact: 13
Lost Exact:       0
Net Exact Gain: +13

CER Improved:    17
CER Unchanged:   18
CER Worsened:     0
```

Format-valid predictions also increased from:

```text
11 / 35
```

to:

```text
27 / 35
```

with 16 initially format-invalid predictions repaired through deterministic processing.

These results provide the first direct experimental evidence in the thesis that **template-derived field information can measurably improve structured handwritten-form recognition without retraining the underlying TrOCR model**.

---

## 4. Remaining Limitation

EXP006-A also identified an important remaining limitation.

A prediction can satisfy the expected field format while still containing an incorrect character.

For example:

```text
Ground Truth:
85433

Prediction:
85453
```

Both values satisfy the five-digit ZIP-code format.

Therefore, deterministic format validation cannot recover every recognition error.

In addition, despite the field-level improvement, document-level Exact Match remained:

```text
0 / 5
```

These limitations will be documented as part of the thesis and may motivate future work involving field-aware candidate selection, model fine-tuning, or alternative HTR/document-understanding architectures.

---

## 5. Current Thesis Contribution Direction

The research progression is now:

```text
General HTR
        ↓
EXP002 — TrOCR Baseline
        ↓
EXP003 — Controlled Preprocessing
        ↓
EXP004 — Template Alignment
        ↓
35 / 35 Fields Recovered
        ↓
EXP005 — Structured Field Recognition
        ↓
Best Exact Field Match = 11.43%
        ↓
EXP006-A — Field-Aware Processing
        ↓
Exact Field Match = 48.57%
        ↓
Expanded Evaluation
```

The current thesis direction is therefore focused on evaluating how **template-derived geometric structure and field identity can improve pretrained handwriting recognition for fixed-layout structured forms**.

---

## 6. Final Pipeline Freeze

Based on EXP002–EXP006-A, I have now frozen the current pipeline before conducting the expanded evaluation:

```text
Phone-Captured Structured Form
        ↓
ORB + RANSAC + Homography
        ↓
Template Alignment
        ↓
Fixed Field Extraction
        ↓
Template-Border Suppression
        ↓
Otsu
        ↓
Pretrained TrOCR
        ↓
Field-Aware Deterministic Normalization
        ↓
Format Validation
        ↓
Structured Output
```

No parameters or field-aware rules will be modified based on the upcoming evaluation results.

This is intended to separate the development experiments from the final evaluation more clearly.

---

## 7. Expanded Evaluation — In Progress

The current 35-field dataset was used extensively during method development and is therefore treated as a development/feasibility set rather than a final held-out evaluation set.

I am currently collecting a new evaluation dataset using the same structured-form template.

The target is approximately:

```text
20 unique handwritten forms
×
7 fields
=
140 unseen field cases
```

I am also aiming to include handwriting from multiple writers to introduce natural handwriting variation.

The ground-truth values and pipeline configuration will be frozen before evaluating these new forms.

The final evaluation will compare:

```text
Frozen EXP005-C
General structured-field TrOCR baseline

        vs.

Frozen EXP006-A
Field-aware structured-form processing
```

using CER, WER, Exact Field Match, document-level accuracy, paired analysis, per-field results, and final error analysis.

---

## Current Status

```text
EXP002 — TrOCR Baseline                         COMPLETE
EXP003 — Controlled Preprocessing              COMPLETE
EXP004 — Template Alignment                    COMPLETE
EXP005 — Structured Field Recognition          COMPLETE
EXP006-A — Field-Aware Processing              COMPLETE

LayoutLM Literature Review                     COMPLETE
Final Pipeline Configuration                   FROZEN

Expanded Evaluation Dataset                    IN PROGRESS
Final Evaluation                               NEXT
Thesis Writing                                 NEXT / IN PARALLEL
Publication Preparation                        PLANNED
```

---

## Next Steps

For the next research period, I plan to:

1. Complete collection of approximately 20 unseen handwritten evaluation forms.

2. Freeze the corresponding ground-truth dataset.

3. Run the frozen pipeline on the new evaluation set without modifying the method based on the results.

4. Compare the EXP005 structured-field baseline against EXP006-A field-aware processing.

5. Perform paired, per-field, document-level, and error analysis.

6. Finalize the main experimental results and thesis contribution.

7. Begin organizing the completed work into thesis chapters and publication-ready material.

8. Prepare a complete research review for the beginning-of-semester advisor meeting.

The goal is to complete most of the major research and evaluation work during the winter break so that the Spring semester can focus primarily on thesis writing, advisor feedback, publication preparation, and defense preparation.

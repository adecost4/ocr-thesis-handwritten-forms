# Final Pipeline Configuration

## Template-Aware Handwritten Text Recognition for Structured Forms

**Status:** FROZEN FOR FINAL EVALUATION\
**Freeze Date:** December 21, 2026\
**Purpose:** Final evaluation on previously unseen structured handwritten forms

---

# 1. Purpose

This document defines the frozen configuration of the structured handwritten-form recognition pipeline developed through EXP002–EXP006.

The configuration is frozen **before running the expanded final evaluation dataset**.

The final evaluation must therefore use the pipeline exactly as documented here.

No parameters, preprocessing rules, field coordinates, recognition settings, or field-aware normalization rules may be changed after inspecting the final evaluation predictions.

This separation establishes:

```text
Development / Pilot Data
        ↓
EXP002–EXP006
        ↓
Method Development
        ↓
PIPELINE FREEZE
        ↓
Previously Unseen Evaluation Data
        ↓
Final Evaluation
```

The original five phone-captured forms used during EXP004–EXP006 are considered development/pilot data.

The new expanded handwritten-form dataset will be treated as the final evaluation dataset.

---

# 2. Final Research Pipeline

The frozen system is:

```text
Phone-Captured Structured Form
        ↓
Image Loading
        ↓
Template Alignment
ORB Feature Detection
+ Descriptor Matching
+ RANSAC
+ Homography
        ↓
Aligned Form
        ↓
Fixed Template-Based Field Extraction
        ↓
7 Handwritten Field ROIs
        ↓
Reference-Derived Template-Border Suppression
        ↓
Otsu Thresholding
        ↓
Pretrained TrOCR
        ↓
Raw Field Prediction
        ↓
Known Field Identity
        ↓
Deterministic Field-Aware Normalization
        ↓
Field-Format Validation
        ↓
Structured JSON Output
```

No model fine-tuning is used.

---

# 3. Reference Form

The evaluation uses the same fixed-layout structured form used during development.

The form contains seven handwritten fields:

1. NAME

2. DATE OF BIRTH

3. ID NUMBER

4. PHONE

5. ADDRESS

6. CITY

7. ZIP CODE

The form template must not be redesigned between development and final evaluation.

The blank digital reference template is used for:

- template alignment,

- fixed field-coordinate definition,

- and template-border-mask generation.

---

# 4. Template Alignment

The alignment method developed and evaluated in EXP004 is frozen.

Pipeline:

```text
Reference Template
        +
Phone-Captured Form
        ↓
Grayscale Conversion
        ↓
ORB Keypoint Detection
        ↓
Descriptor Matching
        ↓
Match Filtering
        ↓
RANSAC Homography Estimation
        ↓
Perspective Warp
        ↓
Reference-Aligned Form
```

The final evaluation must use the same implementation and parameters used in EXP004.

No evaluation image may receive manually adjusted alignment parameters.

---

# 5. Alignment Failure Policy

If the frozen alignment pipeline fails on an evaluation image, the image must not be manually repaired merely to obtain a successful result.

The case should instead be recorded as an alignment failure.

Examples include:

- insufficient feature matches,

- invalid homography,

- severe geometric misalignment,

- unusable field recovery.

Such failures form part of the final system evaluation.

---

# 6. Frozen Field Coordinates

The same field ROIs established during EXP004 are retained.

```python
FIELD_ROIS = {
    "NAME":          (413, 216, 1074, 304),
    "DATE OF BIRTH": (413, 392, 1074, 480),
    "ID NUMBER":     (413, 568, 1074, 656),
    "PHONE":         (413, 744, 1074, 832),
    "ADDRESS":       (413, 919, 1074, 1008),
    "CITY":          (413, 1096, 1074, 1184),
    "ZIP CODE":      (413, 1272, 1074, 1360)
}
```

These coordinates are defined relative to the aligned reference-form coordinate system.

They must remain unchanged during final evaluation.

No per-form ROI adjustment is permitted.

---

# 7. Field-Recovery Policy

After alignment, all seven predefined ROIs are extracted using the frozen coordinates.

The expected output is:

```text
1 form
×
7 fields
=
7 field crops
```

Field recovery may be visually inspected for diagnostic purposes.

However, field coordinates must not be changed after observing the final evaluation forms.

---

# 8. Template-Border Suppression

EXP005 showed that printed template lines can interfere with downstream HTR.

The final pipeline therefore uses the template-border-suppression method established in EXP005-B.

The blank reference template is used to derive the expected printed field-line locations.

These reference-derived masks are applied to the corresponding aligned field crops.

Conceptually:

```text
Aligned Field ROI
        ↓
Reference-Derived Template-Line Mask
        ↓
Suppress Template-Line Pixels
        ↓
Preserve Original ROI Dimensions
```

The same masks and suppression procedure must be used for all evaluation samples.

No sample-specific border removal is permitted.

---

# 9. Rejected Inner-Crop Method

A fixed 8-pixel inner-crop method was tested during EXP005.

The method was rejected during visual QA because it truncated valid handwritten content in several fields.

Therefore, the final pipeline does **not** use fixed inner cropping.

This decision was made before recognition results from that configuration were evaluated.

---

# 10. Otsu Preprocessing

After template-border suppression, Otsu thresholding is applied.

The final preprocessing sequence is therefore:

```text
Extracted ROI
        ↓
Template-Border Suppression
        ↓
Grayscale
        ↓
Otsu Thresholding
        ↓
TrOCR
```

The same Otsu implementation used in EXP005-C must be retained.

No adaptive thresholding, CLAHE, additional denoising, or alternative preprocessing will be introduced during final evaluation.

---

# 11. Handwriting Recognition Model

The frozen HTR model is:

```text
microsoft/trocr-base-handwritten
```

The pretrained model is used without fine-tuning.

The same processor and decoding configuration used during EXP005 must be retained.

No:

- model fine-tuning,

- model replacement,

- beam-search tuning,

- language-model adaptation,

- per-field TrOCR model,

- or evaluation-specific recognition parameter changes

are permitted.

---

# 12. EXP005 Recognition Baseline

The frozen image-recognition baseline is:

```text
Template Alignment
        ↓
Field Extraction
        ↓
Template-Border Suppression
        ↓
Otsu
        ↓
TrOCR
```

This corresponds to:

```text
EXP005-C — Border Suppression + Otsu
```

On the development dataset, this configuration produced:

| Metric | Development Result |
| - | -: |
| Average CER | 25.61% |
| Average WER | 112.14% |
| Exact Fields | 4 / 35 |
| Exact Field Match | 11.43% |
| Exact Documents | 0 / 5 |

These values are development results and must not be presented as final evaluation performance.

---

# 13. Field-Aware Processing

After TrOCR inference, the raw prediction is processed using the EXP006-A deterministic field-aware layer.

The field identity is known because the text was extracted from a predefined template ROI.

For example:

```text
ROI #1 → NAME
ROI #2 → DATE OF BIRTH
ROI #3 → ID NUMBER
...
```

The system therefore uses known field identity during deterministic post-recognition processing.

---

# 14. Field Schemas

The following field schemas are frozen.

## NAME

Expected content:

```text
primarily alphabetic text
```

Allowed deterministic processing:

- normalization of whitespace,

- removal of obvious leading/trailing non-letter punctuation.

No dictionary lookup or name correction is permitted.

---

## DATE OF BIRTH

Expected structure:

```text
MM/DD/YYYY
```

If exactly eight digits are already present, separators may be canonicalized.

Example:

```text
10/ 12/ 1997 -
        ↓
10/12/1997
```

Digits must not be invented or substituted.

---

## ID NUMBER

Expected structure:

```text
10 numeric digits
```

If exactly ten digits are already present with surrounding punctuation, the ten-digit sequence may be retained.

Ambiguous substitutions such as:

```text
I → 1
O → 0
```

are not permitted in EXP006-A.

---

## PHONE

Expected structure:

```text
XXX-XXX-XXXX
```

If exactly ten digits are already recognized, the separators may be canonicalized.

Example:

```text
622 458 7340 .
        ↓
622-458-7340
```

No digit may be invented or replaced.

---

## ADDRESS

Expected content:

```text
alphanumeric text
```

Only conservative whitespace/edge cleanup is permitted.

No address database or semantic correction is used.

---

## CITY

Expected content:

```text
primarily alphabetic text
```

Leading/trailing non-letter punctuation may be removed.

No city dictionary or geographic lookup is permitted.

---

## ZIP CODE

Expected structure:

```text
5 numeric digits
```

If exactly five digits are already recognized with surrounding punctuation, the numeric sequence may be retained.

Example:

```text
85432.
        ↓
85432
```

If the OCR produces the wrong five digits, the system must not infer the correct ZIP code.

---

# 15. Format Validation

Each normalized prediction is checked against its field format.

The validation result is recorded as:

```text
format_valid = True / False
```

Important:

```text
FORMAT VALID
≠
TRANSCRIPTION CORRECT
```

Example:

```text
Ground Truth:
85433

Prediction:
85453
```

The prediction is a valid five-digit ZIP code but remains transcriptionally incorrect.

The final evaluation must preserve this distinction.

---

# 16. Prohibited Final-Evaluation Operations

The following are prohibited after final evaluation predictions are observed:

- modifying field coordinates,

- changing alignment parameters,

- changing border-suppression masks,

- changing Otsu preprocessing,

- changing TrOCR configuration,

- changing field schemas,

- adding prediction-specific rules,

- using ground truth to correct predictions,

- manually correcting OCR output,

- adding test-value dictionaries,

- looking up expected names/cities/addresses,

- changing ID/ZIP/phone rules based on evaluation failures,

- excluding difficult samples because recognition failed.

Any future improvement discovered after the evaluation begins must be documented separately as future work or a new experiment.

---

# 17. Development Dataset

The original structured-form dataset used during EXP004–EXP006 consists of five phone captures.

Because Forms 2, 4, and 5 contain repeated captures of the same handwriting, the development set represents only three unique handwritten form instances.

Therefore:

```text
Development images:            5
Unique handwriting instances:  3
Field cases:                  35
```

This dataset was used for:

- method development,

- preprocessing selection,

- field-rule development,

- error analysis,

- and feasibility experiments.

It is therefore **not treated as a held-out final test set**.

---

# 18. Final Evaluation Dataset

A new structured-form dataset will be collected after the pipeline freeze.

Target:

```text
15–20 unique completed forms
```

Preferred target:

```text
20 forms × 7 fields
=
140 field cases
```

The evaluation set should contain handwriting from multiple writers where practical.

Recommended target:

```text
5–10 writers
```

All forms must use the same frozen structured template.

---

# 19. Evaluation Data Collection

Writers should copy predefined fictional/synthetic values onto the blank form.

Real personally identifying information should not be required.

The handwritten content should be natural.

Writers should not be asked to modify their handwriting specifically to make OCR easier.

Each completed form receives an anonymous identifier such as:

```text
Eval01
Eval02
...
Eval20
```

Writer identities may similarly use anonymous labels:

```text
W01
W02
...
```

---

# 20. Evaluation Ground Truth

Ground truth must be created and frozen before running the recognition pipeline.

Recommended structure:

```csv
form_id,writer_id,field_name,ground_truth
Eval01,W01,NAME,...
Eval01,W01,DATE OF BIRTH,...
...
```

Ground truth should represent what the writer was instructed to write.

Once frozen, it must not be modified merely to improve agreement with OCR predictions.

---

# 21. Final Evaluation Protocol

For each unseen evaluation form:

```text
Load Phone Image
        ↓
Run Frozen Alignment
        ↓
Extract 7 Frozen ROIs
        ↓
Apply Frozen Border Suppression
        ↓
Apply Frozen Otsu
        ↓
Run Frozen TrOCR
        ↓
Store EXP005 Baseline Prediction
        ↓
Apply Frozen EXP006-A Rules
        ↓
Store Field-Aware Prediction
        ↓
Evaluate Against Frozen Ground Truth
```

Both baseline and proposed-method predictions must be retained.

---

# 22. Final Evaluation Metrics

The final evaluation will report:

## Recognition Metrics

- Character Error Rate (CER)

- Word Error Rate (WER)

- Exact Field Match

- Document Exact Match

## Paired Metrics

- CER improved

- CER unchanged

- CER worsened

- recovered Exact predictions

- stayed Exact

- lost Exact predictions

- net Exact gain

## Validation Metrics

- raw format-valid predictions

- raw format-invalid predictions

- repaired predictions

- unresolved predictions

- final format-valid predictions

## Per-Field Metrics

Results will be reported separately for:

```text
NAME
DATE OF BIRTH
ID NUMBER
PHONE
ADDRESS
CITY
ZIP CODE
```

---

# 23. Statistical Analysis

Because baseline and field-aware predictions are produced for the same field cases, final evaluation is paired.

For Exact Field Match, the planned statistical test is:

```text
McNemar's test
```

comparing:

```text
Baseline incorrect → Proposed correct
```

against:

```text
Baseline correct → Proposed incorrect
```

For paired CER values, a paired non-parametric analysis such as the Wilcoxon signed-rank test may be reported if appropriate for the observed distribution.

Statistical analysis will be performed only after the frozen evaluation predictions are generated.

---

# 24. Final Error Analysis

Remaining errors will be categorized without modifying the frozen predictions.

Candidate categories include:

- formatting-only error,

- character substitution,

- digit substitution,

- insertion,

- deletion,

- separator error,

- severe HTR failure,

- format-invalid unresolved prediction,

- format-valid but incorrect prediction,

- alignment failure,

- field-recovery failure.

This analysis is diagnostic only.

It must not be used to retroactively modify the frozen evaluation method.

---

# 25. Development Results Leading to the Freeze

The experimental progression was:

```text
EXP002
Pretrained TrOCR Baseline
        ↓

EXP003
Controlled Preprocessing
        ↓

EXP004
Template Alignment
5 / 5 forms aligned
35 / 35 fields recovered
        ↓

EXP005
Structured Field Recognition
        ↓

EXP005-C
Border Suppression + Otsu
CER = 25.61%
Exact Field Match = 11.43%
        ↓

EXP006-A
Field-Aware Deterministic Processing
CER = 15.17%
Exact Field Match = 48.57%
        ↓

PIPELINE FREEZE
```

These results motivated the final configuration but are not substitutes for evaluation on unseen forms.

---

# 26. Current Thesis Contribution Being Evaluated

The final evaluation tests the following thesis claim:

> A fixed-template handwritten-form recognition pipeline can combine template-aware geometric processing with field-aware deterministic normalization and validation to improve the reliability of pretrained handwriting recognition without retraining the underlying HTR model.

The final strength of this claim will depend on performance on the unseen evaluation dataset.

---

# 27. Out-of-Scope / Future Work

The following are not part of the frozen final pipeline:

- CRNN implementation and experimental comparison,

- TrOCR fine-tuning,

- LayoutLM implementation,

- alternative OCR/HTR architectures,

- extensive synthetic noise experiments,

- adaptive preprocessing selection,

- learned field-aware decoding,

- semantic database lookup,

- advanced candidate ranking,

- multi-template generalization.

These may be discussed as future research directions.

---

# 28. Reproducibility Rule

The final evaluation should be reproducible from:

```text
Reference Template
+
Frozen Configuration
+
Evaluation Images
+
Frozen Ground Truth
+
Code Repository
```

The final evaluation notebook/script should execute the same method for every evaluation sample without per-sample manual intervention.

---

# 29. Freeze Declaration

As of **December 21, 2026**, the method described in this document is frozen for the expanded final evaluation.

No methodological changes will be made based on performance observed on the new evaluation forms.

If a substantial methodological issue is discovered after evaluation begins, it will be:

1. documented transparently,

2. separated from the original frozen evaluation,

3. discussed as a limitation, follow-up experiment, or future work as appropriate.

---

# Final Frozen Configuration

```text
Fixed Structured Form
        ↓
Phone Capture
        ↓
ORB Feature Matching
        ↓
RANSAC Homography
        ↓
Template Alignment
        ↓
Fixed Field ROIs
        ↓
Reference-Derived Template-Border Suppression
        ↓
Otsu Thresholding
        ↓
Pretrained TrOCR
        ↓
Raw Structured-Field Prediction
        ↓
Known Field Identity
        ↓
Deterministic Field-Aware Normalization
        ↓
Format Validation
        ↓
Structured JSON
```

**Pipeline status: FROZEN FOR FINAL EVALUATION**

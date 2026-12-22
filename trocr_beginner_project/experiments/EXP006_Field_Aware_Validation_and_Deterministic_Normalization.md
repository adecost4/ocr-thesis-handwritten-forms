# EXP006 — Field-Aware Validation and Deterministic Normalization

## Status

**EXP006-A — COMPLETE**

```text
Frozen EXP005-C baseline                 ✓
Field schemas defined                    ✓
Deterministic normalization              ✓
Format validation                        ✓
Paired baseline comparison               ✓
Per-field analysis                       ✓
Document-level analysis                  ✓
Validation-only diagnostic               ✓
Structured output                        ✓
Limitations documented                   ✓
EXP006-B research question identified    ✓
```

---

# Objective

EXP006 investigates whether **template-derived field identity and predefined field constraints** can improve structured handwritten-form recognition beyond unconstrained pretrained TrOCR.

EXP005 established the strongest recognition pipeline as:

```text
Phone-Captured Form
        ↓
ORB + RANSAC + Homography
        ↓
Aligned Form
        ↓
Frozen Field ROIs
        ↓
Template-Border Suppression
        ↓
Otsu Thresholding
        ↓
TrOCR
        ↓
Structured Field Prediction
```

Despite preprocessing improvements, the strongest EXP005 configuration achieved:

```text
Average CER:       25.61%
Exact Field Match: 11.43%
Exact Fields:       4 / 35
Exact Documents:    0 / 5
```

Many remaining errors violated information already known from the structured-form template.

For example:

```text
ZIP CODE
→ expected five-digit value

PHONE
→ expected XXX-XXX-XXXX structure

DATE OF BIRTH
→ expected MM/DD/YYYY structure

ID NUMBER
→ expected numeric identifier

NAME / CITY
→ primarily alphabetic text
```

EXP006 therefore evaluates whether this known field information can be used systematically and reproducibly.

---

# Research Question

> **Can predefined field identity and field-format constraints improve structured handwritten-form recognition over the frozen EXP005 TrOCR baseline without introducing recognition regressions?**

A secondary question is:

> **Can field-aware validation identify unreliable structured predictions even when deterministic normalization cannot safely correct them?**

---

# Hypothesis

The working hypothesis is:

> Structured fields contain prior information about their expected character sets and formats. Applying predefined field-aware normalization and validation to TrOCR predictions will recover some formatting-related recognition errors while preserving already-correct predictions.

The experiment does **not** assume that format constraints can recover arbitrary character-recognition errors.

---

# Experimental Baseline

EXP006 uses the frozen strongest EXP005 configuration:

```text
EXP005-C

Template Alignment
        ↓
Fixed Field Extraction
        ↓
Template-Border Suppression
        ↓
Otsu Thresholding
        ↓
Pretrained TrOCR
```

No additional image preprocessing or TrOCR tuning is introduced in EXP006-A.

The EXP005-C predictions are treated as fixed input.

---

# Dataset

The same five real phone-captured forms from EXP004 and EXP005 are used.

Each contains seven predefined fields:

1. Name

2. Date of Birth

3. ID Number

4. Phone

5. Address

6. City

7. ZIP Code

Therefore:

```text
5 forms × 7 fields = 35 field cases
```

The ground truth, field coordinates, aligned images, preprocessing configuration, and TrOCR predictions remain unchanged from EXP005.

This ensures that the only new experimental variable is the **field-aware processing layer**.

---

# Field Schemas

Field rules were declared before evaluating EXP006 performance.

Conceptually:

| Field | Expected Structure |
| - | - |
| NAME | primarily alphabetic text |
| DATE OF BIRTH | `MM/DD/YYYY` |
| ID NUMBER | fixed numeric identifier format |
| PHONE | `XXX-XXX-XXXX` |
| ADDRESS | alphanumeric text |
| CITY | primarily alphabetic text |
| ZIP CODE | five digits |

These rules are derived from the known form template rather than from individual ground-truth answers.

---

# Methodological Constraint

EXP006-A intentionally uses only **deterministic field-aware normalization**.

The system is allowed to:

- remove obvious leading/trailing punctuation,

- normalize spacing,

- canonicalize separators when all required digits are already recognized,

- retain the required numeric sequence when the correct number of digits is already present,

- and test whether the resulting value satisfies the predefined field format.

The system is **not** allowed to:

- look at the ground truth when transforming a prediction,

- invent missing digits,

- substitute ambiguous characters using the expected answer,

- use a list containing the known test values,

- manually correct individual predictions,

- search for the expected city/name,

- or tune rules based on whether a specific test prediction becomes correct.

This distinction is essential for avoiding ground-truth leakage.

---

# EXP006-A Pipeline

The experimental pipeline is:

```text
Frozen EXP005-C Prediction
        ↓
Known Field Identity
        ↓
Predefined Field Rule
        ↓
Deterministic Normalization
        ↓
Format Validation
        ↓
Field-Aware Prediction
        ↓
Structured Output
```

The TrOCR model itself is unchanged.

Therefore, EXP006-A evaluates the value of **structured field knowledge after recognition**.

---

# Format Validation vs Semantic Correctness

EXP006-A distinguishes between:

```text
FORMAT VALID
```

and:

```text
TRANSCRIPTION CORRECT
```

These are not equivalent.

For example:

```text
Ground Truth:
85433

Prediction:
85453
```

The prediction satisfies the expected ZIP format:

```text
five digits
```

but remains transcriptionally incorrect.

Likewise:

```text
CITY = Gilbert VI
```

may contain only alphabetic characters and spaces while still being an incorrect transcription.

Therefore:

> **Format validity must not be interpreted as semantic or transcription correctness.**

EXP006-A evaluates both independently.

---

# Example Deterministic Transformations

## ZIP Code

```text
Raw:
85432.

Field:
ZIP CODE

Recognized digits:
85432

Normalized:
85432
```

No digit is inferred or substituted.

---

## Phone Number

```text
Raw:
622-458-7340 .

Recognized digits:
6224587340

Normalized:
622-458-7340
```

The ten recognized digits are preserved exactly.

---

## Date of Birth

```text
Raw:
10/ 12/ 1997 -

Recognized digits:
10121997

Normalized:
10/12/1997
```

The system only canonicalizes separators because all eight digits were already recognized.

---

## Alphabetic Field

```text
Raw:
Mesa-

Normalized:
Mesa
```

Only trailing non-letter punctuation is removed.

---

# Examples Intentionally Left Unresolved

The conservative design prevents speculative correction.

Examples include:

```text
ID NUMBER:
731421414I.
```

The prediction contains an ambiguous alphabetic character.

EXP006-A does not assume:

```text
I → 1
```

even if such a substitution might appear plausible.

---

Another example:

```text
ZIP CODE:
8543230
```

The prediction contains seven digits when five are expected.

EXP006-A does not choose which digits to remove.

---

Another example:

```text
PHONE:
4. 455-273-4414
```

The recognized sequence contains additional numeric content.

The system does not guess which digit is erroneous.

These cases remain unresolved.

---

# Evaluation Metrics

EXP006-A uses the same recognition metrics as EXP005:

- Character Error Rate (CER)

- Word Error Rate (WER)

- Exact Field Match

- Per-field CER

- Per-field Exact Match

- Document Exact Match

Additional field-aware diagnostics include:

- raw format-valid count,

- normalized format-valid count,

- initially format-invalid predictions,

- format-invalid predictions repaired,

- unresolved format-invalid predictions,

- number of changed predictions,

- paired CER improvement/regression,

- recovered Exact predictions,

- lost Exact predictions,

- and net Exact gain.

---

# Overall Results

## EXP005-C Baseline vs EXP006-A

| Metric | EXP005-C | EXP006-A |
| - | -: | -: |
| Average CER | 25.61% | **15.17%** |
| Average WER | 112.14% | **62.14%** |
| Exact Fields | 4 / 35 | **17 / 35** |
| Exact Field Match | 11.43% | **48.57%** |
| Exact Documents | 0 / 5 | 0 / 5 |

EXP006-A substantially improved field-level recognition metrics relative to the frozen EXP005-C baseline.

---

# CER Improvement

Average CER decreased from:

```text
25.61%
```

to:

```text
15.17%
```

Relative reduction:

```text
(25.61 - 15.17) / 25.61
≈ 40.8%
```

Therefore, deterministic field-aware processing produced approximately a:

> **40.8% relative reduction in average CER**

on the current 35-field experiment.

---

# Exact Field Match Improvement

EXP005-C:

```text
4 / 35 exact fields
11.43%
```

EXP006-A:

```text
17 / 35 exact fields
48.57%
```

Absolute improvement:

```text
48.57% - 11.43%
= 37.14 percentage points
```

The number of exact fields increased by:

```text
+13
```

and the Exact Field Match rate increased by more than four times relative to the EXP005-C baseline.

---

# Paired Sample-Level Analysis

Because EXP006-A transforms exactly the same 35 predictions used in EXP005-C, paired analysis was performed.

CER transitions:

```text
Improved:     17
Unchanged:    18
Worsened:      0
```

Exact-Match transitions:

```text
Recovered Exact:     13
Stayed Exact:         4
Lost Exact:           0
Stayed Non-Exact:    18
```

Therefore:

```text
Net Exact Gain = +13
```

This is an important result.

The deterministic field-aware layer recovered 13 exact field predictions while losing none of the four fields that were already exact.

No evaluated field experienced a CER regression.

---

# Format-Validation Diagnostic

Before field-aware processing:

```text
Total fields:          35
Format-valid:          11
Format-invalid:        24
```

After deterministic normalization:

```text
Format-valid:          27
Format-invalid:         8
```

Therefore:

```text
Initially invalid:     24
Repaired:              16
Remaining unresolved:   8
```

Format-valid rate increased from:

```text
11 / 35 = 31.43%
```

to:

```text
27 / 35 = 77.14%
```

This demonstrates that many TrOCR outputs contained recognizable field content but required deterministic formatting cleanup before becoming valid structured values.

---

# Remaining Unresolved Predictions

Eight predictions remained format-invalid after EXP006-A.

Representative cases included:

```text
ID NUMBER:
731421414I.

PHONE:
4. 455-273-4414

ZIP CODE:
0,000

DATE OF BIRTH:
10/12/1297

ADDRESS:
11" N. Melintock Dr.

DATE OF BIRTH:
05 (14.1 2003 -

DATE OF BIRTH:
10/ 12 1 1997

ZIP CODE:
8543230
```

These cases demonstrate the boundary of deterministic format normalization.

The system cannot safely determine the intended value without additional recognition evidence or stronger inference.

---

# Per-Field Results

| Field | EXP005-C CER | EXP006-A CER | Exact Before | Exact After |
| - | -: | -: | -: | -: |
| Address | 13.70% | 13.70% | 0 | 0 |
| City | 34.52% | **19.37%** | 0 | **2** |
| Date of Birth | 40.00% | **26.00%** | 0 | **2** |
| ID Number | 10.00% | **4.00%** | 2 | **4** |
| Name | 16.41% | **4.44%** | 1 | **4** |
| Phone | 16.67% | **6.67%** | 1 | **3** |
| ZIP Code | 48.00% | **32.00%** | 0 | **2** |

Six of seven field types improved in average CER.

Address remained unchanged.

No field type experienced an aggregate CER regression.

---

# Document-Level Results

Despite substantial field-level improvement:

```text
EXP005-C:
0 / 5 exact documents

EXP006-A:
0 / 5 exact documents
```

No document achieved all seven fields exactly.

However, individual forms became substantially closer to complete recognition.

For example, one repeated capture reached:

```text
6 / 7 exact fields
```

after field-aware normalization.

This demonstrates that field-level improvements do not automatically guarantee complete-document correctness.

Document Exact Match therefore remains an important end-to-end metric.

---

# Structured Output

EXP006-A produces structured output containing:

```json
{
  "raw_prediction": "...",
  "normalized_prediction": "...",
  "format_valid": true,
  "normalization_actions": [...]
}
```

This preserves provenance.

The system therefore distinguishes:

```text
what TrOCR produced
        ↓
what deterministic field-aware processing changed
        ↓
whether the resulting value satisfies the field format
```

This is preferable to silently replacing the original OCR prediction.

---

# Main Findings

## Finding 1 — Field identity provides useful information after HTR

EXP005 treated all field crops as general handwriting-recognition inputs.

EXP006-A uses knowledge of which field is being recognized.

This produced substantial improvements without changing the TrOCR model.

Therefore:

> **Template-derived field identity can provide useful post-recognition information for structured handwritten forms.**

---

## Finding 2 — Many HTR failures are formatting failures rather than completely incorrect recognition

A substantial number of predictions contained the required characters but included:

- extra punctuation,

- incorrect separators,

- surrounding symbols,

- or inconsistent spacing.

Field-aware deterministic normalization recovered many of these cases.

This increased Exact Field Match from:

```text
11.43%
```

to:

```text
48.57%
```

---

## Finding 3 — Deterministic normalization can improve recognition without regressions

Paired analysis showed:

```text
Recovered Exact: 13
Lost Exact:       0

CER Improved:    17
CER Worsened:     0
```

Within the current experiment, the field-aware transformations improved or preserved every evaluated prediction.

This is particularly important because the rules were predefined and did not use the ground truth during transformation.

---

## Finding 4 — Format validity is useful but insufficient

A prediction can satisfy its field format while still containing an incorrect character.

Example:

```text
Ground Truth:
85433

Prediction:
85453
```

Both values satisfy:

```text
ZIP = five digits
```

Therefore format validation alone cannot determine which value is correct.

---

## Finding 5 — Some recognition errors cannot be safely repaired deterministically

Cases involving:

- incorrect digits,

- missing digits,

- ambiguous letter/digit substitutions,

- extra recognized digits,

- or severe decoder failures

remain unresolved.

Correcting these would require additional recognition evidence rather than increasingly aggressive handcrafted rules.

---

## Finding 6 — Complete-document recognition remains unsolved

Despite improving to:

```text
17 / 35 exact fields
```

the system still achieved:

```text
0 / 5 exact documents
```

Therefore, reliable end-to-end structured handwritten-form extraction remains an open problem within the current thesis pipeline.

---

# Contribution to the Thesis

EXP006-A is the first experiment in the thesis where **template-derived semantic information directly improves recognition output**.

The progression is:

```text
EXP002
General pretrained HTR
        ↓

EXP003
Image preprocessing
        ↓

EXP004
Template-aware alignment
and field localization
        ↓

EXP005
Structured field recognition
        ↓

EXP006-A
Field-aware validation
and deterministic normalization
```

Quantitatively:

```text
EXP004
35 / 35 fields localized
        ↓

EXP005-C
CER:               25.61%
Exact Field Match: 11.43%
        ↓

EXP006-A
CER:               15.17%
Exact Field Match: 48.57%
        ↓

Recovered Exact:   +13
Lost Exact:          0
```

This provides empirical evidence supporting the thesis direction:

> **Structured-form recognition can benefit from combining general handwriting recognition with template-derived field knowledge.**

---

# Relationship to Layout-Aware Document Understanding

The LayoutLM literature review emphasized that document understanding involves more than text recognition.

Document information includes:

- textual content,

- spatial position,

- layout,

- field identity,

- and relationships between regions.

EXP004 already exploited spatial/template structure to locate fields.

EXP006 extends this principle by using the known identity of those fields during post-recognition processing.

The current architecture therefore evolves from:

```text
Image → Text
```

toward:

```text
Image
  ↓
Template Alignment
  ↓
Known Field
  ↓
HTR
  ↓
Field-Aware Processing
  ↓
Structured Information
```

---

# Limitations

EXP006-A has several important limitations.

1. The experiment contains only 35 field cases.

2. Only five phone captures are evaluated.

3. Only three unique handwritten form instances are represented.

4. Only one structured-form template is used.

5. Several rules are specific to the current template's field definitions.

6. Exact lengths such as five-digit ZIP and fixed-length ID fields may not generalize to every form or country.

7. Alphabetic format validation cannot establish semantic correctness.

8. Format-valid predictions may still contain recognition errors.

9. No model confidence or alternative decoder candidates are used.

10. No external dictionary or semantic database is used.

11. No TrOCR fine-tuning is performed.

12. Document Exact Match remains 0%.

13. Results should be interpreted as an initial controlled feasibility study rather than population-level performance.

---

# What EXP006-A Does Not Claim

EXP006-A does not claim that:

- deterministic rules solve handwriting recognition,

- format validity guarantees correctness,

- every structured form can use the same rules,

- the current rules generalize automatically to unseen templates,

- TrOCR errors can always be corrected using field identity,

- or the current sample size establishes broad statistical generalization.

Instead, EXP006-A establishes that:

> **predefined field knowledge can measurably improve a structured HTR pipeline without modifying the underlying recognition model.**

---

# EXP006-A Decision

The deterministic field-aware layer is retained.

The current pipeline becomes:

```text
Phone-Captured Form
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
TrOCR
        ↓
Field Identity
        ↓
Deterministic Field-Aware Normalization
        ↓
Format Validation
        ↓
Structured Output
```

This configuration becomes the new structured-recognition baseline.

---

# Remaining Problem

EXP006-A reveals two major remaining error classes.

## Class 1 — Format-Invalid and Unresolved

Example:

```text
731421414I.
```

The prediction violates the expected ID format but cannot be safely repaired.

---

## Class 2 — Format-Valid but Incorrect

Example:

```text
Ground Truth:
85433

Prediction:
85453
```

The prediction satisfies the ZIP schema but contains the wrong digit.

This second category is especially important because validation alone cannot detect it.

---

# EXP006-B Research Question

The next candidate experiment is:

> **Can field-aware candidate selection recover recognition errors that satisfy the field format but contain incorrect characters, without introducing regressions?**

Conceptually:

```text
Field Image
        ↓
TrOCR
        ↓
Multiple Candidate Predictions / Recognition Evidence
        ↓
Known Field Constraint
        ↓
Candidate Filtering / Ranking
        ↓
Selected Structured Prediction
```

Unlike EXP006-A, this stage would need evidence from the recognizer itself rather than only deterministic string cleanup.

Any EXP006-B method must continue to prohibit:

- ground-truth lookup,

- manual per-sample correction,

- test-value dictionaries,

- and rules designed after inspecting the correct answer.

---

# Publication Relevance

EXP004–EXP006 now provide a possible focused publication story:

```text
Template-aware structured handwritten-form recognition
        ↓
Geometric alignment
        ↓
Field extraction
        ↓
HTR
        ↓
Template-artifact suppression
        ↓
Field-aware normalization and validation
        ↓
Controlled ablation
```

A potential central finding is:

> Combining template-derived geometric structure and field semantics with general pretrained handwriting recognition can substantially improve structured-field extraction without fine-tuning the underlying HTR model.

The current dataset is still too small for a strong publication claim, so future work should expand the evaluation before presenting the result as broadly generalizable.

---

# Final EXP006-A Status

```text
Frozen EXP005-C baseline                 ✓
Field schemas predefined                 ✓
Deterministic normalization              ✓
Ground-truth-independent processing      ✓
Format validation                        ✓
Paired comparison                        ✓
Per-field analysis                       ✓
Document-level analysis                  ✓
Validation-only diagnostic               ✓
Structured JSON                          ✓
Limitations documented                   ✓
Contribution framing                     ✓
EXP006-B question identified             ✓

EXP006-A                                 COMPLETE
```

---

# Final Conclusion

EXP006-A investigated whether predefined field identity and field-format knowledge could improve structured handwritten-form recognition beyond the strongest EXP005 TrOCR baseline.

Applying conservative deterministic field-aware normalization reduced average CER from **25.61% to 15.17%**, reduced average WER from **112.14% to 62.14%**, and increased Exact Field Match from **11.43% to 48.57%**.

Paired analysis showed:

```text
13 previously non-exact fields became exact
0 previously exact fields were lost

17 fields improved in CER
0 fields worsened in CER
```

Format-valid predictions increased from:

```text
11 / 35
```

to:

```text
27 / 35
```

with 16 initially format-invalid predictions repaired through deterministic processing.

However, eight predictions remained format-invalid, format-valid predictions could still contain incorrect characters, and no complete document achieved Exact Match.

Therefore, EXP006-A demonstrates that template-derived field knowledge can substantially improve structured HTR output while also establishing the limits of deterministic format-based processing.

The remaining research problem is no longer simply formatting recognition output.

It is:

> **how to use field information and recognition evidence to distinguish between multiple plausible structured values when the OCR prediction itself contains a genuine character-recognition error.**

This motivates EXP006-B while establishing EXP006-A as the first direct experimental evidence for the thesis's field-aware recognition contribution.

**EXP006-A is complete.**

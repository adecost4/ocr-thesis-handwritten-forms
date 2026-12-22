# EXP005 — Structured Field Recognition on Real Phone-Captured Forms

## Status

**COMPLETE**

Final experimental progression:

```text
EXP005-A — Raw aligned ROI                    ✓
EXP005-A — Raw ROI + Otsu                     ✓
EXP005-B — Fixed 8px inner crop               REJECTED AT VISUAL QA
EXP005-B — Template-border suppression         ✓
EXP005-C — Border suppression + Otsu           ✓
Four-condition comparison                      ✓
Paired analysis                                ✓
Per-field analysis                             ✓
Document-level analysis                        ✓
Final configuration frozen                     ✓
```

---

# Objective

Evaluate handwritten text recognition on structured fields extracted from real phone-captured forms after successful template alignment.

EXP005 connects the previous thesis stages:

```text
EXP003
Handwriting Recognition + Preprocessing
        +
EXP004
Template Alignment + Field Localization
        ↓
EXP005
Structured Field Recognition
```

The main goal is to determine whether the current pretrained TrOCR pipeline can reliably recognize handwritten information from predefined structured-form fields and to identify remaining failure modes before introducing field-aware processing.

---

# Research Question

> **How accurately can pretrained TrOCR recognize handwritten information from predefined fields extracted from aligned, phone-captured structured forms?**

A secondary question investigates whether template-border suppression and Otsu thresholding improve recognition.

---

# Motivation

EXP004 demonstrated successful geometric processing of the structured forms:

```text
Real phone forms aligned:       5 / 5
Field regions recovered:       35 / 35
```

However, successful field localization does not necessarily imply successful recognition.

EXP005 therefore isolates the next component:

```text
Phone-Captured Form
        ↓
Template Alignment
        ✓
        ↓
Field Localization
        ✓
        ↓
Handwritten Recognition
        ?
```

This separation allows recognition failures to be analyzed independently from alignment and localization failures.

---

# Dataset

The experiment reused the five real phone-captured forms from EXP004.

Each form contains seven fields:

1. Name

2. Date of Birth

3. ID Number

4. Phone

5. Address

6. City

7. ZIP Code

Therefore:

```text
5 forms × 7 fields = 35 recognition cases
```

The same frozen field coordinates established during EXP004 were reused.

No ROI was manually adjusted for an individual form.

---

# Ground Truth

A ground-truth CSV was created containing one transcription for each form-field pair.

Structure:

```text
form_id,field_name,ground_truth
```

Ground truth represents what was actually handwritten rather than correcting the semantic content.

For example, if a handwritten city name contained a spelling variation, the transcription preserved the handwriting rather than replacing it with the conventional geographic spelling.

This ensures that EXP005 evaluates transcription accuracy rather than semantic correctness.

---

# Repeated-Capture Design

Forms 2, 4, and 5 are separate phone photographs of the same physical handwritten form.

This was intentionally retained.

Therefore, EXP005 contains:

```text
Form1 → handwriting instance A

Form2 → handwriting instance B, capture 1
Form4 → handwriting instance B, capture 2
Form5 → handwriting instance B, capture 3

Form3 → handwriting instance C
```

This provides a small diagnostic of whether recognition remains consistent when the handwriting is unchanged but camera conditions differ.

---

# Frozen Recognition Model

The same pretrained model used in earlier experiments was retained:

```text
microsoft/trocr-base-handwritten
```

No:

- fine-tuning,

- field-specific decoding,

- field-aware correction,

- dictionary lookup,

- semantic validation,

- or ground-truth-based postprocessing

was performed.

This is important because EXP005 is intended to establish the **unconstrained structured-field HTR baseline**.

---

# Evaluation Metrics

Recognition was evaluated using:

- Character Error Rate (CER)

- Word Error Rate (WER)

- Exact Field Match

- Compact Exact Match

- Per-field performance

- Document Exact Match

- Paired sample-level transitions

Exact Field Match requires the normalized prediction to equal the normalized ground truth completely.

This metric is particularly important for structured information.

For example:

```text
Ground Truth:
85432

Prediction:
85432.
```

contains the correct digits but is still not an exact structured-field transcription.

---

# Stage A — Raw Aligned Field Recognition

The first condition used the aligned EXP004 field crops directly.

Pipeline:

```text
Aligned Form
        ↓
Frozen Field ROI
        ↓
Raw Field Crop
        ↓
TrOCR
```

The crops retained portions of the printed form-field boundaries.

---

# Raw ROI Results

| Metric | Result |
| - | -: |
| Recognition Cases | 35 |
| Average CER | **33.39%** |
| Average WER | **110.00%** |
| Exact Fields | **2 / 35** |
| Exact Field Match | **5.71%** |
| Exact Documents | **0 / 5** |

Despite successful field recovery in EXP004, exact recognition performance was low.

This established that successful geometric field localization does not guarantee reliable HTR.

---

# Stage A — Raw ROI + Otsu

Because EXP003 found Otsu thresholding beneficial on IAM handwriting, the same preprocessing method was evaluated on the raw structured-field crops.

Pipeline:

```text
Raw Field ROI
        ↓
Otsu Thresholding
        ↓
TrOCR
```

No Otsu parameters were tuned using EXP005 recognition results.

---

# Raw + Otsu Results

| Metric | Result |
| - | -: |
| Average CER | **35.46%** |
| Average WER | **137.86%** |
| Exact Fields | **1 / 35** |
| Exact Field Match | **2.86%** |
| Exact Documents | **0 / 5** |

Compared with the raw condition, Otsu worsened the aggregate results.

Paired CER behavior across the same 35 cases was:

```text
Improved:     10
Unchanged:    14
Worsened:     11
```

Exact transitions were:

```text
Stayed Exact:        1
Recovered Exact:     0
Lost Exact:          1
Stayed Non-Exact:   33
```

Therefore:

```text
Net Exact Change = -1
```

---

# Cross-Domain Preprocessing Observation

EXP003 showed that Otsu improved pretrained TrOCR on the IAM benchmark.

However:

```text
IAM + Otsu
→ improvement

Raw structured-form ROI + Otsu
→ degradation
```

Therefore:

> **A preprocessing method validated on a general handwriting benchmark does not necessarily transfer directly to real structured-form field crops.**

The structured-form crops differ from IAM because they contain:

- printed template lines,

- phone-capture variation,

- homography interpolation,

- short field sequences,

- numeric identifiers,

- punctuation-heavy fields,

- and different whitespace characteristics.

---

# Initial Recognition Error Characteristics

Observed errors included:

- character substitutions,

- digit substitutions,

- missing characters,

- missing digits,

- incorrect separators,

- extra punctuation,

- appended symbols,

- capitalization differences,

- additional words or characters,

- and occasional severe decoding failures.

Examples included predictions conceptually similar to:

```text
Ground Truth: 85432
Prediction:   85432.

Ground Truth: Gilbert
Prediction:   Gilbert -

Ground Truth: 622-458-7340
Prediction:   622-458-7340 )

Ground Truth: 7314214141
Prediction:   7314214141.
```

These examples demonstrate that even semantically close predictions may remain invalid structured-field values.

---

# Repeated-Capture Analysis

Forms 2, 4, and 5 contain identical handwriting photographed under different conditions.

Under the initial Raw and Raw + Otsu conditions, only:

```text
1 / 7 field types
```

produced identical predictions across all three captures.

Consistency rate:

```text
Raw:        14.29%
Raw + Otsu: 14.29%
```

For example, the same ZIP handwriting could produce different predictions across captures.

This suggests:

> **Successful geometric alignment does not make pretrained HTR invariant to real camera-capture variation.**

Differences in illumination, perspective, interpolation, scale, and residual image appearance may continue to influence recognition.

---

# Document-Level Recognition

A document was considered exact only if all seven fields were recognized exactly.

For both initial conditions:

```text
Raw:
0 / 5 exact documents

Raw + Otsu:
0 / 5 exact documents
```

This demonstrates how field-level errors accumulate when complete structured documents are evaluated.

---

# Structured Output

EXP005 also demonstrated that field predictions could be organized into structured JSON.

Example structure:

```json
{
  "name": "...",
  "date_of_birth": "...",
  "id_number": "...",
  "phone": "...",
  "address": "...",
  "city": "...",
  "zip_code": "..."
}
```

This establishes the complete technical path:

```text
Phone Photograph
        ↓
Alignment
        ↓
Field Localization
        ↓
HTR
        ↓
Structured JSON
```

However:

> **Structured output is not equivalent to accurate structured information.**

For example:

```json
{
  "zip_code": "spokenly"
}
```

is structurally assigned to the correct field but semantically invalid as a ZIP code.

This distinction becomes important for later field-aware processing.

---

# Diagnostic Question — Are Template Borders Hurting TrOCR?

Visual inspection of the raw EXP005 crops showed that the extracted regions contained portions of the printed field rectangles.

For example:

```text
┌─────────────────────────────┐
│ Mark Ward                   │
└─────────────────────────────┘
```

These strong printed lines differ substantially from typical IAM handwritten-line images.

Several predictions also contained unexplained punctuation or appended symbols.

Therefore, before concluding that all remaining errors were caused by TrOCR or domain shift, EXP005 tested whether template-border interference was contributing to recognition failure.

---

# Rejected Trial — Fixed 8-Pixel Inner Crop

An initial diagnostic attempted to remove field boundaries using a fixed:

```text
8 pixel inset
```

on all four sides of every ROI.

This rule was declared before recognition evaluation.

However, visual QA showed that the transformation truncated valid handwriting in multiple fields, particularly:

- Address

- City

- ZIP Code

Therefore:

```text
Fixed 8px Inner Crop:
REJECTED BEFORE RECOGNITION
```

No TrOCR results from this configuration were used.

This rejection was based entirely on visual content preservation rather than recognition performance.

---

# Why the 8-Pixel Trial Was Rejected

The experiment was intended to isolate template-border interference.

However, the 8-pixel crop simultaneously changed:

- field dimensions,

- whitespace,

- handwriting scale relative to the canvas,

- and in some cases the handwritten content itself.

Therefore, it did not provide a clean test of border interference.

A better approach was required.

---

# Stage B — Template-Border Suppression

Instead of reducing the field crop dimensions, EXP005-B preserved the complete frozen ROI.

Printed field-line locations were derived from the blank reference template.

The same frozen template-line mask was then applied to each aligned handwritten crop.

Conceptually:

```text
Raw Field ROI
        ↓
Reference-Derived Template-Line Mask
        ↓
Suppress Printed Border Pixels
        ↓
Preserve Original ROI Geometry
        ↓
TrOCR
```

No recognition results were used to define the masks.

---

# Border-Suppression Visual QA

Before recognition, all 35 transformed crops were visually inspected.

The trial passed because:

```text
35 / 35 intended handwritten contents remained present
```

and the original field dimensions were preserved.

Some residual line fragments remained, but no per-sample cleanup or parameter tuning was performed.

The configuration was accepted before recognition results were examined.

---

# EXP005-B Results

| Metric | Result |
| - | -: |
| Average CER | **33.20%** |
| Average WER | **97.86%** |
| Exact Fields | **3 / 35** |
| Exact Field Match | **8.57%** |
| Exact Documents | **0 / 5** |

Compared with the Raw condition:

```text
Raw:
CER          33.39%
WER         110.00%
Exact         2 / 35

Border Suppressed:
CER          33.20%
WER          97.86%
Exact         3 / 35
```

Border suppression therefore provided a modest overall improvement.

---

# EXP005-B Per-Field Results

| Field | Average CER | Exact Fields |
| - | -: | -: |
| Address | 15.92% | 0 / 5 |
| City | 47.38% | 0 / 5 |
| Date of Birth | 56.00% | 0 / 5 |
| ID Number | **8.00%** | **2 / 5** |
| Name | 16.41% | 1 / 5 |
| Phone | 16.67% | 0 / 5 |
| ZIP Code | 72.00% | 0 / 5 |

Several fields improved compared with the Raw condition, especially:

- Address

- ID Number

- Phone

- City

However, DOB and ZIP remained difficult.

Therefore:

> Printed template borders contributed some recognition interference, but border interference alone did not explain the poor structured-field recognition performance.

---

# Stage C — Template-Border Suppression + Otsu

The final condition combined the accepted template-border suppression with the Otsu preprocessing method previously studied in EXP003.

Pipeline:

```text
Aligned Field ROI
        ↓
Template-Border Suppression
        ↓
Otsu Thresholding
        ↓
TrOCR
```

The same:

- 35 field cases,

- field coordinates,

- template-line masks,

- TrOCR model,

- decoding procedure,

- ground truth,

- and evaluation metrics

were retained.

---

# EXP005-C Visual QA

All 35 border-suppressed + Otsu crops were visually inspected before recognition.

The condition was accepted because:

```text
35 / 35 intended handwritten contents remained present
```

Residual template fragments were visible in some cases, but no sample-specific correction or tuning was performed.

---

# EXP005-C Results

| Metric | Result |
| - | -: |
| Average CER | **25.61%** |
| Average WER | **112.14%** |
| Exact Fields | **4 / 35** |
| Exact Field Match | **11.43%** |
| Exact Documents | **0 / 5** |

This condition produced:

- the lowest average CER,

- the highest number of Exact Fields,

- and the highest Exact Field Match rate

among the four evaluated conditions.

---

# EXP005-C Per-Field Results

| Field | Average CER | Average WER | Exact Fields |
| - | -: | -: | -: |
| Address | **13.70%** | 45% | 0 / 5 |
| City | **34.52%** | 120% | 0 / 5 |
| Date of Birth | 40.00% | 320% | 0 / 5 |
| ID Number | **10.00%** | 60% | **2 / 5** |
| Name | 16.41% | 40% | 1 / 5 |
| Phone | **16.67%** | 100% | **1 / 5** |
| ZIP Code | **48.00%** | 100% | 0 / 5 |

Compared with Raw, average CER improved for:

```text
Address
City
ID Number
Phone
ZIP Code
```

Name remained approximately unchanged.

Date of Birth became slightly worse in average CER.

Therefore, the improvement was not uniform across field types.

---

# Four-Condition Comparison

| Condition | Average CER | Average WER | Exact Fields | Exact Field Match |
| - | -: | -: | -: | -: |
| Raw | 33.39% | 110.00% | 2 / 35 | 5.71% |
| Raw + Otsu | 35.46% | 137.86% | 1 / 35 | 2.86% |
| Border Suppressed | 33.20% | **97.86%** | 3 / 35 | 8.57% |
| **Border Suppressed + Otsu** | **25.61%** | 112.14% | **4 / 35** | **11.43%** |

No single condition dominated every metric.

Border Suppression alone produced the lowest average WER.

Border Suppression + Otsu produced:

- the lowest CER,

- the highest Exact Field Match,

- and the highest number of exact fields.

Because exact structured-field transcription is particularly important for the thesis application, Border Suppression + Otsu is selected as the strongest overall recognition-input configuration.

---

# Improvement Relative to Raw Baseline

Raw:

```text
Average CER:       33.39%
Exact Fields:       2 / 35
Exact Field Match:  5.71%
```

Border Suppression + Otsu:

```text
Average CER:       25.61%
Exact Fields:       4 / 35
Exact Field Match: 11.43%
```

Relative CER reduction:

```text
(33.39 - 25.61) / 33.39
≈ 23.3%
```

Exact Field Match approximately doubled:

```text
5.71% → 11.43%
```

However:

```text
Exact Documents:
0 / 5 → 0 / 5
```

Therefore, the improvement is meaningful but still insufficient for reliable end-to-end structured-form recognition.

---

# Important Interaction Between Border Suppression and Otsu

One of the most important EXP005 observations is:

```text
Raw + Otsu
CER = 35.46%
Exact = 1 / 35

Border Suppressed + Otsu
CER = 25.61%
Exact = 4 / 35
```

Otsu was harmful when applied directly to raw structured-form ROIs.

However, after template-line suppression, Otsu became part of the strongest overall configuration.

This suggests:

> **The effectiveness of image preprocessing depends on the visual artifacts present in the field crop.**

In other words, preprocessing methods should not necessarily be evaluated independently from template-specific image cleanup.

---

# Document-Level Results

No evaluated condition produced a completely exact document.

```text
Raw:
0 / 5

Raw + Otsu:
0 / 5

Border Suppressed:
0 / 5

Border Suppressed + Otsu:
0 / 5
```

Therefore:

> Even after improving field-level CER and Exact Field Match, small errors across multiple fields prevented complete structured-form transcription.

This reinforces the importance of document-level evaluation in addition to aggregate CER.

---

# Main EXP005 Findings

EXP005 produced six main findings.

## Finding 1 — Field localization and recognition are separate problems

EXP004 achieved:

```text
35 / 35 field regions recovered
```

while the strongest EXP005 condition achieved only:

```text
4 / 35 exact field predictions
```

Therefore:

> Successful geometric field localization does not guarantee successful handwriting recognition.

---

## Finding 2 — General benchmark preprocessing did not transfer directly

EXP003 showed that Otsu improved TrOCR on IAM.

However:

```text
Raw structured ROI + Otsu
```

performed worse than:

```text
Raw structured ROI
```

Therefore, preprocessing improvements observed on a general HTR benchmark should not automatically be assumed to transfer to structured-form images.

---

## Finding 3 — Template borders contributed recognition interference

Suppressing reference-derived template lines improved:

- WER,

- Exact Field Match,

- and several field-specific CER values.

Therefore, printed form structure can interfere with handwriting recognition even after correct geometric field localization.

---

## Finding 4 — Border suppression changed the effect of Otsu

Otsu alone degraded recognition.

Otsu after border suppression produced the strongest overall CER and Exact Field Match.

Therefore:

> Template cleanup and handwriting preprocessing interact.

This suggests that preprocessing should be evaluated within the complete document-processing context rather than as an isolated operation.

---

## Finding 5 — Camera variation continued to affect recognition

Repeated photographs of the same handwriting produced different predictions.

Therefore:

> Homography alignment reduces geometric variation but does not completely normalize all visual factors relevant to HTR.

---

## Finding 6 — General TrOCR remains insufficient for structured fields

Even under the strongest configuration:

```text
Average CER:       25.61%
Exact Field Match: 11.43%
Exact Documents:    0 / 5
```

The remaining predictions frequently contained errors that conflict with known field semantics and formats.

Examples include:

```text
ZIP CODE
→ unexpected letters or punctuation

PHONE
→ extra symbols / digit errors

DATE OF BIRTH
→ invalid separators or digit sequences

ID NUMBER
→ extra punctuation

CITY
→ appended characters
```

The general pretrained HTR model does not explicitly know what type of information each field represents.

---

# Limitations

EXP005 is an initial structured-form recognition experiment.

Important limitations include:

1. Only five phone captures were evaluated.

2. Only three unique handwritten form instances are represented.

3. Forms 2, 4, and 5 are repeated captures of the same handwriting.

4. Only one structured template was evaluated.

5. The sample size is too small for broad population-level conclusions.

6. TrOCR was not fine-tuned on these structured fields.

7. Template-border suppression was evaluated using the current fixed template only.

8. Residual template-line fragments remained in some transformed crops.

9. No semantic or field-aware validation was used.

10. No language-model or constrained decoding changes were introduced.

11. Exact Match remains highly sensitive to punctuation and formatting errors.

12. Results should therefore be interpreted as a controlled feasibility/baseline study.

---

# What EXP005 Does Not Claim

EXP005 does **not** claim that:

- Border Suppression + Otsu is universally optimal.

- Otsu is always beneficial for structured forms.

- ORB alignment guarantees HTR accuracy.

- pretrained TrOCR is unsuitable for all structured documents.

- the five-form dataset represents broad real-world performance.

- template-border suppression is itself a novel HTR algorithm.

Instead, EXP005 establishes a controlled structured-field recognition baseline and identifies the remaining limitations that motivate the next thesis stage.

---

# Final Configuration Decision

No additional preprocessing methods will be tested within EXP005.

The following pipeline is frozen as the strongest current configuration:

```text
Phone-Captured Form
        ↓
ORB + RANSAC + Homography
        ↓
Aligned Form
        ↓
Frozen Field ROIs
        ↓
Reference-Derived Template-Border Suppression
        ↓
Otsu Thresholding
        ↓
TrOCR
        ↓
Structured Field Predictions
```

This configuration achieved:

```text
Average CER:       25.61%
Exact Field Match: 11.43%
Exact Documents:    0 / 5
```

It will serve as the recognition baseline for the next experiment.

---

# Relevance to the Thesis Contribution

EXP002–EXP005 progressively isolate different components of the structured-form problem.

```text
EXP002
Can pretrained TrOCR recognize handwriting?
        ↓
Baseline + error analysis

EXP003
Can controlled preprocessing improve HTR?
        ↓
Otsu improvement on IAM

EXP004
Can real structured forms be aligned
and their fields localized?
        ↓
5/5 forms aligned
35/35 fields recovered

EXP005
Can those recovered fields be
reliably recognized?
        ↓
Best Exact Field Match = 11.43%
0/5 exact documents
```

The remaining problem is no longer simply:

> Where is the handwritten information?

EXP004 addressed that.

It is also no longer simply:

> Can image preprocessing improve recognition?

EXP003 and EXP005 investigated that.

The remaining question is increasingly:

> **Can knowledge about what each structured field represents be used to improve recognition reliability?**

---

# Connection to Layout-Aware Literature

The LayoutLM literature review reinforced the idea that document understanding involves more than recognizing text in isolation.

Structured documents contain information through:

- text,

- spatial location,

- layout,

- field identity,

- and relationships between document regions.

The current pipeline already knows:

```text
this crop = NAME

this crop = DATE OF BIRTH

this crop = ID NUMBER

this crop = PHONE

this crop = ADDRESS

this crop = CITY

this crop = ZIP CODE
```

However, TrOCR currently receives only the image.

It does not explicitly use this field identity during recognition or validation.

EXP005 therefore provides the empirical motivation for investigating field-aware processing.

---

# Next Research Question

EXP005 motivates the next experiment:

> **Can template-derived field identity and expected field format improve structured handwritten-form recognition over unconstrained pretrained TrOCR?**

Potential field knowledge includes:

```text
NAME
→ primarily alphabetic text

DATE OF BIRTH
→ expected date structure

ID NUMBER
→ expected numeric character set / length

PHONE
→ expected numeric phone format

ADDRESS
→ alphanumeric text

CITY
→ primarily alphabetic text

ZIP CODE
→ digits
→ expected length
```

This information must be introduced through a predefined and reproducible method rather than manually correcting predictions using the ground truth.

---

# Next Experiment

```text
EXP006 — Field-Aware Recognition / Validation
```

Conceptually:

```text
EXP005 Frozen Prediction
        +
Known Field Identity
        +
Expected Field Constraints
        ↓
Field-Aware Processing
        ↓
Validated / Corrected Structured Prediction
        ↓
Comparison Against EXP005 Baseline
```

The experiment should compare:

```text
EXP005
Unconstrained structured-field HTR

        vs.

EXP006
Field-aware structured-field processing
```

using the same ground truth and evaluation metrics where appropriate.

---

# Final EXP005 Status

```text
Ground truth established                         ✓
35 EXP004 field crops verified                   ✓
Raw TrOCR baseline                               ✓
Raw + Otsu                                       ✓
Paired analysis                                  ✓
Repeated-capture analysis                        ✓
Document-level evaluation                        ✓
Structured JSON output                           ✓

Fixed 8px crop visual QA                         ✗ REJECTED

Template-border suppression                      ✓
Border-suppression visual QA                     ✓
Border-suppressed TrOCR                          ✓

Border suppression + Otsu                        ✓
Final four-condition comparison                  ✓
Per-field analysis                               ✓
Final configuration frozen                       ✓
Limitations documented                           ✓
EXP006 research question established             ✓

EXP005                                           COMPLETE
```

---

# Final Conclusion

EXP005 extended the thesis from field localization into end-to-end structured handwritten-field recognition.

Although EXP004 successfully recovered all 35 intended field regions, unconstrained pretrained TrOCR achieved only **5.71% Exact Field Match** on the raw aligned crops.

Directly applying the IAM-selected Otsu preprocessing reduced performance to **2.86% Exact Field Match**, demonstrating that preprocessing improvements do not automatically transfer across domains.

Template-border suppression produced a modest improvement, and combining border suppression with Otsu produced the strongest overall configuration:

```text
Average CER:       25.61%
Exact Field Match: 11.43%
Exact Fields:       4 / 35
Exact Documents:    0 / 5
```

Compared with the raw baseline, this represents approximately a **23.3% relative reduction in average CER** and a doubling of Exact Field Match.

However, recognition remained insufficient for reliable structured information extraction.

The remaining errors frequently violated information already known from the form template, including expected character types and field formats.

Therefore, EXP005 establishes both a stronger structured-field HTR baseline and the empirical motivation for the next thesis stage:

> **investigating whether template-derived field semantics and constraints can improve structured handwritten-form recognition beyond unconstrained general-purpose HTR.**

**EXP005 is complete.**

# Final Fall 2026 Thesis Progress Report

**Reporting Period:** 20 August – 15 December 2026\
**Student:** Aloyson De Costa\
**Program:** Master of Science in Software Engineering\
**Research Area:** Handwritten Text Recognition, Computer Vision, Document AI\
**Thesis Direction:** Template-Aware Handwritten Text Recognition for Structured Forms

---

# 1. Semester Overview

During Fall 2026, my thesis research progressed from understanding and evaluating general handwritten text recognition (HTR) toward developing the initial components of a template-aware structured-form recognition pipeline.

The semester began with studying existing HTR architectures, establishing a reproducible pretrained TrOCR baseline, and understanding its recognition errors on the IAM Handwriting Database.

The research then progressed through controlled image-preprocessing experiments and finally toward complete structured forms through template alignment and fixed-coordinate field recovery.

The overall Fall 2026 progression was:

```text
HTR and Document-AI Literature
        ↓
IAM Dataset Preparation
        ↓
Pretrained TrOCR Baseline
        ↓
Systematic Error Analysis
        ↓
Controlled Image Preprocessing
        ↓
Validation + Held-Out Evaluation
        ↓
Template Alignment
        ↓
Real Phone-Captured Forms
        ↓
Fixed-Coordinate Field Recovery
        ↓
Foundation for Structured Field Recognition
```

By the end of the semester, EXP002, EXP003, and EXP004 were completed and documented.

---

# 2. Research Motivation

The broader thesis investigates handwritten information extraction from fixed-template structured forms.

Examples include:

- application forms,

- banking forms,

- government forms,

- registration forms,

- healthcare forms,

- and other documents containing predefined information fields.

A general handwriting-recognition system typically receives an already-isolated handwriting image:

```text
Handwritten Image
        ↓
HTR Model
        ↓
Recognized Text
```

A structured-form system has additional information and additional challenges.

The broader pipeline is:

```text
Scanned / Photographed Form
        ↓
Template Alignment
        ↓
Field Localization
        ↓
Field Extraction
        ↓
Handwritten Text Recognition
        ↓
Field-Aware Processing
        ↓
Structured Digital Output
```

The research therefore investigates not only recognition accuracy, but also how template structure, field location, field identity, expected content, and document layout can eventually contribute to more reliable handwritten information extraction.

---

# 3. Literature Review

Literature review was conducted alongside implementation so that each experiment was informed by relevant prior work.

## Paper 01 — TrOCR

**TrOCR: Transformer-Based Optical Character Recognition with Pre-trained Models**

This paper introduced the primary pretrained recognition architecture used in the baseline experiments.

Key architecture:

```text
Image
  ↓
Transformer Image Encoder
  ↓
Autoregressive Transformer Decoder
  ↓
Text
```

Important concepts studied included:

- Transformer-based OCR/HTR,

- pretrained visual encoders,

- autoregressive text decoding,

- transfer learning,

- and sequence-level recognition.

This paper motivated the use of:

```text
microsoft/trocr-base-handwritten
```

as the initial pretrained HTR baseline.

---

## Paper 02 — CRNN

**An End-to-End Trainable Neural Network for Image-based Sequence Recognition and Its Application to Scene Text Recognition**

Key architecture:

```text
CNN
  ↓
BiLSTM
  ↓
CTC
  ↓
Text
```

This paper provided an important contrast to TrOCR.

It helped establish the differences between:

- convolutional visual feature extraction,

- recurrent sequence modeling,

- CTC-based decoding,

- and Transformer-based autoregressive recognition.

---

## Paper 03 — FUNSD

**FUNSD: A Dataset for Form Understanding in Noisy Scanned Documents**

FUNSD expanded the research perspective beyond simple OCR.

Important concepts studied included:

- document layout,

- semantic entities,

- QUESTION / ANSWER / HEADER / OTHER entities,

- entity relationships,

- spatial information,

- noisy scanned forms,

- and form understanding.

An important takeaway was:

> Recognizing text is not equivalent to understanding a form.

A structured form also contains information about where text appears, what field it belongs to, and how different entities relate to one another.

---

## Paper 04 — HTR-VT

**HTR-VT: Handwritten Text Recognition with Vision Transformer**

The paper provided another modern Transformer-based HTR architecture.

Conceptually:

```text
Handwritten Image
        ↓
CNN / ResNet-18
        ↓
Transformer Encoder
        ↓
CTC
        ↓
Recognized Text
```

Important concepts included:

- Transformer-based HTR,

- local CNN feature extraction,

- Transformer contextual modeling,

- CTC decoding,

- span feature masking,

- Sharpness-Aware Minimization,

- and data-efficient HTR.

HTR-VT provided an important architectural comparison with TrOCR.

---

## Paper 05 — Character Keypoint-Based Homography Estimation

**Character Keypoint-Based Homography Estimation in Scanned Documents for Efficient Information Extraction**

This paper became directly relevant when the thesis moved from isolated handwriting lines toward complete structured forms.

The paper studies:

```text
Reference Template
        +
Incoming Form
        ↓
Document Alignment
        ↓
Field Extraction
        ↓
Information Recognition
```

Important concepts studied included:

- template alignment,

- character-based keypoints,

- OCR-assisted landmark detection,

- feature correspondence,

- RANSAC,

- homography estimation,

- perspective transformation,

- and fixed-coordinate field extraction.

A central takeaway was:

> For fixed-layout documents, reliable template alignment can transform field localization into a predefined coordinate-extraction problem.

This literature directly informed EXP004.

---

## Paper 06 — LayoutLM

**LayoutLM: Pre-training of Text and Layout for Document Image Understanding**

**Status: In Progress**

LayoutLM was selected as the next literature study because the thesis is now moving from geometric field localization toward semantic field understanding.

The review will focus on:

- why text alone may be insufficient for document understanding,

- two-dimensional spatial/layout information,

- bounding-box representation,

- relationships between text and document position,

- form understanding,

- and how layout/field information may support field-aware recognition.

The LayoutLM review will continue during the winter break.

---

# 4. EXP002 — Pretrained TrOCR Baseline

## Objective

Establish a reproducible general handwritten-text recognition baseline before introducing template-specific information.

Model:

```text
microsoft/trocr-base-handwritten
```

No IAM-specific fine-tuning or additional image preprocessing was used for the baseline.

---

## IAM Dataset Preparation

The IAM Handwriting Database was used for the baseline.

After processing the official writer-independent split definitions and filtering annotations marked with segmentation errors, the usable splits contained:

| Split | Usable Lines |
| - | -: |
| Training | 5,419 |
| Validation | 1,539 |
| Test | 1,480 |

Form-level leakage checks between training, validation, and test sets passed.

---

## Exploratory Evaluation

Before running the complete benchmark, the evaluation pipeline was tested using progressively larger convenience samples:

```text
N = 20
    ↓
N = 50
    ↓
N = 100
```

These runs were used to validate:

- image loading,

- TrOCR inference,

- transcription comparison,

- CER,

- WER,

- Exact Match,

- and result storage.

They were not treated as final benchmark results.

---

## Final EXP002 Result

The complete usable held-out IAM test set was evaluated.

| Metric | Result |
| - | -: |
| Test Samples | 1,480 |
| CER | **3.33%** |
| WER | **8.63%** |
| Exact Match | **56.89%** |
| Exact Predictions | **842 / 1,480** |
| Non-Exact Predictions | **638** |

This became the fixed pretrained TrOCR baseline.

---

# 5. EXP002 — Systematic Error Analysis

Aggregate CER and WER alone do not explain why recognition fails.

Therefore, the 638 non-exact predictions were analyzed systematically.

A reproducible diagnostic sample was created:

```text
50 highest-CER predictions
        +
50 random non-exact predictions
        +
25 low-CER non-exact predictions
        =
125 manually reviewed predictions
```

---

## Error Categories

The manual review identified categories including:

- Character substitution

- Word substitution

- Insertion

- Deletion

- Spacing

- Punctuation

- Capitalization

- Possible handwriting ambiguity

- Possible image-quality issue

- Possible language-generation error

- Other

Multiple categories could be assigned to the same prediction.

Major observed categories included:

| Category | Count | % of Reviewed Samples |
| - | -: | -: |
| Word substitution | 72 | 57.6% |
| Character substitution | 62 | 49.6% |
| Punctuation | 24 | 19.2% |
| Spacing | 21 | 16.8% |
| Capitalization | 1 | 0.8% |

The diagnostic sample intentionally oversampled high- and low-CER cases, so these percentages are not treated as prevalence estimates across all 638 errors.

---

## Main Error-Analysis Findings

Several important observations emerged:

1. Word substitutions were common among severe failures.

2. Character substitutions occurred across different error severities.

3. Low-CER predictions could still fail Exact Match because of only one character, punctuation, or spacing error.

4. Many recognition failures occurred on images that appeared visually clean.

5. Difficult handwriting contributed substantially to severe failures.

6. Low overall CER does not necessarily imply reliable complete-field recognition.

The last observation is particularly relevant to structured fields.

For example:

```text
Ground Truth ID:
7314214141

Prediction:
7314214147
```

may have a very low character error rate but is still an incorrect ID.

Therefore, Exact Match became an important metric for later experiments.

---

# 6. EXP003 — Controlled Image Preprocessing

## Research Question

> Does controlled image preprocessing improve pretrained TrOCR recognition performance on IAM handwriting?

The experiment did not assume that visually cleaner images would automatically improve recognition.

---

# 7. EXP003 — DEV100 Development Experiment

A reproducible 100-sample subset was selected from the IAM validation split:

```text
N = 100
random_state = 42
```

Five conditions were evaluated:

```text
Original
Grayscale
Otsu Thresholding
CLAHE
Denoising
```

The same:

- images,

- model,

- processor,

- decoding procedure,

- and evaluation metrics

were used across conditions.

---

## Visual Preprocessing Study

Ten DEV100 samples were visually inspected.

General observations:

- Original IAM images were already relatively clean.

- Grayscale produced almost no visible change.

- Otsu created the strongest foreground/background separation.

- CLAHE strengthened some faint strokes but could amplify background variation.

- Denoising produced relatively subtle changes.

No preprocessing method was selected based only on visual appearance.

---

## DEV100 Results

| Condition | CER | WER | Exact Match |
| - | -: | -: | -: |
| Original | 2.61% | 7.27% | 62% |
| Grayscale | 2.61% | 7.27% | 62% |
| Otsu | **2.49%** | **6.94%** | **68%** |
| CLAHE | 3.08% | 8.62% | 59% |
| Denoising | 2.79% | 7.55% | 62% |

Otsu was the only condition to improve all three aggregate metrics.

---

# 8. EXP003 — Paired Analysis

Aggregate results were followed by sample-level paired analysis.

| Condition | Improved CER | Unchanged | Worsened | Recovered Exact | Lost Exact | Net Exact |
| - | -: | -: | -: | -: | -: | -: |
| Grayscale | 0 | 100 | 0 | 0 | 0 | 0 |
| Otsu | 13 | 77 | 10 | 8 | 2 | **+6** |
| CLAHE | 5 | 85 | 10 | 2 | 5 | -3 |
| Denoising | 5 | 92 | 3 | 1 | 1 | 0 |

Otsu therefore became the candidate for larger-scale validation.

---

# 9. EXP003 — Full Validation

Otsu was evaluated against Original on all **1,539 usable IAM validation lines**.

| Condition | CER | WER | Exact Match | Exact |
| - | -: | -: | -: | -: |
| Original | 3.22% | 8.24% | 58.48% | 900 |
| Otsu | **2.58%** | **6.96%** | **64.07%** | **986** |

Paired validation analysis showed:

```text
CER Improved:      285
CER Unchanged:   1,131
CER Worsened:      123

Recovered Exact:   139
Lost Exact:         53
Net Exact Gain:    +86
```

Based only on validation evidence, Otsu was selected and frozen before the test set was evaluated.

---

# 10. EXP003 — Held-Out Test Evaluation

The frozen Otsu configuration was evaluated once on the 1,480-line IAM held-out test set.

| Condition | CER | WER | Exact Match | Exact |
| - | -: | -: | -: | -: |
| Original / EXP002 | 3.33% | 8.63% | 56.89% | 842 |
| Otsu | **2.57%** | **7.39%** | **61.96%** | **917** |

Paired test analysis showed:

```text
CER Improved:      251
CER Unchanged:   1,117
CER Worsened:      112

Recovered Exact:   114
Lost Exact:         39
Net Exact Gain:    +75
```

Therefore:

> Under the evaluated experimental configuration, Otsu thresholding provided a reproducible overall improvement in pretrained TrOCR recognition on IAM, although its effect remained sample-dependent.

No further preprocessing selection or parameter tuning was performed using the held-out test set.

---

# 11. EXP004 — Template Alignment

EXP004 marked the transition from isolated handwriting recognition toward complete structured forms.

## Research Question

> Can a fixed-template handwritten form be geometrically aligned to a canonical reference template accurately enough to enable reliable extraction of predefined fields?

The alignment pipeline was:

```text
Reference Template
        +
Incoming Form
        ↓
ORB Feature Detection
        ↓
Feature Matching
        ↓
RANSAC
        ↓
Homography
        ↓
Perspective Warp
        ↓
Aligned Form
```

---

# 12. EXP004 — Controlled Alignment

Five controlled geometric transformations were evaluated:

- Rotation

- Translation

- Scaling

- Perspective

- Combined transformation

Results:

| Distortion | Matches | Inliers | Inlier Ratio | Foreground IoU |
| - | -: | -: | -: | -: |
| Rotation 5° | 770 | 561 | 0.729 | 0.820 |
| Translation | 843 | 807 | 0.957 | 0.903 |
| Scale 0.90 | 629 | 311 | 0.494 | 0.762 |
| Perspective | 720 | 413 | 0.574 | 0.840 |
| Combined | 621 | 340 | 0.548 | 0.708 |

Homography estimation succeeded for all controlled cases.

The experiment also demonstrated that predefined field coordinates that failed on distorted forms became usable after alignment.

---

# 13. EXP004 — Real Phone-Captured Forms

A structured reference form was created containing seven fields:

```text
Name
Date of Birth
ID Number
Phone
Address
City
ZIP Code
```

The clean digital form served as the canonical template.

Printed copies were filled by hand and photographed using a phone.

Five photographs were evaluated with variations in:

- rotation,

- perspective,

- scale,

- camera distance,

- illumination,

- shadows,

- background,

- and handwriting.

---

## Real-Form Alignment Results

| Form | Matches | RANSAC Inliers | Inlier Ratio | Homography |
| - | -: | -: | -: | - |
| Form 1 | 333 | 197 | 0.592 | Success |
| Form 2 | 364 | 229 | 0.629 | Success |
| Form 3 | 311 | 178 | 0.572 | Success |
| Form 4 | 318 | 176 | 0.553 | Success |
| Form 5 | 249 | 80 | 0.321 | Success |

Homography estimation succeeded for:

```text
5 / 5 forms
```

---

# 14. EXP004 — Field-Recovery Evaluation

Seven fixed field regions were defined once on the canonical reference template.

These coordinates were then reused on every aligned form.

Therefore:

```text
5 forms
×
7 fields
=
35 field-recovery cases
```

Each crop was manually reviewed according to whether the intended handwritten content was sufficiently captured for downstream recognition.

Results:

| Measure | Result |
| - | -: |
| Forms | 5 |
| Fields per Form | 7 |
| Total Field Cases | 35 |
| Successfully Recovered | **35** |
| Failed | **0** |
| Field Recovery Rate | **100%** |

A useful observation came from Form 5.

Although its RANSAC inlier ratio was only:

```text
0.321
```

all:

```text
7 / 7
```

fields were still successfully recovered.

Therefore, feature-matching diagnostics alone do not completely determine downstream usability.

Task-oriented field recovery is also an important evaluation criterion.

---

# 15. EXP004 Conclusion

EXP004 established a working template-alignment baseline for the structured-form pipeline.

The progression was:

```text
Controlled Transformations
        ↓
Homography Alignment
        ✓
        ↓
Real Phone-Captured Forms
        ↓
5 / 5 Forms Aligned
        ✓
        ↓
Fixed Template Coordinates
        ↓
35 / 35 Fields Recovered
        ✓
```

The supported conclusion is:

> Under the evaluated fixed-template conditions, ORB feature matching with RANSAC-based homography estimation provided sufficiently accurate alignment to support reliable fixed-coordinate handwritten-field extraction.

This does not establish ORB as universally optimal.

Instead, ORB + RANSAC is retained as the current working alignment baseline unless future experiments expose alignment failures requiring comparison with alternative approaches.

---

# 16. Midterm Review and Research Direction

The Fall midterm review provided an important direction for the remainder of the thesis.

A key point was that the final thesis should clearly demonstrate and document my own research work and contribution rather than only applying existing algorithms.

This feedback influenced the subsequent experimental methodology.

Rather than treating TrOCR, Otsu, ORB, or homography themselves as novel contributions, the research focuses on:

- controlled experimental design,

- systematic model/error analysis,

- validation before held-out evaluation,

- paired sample-level analysis,

- task-oriented alignment evaluation,

- structured pipeline design,

- and eventually evaluating whether template/field information provides measurable recognition benefits.

This will remain a major focus during Spring 2027.

---

# 17. Technical and Research Skills Developed

During Fall 2026, the thesis work strengthened experience with:

## Handwritten Text Recognition

- TrOCR

- Transformer-based HTR

- CTC-based recognition concepts

- sequence recognition

- decoding behavior

## Computer Vision

- OpenCV

- grayscale processing

- thresholding

- CLAHE

- denoising

- ORB feature detection

- descriptor matching

- RANSAC

- homography

- perspective transformation

- image registration

## Experimental Evaluation

- CER

- WER

- Exact Match

- paired sample-level analysis

- diagnostic sampling

- error categorization

- validation/test separation

- field-recovery evaluation

## Research Practice

- literature review

- experiment documentation

- reproducible notebooks

- Git/GitHub research workflow

- experiment result storage

- limitations analysis

- research-question refinement

- baseline vs contribution distinction

---

# 18. Repository and Documentation Progress

The research repository now contains documentation for:

```text
EXP002
Pretrained TrOCR Baseline
        ✓

EXP002
Systematic Error Analysis
        ✓

EXP003
Controlled Image Preprocessing
        ✓

EXP004
Template Alignment
        ✓
```

Supporting materials include:

- experiment notebooks,

- experiment Markdown documentation,

- result CSV files,

- error-analysis annotations,

- figures,

- literature notes,

- preprocessing code,

- alignment code,

- IAM preparation utilities,

- README documentation,

- and periodic progress reports.

Maintaining this documentation has become part of the thesis research methodology and will also support thesis writing during Spring.

---

# 19. End-of-Fall Research Status

At the end of Fall 2026:

```text
HTR Foundations                         ✓
IAM Dataset Preparation                 ✓
TrOCR Baseline                          ✓
Systematic Error Analysis               ✓
Controlled Preprocessing                ✓
Full Validation                         ✓
Held-Out Test Evaluation                ✓
Template Alignment                      ✓
Controlled Alignment Evaluation         ✓
Real Phone-Form Alignment               ✓
Fixed-Coordinate Field Recovery         ✓

Layout-Aware Literature                 IN PROGRESS
Structured Field Recognition            NEXT
Field-Aware Recognition                 PLANNED
Final Thesis Contribution               PLANNED
```

The thesis has therefore moved from:

```text
General HTR
```

toward:

```text
Template-Aware Structured-Form Recognition
```

---

# 20. Winter Break Plan

I plan to continue thesis work during the winter break before the Spring 2027 semester begins.

The immediate goals are:

1. Complete the LayoutLM literature review.

2. Revisit relevant FUNSD concepts from a field/layout perspective.

3. Design EXP005.

4. Establish ground-truth values for the structured forms.

5. Begin connecting EXP004 field extraction with the EXP003 preprocessing and TrOCR pipeline.

6. Organize the Fall results into thesis-ready material.

7. Begin drafting the thesis literature-review and methodology sections.

At the beginning of the Spring semester, I plan to conduct a progress review with my advisor covering:

- Fall 2026 results,

- winter-break progress,

- EXP005 status,

- and the proposed final thesis hypothesis/contribution.

---

# 21. Spring 2027 Research Plan

Spring 2027 will be the final thesis semester.

The major objective is to move from the working components developed during Fall into an end-to-end structured handwritten-form system and experimentally evaluate a focused thesis contribution.

---

## Winter Break / Early January

**Focus:** Preparation for the main Spring experiments.

Planned work:

- Complete LayoutLM literature review.

- Review layout-aware and field-aware document understanding concepts.

- Design EXP005.

- Prepare structured-form ground truth.

- Begin thesis writing.

- Organize Fall experiment results and figures.

- Prepare early-semester advisor review.

---

## January 11 – January 31

### EXP005 — Structured Field Recognition

Target pipeline:

```text
Phone-Captured Form
        ↓
ORB + RANSAC Alignment
        ↓
Aligned Form
        ↓
Fixed Field Extraction
        ↓
Selected Preprocessing
        ↓
TrOCR
        ↓
Field Predictions
        ↓
Structured Output
```

The experiment will reconnect:

```text
EXP003
HTR + preprocessing
```

with:

```text
EXP004
alignment + field localization
```

Evaluation will include:

- field-level CER,

- field-level WER where appropriate,

- Exact Field Match,

- and potentially document-level Exact Match.

The experiment should also distinguish:

```text
Alignment Error
vs.
Extraction Error
vs.
Recognition Error
```

---

# 22. February 2027 — Main Thesis Contribution

After establishing the structured-form baseline, the next goal will be to investigate whether template information can improve recognition reliability.

Potential information includes:

```text
Field Identity
Field Position
Expected Character Set
Expected Length
Expected Format
Semantic Type
```

Examples:

```text
DATE OF BIRTH
→ expected date structure

ZIP CODE
→ expected digits / length

PHONE
→ expected phone-number structure

ID NUMBER
→ expected character set / length

NAME
→ primarily alphabetic text
```

A likely experimental comparison is:

```text
General HTR
        vs.
Template-Aware HTR Pipeline
        vs.
Field-Aware Processing
```

The exact hypothesis will be finalized based on:

- EXP005 results,

- LayoutLM/document-understanding literature,

- related work,

- and advisor feedback.

---

# 23. March 2027 — Main Experiments and Ablation

March will focus on evaluating the final thesis hypothesis.

Possible comparisons include:

```text
Baseline TrOCR
        ↓
+ Otsu Preprocessing
        ↓
+ Template Alignment
        ↓
+ Fixed Field Extraction
        ↓
+ Field-Aware Constraints
```

The objective will be to measure which components contribute measurable improvements.

Evaluation may include:

- CER,

- WER,

- Exact Field Match,

- Document Exact Match,

- field-specific accuracy,

- failure analysis,

- and robustness analysis.

The final experimental contribution should be substantially complete by the end of March or early April.

---

# 24. Early April 2027 — Experiment Freeze

By early April, the major experimental design should be frozen.

The focus will shift from introducing new experiments toward:

- final analysis,

- figures,

- tables,

- ablation results,

- error analysis,

- limitations,

- and thesis interpretation.

New experimental directions should only be introduced if they are necessary to address an important unresolved issue.

---

# 25. Thesis Writing Plan

Because Spring 2027 is the graduating semester, thesis writing will begin early rather than waiting until all experiments are complete.

The planned progression is:

## Winter Break / January

Draft:

- Introduction

- Background

- Literature Review

- Problem Definition

## January – February

Draft:

- Dataset and Experimental Setup

- EXP002 methodology/results

- Error Analysis

- EXP003 methodology/results

- EXP004 methodology/results

## March

Draft:

- EXP005

- final contribution experiment

- ablation studies

- results

- error analysis

## April

Complete:

- Discussion

- Limitations

- Future Work

- Conclusion

- Abstract

- figures/tables

- references

- formatting

## Late April / Early May

Focus on:

- advisor revisions,

- final thesis submission,

- presentation/demo,

- and defense preparation.

---

# 26. Publication Goal

An additional Spring objective is to work toward **one research publication based on the thesis**.

The publication should not simply describe the implementation pipeline.

The target will be to identify a focused research contribution supported by the Spring experiments.

A potential publication structure could include:

```text
Problem
        ↓
Existing HTR Limitation
        ↓
Structured / Template Information
        ↓
Proposed Field-Aware Method
        ↓
Controlled Baselines
        ↓
Ablation Study
        ↓
Quantitative Improvement
        ↓
Error Analysis
```

The exact publication topic and target venue will be determined after the main thesis hypothesis and experimental results are established.

Ideally:

```text
February
→ identify publication contribution

March
→ obtain main experimental results

April
→ prepare initial manuscript

April / May
→ advisor review and submission planning
```

The thesis remains the primary priority, with publication development proceeding alongside it when supported by the research results.

---

# 27. Spring 2027 Timeline Summary

| Period | Primary Goal |
| - | - |
| Winter Break | LayoutLM, EXP005 preparation, begin thesis writing |
| Jan 11–31 | EXP005 end-to-end structured-form baseline |
| February | Field-aware method and final thesis hypothesis |
| March | Main experiments, comparisons, ablation and error analysis |
| Early April | Freeze experiments and finalize results |
| April | Thesis writing, publication draft, figures and revisions |
| Late April / Early May | Final thesis, presentation/demo and defense |

---

# 28. Main Research Goal for Spring

The Fall semester established the major building blocks:

```text
Handwriting Recognition
        ✓
Preprocessing
        ✓
Template Alignment
        ✓
Field Localization
        ✓
```

Spring will focus on integrating and extending them:

```text
Phone-Captured Structured Form
        ↓
Template Alignment
        ↓
Field Extraction
        ↓
Preprocessing
        ↓
HTR
        ↓
Field-Aware Processing
        ↓
Structured Output
```

The primary research goal is to determine whether the structural information available in fixed-template forms can provide a measurable improvement in handwritten information recognition beyond a general-purpose HTR baseline.

---

# 29. Semester Conclusion

Fall 2026 established the experimental and technical foundation for the thesis.

The research progressed from learning and benchmarking existing handwriting-recognition methods to conducting systematic error analysis, validating a preprocessing improvement on held-out data, and developing a working template-alignment pipeline for real phone-captured handwritten forms.

The strongest completed results include:

```text
EXP002
1,480-line IAM baseline
CER         3.33%
WER         8.63%
Exact Match 56.89%

EXP003
Otsu held-out test
CER         2.57%
WER         7.39%
Exact Match 61.96%
Net Exact Gain +75

EXP004
Real phone forms aligned     5 / 5
Fields successfully recovered 35 / 35
```

These experiments establish:

```text
General HTR
        ↓
Characterized Baseline
        ↓
Validated Preprocessing
        ↓
Template Alignment
        ↓
Structured Field Localization
```

The next phase will focus on transforming these components into an end-to-end structured handwritten-form recognition system and identifying a focused, experimentally supported thesis contribution.

The goal for Spring 2027 is therefore not simply to add additional components, but to answer a clear research question about whether **template and field information can measurably improve structured handwritten-form recognition**, while completing the thesis and working toward a publication based on the final research contribution.

# Thesis Progress Report

**Reporting Period:** November 25 – December 8, 2026  
**Student:** Aloyson De Costa

## Progress This Period

During this reporting period, my main focus was **EXP004 — Template Alignment**. I first evaluated template alignment under controlled geometric transformations and then extended the experiment to real phone-captured handwritten forms.

The goal was to determine whether a photographed fixed-template form could be aligned back to a clean digital reference template accurately enough to support reliable fixed-coordinate field extraction.

---

### 1. EXP004 — Controlled Template Alignment

I first evaluated the alignment pipeline using controlled geometric transformations of the reference structured form.

The alignment pipeline used:

```text
Reference Template
        +
Distorted Form
        ↓
ORB Feature Detection
        ↓
Feature Matching
        ↓
RANSAC
        ↓
Homography Estimation
        ↓
Perspective Warping
        ↓
Aligned Form
```

The controlled transformations included:

- 5° rotation,
- translation,
- 0.90 scaling,
- perspective distortion,
- and a combined transformation.

Homography estimation succeeded for all five controlled cases.

### Controlled Alignment Results

| Distortion | Matches | RANSAC Inliers | Inlier Ratio | Foreground IoU |
|---|---:|---:|---:|---:|
| Rotation 5° | 770 | 561 | 0.729 | 0.820 |
| Translation | 843 | 807 | 0.957 | 0.903 |
| Scale 0.90 | 629 | 311 | 0.494 | 0.762 |
| Perspective | 720 | 413 | 0.574 | 0.840 |
| Combined | 621 | 340 | 0.548 | 0.708 |

Translation produced the strongest result, while the combined geometric transformation was the most challenging.

The experiment demonstrated that ORB feature matching with RANSAC and homography could recover useful template alignment under several controlled geometric distortions.

---

### 2. Fixed-Coordinate Field Extraction Demonstration

After alignment, I tested whether predefined coordinates from the reference template could be reused to extract the same field region from distorted forms.

Before alignment, using the reference coordinates directly on transformed documents resulted in displaced, rotated, or incomplete field regions.

After homography alignment, the same fixed coordinates returned the expected field region.

Conceptually:

```text
Distorted Form
      +
Reference Coordinates
      ↓
Incorrect Field Region

          versus

Distorted Form
      ↓
Homography Alignment
      ↓
Reference Coordinate System
      +
Fixed Field Coordinates
      ↓
Correct Field Region
```

This demonstrated the practical role of template alignment in the structured-form pipeline.

---

### 3. EXP004 — Real Phone-Captured Forms

After completing the controlled experiment, I extended EXP004 to a more realistic setting.

I created a fixed structured-information form containing seven fields:

- Name
- Date of Birth
- ID Number
- Phone
- Address
- City
- ZIP Code

A clean digital version of the form was used as the canonical reference template.

I then printed and filled the forms by hand and captured five images using a phone camera.

The images intentionally contained realistic variations such as:

- rotation,
- perspective distortion,
- different camera distances,
- scale variation,
- illumination differences,
- surrounding background,
- and handwritten content that was absent from the blank reference template.

No manual image alignment or correction was performed before the experiment.

---

### 4. Real-Form Homography Results

The same ORB + RANSAC + homography pipeline was evaluated on all five phone-captured forms.

| Form | Matches | RANSAC Inliers | Inlier Ratio | Homography Success |
|---|---:|---:|---:|---|
| Form 1 | 333 | 197 | 0.592 | Yes |
| Form 2 | 364 | 229 | 0.629 | Yes |
| Form 3 | 311 | 178 | 0.572 | Yes |
| Form 4 | 318 | 176 | 0.553 | Yes |
| Form 5 | 249 | 80 | 0.321 | Yes |

Homography estimation succeeded for **all 5/5 real phone-captured forms**.

Forms 1–4 produced relatively consistent RANSAC inlier ratios between approximately 0.55 and 0.63.

Form 5 was the most challenging case and produced the lowest inlier ratio of approximately 0.32 because of stronger perspective and capture variation.

However, successful homography estimation alone does not necessarily indicate whether the alignment is accurate enough for downstream field extraction. Therefore, I also evaluated the actual recovery of the predefined form fields.

---

### 5. Field-Recovery Evaluation

Seven predefined field regions were defined once on the clean digital reference template.

The same coordinates were then applied to each aligned phone-captured form.

This resulted in:

```text
5 forms × 7 fields = 35 field-recovery cases
```

Each resulting field crop was manually reviewed to determine whether the intended handwritten content was sufficiently contained for downstream handwriting recognition.

The results were:

| Measure | Result |
|---|---:|
| Forms evaluated | 5 |
| Fields per form | 7 |
| Total field cases | 35 |
| Successfully recovered | **35** |
| Failed | **0** |
| Field recovery rate | **100%** |

All seven fields were successfully recovered from all five forms.

Importantly, Form 5 successfully recovered all seven fields despite having the lowest RANSAC inlier ratio.

This suggests that feature-matching statistics alone do not completely determine whether an alignment is useful for the downstream task.

---

### 6. EXP004 Final Interpretation

The controlled and real-form experiments demonstrate that the current **ORB + RANSAC + homography** pipeline is sufficient as an initial alignment baseline for the fixed-template structured forms used in this thesis.

The experiment progressed from:

```text
Controlled Synthetic Transformations
        ↓
Successful Homography Alignment
        ↓
Real Phone-Captured Forms
        ↓
5 / 5 Forms Aligned
        ↓
Fixed Template Coordinates
        ↓
35 / 35 Fields Recovered
```

A particularly important finding is that alignment quality should not be evaluated only using feature-matching or homography statistics.

The downstream objective is to recover the correct structured fields. Therefore, field-recovery success provides a more task-oriented measure of whether the estimated alignment is usable.

Based on the current results, ORB + RANSAC will be retained as the working alignment baseline for the next stage rather than introducing additional alignment methods without evidence of a failure requiring them.

---

### 7. Limitations

The current EXP004 evaluation is an initial feasibility study.

The real-form dataset contains only five phone-captured forms based on a single fixed template, and some images contain the same handwritten form captured under different conditions.

Therefore, the 100% field-recovery result should not be interpreted as evidence of universal alignment robustness.

Future failure cases may justify comparison with alternative approaches such as SIFT or character-keypoint-based alignment.

For the current thesis pipeline, however, the results are sufficient to establish a working template-alignment baseline.

---

### 8. EXP004 Status

**EXP004 — Template Alignment is now complete.**

The current structured-form pipeline is:

```text
Phone-Captured Form
        ↓
ORB Feature Matching
        ↓
RANSAC
        ↓
Homography
        ↓
Aligned Form
        ↓
Fixed Template Coordinates
        ↓
Extracted Handwritten Fields
```

This establishes the connection between full-document input and the handwritten-field recognition stage investigated in the earlier TrOCR experiments.

---

### 9. Literature Review

The next paper selected for review is:

**LayoutLM: Pre-training of Text and Layout for Document Image Understanding**  
Yiheng Xu et al., KDD 2020.

The paper is relevant to the next phase of the thesis because it investigates how textual information and two-dimensional document layout can be represented together for document-understanding tasks.

I have started this literature-review direction but have **not yet completed the LayoutLM paper review** during this reporting period.

The main questions I plan to investigate are:

- why text alone may be insufficient for document understanding,
- how spatial/layout information is represented,
- how form understanding differs from general OCR,
- and how known template/field information could support field-aware handwritten recognition in my thesis.

---

## Current Research Interpretation

The thesis has now progressed through:

```text
EXP002
Pretrained TrOCR Baseline
        ✓
        ↓
Systematic Error Analysis
        ✓
        ↓
EXP003
Controlled Image Preprocessing
        ✓
        ↓
Validated Otsu Improvement
        ✓
        ↓
EXP004
Template Alignment
        ✓
        ↓
Real Phone-Captured Forms
        ✓
        ↓
Fixed Field Recovery
        ✓
        ↓
EXP005
Structured Field Recognition
        ← NEXT
        ↓
Field-Aware Processing
        ↓
Structured Output
```

EXP002 and EXP003 established and analyzed the handwriting-recognition baseline.

EXP004 extends the work from isolated handwriting images toward complete structured forms by establishing a working alignment and field-localization pipeline.

The next stage will begin connecting these two parts of the thesis.

---

## Next Steps

For the next research period, I plan to:

1. Complete the LayoutLM literature review with emphasis on document layout and field semantics.
2. Begin **EXP005 — Structured Field Extraction and Handwritten Text Recognition**.
3. Use the EXP004 aligned forms and fixed template coordinates to automatically extract handwritten fields.
4. Apply the selected preprocessing and TrOCR pipeline to the extracted field images.
5. Generate structured outputs associating predictions with field identities such as Name, DOB, ID, Phone, Address, City, and ZIP Code.
6. Establish ground-truth values for the experimental forms and evaluate field-level recognition accuracy.
7. Separate alignment/extraction failures from handwriting-recognition failures.
8. Investigate how known field type and expected format can later support field-aware validation or recognition.

The immediate goal is to build the first end-to-end prototype connecting:

```text
Phone-Captured Structured Form
        ↓
Template Alignment
        ↓
Field Extraction
        ↓
Handwritten Text Recognition
        ↓
Structured Output
```

This will provide the foundation for investigating template-aware and field-aware improvements in the next stage of the thesis.
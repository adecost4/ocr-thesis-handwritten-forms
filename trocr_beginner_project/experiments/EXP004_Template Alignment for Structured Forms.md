# EXP004 — Template Alignment for Structured Handwritten Forms

## Status

**COMPLETE**

Current progress:

```text
Controlled template-alignment setup             ✓
Synthetic geometric transformations             ✓
ORB feature detection and matching              ✓
RANSAC homography estimation                    ✓
Controlled alignment evaluation                 ✓
Fixed-coordinate field demonstration            ✓
Real phone-captured form dataset                ✓
Real-form template alignment                    ✓
Real-form field recovery evaluation             ✓
Final EXP004 conclusion                         ✓
```

---

# Objective

Evaluate whether photographed or geometrically distorted instances of a fixed-template structured form can be aligned to a canonical reference template accurately enough to support reliable fixed-coordinate field extraction.

EXP004 moves the thesis from isolated handwritten-line recognition toward complete structured-form processing.

The experiment focuses specifically on **document alignment and field localization**.

Handwriting recognition is intentionally excluded from the EXP004 evaluation so that alignment and extraction errors can be analyzed independently of HTR errors.

---

# Research Question

> **Can a fixed-template handwritten form be geometrically aligned to a canonical reference template accurately enough to enable reliable extraction of predefined fields?**

---

# Motivation

EXP002 and EXP003 focused primarily on handwriting recognition.

The pipeline at that stage was approximately:

```text
Handwritten Line
        ↓
Image Preprocessing
        ↓
TrOCR
        ↓
Recognized Text
```

However, the broader thesis problem involves complete structured forms.

A photographed or scanned form may contain:

- translation,

- rotation,

- scaling,

- perspective distortion,

- camera-angle variation,

- illumination differences,

- surrounding background,

- and handwritten information at predefined locations.

If fixed field coordinates are applied directly to an unaligned photograph, the resulting crop may not correspond to the intended field.

Therefore, the structured-form pipeline requires an alignment stage:

```text
Incoming Form
        ↓
Template Alignment
        ↓
Canonical Coordinate System
        ↓
Known Field Coordinates
        ↓
Field Extraction
        ↓
Handwriting Recognition
```

EXP004 investigates the alignment and field-localization components of this pipeline.

---

# Literature Motivation

EXP004 was informed by the literature review of:

**Character Keypoint-Based Homography Estimation in Scanned Documents for Efficient Information Extraction**

A central idea from this work is that incoming fixed-template documents can be aligned to a known reference template using geometric transformation estimation.

After alignment, predefined coordinates associated with the reference template can be reused to locate information fields.

The literature therefore motivated the general EXP004 pipeline:

```text
Reference Template
        +
Incoming Form
        ↓
Feature / Keypoint Matching
        ↓
Transformation Estimation
        ↓
Aligned Document
        ↓
Known Field Coordinates
        ↓
Field Extraction
```

EXP004 does not attempt to reproduce the character-keypoint algorithm from the paper.

Instead, ORB feature matching is used as an initial conventional alignment baseline.

---

# Hypotheses

## Null Hypothesis — H0

ORB feature matching with RANSAC-based homography estimation does not provide sufficiently reliable alignment for fixed-coordinate field extraction under the evaluated document transformations and phone-capture conditions.

## Alternative Hypothesis — H1

ORB feature matching with RANSAC-based homography estimation provides sufficiently reliable alignment for predefined template coordinates to recover the intended fields under the evaluated conditions.

---

# Alignment Method

EXP004 uses the following alignment pipeline:

```text
Reference Form
        +
Incoming Form
        ↓
Grayscale Conversion
        ↓
ORB Keypoint Detection
        ↓
ORB Descriptor Extraction
        ↓
Descriptor Matching
        ↓
Match Filtering
        ↓
RANSAC
        ↓
Homography Matrix H
        ↓
Perspective Warp
        ↓
Aligned Form
```

The incoming document is warped into the coordinate system and dimensions of the canonical reference template.

---

# Why ORB Was Used

ORB was selected as the initial alignment baseline because it provides:

- local feature detection,

- descriptor-based matching,

- rotation robustness,

- computational efficiency,

- and direct OpenCV support.

The goal of EXP004 is not to establish ORB as the universally optimal document-registration algorithm.

Instead, the goal is to determine whether a conventional feature-based alignment approach is sufficient to establish the structured-form pipeline before introducing more complex alignment methods.

Alternative approaches such as SIFT or document-specific character-keypoint methods may be investigated later if the baseline exposes significant failure cases.

---

# Evaluation Strategy

EXP004 contains two main stages.

```text
Stage 1
Controlled Synthetic Transformations
        ↓
Verify alignment behavior
        ↓
Measure geometric recovery
        ↓
Demonstrate fixed-coordinate extraction

Stage 2
Real Phone-Captured Handwritten Forms
        ↓
Estimate homography
        ↓
Align to clean digital template
        ↓
Apply predefined field coordinates
        ↓
Evaluate field recovery
```

The two stages serve different purposes.

Stage 1 provides controlled geometric evaluation.

Stage 2 evaluates whether the same approach remains usable when the incoming image differs from the reference due to handwriting and realistic camera-capture conditions.

---

# Reference Structured Form

A fixed structured-information form was created containing seven fields:

1. Name

2. Date of Birth

3. ID Number

4. Phone

5. Address

6. City

7. ZIP Code

The clean digital form serves as the canonical reference template.

The reference contains fixed:

- printed labels,

- field rectangles,

- page border,

- header information,

- and field positions.

These structural elements provide visual features that can be matched between the reference template and incoming filled forms.

---

# Stage 1 — Controlled Template Alignment

## Purpose

Before testing real phone photographs, the alignment pipeline was evaluated under known controlled geometric transformations.

This establishes whether the implementation behaves correctly before introducing handwriting, camera perspective, illumination changes, and background variation.

---

# Controlled Transformations

Five controlled conditions were evaluated:

```text
rotation_5deg
translation
scale_0.90
perspective
combined
```

The combined condition contains multiple geometric changes simultaneously.

---

# Stage 1 Metrics

The controlled experiment records:

- number of feature matches,

- number of RANSAC inliers,

- RANSAC inlier ratio,

- homography success,

- image similarity diagnostics,

- and foreground overlap.

The RANSAC inlier ratio is:

```text
RANSAC Inlier Ratio =
Number of RANSAC Inliers
------------------------
Number of Accepted Matches
```

Higher values indicate that a larger proportion of accepted feature correspondences agree with the estimated homography.

---

# Stage 1 Results

| Distortion | Matches | RANSAC Inliers | Inlier Ratio | Foreground IoU |
| - | -: | -: | -: | -: |
| Rotation 5° | 770 | 561 | 0.729 | 0.820 |
| Translation | 843 | 807 | 0.957 | 0.903 |
| Scale 0.90 | 629 | 311 | 0.494 | 0.762 |
| Perspective | 720 | 413 | 0.574 | 0.840 |
| Combined | 621 | 340 | 0.548 | 0.708 |

Homography estimation succeeded for all five controlled transformations.

---

# Stage 1 Interpretation

Translation produced the strongest controlled alignment result:

```text
Inlier Ratio ≈ 0.96
Foreground IoU ≈ 0.90
```

Rotation and perspective distortion also produced strong foreground overlap after alignment.

Scaling was more challenging:

```text
Inlier Ratio ≈ 0.49
Foreground IoU ≈ 0.76
```

The combined transformation produced the lowest foreground overlap:

```text
Foreground IoU ≈ 0.71
```

However, homography estimation still succeeded.

The controlled experiment therefore demonstrated that the baseline alignment pipeline can recover useful document geometry under several synthetic transformation conditions.

---

# Fixed-Coordinate Field Demonstration

The practical purpose of document alignment is not simply to maximize image similarity.

The main downstream requirement is:

> **Can predefined template coordinates recover the intended information field after alignment?**

A DATE OF BIRTH field region was used as an initial demonstration.

Before alignment:

```text
Distorted Form
        +
Reference Field Coordinates
        ↓
Displaced / Rotated Field Crop
```

After alignment:

```text
Distorted Form
        ↓
Homography Alignment
        ↓
Reference Coordinate System
        +
Same Field Coordinates
        ↓
Correct Field Region
```

The experiment visually demonstrated that the same fixed coordinates became usable after alignment.

---

# Stage 1 Conclusion

The controlled experiment established that:

1. ORB detected sufficient document features under all evaluated transformations.

2. RANSAC successfully estimated a homography in all controlled cases.

3. Perspective warping restored useful correspondence with the reference template.

4. Fixed field coordinates became usable after alignment.

However, Stage 1 uses transformed versions of the same underlying digital form.

Therefore, it does not test several important real-world differences such as:

- handwritten content,

- camera capture,

- shadows,

- illumination differences,

- surrounding background,

- paper texture,

- and natural perspective variation.

This motivated Stage 2.

---

# Stage 2 — Real Phone-Captured Form Alignment

## Research Question

> **Can the alignment pipeline still recover the reference coordinate system when the incoming document is a real phone photograph of a handwritten filled form?**

---

# Real-Form Dataset

Five phone photographs were collected from printed and handwritten versions of the structured-information form.

The clean digital blank form remained the canonical reference.

The photographs intentionally contained variation in:

- rotation,

- camera angle,

- perspective,

- camera distance,

- document scale,

- illumination,

- shadows,

- surrounding background,

- and handwritten content.

No manual geometric correction was applied to the photographs before alignment.

---

# Real-Form Experimental Design

For every phone photograph:

```text
Clean Digital Template
        +
Filled Phone Photograph
        ↓
ORB Features
        ↓
Descriptor Matching
        ↓
RANSAC
        ↓
Homography
        ↓
Warp into Template Coordinates
        ↓
Aligned Filled Form
```

The same alignment procedure was applied to all five forms.

No form-specific manual alignment was performed.

---

# Stage 2 Alignment Results

| Form | Reference Keypoints | Moving Keypoints | Matches | RANSAC Inliers | Inlier Ratio | Homography |
| - | -: | -: | -: | -: | -: | - |
| Form 1 | 4,724 | 5,000 | 333 | 197 | 0.592 | Success |
| Form 2 | 4,724 | 5,000 | 364 | 229 | 0.629 | Success |
| Form 3 | 4,724 | 5,000 | 311 | 178 | 0.572 | Success |
| Form 4 | 4,724 | 5,000 | 318 | 176 | 0.553 | Success |
| Form 5 | 4,724 | 5,000 | 249 | 80 | 0.321 | Success |

Homography estimation succeeded for:

```text
5 / 5 forms
```

---

# Real-Form Alignment Interpretation

Forms 1–4 produced relatively consistent RANSAC inlier ratios:

```text
approximately 0.55 – 0.63
```

Form 5 produced the lowest ratio:

```text
0.321
```

This form represented the most challenging capture condition, with stronger perspective and illumination variation.

However:

> Homography success or RANSAC inlier ratio alone does not determine whether the resulting alignment is useful for the downstream structured-form task.

Therefore, field recovery was evaluated directly.

---

# Fixed Template Field Coordinates

Seven field regions were defined once on the clean reference template.

```text
NAME
DATE OF BIRTH
ID NUMBER
PHONE
ADDRESS
CITY
ZIP CODE
```

The fixed reference coordinates were:

```python
FIELD_ROIS = {
    "NAME": (413, 216, 1074, 304),
    "DATE OF BIRTH": (413, 392, 1074, 480),
    "ID NUMBER": (413, 568, 1074, 656),
    "PHONE": (413, 744, 1074, 832),
    "ADDRESS": (413, 919, 1074, 1008),
    "CITY": (413, 1096, 1074, 1184),
    "ZIP CODE": (413, 1272, 1074, 1360),
}
```

These coordinates were frozen before field-recovery evaluation.

They were not manually adjusted for individual forms.

---

# Field-Recovery Protocol

Each aligned form was cropped using exactly the same seven template coordinates.

Therefore:

```text
5 Forms
×
7 Fields
=
35 Field-Recovery Cases
```

Each resulting crop was manually reviewed.

A field was marked:

```text
PASS
```

when the intended handwritten content was sufficiently contained in the extracted region for downstream HTR.

A field was marked:

```text
FAIL
```

when meaningful field content was:

- cropped out,

- substantially displaced,

- replaced by content from another field,

- or otherwise unsuitable for downstream recognition.

Perfect visual centering was **not** required.

The criterion was task-oriented:

> Is the recovered crop usable by the downstream handwriting-recognition stage?

---

# Field-Recovery Results

| Measure | Result |
| - | -: |
| Forms | 5 |
| Fields per Form | 7 |
| Total Field Cases | 35 |
| Successfully Recovered | **35** |
| Failed | **0** |
| Field Recovery Rate | **100%** |

Every predefined field was successfully recovered from every evaluated phone-captured form.

---

# Field Recovery by Form

| Form | Fields Recovered | Total Fields | Recovery Rate |
| - | -: | -: | -: |
| Form 1 | 7 | 7 | 100% |
| Form 2 | 7 | 7 | 100% |
| Form 3 | 7 | 7 | 100% |
| Form 4 | 7 | 7 | 100% |
| Form 5 | 7 | 7 | 100% |

---

# Important Form 5 Observation

Form 5 produced:

```text
Matches:       249
RANSAC Inliers: 80
Inlier Ratio:  0.321
```

This was substantially lower than the other forms.

Nevertheless:

```text
Field Recovery:
7 / 7
```

Therefore:

> **A lower RANSAC inlier ratio did not necessarily imply downstream field-extraction failure in this experiment.**

This is an important task-oriented finding.

Feature-matching statistics are useful diagnostics, but alignment should ultimately be evaluated according to whether the downstream structured-form operation succeeds.

---

# Cross-Stage EXP004 Summary

| Stage | Input | Cases | Main Result |
| - | - | -: | - |
| Controlled Alignment | Synthetic geometric transformations | 5 | Homography succeeded for all |
| Real-Form Alignment | Phone-captured handwritten forms | 5 | Homography succeeded for all |
| Field Recovery | Fixed ROIs on aligned real forms | 35 | **35/35 successfully recovered** |

The overall progression was:

```text
Reference Template
        ↓
Controlled Transformations
        ↓
Alignment Feasibility Established
        ↓
Real Phone-Captured Forms
        ↓
5 / 5 Homographies
        ↓
Fixed Field Coordinates
        ↓
35 / 35 Fields Recovered
```

---

# Final EXP004 Conclusion

EXP004 investigated whether template alignment can provide a stable coordinate system for structured handwritten-form processing.

The experiment first established alignment behavior under controlled geometric transformations and then extended the same ORB + RANSAC + homography pipeline to real phone-captured handwritten forms.

Homography estimation succeeded for all five real forms despite variation in:

- perspective,

- rotation,

- scale,

- camera distance,

- illumination,

- background,

- and handwritten content.

Most importantly, all **35 predefined field regions were successfully recovered** after alignment.

Therefore, the supported conclusion is:

> **Under the evaluated fixed-template conditions, ORB feature matching with RANSAC-based homography estimation provides sufficiently accurate alignment to support reliable fixed-coordinate handwritten-field extraction.**

The experiment does **not** establish that ORB is universally optimal or that the current pipeline will succeed for every document, template, or capture condition.

Instead, EXP004 establishes a working alignment baseline for the next structured-form stage of the thesis.

---

# Limitations

1. Only five real phone-captured forms were evaluated.

2. All forms use one fixed structured-information template.

3. Some phone captures contain the same handwritten form photographed under different conditions.

4. The experiment represents an initial feasibility study rather than a large-scale robustness benchmark.

5. The field-recovery assessment is currently based on manual PASS/FAIL review.

6. Stronger perspective distortion, blur, occlusion, cropped document boundaries, or severe lighting changes may produce different results.

7. ORB was used as the initial baseline and was not compared systematically against SIFT or character-keypoint methods.

8. EXP004 evaluates alignment and field localization but does not yet evaluate recognition accuracy on the extracted handwritten fields.

---

# Why SIFT Was Not Added at This Stage

The purpose of EXP004 is not to identify the globally optimal document-registration algorithm.

The current ORB baseline successfully:

```text
Aligned real forms:  5 / 5
Recovered fields:   35 / 35
```

Therefore, introducing additional alignment algorithms solely for comparison would increase experimental scope without currently addressing an observed failure.

Alternative alignment approaches remain relevant if later experiments expose conditions where the current baseline fails.

---

# Relevance to the Thesis Contribution

ORB, RANSAC, and homography are established computer-vision techniques.

EXP004 is therefore **not** presented as a new document-registration algorithm.

The contribution of this stage is the design and evaluation of the alignment component within the broader template-aware handwritten-form pipeline.

In particular, EXP004 establishes:

1. a canonical template coordinate system,

2. a reproducible alignment procedure,

3. predefined structured field regions,

4. task-oriented field-recovery evaluation,

5. and separation between alignment errors and downstream handwriting-recognition errors.

This separation is important for the thesis because a complete structured-form system may fail for different reasons:

```text
Input Form
    ↓
Alignment Failure
```

or:

```text
Successful Alignment
        ↓
Field Extraction Failure
```

or:

```text
Successful Alignment
        ↓
Successful Field Extraction
        ↓
HTR Recognition Failure
```

EXP004 establishes the first two components so that later experiments can isolate recognition-related errors more clearly.

---

# Alignment Decision

Based on the current evidence:

| Alignment Method | Decision |
| - | - |
| ORB + RANSAC + Homography | **Adopt as current baseline** |
| SIFT | Not required unless future failure motivates comparison |
| Character-keypoint alignment | Literature-informed future alternative |

The current alignment configuration is now frozen as the working baseline for the next experiment.

---

# Next Thesis Stage

EXP004 is complete.

The next experiment will focus on:

```text
EXP005 — Structured Field Recognition
        ↓
Aligned Form
        ↓
Fixed Field Extraction
        ↓
Selected Otsu Preprocessing
        ↓
TrOCR
        ↓
Field-Level Predictions
        ↓
Structured Output
```

EXP005 will reconnect the structured-form alignment work from EXP004 with the handwriting-recognition baseline developed in EXP002 and EXP003.

The primary goal will be to determine how accurately the complete pipeline can convert a photographed handwritten structured form into structured digital information.

The next stage will also begin investigating how known field identity and expected field format can support later **field-aware recognition and validation**.

---

# Literature Direction

Before or alongside EXP005, the next literature review will focus on:

**LayoutLM: Pre-training of Text and Layout for Document Image Understanding**\
Yiheng Xu et al., KDD 2020.

The purpose is not necessarily to adopt LayoutLM directly.

Instead, the literature review will investigate:

- why text alone may be insufficient for document understanding,

- how two-dimensional layout information is represented,

- how semantic field identity relates to document understanding,

- and how known template structure could support field-aware recognition in the current thesis.

---

# Final EXP004 Status

```text
Research question defined                         ✓
Literature motivation established                 ✓
Reference structured form created                 ✓
ORB alignment pipeline implemented                ✓
Controlled transformations evaluated              ✓
Controlled homography analysis                    ✓
Fixed-coordinate field demonstration              ✓
Real phone-captured forms collected               ✓
Real-form homography evaluation                   ✓
Fixed field coordinates frozen                    ✓
35 field-recovery cases evaluated                 ✓
Task-oriented alignment analysis                  ✓
Limitations documented                            ✓
Alignment baseline frozen                         ✓
Final conclusion                                  ✓

EXP004                                            COMPLETE
```

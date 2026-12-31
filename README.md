# Handwritten Text Recognition for Structured Forms

**Master's Thesis Research | Computer Vision • Deep Learning • Document AI**

This repository contains my Master's thesis research on **Handwritten Text Recognition (HTR) for structured documents**, particularly fixed-template forms such as banking and government forms.

The research investigates whether structural information available in fixed-template forms—such as field location, field type, expected content, and document layout—can improve handwritten text recognition compared with general-purpose HTR approaches.

> **Experimental Research Complete — December 2026**  
> The main experimental pipeline has been frozen and evaluated on 22 previously unseen writers (154 field cases). Current work focuses on thesis writing, advisor review, and publication preparation.

---

## Research Objective

The objective of this research is to develop and evaluate a **template-aware handwritten text recognition pipeline** for extracting handwritten information from predefined fields in structured forms.

Beyond developing a functional OCR/HTR system, the thesis aims to identify and experimentally evaluate a focused research hypothesis that provides a measurable improvement over baseline approaches.

---

## Current Research Questions

Current research questions include:

- How well does pretrained TrOCR perform on offline handwritten text?
- What types of errors dominate pretrained TrOCR recognition failures?
- How do Transformer-based HTR approaches differ from CNN/RNN/CTC approaches?
- Does controlled image preprocessing improve TrOCR recognition accuracy?
- Can fixed-template information improve field-level recognition?
- Can field-specific constraints reduce recognition errors?
- Can layout and field context improve Exact Match accuracy for structured handwritten fields?

These questions are being refined through literature review, baseline experiments, systematic error analysis, and controlled experiments.

---

## Proposed Thesis Pipeline

```text
Scanned / Photographed Form
            |
            v
     Template Alignment
            |
            v
       Field Extraction
            |
            v
 Handwritten Text Recognition
            |
            v
   Field-Aware Processing
            |
            v
      Structured Output
```

The research has established and evaluated an end-to-end **template-aware structured-form HTR pipeline**, including preprocessing, template alignment, fixed-field localization, TrOCR recognition, deterministic field-aware normalization, format validation, and structured output.

---

# Current Research Status

The project has progressed from general handwritten-line recognition to a complete development-stage fixed-template structured-form pipeline. The current method is now frozen before evaluation on a new unseen handwritten-form dataset.

```text
EXP002 — TrOCR IAM Baseline                         ✓
        ↓
Systematic Error Analysis                           ✓
        ↓
EXP003 — Controlled Preprocessing                   ✓
        ↓
Validated Otsu Improvement                          ✓
        ↓
EXP004 — Template Alignment                         ✓
        ↓
Real Phone Forms + Fixed Field Recovery (35/35)     ✓
        ↓
EXP005 — Structured Field Recognition               ✓
        ↓
EXP006-A — Field-Aware Validation / Normalization   ✓
        ↓
Final Pipeline Freeze                               ✓
        ↓
Expanded Unseen Evaluation (22 writers / 154 fields) ✓
        ↓
Residual Error Analysis + Statistical Analysis       ✓
        ↓
Major Experimental Research Freeze                    ✓
        ↓
Thesis / Publication Writing                          CURRENT
```

The original five phone captures are treated as development/feasibility data. The final evaluation used 22 new handwritten forms from 22 writers collected after the method freeze.

---

# EXP002 — Pretrained TrOCR Baseline

The first formal baseline experiment evaluates:

```text
microsoft/trocr-base-handwritten
```

on the IAM Handwriting Database without additional IAM-specific fine-tuning or image preprocessing.

After filtering IAM line annotations marked with segmentation errors, the usable writer-independent splits contained:

| Split | Usable Lines |
|---|---:|
| Training | 5,419 |
| Validation | 1,539 |
| Test | 1,480 |

The complete usable test set was evaluated.

## EXP002 Results

| Metric | Result |
|---|---:|
| Test Samples | **1,480** |
| Average CER | **3.33%** |
| Average WER | **8.63%** |
| Exact Matches | **842 / 1,480** |
| Exact Match Rate | **56.89%** |
| Non-Exact Predictions | **638** |

This result is used as the fixed pretrained TrOCR baseline for future experiments.

---

# EXP002 — Systematic Error Analysis

The 638 non-exact predictions were used as the population for systematic error analysis.

A reproducible diagnostic sample of **125 predictions** was manually reviewed:

```text
50 highest-CER failures
+
50 random non-exact failures
+
25 low-CER non-exact failures
=
125 manually reviewed predictions
```

## Error Categories

| Error Category | Count | % of Reviewed Samples |
|---|---:|---:|
| Word substitution | 72 | 57.6% |
| Character substitution | 62 | 49.6% |
| Punctuation | 24 | 19.2% |
| Spacing | 21 | 16.8% |
| Capitalization | 1 | 0.8% |

Multiple categories could be assigned to one prediction, so percentages do not sum to 100%.

### Main Observations

- Word substitutions dominated the highest-CER failures.
- Character substitutions were common across all diagnostic groups.
- Low-CER but non-exact predictions frequently contained small character or spacing differences.
- 68% of the 50 highest-CER samples were manually classified as difficult handwriting.
- Many recognition failures occurred on images that appeared visually good.
- A low aggregate CER does not necessarily imply high Exact Match accuracy.

This distinction is particularly important for structured fields such as:

```text
Student ID
Account Number
Date
Phone Number
Name
```

where even a single incorrect character may make the extracted value incorrect.

> The 125 samples form a targeted diagnostic sample and are not a representative random sample of all 638 failures.

---

# EXP003 — Controlled Image Preprocessing

**Status: COMPLETE**

EXP003 evaluated Original, Grayscale, Otsu thresholding, CLAHE, and denoising using a validation-first protocol. Otsu was the only tested condition that improved CER, WER, and Exact Match simultaneously on DEV100, and the decision was then validated on the full IAM validation split before a single held-out test evaluation.

## Final EXP003 Results

| Dataset | Original CER | Otsu CER | Original WER | Otsu WER | Original Exact | Otsu Exact |
|---|---:|---:|---:|---:|---:|---:|
| DEV100 | 2.61% | **2.49%** | 7.27% | **6.94%** | 62.00% | **68.00%** |
| Full Validation | 3.22% | **2.58%** | 8.24% | **6.96%** | 58.48% | **64.07%** |
| Held-Out Test | 3.33% | **2.57%** | 8.63% | **7.39%** | 56.89% | **61.96%** |

Held-out paired analysis produced **114 recovered exact predictions**, **39 lost exact predictions**, and a **net gain of 75 exact predictions**.

> Under the evaluated configuration, Otsu thresholding provides a reproducible overall improvement in pretrained TrOCR recognition on IAM, while remaining sample-dependent.

Detailed documentation:

```text
trocr_beginner_project/experiments/EXP003_preprocessing.md
```

---

# EXP004 — Template Alignment for Structured Forms

**Status: COMPLETE**

EXP004 moved the thesis from isolated handwritten lines to complete fixed-template forms. The alignment baseline uses:

```text
Reference Template
        +
Incoming Form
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
Field Extraction
```

## Stage 1 — Controlled Alignment

Rotation, translation, scaling, perspective, and combined synthetic transformations were evaluated. Homography estimation succeeded for all five controlled conditions. Foreground IoU ranged from approximately **0.71 to 0.90**.

## Stage 2 — Real Phone-Captured Forms

Five handwritten forms were photographed using a phone under variations in perspective, rotation, scale, camera distance, illumination, and background.

| Form | Matches | RANSAC Inliers | Inlier Ratio | Homography |
|---|---:|---:|---:|---|
| Form 1 | 333 | 197 | 0.592 | Success |
| Form 2 | 364 | 229 | 0.629 | Success |
| Form 3 | 311 | 178 | 0.572 | Success |
| Form 4 | 318 | 176 | 0.553 | Success |
| Form 5 | 249 | 80 | 0.321 | Success |

Homography estimation succeeded for **5/5 forms**.

Seven fixed template fields were then evaluated on every aligned form:

```text
Name
Date of Birth
ID Number
Phone
Address
City
ZIP Code
```

This produced **35 field-recovery cases**, and all **35/35 fields were sufficiently recovered for downstream HTR**.

An important observation was that Form 5 had the lowest RANSAC inlier ratio (0.321) but still recovered all seven fields. This supports evaluating alignment using downstream field recovery rather than feature-matching statistics alone.

ORB + RANSAC + homography is therefore frozen as the current alignment baseline.

Detailed documentation:

```text
trocr_beginner_project/experiments/EXP004_template_alignment.md
```

---

# EXP005 — Structured Field Recognition

**Status: COMPLETE**

EXP005 connected the EXP004 aligned field crops to pretrained TrOCR and evaluated four controlled field-recognition conditions: raw crops, raw + Otsu, template-border suppression, and template-border suppression + Otsu.

The strongest configuration was **template-border suppression + Otsu**:

| Metric | Result |
|---|---:|
| Average CER | **25.61%** |
| Average WER | **112.14%** |
| Exact Fields | **4 / 35** |
| Exact Field Match | **11.43%** |
| Exact Documents | **0 / 5** |

The key finding was that successful localization did not guarantee successful recognition: EXP004 recovered all 35/35 fields, while EXP005-C recognized only 4/35 fields exactly.

Detailed documentation:

```text
trocr_beginner_project/experiments/EXP005_structured_field_recognition.md
```

---

# EXP006-A — Field-Aware Validation and Deterministic Normalization

**Status: COMPLETE**

EXP006-A tested whether known field identity and predefined field-format constraints could improve the frozen EXP005-C predictions without retraining TrOCR and without using ground truth for correction.

| Metric | EXP005-C | EXP006-A |
|---|---:|---:|
| Average CER | 25.61% | **15.17%** |
| Average WER | 112.14% | **62.14%** |
| Exact Fields | 4 / 35 | **17 / 35** |
| Exact Field Match | 11.43% | **48.57%** |
| Format-valid Fields | 11 / 35 | **27 / 35** |
| Exact Documents | 0 / 5 | 0 / 5 |

Paired analysis showed **13 recovered exact fields, 0 lost exact fields, 17 CER improvements, and 0 CER regressions**.

These are development-set results, not final held-out performance. They motivate the current thesis contribution direction: combining template-derived geometric structure and field identity with general pretrained HTR.

Detailed documentation:

```text
trocr_beginner_project/experiments/EXP006A_field_aware_validation.md
trocr_beginner_project/experiments/FINAL_PIPELINE_CONFIG.md
```

---

# Final Unseen Evaluation

**Status: COMPLETE**

After EXP006-A and the final pipeline configuration were frozen, the method was evaluated on a new dataset containing **22 previously unseen writers, 22 forms, and 154 field cases**. No recognition parameters, field coordinates, preprocessing settings, or field-aware rules were changed based on these evaluation predictions.

## Alignment and Field Recovery

| Metric | Result |
|---|---:|
| Forms | 22 |
| Successful Homographies | **22 / 22 (100%)** |
| Expected Field Crops | 154 |
| Recovered Field Crops | **154 / 154 (100%)** |

## Frozen EXP005-C vs EXP006-A

| Metric | EXP005-C | EXP006-A |
|---|---:|---:|
| Average CER | 51.55% | **32.35%** |
| Average WER | 170.24% | **96.75%** |
| Exact Fields | 8 / 154 | **57 / 154** |
| Exact Field Match | 5.19% | **37.01%** |
| Format-valid Fields | 27 / 154 | **102 / 154** |
| Exact Documents | 0 / 22 | 0 / 22 |

Paired analysis produced **49 recovered exact fields, 0 lost exact fields, 82 CER improvements, 71 unchanged cases, and only 1 CER regression**. McNemar's exact test for Exact Field Match produced **p ≈ 3.55 × 10^-15**.

The final evaluation therefore confirmed that the field-aware improvement generalized beyond the 35-field development set, although absolute recognition performance was lower on the larger unseen-writer dataset.

## Residual Error Analysis

After EXP006-A, 57/154 fields were exact, leaving **97 residual non-exact fields**. All 97 were manually classified.

| Error Category | Count | Percentage |
|---|---:|---:|
| Substitution | 40 | 41.24% |
| Insertion / Noise | 29 | 29.90% |
| Numeric Confusion | 12 | 12.37% |
| Capitalization | 7 | 7.22% |
| Deletion | 4 | 4.12% |
| Spacing | 3 | 3.09% |
| Normalization Limitation | 1 | 1.03% |
| Schema Variation | 1 | 1.03% |

**81/97 (83.5%)** of residual errors were dominated by substitution, insertion/noise, or numeric confusion. No residual failure was primarily attributed to crop/alignment failure. This indicates that the remaining bottleneck is primarily HTR recognition rather than geometric localization or simple formatting.

Detailed final results:

```text
trocr_beginner_project/experiments/FINAL_RESULTS.md
```

---

# Literature Review

## Paper 01 — TrOCR

**TrOCR: Transformer-Based Optical Character Recognition with Pre-trained Models**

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

Provides the pretrained recognition architecture used for EXP002.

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

Provides an important CNN/RNN/CTC baseline architecture for sequence recognition.

---

## Paper 03 — FUNSD

**FUNSD: A Dataset for Form Understanding in Noisy Scanned Documents**

Introduces document-understanding concepts beyond OCR:

- spatial layout
- semantic entities
- question-answer relationships
- entity linking
- noisy scanned forms

FUNSD is relevant to the structured-form component of the thesis.

---

## Paper 04 — HTR-VT

**HTR-VT: Handwritten Text Recognition with Vision Transformer**

Key architecture:

```text
Handwritten Image
        ↓
CNN / ResNet-18
        ↓
Transformer Encoder
        ↓
CTC
        ↓
Text
```

Important concepts studied:

- data-efficient Transformer HTR
- CNN local feature extraction
- Transformer contextual modeling
- span feature masking
- Sharpness-Aware Minimization (SAM)
- CTC decoding
- encoder-only Transformer recognition

HTR-VT provides an important alternative to TrOCR because it demonstrates that Transformer-based HTR does not necessarily require an autoregressive Transformer decoder or large-scale external pretraining.

---

## Paper 05 — Document Alignment / Homography

**Character Keypoint-Based Homography Estimation in Scanned Documents for Efficient Information Extraction**

This paper motivated the transition from handwritten-line recognition to reference-template alignment, homography estimation, and fixed-coordinate field extraction used in EXP004.

---

## Paper 06 — LayoutLM

**LayoutLM: Pre-training of Text and Layout for Document Image Understanding**

**Status: COMPLETE**

The review reinforced the thesis direction that document understanding depends not only on recognized text but also on two-dimensional layout, field identity, and document structure. These ideas directly informed the field-aware processing investigated in EXP006-A.

---

# Architecture Progression

The literature currently provides three useful recognition paradigms:

```text
CRNN
CNN → BiLSTM → CTC
        │
        ▼
HTR-VT
CNN → Transformer Encoder → CTC
        │
        ▼
TrOCR
Transformer Encoder → Transformer Decoder
```

FUNSD extends the research beyond recognition toward:

```text
OCR
 ↓
Layout
 ↓
Entities
 ↓
Relationships
 ↓
Form Understanding
```

Together, these papers support the progression toward structured handwritten-form recognition.

---

# Evaluation Metrics

Current experiments use:

### Character Error Rate

```text
CER
```

Measures character-level transcription errors.

### Word Error Rate

```text
WER
```

Measures word-level transcription errors.

### Exact Match / Field Accuracy

```text
1 = complete prediction matches ground truth
0 = mismatch
```

Exact Match is especially important for structured forms because a prediction can have low CER while still containing an incorrect field value.

---

# Technologies

## Currently Using

- Python
- PyTorch
- Hugging Face Transformers
- TrOCR
- OpenCV
- Pandas
- NumPy
- Matplotlib
- JiWER
- Pillow
- Jupyter Notebook
- VS Code
- Git / GitHub

## Research Components

- IAM Handwriting Database
- CER / WER / Exact Match
- systematic OCR error analysis
- image preprocessing
- Transformer-based HTR
- CTC-based HTR
- document understanding
- ORB feature matching
- RANSAC homography estimation
- fixed-template alignment
- fixed-coordinate field localization

## Current / Next

- Thesis drafting and advisor review
- Publication manuscript preparation
- Defense preparation and final revisions

The major experimental research, expanded unseen evaluation, statistical analysis, and residual-error analysis are complete.

Potential future work includes TrOCR fine-tuning, CRNN/HTR-VT comparisons, LayoutLM-style models, additional OCR architectures, and broader noise/robustness studies.

---

# Research Progress

## Completed

- [x] Thesis research direction and repository setup
- [x] EXP002 pretrained TrOCR IAM baseline
- [x] EXP002 systematic error analysis
- [x] EXP003 controlled preprocessing + held-out evaluation
- [x] EXP004 template alignment and 35/35 field recovery
- [x] LayoutLM literature review
- [x] EXP005 structured field recognition
- [x] EXP005 template-border suppression + Otsu selection
- [x] EXP006-A deterministic field-aware normalization / validation
- [x] Structured JSON output
- [x] Final pipeline configuration frozen

## Final Evaluation Completed

- [x] Collected 22 unseen handwritten forms from 22 writers
- [x] Froze evaluation ground truth before final metrics
- [x] Ran frozen pipeline without retuning
- [x] 22/22 forms aligned successfully
- [x] 154/154 field regions recovered
- [x] Final EXP005-C vs EXP006-A comparison
- [x] Paired and statistical analysis
- [x] Per-field and document-level evaluation
- [x] Manual taxonomy of all 97 residual errors
- [x] `FINAL_RESULTS.md`
- [x] Major experimental research frozen

## Currently Working On

- [ ] Thesis writing and advisor review
- [ ] Publication manuscript preparation
- [ ] Demo and defense preparation

---

# Repository Structure

```text
ocr-thesis-handwritten-forms/
│
├── papers/
│   ├── 01_trocr.md
│   ├── 02_crnn.md
│   ├── 03_funsd.md
│   ├── 04_htr_vt.md
│   ├── 05_document_alignment_homography.md
│   └── 06_layoutlm.md
│
├── docs/
│
├── notebooks/
│
├── trocr_beginner_project/
│   ├── data/
│   ├── notebooks/
│   ├── experiments/
│   ├── outputs/
│   ├── results/
│   ├── src/
│   └── tests/
│
└── README.md
```

> Large research datasets and copyrighted papers are not stored directly in this repository.

---

# Experiment Tracking

Each experiment is documented with:

- Research question / hypothesis
- Dataset
- Model and configuration
- Data preparation
- Preprocessing
- Evaluation protocol
- CER / WER / Exact Match
- Results
- Error analysis
- Limitations
- Conclusion
- Next experiment

Current experiment progression:

```text
EXP002 — Pretrained TrOCR on IAM                  ✓
        ↓
Systematic Error Analysis                         ✓
        ↓
EXP003 — Controlled Image Preprocessing           ✓
        ↓
EXP004 — Template Alignment                       ✓
        ↓
EXP005 — Structured Field Recognition             ✓
        ↓
EXP006-A — Field-Aware Processing                 ✓
        ↓
Final Pipeline Freeze                             ✓
        ↓
Expanded Unseen Evaluation (22 writers / 154 fields) ✓
        ↓
Final Statistical + Residual Error Analysis         ✓
        ↓
Major Experimental Research Freeze                  ✓
```

---

# Current Thesis Contribution Direction

The completed development and unseen-evaluation experiments support the focused research question:

> **Can template-derived geometric structure and predefined field identity/format information improve structured handwritten-form recognition beyond general pretrained HTR without retraining the underlying recognition model?**

The development evidence was:

```text
EXP004
35 / 35 fields localized
        ↓
EXP005-C
CER = 25.61%
Exact Field Match = 11.43%
        ↓
EXP006-A
CER = 15.17%
Exact Field Match = 48.57%
Recovered Exact = +13
Lost Exact = 0
```

The frozen method was subsequently evaluated on 22 unseen writers / 154 field cases. Final Exact Field Match improved from **5.19% to 37.01%**, CER decreased from **51.55% to 32.35%**, 49 exact fields were recovered with 0 lost, and McNemar's exact test produced **p ≈ 3.55 × 10^-15**. These results provide the final experimental evidence for the thesis claim.

---

# Current Focus

**December 2026 — Winter Break**

> The expanded unseen evaluation and residual-error analysis are complete. The primary focus now shifts to thesis writing, advisor review, publication preparation, and defense preparation.

```text
EXP002–EXP006-A Development Experiments          ✓
Final Pipeline Configuration                     ✓ FROZEN
        ↓
22 New Handwritten Forms / Writers                ✓
        ↓
Frozen Ground Truth + Frozen Pipeline              ✓
        ↓
Final Evaluation (154 Fields)                      ✓
        ↓
Paired / Statistical / Residual Error Analysis     ✓
        ↓
Research Freeze                                    ✓
        ↓
Thesis + Publication                               ← CURRENT
```

---

# Research Roadmap

| Period | Research Focus |
|---|---|
| Aug–Sep 2026 | HTR foundations, TrOCR, CRNN, IAM |
| Oct 2026 | IAM baseline, systematic error analysis, preprocessing |
| Oct–Nov 2026 | Template alignment and field extraction |
| Nov–Dec 2026 | Structured-form recognition, field-aware contribution, pipeline freeze |
| Winter Break | Expanded unseen evaluation and final research analysis |
| Jan–Feb 2027 | Thesis drafting, advisor revisions, publication preparation |
| Mar 2027 | Target defense preparation / defense, subject to advisor and program requirements |
| Apr–May 2027 | Buffer for final revisions, submission, and graduation requirements |

---

# Dataset Reference

## IAM Handwriting Database

The IAM Handwriting Database is used for offline handwritten-text recognition experiments.

The dataset contains scanned English handwriting with form-, line-, and word-level annotations.

Official dataset:

https://fki.tic.heia-fr.ch/databases/iam-handwriting-database

The IAM dataset itself is **not distributed through this repository**.

Users must obtain IAM separately and comply with the dataset's license and usage requirements.

---

# Reproducibility

The repository tracks:

- source code
- experiment notebooks
- experiment definitions
- metric implementations
- small result files
- error-analysis annotations
- figures
- literature notes

Large research datasets such as IAM are intentionally excluded from Git.

Local IAM manifests can be regenerated using the provided preparation scripts.

---

# Disclaimer

This repository contains ongoing academic research as part of a Master's thesis.

The major experimental phase is complete. Final thesis conclusions are based on the frozen evaluation of 22 unseen writers / 154 field cases; broader generalization beyond the evaluated fixed-template setting remains future work.
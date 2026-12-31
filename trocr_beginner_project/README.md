# Experiments

## EXP002 — Pretrained TrOCR on IAM

EXP002 evaluates:

```text
microsoft/trocr-base-handwritten
```

on IAM handwritten text lines without additional IAM-specific fine-tuning or image preprocessing.

The experiment progressed through:

```text
N=20
  ↓
N=50
  ↓
N=100
  ↓
Writer-independent IAM test evaluation
```

---

### Exploratory Results

| Samples | Average CER | Average WER | Exact Match |
|---:|---:|---:|---:|
| 20 | 2.39% | 5.99% | 75% |
| 50 | 1.08% | 2.81% | 86% |
| 100 | 1.15% | 3.68% | 81% |

These runs were used to validate the evaluation pipeline.

They should not be interpreted as the final IAM baseline because they use convenience subsets of the IAM manifest.

---

## EXP002 — Formal IAM Test Evaluation

After validating the pipeline, the corrected IAM manifest and writer-independent split definitions were used.

The IAM line annotations contained:

```text
Total annotations: 13,353
status=ok:          11,344
status=err:          2,009
Missing images:          0
```

Only samples marked:

```text
status=ok
```

were retained.

The generated usable splits contained:

| Split | Defined | Usable |
|---|---:|---:|
| Train | 6,161 | 5,419 |
| Validation | 1,840 | 1,539 |
| Test | 1,861 | 1,480 |

All excluded split IDs were verified to correspond to `status=err`.

No unexpected `status=ok` IDs were missing.

Form-level overlap checks also passed between the generated training, validation, and test sets.

---

### Final EXP002 Baseline

The complete usable test set was evaluated:

```text
Samples:      1,480
CER:          3.33%
WER:          8.63%
Exact Match:  56.89%
Exact:        842 / 1,480
Non-exact:    638
```

This is the fixed pretrained TrOCR baseline for subsequent experiments.

Detailed documentation:

```text
experiments/EXP002_iam_trocr_baseline.md
```

---

# EXP002 — Systematic Error Analysis

The 638 non-exact predictions were used for systematic error analysis.

A reproducible diagnostic sample was created:

```text
50 highest-CER errors
+
50 random non-exact errors
+
25 low-CER non-exact errors
=
125 manually reviewed samples
```

The manually reviewed fields include:

```text
id
ground_truth
prediction
cer
wer
selection_group
error_category
image_quality
handwriting_difficulty
notes
```

### Error Categories

| Error Category | Count | % of Reviewed Samples |
|---|---:|---:|
| Word substitution | 72 | 57.6% |
| Character substitution | 62 | 49.6% |
| Punctuation | 24 | 19.2% |
| Spacing | 21 | 16.8% |
| Capitalization | 1 | 0.8% |

Multiple categories may occur in one prediction.

The diagnostic sample deliberately oversamples high- and low-CER cases, so these percentages should not be interpreted as prevalence estimates across all 638 failures.

### Main Findings

- Word substitutions dominated severe high-CER failures.
- Character substitutions were common across the diagnostic sample.
- Low-CER failures frequently involved small character or spacing differences.
- 68% of the 50 highest-CER samples were manually classified as difficult handwriting.
- Many recognition failures occurred on images that appeared visually good.
- CER alone does not fully describe whether an entire field or line is correct.

Detailed documentation:

```text
experiments/EXP002_error_analysis.md
```

Notebook:

```text
notebooks/03_exp002_error_analysis.ipynb
```

Results:

```text
results/exp002/
├── exp002_error_analysis.csv
├── error_category_summary.csv
└── figures/
    ├── exp002_error_categories.png
    ├── exp002_categories_by_group.png
    └── exp002_handwriting_difficulty.png
```

---

# EXP003 — Controlled Image Preprocessing

**Status: COMPLETE**

EXP003 evaluated whether conventional image preprocessing improves pretrained TrOCR recognition performance using a validation-first protocol.

## Cross-Stage Results

| Dataset | Original CER | Otsu CER | Original WER | Otsu WER | Original Exact | Otsu Exact |
|---|---:|---:|---:|---:|---:|---:|
| DEV100 | 2.61% | **2.49%** | 7.27% | **6.94%** | 62.00% | **68.00%** |
| Full Validation | 3.22% | **2.58%** | 8.24% | **6.96%** | 58.48% | **64.07%** |
| Held-Out Test | 3.33% | **2.57%** | 8.63% | **7.39%** | 56.89% | **61.96%** |

Held-out paired analysis:

```text
Improved CER:      251
Unchanged CER:   1,117
Worsened CER:      112
Recovered Exact:   114
Lost Exact:         39
Net Exact Gain:    +75
```

Otsu was selected using validation evidence, frozen, and then evaluated on the held-out IAM test set.

Detailed documentation:

```text
experiments/EXP003_preprocessing.md
```

Notebook:

```text
notebooks/04_exp003_preprocessing.ipynb
```

---

# EXP004 — Template Alignment for Structured Forms

**Status: COMPLETE**

EXP004 evaluates whether fixed-template forms can be aligned to a canonical digital reference accurately enough for predefined field extraction.

## Alignment Pipeline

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
Perspective Warp
        ↓
Aligned Form
        ↓
Fixed Field Coordinates
```

## Stage 1 — Controlled Transformations

| Distortion | Matches | Inliers | Inlier Ratio | Foreground IoU |
|---|---:|---:|---:|---:|
| Rotation 5° | 770 | 561 | 0.729 | 0.820 |
| Translation | 843 | 807 | 0.957 | 0.903 |
| Scale 0.90 | 629 | 311 | 0.494 | 0.762 |
| Perspective | 720 | 413 | 0.574 | 0.840 |
| Combined | 621 | 340 | 0.548 | 0.708 |

Homography estimation succeeded for all five controlled conditions.

## Stage 2 — Real Phone-Captured Forms

| Form | Matches | Inliers | Inlier Ratio | Homography |
|---|---:|---:|---:|---|
| Form 1 | 333 | 197 | 0.592 | Success |
| Form 2 | 364 | 229 | 0.629 | Success |
| Form 3 | 311 | 178 | 0.572 | Success |
| Form 4 | 318 | 176 | 0.553 | Success |
| Form 5 | 249 | 80 | 0.321 | Success |

Homography estimation succeeded for **5/5 forms**.

Seven fixed fields were evaluated on every aligned form:

```text
Name
Date of Birth
ID Number
Phone
Address
City
ZIP Code
```

Field-recovery result:

```text
Forms:                 5
Fields per form:       7
Total field cases:    35
Recovered:            35
Failed:                0
Field recovery:      100%
```

Form 5 produced the lowest RANSAC inlier ratio (0.321) but still recovered all 7 fields, demonstrating why downstream field recovery is a useful task-oriented alignment measure.

Current decision:

```text
ORB + RANSAC + Homography → freeze as current alignment baseline
```

Detailed documentation:

```text
experiments/EXP004_template_alignment.md
```

Notebook:

```text
notebooks/05_exp004_template_alignment.ipynb
```

---

# EXP005 — Structured Field Recognition

**Status: COMPLETE**

EXP005 connected the aligned fixed-template fields to TrOCR and evaluated four recognition conditions. The strongest development configuration was **template-border suppression + Otsu**.

| Metric | EXP005-C Result |
|---|---:|
| Fields | 35 |
| Average CER | **25.61%** |
| Average WER | **112.14%** |
| Exact Fields | **4 / 35** |
| Exact Field Match | **11.43%** |
| Exact Documents | **0 / 5** |

Detailed documentation:

```text
experiments/EXP005_structured_field_recognition.md
```

Notebook:

```text
notebooks/06_exp005_structured_field_recognition.ipynb
```

---

# EXP006-A — Field-Aware Validation and Deterministic Normalization

**Status: COMPLETE**

EXP006-A applies predefined field identity and format constraints to frozen EXP005-C predictions. The transformations are deterministic and do not use ground truth to guess missing or incorrectly recognized characters.

| Metric | EXP005-C | EXP006-A |
|---|---:|---:|
| Average CER | 25.61% | **15.17%** |
| Average WER | 112.14% | **62.14%** |
| Exact Fields | 4 / 35 | **17 / 35** |
| Exact Field Match | 11.43% | **48.57%** |
| Format-valid | 11 / 35 | **27 / 35** |
| Exact Documents | 0 / 5 | 0 / 5 |

Paired development analysis:

```text
Recovered Exact: 13
Stayed Exact:     4
Lost Exact:       0
Net Exact Gain: +13

CER Improved:    17
CER Unchanged:   18
CER Worsened:     0
```

These results motivate the thesis contribution but are explicitly treated as development results because the rules were developed while inspecting these cases.

Detailed documentation:

```text
experiments/EXP006A_field_aware_validation.md
experiments/FINAL_PIPELINE_CONFIG.md
```

Notebook:

```text
notebooks/07_exp006_field_aware_validation.ipynb
```

---

# Final Evaluation — COMPLETE

The pipeline was frozen before evaluating a new dataset containing **22 forms from 22 previously unseen writers × 7 fields = 154 field cases**. No pipeline parameters or field-aware rules were changed based on the final predictions.

## Alignment / Recovery

```text
Forms aligned:        22 / 22 (100%)
Field crops recovered:154 / 154 (100%)
```

## Final EXP005-C vs EXP006-A

| Metric | EXP005-C | EXP006-A |
|---|---:|---:|
| Average CER | 51.55% | **32.35%** |
| Average WER | 170.24% | **96.75%** |
| Exact Fields | 8 / 154 | **57 / 154** |
| Exact Field Match | 5.19% | **37.01%** |
| Format-valid | 27 / 154 | **102 / 154** |
| Exact Documents | 0 / 22 | 0 / 22 |

Paired final analysis:

```text
CER Improved:      82
CER Unchanged:     71
CER Worsened:       1

Recovered Exact:   49
Lost Exact:          0
Net Exact Gain:    +49

McNemar exact p: ≈ 3.55 × 10^-15
```

## Residual Error Analysis

All **97 remaining non-exact fields** were manually classified:

| Category | Count | % |
|---|---:|---:|
| Substitution | 40 | 41.24% |
| Insertion / Noise | 29 | 29.90% |
| Numeric Confusion | 12 | 12.37% |
| Capitalization | 7 | 7.22% |
| Deletion | 4 | 4.12% |
| Spacing | 3 | 3.09% |
| Normalization Limitation | 1 | 1.03% |
| Schema Variation | 1 | 1.03% |

**83.5%** of residual failures were dominated by substitution, insertion/noise, or numeric confusion. No residual case was primarily classified as crop/alignment failure.

Detailed final interpretation is recorded in:

```text
experiments/FINAL_RESULTS.md
```

---

# Experiment Outputs

Experiment outputs are stored separately to preserve reproducibility.

```text
outputs/
├── exp002/
│   ├── n20/
│   ├── n50/
│   ├── n100/
│   └── iam_test/
│
├── exp003/
│   ├── dev100/
│   ├── full_validation/
│   └── held_out_test/
│
├── exp004/
│   ├── aligned/
│   ├── fields/
│   ├── figures/
│   └── real_phone/
│
└── final_evaluation/
    ├── exp005c_predictions.csv
    ├── exp006a_predictions.csv
    ├── final_field_metrics.csv
    ├── final_summary.csv
    ├── paired_analysis.csv
    ├── per_field_summary.csv
    ├── document_summary.csv
    ├── field_recovery_status.csv
    ├── structured_outputs.json
    ├── FINAL_EVALUATION_RESULTS.json
    ├── final_error_taxonomy.csv
    ├── error_category_summary.csv
    └── error_category_by_field.csv
```

EXP002 output files include:

```text
predictions.csv
best_predictions.csv
worst_predictions.csv
summary.json
```

Analyzed research results are stored separately:

```text
results/
└── exp002/
    ├── exp002_error_analysis.csv
    ├── error_category_summary.csv
    └── figures/
```

This distinction is intentional:

```text
outputs = raw experiment outputs

results = analyzed research findings
```

---

### EXP003 — Complete

- [x] DEV100 controlled preprocessing comparison
- [x] Paired sample-level analysis
- [x] Full IAM validation evaluation
- [x] Otsu preprocessing decision frozen
- [x] Held-out IAM test evaluation
- [x] Final EXP003 conclusion

### EXP004 — Complete

- [x] Controlled geometric alignment
- [x] ORB + RANSAC + homography pipeline
- [x] Fixed-coordinate field demonstration
- [x] Five real phone-captured forms evaluated
- [x] 5/5 successful homographies
- [x] Seven fixed field ROIs defined
- [x] 35/35 field-recovery cases passed
- [x] ORB alignment baseline frozen
- [x] Final EXP004 conclusion

### EXP005 — Complete

- [x] Structured field crops connected to TrOCR
- [x] Raw / Otsu / border-suppressed / border-suppressed+Otsu comparison
- [x] Ground-truth field evaluation
- [x] Per-field and document-level analysis
- [x] Structured output
- [x] Final EXP005 conclusion

### EXP006-A — Complete

- [x] Predefined field schemas
- [x] Deterministic normalization
- [x] Format validation
- [x] Paired EXP005-C comparison
- [x] Per-field analysis
- [x] Validation-only diagnostic
- [x] Structured JSON with provenance
- [x] Final EXP006-A conclusion
- [x] Final pipeline frozen

### Final Evaluation / Research Freeze — Complete

- [x] 22 unseen writers / forms collected
- [x] 154 field cases with frozen ground truth
- [x] Frozen pipeline executed without retuning
- [x] 22/22 alignment success
- [x] 154/154 field recovery
- [x] Final paired / statistical analysis
- [x] Per-field and document-level evaluation
- [x] Manual taxonomy of 97 residual failures
- [x] Final research results frozen
- [x] `FINAL_RESULTS.md`

### Current / Next

- [ ] Thesis writing and advisor review
- [ ] Publication manuscript preparation
- [ ] Demo / defense preparation

---

## Research Progression

```text
EXP002 — TrOCR IAM Baseline                    ✓
        ↓
Systematic Error Analysis                      ✓
        ↓
EXP003 — Controlled Preprocessing              ✓
        ↓
EXP004 — Template Alignment                    ✓
        ↓
35 / 35 Development Fields Recovered           ✓
        ↓
EXP005 — Structured Field Recognition          ✓
        ↓
EXP006-A — Field-Aware Processing              ✓
        ↓
Final Pipeline Freeze                          ✓
        ↓
Expanded Unseen Evaluation (22 / 154)          ✓
        ↓
Final Statistical + Error Analysis             ✓
        ↓
Research Freeze                                ✓
        ↓
Thesis / Publication                           CURRENT
```

EXP004–EXP006 established the development-stage end-to-end pipeline. The frozen final evaluation on 22 unseen writers confirmed that the field-aware improvement generalized beyond the development cases. The major experimental research is now complete; the current priority is thesis writing, advisor review, publication preparation, and defense preparation.

# Final Thesis Evaluation Results

## Template-Aware Handwritten Text Recognition for Structured Forms

**Status:** FINAL EVALUATION COMPLETE\
**Research Status:** FROZEN\
**Evaluation Date:** December 29, 2026

---

# 1. Purpose

This document records the final experimental results of the thesis research on **template-aware handwritten text recognition for fixed-layout structured forms**.

The final evaluation was conducted only after the recognition pipeline and field-aware processing rules had been frozen.

The evaluation therefore follows the sequence:

```text
Development Experiments
EXP002 → EXP003 → EXP004 → EXP005 → EXP006-A
        ↓
Final Pipeline Freeze
        ↓
Previously Unseen Evaluation Forms
        ↓
Final Evaluation
        ↓
Residual Error Analysis
        ↓
Research Freeze
```

The final evaluation is intentionally separated from the earlier development experiments.

---

# 2. Final Research Question

The final evaluation addresses the following research question:

> **Can template-derived geometric structure and predefined field identity/format constraints improve the reliability of pretrained handwriting recognition on fixed-layout structured forms without retraining the underlying HTR model?**

The evaluation compares:

```text
EXP005-C
Frozen General Structured-Field HTR Baseline

        vs.

EXP006-A
Frozen Field-Aware Deterministic Processing
```

on previously unseen handwritten forms.

---

# 3. Final Frozen Pipeline

The final evaluated pipeline is:

```text
Phone-Captured Structured Form
        ↓
ORB Feature Matching
        ↓
RANSAC Homography
        ↓
Template Alignment
        ↓
Fixed Template-Based Field Extraction
        ↓
Reference-Derived Template-Border Suppression
        ↓
Otsu Thresholding
        ↓
Pretrained TrOCR
microsoft/trocr-base-handwritten
        ↓
Raw Structured-Field Prediction
        ↓
Known Field Identity
        ↓
Deterministic Field-Aware Normalization
        ↓
Field-Format Validation
        ↓
Structured Output
```

No TrOCR fine-tuning was performed.

No final-evaluation prediction was manually corrected.

---

# 4. Development vs Final Evaluation

## Development / Feasibility Set

The structured-form development experiments used:

```text
5 phone-captured forms
3 unique handwritten form instances
7 fields per form
35 field cases
```

This dataset was used during:

- EXP004 template alignment,

- EXP005 structured-field recognition,

- EXP005 preprocessing decisions,

- EXP006-A field-aware rule development,

- and feasibility/error analysis.

Because this data influenced method development, it is not treated as the final held-out evaluation set.

---

## Final Evaluation Set

A new evaluation dataset was collected after the pipeline configuration was frozen.

The final dataset contains:

```text
22 forms
22 writers
7 fields per form
154 field cases
```

The evaluated fields are:

1. NAME

2. DATE OF BIRTH

3. ID NUMBER

4. PHONE

5. ADDRESS

6. CITY

7. ZIP CODE

The evaluation set contains natural handwriting variation across writers as well as variation in:

- handwriting style,

- capitalization,

- spacing,

- separators,

- numeric writing,

- field length,

- camera perspective,

- illumination,

- rotation,

- and positioning.

Some collected values intentionally fall outside assumptions made by the frozen field schema. These cases are retained and identified as `SCHEMA_VARIATION` rather than being modified to fit the method.

---

# 5. Ground-Truth Protocol

Ground truth was frozen before the final evaluation metrics were accepted.

Two representations were retained where appropriate:

```text
ground_truth_written
```

representing the collected handwritten value, and:

```text
ground_truth_canonical
```

representing the structured canonical form when deterministic canonicalization was justified.

The ground truth was not modified based on TrOCR predictions.

All initially uncertain `REVIEW` cases were manually resolved before the final run.

The final dataset contained:

```text
PASS                148
SCHEMA_VARIATION      6
REVIEW                 0
------------------------
TOTAL                 154
```

---

# 6. Template Alignment Results

The frozen EXP004 alignment method used:

```text
ORB
+
Descriptor Matching
+
RANSAC
+
Homography
```

The final unseen evaluation produced:

| Metric | Result |
| - | -: |
| Evaluation Forms | 22 |
| Successful Homographies | **22 / 22** |
| Alignment Success Rate | **100%** |

All 22 previously unseen forms successfully produced a homography.

Visual QA confirmed that the aligned forms were mapped sufficiently to the reference geometry for fixed-coordinate field extraction.

---

# 7. Field-Recovery Results

Each aligned form contains seven predefined field regions.

Therefore:

```text
22 forms × 7 fields = 154 expected field crops
```

Final field-recovery result:

| Metric | Result |
| - | -: |
| Expected Field Cases | 154 |
| Recovered Field Cases | **154** |
| Failed Field Cases | **0** |
| Field Recovery | **100%** |

No residual error in the final manual taxonomy was primarily classified as a crop/alignment failure.

This supports the conclusion that the main remaining bottleneck occurs after geometric localization.

---

# 8. EXP005-C — Frozen Recognition Baseline

The frozen recognition baseline consists of:

```text
Template Alignment
        ↓
Fixed Field ROI
        ↓
Template-Border Suppression
        ↓
Otsu
        ↓
Pretrained TrOCR
```

This condition represents general structured-field HTR without field-aware post-recognition processing.

## Final EXP005-C Results

| Metric | Result |
| - | -: |
| Field Cases | 154 |
| Average CER | **51.55%** |
| Average WER | **170.24%** |
| Exact Fields | **8 / 154** |
| Exact Field Match | **5.19%** |
| Format-Valid Fields | **27 / 154** |
| Format-Valid Rate | **17.53%** |
| Exact Documents | **0 / 22** |

The baseline therefore demonstrated that successful alignment and field extraction alone were not sufficient for reliable structured-field transcription.

---

# 9. EXP006-A — Field-Aware Processing

EXP006-A applies predefined deterministic processing based on the known identity of each field.

Examples include:

```text
ZIP CODE
→ expected five-digit numeric structure

PHONE
→ expected phone-number structure

DATE OF BIRTH
→ expected date structure

ID NUMBER
→ expected numeric structure

NAME / CITY
→ primarily alphabetic text
```

The system may:

- remove edge noise,

- remove obvious trailing punctuation,

- normalize spacing where defined,

- canonicalize phone separators when all ten digits are already recognized,

- canonicalize date separators when all required digits are already present,

- and retain exact required digits when no character inference is required.

The system does not:

- invent missing characters,

- use ground truth for correction,

- perform test-value lookup,

- use city/name dictionaries,

- or manually repair individual predictions.

---

# 10. Final EXP006-A Results

| Metric | EXP005-C | EXP006-A |
| - | -: | -: |
| Average CER | 51.55% | **32.35%** |
| Average WER | 170.24% | **96.75%** |
| Exact Fields | 8 / 154 | **57 / 154** |
| Exact Field Match | 5.19% | **37.01%** |
| Format-Valid Fields | 27 / 154 | **102 / 154** |
| Format-Valid Rate | 17.53% | **66.23%** |
| Exact Documents | 0 / 22 | 0 / 22 |

The frozen field-aware method therefore substantially improved all major field-level aggregate metrics.

---

# 11. Relative Improvement

## Character Error Rate

CER decreased from:

```text
51.55%
```

to:

```text
32.35%
```

Relative CER reduction:

```text
(51.55 - 32.35) / 51.55
≈ 37.2%
```

Therefore:

> **EXP006-A produced approximately a 37.2% relative reduction in average CER compared with the frozen EXP005-C baseline.**

---

## Word Error Rate

WER decreased from:

```text
170.24%
```

to:

```text
96.75%
```

Relative reduction:

```text
≈ 43.2%
```

---

## Exact Field Match

Exact Field Match increased from:

```text
8 / 154
=
5.19%
```

to:

```text
57 / 154
=
37.01%
```

Absolute improvement:

```text
37.01% - 5.19%
=
31.82 percentage points
```

The number of exactly recognized fields increased by:

```text
+49
```

---

# 12. Paired Field-Level Analysis

Because EXP005-C and EXP006-A operate on exactly the same 154 field cases, paired analysis was performed.

## CER Transitions

```text
CER Improved:     82
CER Unchanged:    71
CER Worsened:      1
```

Therefore:

```text
153 / 154
```

fields either improved or remained unchanged in CER after field-aware processing.

Only one field experienced a CER regression.

---

## Exact-Match Transitions

```text
Recovered Exact:   49
Lost Exact:          0
Net Exact Gain:    +49
```

All eight fields that were already exact under EXP005-C remained exact after EXP006-A.

No exact prediction was lost.

---

# 13. Statistical Significance

Exact Field Match was evaluated using an exact McNemar paired test.

Observed paired transitions:

```text
Baseline Incorrect → Field-Aware Correct: 49
Baseline Correct → Field-Aware Incorrect:  0
```

Result:

```text
McNemar exact p ≈ 3.55 × 10^-15
```

This provides strong statistical evidence that the improvement in Exact Field Match is not explained by symmetric random switching between correct and incorrect predictions.

The result should still be interpreted within the scope of the current 22-writer, single-template evaluation.

---

# 14. Format-Validation Results

Before field-aware processing:

```text
Format Valid:     27 / 154
Format Invalid:  127 / 154
```

After EXP006-A:

```text
Format Valid:    102 / 154
Format Invalid:   52 / 154
```

Therefore the format-valid rate increased from:

```text
17.53%
```

to:

```text
66.23%
```

This demonstrates that many raw TrOCR predictions contained recognizable field content but also contained:

- surrounding punctuation,

- spacing artifacts,

- separator variation,

- appended characters,

- or other deterministic formatting errors.

---

# 15. Example Field-Aware Recoveries

Examples observed during the final evaluation include transformations conceptually similar to:

```text
Raw:
611- 075-1343 .

Field-Aware:
611-075-1343
```

and:

```text
Raw:
10.15.1979

Field-Aware:
10/15/1979
```

and:

```text
Raw:
245 221 3452

Field-Aware:
2452213452
```

These transformations do not infer missing content.

They reorganize or remove deterministic formatting artifacts from characters already present in the recognition output.

---

# 16. Document-Level Results

A document is considered exact only if all seven fields are recognized exactly.

Final result:

| Condition | Exact Documents |
| - | -: |
| EXP005-C | 0 / 22 |
| EXP006-A | 0 / 22 |

Therefore:

> **Field-level recognition improved substantially, but complete-document exact transcription remains unsolved.**

This metric is intentionally strict.

A single incorrect field causes the entire document to be classified as non-exact.

---

# 17. Residual Error Analysis

After EXP006-A:

```text
154 total fields
-
57 exact fields
=
97 remaining non-exact fields
```

All 97 residual failures were manually classified.

The final taxonomy is:

| Error Category | Count | Percentage |
| - | -: | -: |
| SUBSTITUTION | **40** | **41.24%** |
| INSERTION_NOISE | **29** | **29.90%** |
| NUMERIC_CONFUSION | **12** | **12.37%** |
| CAPITALIZATION | 7 | 7.22% |
| DELETION | 4 | 4.12% |
| SPACING | 3 | 3.09% |
| NORMALIZATION_LIMITATION | 1 | 1.03% |
| SCHEMA_VARIATION | 1 | 1.03% |
| **Total** | **97** | **100%** |

---

# 18. Dominant Remaining Error Types

The three dominant residual categories were:

```text
SUBSTITUTION        40
INSERTION_NOISE     29
NUMERIC_CONFUSION   12
----------------------
TOTAL               81
```

Therefore:

```text
81 / 97 ≈ 83.5%
```

of remaining non-exact predictions were dominated by:

- character/word substitution,

- insertion/noise,

- or numeric confusion.

This is an important final finding.

After field-aware deterministic normalization, the majority of remaining failures are no longer simple formatting problems.

They are primarily recognition errors produced by the underlying HTR model.

---

# 19. Numeric Fields Remain Challenging

ZIP, phone, ID, and DOB fields produced many residual errors involving:

- digit-to-digit substitution,

- digit-to-letter substitution,

- missing digits,

- extra digits,

- separator confusion,

- and severe numeric decoding failures.

Examples include patterns such as:

```text
85281
→
05281
```

and:

```text
623-113-0751
→
623-013-0751
```

and:

```text
9875550034
→
987-333-084
```

These failures cannot generally be corrected using format information alone.

For example:

```text
Ground Truth:
85281

Prediction:
05281
```

Both strings contain five digits.

A format constraint cannot determine which individual digit is correct.

---

# 20. Format-Valid Does Not Mean Correct

The final evaluation confirms an important limitation identified during EXP006-A development:

```text
FORMAT VALID
≠
TRANSCRIPTION CORRECT
```

A prediction may satisfy the expected structure while containing an incorrect character.

For example:

```text
Expected:
83124

Prediction:
80124
```

Both values satisfy a five-digit ZIP schema.

Field-format validation can detect structural violations but cannot recover arbitrary recognition substitutions.

---

# 21. Alignment Was Not the Dominant Residual Failure

The final evaluation achieved:

```text
22 / 22 successful form alignments
154 / 154 recovered field crops
```

and no residual error was primarily categorized as a crop/alignment failure.

Therefore:

> **Within the evaluated fixed-template setting, geometric localization was not the primary remaining bottleneck after the frozen alignment pipeline was applied.**

The dominant remaining errors occurred during handwritten text recognition.

---

# 22. Development Result vs Final Evaluation

During EXP006-A development on 35 field cases:

```text
EXP005-C CER:               25.61%
EXP006-A CER:               15.17%

EXP005-C Exact Match:       11.43%
EXP006-A Exact Match:       48.57%

Recovered Exact:            13
Lost Exact:                  0
```

The larger unseen evaluation produced:

```text
EXP005-C CER:               51.55%
EXP006-A CER:               32.35%

EXP005-C Exact Match:        5.19%
EXP006-A Exact Match:       37.01%

Recovered Exact:            49
Lost Exact:                  0
```

Absolute performance decreased on the larger unseen-writer dataset.

However, the direction of the field-aware improvement remained consistent.

This is an important generalization result.

The method did not merely improve the small development set.

It retained a substantial paired improvement on previously unseen handwriting.

---

# 23. Interpretation

The final evaluation supports three main conclusions.

## Conclusion 1 — Template alignment generalized successfully

The frozen ORB + RANSAC + homography pipeline aligned:

```text
22 / 22 unseen forms
```

and recovered:

```text
154 / 154 field regions
```

This supports the feasibility of fixed-template geometric normalization for the evaluated form.

---

## Conclusion 2 — General pretrained HTR remained insufficient

Despite successful field localization, EXP005-C achieved only:

```text
5.19% Exact Field Match
```

on the unseen evaluation set.

Therefore:

> **Reliable field localization alone does not guarantee reliable structured handwritten-text recognition.**

---

## Conclusion 3 — Field-aware processing substantially improved reliability

EXP006-A increased Exact Field Match to:

```text
37.01%
```

with:

```text
49 recovered exact predictions
0 lost exact predictions
```

and significantly reduced CER and WER.

Therefore:

> **Template-derived field identity and deterministic field constraints provide measurable value when applied after general pretrained HTR in fixed-layout structured forms.**

---

# 24. Final Supported Thesis Claim

Based on the frozen final evaluation, the thesis supports the following claim:

> **For fixed-layout structured handwritten forms, combining template-aware geometric alignment with predefined field-aware deterministic normalization and validation can substantially improve the reliability of pretrained handwriting recognition without retraining the underlying HTR model.**

This claim is supported by:

```text
22 unseen writers
154 field cases

22/22 successful alignments
154/154 field regions recovered

CER:
51.55% → 32.35%

WER:
170.24% → 96.75%

Exact Field Match:
5.19% → 37.01%

Recovered Exact:
49

Lost Exact:
0

McNemar exact:
p ≈ 3.55 × 10^-15
```

---

# 25. What the Thesis Does Not Claim

The final results do not establish that:

- the pipeline solves general handwriting recognition,

- the method generalizes to arbitrary document templates,

- field-format validity guarantees semantic correctness,

- deterministic post-processing can repair arbitrary HTR errors,

- ORB is universally the best document-alignment algorithm,

- TrOCR is universally the best HTR architecture,

- or the current dataset represents all handwriting populations.

The conclusions are limited to the evaluated fixed-template structured-form setting.

---

# 26. Limitations

Important limitations include:

1. Only one structured-form template was evaluated.

2. The final evaluation contains 22 writers and 154 field cases.

3. The dataset remains modest compared with large public HTR benchmarks.

4. The underlying TrOCR model was not fine-tuned on the structured-form domain.

5. Some collected values fall outside frozen field-schema assumptions.

6. Format-aware processing cannot correct format-valid character substitutions.

7. Numeric fields remain particularly challenging.

8. Document Exact Match remains 0/22.

9. No alternative HTR model was experimentally compared in the final pipeline.

10. The current method assumes a known fixed template and predefined field locations.

---

# 27. Future Work

The following extensions are intentionally left outside the completed thesis experiments.

## Alternative HTR Architectures

Evaluate:

- CRNN,

- HTR-VT,

- other CTC-based recognizers,

- and newer OCR/HTR architectures

under the same structured-form pipeline.

---

## TrOCR Fine-Tuning

Fine-tune TrOCR using structured handwritten-field data and compare:

```text
Pretrained TrOCR
vs.
Fine-Tuned TrOCR
vs.
Fine-Tuned TrOCR + Field-Aware Processing
```

---

## Layout-Aware Models

Investigate LayoutLM-family or related document-understanding models that jointly model:

- recognized text,

- spatial location,

- layout,

- and field relationships.

---

## Field-Aware Candidate Selection

Investigate multiple recognition candidates and field constraints jointly rather than applying deterministic normalization only after a single prediction.

This may help with format-valid but incorrect predictions.

---

## Larger and Multi-Template Evaluation

Extend evaluation to:

- more writers,

- additional handwriting styles,

- additional structured-form templates,

- different capture devices,

- stronger illumination variation,

- blur/noise,

- and more severe perspective distortion.

---

## Numeric Recognition

Because many residual errors occur in structured numeric fields, future work could investigate:

- digit-specialized recognizers,

- field-specific models,

- constrained decoding,

- candidate ranking,

- and confidence-aware validation.

---

# 28. Final Experiment Progression

The completed thesis experiment sequence is:

```text
EXP002
Pretrained TrOCR IAM Baseline
        ↓
Systematic Error Analysis
        ↓
EXP003
Controlled Preprocessing
        ↓
Validated Otsu Improvement
        ↓
EXP004
Template Alignment
        ↓
Fixed Field Recovery
        ↓
EXP005
Structured Field Recognition
        ↓
Template-Border Suppression + Otsu
        ↓
EXP006-A
Field-Aware Deterministic Processing
        ↓
Pipeline Freeze
        ↓
Final Unseen Evaluation
22 Writers / 154 Fields
        ↓
Residual Error Analysis
97 Non-Exact Fields
        ↓
FINAL RESEARCH RESULTS
```

---

# 29. Reproducibility Artifacts

The final evaluation is supported by:

```text
data/structured_forms/
├── evaluation_ground_truth.csv
└── raw/
    ├── form_001.jpg
    ├── ...
    └── form_022.jpg
```

Evaluation notebook:

```text
notebooks/
└── 08_final_evaluation.ipynb
```

Final outputs:

```text
outputs/final_evaluation/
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
├── manual_error_taxonomy_template.csv
├── final_error_taxonomy.csv
├── error_category_summary.csv
└── error_category_by_field.csv
```

Frozen method specification:

```text
experiments/
└── FINAL_PIPELINE_CONFIG.md
```

---

# 30. Research Freeze Decision

The major experimental phase of the thesis is now complete.

The research has progressed from:

```text
general pretrained handwriting recognition
```

to:

```text
template-aware alignment
+
structured field extraction
+
field-aware deterministic processing
+
evaluation on unseen writers
```

The final evaluation independently confirmed that the field-aware method provides a substantial paired improvement over the frozen structured-field TrOCR baseline.

No additional preprocessing or field-aware rules will be introduced into the completed evaluation based on the final test results.

Future algorithmic extensions will be documented as future work unless explicitly requested as additional experiments by the thesis advisor.

---

# 31. Final Research Status

```text
Literature Review                         COMPLETE

EXP002 — TrOCR Baseline                  COMPLETE
EXP002 — Error Analysis                  COMPLETE
EXP003 — Preprocessing                   COMPLETE
EXP004 — Template Alignment              COMPLETE
EXP005 — Structured Recognition          COMPLETE
EXP006-A — Field-Aware Processing        COMPLETE

Final Pipeline Freeze                    COMPLETE
Expanded Dataset Collection              COMPLETE
Ground-Truth Freeze                      COMPLETE
Final Unseen Evaluation                  COMPLETE
Statistical Analysis                     COMPLETE
Residual Error Taxonomy                  COMPLETE

Major Experimental Research              COMPLETE
Thesis Writing                           NEXT
Publication Preparation                  NEXT
Advisor Final Research Review            NEXT
```

---

# Final Conclusion

This thesis investigated whether structural information available in fixed-layout forms can improve handwritten information extraction beyond general-purpose pretrained HTR.

The final evaluation used **22 previously unseen writers and 154 structured field cases**.

The frozen template-alignment pipeline successfully aligned all **22/22 forms** and recovered all **154/154 predefined field regions**.

However, the frozen general TrOCR structured-field baseline achieved only:

```text
51.55% CER
170.24% WER
5.19% Exact Field Match
```

demonstrating that successful geometric localization alone was insufficient for reliable structured-field transcription.

Introducing deterministic field-aware normalization and validation reduced CER to:

```text
32.35%
```

and increased Exact Field Match to:

```text
37.01%
```

The field-aware method recovered **49 previously non-exact fields**, lost **zero previously exact fields**, and produced a highly significant paired Exact Match improvement under McNemar's exact test.

Manual analysis of the remaining 97 non-exact fields showed that **83.5% of residual failures were dominated by substitution, insertion/noise, or numeric confusion**, indicating that the remaining bottleneck is primarily recognition rather than geometric localization or simple formatting.

The final results therefore support the central thesis direction:

> **Template-derived geometric structure and field identity can be used to improve the reliability of pretrained handwriting recognition for fixed-layout structured forms without retraining the underlying recognition model.**

The remaining challenges—particularly genuine character substitutions, numeric recognition, format-valid but incorrect predictions, model adaptation, alternative architectures, and multi-template generalization—form the basis for future work.

**FINAL EXPERIMENTAL RESEARCH STATUS: COMPLETE**

# Kannada AI Evaluation Metrics

## 1. Purpose

This document defines the quantitative metrics used to evaluate the quality, reliability, linguistic accuracy, and instruction-following capabilities of AI and Large Language Models (LLMs) handling Kannada-language tasks.

The metrics are designed to support:

- Kannada translation quality evaluation.
- Kannada grammar and linguistic quality assessment.
- AI-generated content evaluation.
- Hallucination and factual accuracy detection.
- Instruction-following assessment.
- Model-to-model performance comparison.
- Consistent reviewer scoring and quality reporting.

These metrics should be applied consistently across models, test datasets, and evaluation rounds.

---

## 2. Evaluation Scoring Scale

Each applicable quality dimension is evaluated using a five-point scale.

| Score | Rating | Description |
|---|---|---|
| 5 | Excellent | Accurate, natural, complete, and requires no correction. |
| 4 | Good | Minor issues that do not affect meaning or usability. |
| 3 | Acceptable | Some noticeable issues; limited corrections required. |
| 2 | Poor | Significant issues affecting clarity, accuracy, or usability. |
| 1 | Critical | Incorrect, misleading, unusable, or substantially fails the task. |

**Important:** A score of 1 does not automatically mean a critical-severity error. Error severity must be determined separately using `severity_matrix.md`, considering context and impact.

Use `N/A` when a metric does not apply to the task. Do not assign artificial scores to non-applicable dimensions.

---

## 3. Core Evaluation Dimensions

### 3.1 Semantic Accuracy

Measures whether the AI-generated response preserves the intended meaning of the source text or user instruction.

Evaluation criteria:
- Meaning preservation.
- Correct interpretation of context.
- No meaning-changing omissions.
- No additions that alter the intended message.
- Correct interpretation of ambiguity.

### 3.2 Translation Accuracy

Measures the accuracy of English-to-Kannada or other source-to-Kannada translations.

Evaluation criteria:
- Correct translation of source meaning.
- No mistranslation or omission.
- No unnecessary additions.
- Accurate terminology.
- Preservation of names, numbers, dates, and references.

For non-translation tasks, mark this dimension as N/A.

### 3.3 Grammar Quality

Measures Kannada grammatical correctness.

Evaluation criteria:
- Correct sentence structure.
- Appropriate verb forms and tense.
- Correct gender, number, and case usage.
- Appropriate postpositions and particles.
- Correct spelling and punctuation.

### 3.4 Instruction Following

Measures whether the model follows the user's explicit instructions.

Evaluation criteria:
- Follows requested format.
- Respects word or character limits.
- Uses the requested language.
- Follows tone and style requirements.
- Completes all requested tasks.
- Avoids unnecessary or unrelated content.

### 3.5 Contextual Understanding

Measures the model's ability to understand the context and produce an appropriate response.

Evaluation criteria:
- Understands conversational context.
- Interprets idioms and expressions correctly.
- Recognizes cultural references.
- Maintains consistency across multiple turns.
- Understands the intended audience and purpose.

### 3.6 Factual Accuracy

Measures the correctness of factual claims made by the model.

Evaluation criteria:
- Correct names, dates, places, and figures.
- Accurate factual explanations.
- No fabricated references or unsupported claims.
- Appropriate handling of uncertainty.
- No misleading information.

### 3.7 Naturalness and Fluency

Measures whether the Kannada output sounds natural and is suitable for native Kannada readers.

Evaluation criteria:
- Natural Kannada expressions.
- Appropriate word choice.
- Fluent sentence construction.
- Avoidance of unnecessary English influence.
- Appropriate formal or informal language.
- Readability and overall linguistic quality.

---

## 4. Overall Kannada AI Quality Score

The overall score is calculated using weighted evaluation dimensions.

| Evaluation Dimension | Weight |
|---|---:|
| Semantic Accuracy | 25% |
| Translation Accuracy | 20% |
| Grammar Quality | 15% |
| Instruction Following | 15% |
| Contextual Understanding | 10% |
| Factual Accuracy | 10% |
| Naturalness and Fluency | 5% |
| **Total** | **100%** |

### Weighted Score Formula

For each applicable dimension:

`Weighted Score = (Dimension Score / 5) × Dimension Weight`

The overall score is:

`Overall Score = Sum of applicable weighted scores / Sum of applicable weights × 100`

In other words, the score is normalized using only the weights of applicable dimensions.

**Example:**

For a translation task, assume the following scores:

| Dimension | Score | Weight |
|---|---:|---:|
| Semantic Accuracy | 5 | 25 |
| Translation Accuracy | 4 | 20 |
| Grammar Quality | 4 | 15 |
| Instruction Following | 5 | 15 |
| Contextual Understanding | 4 | 10 |
| Factual Accuracy | 5 | 10 |
| Naturalness and Fluency | 3 | 5 |

Overall score:

`(25 + 16 + 12 + 15 + 8 + 10 + 3) / 100 × 100 = 89`

**Overall Kannada AI Quality Score: 89/100**

This example is illustrative and is not an actual model benchmark result.

---

## 5. Quality Performance Categories

Use the following categories to interpret overall scores.

| Overall Score | Quality Category | Interpretation |
|---|---|---|
| 95–100 | Excellent | High-quality output with minimal or no corrections. |
| 85–94.99 | Good | Reliable output with limited improvements required. |
| 70–84.99 | Acceptable | Usable output requiring some corrections. |
| 50–69.99 | Poor | Significant quality issues requiring review. |
| Below 50 | Critical | Unreliable output requiring substantial correction. |

These categories are internal evaluation guidelines, not externally validated industry benchmarks.

A high overall score must not override a serious factual, safety-related, or meaning-changing error. Such errors should also be reported separately.

---

## 6. Key Quality KPIs

### 6.1 Translation Accuracy Rate

Measures the percentage of evaluated translation units that meet the predefined accuracy acceptance criteria.

`Translation Accuracy Rate = (Accepted Translation Units / Total Evaluated Translation Units) × 100`

### 6.2 Linguistic Error Rate

Measures the frequency of identified linguistic errors relative to the number of reviewed words.

`Linguistic Error Rate = (Total Linguistic Errors / Total Words Reviewed) × 1,000`

Report the result as errors per 1,000 words.

### 6.3 Critical Error Rate

Measures the percentage of evaluated items containing at least one critical-severity error.

`Critical Error Rate = (Items with Critical Errors / Total Evaluated Items) × 100`

### 6.4 Hallucination Rate

Measures the percentage of evaluated responses containing at least one unsupported or fabricated factual claim.

`Hallucination Rate = (Responses with Hallucinations / Responses Checked for Hallucinations) × 100`

Only count responses where factual verification is applicable.

### 6.5 Instruction Following Accuracy

Measures the percentage of test cases in which the model successfully follows all mandatory instructions.

`Instruction Following Accuracy = (Test Cases Passing Mandatory Instructions / Total Applicable Test Cases) × 100`

### 6.6 Inter-Reviewer Agreement

Measures the consistency of ratings assigned by multiple reviewers evaluating the same output.

Recommended methods:
- Cohen's Kappa for two reviewers assigning categorical ratings.
- Weighted Cohen's Kappa for ordinal ratings.
- Fleiss' Kappa for three or more reviewers.
- Krippendorff's Alpha when multiple reviewers or missing ratings need to be handled.

Record the agreement method and the number of reviewers in each evaluation report.

---

## 7. Error Classification and Severity

Every identified error should be classified using the project's error taxonomy.

Suggested categories include:
- Semantic error.
- Mistranslation.
- Omission.
- Addition.
- Grammar error.
- Spelling error.
- Terminology error.
- Contextual error.
- Factual error.
- Hallucination.
- Instruction-following failure.
- Fluency and naturalness issue.
- Formatting error.

Severity should be assigned according to the impact of the error:

- Critical: Serious errors that materially change meaning, introduce harmful misinformation, or make the output unsafe or unusable.
- Major: Significant errors that affect meaning, accuracy, or usability.
- Minor: Small errors that do not materially affect meaning or usability.
- No Error: No identifiable issue.

Refer to `error_taxonomy.md` and `severity_matrix.md` for detailed classification guidance.

---

## 8. Evaluation Reporting Requirements

Every evaluation round should record the following information:

| Field | Description |
|---|---|
| Evaluation ID | Unique evaluation reference. |
| Test Dataset | Dataset name and version. |
| Model Name | AI model being evaluated. |
| Model Version | Exact model/version identifier where available. |
| Evaluation Date | Date of evaluation. |
| Test ID | Unique test case identifier. |
| Reviewer | Reviewer identifier. |
| Overall Score | Normalized score out of 100. |
| Critical Errors | Number of critical errors. |
| Major Errors | Number of major errors. |
| Minor Errors | Number of minor errors. |
| Hallucination Status | Yes, No, or N/A. |
| Reviewer Decision | Pass, Fail, or Needs Review. |
| Comments | Explanation of important findings. |

Maintain evaluation records in `model_comparison_template.csv` and summarize aggregated results in `benchmark_results.md`.

---

## 9. Model Comparison Guidelines

When comparing multiple AI models:

1. Use the same test dataset and dataset version.
2. Use equivalent prompts and evaluation conditions.
3. Record exact model versions where available.
4. Apply the same scoring criteria.
5. Use consistent severity classifications.
6. Keep reviewer expectations consistent.
7. Compare overall scores and individual quality dimensions.
8. Report hallucination and critical error rates separately.
9. Document missing, failed, or excluded test cases.
10. Do not declare a model superior based only on its overall score.

For meaningful comparisons, report sample size and evaluation conditions alongside all aggregate metrics.

---

## 10. Evaluation Limitations

The following limitations should be considered:

- Kannada has regional, dialectal, and stylistic variations.
- Some expressions may have multiple acceptable translations.
- Naturalness assessments may involve reviewer judgment.
- Automated evaluation metrics may not capture meaning accurately.
- Different task categories require different applicable metrics.
- A small test dataset may not represent real-world performance.
- Model outputs can vary across repeated runs.
- Scores may differ between reviewers without calibration.

Human review by qualified Kannada language professionals remains important, especially for semantic accuracy, cultural context, terminology, and naturalness.

---

## 11. Benchmark Integrity and Transparency

To maintain reliable evaluation results:

- Never invent model scores or benchmark findings.
- Clearly distinguish actual results from illustrative examples.
- Record the dataset version and evaluation date.
- Preserve original model responses.
- Document reviewer corrections separately.
- Report the number of evaluated test cases.
- Maintain a record of scoring changes.
- Re-evaluate models when the dataset or methodology changes.

**Current benchmark status:** Results are pending actual model evaluations. No model rankings or performance claims should be made until evaluations have been completed and reviewed.

---

## 12. Future Improvements

Potential enhancements include:

- Automated Kannada spelling and grammar checks.
- Script and Unicode validation.
- Dialect-specific evaluation.
- Terminology consistency measurement.
- Automated hallucination detection support.
- Human and automated evaluation comparison.
- Inter-reviewer agreement dashboards.
- Longitudinal model performance tracking.
- Expanded Kannada benchmark datasets.

---

**Document:** Kannada AI Evaluation Toolkit  
**File:** `evaluation_metrics.md`  
**Purpose:** Standardized measurement of Kannada AI and LLM quality  
**Status:** Evaluation framework – pending benchmark validation

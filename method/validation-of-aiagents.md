# Validation of AI Agents

**This is essential for publication in a reputable academic journal.**

Your project will require two related studies.

1. A validation study of the AI assessment system.
2. A meta-research study applying the validated system to the literature.

## Phase A. Development

Select approximately 30–50 articles covering different study designs and reporting styles.

Use them to develop:

* Extraction procedures.
* Assessment criteria.
* Agent instructions.
* Statistical verification algorithms.
* Error classification rules.

## Phase B. Independent validation

Select a separate random or stratified sample of articles.

Manually assess the articles using the predefined framework while blinded to the AI results.

The human assessment must include apparently error-free articles and unflagged assessment items to estimate false-negative rates.

## Phase C. Performance evaluation

| Metric                    | Purpose                                              |
| ------------------------- | ---------------------------------------------------- |
| Sensitivity               | Proportion of actual problems detected               |
| Specificity               | Proportion of correct items appropriately classified |
| Positive predictive value | Proportion of detected problems that are genuine     |
| Negative predictive value | Reliability of negative assessments                  |
| F1 score                  | Balance between precision and recall                 |
| Cohen's kappa             | Agreement beyond chance                              |
| Weighted kappa            | Agreement on ordinal severity                        |
| Gwet's AC1                | Agreement when prevalence is highly imbalanced       |

Calculate performance separately for each domain, with confidence intervals accounting for observations clustered within articles.

## Phase D. Application

Freeze the validated pipeline before applying it to the main study population.

Record:

* Model name and version.
* Prompts.
* Temperature and sampling parameters.
* Software versions.
* Assessment framework version.
* Execution date.
* Input and output records.
* Computational cost.
* Failed assessments.
* Model disagreements.

## What if there is only one researcher?

A single researcher can implement this project using:

* Blinded manual assessment.
* Independent AI verification.
* Repeated manual assessment after a washout period.
* Intra-rater reliability assessment.
* Deterministic mathematical verification.
* Random audits of negative results.

A second independent human reviewer would strengthen the reference standard, particularly for subjective methodological and logical judgments. Multiple AI agents cannot fully substitute for independent human expertise.

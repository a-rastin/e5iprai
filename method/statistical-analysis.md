# Statistical Analysis

## Primary outcomes

* Proportion of articles containing at least one confirmed problem.
* Proportion containing at least one major or critical confirmed problem.
* Number of confirmed problems per article.
* Domain-specific prevalence of confirmed problems.

## Secondary outcomes

* Incorrect citations per 100 assessable claim–citation pairs.
* Statistical discrepancies per 100 verifiable tests.
* Reporting deficiencies per 100 applicable checklist items.
* Unsupported conclusions per 100 evaluated conclusions.
* Contradiction frequency among comparable studies.

## Independent variables

* Publication year.
* Journal impact factor or CiteScore.
* Journal quartile.
* Study design.
* Sample size.
* Number of authors.
* Number of participating institutions.
* Country of corresponding author.
* Funding source.
* Industry sponsorship.
* Open-access status.
* Preregistration status.
* Number of references.
* Article length.
* Number of statistical tests.
* Availability of raw data.
* Availability of analysis code.

Use time-appropriate journal metrics and citation counts wherever possible.

## Recommended statistical tests

| Research question                                                | Statistical method                         |
| ---------------------------------------------------------------- | ------------------------------------------ |
| How prevalent are problems?                                      | Proportions with 95% confidence intervals  |
| Do problem rates differ between study designs?                   | Chi-square or Fisher's exact test          |
| Are problems becoming less common over time?                     | Regression with publication year           |
| Which factors predict the presence of problems?                  | Logistic or modified Poisson regression    |
| Which factors predict the number of problems?                    | Negative binomial regression               |
| Do journals differ in problem rates?                             | Multilevel regression                      |
| Are incorrect citations associated with journal characteristics? | Mixed-effects logistic regression          |
| How reliable are AI assessments?                                 | Diagnostic accuracy and agreement analysis |
| Are treatment effects inconsistent across comparable studies?    | Meta-analysis and heterogeneity assessment |

### Recommended multilevel model

For citation-level assessments:

[

# \operatorname{logit}(P(Y_{ijk}=1))

\beta_0+\sum*{m=1}^{M}\beta*mX*{mijk}*\
* +u*k+v_{jk}\
]

Where:

* (i) represents a claim–citation pair.
* (j) represents an article.
* (k) represents a journal.
* (u_k) represents journal-level random effects.
* (v_{jk}) represents article-level random effects.

This accounts for the hierarchical structure of the data.

For problem counts, consider an exposure offset representing the number of applicable assessment opportunities.

# 14. Sensitivity analyses

I strongly recommend including the following.

1. Confirmed findings only.
2. Confirmed and probable findings combined.
3. Major and critical findings only.
4. Human-verified findings only.
5. Exclusion of articles with incomplete full texts.
6. Comparison of different AI models.
7. Repeated assessment using identical model settings.
8. Comparison of alternative prompt formulations.
9. Exclusion of inaccessible references from citation denominators, with best-case and worst-case bounds.
10. Correction for AI misclassification using validation results.
11. Separate analysis by study design.
12. Analysis restricted to objectively verifiable errors.

An especially important analysis is whether AI sensitivity or specificity varies across publication years, journal categories, and study designs. Differential detection accuracy can create artificial associations.

# 15. Recommended technical stack

For a single researcher working on Linux, I would use the following architecture.

| Component              | Recommended technology           |
| ---------------------- | -------------------------------- |
| Programming language   | Python                           |
| Agent orchestration    | LangGraph or PydanticAI          |
| Structured outputs     | Pydantic                         |
| Database               | PostgreSQL                       |
| Vector search          | pgvector                         |
| Literature retrieval   | NCBI E-utilities, Europe PMC API |
| Citation metadata      | Crossref and OpenAlex APIs       |
| PDF processing         | Docling, GROBID, PyMuPDF         |
| XML processing         | lxml                             |
| Statistical analysis   | SciPy, statsmodels, R            |
| Data processing        | Polars or pandas                 |
| Workflow management    | Snakemake or Prefect             |
| Human review interface | Streamlit                        |
| Data validation        | Pandera                          |
| Version control        | Git                              |
| Data versioning        | DVC                              |
| Reproducibility        | Docker                           |
| Research reporting     | Quarto                           |
| Registration           | OSF                              |
| Public archiving       | Zenodo                           |

### Suggested project structure

```text
meta-research/
├── protocol/
│   ├── protocol.md
│   ├── taxonomy.yaml
│   └── assessment-manual.md
├── data/
│   ├── metadata/
│   ├── fulltext/
│   ├── extracted/
│   └── validated/
├── agents/
│   ├── screening/
│   ├── extraction/
│   ├── consistency/
│   ├── statistics/
│   ├── methodology/
│   ├── logic/
│   ├── citations/
│   └── verification/
├── prompts/
├── schemas/
├── validation/
├── database/
├── analysis/
├── tests/
├── reports/
└── docker-compose.yml
```

# 16. Reproducibility and AI-specific precautions

The following rules should be built into the implementation.

* Every finding must include an exact source location.
* Every finding must contain supporting evidence.
* Every numerical verification must be reproducible.
* Agents must be permitted to abstain.
* Missing information must remain explicitly missing.
* Inaccessible references must remain unverified.
* Agents should independently assess evidence before seeing other agents' conclusions.
* Model-generated confidence scores should undergo empirical calibration before use.
* Retrieved articles must be treated as untrusted input to prevent prompt injection.
* Development and validation datasets must remain separate.
* Published corrections and retractions must be tracked by date.
* Changes to methodology after registration must be documented.

#

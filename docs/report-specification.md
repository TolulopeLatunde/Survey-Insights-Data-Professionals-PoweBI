# Proposed Power BI report specification

## Audience and decisions
Data leadership: skills priorities and workforce capability. Learning teams: training needs. Analysts: survey quality and respondent segmentation.

## Proposed pages
1. Executive overview: respondent count, coverage and key survey patterns.
2. Skills and tools: prevalence by role, with explicit denominators.
3. Experience and challenges: distributions and segment comparisons.
4. Data quality and methodology: missingness, sample sizes, limitations.

## KPI contract
| Metric | Definition |
|---|---|
| Respondents | Distinct validated respondent identifiers |
| Response coverage | Valid responses divided by eligible respondents for each question |
| Tool adoption | Respondents selecting a tool divided by eligible valid respondents |
| Challenge prevalence | Respondents selecting a challenge divided by eligible valid respondents |

Multi-select percentages can sum above 100%. Confirm actual columns, grain and identifiers before implementing measures. Proposed model: respondent dimension, question/option dimensions and response fact table if source structure supports it. Verify filter propagation and totals. Implementation starts once the source fields and report model have been checked.

## Acceptance criteria
Reconcile counts to source, verify filters and denominators, label sample sizes, test missing responses, check accessibility and document refresh method. Avoid publishing personal information.

# Bioinformatics & Data Analysis Portfolio

**[View the live portfolio — reports, results and interactive browser viewing](https://ameedhoussen.github.io/Bioinformatics-Data-Analysis/)**

Academic coursework in Computer Science at the Technion. This portfolio presents the final project and Homework 1 from a bioinformatics course, focusing on data preparation, statistical reasoning, exploratory analysis and interpretation.

## 1. Final course project — Breast cancer gene expression analysis (TCGA-BRCA)

[View the full report with original figures and R analysis](https://ameedhoussen.github.io/Bioinformatics-Data-Analysis/Final-Project/TCGA_BRCA_Analysis.html) · [HTML source](Final-Project/TCGA_BRCA_Analysis.html)

**Objective:** Explore whether breast tumor gene-expression profiles form distinct groups and investigate the biological and statistical characteristics of those groups.

### Data and workflow

- TCGA-BRCA RNA-sequencing data: 1,111 primary tumor samples and 60,660 initial gene-expression features.
- Filtered low-expression features, retaining 40,970 features.
- Used DESeq2 normalization and variance-stabilizing transformation (VST).
- Explored the data with principal component analysis (PCA).
- Used hierarchical clustering and k-means on the 1,000 most variable features.
- Compared expression differences and investigated biological pathways with gene set enrichment analysis (GSEA).
- Examined inferred immune-cell enrichment with xCell and explored survival associations using Kaplan–Meier and Cox regression.
- Explored a gene-expression signature in an external GEO cohort (GSE113863).

### Selected results

- The two exploratory k-means groups contained 246 and 865 samples.
- Differential expression analysis reported 30,953 features at adjusted p < 0.05, and the pathway analysis reported 117 enriched pathways at FDR < 0.05.
- The unadjusted survival comparison was not statistically significant (p = 0.50). The age-adjusted cluster association also did not reach the conventional 0.05 threshold.
- These group differences are exploratory: because the clusters were derived from expression data, the subsequent expression comparison is not independent confirmation. External clustering is not equivalent to clinical validation. The survival analysis also indicated a violation of the proportional hazards assumption.

**Tools:** R, DESeq2, TCGAbiolinks, PCA, hierarchical clustering, k-means, GSEA, xCell, survival analysis, and data visualization.

## 2. Homework 1 — Exploratory data analysis, statistics and sequence analysis

[View the portfolio summary with original figures](https://ameedhoussen.github.io/Bioinformatics-Data-Analysis/Homework-1/Exploratory_Data_Analysis.html) · [HTML source](Homework-1/Exploratory_Data_Analysis.html)

**Objective:** Practice preparing heterogeneous datasets, selecting suitable statistical tests, and interpreting numerical results.

### Methods

- Inspected, cleaned and transformed data; handled missing values and dates.
- Created statistical visualizations, including histograms and boxplots.
- Assessed normality using the Shapiro–Wilk test and applied a Mann–Whitney U test where appropriate.
- Compared Pearson and Spearman correlations in an exploratory analysis of country-level human development and reported COVID-19 mortality.
- Practiced multiple sequence alignment and phylogenetic tree analysis.

### Selected learning outcomes

- The rank-based comparison returned p approximately 7.8 × 10^-7 in the coursework dataset.
- The country-level Spearman correlation was approximately 0.61. An association does not establish causation; confounding factors and reporting differences may affect interpretation.

**Tools:** R, descriptive statistics, visualization, hypothesis testing, correlation and sequence analysis.

## Relevance to engineering

The transferable skills include checking data quality, applying a structured analysis workflow, comparing groups, investigating unusual patterns, choosing appropriate statistical methods, documenting results, and communicating uncertainty clearly.

## Scope and privacy

This portfolio represents collaborative academic work, not a clinical tool or a complete reproducible code repository. The final project is presented as a redacted original report; Homework 1 is an independently written summary retaining the original plots and selected aggregate results. Student identifiers, signatures, individual-level data records and original assignment questions are not intentionally included. The analyses have not been independently rerun for this portfolio, and the findings are exploratory rather than evidence of a validated diagnostic system.

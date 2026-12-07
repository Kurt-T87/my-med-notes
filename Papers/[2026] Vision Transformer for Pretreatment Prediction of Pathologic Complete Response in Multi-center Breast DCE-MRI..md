---
title: "Vision Transformer for Pretreatment Prediction of Pathologic Complete Response in Multi-center Breast DCE-MRI."
journal: "Academic radiology"
if: Unknown
published: "2026-12-01"
doi: "10.1016/j.acra.2026.09.024"
pmid: 42833970
zotero_link: "zotero://select/items/0_QQSCECPA"
tags: #BC #HR+HER2- #GeminiAnalyzed
sync_date: 2026-12-07
---
# Vision Transformer for Pretreatment Prediction of Pathologic Complete Response in Multi-center Breast DCE-MRI.
- **Journal**: Academic radiology (**IF: Unknown**)
- **Published**: 2026-12-01 | **PMID**: 42833970
- **DOI**: [10.1016/j.acra.2026.09.024](https://doi.org/10.1016/j.acra.2026.09.024)
- **Zotero**: [点击跳转 Zotero 库](zotero://select/items/0_QQSCECPA)


> [!warning] Gemini 解析失败
> Code: 55, Error: [31mGemini CLI is not running in a trusted directory. To proceed, either use `--skip-trust`, set the `GEMINI_CLI_TRUST_WORKSPACE=true` environment variable, or trust this directory in interactive mode. For more details, see https://geminicli.com/docs/cli/trusted-folders/#headless-and-automated-environments[0m


## 📄 Abstract
Pretreatment prediction of pathologic complete response (pCR) is clinically important for guiding neoadjuvant chemotherapy (NAC), but robust multi-center benchmarks with standardized evaluation protocols remain limited. We evaluated a Vision Transformer (ViT) approach for pCR prediction from breast dynamic contrast-enhanced magnetic resonance imaging (DCE-MRI).
We used BreastDCEDL, a public multi-center dataset comprising 2070 patients from the I-SPY1, I-SPY2, and Duke cohorts with predefined splits. Pre-contrast, early post-contrast, and late post-contrast phases were mapped to RGB channels for transfer learning from ImageNet-pretrained backbones. The held-out test set (n=175) included 32 pCR+ in I-SPY2 (99), 8 in Duke (41), and 12 in I-SPY1 (35). For I-SPY2, ViT scores were combined with clinical variables (age, HR/HER2 status, tumor volume, genomic score, treatment arm) via a Random Forest classifier.
The ViT achieved AUC 0.72 (95% CI 0.64-0.80), sensitivity 0.27 (95% CI 0.15-0.40), and specificity 0.96 (95% CI 0.92-0.99). Performance varied across cohorts (AUC: I-SPY2 0.78, 95% CI 0.68-0.86, I-SPY1 0.68, 95% CI 0.46-0.89, Duke 0.54, 95% CI 0.27-0.80). In I-SPY2, clinical variables increased AUC to 0.85 overall (n=99), a difference that was not statistically significant (DeLong P=0.06).
Cross-cohort variation highlights challenges in developing generalizable pretreatment response models under real-world heterogeneity. The high specificity supports potential utility for identifying non-responders, enabling earlier transition to alternative strategies. Code, data, and predefined splits are publicly available, establishing a reproducible benchmark.

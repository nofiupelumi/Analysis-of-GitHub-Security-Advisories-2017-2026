```markdown
# GitHub Security Advisories Analysis (2017–2026)

An empirical, data-driven analysis of global vulnerability ecosystem characteristics, exploitation probabilities, and publication patterns. This study parses, cleans, and cross-references thousands of active security records across 12 package management ecosystems to answer critical questions regarding modern software supply-chain security.

## 👥 Authors
* **Moruf** · University of L’Aquila (Applied Data Science)
* **Fatima** · University of L’Aquila (Applied Data Science)
* **Frank** · University of L’Aquila (Applied Data Science)

---

## 📖 Project Overview
This project processes a complete, authenticated snapshot of the **GitHub Security Advisories 2017–2026 (Version 2)** dataset collected from Kaggle on November 2, 2026. The objective is to understand relationships between technical vulnerability severity, commercial/real-world exploitation probability, security weaknesses, and the responsiveness of ecosystems regarding patches.

### Core Research Questions Explored
1. **Vulnerability Severity vs. Exploitation Probability**: Does a higher CVSS v3 technical severity score correlate with higher real-world exploitation likelihoods (EPSS probability)?
2. **Weakness Severity Profiles**: Which common Common Weakness Enumeration (CWE) categories carry the largest share of High and Critical severity advisories?
3. **The Ecosystem Patching Gap**: Which language/package ecosystems contain the highest percentage of affected-package entries without any recorded patched version?
4. **Metadata Timestamps & Publication Drifts**: How do publication timelines shift or display anomalies when comparing GitHub-reviewed publication dates with NVD publication dates?

---

## 📁 Dataset Source
* **Source**: [Kaggle Dataset - GitHub Security Advisories 2017-2026](https://www.kaggle.com/datasets/volodymyrborysenko/github-security-advisories-2017-2026)
* **Version Pinned**: Version 2
* **Data Collected Date**: 2026-11-02
* **License**: CC-BY-4.0

To ensure complete scientific reproducibility, our processing scripts verify the source archive integrity using SHA-256 fingerprinting:
* **Target File**: `GitHub_Security_Advisories_2017_2026_v2.zip`
* **Expected SHA-256 Checksum**: `8f898b569218e838ed3218454826acb5b6c8da7ccf95ed0f483838c18c9334fd`

---

## ⚙️ Methodology & Data Pipeline

Our data engineering pipeline is structured cleanly into five distinct stages:

1. **Integrity Validation & Ingestion**: Reads raw CSV files directly from the ZIP stream to conserve memory and strictly matches SHA-256 fingerprints.
2. **Advisories Normalization**: Removes withdrawn records, normalizes irregular text casing, and explicitly handles missing or out-of-bounds numeric scores (CVSS/EPSS).
3. **Affected Packages Mapping**: Connects package dependencies to their corresponding active advisories, standardizes ecosystem naming, and identifies the absolute presence or absence of patches.
4. **Weaknesses Processing**: Trims and maps CWE IDs to their formal numeric specifications (e.g., `CWE-79`), validating the relationships back to active advisories.
5. **Audit Generation**: Produces a comprehensive, step-by-step dataset transition log (`preprocessing_audit.csv`) detailing row actions, exclusions, and coverage metrics.

---

## 📊 Key Findings & Insights

* **CVSS vs. EPSS Association**: There is a positive Spearman rank correlation of **~0.367** across **27,195** advisories containing paired scores. While higher technical severity (CVSS) generally points to higher exploit probability, the weak-to-moderate correlation highlights that real-world exploitability (EPSS) depends on threat intelligence factors beyond pure technical severity.
* **Common Weaknesses (CWE)**: The analysis demonstrates that the most frequently occurring security weakness categories do not automatically have the highest concentration of high-or-critical severities.
* **Ecosystem Patches**: Distinct variations exist across the 12 ecosystems. Several registries showcase a higher percentage of affected-package records lacking any documented first-patched-version entries, indicating potential long-term maintenance overhead or orphaned libraries.
* **Publication Divergence**: Comparing GitHub and NVD publication dates reveals time gaps and substantial patterns in historical ingestions. For example, 2022 exhibits a prominent spike in GitHub record creation, where many entries feature earlier NVD publication dates, highlighting GitHub's backfill operations.

---

## 🗂️ Project Directory Structure

```text
├── GitHub_Security_Advisories_2017_2026_v2.zip  # Raw Dataset Zip (Upload this to run)
├── source_manifest.json                        # Metadata tracking dataset version & hash
├── data/                                       # Cleaned dataset outputs (TSVs/CSVs)
│   ├── advisories_clean.csv
│   ├── affected_packages_clean.csv
│   ├── advisory_cwes_clean.csv
│   ├── advisory_ecosystems.csv
│   └── preprocessing_audit.csv
├── statistics/                                 # Computed statistics
│   ├── 00_question_coverage.csv
│   ├── 01_score_correlation.csv
│   ├── 01_scores_by_severity.csv
│   ├── 02_all_cwe_statistics.csv
│   ├── 02_common_cwe_comparison.csv
│   ├── 03_patch_records_by_ecosystem.csv
│   ├── 03_patch_records_by_severity.csv
│   ├── 04_date_difference_summary.csv
│   └── 04_github_2022_cohort.csv
└── graphs/                                     # Exported publication-ready figures
    ├── 01_cvss_and_epss.pdf
    ├── 02_median_epss_by_severity.pdf
    ├── 03_common_weakness_severity.pdf
    ├── 04_missing_patch_versions.pdf
    └── 05_github_and_nvd_publication_years.pdf
```

---

## 🚀 How to Run the Analysis in Google Colab

1. Open the provided IPython Notebook (`.ipynb`) in **Google Colab**.
2. Execute the first cell to launch the file picker.
3. Upload the raw dataset file: `GitHub_Security_Advisories_2017_2026_v2.zip`.
4. Run all subsequent cells sequentially from top to bottom.
5. The final cell will automatically zip and compile all tidy datasets, descriptive statistics tables, and vector graphics into an exportable file: `Our_GitHub_Security_Results.zip`.
```

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24562954.svg)](https://doi.org/10.5281/zenodo.24562954)

# Analysis code: routine clinical biomarkers and chronic kidney disease in hypertensive adults

This repository contains the R code for the analyses reported in:

> Gan C, Gan L, Xia M. *Routine Clinical Biomarkers and Chronic Kidney Disease in Hypertensive Adults: Mendelian Randomization, Prospective Cohort, and Risk-Model Analyses.*

The study has three parts: a two-sample Mendelian randomization screen of 27 routinely measured
blood and urine biomarkers against chronic kidney disease (CKD), a prospective analysis of
hypertensive adults in the China Health and Retirement Longitudinal Study (CHARLS), and a risk
model developed in CHARLS and transported to the National Health and Nutrition Examination
Survey (NHANES).

The code is provided so that every estimate in the paper can be regenerated from public data
and from the source cohorts under their own access conditions. **No individual-level CHARLS or
NHANES records are included.** CHARLS is available to registered users from
<http://charls.pku.edu.cn/>; NHANES is public domain and is downloaded by the pipeline.

## Contents

```
analysis/
  config.R                     paths, endpoints, constants (edit paths here only)
  opengwas.R                   OpenGWAS helpers
  panel_manifest.csv           the 27 biomarkers: accession, N, GWAS Catalog URL
  00_check_data.R              verify data sources before running anything
  00c_prepare_finngen.R        FinnGen R11 downloads and case/control counts
  00b_prepare_nhanes.R         NHANES download and analysis file
  02b_clinical_panel.R         discovery MR screen (27 biomarkers vs FinnGen CKD)
  02d_sensitivity.R            IVW / MR-Egger / weighted median / weighted mode
  02e_reverse_ckdgen.R         reverse MR
  02f_panel_replication.R      CKDGen replication and hypertensive-specific contrast
  02g_urate_diagnostics.R      leave-one-out and restricted-instrument analyses
  04c_mediation_mr.R           two-step MR mediation (SBP -> urate -> CKD)
  05a_merge_charls.R           build the CHARLS analysis file from raw modules
  05_charls.R                  full-cohort analysis (sensitivity)
  04b_mediation_charls.R       observational mediation, full cohort
  09_restricted_primary.R      primary cohort (2015 creatinine available)
  12_restricted_mediation.R    observational mediation, primary cohort
  10_restricted_prediction.R   risk models with province-grouped cross-validation
  11_restricted_transport.R    frozen model applied to NHANES
  08_cohort_tables.R           descriptive tables and adjustment ladder
  06_prediction.R              full-cohort risk models (sensitivity)
  07_nhanes_transport.R        full-cohort transport (sensitivity)
run_all.R                      runs the steps above in order
data/README.md                 where to place the external data
```

## Software

R 4.6.1 was used for the reported analyses. The main packages are TwoSampleMR 0.7.11,
ieugwasr, data.table, survival 3.8.12, cmprsk 2.2.12, rms 8.1.1, WeightIt 2.0.0, mice 3.19.0,
glmnet 5.0, ranger 0.18.0, xgboost 3.2.1.1, pROC and EValue 4.1.4. LD clumping uses PLINK 2
with a 1000 Genomes European reference panel; set `PLINK_REF_BED` to the panel prefix.

## Data required

| Data | Source | Access | Expected location |
|---|---|---|---|
| FinnGen R11 CKD, hypertensive renal disease, acute appendicitis | FinnGen | open | `data/raw/` (downloaded by `00c_prepare_finngen.R`) |
| 27 biomarker GWAS, GCST90019500–GCST90019526 | GWAS Catalog | open | streamed from the URLs in `panel_manifest.csv` |
| CKDGen CKD (ieu-a-1102), systolic BP (ieu-b-38) | OpenGWAS | free token | `OPENGWAS_JWT` environment variable |
| CHARLS 2011 and 2015 modules | CHARLS | registration | `data/raw/charls/` (see `data/README.md`) |
| Urate GWAS file for the MR mediation step | GWAS Catalog GCST90019524 | open | `data/raw/panel/GCST90019524.h.tsv.gz` |
| NHANES 2011–2018 | NCHS | open | `data/raw/nhanes/` (downloaded by `00b_prepare_nhanes.R`) |

Paths are defined in `analysis/config.R` and can be overridden with `PROJECT_ROOT`,
`CHARLS_DIR` and `NHANES_DIR`. The pipeline writes intermediate files to `data/interim/` and
results to `out/`.

## Running the pipeline

```bash
export OPENGWAS_JWT="your-token"      # https://api.opengwas.io/
export PLINK_REF_BED="/path/to/1000g_eur"   # PLINK binary prefix
cd analysis
Rscript run_all.R
```

The FinnGen endpoints contain about 21 million variants each. They are streamed with `awk`
rather than loaded whole, so peak memory stays modest, but the first run downloads several
gigabytes and can take hours depending on bandwidth. Individual steps can be run on their own;
each sources `config.R` and writes to `out/`.

## Outputs and where they appear

| Output | Manuscript item |
|---|---|
| `out/mr_clinical_panel.csv` | Table 3, Figure 2 |
| `out/replication_ckdgen_panel.csv` | Table 3, Figure 2B |
| `out/sensitivity_candidates_long.csv` | Table 4, Figure 3 |
| `out/urate_loo.csv` | Supplementary Figure 2 |
| `out/restricted_table1.csv`, `restricted_table2.csv` | Tables 1 and 2 |
| `out/restricted_ladder.csv` | Table 5 |
| `out/restricted_mediation_charls.csv` | Supplementary Table 5 |
| `out/ml_performance.csv`, `nri_idi.csv` | Table 6 |
| `out/nhanes_deciles.csv` | Figure 4F |
| `out/mediation_mr.csv` | Section 3.6 |

## License

MIT (see `LICENSE`). The code is provided as is, without warranty. Use of the underlying data
is governed by the terms of the respective data providers.

## Contact

Meng Xia, School of Basic Medicine, Guangxi University of Chinese Medicine,
<xiam@gxtcmu.edu.cn>.


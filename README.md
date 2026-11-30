# Hypothalamic asymmetry in hemisphere-specific neuroendocrine signaling

[![Zenodo DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24679693.svg)](https://doi.org/10.5281/zenodo.24679693)

R workflows for the analysis of hindlimb postural asymmetry and stretching resistance following the administration of GnRH, TRH, and CCK-8, supporting the study *Hypothalamic asymmetry in hemisphere-specific neuroendocrine signaling*.

## Table of Contents

- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
  - [Stretching Force (SF)](#stretching-force-sf)
- [Project Structure](#project-structure)
- [Methods & Scripts](#methods--scripts)
- [Results & Outputs](#results--outputs)
- [Figure 7 - Source Data and Reproducibility](#figure-7---source-data-and-reproducibility)
- [Contributing](#contributing)
- [License](#license)
- [Citation](#citation)
- [System Info](#system-info)

## Features

- Bayesian multilevel models using **brms** and Stan
- Postural asymmetry size (**PAS**, signed) and magnitude of postural asymmetry (**MPA**, absolute)
- Drug, dose, and time comparisons using **emmeans**
- Posterior predictive checks, model diagnostics, and statistical tables
- Figures using **ggplot2**, **cowplot**, and **patchwork**, including editable PowerPoint output

## Installation

The analyses were developed with **R 4.4.3** on **Ubuntu 24.04.2 LTS**, using **brms 2.22.0** and **rstan 2.32.7**. RStudio and a working C++ toolchain for Stan are recommended.

1. Clone the repository:

   ```bash
   git clone https://github.com/YaromirKo/biostatistics-GnRH_TRH_CCK.git
   cd biostatistics-GnRH_TRH_CCK
   ```

2. Install R packages:

   ```r
   install.packages(c(
     "tidyverse", "readxl", "openxlsx", "officer", "rvg", "modelr",
     "tidybayes", "ggstance", "ggridges", "cowplot", "patchwork",
     "latex2exp", "rstan", "brms", "emmeans", "flextable",
     "viridis", "ggsci", "RColorBrewer", "processx", "forcats",
     "rmarkdown", "knitr", "posterior", "bayesplot"
   ))
   ```

## Usage

1. Open `GnRH_TRH_CCK_Stat_25 04 10.Rproj` in RStudio.
2. Open `task_1/report_PAS.rmd` or `task_1/report_MPA.rmd`.
3. Select **Knit** to generate an HTML or Word report. Each report also writes a PowerPoint file with editable plots.

Both reports read the `formatted` worksheet from `data/GnRH_TRH_CCK_Stat_25 04 10.xlsx`, with baseline (0 min) and 180-minute measurements for the saline, GnRH, TRH, and CCK-8 groups. Fitted model files are saved under `rds/task_1/pas/` and `rds/task_1/mpa/`.

### Stretching Force (SF)

Open the `.Rproj` file from the project root in RStudio. In the **Knit** menu, select **Knit Directory ->Document Directory**. Knit then resolves relative paths from the folder containing each `.Rmd`. You can keep the project open at its root throughout the workflow.

1. Open [`SF/report_SF_preprocess.Rmd`](SF/report_SF_preprocess.Rmd) and select **Knit**. Knit uses `SF/` as the working directory. When loading Excel inputs, preprocessing reads `data/SF-stat/*-ForceValues.xlsx` and the `formatted` worksheet in `data/GnRH_TRH_CCK_Stat_25 04 10.xlsx`.
2. Then open and knit [`report_SF_dw.Rmd`](SF/task_1/report_SF_dw.Rmd) and [`report_SF_AI.Rmd`](SF/task_1/report_SF_AI.Rmd). Knit uses `SF/task_1/` as the working directory for both reports. They use `SF Sp 0-1 0.4-1 1-2 0-2 0.4-2 loess(symmetric span0.4)_rats.RData`, which preprocessing saves in `SF/`. `dW` is the difference in mechanical work between the left and right limbs. `AI` is the base-2 logarithm of the left-to-right work ratio. Ensure that `rds/sf/` exists under the project root before running the reports. Their `dir.create()` calls create only the individual model directories.

When preprocessing reads from Excel, it imports all 55 original stretching-force workbooks. Of these, 53 animals have matching experimental annotations in the `formatted` worksheet. SDU-454 and SDU-489 lack treatment-group annotations. `TEST_NUM_FILES <- 53` is a diagnostic that prints `53 - OK` when the import contains 53 distinct animal identifiers.

During model fitting, `brms` excludes observations with a missing treatment-group predictor (`Drug6`). Unannotated recordings may still appear in descriptive outputs. Use the complete workbook inventory as supplied.

The historical Figure 7d model included 53 animals. The manuscript panel displays four groups comprising 41 animals. The other 12 animals in the model received TRH at 0.1 or 10 ng/rat. Supplementary Table S18 reports the group and dose-specific sample sizes for the displayed groups.

The reports `SF/report_SF_AI.Rmd` and `SF/report_SF_V.Rmd` cover other experimental groups. For the current `AI` analysis, use [`SF/task_1/report_SF_AI.Rmd`](SF/task_1/report_SF_AI.Rmd).

## Project Structure

```text
data/
  GnRH_TRH_CCK_Stat_25 04 10.xlsx    # Input data
  SF-stat/
    *-ForceValues.xlsx              # Original Stretching Force recordings
task_1/
  report_PAS.rmd                      # Signed postural asymmetry analysis
  report_MPA.rmd                      # Absolute postural asymmetry analysis
task_2/
  report_PAS.rmd
  report_MPA.rmd
SF/
  report_SF_preprocess.Rmd            # SF preprocessing
  report_SF_AI.Rmd                    # AI for other experimental groups
  report_SF_V.Rmd                     # Variance analysis for other experimental groups
  task_1/
    report_SF_dw.Rmd                  # Difference in mechanical work
    report_SF_AI.Rmd                  # Log ratio of mechanical work
references/figure_7/                  # Historical report and presentations
BayesianPValue.R                      # Shared R packages and reporting functions
GnRH_TRH_CCK_Stat_25 04 10.Rproj      # RStudio project
.gitignore
FIGURE_7.md                           # Figure 7d and 7e workflow and provenance
README.md
LICENSE
```

## Methods & Scripts

- **Data preprocessing:** Import Excel data with **readxl** and reshape measurements with **dplyr** and **tidyr**.
- **Model specification:** Fit Bayesian multilevel models with **brms** and Stan, including rat-level effects and treatment/time comparisons. The principal PAS and MPA models use Student-t response distributions. The stretching-resistance model underlying Figure 7d uses a Gaussian response distribution.
- **Posterior analysis:** Examine predictive checks and MCMC diagnostics; summarize estimated marginal means, contrasts, credible intervals, and P-values using **emmeans** and supporting functions.
- **Visualization:** Generate plots with **ggplot2**, **tidybayes**, **cowplot**, and **patchwork**.

`BayesianPValue.R` defines shared packages and reporting functions used by both R Markdown analyses.

## Results & Outputs

The R Markdown reports produce:

- **Reports:** HTML or Word documents containing analysis results, figures, and statistical tables.
- **Figures:** Plots within the reports and editable PowerPoint (`.pptx`) slides generated using **officer** and **rvg**.
- **Model files:** Saved Bayesian model fits (`.rds`) under `rds/task_1/pas/` and `rds/task_1/mpa/`.

## Figure 7 - Source Data and Reproducibility

- Original numerical recordings are available in the [stretching-force workbooks](data/SF-stat/).
- Experimental annotations are stored in the `formatted` worksheet of the [metadata and postural asymmetry workbook](data/GnRH_TRH_CCK_Stat_25%2004%2010.xlsx).
- The [stretching-force workflow](SF/) contains the preprocessing and analysis code.
- The Figure 7d [analysis report](references/figure_7/report_SF_dw.docx) and [reference presentation](references/figure_7/SF_dW_25%2004%2020%20GB.pptx) contain historical analysis outputs. The Figure 7e [reference presentation](references/figure_7/GnRHTRH-Fig20250411.pptx) documents the experiments and archived traces.

The report and presentations serve as archival references for tracing the selected outputs used to assemble the final manuscript panels. The original workbooks, metadata, and code support independent reanalysis. See [Figure 7 workflow instructions and panel provenance](FIGURE_7.md).

## Contributing

1. Fork the repository.
2. Create a branch: `git checkout -b feature/YourFeature`.
3. Commit and push your changes: `git push origin feature/YourFeature`.
4. Open a Pull Request.

## License

This project is licensed under the **MIT License**. See [LICENSE](LICENSE) for details.

## Citation

If you use the analysis code, please cite:

> Kobikov, Y. & Bakalkin, G. *Hypothalamic asymmetry in hemisphere-specific neuroendocrine signaling*. Version f3ba621. Zenodo. https://doi.org/10.5281/zenodo.24679693 (2026).

Software reference:

> Bürkner, P.-C. (2017). *brms: An R Package for Bayesian Multilevel Models Using Stan*. Journal of Statistical Software, 80(1), 1–28.

## System Info

```text
R version 4.4.3 (2025-02-28)
Platform: x86_64-pc-linux-gnu
Running under: Ubuntu 24.04.2 LTS

Matrix products: default
BLAS:   /usr/lib/x86_64-linux-gnu/blas/libblas.so.3.12.0
LAPACK: /usr/lib/x86_64-linux-gnu/lapack/liblapack.so.3.12.0

locale:
 [1] LC_CTYPE=C.UTF-8       LC_NUMERIC=C
 [3] LC_TIME=C.UTF-8        LC_COLLATE=C.UTF-8
 [5] LC_MONETARY=C.UTF-8    LC_MESSAGES=C.UTF-8
 [7] LC_PAPER=C.UTF-8       LC_NAME=C
 [9] LC_ADDRESS=C           LC_TELEPHONE=C
[11] LC_MEASUREMENT=C.UTF-8 LC_IDENTIFICATION=C

time zone: Asia/Tashkent
tzcode source: system (glibc)

attached base packages:
[1] stats     graphics  grDevices utils     datasets
[6] methods   base

other attached packages:
 [1] processx_3.8.6      RColorBrewer_1.1-3
 [3] ggsci_3.2.0         viridis_0.6.5
 [5] viridisLite_0.4.2   flextable_0.9.7
 [7] emmeans_1.11.0      brms_2.22.0
 [9] Rcpp_1.0.14         rstan_2.32.7
[11] StanHeaders_2.32.10 latex2exp_0.9.6
[13] patchwork_1.3.0     cowplot_1.1.3
[15] ggridges_0.5.6      ggstance_0.3.7
[17] tidybayes_3.0.7     modelr_0.1.11
[19] rvg_0.3.5           officer_0.6.8
[21] openxlsx_4.2.8      readxl_1.4.5
[23] lubridate_1.9.4     forcats_1.0.0
[25] stringr_1.5.1       dplyr_1.1.4
[27] purrr_1.0.4        readr_2.1.5
[29] tidyr_1.3.1         tibble_3.2.1
[31] ggplot2_3.5.2       tidyverse_2.0.0

loaded via a namespace (and not attached):
 [1] gridExtra_2.3           inline_0.3.21
 [3] rlang_1.1.6             magrittr_2.0.3
 [5] matrixStats_1.5.0       compiler_4.4.3
 [7] mgcv_1.9-1              loo_2.8.0
 [9] reshape2_1.4.4          callr_3.7.6
[11] systemfonts_1.2.2       vctrs_0.6.5
[13] crayon_1.5.3            pkgconfig_2.0.3
[15] arrayhelpers_1.1-0      fastmap_1.2.0
[17] backports_1.5.0         labeling_0.4.3
[19] rmarkdown_2.29          tzdb_0.5.0
[21] ps_1.9.1                ragg_1.4.0
[23] bit_4.6.0               xfun_0.52
[25] uuid_1.2-1              broom_1.0.8
[27] parallel_4.4.3          R6_2.6.1
[29] stringi_1.8.7           cellranger_1.1.0
[31] estimability_1.5.1      knitr_1.50
[33] bayesplot_1.12.0        splines_4.4.3
[35] Matrix_1.6-5            timechange_0.3.0
[37] tidyselect_1.2.1        rstudioapi_0.17.1
[39] abind_1.4-8             yaml_2.3.10
[41] codetools_0.2-19        pkgbuild_1.4.7
[43] plyr_1.8.9              lattice_0.22-5
[45] withr_3.0.2             bridgesampling_1.1-2
[47] askpass_1.2.1           posterior_1.6.1
[49] coda_0.19-4.1           evaluate_1.0.3
[51] RcppParallel_5.1.10     zip_2.3.2
[53] ggdist_3.3.2            xml2_1.3.8
[55] pillar_1.10.2           tensorA_0.36.2.1
[57] checkmate_2.3.2         stats4_4.4.3
[59] distributional_0.5.0    generics_0.1.3
[61] vroom_1.6.5             hms_1.1.3
[63] rstantools_2.4.0        munsell_0.5.1
[65] scales_1.3.0            glue_1.8.0
[67] gdtools_0.4.2           tools_4.4.3
[69] data.table_1.17.0       mvtnorm_1.3-3
[71] grid_4.4.3              QuickJSR_1.7.0
[73] colorspace_2.1-1        nlme_3.1-164
[75] cli_3.6.4               textshaping_1.0.0
[77] fontBitstreamVera_0.1.1 svUnit_1.0.6
[79] Brobdingnag_1.2-9       gtable_0.3.6
[81] digest_0.6.37           fontquiver_0.2.1
[83] farver_2.1.2            htmltools_0.5.8.1
[85] lifecycle_1.0.4         bit64_4.6.0-1
[87] fontLiberation_0.1.0    openssl_2.3.2
```

# Running the Stretching Force Workflow for Figure 7d and 7e

These steps run the existing SF reports and show where to find analysis outputs relevant to Figure 7d and 7e.

## Set up the project

1. Open `GnRH_TRH_CCK_Stat_25 04 10.Rproj` in RStudio. In the **Knit** menu, select **Knit Directory → Document Directory**. Keep the project open at its root and open each report from there. Knit uses the folder containing that report as its working directory.
2. Have the force workbooks (`data/SF-stat/*-ForceValues.xlsx`) and the annotation workbook (`data/GnRH_TRH_CCK_Stat_25 04 10.xlsx`, worksheet `formatted`) in place. To rebuild the historical input set from Excel, use a separate working copy with the 53 annotated force workbooks and without the preprocessing cache. The cache path relative to the repository root is `data/SF-statsf_source_data_20250419.csv` because the code concatenates the directory and filename without a separator. Preprocessing reads this CSV when it exists.

## Run the reports

1. Open and knit [`SF/report_SF_preprocess.Rmd`](SF/report_SF_preprocess.Rmd). This prepares the force data and saves a `*_rats.RData` file in `SF/`.
2. For **Figure 7d**, ensure that `rds/sf/` exists under the project root, then open and knit [`SF/task_1/report_SF_dw.Rmd`](SF/task_1/report_SF_dw.Rmd). It reads the preprocessed work differences for the 0–2 second interval. The `points_sf_pre` chunk generates the historical plot on slide 8. The `points_sf_ccdfinterval_pre` chunk shows a related plot with individual points.
3. For **Figure 7e**, the `example_12_rep` chunk in the [preprocessing report](SF/report_SF_preprocess.Rmd) illustrates raw and smoothed force curves for both hindlimbs using a single technical replicate from SDU-448. The averaged traces are described below.

## Figure provenance

### Figure 7d

Preprocessing imports the original Excel force recordings, matches them to experimental annotations by animal identifier, and subtracts the right hindlimb force signal from the left for each technical replicate. It smooths this difference with LOESS (`span = 0.4`, `family = "symmetric"`) and numerically integrates the smoothed curve over 0–2 seconds to obtain the model response `W`.

The stretching-resistance model uses a Gaussian response distribution (`family = gaussian`) with an identity link. Its formula is shown below.

```r
W ~ 0 + Time:Drug6 + (1 | RatID)
```

The analysis explicitly specifies the following priors.

```r
prior(normal(0, 5), class = "sigma")
prior(normal(0, 5), class = "sd")
prior(normal(0, 20), class = "b")
```

The fitted model inherits these priors through `update(std.prior, sample_prior = "yes", ...)`. The historical fit used 636 replicate-level observations from 53 animals across six treatment groups. The archived [analysis report](references/figure_7/report_SF_dw.docx) contains numerical posterior summaries and statistical contrasts.

Slide 8 of [SF_dW_25 04 20 GB.pptx](references/figure_7/SF_dW_25%2004%2020%20GB.pptx) contains the `points_sf_pre` plot titled `SF  (Saline, TRH, GnRH, CCK8) Time emm with Data Points`. It shows posterior densities, medians, and 95% highest posterior density intervals for the estimated marginal means. Each cross shows the mean observed `W` across technical replicates for one animal, treatment group, and measurement time, as calculated by `group_by(RatID, Drug6, Time)` followed by `summarise(.value = mean(W), .groups = "drop")`.

The final manuscript panel was assembled manually from selected outputs for vehicle (6 animals), GnRH (11), CCK-8 (17), and TRH at 1 ng/rat (7). Supplementary Table S18 gives the group and dose-specific sample sizes and describes the vehicle group as three animals treated with saline and three treated with 0.5% DMSO in saline. The analysis labels this group `Saline`.

### Figure 7e

The table links each experiment to its stretching-force workbook and lists the slide that documents the recording in the Figure 7e reference presentation, [`GnRHTRH-Fig20250411.pptx`](references/figure_7/GnRHTRH-Fig20250411.pptx).

| Treatment | Experiment ID | Administration | Slide | Pre | 60 min |
|---|---|---|---:|---|---|
| Vehicle | [SDU-448](data/SF-stat/SDU448-ForceValues.xlsx) | Saline, 5 µL | 1 | Measurement 1 | Measurement 4 |
| GnRH | [SDU-482](data/SF-stat/SDU482-ForceValues.xlsx) | 1 ng/5 µL | 36 | Measurement 1 | Measurement 3 |
| CCK-8 | [SDU-520](data/SF-stat/SDU520-ForceValues.xlsx) | 30 ng/5 µL | 48 | Measurement 1 | Measurement 3 |
| TRH | [SDU-474](data/SF-stat/SDU474-ForceValues.xlsx) | 1 ng/5 µL | 23 | Measurement 1 | Measurement 3 |

In each workbook, worksheets `F001`–`F003` contain the baseline replicates and `F007`–`F009` contain the 60-minute replicates. Each worksheet contains 201 time points over the 0–2 second stretching interval.

Numerical comparison of the archived slide images with the raw measurements indicates that the traces closely match pointwise averages of the three technical replicates for each animal, measurement time, and hindlimb after applying the preprocessing force sign convention. The traces are direct summaries of the recorded forces.

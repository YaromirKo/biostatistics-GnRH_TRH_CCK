# Running the Stretching Force Workflow for Figure 7d and 7e

These steps run the existing SF reports and show where to find analysis outputs relevant to Figure 7d and 7e.

## Set up the project

1. Open `GnRH_TRH_CCK_Stat_25 04 10.Rproj` in RStudio. In the **Knit** menu, select **Knit Directory → Document Directory**. Keep the project open at its root and open each report from there. Knit uses the folder containing that report as its working directory.
2. Have the force workbooks (`data/SF-stat/*-ForceValues.xlsx`) and the annotation workbook (`data/GnRH_TRH_CCK_Stat_25 04 10.xlsx`, worksheet `formatted`) in place. To rebuild from Excel, use a working copy without `data/SF-statsf_source_data_20250419.csv`. When that CSV exists, preprocessing reads it in place of the Excel workbooks.

## Run the reports

1. Open and knit [`SF/report_SF_preprocess.Rmd`](SF/report_SF_preprocess.Rmd). This prepares the force data and saves a `*_rats.RData` file in `SF/`.
2. For **Figure 7d**, ensure that `rds/sf/` exists under the project root, then open and knit [`SF/task_1/report_SF_dw.Rmd`](SF/task_1/report_SF_dw.Rmd). It reads the preprocessed work differences for the 0–2 second interval. Find the plots with individual points in `points_sf_pre` and `points_sf_ccdfinterval_pre`.
3. For **Figure 7e**, find `example_12_rep` in the [preprocessing report](SF/report_SF_preprocess.Rmd) from step 1. It shows how the report plots the raw and smoothed force curves for both sides for one recording.

## Figure provenance

The final manuscript panels were assembled in a separate step using selected analysis outputs. The archived data, analysis code, and historical references support traceability and independent reanalysis.

### Figure 7d

The workflow uses [`SF/report_SF_preprocess.Rmd`](SF/report_SF_preprocess.Rmd) for preprocessing and [`SF/task_1/report_SF_dw.Rmd`](SF/task_1/report_SF_dw.Rmd) for statistical analysis. The historical references are [`report_SF_dw.docx`](references/figure_7/report_SF_dw.docx) and slide 8 of [`SF_dW_25 04 20 GB.pptx`](references/figure_7/SF_dW_25%2004%2020%20GB.pptx).

The stretching-resistance model uses the Gaussian response family (`family = gaussian`) and the formula:

```r
W ~ 0 + Time:Drug6 + (1 | RatID)
```

The analysis explicitly specifies these priors:

```r
prior(normal(0, 5), class = "sigma")
prior(normal(0, 5), class = "sd")
prior(normal(0, 20), class = "b")
```

The final model inherits these priors through `update(std.prior, sample_prior = "yes", ...)`.

### Figure 7e

The table links each experiment to its stretching-force workbook and lists the slide that documents the recording in the Figure 7e reference presentation, [`GnRHTRH-Fig20250411.pptx`](references/figure_7/GnRHTRH-Fig20250411.pptx).

| Treatment | Experiment ID | Administration | Slide |
|---|---|---|---:|
| Vehicle | [SDU-448](data/SF-stat/SDU448-ForceValues.xlsx) | Saline, 5 µL | 1 |
| GnRH | [SDU-482](data/SF-stat/SDU482-ForceValues.xlsx) | 1 ng/5 µL | 36 |
| CCK-8 | [SDU-520](data/SF-stat/SDU520-ForceValues.xlsx) | 30 ng/5 µL | 48 |
| TRH | [SDU-474](data/SF-stat/SDU474-ForceValues.xlsx) | 1 ng/5 µL | 23 |

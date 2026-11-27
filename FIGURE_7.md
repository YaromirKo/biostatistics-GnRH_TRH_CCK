# Running the Stretching Force Workflow for Figure 7d and 7e

These steps run the existing SF reports and show where to find the plots relevant to Figure 7d and 7e. The reports provide a starting point for reproducing the final panels.

## Set up the project

1. Open `GnRH_TRH_CCK_Stat_25 04 10.Rproj` in RStudio. In the **Knit** menu, select **Knit Directory → Document Directory**. Keep the project open at its root and open each report from there. Knit uses the folder containing that report as its working directory.
2. Have the force workbooks (`data/SF-stat/*-ForceValues.xlsx`) and the annotation workbook (`data/GnRH_TRH_CCK_Stat_25 04 10.xlsx`, worksheet `formatted`) in place. To rebuild from Excel, use a working copy without `data/SF-statsf_source_data_20250419.csv`. When that CSV exists, preprocessing reads it in place of the Excel workbooks.

## Run the reports

1. Open and knit [`SF/report_SF_preprocess.Rmd`](SF/report_SF_preprocess.Rmd). This prepares the force data and saves a `*_rats.RData` file in `SF/`.
2. For **Figure 7d**, ensure that `rds/sf/` exists under the project root, then open and knit [`SF/task_1/report_SF_dw.Rmd`](SF/task_1/report_SF_dw.Rmd). It reads the preprocessed work differences for the 0–2 second interval. Find the plots with individual points in `points_sf_pre` and `points_sf_ccdfinterval_pre`.
3. For **Figure 7e**, find `example_12_rep` in the [preprocessing report](SF/report_SF_preprocess.Rmd) from step 1. It shows how the report plots the raw and smoothed force curves for both sides for one recording.

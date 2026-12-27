# Machine Learning-Based Classification of Jhana Advanced Concentrative Absorption Meditation (ACAM-J) using 7T fMRI

Implementation for the preprint:  
**[Machine Learning-Based Classification of Jhana Advanced Concentrative Absorption Meditation (ACAM-J) using 7T fMRI][1]**  
Puneet Kumar, Winson F. Z. Yang, Alakhsimar Singh, Xiaobai Li, and Matthew D. Sacchet

## Overview

This repository contains the analysis pipeline for classifying ACAM-J states from regional homogeneity (ReHo) features derived from 7T fMRI. It covers:

- SMOTE-based up-sampling
- Binary classification and feature importance
- Residual analysis (RA)
- Cortical and subcortical brain plots

## Workflow

Run the notebooks in this order:

| Step | Notebook | Purpose |
|---|---|---|
| 1 | `1_Step1_SMOTE_Up-sampling.ipynb` | Up-sample the ReHo data |
| 2 | `2_Step2_Binary_Classification.ipynb` | Run binary classification and export feature importances |
| 3 | `3_Step3_Results_Plots.ipynb` | Compare results before and after residual analysis |
| 4 | `Plotting_Archive/src/4_ReHoDiffFilesGen.ipynb` | Generate ReHo-difference files |
| 5 | `Plotting_Archive/src/5_plot_brain_PK.ipynb` | Draw brain plots |

Step 3 needs results from both the standard run and the [residual analysis](#residual-analysis) run.

## Notebook Details

### 1. SMOTE up-sampling

- **Input:** `../Data/1ReHo/reho_output.csv`
- **Output:** `../Data/1ReHo/reho_output_upsampled.csv`

### 2. Binary classification

Run **v4.3 Modularized**, the recommended version.

**Inputs**
- `../Data/1ReHo/reho_output_upsampled.csv` (from Step 1)
- `../Data/important ROI ranking v3_hypothesized-rois.csv`

**Outputs**
- `output_{timestamp}.txt`: a copy of everything printed to the console.
- `scores_{timestamp}/feature_importance_{ModelName}_{label1}_vs_{label2}.csv`: one file per top model for each pair. Move to `Results/` and rename as required.
- `scores_{timestamp}/average_feature_importance_{label1}_vs_{label2}.csv`: averaged, normalized feature importances for each pair (FSA files). Move to `Plotting_Archive/stat/1FSA/` and rename to `X vs Y.csv` for Step 4.

### 3. Results comparison

- **Inputs:** `results_before_RA.txt` and `results_after_RA.txt`
- **Usage:** call `analyze_performance()` with the two input files.
- **Output:** `Plot_results_after_RA_VS_results_before_RA.png`

### 4. ReHo-difference files

**Inputs**
- `X vs Y.csv` files from `../stat/1FSA`
- `reho_data_path = "../../../Data/1ReHo/reho_output_upsampled.csv"`
- `roi_rankings_path = "../Data/important_ROI_ranking_v3_hypothesized-rois.csv"`

**Output**
- `ReHo(Y)-ReHo(X).csv` files in `../stat/2ReHoDiff`, containing only the ROIs in the corresponding `X vs Y.csv` file.

The full version with all ROIs, `ReHo(Y)-ReHo(X)_all.csv`, is an intermediate output and is not saved.

### 5. Brain plots

Place all FSA and ReHo-difference `.csv` files in `Plotting_Archive/stat`.

**Cortex plots**
1. Run the 2nd cell.
2. Find the plots in `Plotting_Archive/fig`.

This cell also draws subcortex plots, but those should not be used.

**Subcortex plots**
1. Run the 3rd cell.
2. Enter the corresponding subcortex (Tian) map.
3. Find the x-coordinates for the left and right hemispheres and set `cut_coors = [x1, x2]`.
4. Run the next cell and call `plot_subcortex`. The plot is displayed and saved.

## Residual Analysis

1. Save the results of the standard run as `results_before_RA.txt`.
2. Rerun the pipeline with `reho_residuals.csv` instead of `reho_output.csv`.
3. Save those results as `results_after_RA.txt`.
4. Compare the two files in `3_Step3_Results_Plots.ipynb`.

## Notes

- The notebooks use relative paths. Update them if your folder structure differs.
- Some output files must be moved manually before plotting, as described above.

## Citation

If you use this repository, please cite:

```bibtex
@article{kumar2026acamj,
  title   = {Machine Learning-Based Classification of Jhana Advanced Concentrative Absorption Meditation (ACAM-J) using 7T fMRI},
  author  = {Kumar, Puneet and Yang, Winson F. Z. and Singh, Alakhsimar and Li, Xiaobai and Sacchet, Matthew D.},
  journal = {arXiv preprint arXiv:2602.13008},
  year    = {2026}
}
```

[1]: https://arxiv.org/abs/2602.13008

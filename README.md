# GWTC-3 Clustering

Code and data for the study **"Clustering Analysis of Gravitational Wave Events from Neutron Star and Black Hole Mergers Observed by LIGO and Virgo"**.

The study compares two ways of handling multicollinearity, **PCA** (linear) and **UMAP** (nonlinear), each combined with two clustering algorithms, **K-Means** and **DBSCAN**. The test case is the observed GWTC-3 catalog of compact-binary mergers.

> **Scope.** The primary objective is *methodological*: a systematic comparison of clustering pipelines. The clusters describe **observed substructure** in the detected events. No correction for detector selection effects was applied, so the clusters should not be read as evidence of intrinsic astrophysical subpopulations. See [Limitations](#limitations).

## Repository contents

| File | Description |
|---|---|
| `GWTC Clustering Analysis Final.ipynb` | The full analysis notebook (data preparation, PCA, UMAP, K-Means, DBSCAN, validation metrics, figures) |
| `GWTC-3.json` | GWTC-3 event data from the Gravitational Wave Open Science Center (GWOSC) event API |
| `requirements.txt` | Python package requirements |
| `README.md` | This file |

## Data

- **Source:** the GWTC-3 confident-event table distributed through [GWOSC](https://www.gw-openscience.org/eventapi/html/GWTC/) (`GWTC-3.json`). The file contains 93 events.
- **Values used:** the point-estimate summary value that GWOSC reports for each parameter. The matching `_lower` / `_upper` bounds in the file are **not** used in the analysis. The full posterior samples are **not** used.
- **Events analyzed: 90.** Three events were excluded because their Mass 1 and Mass 2 values are missing, which makes imputation infeasible.

The nine parameters used for clustering (and their fields in `GWTC-3.json`):

| Parameter | JSON field |
|---|---|
| Redshift | `redshift` |
| Luminosity distance (Mpc) | `luminosity_distance` |
| Primary mass, source frame (M☉) | `mass_1_source` |
| Secondary mass, source frame (M☉) | `mass_2_source` |
| Total mass, source frame (M☉) | `total_mass_source` |
| Final mass, source frame (M☉) | `final_mass_source` |
| Chirp mass, source frame (M☉) | `chirp_mass_source` |
| Network matched-filter SNR | `network_matched_filter_snr` |
| Effective spin | `chi_eff` |

**Missing values.** "Missing" means that no point estimate is listed in the GWOSC summary table. It does not mean that posterior samples are absent from the LVK data release. Eleven events lack a Total Mass value and one event lacks a Final Mass value. They were imputed with an Ordinary Least Squares (OLS) regression (`sklearn.linear_model.LinearRegression`) with primary and secondary mass as predictors, fit on the events with complete records. Imputed values are treated as fixed point estimates; imputation uncertainty is not propagated.

## Method summary

1. **Preprocessing:** OLS imputation of missing Total Mass / Final Mass, then Z-score standardization of all nine features.
2. **Multicollinearity handling:**
   - **PCA** with all nine principal components.
   - **UMAP** to two dimensions. A 4 × 4 grid was searched (`n_neighbors` ∈ {5, 10, 15, 30} × `min_dist` ∈ {0.0, 0.1, 0.5, 0.9}). The selected configuration is `n_neighbors = 15`, `min_dist = 0.0`.
3. **Clustering:**
   - **K-Means** with k chosen from the elbow method and the Silhouette Score (k = 3 selected for UMAP).
   - **DBSCAN** with the parameter ranges guided by pairwise-distance histograms. Final settings: UMAP + DBSCAN `eps = 1.321`, `min_samples = 15`; PCA + DBSCAN `eps = 2.8`, `min_samples = 10`.
4. **Internal validation:** Silhouette Score and DBCV (computed with `hdbscan`). Both are internal validation metrics: they measure geometric compactness and separation in the embedded space, not physical significance.

### Headline results

| Pipeline | Silhouette Score |
|---|---|
| UMAP + K-Means (k = 3) | 0.729 |
| UMAP + DBSCAN | 0.715 |

The UMAP + K-Means result gives three clusters (n = 34, 36 and 20 events). The full PCA-vs-UMAP comparison, per-cluster parameter averages and the recovery of the BNS/NSBH events are in the paper.

## Reproducibility

- **Random seeds:** UMAP uses `random_state = 42` and K-Means uses `random_state = 42`.
- **Software:** Python 3.11.13, scikit-learn 1.6.1, umap-learn 0.5.7, pandas 2.3.1, hdbscan 0.8.40 (DBCV). The full list is in `requirements.txt`.
- **Outputs:** the notebook writes the UMAP + DBSCAN result tables to `umap_dbscan_full_results.csv` and `umap_dbscan_results.csv`.

### How to run

```bash
git clone https://github.com/lutfi-reza/GWTC-3_Clustering.git
cd GWTC-3_Clustering

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt

jupyter notebook "GWTC Clustering Analysis Final.ipynb"
```

Keep `GWTC-3.json` in the same folder as the notebook, because the notebook reads it from the working directory. Run the cells from top to bottom.

## Limitations

- **No selection-effect correction.** GWTC-3 is shaped by the detector selection function, so the clusters describe the *detected* population and may partly or largely reflect detectability.
- **Point estimates only.** Measurement uncertainty and inter-parameter correlations from the full posteriors are not propagated.
- **Residual correlation.** PCA and UMAP redistribute rather than remove the physical redundancy among the mass-related parameters.
- **No comparison with hierarchical Bayesian population inference**, the established approach for intrinsic population inference.
- **Hyperparameter sensitivity.** The UMAP embedding depends on its hyperparameters, and the DBSCAN `eps` range was guided by histograms rather than a quantitative criterion such as the k-distance graph.
- **Small BNS/NSBH sample.** Only two confirmed BNS events and a few NSBH candidates are present.
- **Imputation.** Missing Total Mass and Final Mass values were imputed by regression without propagating uncertainty.
- **Euclidean distance** treats all parameters as having comparable, homogeneous uncertainty.
- **Stability under resampling** (bootstrap or leave-one-out) was not assessed.

## Citation

If you use this code or data, please cite the accompanying manuscript. Full citation details will be added here upon publication.

## Contact

Lutfi S. Lubis — [@lutfi-reza](https://github.com/lutfi-reza)

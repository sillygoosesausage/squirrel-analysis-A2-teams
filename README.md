# Squirrel Analysis W19G04 README file

Elyas Aldanan - ealdandan@student.unimelb.edu.au, De-Shiou Huang – deshiouh@student.unimelb.edu.au, Kenneth Wu – wukm@student.unimelb.edu.au, Matar Almheiri - almheirim@student.unimelb.edu.au

Made for COMP20008 Assignment 2.

All code was run and working through Visual Studio Code.


## Overview

This project analyses the 2018 Central Park Squirrel Census across four sections, all contained in a single notebook (`squirrel_analysis_W19G04.ipynb`):

| Section | Task | Description |
|---|---|---|
| **3.2** | Data Cleaning & Feature Engineering | Preprocesses raw data, engineers features, and exports `clean_squirrel.csv` |
| **3.3** | Correlation & Causal Analysis | Measures associations between predictors and the interaction target using Spearman, Cramér's V, Kruskal-Wallis, and Mutual Information |
| **3.4** | Supervised Learning | Trains and evaluates KNN and Decision Tree classifiers; reports macro-F1 and per-class metrics |
| **3.5** | Clustering & Profiling | Clusters squirrels by behavioural profile (k=2) and park hectares into ecological zones (k=4) | 

All of this was done to answer our **Research Question**:

*To what extent can we predict whether a squirrel will approach, ignore, or run from humans based on their behaviour, location, and time of observation — and which features are most influential?*

## How to run our jupyter notebook (directory structure)

### Before running (files you need to have in directory):

All files should be found in A2: Code & Comments submission

```
ASSIGNMENT_2
├── centralpark_background.png
├── hectare.csv
├── README.md  (the file you are currently in)
├── squirrel_analysis_W19G04.ipynb  (main jupyter notebook)
└── squirrel.csv
```

Make sure to install all required libraries with: 
```
pip install pandas numpy matplotlib seaborn scikit-learn scipy
```

Run the jupyter notebook through your terminal or "run all" button

### After running  (generated files you should see):

```
ASSIGNMENT_2
├── 3.3_correlation_figures/
│   ├── fig1_behaviour_cooccurrence.png
│   ├── fig2_cramers_v.png
│   ├── fig3_continuous_boxplots.png
│   ├── fig4_spatial_scatter.png
│   ├── fig5_mi_ranking.png
│   └── fig6_spatial_redundancy.png
├── 3.4_supervised_learning_figures/
│   ├── fig1_model_confusion_matrices.png
│   ├── fig2_tree_feature_importance.png
│   └── fig3_decision_tree_visualisation.png
├── 3.5_clustering_figures/
│   ├── fig1_behavioural_elbow.png
│   ├── fig2_behavioural_cluster_heatmap.png
│   ├── fig3_behavioural_cluster_interaction.png
│   ├── fig4_hectare_elbow.png
│   ├── fig5_hectare_zone_heatmap.png
│   ├── fig6_hectare_zone_map.png
│   ├── fig7_hectare_zone_interaction.png
│   ├── hectare_zone_profiles.csv
│   └── squirrel_with_behavioural_clusters.csv
├── centralpark_background.png
├── clean_squirrel.csv
├── hectare.csv
├── README.md
├── squirrel_analysis_W19G04.ipynb
└── squirrel.csv
```

## Outputs and Interpretation

Running the notebook produces the following files and folders automatically:

| File | Produced by | Description |
|---|---|---|
| `clean_squirrel.csv` | Section 3.2 | Cleaned, feature-engineered dataset used by all later sections |

### Section 3.3 — `3.3_correlation_figures/`
| File | Corresponds to report |
|---|---|
| `fig1_behaviour_cooccurrence.png` | Spearman/Phi heatmap of behaviour co-occurrence |
| `fig2_cramers_v.png` | Cramér's V bar chart ranking categorical predictors |
| `fig3_continuous_boxplots.png` | Kruskal-Wallis boxplots for spatial/continuous features |
| `fig4_spatial_scatter.png` | Scatter plot of squirrel locations by interaction type |
| `fig5_mi_ranking.png` | Mutual Information feature ranking (mean ± std over 10 seeds) |
| `fig6_spatial_redundancy.png` | Spearman heatmap of spatial feature inter-correlations |

### Section 3.4 — `3.4_supervised_learning_figures/`
| File | Corresponds to report |
|---|---|
| `fig1_model_confusion_matrices.png` | Side-by-side confusion matrices for KNN and Decision Tree |
| `fig2_tree_feature_importance.png` | Decision Tree feature importance bar chart |
| `fig3_decision_tree_visualisation.png` | Top-3-levels visualisation of the Decision Tree |

### Section 3.5 — `3.5_clustering_figures/`
| File | Corresponds to report |
|---|---|
| `fig1_behavioural_elbow.png` | Elbow plot for behavioural clustering |
| `fig2_behavioural_cluster_heatmap.png` | Heatmap of behavioural profiles per cluster |
| `fig3_behavioural_cluster_interaction.png` | Stacked bar: interaction proportions by behavioural cluster |
| `fig4_hectare_elbow.png` | Elbow plot for hectare-level clustering |
| `fig5_hectare_zone_heatmap.png` | Heatmap of feature averages per ecological zone |
| `fig6_hectare_zone_map.png` | Map of Central Park with colour-coded ecological zones |
| `fig7_hectare_zone_interaction.png` | Stacked bar: interaction proportions by ecological zone |
| `squirrel_with_behavioural_clusters.csv` | Individual squirrel data with `behav_cluster` label |
| `hectare_zone_profiles.csv` | Hectare-level aggregates with `hectare_cluster` label |

---

### See report for full details



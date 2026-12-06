# Complaint Communities in Surabaya

Code and node-level data for the article

> I. A. Lestari and H. Al-Habib, "Mapping Urban-Village Complaint Communities in Surabaya Using IndoBERT Embeddings and a Spatio-Temporally Constrained Graph," Journal of Mathematics and Scientific Computing with Applications (under review), 2026.

Archived release (v1.0): Zenodo, https://doi.org/10.5281/zenodo.24891807

The study groups 459 urban-village-year nodes (153 urban villages × 2023–2025), built from 33,880 tickets of the Surabaya City Mediacenter complaint channel, into communities. Geography and time decide which pairs of nodes may be linked; IndoBERT similarity decides how strongly they are linked; Louvain finds the communities. The communities are then compared with baselines, ablations, a random Voronoi null, permutation tests, a bootstrap, and a manual audit of the topic labels.

## What is in this repository

### Notebooks (run in this order)

| Order | Notebook | What it does 
|---|---|---|
| 1 | `Discovery_Data_Mentah.ipynb` | Inspects the three annual Excel files (columns, missing values, duplicates, dates).
| 2 | `Cleaning_Data.ipynb` | Cleans the records, matches urban villages to the coordinate master, masks telephone numbers, identity numbers, e-mail addresses, social-media handles and URLs, masks personal names with GLiNER, builds the 16 weak topic groups, and writes `cleaning_output/data_cleaned.csv`.
| 3 | `Semantic_Representation_IndoBERT.ipynb` | Encodes every ticket with `indobenchmark/indobert-base-p1`, compares four ticket representations, and averages ticket vectors into the 459 node vectors.
| 4 | `Graph_Construction_Community_Detection.ipynb` | Builds the spatio-temporally constrained graph, evaluates the 24-configuration grid, selects the configuration, runs Louvain and Leiden, the ablation and the κ sensitivity, and writes Figures 2–4, Supplementary Tables S1, S1b and S3, and the `deposit/` package. 
| 5 | `Baseline_Null_Bootstrap_Evaluasi_Validitas.ipynb` | Baselines at G = 10 (Supplementary Table S2), LSA and sentence-transformer comparisons, Voronoi null, N1/N2 permutation tests, ticket bootstrap, label audit, classification check, and the temporal analysis.
| 6 | `Community_Profiling_Interpretation.ipynb` | Community profiles: topic shares, lift with bootstrap intervals, main districts, yearly volumes, and the community summary table. 

Each notebook looks for its inputs in `cleaning_output/` and `semantic_output/` next to it and writes its outputs there.

### Data files

| File | Contents |
|---|---|
| `koordinat_kelurahan_2023_2025.csv` | Centroids of the 153 official urban-village boundary polygons (WGS84). |
| `community_membership_final.csv` | The 459 nodes with village, district, year, number of complaints, coordinates and community (1–10). |
| `nodes_topic_proportions_membership.csv` | The same nodes with the proportion of each of the 16 topic groups. |
| `deposit/node_embeddings_indobert_centred_459x768.npy` | Centred, unit-length IndoBERT node vectors (459 × 768, float32), in the row order of `node_id`. |
| `deposit/graph_edges_final.csv` | Edge list of the selected graph: `source`, `target` (node ids), `weight` (edge weight rescaled to mean 1), `similarity_semantic` (cosine similarity), `distance_km`, `same_year`, `same_kelurahan`, `is_temporal_edge`. |
| `deposit/config_final.json` | Selected graph configuration (scope, κ, M). |
| `supplementary/S1_graph_configuration_sweep.csv` | Supplementary Table S1: all 24 graph configurations. |
| `supplementary/S1b_selection_threshold_sensitivity.csv` | Supplementary Table S1b: the configuration chosen under nine threshold combinations. |
| `supplementary/B_baselines_matched_k.csv` | Supplementary Table S2: baselines at G = 8, 10 and 12. |
| `supplementary/S3_nodes_complaints_per_community_year.csv` | Supplementary Table S3: nodes, complaints and complaints per node by community and year. |
| `figures/` | Figures 1–4 of the article and Supplementary Figure S1. |

Topic-group names and column names in the CSV files are in Indonesian, as in the notebooks (for example `kelurahan` = urban village, `kecamatan` = district, `tahun` = year, `n_pengaduan` = number of complaints, `komunitas` = community).

## Reproducibility

The raw complaint records contain personal information and are not shared; access requires the approval of the Surabaya City Government. Notebooks 1–3, 5 and 6 therefore cannot be run end to end without them, but their saved outputs show every intermediate result.

With the files in this repository you can inspect the communities, rebuild the final graph from `deposit/graph_edges_final.csv` or from the node embeddings, recompute modularity, the semantic gain, the topic gain and the spatial ratio, and redraw Figures 2–4.

All stochastic steps use fixed seeds (Louvain seeds 0–9; other steps seed 42). The analysis was run with Python 3.11 and the packages `numpy`, `pandas`, `scipy`, `scikit-learn`, `networkx`, `igraph`, `leidenalg`, `torch`, `transformers`, `sentence-transformers`, `gliner` and `matplotlib`. Small numerical differences can appear with other versions of these packages.

## License

The code is released under the MIT License (see `LICENSE`). The node-level data files and figures are released under the Creative Commons Attribution 4.0 International License (CC BY 4.0). Please cite the article above when you use them.


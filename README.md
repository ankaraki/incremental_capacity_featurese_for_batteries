# Lithium-Ion Battery Ageing Datasets Used in This Study

This repository lists the public lithium-ion battery ageing datasets used in the following manuscript:

> Title: Beyond measured capacity: assessing the independent predictive value of incremental capacity features for lithium-ion batteries
> Submitted to the Journal of Energy Storage

All datasets were produced and published by third parties. This repository does not host or redistribute the data. Each dataset should be obtained from its original source through the links below.

## Datasets

| Dataset | Cathode chemistry | Nominal capacity | Cells in source dataset | Source | References |
|---|---|---|---|---|---|
| XJTU | NCM (LiNi0.5Co0.2Mn0.3O2) | 2.0 Ah | 55 | [10.5281/zenodo.10963339](https://doi.org/10.5281/zenodo.10963339) | [1], [2], [3] |
| TJ-NCA | NCA (LiNi0.86Co0.11Al0.03O2) | 3.5 Ah | 66 | [10.5281/zenodo.6405084](https://doi.org/10.5281/zenodo.6405084) | [4], [5] |
| TJ-NCM | NCM (LiNi0.83Co0.11Mn0.07O2) | 3.5 Ah | 55 | [10.5281/zenodo.6405084](https://doi.org/10.5281/zenodo.6405084) | [4], [5] |
| CALCE | LCO (LiCoO2) | 1.1 Ah (CS2), 1.35 Ah (CX2) | See source | [calce.umd.edu/battery-data](https://calce.umd.edu/battery-data) | [6], [7] |
| MIT | LFP (LiFePO4) | 1.1 Ah | 124 | [data.matr.io/1](https://data.matr.io/1) | [8] |

The cell counts describe the source datasets as published. The cells used in this study are listed in the next section.

### Notes on each source

- **XJTU** (Xi'an Jiaotong University): 18650 cells cycled at room temperature under six charge and discharge strategies. Download `Battery Dataset.zip`.
- **TJ-NCA and TJ-NCM** (Tongji University): 18650 cells cycled at 25, 35, and 45 °C. Download `Dataset_1_NCA_battery.zip` for TJ-NCA and `Dataset_2_NCM_battery.zip` for TJ-NCM. The third dataset in the same record (`Dataset_3_NCM_NCA_battery.zip`) was not used.
- **CALCE** (Center for Advanced Life Cycle Engineering, University of Maryland): prismatic cells. The source page provides a separate download for each cell in the CS2 and CX2 series.
- **MIT** (Severson et al., 2019): cylindrical LFP/graphite cells cycled at 30 °C under fast-charging protocols with a common 4C discharge. The platform hosts several projects. This study used the project "Data-driven prediction of battery cycle life before capacity degradation".

## Cells used in this study

| Dataset | Cells or batches used | Cells excluded and reason |
|---|---|---|
| XJTU | [TO COMPLETE] | [TO COMPLETE] |
| TJ-NCA | [TO COMPLETE] | [TO COMPLETE] |
| TJ-NCM | [TO COMPLETE] | [TO COMPLETE] |
| CALCE | [TO COMPLETE, for example cell identifiers] | [TO COMPLETE] |
| MIT | [TO COMPLETE, for example batch dates] | [TO COMPLETE] |

Datasets accessed: [MONTH YEAR]

## Licences and terms of use

| Dataset | Terms stated by the source |
|---|---|
| XJTU | CC BY 4.0 |
| TJ-NCA, TJ-NCM | CC BY 4.0 |
| CALCE | Described as open access. The provider asks that publications cite the related CALCE articles. |
| MIT | See the source platform |

Users are responsible for complying with the terms of each provider. No licence in this repository applies to the third-party datasets.

## Citation

Users of these datasets should cite the original publications listed below.

## References

1. F. Wang, Z. Zhai, B. Liu, S. Zheng, Z. Zhao, and X. Chen, "Open access dataset, code library and benchmarking deep learning approaches for state-of-health estimation of lithium-ion batteries," *Journal of Energy Storage*, vol. 77, 109884, 2024. https://doi.org/10.1016/j.est.2023.109884
2. F. Wang, Z. Zhai, Z. Zhao, Y. Di, and X. Chen, "Physics-informed neural network for lithium-ion battery degradation stable modeling and prognosis," *Nature Communications*, vol. 15, 4332, 2024. https://doi.org/10.1038/s41467-024-48779-z
3. F. Wang, "Project - Physics-informed neural network for lithium-ion battery degradation stable modeling and prognosis," dataset, Zenodo, 2024. https://doi.org/10.5281/zenodo.10963339
4. J. Zhu et al., "Data-driven capacity estimation of commercial lithium-ion batteries from voltage relaxation," *Nature Communications*, vol. 13, 2261, 2022. https://doi.org/10.1038/s41467-022-29837-w
5. J. Zhu et al., "Data-driven capacity estimation of commercial lithium-ion batteries from voltage relaxation," dataset, version 2, Zenodo, 2022. https://doi.org/10.5281/zenodo.6405084
6. W. He, N. Williard, M. Osterman, and M. Pecht, "Prognostics of lithium-ion batteries based on Dempster-Shafer theory and the Bayesian Monte Carlo method," *Journal of Power Sources*, vol. 196, no. 23, pp. 10314-10321, 2011. https://doi.org/10.1016/j.jpowsour.2011.08.040
7. Y. Xing, E. W. M. Ma, K.-L. Tsui, and M. Pecht, "An ensemble model for predicting the remaining useful performance of lithium-ion batteries," *Microelectronics Reliability*, vol. 53, no. 6, pp. 811-820, 2013. https://doi.org/10.1016/j.microrel.2012.12.003
8. K. A. Severson et al., "Data-driven prediction of battery cycle life before capacity degradation," *Nature Energy*, vol. 4, no. 5, pp. 383-391, 2019. https://doi.org/10.1038/s41560-019-0356-8

## Contact

[NAME AND EMAIL, or remove this section during double-blind review]

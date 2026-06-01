Long-Term Governance and the Development of Pre-Columbian Complex Societies in the Rio Frio Basin, Sierra Nevada de Santa Marta, Colombia (under review)
--------------------------------------------------------------

This repository contains the R code and data used to analyze long-term patterns of governance, residential aggregation, architectural investment, ceramic differentiation, demographic centralization, and inequality in pre-Columbian communities of the Rio Frio basin (Sierra Nevada de Santa Marta, Colombia) across the Neguanje, Buritaca, and Tairona periods.

Repository Structure:
----------------------------------

1. RData:
   - Contains the spatial and analytical data files used to reproduce the analyses:
     • POLYGON_SURVEY_RIO_FRIO.RData
     • NEGUANJE_STRUCTURES.RData
     • BURITACA_STRUCTURES.RData
     • TAIRONA_STRUCTURES.RData
     • NEGUANJE_WIDE_FORMAT_DATABASE_2026.RData
     • BURITACA_WIDE_FORMAT_DATABASE_2026.RData
     • TAIRONA_WIDE_FORMAT_DATABASE_2026.RData
     • TAIRONA_POLYGONS_SITES.RData
     • GINI_DATABASE_ALL_RECORDS.RData
     • RF13_NEG_POLY_GINI.RData
     • RF13_BUR_POLY_GINI.RData
     • RF13_TAI_POLY_GINI.RData
2. R Code Files:
   - The main R Markdown file contains the code to:
   a) Load required packages.
   b) Download the datasets directly from GitHub.
   c) Process spatial, demographic, architectural, ceramic, and comparative Gini datasets.
   d) Calculate nearest-neighbor metrics, LISA clusters, rank-size curves, Coefficient A, Coefficient B, regression models, Gini coefficients, PCA, PERMANOVA, multivariate dispersion, and non-parametric tests.
   e) Generate the figures, tables, and numerical summaries as presented in the manuscript.

Software and Key Package Versions:
----------------------------------
- R version: [R 4.5.2]
- Key R packages used in this project include (with version numbers):
     • boot: version 1.3.32
     • broom: version 1.0.12
     • cluster: version 2.1.8.2
     • dplyr: version 1.2.0
     • FactoMineR: version 2.13
     • factoextra: version 2.0.0
     • ggplot2: version 4.0.2
     • ggspatial: version 1.1.10
     • ineq: version 0.2.13
     • knitr: version 1.51
     • lmtest: version 0.9.40
     • MASS: version 7.3.65
     • patchwork: version 1.3.2
     • readr: version 2.2.0
     • sandwich: version 3.1.1
     • scales: version 1.4.0
     • sf: version 1.0.24
     • spData: version 2.3.4
     • spdep: version 1.4.2
     • spatstat.data: version 3.1.9
     • spatstat.explore: version 3.8.0
     • spatstat.geom: version 3.7.3
     • spatstat.random: version 3.4.5
     • spatstat.univar: version 3.1.7
     • tidyr: version 1.3.2
     • vegan: version 2.7.2
     • viridis: version 0.6.5

Getting Started:
----------------------------------
1. Clone or download this repository.
2. Open the main R Markdown file in RStudio.
3. Ensure that you have an active Internet connection; the code downloads the required RData files directly from GitHub.
4. Install the required R packages if they are not already available in your R environment.
5. Run the R script from top to bottom to reproduce the analyses and generate all figures, tables, and numerical summaries as presented in the manuscript.
6. For any issues, consult the comments in the code or contact the corresponding author.

Manuscript Summary:
----------------------------------
Comparative archaeology increasingly challenges the assumption that the formation and development of complex societies required a single coercive authority. This article examines how residential, architectural, and ceramic differentiation evolved over more than a thousand years of pre-Columbian occupation in the Río Frío basin, on the western slopes of the Sierra Nevada de Santa Marta in Colombia. Using data from a region-wide archaeological program, we assess whether the long-term sequence produced a single hierarchy linking population scale, investment in terraces, and ceramic complexity, or whether these dimensions followed largely independent trajectories. At the site level, residential aggregation intensified, while decorated pottery, ceramic diversity, and domestic architecture varied along partially independent axes, and vessel size showed no association with settlement scale. At the regional scale, local clustering and architectural investment grew, but demographic dominance did not converge into a single supreme center, and ceramic centralization followed a spatial logic distinct from that of the population. Comparison with non-state complex societies in East Asia, the Carpathian Basin, the Middle Niger, Polynesia, the Alto Magdalena, and the Sabana de Bogotá places the Río Frío basin trajectory within a broader range of governance configurations in which authority was distributed rather than concentrated. Polygon-level residential terrace-area Gini coefficients, evaluated against the GINI Project Simple and Complex Chiefdom comparison groups, fall consistently below their site-level house-area distributions. The combined evidence supports a scalar interpretation in which differentiation and demographic primacy did not coalesce into a unified hierarchical regime within the basin.

For questions or further information, please contact: lms313@pitt.edu

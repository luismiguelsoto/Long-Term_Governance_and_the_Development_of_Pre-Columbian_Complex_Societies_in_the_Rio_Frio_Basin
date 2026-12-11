Long-Term Governance and the Development of Pre-Columbian Complex Societies in the Rio Frio Basin, Sierra Nevada de Santa Marta, Colombia (under review)
--------------------------------------------------------------

This repository contains the R code and data used to analyze long-term patterns of residential aggregation, architectural investment, ceramic differentiation, and regional centralization in pre-Columbian communities of the Rio Frio basin (Sierra Nevada de Santa Marta, Colombia) across the Neguanje, Buritaca, and Tairona periods.

Repository Structure:
----------------------------------

1. RData:
   - Contains the spatial and analytical data files used to reproduce the analyses:
     - POLYGON_SURVEY_RIO_FRIO.RData
     - NEGUANJE_STRUCTURES.RData
     - BURITACA_STRUCTURES.RData
     - TAIRONA_STRUCTURES.RData
     - NEGUANJE_WIDE_FORMAT_DATABASE_2026.RData
     - BURITACA_WIDE_FORMAT_DATABASE_2026.RData
     - TAIRONA_WIDE_FORMAT_DATABASE_2026.RData
     - TAIRONA_POLYGONS_SITES.RData
   - The wide-format databases record, for each site of each period, site area, terrace count, the median diameter of the field-measured terraces in the site polygon, ceramic counts by category, vessel rim diameter, Simpson diversity, richness, and the site keys Poly_ID and Poly_ALL.
2. R Code Files:
   - FRONTIERS_RIO_FRIO_2026.Rmd, the R Notebook, and FRONTIERS_RIO_FRIO_2026.html, its rendered output, both located in the RData folder. The R Notebook contains the code to:
     - a) Load required packages, installing from CRAN any package that is missing.
     - b) Download the datasets directly from GitHub and confirm that they are the current versions.
     - c) Process the spatial, architectural, and ceramic datasets by period, and retrieve the boundary and elevation layers used in the location map.
     - d) Calculate the chi-square test with Cramér's V for site-size classes, Kruskal-Wallis tests with epsilon-squared, Gini coefficients with 95% percentile bootstrap intervals and Lorenz curves, negative binomial and fractional logit regressions with HC3 standard errors, primacy ratios, Coefficient B for twelve equal-area rings, and quasibinomial distance models.
     - e) Generate the figures, tables, and numerical summaries as presented in the manuscript.

Software and Key Package Versions:
----------------------------------
- R version: [R 4.6.1]
- Key R packages used in this project include (with version numbers):
  - boot: version 1.3.32
  - dplyr: version 1.2.1
  - elevatr: version 0.99.1
  - geodata: version 0.6.9 (optional, used for the boundary layers of the location map)
  - ggplot2: version 4.0.3
  - ggspatial: version 1.1.11
  - ineq: version 0.2.13
  - knitr: version 1.52
  - lmtest: version 0.9.40
  - MASS: version 7.3.65
  - patchwork: version 1.3.2
  - ragg: version 1.5.2
  - rnaturalearth: version 1.2.0
  - rnaturalearthdata: version 1.0.0
  - sandwich: version 3.1.3
  - scales: version 1.4.0
  - sf: version 1.1.3
  - terra: version 1.9.50
  - tibble: version 3.3.1
  - tidyr: version 1.3.2

Getting Started:
----------------------------------
1. Clone or download this repository.
2. Open the R Notebook (RData/FRONTIERS_RIO_FRIO_2026.Rmd) in RStudio, or open FRONTIERS_RIO_FRIO_2026.html in a web browser to view the results without running the code.
3. Ensure that you have an active Internet connection; the code downloads the required RData files directly from GitHub, as well as the boundary and elevation layers for the location map, which are kept in R's user cache folder for later runs.
4. Install the required R packages if they are not already available in your R environment; the first code chunk installs any missing package from CRAN.
5. Run the R Notebook from top to bottom to reproduce the analyses and generate all figures, tables, and numerical summaries as presented in the manuscript. Figures are saved in a "figures" folder next to the notebook.
6. For any issues, consult the comments in the code or contact the corresponding author.

Manuscript Summary:
----------------------------------
This article asks whether growth in scale brought residence, domestic architecture and elaborated pottery together in the same places. It follows these dimensions across the Neguanje, Buritaca and Tairona occupations of the Río Frío basin in Colombia's Sierra Nevada de Santa Marta. Survey records of site extent, residential terraces and pottery are compared site by site and across the basin with proportions and medians, so that larger sites do not stand out simply for yielding more material. As settlement grew, residential extent became more concentrated among sites, yet platforms kept a similar size, and the share of decorated pottery rose without following site size or terrace number. Regionally, no primate site emerged, and residential structures became less centralized as a second nucleus formed, while decorated pottery concentrated toward the main nucleus in the Tairona period. These dimensions did not covary strongly, a decoupling rather than a bundling. The record fits neither a single center that gathered them nor undifferentiated settlements, pointing instead to moderate aggregation without primacy. Settlement data cannot reveal the institutions behind this pattern, but they show which spatial configurations of residence and valued goods occurred and offer a longitudinal case for comparative studies of past governance.

For questions or further information, please contact: lms313@pitt.edu

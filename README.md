
# MB5370 – R for Marine Science

## Overview

This repository contains R programming exercises, datasets, Quarto documents, and scientific outputs developed for the R for Marine Science component of **MB5370 – Techniques in Marine Science 1** at James Cook University (JCU), Australia.

The workshops focus on developing practical skills in data manipulation, scientific visualisation, and reproducible analysis using R.

## Workshop Activities

| Workshop | Source document | Focus |
|---|---|---|
| Workshop 1 | `docs/Workshop1_RMarSci.qmd` | Introductory R data handling and analysis |
| Workshop 1.6 | `docs/Workshop_1.6_R4MarSci.qmd` | Additional data wrangling exercises |
| Workshop 2 | `docs/Workshop2_R4MarSci.qmd` | Marine and environmental data analysis |
| Workshop 3 | `docs/Workshop3_R4MarSci.qmd` | Applied marine science analysis |
| Workshop 3.3 | `docs/Workshop3.3_R4MarSciQFish.qmd` | Queensland fisheries analysis |

Additional exercises and scripts are available in the `code/` directory.

## Repository Structure

```text
MB5370_-R4MarineScience/
├── code/
│   ├── W2_FinalEx.qmd
│   └── diw_sensor.R
├── data/
│   ├── workshop1/
│   ├── workshop2/
│   └── workshop3/
├── docs/
│   ├── Workshop1_RMarSci.qmd
│   ├── Workshop_1.6_R4MarSci.qmd
│   ├── Workshop2_R4MarSci.qmd
│   ├── Workshop3_R4MarSci.qmd
│   └── Workshop3.3_R4MarSciQFish.qmd
├── figures/
├── .gitignore
└── README.md
```

### Directory Descriptions

- **`code/`** – Additional R scripts and Quarto exercises.
- **`data/`** – Datasets organised by workshop.
- **`docs/`** – Quarto source documents containing workshop analyses.
- **`figures/`** – Figures and visual outputs associated with the analyses.

## Software and Reproducibility

The repository uses **R**, **RStudio**, and **Quarto**.

To explore the analyses:

1. Clone or download this repository.
2. Open the repository in RStudio.
3. Install any R packages required by the relevant script or Quarto document.
4. Open the workshop `.qmd` file in the `docs/` directory.
5. Check the dataset paths and locate the corresponding input files in `data/`.
6. Run the R code or render the document using Quarto.

For example, to render Workshop 1 from the repository root:

```bash
quarto render docs/Workshop1_RMarSci.qmd
```

Successful rendering depends on the required packages, datasets, and file paths being available. Individual documents may require additional setup.

## Academic Context

These materials were developed as part of postgraduate coursework in marine science at James Cook University. The repository documents my progression in R programming, scientific data analysis, and reproducible computational workflows.

## Author

**Rowwyn Lontayao**  
Master of Marine Biology  
James Cook University, Australia

**ePortfolio:** [MB5370 – Techniques in Marine Science 1](https://sites.google.com/view/mb5370-module1-lontayao/home)

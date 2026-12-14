# Graphical Analysis of Metagenomic Studies in Food Waste and Composting

## Project Overview

This repository contains the Python notebooks used to generate the graphical analyses presented in a systematic review of metagenomic studies related to food waste and composting.

The notebooks provide visual representations of the temporal distribution of studies, sequencing technologies, process characteristics, microbial composition, metabolic pathways, and ecological interactions reported in the selected literature.

## Repository Structure

```text
Graphical_analysis/
│
├── notebooks/
│   ├── metagenome_review1.ipynb
│   ├── metagenome_review2.ipynb
│   └── metagenome_review3.ipynb
│
└── README.md
```

## Graphical Analyses

### 1. metagenome_review1.ipynb

This notebook contains the code used to generate:

- **Figure 2A:** Temporal distribution of metagenomic studies.
- **Figure 2B:** Sequencing platforms used in metagenomic studies.
- **Figure 3:** Thermal regime according to the process.
- **Figure 4:** Distribution of studies by process and scale.

### 2. metagenome_review2.ipynb

This notebook contains the code used to generate:

- **Figure 5:** Relative frequency of microbial groups reported by substrate groups.
- **Figure 6:** Sankey diagram showing the co-occurrence of reports of microbial groups and metabolic pathways.

### 3. metagenome_review3.ipynb

This notebook contains the code used to generate:

- **Figure 7:** Temporal evolution of mentions of (A) metabolic functions and (B) ecological interactions, shown in cumulative proportion charts.

## Requirements and Dependencies

The analyses were developed using Python and Jupyter Notebook / Google Colab.

The following Python libraries are required:

- pandas
- numpy
- matplotlib
- seaborn
- scipy
- scikit-learn
- networkx
- plotly

### Installation

The dependencies can be installed using pip:

```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn networkx plotly
```

## Usage

The notebooks can be opened and executed using:

- [Google Colab](https://colab.research.google.com/)
- [Jupyter Notebook](https://jupyter.org/)

To reproduce the graphical analyses, open the corresponding notebook and execute its cells in sequence, ensuring that the required input data and Python dependencies are available.

## Reproducibility

This repository provides the computational scripts used to generate the graphical representations included in the systematic review. The notebooks are organized according to the corresponding figures in the manuscript.

## Authors

Contributions to the graphical analyses were made by the authors of the systematic review.

## Data Availability

The graphical analyses presented in this repository are based on a shared dataset compiled during the systematic review.

The dataset and its availability are subject to the applicable data-sharing permissions and conditions.

## Computational Reproducibility

The notebooks are provided as supplementary computational material associated with the systematic review.

Further documentation and verification of computational reproducibility may be incorporated as the repository is updated.

## Software and Tools

The analyses were developed in Python using the libraries listed in `requirements.txt`. The notebooks are compatible with Google Colab and Jupyter Notebook, subject to the availability of the required input data and dependencies.

## Repository Updates

This repository may be updated to improve documentation, computational reproducibility, and compatibility with the software environments used to generate the figures.

# Data and Analysis Code: The Role of Context-aware Technological Devices and External Context in Mental Health Interventions

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/karkouri-zakaria/context-aware-mental-health-review/blob/main/analysis.ipynb)
[![Live Dataset (Google Sheets)](https://img.shields.io/badge/Live_Dataset-Google_Sheets-34A853?logo=googlesheets&logoColor=white)](https://docs.google.com/spreadsheets/d/1yVtEYCLz2WjjRdqe9_AmNn1oYVFKBJQXyHwp35CIMmA/edit?usp=sharing)
[![Zenodo](https://zenodo.org/badge/DOI/10.5281/zenodo.24713946.svg)](https://doi.org/10.5281/zenodo.24713946)
<!-- Uncomment and complete once published:
[![Paper DOI](https://img.shields.io/badge/Paper_DOI-TBC-blue)]([TBC: Paper URL / DOI])
[![License](https://img.shields.io/badge/License-[TBC]-green.svg)](LICENSE)
-->

**Authors:** Zakaria Karkouri, Sven Casteleyn, Carlos Granell  
**Affiliation:** GEOTEC Research Group, Department of Computer Languages and Systems, Universitat Jaume I, Spain  
**Publication:** *Pervasive and Mobile Computing* (Submitted / Under Review, 2026)  
**Data & Code (Zenodo):** [10.5281/zenodo.24713946](https://doi.org/10.5281/zenodo.24713946)  
**Live Online Dataset:** [Google Sheets (Living Version)](https://docs.google.com/spreadsheets/d/1yVtEYCLz2WjjRdqe9_AmNn1oYVFKBJQXyHwp35CIMmA/edit?usp=sharing)

---

## Overview

This repository provides the **data charting dataset** (`database.xlsx`) and **reproducible Python analysis and visualization notebook** (`analysis.ipynb`) accompanying our PRISMA-ScR–compliant scoping review on how consumer-grade mobile and wearable technologies capture and leverage **external context** (physical, social, and computational/temporal) in digital mental health interventions targeting DSM-5-TR mental disorders.

It is structured for **Zenodo archival** alongside the published paper, providing both:
1. **A frozen, versioned snapshot (`database.xlsx` + `analysis.ipynb` + `charts/`)** preserving the exact data, code, and vector PDF figures used at the time of publication.
2. **A live online reference** via the [Google Sheets dataset](https://docs.google.com/spreadsheets/d/1yVtEYCLz2WjjRdqe9_AmNn1oYVFKBJQXyHwp35CIMmA/edit?usp=sharing) and Google Colab badge for ongoing access and updates.

- **Databases searched:** Scopus, Web of Science Core Collection, APA PsycInfo, and PubMed (MEDLINE), from inception through **February 5, 2026**.
- **Study selection summary:** 16,319 records identified → 8,445 deduplicated records screened (prioritized with ASReview LAB v3.0rc0) → 186 full-text articles independently assessed by two reviewers → **40 included studies**.
- **Registration and protocol:** This scoping review was not registered in a public registry, and no separate review protocol was prepared or published prior to conducting the review.

---

## Repository Contents

```text
.
├── README.md                              # Dataset, figures, and code documentation
├── analysis.ipynb                         # Python notebook reproducing all descriptive counts and visualizations (Q1–Q7)
├── database.xlsx                          # Frozen extraction and screening workbook (sheets: Final, Relevant, Master)
└── charts/                                # Publication figures exported as vector PDFs
    ├── FlowChart.pdf                      # Figure 1: PRISMA study selection flow diagram
    ├── DisordersDevicesHisto.pdf          # Figure 2: Annual disorders, platforms, and study volume (Q1–Q2)
    ├── bubbleChart.pdf                    # Figure 3: Context mapping matrix — What / How / What For (Q3–Q5)
    ├── DualSunburst.pdf                   # Figure 4: Dual-perspective hierarchical context sunburst (Q3–Q4)
    ├── mechanismClassificationStacked.pdf # Figure 5: Delivery mechanisms by delivery paradigm (Q6)
    └── EMSTDheatmap.pdf                   # Figure 6: Evaluation dimensions across study designs (Q7)
```

### Dataset Description (`database.xlsx`)

The Excel workbook [`database.xlsx`](database.xlsx) preserves the study records across three sheets:
- **`Final`**: The 40 included studies coded across all seven review dimensions (Q1–Q7: targeted DSM-5-TR disorders, technology platforms, external context types, capture techniques, intervention purposes, delivery mechanisms/paradigms, and evaluation designs/dimensions), plus the `CD` (participant diagnostic status) column classifying each study into four mutually exclusive categories: `Diagnosed Disorder` (`DD`; disorder explicitly stated and participants clinically diagnosed), `Stated Disorder` (`SD`; disorder stated, participants identified via screening), `Symptom-Framed` (`SF`; framed around disorder symptoms with symptom screening), and `Framed / Untested` (`FU`; framed around a disorder or its symptoms without formal clinical diagnosis or baseline screening).
- **`Relevant`**: Full-text screening pool and eligibility decisions.
- **`Master`**: Combined bibliographic and extraction records.

For any post-publication additions or corrections, refer to the [live Google Sheets dataset](https://docs.google.com/spreadsheets/d/1yVtEYCLz2WjjRdqe9_AmNn1oYVFKBJQXyHwp35CIMmA/edit?usp=sharing).

---

## Reproducing the Analysis

All quantitative summaries and all six publication figures (Figures 1–6, including the PRISMA study selection flow diagram `FlowChart.pdf` and all Q1–Q7 visualizations) are generated by [`analysis.ipynb`](analysis.ipynb) (Python 3.13).

### Option A: Run Online in Google Colab

Click the **Open in Colab** badge at the top of this README and run **Runtime → Run all**. The notebook installs `kaleido==0.2.1` automatically and loads the live Google Sheets extraction table.

### Option B: Run Locally (with Frozen Snapshot or Live Sheet)

1. Create a Python 3.13 virtual environment and install dependencies:
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install numpy pandas openpyxl scipy matplotlib seaborn plotly "kaleido==0.2.1" jupyter
   ```
2. Launch Jupyter and open `analysis.ipynb`:
   ```bash
   jupyter notebook analysis.ipynb
   ```
   *(Section 4 automatically falls back to the frozen local `'database.xlsx'` snapshot when offline, or you can set `USE_LOCAL_SNAPSHOT = True` to force loading the local workbook.)*

---

## Funding and Competing Interests

- **Support:** This work was supported by the Generalitat Valenciana (Conselleria de Educación, Cultura, Universidades y Empleo) through the Santiago Grisolía predoctoral grant program (grant number `CIGRIS/2024/245`) awarded to Zakaria Karkouri. The funding body had no role in the study design, data collection, analysis, interpretation of the data, writing of the manuscript, or the decision to submit the article for publication.
- **Competing Interests:** The authors declare that they have no known competing financial interests or personal relationships that could have appeared to influence the work reported in this paper.

---

## Citation

If you use this dataset or analytical code, please cite both the Zenodo archive and the accompanying article:

```bibtex
@article{karkouri2026contextaware,
  author  = {Karkouri, Zakaria and Casteleyn, Sven and Granell, Carlos},
  title   = {The Role of Context-aware Technological Devices and External Context in Mental Health Interventions: A Scoping Review},
  journal = {Pervasive and Mobile Computing},
  year    = {2026},
  note    = {Submitted / Under Review},
}

@dataset{karkouri2026dataset,
  author    = {Karkouri, Zakaria and Casteleyn, Sven and Granell, Carlos},
  title     = {Dataset and Analysis Code for: The Role of Context-aware Technological Devices and External Context in Mental Health Interventions: A Scoping Review},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.24713946},
  url       = {https://doi.org/10.5281/zenodo.24713946}
}
```

---

## License

[TBC: e.g., MIT License for code (`analysis.ipynb`) and Creative Commons Attribution 4.0 International (CC-BY-4.0) for the dataset (`database.xlsx`) and documentation.]

## Contact

For questions regarding the dataset or code, please contact **Zakaria Karkouri** at `karkouri@uji.es` (or open an issue in this repository).

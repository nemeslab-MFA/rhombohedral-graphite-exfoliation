# Data processing Python notebooks

For the paper: Márity, K. et al. *Enrichment of rhombohedral stacking by mechanical exfoliation of graphite*.

Jupyter notebooks that process the Raman and STM data and plot the figures of the paper.
The source data are published on Zenodo: https://doi.org/10.5281/zenodo.21222949

As opposed to the paper, the plots are prepared using Bokeh, to allow easy zooming, panning, and exploring values on the plots.

Package versions used are explicitly printed in the notebooks for better reproducibility.

## View the plots online

**[View all interactive visualizations](https://nemeslab-mfa.github.io/rhombohedral-graphite-exfoliation/)**

## Notebooks

- `plot_fig2.ipynb`: classification of the stacking sequence from the skewness of the Raman 2D peak
- `plot_fig3.ipynb`: large-area statistics of pristine and exfoliated graphite, including Table 1
- `plot_fig4.ipynb`: a graphite flake before and after blade-assisted exfoliation
- `plot_fig5.ipynb`: stacking domains under uniaxial strain
- `plot_fig6.ipynb`: STM measurement of rhombohedral graphite on hBN

Figure 1 is a drawing and has no source data.

## Installation

Install required packages quickly by:

```bash
pip install -r requirements.txt
```

The Raman maps are processed with [ramantools](https://github.com/zrbyte/ramantools), the STM data with [rhkpy](https://github.com/zrbyte/rhkpy).

## Usage

The notebooks automatically download the required data from Zenodo into the `data` folder if they're missing locally.
Simply run all cells.
The unpacked data of Figure 2 take 1.2 GB and those of Figure 3 take 3.5 GB.

HTML exports of all notebooks are also supplied in the repository.
To just view the HTML files locally, download them (green "Code" button, "Download ZIP").

# Horsefly Watershed Connectivity Restoration Plan (WCRP)

A Quarto + Jupyter-based technical report and website maintained by the Canadian Wildlife Federation (CWF) that evaluates aquatic connectivity in the Horsefly River watershed, produces tables and maps, and prioritizes barrier remediation for anadromous salmon species.

---

Table of contents
- About
- Features
- Repository layout
- Prerequisites
- Quickstart (local render)
- Reproducibility (R + Python environments)
- Data & API notes
- Deployment
- Contributing
- License & contact

## About

Purpose: combine local knowledge, spatial data, and connectivity modelling to assess habitat connectivity for Sockeye, Chinook, and Coho salmon in the Horsefly River watershed and to prioritize barrier mitigation actions.

Audience: project maintainers, technical reviewers, watershed planners, and collaborators who will run analyses, update content, or deploy the site.

## Features

- Quarto book with .qmd chapters and embedded R and Python code
- Jupyter notebooks for interactive analysis and figures
- R-based tables (flextable) and automated figure generation
- Uses reticulate to call Python APIs from R
- Outputs: HTML site, PDF, and DOCX
- Netlify deployment configuration included

## Repository layout (top-level)
```
README.md
_quarto.yml                # Quarto book configuration (chapters, formats)
index.qmd                  # Book landing page
content/                   # Chapter source (.qmd, .ipynb), images, data
  python/                  # Python helper scripts used by the book (API calls)
  Rscripts/                # R helper scripts (table formatting, helpers)
  data/                    # CSV files referenced by the qmds
_book/                     # Rendered output (generated)
renv.lock                  # R environment lockfile (packages + Python venv info)
renv/                      # renv metadata and settings
requirements.txt           # Python dependencies for notebooks
style.css                  # CSS used by HTML output
netlify.toml               # Netlify deployment configuration
watershed-quarto.Rproj     # RStudio project (optional)
```

## How it fits together

_quarto.yml defines the book (order of chapters and formats). Each chapter (.qmd) runs R code, reads CSVs from content/data, and may call Python helper scripts through reticulate (content/python). Rendering the book produces HTML in _book/ (or PDF/DOCX when requested).

## Prerequisites

- R (use renv::restore() to match renv.lock)
- Quarto (https://quarto.org)
- RStudio (recommended) or command-line R
- Python 3.8 (recommended per renv.lock)
- pip and virtualenv (or conda) for Python packages

## Quickstart — local render
1. Clone the repository and enter the directory:

```bash
git clone https://github.com/nmazany-wright/horsefly-wcrp.git
cd horsefly-wcrp
```

2. Create and activate a Python virtual environment (match renv.lock):

```bash
python3.8 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

3. Restore R packages and configure reticulate:

- Open `watershed-quarto.Rproj` in RStudio, or from R:

```r
install.packages("renv")
renv::restore()
# Ensure reticulate uses the same venv:
# reticulate::use_virtualenv(".venv", required = TRUE)
```

4. Render the book:

- In RStudio: use the Build pane (Render Book)
- Or from the command line (requires Quarto):

```bash
quarto render
```

## Reproducibility notes

- R packages are pinned in `renv.lock`. Use `renv::restore()` to reproduce the R environment.
- Python packages are listed in `requirements.txt`. The repository has been developed against Python 3.8 — newer Python versions may be incompatible with reticulate or package versions used in the book.

## Data & API notes

- The book fetches some metrics at render-time using the Python helper `content/python/api_calls_v2.py`.
- Current endpoints used (unauthenticated GET requests):
  - Connectivity metrics: `https://cabd-pro.cwf-fcf.org/bcfishpass/functions/postgisftw.wcrp_habitat_connectivity_status_v2/items.json`
  - Structure counts: `https://cabd-pro.cwf-fcf.org/bcfishpass/functions/postgisftw.get_structure_count_spp/items.json`
- The API responses are converted to pandas DataFrames; the code expects specific keys/column names. If the API changes or requires authentication, update the Python helper to include auth headers or error handling.

## Deployment

- Netlify configuration (`netlify.toml`) is included. A typical Netlify build command is `quarto render` and the publish directory should be `_book/`.

## Contributing

- Create a feature branch, run the book locally (`quarto render`) and include a clear commit message.
- For changes to code or dependencies: update `renv.lock` or `requirements.txt` and document the change in the PR.
- Use meaningful PR titles (e.g., `docs: improve README.md`, `fix: update API call parameters`).

Suggested PR checklist:
- [ ] Rendered the book locally without errors
- [ ] Verified Python API calls work from the target environment
- [ ] Confirmed any dependency changes and updated lockfiles

## License & contact

- Add a LICENSE file if this repository should be openly licensed. If a license already exists, include a short summary here and a link to the LICENSE file.
- For questions, open an issue in this repository or contact the project maintainer at the Canadian Wildlife Federation.

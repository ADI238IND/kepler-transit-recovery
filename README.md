# Kepler transit detection and injection–recovery

**Aditya Singhal · Perihelion winter project · In progress**

How small a planet can a transit search reliably find? The first check is to recover Kepler-10 b. The next is to measure how often the same search recovers artificial transits hidden in real Kepler observations.

[Project guide](docs/exoplanet_project_guide.pdf) · [Test log](LOG.md) · [LaTeX source](report/report.tex) · [Template preview](report/template-preview.pdf)

## What has been checked

| Check | Outcome |
| --- | --- |
| Starter package | 13 tests passed on Python 3.12 |
| Synthetic example | 4.20030 days recovered for a 4.2-day input |
| Kepler-10, quarters 1–3 | Peak near 0.83750 days. [Grid diagnostic](LOG.md) |
| Injection demo | 80 synthetic trials completed |

These checks exercise the supplied software. The second target, eclipse checks, physical fit, real-data completeness experiment and student report are pending.

## Open a notebook

Run the setup cell first. In Colab, save a copy before editing. A runtime reset clears the local clone and downloaded data.

- [00 · Python and arrays](notebooks/00_python_crash_course.ipynb) · [Open in Colab](https://colab.research.google.com/github/ADI238IND/kepler-transit-recovery/blob/main/notebooks/00_python_crash_course.ipynb)
- [01 · Download and inspect](notebooks/01_download_and_plot.ipynb) · [Open in Colab](https://colab.research.google.com/github/ADI238IND/kepler-transit-recovery/blob/main/notebooks/01_download_and_plot.ipynb)
- [02 · Detrend and search](notebooks/02_detrend_and_bls.ipynb) · [Open in Colab](https://colab.research.google.com/github/ADI238IND/kepler-transit-recovery/blob/main/notebooks/02_detrend_and_bls.ipynb)
- [03 · Fit a transit](notebooks/03_fit_transit_radius.ipynb) · [Open in Colab](https://colab.research.google.com/github/ADI238IND/kepler-transit-recovery/blob/main/notebooks/03_fit_transit_radius.ipynb)
- [04 · Injection and recovery](notebooks/04_injection_recovery.ipynb) · [Open in Colab](https://colab.research.google.com/github/ADI238IND/kepler-transit-recovery/blob/main/notebooks/04_injection_recovery.ipynb)

## Run locally

```bash
git clone https://github.com/ADI238IND/kepler-transit-recovery.git
cd kepler-transit-recovery
python -m venv .venv
```

Activate with `.venv\Scripts\Activate.ps1` in Windows PowerShell or `source .venv/bin/activate` in Bash.

```bash
python -m pip install -r requirements.txt -e . jupyterlab
python -m pytest -q
python scripts/run_baseline.py --synthetic
python scripts/run_injection_recovery.py --synthetic --fast
python -m jupyterlab
```

The two demos write to `results/`. Keep raw FITS files local. Archive queries need network access. To build the working template, run `latexmk -pdf report.tex` from `report/` with a LaTeX distribution installed.

## Credits and AI assistance

The [organisers' template](https://github.com/Nightwings24/exoplanet-transit-winter-project) supplies the lessons, analysis code, tests and paper template. See the [original instructions](STARTER.md), [license](LICENSE) and [bibliography](docs/references.bib). Kepler data come from [MAST](https://archive.stsci.edu/kepler/).

ChatGPT assisted with repository setup, documentation, notebook paths, testing, debugging the period grid and preparing the LaTeX template. The checks above were run with AI assistance. The assessed analysis and write-up remain the participant's own work to complete.

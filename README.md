<div align="center">
  <h1>ARTSCAN III Xerostomia Modelling</h1>
  <p>Comparing manual and deep-learning contours for modelling grade ≥2 xerostomia 12 months after radiotherapy.</p>
  <p>
    <img alt="Python 3.10" src="https://img.shields.io/badge/Python-3.10-3776AB?style=flat-square&amp;logo=python&amp;logoColor=white">
    <img alt="Jupyter Notebook" src="https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat-square&amp;logo=jupyter&amp;logoColor=white">
    <img alt="scikit-learn 1.7.2" src="https://img.shields.io/badge/scikit--learn-1.7.2-3499CD?style=flat-square&amp;logo=scikitlearn&amp;logoColor=white">
  </p>
  <p>
    <a href="xerostomia_manual_vs_dl_logistic_pipeline.ipynb"><strong>Open the notebook</strong></a> ·
    <a href="#quickstart">Quickstart</a> ·
    <a href="#analysis-workflow">Analysis workflow</a> ·
    <a href="#how-to-cite">How to cite</a>
  </p>
</div>

---

## Quickstart

Install the dependencies in a Python 3.10 environment and open the notebook.

```sh
python -m pip install numpy==2.1.2 pandas==2.3.3 scipy==1.14.0 scikit-learn==1.7.2 statsmodels==0.14.6
python -m pip install jupyterlab matplotlib "joblib>=1.3" threadpoolctl
jupyter lab xerostomia_manual_vs_dl_logistic_pipeline.ipynb
```

Set `DATA_PATH` to your patient-level CSV. The settings cell lists the required columns, including paired mean EQD2 doses for the parotid glands, submandibular glands, and oral cavity.

## Analysis workflow

```text
Patient data → Five logistic regression models → Nested cross-validation → Paired bootstrap
```

The notebook displays model performance and sensitivity analysis tables and saves the ROC and calibration figures in `figures/`.

## How to cite

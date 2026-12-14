# Python Analysis and Machine Learning

## Overview

This section showcases the Python-based analytical workflow developed by our capstone project team to identify meaningful company segments and support business decision-making.

## Notebook

[Contact Segmentation Analysis](Contact_Segmentation_Analysis.ipynb)

The notebook is a confidentiality-conscious portfolio edition adapted from the team's original analytical work.

## Analytical Workflow

- Data preparation and cleaning
- Exploratory data analysis
- Interest category normalization
- Feature engineering and transformation
- Data standardization
- K-Means clustering
- Elbow method and silhouette score evaluation
- Cluster profiling and visualization

The original project team selected seven clusters based on statistical evaluation and business interpretability.

## Software Requirements

- Python 3
- Jupyter Notebook or JupyterLab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Openpyxl

The required Python libraries can be installed using:

`pip install pandas numpy matplotlib scikit-learn openpyxl`

## Dataset Requirements

The notebook requires an authorized Excel workbook named `authorized_dataset.xlsx` containing two worksheets:

**Companies:** Company identifiers and relevant financial and business characteristics.

**Sells:** Seller identifiers, product categories, sales record counts and customer classifications.

The required column names are:

- Companies: `uei`, `prime_obligated_usd`, `subs_received_usd_unverified`, `sbir_usd`, `primes_supplied`.
- Sells: `seller_uei`, `category`, `records`, `customer_type`.

The original client dataset is not included in this repository to protect confidentiality.

## Reproducing the Analysis

1. Install the required Python libraries.
2. Obtain an authorized and compatible dataset.
3. Place the Excel workbook in the notebooks directory.
4. Open the notebook using Jupyter Notebook or JupyterLab.
5. Execute the cells sequentially.

Results may differ depending on the dataset used. The original seven-cluster solution should be reassessed when working with a different dataset.

## Individual and Team Contributions

The Python analysis and machine learning workflow represent the collective technical work of the capstone project team.

My individual contributions focused on data privacy, ethics and governance, final report writing and review, business recommendations, and PowerPoint design and presentation.

## Privacy and Limitations

The portfolio notebook excludes original client records, identifiable company profiles and original notebook outputs. It demonstrates the analytical methodology rather than reproducing the original project results.

The workflow uses unsupervised learning for company segmentation and should not be interpreted as a validated supervised prediction model.

Any future use of client data or generated outputs must comply with applicable confidentiality and data governance requirements.

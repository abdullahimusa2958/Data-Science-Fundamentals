# Data Science Fundamentals

Lab notebooks from **LAG-CPE 313 – Data Science Fundamentals**: thirteen hands-on practicals that go from Python basics to evaluating machine-learning models.

Every lab is built around a real engineering problem in Nigerian agriculture, water or energy (solar boreholes, irrigation schemes, mini-grids, greenhouses, cold rooms), so each technique is used to answer a practical question rather than a toy one.

All notebooks were written and run in **Google Colab**.

---

## Labs

GitHub's built-in notebook preview sometimes fails on larger notebooks ("Unable to render code block"). Use the **nbviewer** link to read a lab with all its outputs and charts, or **Colab** to run it.

| # | Lab | Scenario | Key skills | Open |
|---|-----|----------|-----------|------|
| 00 | [Getting Started with Colab](Copy_of_Lab00_Getting_Started_with_Colab.ipynb) | Warm-up | Colab, cells, first chart | [nbviewer](https://nbviewer.org/github/abdullahimusa2958/Data-Science-Fundamentals/blob/main/Copy_of_Lab00_Getting_Started_with_Colab.ipynb) · [Colab](https://colab.research.google.com/github/abdullahimusa2958/Data-Science-Fundamentals/blob/main/Copy_of_Lab00_Getting_Started_with_Colab.ipynb) |
| 01 | [Python Basics](Copy_of_Lab01_Python_Basics_Village_Water_Scheme.ipynb) | Solar borehole for a village of 600 | Data types, operators, conditions, loops | [nbviewer](https://nbviewer.org/github/abdullahimusa2958/Data-Science-Fundamentals/blob/main/Copy_of_Lab01_Python_Basics_Village_Water_Scheme.ipynb) · [Colab](https://colab.research.google.com/github/abdullahimusa2958/Data-Science-Fundamentals/blob/main/Copy_of_Lab01_Python_Basics_Village_Water_Scheme.ipynb) |
| 02 | [Functions, Collections & Files](Lab02_Functions_Collections_Files_Fish_Farm.ipynb) | Catfish farm dissolved-oxygen readings | Functions, dicts, comprehensions, NumPy, file I/O | [nbviewer](https://nbviewer.org/github/abdullahimusa2958/Data-Science-Fundamentals/blob/main/Lab02_Functions_Collections_Files_Fish_Farm.ipynb) · [Colab](https://colab.research.google.com/github/abdullahimusa2958/Data-Science-Fundamentals/blob/main/Lab02_Functions_Collections_Files_Fish_Farm.ipynb) |
| 03 | [Data Acquisition](Lab03_Data_Acquisition_Irrigation_Scheme.ipynb) | Rice irrigation scheme in northern Nigeria | CSV, Excel, nested JSON, SQLite, raw logs, web APIs | [nbviewer](https://nbviewer.org/github/abdullahimusa2958/Data-Science-Fundamentals/blob/main/Lab03_Data_Acquisition_Irrigation_Scheme.ipynb) · [Colab](https://colab.research.google.com/github/abdullahimusa2958/Data-Science-Fundamentals/blob/main/Lab03_Data_Acquisition_Irrigation_Scheme.ipynb) |
| 04 | [Data Cleaning](Lab04_Cleaning_Smart_Meter_Data.ipynb) | Smart meters on a solar mini-grid | Duplicates, labels, timestamps, units, missing & invalid values | [nbviewer](https://nbviewer.org/github/abdullahimusa2958/Data-Science-Fundamentals/blob/main/Lab04_Cleaning_Smart_Meter_Data.ipynb) · [Colab](https://colab.research.google.com/github/abdullahimusa2958/Data-Science-Fundamentals/blob/main/Lab04_Cleaning_Smart_Meter_Data.ipynb) |
| 05 | [Descriptive Statistics](Lab05_Descriptive_Statistics_Solar_and_Weather.ipynb) | Sizing solar irrigation pumps near Kano | Centre, spread, percentiles, shape, seasonal summaries | [nbviewer](https://nbviewer.org/github/abdullahimusa2958/Data-Science-Fundamentals/blob/main/Lab05_Descriptive_Statistics_Solar_and_Weather.ipynb) · [Colab](https://colab.research.google.com/github/abdullahimusa2958/Data-Science-Fundamentals/blob/main/Lab05_Descriptive_Statistics_Solar_and_Weather.ipynb) |
| 06 | [Probability by Simulation](Lab06_Probability_by_Simulation_Boreholes.ipynb) | Borehole reliability & water safety | Conditional probability, Bayes' rule, binomial & normal distributions | [nbviewer](https://nbviewer.org/github/abdullahimusa2958/Data-Science-Fundamentals/blob/main/Lab06_Probability_by_Simulation_Boreholes.ipynb) · [Colab](https://colab.research.google.com/github/abdullahimusa2958/Data-Science-Fundamentals/blob/main/Lab06_Probability_by_Simulation_Boreholes.ipynb) |
| 07 | [Statistical Inference](Lab07_Inference_Solar_vs_Diesel_Pumps.ipynb) | Solar vs diesel pumps on 60 rice plots | Bootstrap CIs, permutation tests, t-tests, sampling bias | [nbviewer](https://nbviewer.org/github/abdullahimusa2958/Data-Science-Fundamentals/blob/main/Lab07_Inference_Solar_vs_Diesel_Pumps.ipynb) · [Colab](https://colab.research.google.com/github/abdullahimusa2958/Data-Science-Fundamentals/blob/main/Lab07_Inference_Solar_vs_Diesel_Pumps.ipynb) |
| 08 | [Exploratory Data Analysis](Lab08_EDA_Greenhouse_Tomatoes.ipynb) | 250 greenhouses on the Jos Plateau | Univariate/bivariate analysis, correlation heat maps, group comparisons | [nbviewer](https://nbviewer.org/github/abdullahimusa2958/Data-Science-Fundamentals/blob/main/Lab08_EDA_Greenhouse_Tomatoes.ipynb) · [Colab](https://colab.research.google.com/github/abdullahimusa2958/Data-Science-Fundamentals/blob/main/Lab08_EDA_Greenhouse_Tomatoes.ipynb) |
| 09 | [Decision Dashboard with Uncertainty](Lab09_Decision_Dashboard_with_Uncertainty.ipynb) | Irrigation decisions from a rainfall forecast ensemble | Ensemble probabilities, decision rules, dashboards, human review log | [nbviewer](https://nbviewer.org/github/abdullahimusa2958/Data-Science-Fundamentals/blob/main/Lab09_Decision_Dashboard_with_Uncertainty.ipynb) · [Colab](https://colab.research.google.com/github/abdullahimusa2958/Data-Science-Fundamentals/blob/main/Lab09_Decision_Dashboard_with_Uncertainty.ipynb) |
| 10 | [Feature Engineering](Lab10_Feature_Engineering_Cold_Room.ipynb) | Forecasting energy demand of a solar cold room | Feature creation & selection, time-based splits, leak-free pipelines | [nbviewer](https://nbviewer.org/github/abdullahimusa2958/Data-Science-Fundamentals/blob/main/Lab10_Feature_Engineering_Cold_Room.ipynb) · [Colab](https://colab.research.google.com/github/abdullahimusa2958/Data-Science-Fundamentals/blob/main/Lab10_Feature_Engineering_Cold_Room.ipynb) |
| 11 | [Supervised Learning](Lab11_Supervised_Learning_Rice_Plots.ipynb) | 500 rice plots in Kebbi State | Linear & logistic regression, decision trees | [nbviewer](https://nbviewer.org/github/abdullahimusa2958/Data-Science-Fundamentals/blob/main/Lab11_Supervised_Learning_Rice_Plots.ipynb) · [Colab](https://colab.research.google.com/github/abdullahimusa2958/Data-Science-Fundamentals/blob/main/Lab11_Supervised_Learning_Rice_Plots.ipynb) |
| 12 | [Model Evaluation](Lab12_Model_Evaluation_Borehole_Pumps.ipynb) | Water demand & pump-failure prediction | Regression metrics, cross-validation, confusion matrices, cost-based thresholds | [nbviewer](https://nbviewer.org/github/abdullahimusa2958/Data-Science-Fundamentals/blob/main/Lab12_Model_Evaluation_Borehole_Pumps.ipynb) · [Colab](https://colab.research.google.com/github/abdullahimusa2958/Data-Science-Fundamentals/blob/main/Lab12_Model_Evaluation_Borehole_Pumps.ipynb) |

---

## Tools & libraries

- **Python 3** in Google Colab
- `pandas` and `numpy` for data handling
- `matplotlib` for visualisation
- `scipy` for probability and statistical tests
- `scikit-learn` for feature engineering and machine learning
- `sqlite3`, `json`, `requests` for data acquisition
- `ipywidgets` for the interactive dashboard

## Running the notebooks

**In Google Colab (easiest):** click the **Colab** link next to any lab in the table above.

**Locally:**

```bash
git clone https://github.com/abdullahimusa2958/Data-Science-Fundamentals.git
cd Data-Science-Fundamentals
pip install pandas numpy matplotlib scipy scikit-learn ipywidgets requests openpyxl jupyter
jupyter notebook
```

Each lab generates its own dataset in its setup cell, so no extra data downloads are needed. Lab 3's web API task needs an internet connection.

## What I learned

Across the course the labs build one workflow, step by step: **acquire → clean → describe → reason about uncertainty → explore → engineer features → model → evaluate**. They also put weight on communicating results to non-technical decision-makers (water committees, farmers, NGOs), on avoiding data leakage, and on judging models by the real cost of their mistakes, not by accuracy alone.

---

*Coursework for LAG-CPE 313 – Data Science Fundamentals.*
# Data Science Fundamentals

Lab notebooks from **LAG-CPE 313 – Data Science Fundamentals**: thirteen hands-on practicals that go from Python basics to evaluating machine-learning models.

Every lab is built around a real engineering problem in Nigerian agriculture, water or energy (solar boreholes, irrigation schemes, mini-grids, greenhouses, cold rooms), so each technique is used to answer a practical question rather than a toy one.

All notebooks were written and run in **Google Colab**.

---

## Labs

| # | Lab | Scenario | Key skills |
|---|-----|----------|-----------|
| 00 | [Getting Started with Colab](Copy_of_Lab00_Getting_Started_with_Colab.ipynb) | Warm-up | Colab, cells, first chart |
| 01 | [Python Basics](Copy_of_Lab01_Python_Basics_Village_Water_Scheme.ipynb) | Solar borehole for a village of 600 | Data types, operators, conditions, loops |
| 02 | [Functions, Collections & Files](Lab02_Functions_Collections_Files_Fish_Farm.ipynb) | Catfish farm dissolved-oxygen readings | Functions, dicts, comprehensions, NumPy, file I/O |
| 03 | [Data Acquisition](Lab03_Data_Acquisition_Irrigation_Scheme.ipynb) | Rice irrigation scheme in northern Nigeria | CSV, Excel, nested JSON, SQLite, raw logs, web APIs |
| 04 | [Data Cleaning](Lab04_Cleaning_Smart_Meter_Data.ipynb) | Smart meters on a solar mini-grid | Duplicates, labels, timestamps, units, missing & invalid values |
| 05 | [Descriptive Statistics](Lab05_Descriptive_Statistics_Solar_and_Weather.ipynb) | Sizing solar irrigation pumps near Kano | Centre, spread, percentiles, shape, seasonal summaries |
| 06 | [Probability by Simulation](Lab06_Probability_by_Simulation_Boreholes.ipynb) | Borehole reliability & water safety | Conditional probability, Bayes' rule, binomial & normal distributions |
| 07 | [Statistical Inference](Lab07_Inference_Solar_vs_Diesel_Pumps.ipynb) | Solar vs diesel pumps on 60 rice plots | Bootstrap CIs, permutation tests, t-tests, sampling bias |
| 08 | [Exploratory Data Analysis](Lab08_EDA_Greenhouse_Tomatoes.ipynb) | 250 greenhouses on the Jos Plateau | Univariate/bivariate analysis, correlation heat maps, group comparisons |
| 09 | [Decision Dashboard with Uncertainty](Lab09_Decision_Dashboard_with_Uncertainty.ipynb) | Irrigation decisions from a rainfall forecast ensemble | Ensemble probabilities, decision rules, dashboards, human review log |
| 10 | [Feature Engineering](Lab10_Feature_Engineering_Cold_Room.ipynb) | Forecasting energy demand of a solar cold room | Feature creation & selection, time-based splits, leak-free pipelines |
| 11 | [Supervised Learning](Lab11_Supervised_Learning_Rice_Plots.ipynb) | 500 rice plots in Kebbi State | Linear & logistic regression, decision trees |
| 12 | [Model Evaluation](Lab12_Model_Evaluation_Borehole_Pumps.ipynb) | Water demand & pump-failure prediction | Regression metrics, cross-validation, confusion matrices, cost-based thresholds |

---

## Tools & libraries

- **Python 3** in Google Colab
- `pandas` and `numpy` for data handling
- `matplotlib` for visualisation
- `scipy` for probability and statistical tests
- `scikit-learn` for feature engineering and machine learning
- `sqlite3`, `json`, `requests` for data acquisition
- `ipywidgets` for the interactive dashboard

## Running the notebooks

**In Google Colab (easiest):** open any notebook on GitHub and change `github.com` in the URL to `githubtocolab.com`, or in Colab go to *File → Open notebook → GitHub* and paste this repository's link.

**Locally:**

```bash
git clone https://github.com/<your-username>/Data-Science-Fundamentals.git
cd Data-Science-Fundamentals
pip install pandas numpy matplotlib scipy scikit-learn ipywidgets requests openpyxl jupyter
jupyter notebook
```

Each lab generates its own dataset in its setup cell, so no extra data downloads are needed. Lab 3's web API task needs an internet connection.

## What I learned

Across the course the labs build one workflow, step by step: **acquire → clean → describe → reason about uncertainty → explore → engineer features → model → evaluate**. They also put weight on communicating results to non-technical decision-makers (water committees, farmers, NGOs), on avoiding data leakage, and on judging models by the real cost of their mistakes, not by accuracy alone.

---

*Coursework for LAG-CPE 313 – Data Science Fundamentals.*

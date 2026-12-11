# Assessment Submission for Applied Statistics Module

This repository contains my submission for the *Applied Statistics* module at Atlantic Technological University (ATU), Galway.

The project investigates the Iris dataset using descriptive and inferential statistical methods. The analysis is written in Python and presented in a single Jupyter notebook, combining code, visualisations, statistical results and written explanations. Everything needed to run the notebook is included in this repository.

The project is developed using Python 3.12.4.

## Quick look

- You can click on [problems.ipynb](problems.ipynb) in this repository & GitHub will display it in static format.
- You can view & run the notebook in [Google Colab](https://colab.research.google.com/github/NibnabCodes/Applied-Statistics-Assessment/blob/main/problems.ipynb).
- You can view the notebook using [nbviewer](https://nbviewer.org/github/NibnabCodes/Applied-Statistics-Assessment/blob/main/problems.ipynb) also. 

## Running the Notebook

To run the notebook locally, follow the steps below.

### 1. Prerequisites

Ensure that Python and Git are installed on your machine.

- [Python](https://www.python.org/downloads/)
- [Git](https://git-scm.com/downloads)

### 2. Clone the Repository

Open a terminal and run:

```bash
git clone https://github.com/NibnabCodes/Applied-Statistics-Assessment.git
```

Navigate to the cloned repository:

```bash
cd Applied-Statistics-Assessment
```

### 3. Install Dependencies

Install the required Python packages using:

```bash
python -m pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

Open the notebook by running:

```bash
jupyter notebook problems.ipynb
```

Once the notebook opens in your browser, restart the kernel and run all cells from top to bottom to reproduce the analysis.

## Dependencies

The following Python packages are used throughout the notebook.

| Package | Purpose |
| --- | --- |
| [NumPy](https://numpy.org/) | Numerical operations and calculations |
| [Pandas](https://pandas.pydata.org/) | Loading, organising and analysing data |
| [Matplotlib](https://matplotlib.org/) | Creating plots and visualising data |
| [SciPy](https://scipy.org/) | Statistical tests, probability distributions and correlation analysis |
| [Jupyter Notebook](https://jupyter.org/) | Developing and running the notebook |

The notebook also uses `itertools`, which is part of the Python standard library and does not require separate installation.

The required package versions are listed in [requirements.txt](requirements.txt).

## About the Notebook

The notebook explores the Iris dataset through four problems, focusing on petal length and petal width across three species of iris flowers. The analysis includes descriptive statistics, normal distributions, correlation analysis, independent-samples t-tests and one-way ANOVA. Statistical results are supported by visualisations, hypothesis testing and written interpretations. The notebook also examines the assumptions and limitations of the statistical methods used, including the risk of Type I errors when performing multiple comparisons.

## About the Author

**Author:** Niamh Hogan

This repository is completed as part of the Applied Statistics module at Atlantic Technological University, Galway.

---

**End**

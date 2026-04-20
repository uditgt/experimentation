# Advanced A/B Experimentation Toolbox

[](https://www.python.org/downloads/)
[](https://github.com/astral-sh/uv)
[](https://opensource.org/licenses/MIT)

A collection of high-rigor statistical methods and diagnostic tools designed to bring academic-level precision to industry A/B testing. This repository focuses on the "hidden" side of experimentation: ensuring model assumptions hold and maximizing statistical power through modern adjustment techniques.

## 🚀 Key Features

  * **Statistical Diagnostics (White Test)**: Implementation of the White Test for Heteroskedasticity. This ensures that the variance of your residuals is constant, a critical assumption for the validity of standard errors and p-values in regression-based experiment analysis.
  * **Variance Reduction (CUPED/Covariate Adjustment)**: Implementation of regression-based adjustment techniques (similar to CUPED) to utilize pre-experiment data. This significantly reduces metric variance, allowing for faster convergence and the detection of smaller treatment effects.
  * **Modern Dev Workflow**: Fully optimized for `uv`, providing lightning-fast dependency management and reproducible environments.

## 📁 Repository Structure

  * `1-white-test-for-hetereskedasticity.ipynb`: A deep dive into diagnostic testing for experimental data. Includes visualizations and formal hypothesis testing for non-constant variance.
  * `2-covariate-adjustment.ipynb`: Practical implementation of covariate-adjusted means to increase experiment sensitivity.
  * `pyproject.toml`: Modern Python project configuration managing dependencies for high-performance data science.


## 📈 Why This Matters

Standard t-tests often fall short in complex product environments. This toolbox addresses two specific failure points:

1.  **Heteroskedasticity**: If treatment groups have different variances, standard t-tests can produce misleading p-values. We test for this explicitly.
2.  **Low Sensitivity**: Many experiments are "underpowered." By using covariate adjustment, we "clean" the noise out of the experiment metric using historical data, often equivalent to increasing the sample size by 20–40%.


## 🛠 Installation

This project uses [uv](https://github.com/astral-sh/uv) for extremely fast and reliable environment management.

1.  **Install uv** (if you haven't already):

    ```bash
    powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
    # Or via winget
    winget install --id=astral-sh.uv -e
    ```

2.  **Sync the environment**:

    ```bash
    uv sync
    ```

3.  **Run the notebooks**:

    ```bash
    uv run jupyter notebook
    ```
-----

*Developed by [Udit Gupta](https://github.com/uditgt)*

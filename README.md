# The Role of Recourse in Fair Resource Allocation under Demand Uncertainty

## Overview

This project studies the role of recourse in fair resource allocation under demand uncertainty. It develops and compares two optimization models: a static allocation model without recourse (Model A) and a two-stage stochastic allocation model with recourse (Model B).

The main objective is to investigate whether the ability to reallocate resources after demand is realized can improve expected service performance while reducing the efficiency cost of fairness constraints.

## Research Questions

This study addresses two main research questions:

1. **Value of Recourse (VoR):** How much can recourse improve expected allocation efficiency under different levels of demand uncertainty?
2. **Price of Fairness (PoF):** How does recourse affect the efficiency loss associated with fairness constraints under uncertain demand?

## Methodology

The project adopts a scenario-based two-stage stochastic programming approach.

- **Demand generation:** Monte Carlo simulation using a Lognormal distribution.
- **Scenario approximation:** Sample Average Approximation (SAA).
- **Experimental design:** Five demand groups, five uncertainty levels, 200 demand scenarios per seed, and 10 paired random seeds.
- **Optimization:** Linear Programming (LP).
- **Implementation:** Python, Pyomo, and HiGHS through the APPSI interface.

The same generated demand scenarios are used to evaluate both models under each experimental configuration, supporting a consistent comparison.

## Optimization Models

### Model A: Static Allocation without Recourse

Resources are allocated before demand is realized. The initial allocation cannot be adjusted afterward.

### Model B: Two-Stage Allocation with Recourse

The model makes an initial allocation in Stage 1. Once demand is observed, resources can be reallocated across groups in Stage 2, subject to resource conservation and nonnegative post-adjustment allocations.

Both models maximize expected total fulfilled demand and can incorporate an ex-ante fairness constraint.

## Key Performance Measures

- **Value of Recourse (VoR):** Measures the expected service improvement enabled by recourse.
- **Price of Fairness (PoF):** Measures the relative efficiency loss caused by imposing the fairness constraint.
- **Difference in Price of Fairness (ΔPoF):** Compares the fairness-related efficiency loss between the two models.

## Main Findings

Under the baseline experimental configuration:

- The value of recourse increases as demand uncertainty rises.
- Model B achieves zero Price of Fairness across the five tested uncertainty levels.
- A more relaxed fairness tolerance reduces the efficiency cost of fairness.
- Limited recourse can be sufficient to eliminate the observed fairness-related efficiency loss in the tested configurations; full recourse is not always necessary.

These findings are specific to the experimental settings and should not be interpreted as universal guarantees.

## Sensitivity Analysis

The study examines the effects of:

- Different levels of demand uncertainty.
- Different fairness tolerances.
- Different limits on the proportion of resources that can be reallocated.
- Different numbers of demand scenarios.

## Case Study

An illustrative case study uses overnight occupancy data from five cities in Alberta, Canada.

The case study demonstrates how the framework can be applied to an empirical dataset. However, overnight occupancy is used as a proxy for demand and does not directly measure unmet demand.

## Technologies

- Python
- Pyomo
- HiGHS
- NumPy
- Pandas
- Matplotlib
- Jupyter Notebook

## Repository Structure

```text
fair-resource-allocation-under-demand-uncertainty/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── notebooks/
│   └── simulation_final.ipynb
│
├── results/
│   ├── figures/
│   └── tables/
│
└── docs/
    └── methodology.md
```

## How to Run

1. Clone this repository:

```bash
git clone https://github.com/ngannguyen26012005/fair-resource-allocation-under-demand-uncertainty.git
```

2. Navigate to the project directory:

```bash
cd fair-resource-allocation-under-demand-uncertainty
```

3. Install the required Python packages:

```bash
pip install -r requirements.txt
```

4. Open the Jupyter Notebook:

```bash
jupyter notebook
```

5. Run `notebooks/simulation_final.ipynb` to generate demand scenarios, construct the optimization models, and reproduce the simulation experiments.

**Note:** A compatible HiGHS solver installation is required to solve the optimization models. The notebook uses Pyomo's APPSI interface to access HiGHS.

## Limitations

- The baseline recourse mechanism is assumed to be costless.
- The main simulation experiments use 200 scenarios per seed.
- Fairness is evaluated ex ante and is not necessarily guaranteed in every individual demand scenario.
- The empirical case study uses occupancy as a proxy for demand.

## Author

**Nguyen Thai Ngan**

Undergraduate Research Project  
Economic Mathematics

## Acknowledgements

This project was developed as part of an undergraduate thesis in Economic Mathematics.

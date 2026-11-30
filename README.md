# QIP-Conference
When Does Quantum Amplitude Estimation Survive Randomized Quasi-Monte Carlo?

# When Does Quantum Amplitude Estimation Survive Randomized Quasi-Monte Carlo?

**A cost-aware benchmark for financial payoff estimation**

This repository contains the simulation code for a comparative study of Quantum Amplitude Estimation (QAE) and Randomized Quasi-Monte Carlo (RQMC) methods for financial option pricing.

The central research question is:

> Under what conditions can the theoretical query-complexity advantage of Quantum Amplitude Estimation remain relevant when compared with a well-optimized classical RQMC implementation, after accounting for state preparation, payoff encoding, circuit resources, and noise?

The study focuses on the distinction between an asymptotic query-complexity advantage and a practical end-to-end computational advantage.

## 1. Research Overview

Quantum Amplitude Estimation can, under an appropriate oracle model, estimate bounded expectation values with an ideal query complexity of \(O(1/\epsilon)\), compared with the \(O(1/\epsilon^2)\) sampling complexity of ordinary Monte Carlo.

However, this theoretical comparison does not automatically imply an advantage over Randomized Quasi-Monte Carlo. RQMC performance depends on payoff regularity, effective dimension, path construction, and variance-reduction techniques.

This project investigates that comparison using financial payoffs under a geometric Brownian-motion model.

The benchmark includes:

- European vanilla call options.
- Two-date arithmetic Asian call options.
- Two-date discretely monitored up-and-out barrier call options.

The study evaluates both classical sampling performance and the resource requirements of finite-grid quantum amplitude estimation.

## 2. Methods

### Classical methods

The classical benchmark uses scrambled Sobol sequences and examines:

- Standard Monte Carlo (MC).
- Randomized Quasi-Monte Carlo (RQMC).
- Natural Brownian increments.
- Brownian-bridge path construction.
- Principal component analysis (PCA) path construction.
- Control variates where analytically justified.
- Independent randomized replications and holdout validation.

RQMC convergence is evaluated using empirical error-versus-sample-size behaviour and uncertainty estimates.

### Quantum methods

The quantum experiments use finite-grid payoff encoding and maximum-likelihood amplitude estimation (MLAE).

The implementation includes:

- Finite-grid financial state preparation.
- Payoff encoding using controlled rotations.
- Grover-iterate-based amplitude estimation.
- Ideal quantum circuit simulation.
- Synthetic depolarizing-noise experiments.
- Circuit depth and gate-resource accounting.
- Comparison of finite-grid bias and amplitude-estimation error.

The lookup-based state-preparation circuit is intended as a transparent finite-grid demonstration. It should not be interpreted as an efficient scalable state-loading algorithm.

### Resource and crossover analysis

The analysis distinguishes between:

1. Theoretical QAE query-complexity bounds.
2. The actual query and shot schedule used by the MLAE implementation.
3. State-preparation and payoff-oracle circuit costs.
4. Noise and hardware-related constraints.
5. Classical RQMC sampling and measured computational costs.

A theoretical query advantage is not treated as evidence of an end-to-end speedup.

## 3. Repository Structure

The repository is organized as follows:

```text
QAE-vs-RQMC-Financial-Pricing/
│
├── README.md
├── requirements.txt
├── LICENSE
│
├── notebooks/
│   └── QIP2027_QAE_RQMC_final_validation_pre_hardware.ipynb
│
├── results/
│   ├── convergence_tables/
│   ├── holdout_validation/
│   ├── qae_results/
│   ├── circuit_resources/
│   └── figures/
│
└── results_complete/
```

The `results/` and `results_complete/` directories contain generated experimental outputs when included in the repository. The notebook creates these directories during execution.

## 4. Software Requirements

The main implementation uses:

- Python
- NumPy
- SciPy
- pandas
- Matplotlib
- Qiskit
- Qiskit Aer
- Qiskit IBM Runtime (only for optional IBM Quantum workflows)

The notebook's installation cell specifies the compatible dependency ranges.

A compatible Google Colab runtime is recommended.

## 5. Running the Experiments

### Option A: Google Colab

1. Download or clone this repository.
2. Open the notebook in Google Colab.
3. Select a fresh runtime.
4. Execute the notebook cells sequentially, from top to bottom.
5. Allow the experiments to complete.
6. Inspect the generated files in `results/` and `results_complete/`.

The classical RQMC, circuit-simulation, and resource-analysis workflow does not require IBM Quantum credentials.

### Option B: Local environment

Clone the repository:

```bash
git clone <REPOSITORY_URL>
cd QAE-vs-RQMC-Financial-Pricing
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter:

```bash
jupyter notebook
```

Open the notebook under `notebooks/` and execute the cells sequentially.

## 6. IBM Quantum Hardware Experiments

IBM Quantum workflows are optional and require an IBM Quantum account and valid credentials.

The repository separates backend-specific auditing and calibration-based simulation from physical QPU submission.

**Important:** Hardware execution should only be enabled deliberately. Before publishing this notebook, verify that all IBM audit and QPU submission flags are set to `False` by default. Never commit API keys, tokens, or instance credentials.

Backend-calibrated simulation results must not be described as physical QPU results. A completed circuit execution alone does not establish successful amplitude recovery.

## 7. Interpretation of Results

The purpose of this benchmark is not to assume that QAE is universally superior to classical sampling.

Instead, it investigates whether the theoretical QAE query-scaling advantage remains relevant for different payoff structures after considering:

- RQMC convergence behaviour.
- Finite-grid representation error.
- State-preparation complexity.
- Payoff-oracle and Grover-iterate costs.
- Circuit depth and gate counts.
- Noise sensitivity and hardware constraints.

In particular, a favourable comparison of asymptotic query exponents does not establish a practical computational speedup.

Results should therefore be interpreted within the tested financial model, payoff definitions, circuit implementation, and resource assumptions.

## 8. Reproducibility

The notebook is the primary simulation and analysis workflow.

For reproducibility:

- Run the notebook from a fresh runtime.
- Preserve the generated result files.
- Record the Python and package versions.
- Retain the random seeds and independent replication outputs.
- Record the IBM backend and calibration date for any hardware-related experiment.
- Use the same notebook version when reproducing reported figures and tables.

 

## 9. Limitations

The benchmark uses a restricted financial modelling setup based on geometric Brownian motion and a limited set of option payoffs.

It does not establish a general quantum advantage for financial pricing. In particular:

- The lookup-based state-preparation implementation is not a scalable state-loading solution.
- Finite-grid QAE results are subject to discretization error.
- Synthetic noise simulations are not equivalent to physical hardware experiments.
- Resource estimates are not measured fault-tolerant execution times.
- No end-to-end QAE/RQMC computational crossover should be inferred unless supported by a complete and defensible cost comparison.

These limitations are part of the research question being investigated.

 

## 10. Contact

For questions about the implementation or research methodology, please contact:

[Chandrika Bhosge]  
[IIIT Dharwad]  
[chandrikabhosge6@gmail.com]

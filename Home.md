# Model Parameter Estimation Comparison Framework

Welcome to the documentation for the **Model Parameter Estimation Comparison Framework**.

This project provides a research framework for generating synthetic battery data and systematically comparing parameter-estimation methods across different:

* battery models,
* input protocols,
* parameter-estimation methods,
* study cases, and
* evaluation conditions.

The framework currently focuses on **equivalent circuit models (ECMs)**, while synthetic reference data are generated using electrochemical battery models implemented in **PyBaMM**.

The main objective is to support **reproducible and transparent comparisons of parameter-estimation approaches**, while keeping the data generation, estimation, model evaluation, and result-processing stages clearly separated.

> **Status:** Research software under active development. The repository structure, interfaces, and available methods may change.

---

## Framework overview

The repository is divided into two main parts:

```text
Synthetic-data generation              Parameter-estimation framework
─────────────────────────              ─────────────────────────────
hack/model/                            src/
     │                                   │
     ├─ Battery models                   ├─ Input data
     ├─ Test protocols                   ├─ Study cases
     ├─ Drive cycles                     ├─ Estimation methods
     ├─ Numerical solvers                ├─ ECM models
     └─ Synthetic measurements           ├─ Model evaluation
                                         └─ Results and visualisation
```

The `hack/model/` directory contains the tools used to generate synthetic battery measurements.

The `src/` directory contains the main comparison framework used to estimate model parameters and evaluate the resulting models.

---

## Repository structure

```text
.
├── docs/
│   ├── descriptions/       # Model and parameter descriptions
│   └── schemas/            # Diagrams describing the framework
│
├── hack/model/
│   ├── drive_cycles/       # Drive-cycle definitions
│   ├── functions/          # Simulation, protocol, and solver utilities
│   ├── output/             # Generated simulation outputs
│   └── *.py                # Synthetic-data generation scripts
│
├── src/
│   ├── adapter_functions/  # Interfaces between data, methods, and models
│   ├── data/               # Generated study-case data
│   ├── method_functions/   # Parameter-estimation methods
│   ├── model_functions/    # Model construction and evaluation
│   ├── output/             # Estimation results and figures
│   └── main.py             # Main comparison workflow
│
├── requirements.txt
└── README.md
```

Generated datasets, figures, parameter files, and intermediate results are stored in the corresponding `output/` directories and are not tracked by Git.

---

## Main workflow

At a high level, the framework follows the workflow:

```text
Reference battery model
        │
        ▼
Synthetic experiment
        │
        ▼
Synthetic measurement data
        │
        ▼
Study-case transformation
        │
        ▼
Parameter-estimation method
        │
        ▼
Estimated model parameters
        │
        ▼
ECM simulation / evaluation
        │
        ▼
Performance metrics and comparison
```

This separation makes it possible to independently modify the reference model, experimental protocol, estimation method, study case, or evaluation procedure.

---

## Synthetic-data generation

Synthetic reference measurements are generated using the scripts under:

```text
hack/model/
```

These scripts configure:

* the PyBaMM battery model,
* parameter set,
* experimental protocol,
* initial state of charge,
* temperature,
* numerical solver,
* simulation resolution, and
* variables to export.

Common simulation functionality is implemented under:

```text
hack/model/functions/
```

See **Synthetic Data Generation** for detailed documentation of the simulation workflow and configuration options.

---

## Parameter-estimation framework

The main comparison workflow is executed from:

```text
src/main.py
```

The framework coordinates the different components required for a parameter-estimation experiment, including:

```text
Input data
    ↓
Study case
    ↓
Adapter
    ↓
Parameter-estimation method
    ↓
Model parameters
    ↓
Model evaluation
    ↓
Results
```

The architecture uses adapter functions to separate the structure of the input datasets from the requirements of individual parameter-estimation methods and models.

---

## Implemented components

The project currently includes:

* Synthetic battery-data generation using PyBaMM
* Physics-based electrochemical reference models
* Battery test protocols
* Drive-cycle definitions
* Equivalent circuit models
* Least-squares parameter-estimation methods
* Recursive parameter-estimation methods
* Adapter functions between datasets, methods, and models
* Study-case generation
* Model evaluation
* Error metric calculation
* Result export
* Visualisation utilities

Additional models and parameter-estimation methods can be incorporated into the framework as the project develops.

---

## Installation

Clone the repository and create a Python environment:

```bash
git clone <repository-url>
cd <repository-name>

conda create -n parameter-comparison python=<python-version>
conda activate parameter-comparison

python -m pip install -r requirements.txt
```

Commands should normally be executed from the **repository root**, since several scripts use paths relative to the project directory.

---

## Running the framework

Run the main parameter-estimation comparison workflow as a Python module:

```bash
python -m src.main
```

Synthetic reference datasets can be generated using the corresponding scripts under:

```text
python -m hack.model.measurement_generation_loop
```

The execution settings, models, protocols, methods, study cases, and input/output paths are currently configured within the corresponding Python scripts.

---

## Documentation

The Wiki documents both the overall architecture and the individual components of the framework.

Suggested navigation:

* **Home** — project overview and entry point
* **Framework Architecture** — overall comparison workflow
* **Synthetic Data Generation** — generation of reference measurements
* **Battery Models** — electrochemical models used for synthetic data
* **Experimental Protocols** — HPPC, GITT, ICI, drive cycles, and other protocols
* **Numerical Solvers** — solver configuration used for PyBaMM simulations
* **Study Cases** — transformations applied to reference datasets
* **Equivalent Circuit Models** — ECM definitions and parameters
* **Parameter Estimation Methods** — implemented identification algorithms
* **Adapter Functions** — interfaces connecting datasets, methods, and models
* **Model Evaluation** — simulation and performance assessment
* **Outputs and File Structure** — generated datasets and results
* **Adding a New Method** — extending the framework
* **Adding a New Model** — integrating additional models

Supporting parameter descriptions and architecture diagrams are also available in:

```text
docs/descriptions/
docs/schemas/
```

---

## Data

Large generated datasets and intermediate simulation files are not included in the Git repository.

Information about downloading the research dataset will be added when the corresponding data release becomes available.

---

## Reproducibility

The project is designed to make parameter-estimation comparisons reproducible by explicitly defining:

* how synthetic reference data are generated,
* which protocols are used,
* how datasets are modified,
* which parameter-estimation methods are applied,
* how models are parameterised, and
* how estimation performance is evaluated.

Where possible, configuration choices are kept explicit in the source code rather than being hidden behind undocumented defaults.

---

## Citation

Citation information for the associated publication and archived software release will be added after publication.

---

## Licence

Licence information will be added before the first public release.

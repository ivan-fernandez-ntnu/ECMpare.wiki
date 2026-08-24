Aquí tienes la página completa en **Markdown crudo**, basada en la implementación actual de `model_functions.py`. 

````markdown
# Battery Models for Synthetic Data Generation

Synthetic reference data are generated using electrochemical battery models implemented in **PyBaMM**.

Model construction is centralized in:

```text
hack/model/functions/model_functions.py
```

The module provides a common interface for selecting and constructing the electrochemical model used as the reference system during synthetic-data generation.

The main function is:

```python
generate_battery_model()
```

The module also provides:

```python
get_default_options_for_fidelity()
```

which defines default PyBaMM model options when no explicit configuration is supplied.

---

## Role in the synthetic-data workflow

The model-generation stage receives three main configuration elements:

```text
Model type
    +
Parameter set
    +
Model options
        |
        v
generate_battery_model()
        |
        +--> PyBaMM model
        |
        +--> Parameter values
```

The resulting objects are subsequently combined with an experimental protocol and a numerical solver:

```text
Battery model
    +
Parameter values
    +
Experimental protocol
    +
Numerical solver
        |
        v
PyBaMM simulation
        |
        v
Synthetic reference data
```

These electrochemical models are used to generate the reference datasets consumed by the parameter-estimation framework. They are therefore distinct from the equivalent circuit models whose parameters are estimated later.

---

## `generate_battery_model()`

```python
generate_battery_model(
    model_type: str,
    param_set: str,
    options: dict,
)
```

### Purpose

Create the electrochemical battery model used for synthetic-data generation.

The function:

1. Selects the requested model type.
2. Retrieves the corresponding PyBaMM model options.
3. Constructs the PyBaMM model.
4. Prepares the associated parameter values.
5. Performs model-specific parameter checks.
6. Returns the objects required to build a PyBaMM simulation.

### Inputs

| Parameter | Type | Description |
| --- | --- | --- |
| `model_type` | `str` | Electrochemical model to generate. The current implementation supports `"MP-DFN"` and `"MSMR"`. |
| `param_set` | `str` | Name of the parameter set associated with the selected model. |
| `options` | `dict` or `None` | Dictionary containing the PyBaMM options associated with each supported model type. If `None`, the options returned by `get_default_options_for_fidelity()` are used. |

The expected structure of `options` is:

```python
{
    "MP-DFN": {
        ...
    },
    "MSMR": {
        ...
    },
}
```

The configuration corresponding to the selected model is extracted using `model_type`.

For example:

```python
options["MP-DFN"]
```

contains the options used to construct the MP-DFN model.

A copy of this dictionary is created internally before model-specific modifications are applied.

### Outputs

The function returns:

```python
model, params
```

| Output | Description |
| --- | --- |
| `model` | PyBaMM model object representing the selected electrochemical model. |
| `params` | Parameter values associated with the model. For MP-DFN, this is a `pybamm.ParameterValues` object augmented with particle-size-distribution parameters. In the current MSMR implementation, it is `None`. |

### Example

```python
model, params = generate_battery_model(
    model_type="MP-DFN",
    param_set="Chen2020",
    options=model_options,
)
```

The returned objects can then be supplied to a PyBaMM simulation:

```python
simulation = pybamm.Simulation(
    model=model,
    parameter_values=params,
    experiment=experiment,
    solver=solver,
)
```

---

## Supported models

The current implementation of `generate_battery_model()` supports:

| Model identifier | Model | PyBaMM implementation |
| --- | --- | --- |
| `"MP-DFN"` | Doyle-Fuller-Newman model with particle-size distribution | `pybamm.lithium_ion.DFN` |
| `"MSMR"` | Multi-Species Multi-Reaction model | `pybamm.lithium_ion.MSMR` |

Other model identifiers are rejected with a `ValueError`.

---

# MP-DFN

The `"MP-DFN"` option constructs a **Doyle-Fuller-Newman model with a particle-size distribution**.

The model is created using:

```python
pybamm.lithium_ion.DFN(
    options=options_dict,
    ...
)
```

where `options_dict` contains the configuration associated with:

```python
options["MP-DFN"]
```

A default MP-DFN configuration provided by the module is:

```python
{
    "particle size": "distribution",
    "thermal": "lumped",
    "surface temperature": "lumped",
    "current collector": "uniform",
    "dimensionality": 0,
}
```

---

## Particle-size distribution

The defining option of the MP-DFN configuration is:

```python
"particle size": "distribution"
```

The selected PyBaMM parameter set is first loaded using:

```python
params = pybamm.ParameterValues(param_set)
```

It is then augmented using:

```python
params = pybamm.get_size_distribution_parameters(params)
```

This adds the additional parameters required by PyBaMM's particle-size-distribution formulation.

Conceptually:

```text
PyBaMM parameter set
        |
        v
pybamm.ParameterValues
        |
        v
get_size_distribution_parameters()
        |
        v
Parameter set with PSD information
```

---

## MP-DFN parameter set

The parameter set is selected through the `param_set` argument:

```python
params = pybamm.ParameterValues(param_set)
```

Parameter sets used by the project include, for example:

```text
Chen2020
ORegan2022
```

The parameter set must be compatible with the selected PyBaMM model and with the additional particle-size-distribution formulation.

---

## Particle-size-distribution validation

After adding the PSD parameters, the function explicitly checks that all required entries are available.

The required parameters are:

```text
Negative area-weighted particle-size distribution [m-1]
Positive area-weighted particle-size distribution [m-1]

Negative minimum particle radius [m]
Negative maximum particle radius [m]

Positive minimum particle radius [m]
Positive maximum particle radius [m]
```

The function constructs a list containing any missing parameters.

If the list is not empty, it raises:

```python
KeyError
```

This prevents the simulation from proceeding with an incomplete PSD parameterization.

---

## Thermal configuration

The default MP-DFN configuration uses:

```python
"thermal": "lumped"
```

together with:

```python
"surface temperature": "lumped"
```

These options define the thermal formulation passed to PyBaMM.

The module comments also note that an `"x-full"` thermal model is not compatible with particle-size-distribution models in the configuration considered here.

---

## Current-collector configuration

The default configuration uses:

```python
"current collector": "uniform",
"dimensionality": 0,
```

This corresponds to a spatially uniform, zero-dimensional current-collector representation.

---

## MP-DFN construction sequence

The complete MP-DFN branch can be summarized as:

```text
model_type = "MP-DFN"
        |
        v
Read MP-DFN options
        |
        v
Construct PyBaMM DFN
        |
        v
Load ParameterValues(param_set)
        |
        v
Add PSD parameters
        |
        v
Validate required PSD entries
        |
        v
Return model, params
```

---

# MSMR

The `"MSMR"` option constructs a **Multi-Species Multi-Reaction** model using:

```python
pybamm.lithium_ion.MSMR(...)
```

A default configuration provided by the module is:

```python
{
    "number of MSMR reactions": ("6", "4"),
    "thermal": "lumped",
    "surface temperature": "lumped",
    "current collector": "uniform",
    "dimensionality": 0,
}
```

---

## Number of MSMR reactions

The number of reactions is obtained from:

```python
options_dict.pop(
    "number of MSMR reactions",
    ("6", "4"),
)
```

Therefore:

```python
("6", "4")
```

is used when no explicit value is provided.

The reaction configuration is passed separately to the MSMR model constructor:

```python
model = pybamm.lithium_ion.MSMR(
    {"number of MSMR reactions": msmr_reactions},
    options=options_dict,
    ...
)
```

The remaining options are passed through `options_dict`.

---

## MSMR parameter handling

Parameter handling for MSMR is currently different from MP-DFN.

In the active implementation:

```python
params = None
```

No `pybamm.ParameterValues` object is created inside the MSMR branch of `generate_battery_model()`.

The module contains commented code referring to the use of a PyBaMM MSMR-compatible parameter set, but this code is not part of the active implementation.

The current documented behaviour is therefore:

```text
MSMR model
    |
    +--> model = pybamm.lithium_ion.MSMR(...)
    |
    +--> params = None
```

---

## MSMR construction sequence

```text
model_type = "MSMR"
        |
        v
Read MSMR options
        |
        v
Extract number of MSMR reactions
        |
        v
Construct PyBaMM MSMR model
        |
        v
Set params = None
        |
        v
Return model, params
```

---

# `get_default_options_for_fidelity()`

```python
get_default_options_for_fidelity()
```

### Purpose

Return predefined PyBaMM option dictionaries for the supported electrochemical models.

The function is called automatically when:

```python
options is None
```

inside `generate_battery_model()`.

### Inputs

This function does not require any inputs.

### Output

It returns a dictionary containing one configuration for each supported model:

```python
{
    "MP-DFN": {...},
    "MSMR": {...},
}
```

### Default MP-DFN options

```python
{
    "particle size": "distribution",
    "thermal": "lumped",
    "surface temperature": "lumped",
    "current collector": "uniform",
    "dimensionality": 0,
}
```

### Default MSMR options

```python
{
    "number of MSMR reactions": ("6", "4"),
    "thermal": "lumped",
    "surface temperature": "lumped",
    "current collector": "uniform",
    "dimensionality": 0,
}
```

### Example

The default configuration can be requested by passing:

```python
options=None
```

For example:

```python
model, params = generate_battery_model(
    model_type="MP-DFN",
    param_set="Chen2020",
    options=None,
)
```

---

# Explicit model options

Instead of relying on the defaults, the synthetic-data generation script can define the model options explicitly.

For example:

```python
model_options = {
    "MP-DFN": {
        "particle size": "distribution",
        "thermal": "lumped",
        "surface temperature": "ambient",
        "current collector": "uniform",
        "dimensionality": 0,
    },
    "MSMR": {
        "number of MSMR reactions": ("6", "4"),
        "thermal": "lumped",
    },
}
```

The complete dictionary is then passed to:

```python
model, params = generate_battery_model(
    model_type=model_type,
    param_set=param_set,
    options=model_options,
)
```

Only the configuration associated with the selected `model_type` is used.

This makes it possible to control the PyBaMM model configuration from the execution script while keeping the model-construction logic centralized.

---

# Error handling

`generate_battery_model()` performs several checks before returning the model.

## Missing model configuration

If the selected model does not have a corresponding entry in the supplied options dictionary:

```python
if model_type not in options:
```

the function raises:

```python
ValueError
```

The error message reports the requested model type and the keys available in the supplied dictionary.

---

## Unsupported model type

The active implementation supports only:

```text
MP-DFN
MSMR
```

If another value is supplied as `model_type`, the function raises:

```python
ValueError
```

A new model therefore needs to be explicitly implemented in `generate_battery_model()` before it can be selected through the synthetic-data generation configuration.

---

## Missing PSD parameters

For MP-DFN, the parameter set is checked after augmentation with:

```python
pybamm.get_size_distribution_parameters()
```

If one or more required particle-size-distribution entries are missing, the function raises:

```python
KeyError
```

before the simulation is created.

---

# Model selection in the execution script

A reference model is normally selected through configuration variables such as:

```python
model_type = "MP-DFN"
param_set = "Chen2020"
```

alongside the corresponding options dictionary.

These settings are then passed to:

```python
model, params = generate_battery_model(
    model_type=model_type,
    param_set=param_set,
    options=model_options,
)
```

The architecture therefore separates:

```text
EXECUTION SCRIPT

Select:
- model type
- parameter set
- model options

        |
        v

MODEL FUNCTIONS

Construct:
- PyBaMM model
- parameter values

        |
        v

SIMULATION
```

This prevents the main execution script from containing the implementation details required to construct each electrochemical model.

---

# Relationship with the parameter-estimation framework

The models documented on this page act as **reference models** for synthetic-data generation.

They are not necessarily the same models whose parameters are estimated later.

For example:

```text
MP-DFN
Reference electrochemical model
        |
        v
Synthetic current and voltage data
        |
        v
Parameter-estimation method
        |
        v
Thevenin 1RC
Estimated equivalent circuit model
```

This separation allows reduced-order model parameter-estimation methods to be evaluated against controlled data generated using a higher-fidelity electrochemical model.

The distinction between both model roles is:

| Model role | Purpose | Example |
| --- | --- | --- |
| Reference model | Generate synthetic battery measurements | MP-DFN |
| Estimated model | Model whose parameters are identified and evaluated | Thevenin 0RC, 1RC or 2RC |

This separation is a central part of the comparison framework architecture.
````

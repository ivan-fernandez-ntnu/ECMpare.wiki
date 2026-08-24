The data-to-method adapter converts the standardized study-case dataset into the numerical structures required by the selected parameter-estimation method.

Its implementation is located in:

```text
src/adapter_functions/data_to_method_functions.py
```

The main interface is:

```python
data_to_method()
```

with the model-specific signal construction performed by:

```python
close_function_adapter()
```

---

## Role in the framework

The adapter separates the structure of the stored battery dataset from the structure expected by the parameter-estimation algorithm.

```text
Study-case DataFrame
        |
        v
data_to_method()
        |
        v
close_function_adapter()
        |
        v
Method input dictionary
        |
        v
Parameter-estimation method
```

Without this layer, each estimation method would need to directly understand the organization and naming conventions of the original simulation data.

The adapter instead creates a standardized numerical representation before the estimation method is called.

---

## `data_to_method()`

```python
data_to_method(
    data,
    output_vars,
    data_ts,
    method_group,
    method_type,
    model_type,
    initial_guess,
    lower_bound,
    upper_bound,
    study_case,
)
```

### Purpose

Create the complete method-input structure used by the selected parameter-estimation method.

The function first creates a standard method-input dictionary using:

```python
method_input_dict_generator()
```

and then generates the actual model-dependent input using:

```python
close_function_adapter()
```

Conceptually:

```text
Battery dataset
      +
Model type
      +
Method configuration
      +
Parameter constraints
        |
        v
data_to_method()
        |
        v
Method input dictionary
```

---

### Inputs

| Parameter | Description |
| --- | --- |
| `data` | Study-case DataFrame containing voltage, current, OCV, SOC, temperature, and cycle information. |
| `output_vars` | List of variables associated with the source dataset. Currently accepted by `data_to_method()` but not used directly by `close_function_adapter()`. |
| `data_ts` | Sampling period of the dataset in seconds. |
| `method_group` | Group to which the selected estimation method belongs. |
| `method_type` | Parameter-estimation method identifier. |
| `model_type` | ECM structure to parameterize. |
| `initial_guess` | Initial parameter guess supplied to methods that require it. |
| `lower_bound` | Lower parameter bounds. |
| `upper_bound` | Upper parameter bounds. |
| `study_case` | Study-case identifier associated with the input data. |

### Output

The function returns:

```python
method_input
```

which is a nested dictionary organized as:

```python
method_input[method_group][method_type]
```

The corresponding entry contains the numerical arrays and model information used by the estimation algorithm.

---

## Required dataset variables

`close_function_adapter()` expects the following columns:

```text
Voltage [V]
Open-circuit voltage [V]
Current [A]
SOC [-]
X-averaged cell temperature [K]
Cycle
```

The OCV and SOC variables are generated during study-case creation before this adapter is called.

---

## Signal preparation

The adapter creates current and delayed values for terminal voltage, OCV, and current.

### Terminal voltage

```python
u_term_k_array
u_term_km1_array
u_term_km2_array
```

correspond to:

```text
V[k]
V[k-1]
V[k-2]
```

and are generated using Pandas `shift()`.

### Open-circuit voltage

```python
u_ocv_k_array
u_ocv_km1_array
u_ocv_km2_array
```

represent:

```text
OCV[k]
OCV[k-1]
OCV[k-2]
```

### Current

```python
i_bulk_k_array
i_bulk_km1_array
i_bulk_km2_array
```

represent:

```text
I[k]
I[k-1]
I[k-2]
```

Additional operating information is extracted as:

```text
SOC
Temperature
Cycle
```

---

## Voltage deviation

For the currently supported ECM structures, the response variable is defined as:

```text
y[k] = V[k] - OCV[k]
```

or in code:

```python
y_array = np.array(
    u_term_k_array - u_ocv_k_array
)
```

This quantity represents the difference between terminal voltage and open-circuit voltage that must be reproduced by the ECM's resistive and dynamic voltage contributions.

---

## Current sign convention

The regressor arrays use:

```text
-I
```

rather than `I`.

The code explicitly notes that this conversion is required because the least-squares formulation used by the framework expects:

```text
Negative current -> discharge
```

The sign conversion is therefore performed in the adapter rather than modifying the underlying dataset.

---

## Model-dependent adapter

The structure of the regressor matrix depends on the ECM being parameterized.

The currently implemented cases are:

```text
rint
thevenin_0rc
thevenin_1rc
thevenin_2rc
```

---

## Rint / Thevenin 0RC

For:

```python
model_type == "rint"
```

or:

```python
model_type == "thevenin_0rc"
```

the response is:

```text
y[k] = V[k] - OCV[k]
```

and the regressor matrix contains only the current:

```text
phi[k] = [-I[k]]
```

The resulting matrix therefore has one column.

```text
phi =
[
    -I[0]
    -I[1]
    -I[2]
    ...
]
```

### Parameter configuration

Only the first element of the parameter configuration is used:

```python
initial_guess[0]
lower_bound[0]
upper_bound[0]
```

corresponding to:

```text
R0
```

---

## Thevenin 1RC

For:

```python
model_type == "thevenin_1rc"
```

the response remains:

```text
y[k] = V[k] - OCV[k]
```

The regressor vector is:

```text
phi[k] =
[
    V[k-1] - OCV[k-1],
    -I[k],
    -I[k-1]
]
```

The complete matrix therefore has three columns:

```text
             Previous voltage deviation
                         |
                         v
phi = [ ΔV[k-1], -I[k], -I[k-1] ]
```

where:

```text
ΔV[k-1] = V[k-1] - OCV[k-1]
```

### Parameter configuration

The first three entries are supplied to the estimation method:

```python
initial_guess[:3]
lower_bound[:3]
upper_bound[:3]
```

representing:

```text
R0
R1
tau1
```

---

## Thevenin 2RC

For:

```python
model_type == "thevenin_2rc"
```

the regressor contains two delayed voltage deviations and three current terms:

```text
phi[k] =
[
    V[k-1] - OCV[k-1],
    V[k-2] - OCV[k-2],
    -I[k],
    -I[k-1],
    -I[k-2]
]
```

or:

```text
phi = [
    ΔV[k-1],
    ΔV[k-2],
    -I[k],
    -I[k-1],
    -I[k-2]
]
```

The matrix therefore contains five columns.

### Parameter configuration

The complete supplied parameter vectors are retained:

```python
initial_guess
lower_bound
upper_bound
```

with the expected physical parameter ordering:

```text
R0
R1
tau1
R2
tau2
```

---

## Model-dependent regressor summary

| Model | Number of regressors | Regressor vector |
| --- | ---: | --- |
| `rint` / `thevenin_0rc` | 1 | `[-I[k]]` |
| `thevenin_1rc` | 3 | `[ΔV[k-1], -I[k], -I[k-1]]` |
| `thevenin_2rc` | 5 | `[ΔV[k-1], ΔV[k-2], -I[k], -I[k-1], -I[k-2]]` |

where:

```text
ΔV[k] = V[k] - OCV[k]
```

---

## Removal of initial samples

Using delayed signals introduces undefined values at the beginning of the dataset.

For example:

```text
V[k-1]
V[k-2]
I[k-1]
I[k-2]
```

do not exist for the first samples.

The current implementation therefore removes:

```python
delete_array = [0, 1]
```

from all arrays before they are passed to the estimation method.

The first two rows are removed regardless of the selected ECM structure.

Conceptually:

```text
Original data
0
1
2
3
4
...
|
| remove rows 0 and 1
v
2
3
4
...
```

This ensures that the lagged signals do not contain the `NaN` values introduced by `shift()`.

---

## Method-input dictionary

The final dictionary returned by `close_function_adapter()` contains:

```text
y_array
phi_array

u_term_k_array
u_term_km1_array
u_term_km2_array

u_ocv_k_array
u_ocv_km1_array
u_ocv_km2_array

i_bulk_k_array
i_bulk_km1_array
i_bulk_km2_array

T_s
model_type

soc_array
temperature_array
cycle_array

initial_guess
lower_bound
upper_bound
```

---

## Main numerical arrays

| Key | Description |
| --- | --- |
| `y_array` | Voltage deviation used as the estimator response. |
| `phi_array` | Model-dependent regressor matrix. |
| `u_term_k_array` | Terminal voltage at the current sample. |
| `u_term_km1_array` | Terminal voltage delayed by one sample. |
| `u_term_km2_array` | Terminal voltage delayed by two samples. |
| `u_ocv_k_array` | OCV at the current sample. |
| `u_ocv_km1_array` | OCV delayed by one sample. |
| `u_ocv_km2_array` | OCV delayed by two samples. |
| `i_bulk_k_array` | Current at the current sample. |
| `i_bulk_km1_array` | Current delayed by one sample. |
| `i_bulk_km2_array` | Current delayed by two samples. |

---

## Operating-condition information

The adapter also retains information describing the operating condition associated with each sample.

### SOC

```python
input_dict["soc_array"]
```

contains the SOC values generated during study-case processing.

### Temperature

The source dataset stores:

```text
X-averaged cell temperature [K]
```

The adapter converts this to degrees Celsius:

```python
temperature_array = temperature - 273.15
```

Therefore:

```text
temperature_array -> °C
```

even though the source variable is stored in Kelvin.

### Cycle

```python
cycle_array
```

preserves the experiment cycle information associated with each sample.

These arrays allow the estimated parameters to later be associated with operating conditions such as SOC and temperature.

---

## Sampling period

The dataset sampling period is stored as:

```python
input_dict["T_s"] = data_ts
```

This information is required when the discrete-time coefficients estimated by a method are converted into physical ECM parameters.

---

## Initial guesses and parameter bounds

The adapter passes parameter-estimation constraints together with the measured signals.

For example, a 2RC configuration may use:

```python
initial_guess = [0.01, 0.001, 5, 0.01, 5]
lower_bound = [0, 0, 0, 0, 0]
upper_bound = [1, 1, 1e4, 1, 1e4]
```

corresponding to:

```text
[R0, R1, tau1, R2, tau2]
```

The adapter selects only the portion relevant to the chosen model.

```text
0RC -> R0

1RC -> R0, R1, tau1

2RC -> R0, R1, tau1, R2, tau2
```

---

## `method_input_dict_generator()`

```python
method_input_dict_generator()
```

### Purpose

Create the nested dictionary used as the standard container for method inputs.

The current template is:

```python
{
    "LSB": {
        "LS": {
            "y_array": "np.array()",
            "phi_array": "np.array()",
            "T_s": "float()",
        }
    }
}
```

`data_to_method()` then replaces the method-specific entry with the complete dictionary generated by `close_function_adapter()`.

### Current implementation

The template currently initializes:

```text
Method group: LSB
Method type:  LS
```

Additional method groups or method identifiers must therefore be represented in the dictionary structure before they can be addressed through:

```python
method_input[method_group][method_type]
```

---

## Constant-period resampling utility

The module also contains:

```python
make_constant_period()
```

This utility can resample a dataset onto a regular temporal grid.

It is **not currently active in the main `data_to_method()` workflow**.

The corresponding call is commented out because the present comparison assumes that the input data already use a regular sampling period.

---

## `make_constant_period()`

```python
make_constant_period(
    data,
    t_s,
    discret_columns,
    time_column,
)
```

### Purpose

Resample a DataFrame onto a constant temporal grid with spacing:

```text
t_s seconds
```

Two types of signals are treated differently.

### Discrete signals

Columns listed in:

```python
discret_columns
```

are treated as piecewise-constant signals and processed using zero-order hold:

```text
Forward fill
```

This prevents artificial ramps from appearing in variables such as:

```text
Current
Cycle
Step
```

### Continuous signals

All remaining columns are interpolated linearly in time.

Conceptually:

```text
Original irregular data
        |
        +--> Discrete columns
        |       |
        |       v
        |     ZOH
        |
        +--> Continuous columns
                |
                v
        Linear interpolation
                |
                v
        Regular time grid
```

The function supports:

```text
Numeric time
Datetime
Timedelta
```

and preserves the original column order in the returned DataFrame.

---

## Current workflow assumption

The active parameter-estimation workflow assumes that the source data already have a regular sampling period.

Therefore:

```python
make_constant_period()
```

is currently available as a utility but is not called by:

```python
data_to_method()
```

This keeps resampling outside the active comparison workflow.

---

## Complete adapter flow

The current data transformation can be summarized as:

```text
Study-case DataFrame
        |
        v
Extract:
- Voltage
- OCV
- Current
- SOC
- Temperature
- Cycle
        |
        v
Generate delayed signals
        |
        v
Select ECM structure
        |
        +--> 0RC
        |
        +--> 1RC
        |
        +--> 2RC
        |
        v
Construct:
- y_array
- phi_array
        |
        v
Remove first two samples
        |
        v
Add:
- sampling period
- operating conditions
- initial guesses
- parameter bounds
        |
        v
method_input
        |
        v
Parameter-estimation method
```

The adapter therefore defines the interface between the common battery-data representation and the numerical formulation required by the parameter-estimation methods.
````

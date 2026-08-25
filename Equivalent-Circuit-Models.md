Equivalent circuit models used for parameter evaluation are generated in:

```text
src/model_functions/model_generator_functions.py
```

The main interface is:

```python
model_generator()
```

The module currently supports:

```text
rint
thevenin_0rc
thevenin_1rc
thevenin_2rc
```

All active model types are implemented using PyBaMM's:

```python
pybamm.equivalent_circuit.Thevenin
```

with the number of RC elements selected through the model options.

---

## Role in the framework

The model-generation layer receives the parameter functions produced by the method-to-model adapter and inserts them into a PyBaMM equivalent circuit model.

```text
Estimated parameters
        |
        v
method_to_model()
        |
        v
Parameter functions
        |
        +--> R0(T, I, SOC)
        +--> R1(T, I, SOC)
        +--> C1(T, I, SOC)
        +--> R2(T, I, SOC)
        +--> C2(T, I, SOC)
        +--> OCV(SOC)
        |
        v
model_generator()
        |
        v
PyBaMM Thevenin model
        +
ParameterValues
        |
        v
Model evaluation
```

This separates parameter estimation from the construction of the model used for simulation.

---

## `model_generator()`

```python
model_generator(
    model_type,
    model_parameters,
    param_set,
)
```

### Purpose

Create a PyBaMM equivalent circuit model and its parameter set using the parameter functions produced by the method-to-model adapter.

### Inputs

| Parameter | Description |
| --- | --- |
| `model_type` | ECM structure to generate. Current implementations are `rint`, `thevenin_0rc`, `thevenin_1rc`, and `thevenin_2rc`. |
| `model_parameters` | Dictionary containing the parameter functions associated with the selected model. |
| `param_set` | Reference PyBaMM parameter set used to obtain cell capacity and voltage limits. |

### Outputs

The function returns:

```python
model_object, params
```

| Output | Description |
| --- | --- |
| `model_object` | Built PyBaMM Thevenin equivalent circuit model. |
| `params` | `pybamm.ParameterValues` object containing the estimated ECM parameters and reference cell information. |

---

## Supported model structures

| Model identifier | RC elements | Estimated model parameters |
| --- | ---: | --- |
| `rint` | 0 | `R0`, `OCV` |
| `thevenin_0rc` | 0 | `R0`, `OCV` |
| `thevenin_1rc` | 1 | `R0`, `R1`, `C1`, `OCV` |
| `thevenin_2rc` | 2 | `R0`, `R1`, `C1`, `R2`, `C2`, `OCV` |

`rint` and `thevenin_0rc` currently use the same PyBaMM model configuration.

---

## PyBaMM model construction

For every supported model, the number of RC elements is passed through:

```python
model_options = {
    "number of rc elements": n_rc,
}
```

The model is then created using:

```python
model_object = pybamm.equivalent_circuit.Thevenin(
    name=f"Thevenin Equivalent Circuit Model ({n_rc}RC)",
    options=model_options,
    build=True,
)
```

Therefore:

```text
thevenin_0rc -> n_rc = 0
thevenin_1rc -> n_rc = 1
thevenin_2rc -> n_rc = 2
```

---

## Parameter sources

Two PyBaMM parameter sets are used during model generation.

### Reference parameter set

The selected reference set is loaded using:

```python
params_refer = pybamm.ParameterValues(param_set)
```

It supplies battery-level information such as:

```text
Nominal cell capacity
Lower voltage cut-off
Upper voltage cut-off
```

### ECM base parameter set

The equivalent circuit parameter container is initialized from:

```python
params = pybamm.ParameterValues("ECM_Example")
```

Selected values are then overwritten with the estimated model parameters and reference-cell properties.

Conceptually:

```text
ECM_Example
    |
    +--> Base Thevenin parameters
    |
    v
params.update(...)
    |
    +--> Estimated ECM parameters
    +--> Reference capacity
    +--> Reference voltage limits
    +--> OCV function
    |
    v
Final ParameterValues
```

---

## Rint / Thevenin 0RC

The 0RC configuration is selected for:

```python
model_type == "rint"
```

or:

```python
model_type == "thevenin_0rc"
```

The number of RC elements is:

```text
0
```

The model contains the ohmic resistance:

```text
R0
```

together with the OCV-SOC relationship.

### Parameter update

The following entries are updated:

```python
{
    "R0 [Ohm]": model_parameters[model_type]["r_0"],
    "Cell capacity [A.h]":
        params_refer["Nominal cell capacity [A.h]"],
    "Lower voltage cut-off [V]":
        params_refer["Lower voltage cut-off [V]"],
    "Upper voltage cut-off [V]":
        params_refer["Upper voltage cut-off [V]"],
    "Nominal cell capacity [A.h]":
        params_refer["Nominal cell capacity [A.h]"],
    "Open-circuit voltage [V]":
        model_parameters[model_type]["u_ocv"],
}
```

The resulting electrical structure is:

```text
OCV(SOC)
   |
   +---- R0 ---- Terminal voltage
```

---

## Thevenin 1RC

For:

```python
model_type == "thevenin_1rc"
```

the model uses:

```text
1 RC element
```

The electrical parameters are:

```text
R0
R1
C1
OCV
```

### Parameter update

```python
{
    "R0 [Ohm]": model_parameters[model_type]["r_0"],
    "R1 [Ohm]": model_parameters[model_type]["r_1"],
    "C1 [F]": model_parameters[model_type]["c_1"],
    "Cell capacity [A.h]":
        params_refer["Nominal cell capacity [A.h]"],
    "Lower voltage cut-off [V]":
        params_refer["Lower voltage cut-off [V]"],
    "Upper voltage cut-off [V]":
        params_refer["Upper voltage cut-off [V]"],
    "Nominal cell capacity [A.h]":
        params_refer["Nominal cell capacity [A.h]"],
    "Open-circuit voltage [V]":
        model_parameters[model_type]["u_ocv"],
}
```

The dynamic branch is characterized by:

```text
R1
C1
```

with time constant:

```text
tau1 = R1 C1
```

The capacitance has already been calculated by the method-to-model adapter before reaching this stage.

---

## Thevenin 2RC

For:

```python
model_type == "thevenin_2rc"
```

the model uses:

```text
2 RC elements
```

The electrical parameters are:

```text
R0
R1
C1
R2
C2
OCV
```

### Parameter update

```python
{
    "R0 [Ohm]": model_parameters[model_type]["r_0"],
    "R1 [Ohm]": model_parameters[model_type]["r_1"],
    "C1 [F]": model_parameters[model_type]["c_1"],
    "R2 [Ohm]": model_parameters[model_type]["r_2"],
    "C2 [F]": model_parameters[model_type]["c_2"],

    "Element-1 initial overpotential [V]": 0,
    "Element-2 initial overpotential [V]": 0,

    "Cell capacity [A.h]":
        params_refer["Nominal cell capacity [A.h]"],

    "Lower voltage cut-off [V]":
        params_refer["Lower voltage cut-off [V]"],

    "Upper voltage cut-off [V]":
        params_refer["Upper voltage cut-off [V]"],

    "Nominal cell capacity [A.h]":
        params_refer["Nominal cell capacity [A.h]"],

    "Open-circuit voltage [V]":
        model_parameters[model_type]["u_ocv"],
}
```

The two dynamic branches correspond to:

```text
R1 -- C1
R2 -- C2
```

with:

```text
tau1 = R1 C1
tau2 = R2 C2
```

---

## Initial RC overpotentials

For the 2RC model, the initial RC-element overpotentials are explicitly set to:

```python
"Element-1 initial overpotential [V]": 0
"Element-2 initial overpotential [V]": 0
```

This initializes both dynamic voltage states at zero when the model is created.

Equivalent explicit assignments are not present in the current 0RC or 1RC branches.

---

## Operating-condition-dependent parameters

The values supplied through:

```python
model_parameters[model_type]
```

are not necessarily constants.

They can be callable PyBaMM-compatible parameter functions produced by the method-to-model adapter.

For example:

```text
R0 = f(T, I, SOC)

R1 = f(T, I, SOC)

C1 = f(T, I, SOC)
```

During simulation, PyBaMM can therefore evaluate the estimated parameter surfaces as the operating condition changes.

Conceptually:

```text
Temperature
Current
SOC
   |
   v
Parameter interpolator
   |
   v
R0, R1, C1, ...
   |
   v
Thevenin model equations
```

---

## Open-circuit voltage

The model receives:

```python
"Open-circuit voltage [V]":
    model_parameters[model_type]["u_ocv"]
```

The OCV function is prepared upstream by the method-to-model adapter.

Its intended dependency is:

```text
OCV = f(SOC)
```

Therefore, unlike the estimated resistive and capacitive parameters, the OCV curve is supplied independently from the estimation-method output.

---

## Reference parameter set

The `param_set` argument is currently used to retrieve:

```text
Nominal cell capacity [A.h]
Lower voltage cut-off [V]
Upper voltage cut-off [V]
```

For example:

```python
params_refer = pybamm.ParameterValues("Chen2020")
```

allows those battery-level properties to be transferred from the electrochemical reference parameterization to the reduced-order equivalent circuit model.

This helps maintain consistency between the reference simulation and the estimated model.

---

## ECM base parameter set

The PyBaMM ECM parameter container always begins from:

```python
pybamm.ParameterValues("ECM_Example")
```

The project-specific values are then overwritten.

Parameters not explicitly replaced by `model_generator()` therefore retain the values provided by PyBaMM's `ECM_Example` parameter set.

---

## Model parameter requirements

The expected contents of `model_parameters` depend on the model type.

### 0RC

```python
model_parameters["thevenin_0rc"] = {
    "r_0": ...,
    "u_ocv": ...,
}
```

### 1RC

```python
model_parameters["thevenin_1rc"] = {
    "r_0": ...,
    "r_1": ...,
    "c_1": ...,
    "u_ocv": ...,
}
```

### 2RC

```python
model_parameters["thevenin_2rc"] = {
    "r_0": ...,
    "r_1": ...,
    "c_1": ...,
    "r_2": ...,
    "c_2": ...,
    "u_ocv": ...,
}
```

If one of the required keys is unavailable, the current implementation will fail when attempting to access that dictionary entry.

---

## Complete model-generation workflow

The active model-generation path is:

```text
Method output
        |
        v
method_to_model()
        |
        v
model_parameters
        |
        +--> r_0
        +--> r_1
        +--> c_1
        +--> r_2
        +--> c_2
        +--> u_ocv
        |
        v
model_generator()
        |
        +--> Select number of RC elements
        |
        +--> Create PyBaMM Thevenin model
        |
        +--> Load ECM_Example
        |
        +--> Load reference parameter set
        |
        +--> Insert estimated parameters
        |
        +--> Insert OCV(SOC)
        |
        +--> Insert capacity and voltage limits
        |
        v
model_object, params
        |
        v
PyBaMM simulation
```

---

## `build_ocv_interpolant_from_chen2020()`

The module also contains:

```python
build_ocv_interpolant_from_chen2020()
```

This is a separate helper for constructing an OCV-SOC relationship directly from the electrode OCP functions contained in a PyBaMM parameter set.

It is not called inside the active `model_generator()` implementation.

---

## Function signature

```python
build_ocv_interpolant_from_chen2020(
    thevenin_model,
    n_points=501,
    chen_param_set="Chen2020",
    x_n_0=0.0279,
    x_n_100=0.9014,
    x_p_0=0.9084,
    x_p_100=0.2661,
)
```

### Purpose

Construct:

```text
OCV(SOC) = Up(sto_p(SOC)) - Un(sto_n(SOC))
```

from the positive- and negative-electrode OCP functions contained in the selected parameter set.

---

## Inputs

| Parameter | Description |
| --- | --- |
| `thevenin_model` | PyBaMM Thevenin model whose symbolic `SoC` variable is used by the interpolant. |
| `n_points` | Number of SOC support points. Default: `501`. |
| `chen_param_set` | Parameter set containing the electrode OCP functions. Default: `"Chen2020"`. |
| `x_n_0` | Negative-electrode stoichiometry at 0% SOC. |
| `x_n_100` | Negative-electrode stoichiometry at 100% SOC. |
| `x_p_0` | Positive-electrode stoichiometry at 0% SOC. |
| `x_p_100` | Positive-electrode stoichiometry at 100% SOC. |

### Outputs

The function returns:

```python
ocv_interpolant, df_curve
```

| Output | Description |
| --- | --- |
| `ocv_interpolant` | PyBaMM interpolant representing OCV as a function of model SOC. |
| `df_curve` | DataFrame containing `SOC [pu]` and `OCV [V]`. |

---

## SOC grid

The SOC support points are generated using:

```python
soc_grid = np.linspace(
    0.0,
    1.0,
    n_points,
)
```

With the default:

```text
n_points = 501
```

the curve covers the complete:

```text
0 <= SOC <= 1
```

range.

---

## SOC-to-stoichiometry conversion

Negative-electrode stoichiometry is calculated using:

```text
sto_n =
x_n_0
+ SOC (x_n_100 - x_n_0)
```

while positive-electrode stoichiometry is:

```text
sto_p =
x_p_0
+ SOC (x_p_100 - x_p_0)
```

Therefore:

```text
Negative-electrode stoichiometry increases with SOC

Positive-electrode stoichiometry decreases with SOC
```

for the default values.

---

## Electrode OCP evaluation

The helper obtains:

```text
Negative electrode OCP [V]
Positive electrode OCP [V]
```

from the selected PyBaMM parameter set.

The OCP functions are evaluated point by point along the stoichiometry grids.

The full-cell OCV is then calculated as:

```text
OCV = Positive electrode OCP
      -
      Negative electrode OCP
```

---

## OCV boundary values

After calculating the curve, the first and final values are explicitly replaced by the parameter-set voltage cut-offs:

```python
ocv_grid[0] = chen["Lower voltage cut-off [V]"]

ocv_grid[-1] = chen["Upper voltage cut-off [V]"]
```

Therefore:

```text
SOC = 0 -> lower voltage cut-off
SOC = 1 -> upper voltage cut-off
```

for the generated curve.

---

## PyBaMM interpolant

The helper retrieves the model SOC symbol through:

```python
soc_symbol = thevenin_model.variables["SoC"]
```

and creates:

```python
pybamm.Interpolant(
    soc_grid,
    ocv_grid,
    soc_symbol,
)
```

The resulting function can be used directly as a PyBaMM parameter.

---

## OCV DataFrame

The same curve is also returned as:

```python
pd.DataFrame({
    "SOC [pu]": soc_grid,
    "OCV [V]": ocv_grid,
})
```

This format is compatible with the OCV interpolation utilities used elsewhere in the framework.

---

## Active OCV path

The current main framework does not call:

```python
build_ocv_interpolant_from_chen2020()
```

inside `model_generator()`.

Instead, the active workflow is:

```text
OCV curve data
        |
        v
method_to_model()
        |
        v
u_ocv interpolant
        |
        v
model_generator()
        |
        v
"Open-circuit voltage [V]"
```

The Chen2020 helper therefore provides an alternative OCV-construction utility rather than the main model-generation path.

---

## Model role in the comparison framework

The equivalent circuit models documented here are the **estimated models** used for evaluation.

They should be distinguished from the electrochemical reference models used for synthetic-data generation.

```text
Electrochemical reference model
        |
        v
Synthetic measurements
        |
        v
Parameter estimation
        |
        v
Estimated parameter functions
        |
        v
Equivalent circuit model
        |
        v
Predicted voltage
        |
        v
Reference comparison
```

For example:

```text
Reference:
MP-DFN

Estimated:
Thevenin 0RC
Thevenin 1RC
Thevenin 2RC
```

This separation allows reduced-order ECM parameterizations to be assessed against data generated by higher-fidelity electrochemical models.

---

## Summary

The model-generation layer converts the standardized model-input dictionary into an executable PyBaMM model:

```text
model_type
      +
model_parameters
      +
reference param_set
        |
        v
model_generator()
        |
        +--> Select RC structure
        |
        +--> Create Thevenin model
        |
        +--> Load ECM_Example
        |
        +--> Insert estimated R/C functions
        |
        +--> Insert OCV(SOC)
        |
        +--> Insert capacity
        |
        +--> Insert voltage limits
        |
        v
model_object
params
        |
        v
Evaluation simulation
```

This layer completes the conversion from parameter-estimation output to a model that can be executed directly in PyBaMM.
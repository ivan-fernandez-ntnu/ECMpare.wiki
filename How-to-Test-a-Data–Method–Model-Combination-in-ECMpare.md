ECMpare is designed around three independent components:

```text
DATA
 |
 v
METHOD
 |
 v
MODEL
```

The framework connects these components through adapters so that different data sources, parameter-estimation methods, and models can be tested using a common execution workflow.

The complete estimation path is:

```text
Input data
    |
    v
Study-case / data preparation
    |
    v
data_to_method()
    |
    v
Method-specific input
    |
    v
estimate_eecm_parameters()
    |
    v
Estimated parameters
    |
    v
method_to_model()
    |
    v
Model-compatible parameter functions
    |
    v
model_generator()
    |
    v
Parameterized model
    |
    v
Evaluation simulation
    |
    v
Reference comparison
```

To test a new data–method–model combination, each component must satisfy the interface expected by the next stage.

This page describes the current integration requirements and where new functionality should be implemented.

---

## Integration overview

Depending on what is new in the combination, different parts of ECMpare need to be extended.

| Component being added | Main location | Main requirement |
| --- | --- | --- |
| New data source | `src/adapter_functions/data_to_method_functions.py` or upstream preprocessing | Convert the source data to the standardized ECMpare data representation |
| New estimation method | `src/method_functions/` | Accept the standardized method input and return the standardized estimation output |
| New method-to-model conversion | `src/adapter_functions/method_to_model_functions.py` | Convert estimation output into physical model parameters |
| New model | `src/model_functions/model_generator_functions.py` | Construct and return the executable model and its parameters |
| New evaluation requirements | `src/result_functions/result_functions.py` | Ensure the model and reference data expose the variables required for comparison |

If the data, method, or model already exists in ECMpare, that component does not need to be implemented again.

For example:

```text
New data
Existing LS method
Existing Thevenin 1RC model
```

normally requires only adapting the new data to the input format already expected by the LS–1RC combination.

---

## Core interface contracts

There are three important interfaces in the framework:

```text
Data
  |
  |  standardized DataFrame
  v
data_to_method()
  |
  |  method_input
  v
Estimation method
  |
  |  estimated_parameter
  v
method_to_model()
  |
  |  model_parameters
  v
Model
```

A new implementation should preserve these interfaces whenever possible.

---

# 1. Integrating a data source

The first requirement is to make the source data compatible with:

```python
data_to_method()
```

located in:

```text
src/adapter_functions/data_to_method_functions.py
```

---

## Standardized data representation

The current adapter expects the DataFrame passed to `data_to_method()` to contain at least:

```text
Voltage [V]
Open-circuit voltage [V]
Current [A]
SOC [-]
X-averaged cell temperature [K]
Cycle
```

These names currently form part of the interface.

The adapter uses them to generate:

```text
Voltage at k, k-1 and k-2
OCV at k, k-1 and k-2
Current at k, k-1 and k-2
SOC
Temperature
Cycle
Sampling period
```

which are subsequently passed to the parameter-estimation methods.

---

## Two ways of supplying data

A new data source can be integrated in two main ways.

### Option A — Produce the ECMpare standardized columns directly

This is generally the simplest approach for experimental or externally generated datasets.

The input dataset should be converted to:

```text
Voltage [V]
Current [A]
Open-circuit voltage [V]
SOC [-]
X-averaged cell temperature [K]
Cycle
```

before calling:

```python
data_to_method()
```

Conceptually:

```text
External data
     |
     v
Your preprocessing
     |
     v
ECMpare standardized DataFrame
     |
     v
data_to_method()
```

This avoids making the estimation methods dependent on the original source format.

---

### Option B — Use `create_study_cases()`

The current synthetic-data workflow first passes the electrochemical-model data through:

```python
create_study_cases()
```

The current implementation requires the raw DataFrame to contain:

```text
Voltage [V]
Current [A]

Positive electrode bulk open-circuit potential [V]
Negative electrode bulk open-circuit potential [V]

Average negative particle stoichiometry
```

The function then generates:

```text
Open-circuit voltage [V]
SOC [-]
```

and optionally applies the selected study-case errors.

Therefore:

```text
Electrochemical reference data
        |
        v
create_study_cases()
        |
        v
Standardized study-case data
        |
        v
data_to_method()
```

Experimental data normally do not contain electrode OCPs or particle stoichiometry. In that case, the current `create_study_cases()` implementation cannot be used directly without modification.

---

## Sampling-time requirement

The standardized data are passed to:

```python
data_to_method(
    ...,
    data_ts,
    ...
)
```

and the sampling period is stored as:

```python
method_input["T_s"]
```

`T_s` is used by several estimation methods and by the conversion from discrete coefficients to physical ECM parameters.

The supplied value must therefore represent the actual sampling period of the data.

The current comparison assumes a regular sampling grid.

A utility:

```python
make_constant_period()
```

exists in:

```text
src/adapter_functions/data_to_method_functions.py
```

but regularization is not currently active in the main `data_to_method()` path.

If a new dataset is irregularly sampled, it should therefore be regularized before being passed to the current estimation methods, or the relevant method must explicitly support irregular sampling.

---

## Current sign convention

The source data use the PyBaMM current convention, while the current LS-based estimator formulation expects discharge current to be negative.

The sign transformation is performed inside the data-to-method adapter:

```text
I -> -I
```

when constructing the regression variables.

A new data source should therefore first follow the same current convention as the existing ECMpare input data rather than manually reproducing the internal LS sign transformation.

---

# 2. Integrating a parameter-estimation method

Parameter-estimation methods are located under:

```text
src/method_functions/
```

The current method group is:

```text
LSB
```

with implementations in:

```text
src/method_functions/LSB_methods_functions.py
```

The common method interface is:

```python
estimate_eecm_parameters()
```

located in:

```text
src/method_functions/method_functions.py
```

---

## Adding a method to the existing `LSB` group

If the new method can use the existing method-input structure, it can be added to:

```text
src/method_functions/LSB_methods_functions.py
```

The function should be registered using:

```python
@LSB_method.register("LSB_<METHOD_NAME>_method")
```

For example:

```python
@LSB_method.register("LSB_MYMETHOD_method")
def LSB_MYMETHOD_method(method_input, solve_method):

    # Read required inputs
    ...

    # Perform parameter estimation
    ...

    return theta_array
```

The naming convention is important because the dispatcher constructs the registry key automatically:

```python
method_group + "_" + method_type + "_method"
```

Therefore:

```text
method_group = "LSB"
method_type  = "MYMETHOD"
```

requires:

```text
LSB_MYMETHOD_method
```

to be registered.

---

## Method function signature

Methods in the current architecture use:

```python
method_function(
    method_input,
    solve_method,
)
```

### `method_input`

Contains the data and configuration generated by the data-to-method adapter.

Depending on the method, this can include:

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

soc_array
temperature_array
cycle_array

T_s
model_type

initial_guess
lower_bound
upper_bound
```

A new method does not need to use every entry.

It should use only the information required by its formulation.

---

### `solve_method`

This argument identifies the numerical solution strategy associated with the method.

Existing examples include:

```text
cholesky
pinv
solve
lstsq

sp.optimize.curve_fit.lm
sp.optimize.curve_fit.trf
sp.optimize.curve_fit.dogbox
```

If the new estimation method does not need multiple solver implementations, the argument can still be accepted to preserve the common interface.

---

## Required method output

The most important requirement is that the method returns a dictionary with the structure:

```python
{
    (temperature, soc, current): theta_array,
    ...
}
```

For example:

```python
{
    (25.0, 0.30, 1.0): theta_030,
    (25.0, 0.50, 1.0): theta_050,
    (25.0, 0.70, 1.0): theta_070,
}
```

The key represents the operating condition:

```text
Temperature [°C]
SOC [pu]
Current
```

and the value contains the estimated parameter vector.

This structure is required by the method-to-model interpolation stage.

---

## Global methods

A method that estimates one parameter set for the complete dataset can return only one entry.

For example:

```python
{
    (25.0, 0.5, 1.0): theta
}
```

The current global methods use one representative key to preserve the same dictionary structure used by locally estimated parameters.

---

## Local or segmented methods

A method that estimates parameters at multiple operating conditions should return one entry per estimated state:

```python
{
    (T_1, SOC_1, I_1): theta_1,
    (T_2, SOC_2, I_2): theta_2,
    ...
}
```

These points are later used to construct parameter functions such as:

```text
R0(T, I, SOC)
R1(T, I, SOC)
C1(T, I, SOC)
```

---

## Updating the method-input dictionary

The current:

```python
method_input_dict_generator()
```

initializes:

```python
{
    "LSB": {
        "LS": {...}
    }
}
```

and `data_to_method()` later assigns:

```python
method_input[method_group][method_type] = ...
```

Therefore, when adding another method under the current implementation, the corresponding dictionary entry must exist.

For example:

```python
method_input = {
    "LSB": {
        "LS": {},
        "MYMETHOD": {},
    }
}
```

Otherwise:

```python
method_input["LSB"]["MYMETHOD"]
```

will not exist when the adapter attempts to assign the method input.

This is an implementation detail of the current code and may be simplified in a future refactoring.

---

# 3. Adding a new method group

Adding a method inside `LSB` is simpler than introducing an entirely new method group.

For a new group, for example:

```text
MYGROUP
```

a separate implementation module could be created under:

```text
src/method_functions/
```

for example:

```text
MYGROUP_methods_functions.py
```

with its own registry:

```python
MYGROUP_method = Registry(
    "MYGROUP_method"
)
```

The dispatcher in:

```text
src/method_functions/method_functions.py
```

must then be extended because it currently explicitly checks:

```python
if method_group == "LSB":
```

Similarly, the method-to-model dispatcher currently explicitly handles:

```text
LSB
```

so a new method group also requires extending:

```text
src/adapter_functions/method_to_model_functions.py
```

The data-input dictionary structure must also contain the new group.

Conceptually:

```text
New method group
      |
      +--> Create method registry
      |
      +--> Add method implementations
      |
      +--> Update estimate_eecm_parameters()
      |
      +--> Update method-input structure
      |
      +--> Add method-to-model registry/dispatch
```

---

# 4. Creating the method-to-model adapter

A parameter-estimation method produces parameters in the representation that is convenient for that method.

The simulation model may require a different representation.

For example:

```text
Estimator:
[R0, R1, tau1]

Model:
R0, R1, C1
```

with:

```text
C1 = tau1 / R1
```

This conversion belongs in:

```text
src/adapter_functions/method_to_model_functions.py
```

and not inside the estimation method itself.

---

## Adding an adapter for an `LSB` method

For a new method called:

```text
MYMETHOD
```

register:

```python
@from_LSB_method_to_model_parameter.register(
    "MYMETHOD_method_to_model"
)
def MYMETHOD_method_to_model(
    theta_array,
    model_type,
    method_input,
    ocv_curve_df,
):

    ...
```

This exact naming convention is required because:

```python
method_to_model()
```

searches for:

```python
method_type + "_method_to_model"
```

Therefore:

```text
method_type = MYMETHOD
```

requires:

```text
MYMETHOD_method_to_model
```

---

## Adapter responsibilities

The method-to-model function should perform four operations:

```text
1. Read each estimated measurement state

2. Convert the estimator output into physical model parameters

3. Remove invalid parameter estimates

4. Convert the discrete parameter estimates into model-compatible functions
```

---

## Expected physical model parameters

For the currently supported models, the final physical parameters are:

### Rint / Thevenin 0RC

```text
r_0
u_ocv
```

### Thevenin 1RC

```text
r_0
r_1
c_1
u_ocv
```

### Thevenin 2RC

```text
r_0
r_1
c_1
r_2
c_2
u_ocv
```

The adapter should return a flat dictionary such as:

```python
{
    "r_0": r0_fun,
    "r_1": r1_fun,
    "c_1": c1_fun,
    "u_ocv": uocv_interp,
}
```

`method_to_model()` subsequently places it under:

```python
model_input[model_type]
```

---

## Parameter functions

The model-generator layer accepts operating-condition-dependent parameter functions.

The current active adapter creates functions of:

```text
Temperature
Current
SOC
```

with the interface:

```python
param_fun(
    temperature,
    current,
    soc,
)
```

A parameter can effectively be:

```text
constant
f(SOC)
f(Current, SOC)
f(Temperature, Current, SOC)
```

because the interpolation utilities detect which dimensions actually vary.

The current recommended helper is:

```python
build_pybamm_param_interpolator_from_scattered()
```

---

## Parameter validity

The adapter is also the current location where physically invalid parameter estimates are removed.

Examples from the existing implementation include checks such as:

```text
R0 >= lower bound
R1 > lower bound
R2 > lower bound
C1 >= 0
C2 >= 0
```

A new method should define appropriate validity checks for its output before those values are used to construct model parameter surfaces.

---

# 5. OCV requirement

The current model adapters independently add:

```text
u_ocv
```

to the model parameter dictionary.

The OCV table passed from the main workflow currently contains:

```text
SOC [pu]
OCV [V]
```

The active interpolation configuration uses:

```text
Linear interpolation
No extrapolation
No duplicate SOC values
Expected points = 501
```

because the current adapter calls:

```python
generate_dependent_interpolant(
    ...
    expected_n_points=501,
    strict_expected_points=True,
    agg="error",
)
```

Therefore, when using the current method-to-model implementation, the supplied OCV table must contain exactly:

```text
501 unique valid SOC points
```

unless this requirement is changed in the adapter.

The OCV curve used by the main execution is loaded from:

```text
hack/model/output/parameters/
```

using a filename of the form:

```text
ocv_soc_<param_set>.csv
```

---

# 6. Integrating a model

Models are generated in:

```text
src/model_functions/model_generator_functions.py
```

through:

```python
model_generator()
```

---

## Using an existing model

If the new method targets an already supported model:

```text
rint
thevenin_0rc
thevenin_1rc
thevenin_2rc
```

no new model implementation is required.

The method-to-model adapter only needs to return the parameter keys expected by that model.

For example, for:

```text
thevenin_1rc
```

the required dictionary is:

```python
{
    "r_0": ...,
    "r_1": ...,
    "c_1": ...,
    "u_ocv": ...,
}
```

---

## Adding a new model

A new model requires changes at several stages because the model structure affects both estimation inputs and simulation outputs.

The following parts should be reviewed.

### 1. Data-to-method adapter

Add the model formulation to:

```python
close_function_adapter()
```

if the new model requires different regressors, delayed signals, or method inputs.

For example, the current function explicitly contains branches for:

```text
rint / thevenin_0rc
thevenin_1rc
thevenin_2rc
```

---

### 2. Estimation methods

Any estimation method intended to support the new model must understand:

```python
method_input["model_type"]
```

and return the appropriate parameter vector.

---

### 3. Method-to-model adapter

The physical parameter conversion must support the new:

```text
model_type
```

and produce the model parameters required by the model generator.

---

### 4. Model generator

Add a branch to:

```python
model_generator()
```

with the new model identifier.

The function must return:

```python
model_object, params
```

where:

```text
model_object
```

is the executable model and:

```text
params
```

contains all parameter values required to simulate it.

---

## Model-generator contract

The general interface should remain:

```python
model_generator(
    model_type,
    model_parameters,
    param_set,
)
```

returning:

```python
model_object, params
```

This allows the main workflow to remain independent of the specific model implementation.

---

# 7. Evaluation compatibility

Successfully generating a model does not necessarily mean that the current result functions can evaluate it.

The current comparison function is:

```python
calculate_reference_vs_solution_errors()
```

located in:

```text
src/result_functions/result_functions.py
```

It assumes that the solution exposes variables including:

```text
Voltage [V]
SoC
R0 [Ohm]
Current variable [A]
```

For dynamic-overpotential comparison, it searches for:

```text
Element-1 overpotential [V]
Element-2 overpotential [V]
```

A new model that uses different variable names may therefore require extending the result adapter.

---

## Reference-data requirements for full evaluation

The current result calculation compares terminal voltage, dynamic overpotential, and ohmic losses.

For the complete comparison, the reference dataset must contain:

```text
time [s]
Voltage [V]

X-averaged positive electrode reaction overpotential [V]
X-averaged negative electrode reaction overpotential [V]

Positive particle concentration overpotential [V]
Negative particle concentration overpotential [V]
X-averaged concentration overpotential [V]

X-averaged positive electrode ohmic losses [V]
X-averaged negative electrode ohmic losses [V]
X-averaged electrolyte ohmic losses [V]
```

If a new data source provides only:

```text
Time
Current
Voltage
SOC
```

the current full error function cannot calculate the electrochemical-contribution comparisons.

In that situation, either:

```text
the evaluation should be limited to quantities available in the dataset
```

or:

```text
calculate_reference_vs_solution_errors()
```

should be extended with a suitable comparison mode.

---

# 8. Add the combination to the main execution

Once all required components exist, the combination is selected in:

```text
src/main.py
```

The main configuration contains:

```python
model_type = "thevenin_1rc"

method_group_list = ["LSB"]
method_type_list = ["LS"]
```

For a new method:

```python
method_group_list = ["LSB"]
method_type_list = ["MYMETHOD"]
```

For a new model:

```python
model_type = "my_model"
```

---

## Configure the method solver

The main workflow currently selects the solver according to the method type.

For example:

```python
if method_type in ["NLLS", "MWNLLS"]:
    method_solver = "sp.optimize.curve_fit.lm"

elif method_type in ["TROLS", "MWTROLS"]:
    method_solver = "sp.optimize.curve_fit.trf"

else:
    method_solver = "cholesky"
```

If a new method requires another solver configuration, this selection logic should also be updated.

---

## Configure parameter initialization

The current configuration provides:

```python
initial_guess
lower_bound
upper_bound
```

using the physical parameter ordering:

```text
[R0, R1, tau1, R2, tau2]
```

A new method can use these values directly, ignore them, or require a different configuration.

If the parameter representation changes, the adapter and configuration should be updated consistently.

---

# 9. Complete execution sequence

After configuration, the main workflow performs:

```python
method_input = data_to_method(...)
```

followed by:

```python
estimation_result = estimate_eecm_parameters(
    method_input,
    method_group,
    method_type,
    method_solver,
)
```

then:

```python
model_parameters = method_to_model(
    estimation_result,
    method_input,
    method_group,
    method_type,
    model_type,
    u_ocv_table,
)
```

and finally:

```python
model_object, params_object = model_generator(
    model_type,
    model_parameters,
    param_set,
)
```

The model is then evaluated through a standard PyBaMM simulation:

```text
model_object
      +
params_object
      +
evaluation protocol
      +
solver
        |
        v
PyBaMM Simulation
```

---

# 10. Minimum implementation for a new method

For a new estimation method targeting an existing ECM, the minimum implementation is normally:

```text
1. Register the estimation method

src/method_functions/LSB_methods_functions.py

        |
        v

LSB_MYMETHOD_method()


2. Add the method-input dictionary entry

src/adapter_functions/data_to_method_functions.py

        |
        v

method_input["LSB"]["MYMETHOD"]


3. Register the method-to-model converter

src/adapter_functions/method_to_model_functions.py

        |
        v

MYMETHOD_method_to_model()


4. Add method configuration

src/main.py

        |
        v

method_type_list = ["MYMETHOD"]
```

If the method uses the same data representation and existing model structure, no additional model code should be required.

---

# 11. Minimum implementation for a new data source

If the method and model already exist, the minimum data integration is:

```text
Raw data
    |
    v
Convert column names / units / conventions
    |
    v
Ensure:
- Voltage [V]
- Current [A]
- Open-circuit voltage [V]
- SOC [-]
- X-averaged cell temperature [K]
- Cycle
    |
    v
Ensure regular T_s
    |
    v
data_to_method()
```

If the source data cannot provide OCV or SOC, a method that requires those quantities cannot currently be used without adding an appropriate estimation or preprocessing strategy.

---

# 12. Minimum implementation for a new model

A new model generally requires more integration work:

```text
New model
   |
   +--> Define required data representation
   |
   +--> Extend close_function_adapter()
   |
   +--> Make estimation method support model_type
   |
   +--> Implement physical parameter conversion
   |
   +--> Extend method-to-model adapter
   |
   +--> Extend model_generator()
   |
   +--> Define evaluation output variables
   |
   +--> Verify result-function compatibility
```

A new model should only be considered integrated when it can complete the full path:

```text
Data
 -> Method
 -> Estimated parameters
 -> Parameter conversion
 -> Model generation
 -> Evaluation simulation
 -> Result calculation
```

---

# 13. Recommended development order

When testing a completely new combination, implement and validate the components independently.

### Step 1 — Validate the data

Before running the complete framework, verify:

```text
Required columns exist
Units are correct
Current convention is correct
SOC is within the expected range
Sampling interval is correct
No unexpected NaNs are present
Cycle segmentation is meaningful
```

### Step 2 — Test `data_to_method()`

Run only:

```python
method_input = data_to_method(...)
```

and inspect:

```text
Array lengths
NaNs
phi_array dimensions
y_array dimensions
Bounds
Initial guesses
SOC
Temperature
Cycle
```

### Step 3 — Test the estimation method

Run:

```python
estimated_parameter = estimate_eecm_parameters(...)
```

and verify that the output follows:

```python
{
    (temperature, soc, current): theta,
}
```

### Step 4 — Test `method_to_model()`

Verify that:

```python
model_parameters = method_to_model(...)
```

contains all parameters required by the selected model.

For example, for 1RC:

```text
r_0
r_1
c_1
u_ocv
```

### Step 5 — Evaluate parameter functions

Evaluate the generated functions at known operating conditions and confirm that they return finite and physically meaningful values.

### Step 6 — Generate the model

Run:

```python
model_object, params = model_generator(...)
```

before introducing the evaluation protocol.

### Step 7 — Run a short model simulation

Verify that the parameterized model can be solved successfully.

### Step 8 — Run the complete comparison

Only after the individual interfaces have been validated should the full set of:

```text
Study cases
Evaluation protocols
Operating conditions
```

be executed.

---

# 14. Integration checklist

Before considering a data–method–model combination compatible with ECMpare, verify the following.

### Data

- [ ] Data are available as a Pandas DataFrame.
- [ ] Required variables are available or generated.
- [ ] Units match the ECMpare conventions.
- [ ] `Voltage [V]` is available.
- [ ] `Current [A]` is available.
- [ ] `Open-circuit voltage [V]` is available if required by the method.
- [ ] `SOC [-]` is available if required by the method.
- [ ] Temperature information is available.
- [ ] Cycle or segmentation information is available when required.
- [ ] The sampling period supplied as `T_s` is correct.
- [ ] The sampling grid satisfies the requirements of the selected method.

### Method

- [ ] The method function is located under `src/method_functions/`.
- [ ] The method is registered with the correct registry name.
- [ ] The method accepts `method_input` and `solve_method`.
- [ ] Required configuration is available.
- [ ] The method supports the selected `model_type`.
- [ ] The output is a dictionary indexed by `(temperature, SOC, current)`.
- [ ] Each value contains the expected parameter vector.
- [ ] Failed or invalid estimates are handled appropriately.

### Method-to-model adapter

- [ ] A registered adapter exists for the method.
- [ ] Estimated coefficients are converted to physical parameters if necessary.
- [ ] Invalid physical parameter sets are filtered.
- [ ] All model-required parameters are generated.
- [ ] Parameter functions are compatible with PyBaMM.
- [ ] An OCV function is supplied when required.

### Model

- [ ] `model_generator()` recognizes the selected `model_type`.
- [ ] The model parameter dictionary contains all required keys.
- [ ] The generator returns `model_object, params`.
- [ ] Required initial states are correctly configured.
- [ ] Required model output variables are available.

### Evaluation

- [ ] The evaluation protocol can be simulated by the selected model.
- [ ] Reference data are available for the evaluation profile.
- [ ] Model and reference time series can be aligned.
- [ ] The variables required by `calculate_reference_vs_solution_errors()` exist.
- [ ] Result files and figures are generated without errors.

---

# 15. Design principle

When adding functionality to ECMpare, keep the responsibilities separated:

```text
DATA ADAPTER
"What information does the method receive?"

METHOD
"How are parameters estimated?"

METHOD-TO-MODEL ADAPTER
"How are method outputs converted into model parameters?"

MODEL GENERATOR
"How is the executable model constructed?"

RESULT FUNCTIONS
"How is model performance evaluated?"
```

A method should not need to know where the original dataset came from.

A model should not need to know which estimation algorithm produced its parameters.

A data source should not need to reproduce the internal implementation of every estimation method.

Maintaining these interfaces is what allows ECMpare to compare different combinations of:

```text
Data × Method × Model
```

within the same execution framework.
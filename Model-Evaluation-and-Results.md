Model evaluation and result processing are implemented in:

```text
src/result_functions/result_functions.py
```

The module is responsible for:

- comparing the simulated ECM response with the synthetic reference data,
- calculating error metrics,
- grouping errors by SOC,
- generating diagnostic plots,
- evaluating estimated parameter functions over operating-condition grids,
- constructing execution identifiers, and
- appending results to common output files.

The two main public interfaces are:

```python
calculate_reference_vs_solution_errors()
append_execution_results()
```

A separate visualization utility is provided through:

```python
plot_parameter_surfaces_vs_c_rate_soc_temperature()
```

---

## Role in the framework

The result-processing layer is executed after the parameterized equivalent circuit model has been simulated under an evaluation protocol.

```text
Parameterized ECM
        +
Evaluation protocol
        |
        v
PyBaMM simulation
        |
        v
Model solution
        +
Reference dataset
        |
        v
calculate_reference_vs_solution_errors()
        |
        +--> Global metrics
        +--> SOC-resolved metrics
        +--> Residual time series
        +--> Diagnostic plots
        |
        v
append_execution_results()
        |
        v
Aggregated comparison files
```

This stage closes the comparison workflow by quantifying how accurately the estimated model reproduces the higher-fidelity reference response.

---

## Evaluated quantities

The current implementation compares three voltage-related quantities:

| Comparison | Reference quantity | ECM quantity |
| --- | --- | --- |
| Terminal voltage | `Voltage [V]` | `Voltage [V]` |
| Reaction + concentration overpotential | Sum of electrochemical reaction and concentration contributions | Sum of available RC-element overpotentials |
| Ohmic losses | Sum of electrode and electrolyte ohmic losses | `R0 × I` |

The comparison is performed both:

```text
Across the complete evaluation profile
```

and:

```text
Within SOC intervals
```

---

## `calculate_reference_vs_solution_errors()`

```python
calculate_reference_vs_solution_errors(
    data_reference_t,
    solution,
    soc_bin_width=0.01,
    ohmic_sign=1.0,
    plot=True,
    save_plots=False,
    save_dir=None,
)
```

### Purpose

Compare a PyBaMM ECM solution with the corresponding synthetic reference dataset and calculate error metrics for the complete evaluation profile and for individual SOC intervals.

### Inputs

| Parameter | Type | Description |
| --- | --- | --- |
| `data_reference_t` | `pd.DataFrame` | Synthetic reference data corresponding to the evaluation protocol. |
| `solution` | PyBaMM solution | Simulated response of the parameterized ECM. |
| `soc_bin_width` | `float` | Width of the SOC intervals used for grouped metrics. Default: `0.01`, corresponding to 1% SOC. |
| `ohmic_sign` | `float` | Sign multiplier applied to the model ohmic term `R0 × I`. Default: `1.0`. |
| `plot` | `bool` | Generate reference-vs-solution and residual plots. Default: `True`. |
| `save_plots` | `bool` | Save generated figures. Default: `False`. |
| `save_dir` | path-like or `None` | Prefix used for saved figure paths. |

### Output

The function returns a dictionary:

```python
results = {
    "summary_entire": ...,
    "summary_by_soc": ...,
    "residuals": ...,
    "used_solution_dynamic_vars": ...,
    "figures": ...,
}
```

---

## Time alignment

The reference and model solution may use different time vectors.

The reference time is obtained from:

```text
time [s]
```

while the PyBaMM solution time is searched using:

```text
Time [s]
time [s]
```

The solution quantities are interpolated onto the reference time vector using:

```python
np.interp()
```

Conceptually:

```text
ECM solution time grid
        |
        v
Interpolation
        |
        v
Reference time grid
        |
        v
Point-by-point comparison
```

The reference dataset therefore defines the time base used for the error calculation.

---

## Solution-variable extraction

The helper:

```python
_get_solution_array()
```

attempts to extract a variable first through:

```python
solution[var_name].entries
```

and falls back to:

```python
solution.data[var_name]
```

The result is converted to a one-dimensional NumPy array.

This provides compatibility with different PyBaMM solution-variable representations.

---

## Terminal-voltage comparison

Reference voltage is read directly from:

```text
Voltage [V]
```

The model solution uses the corresponding PyBaMM variable:

```text
Voltage [V]
```

After interpolation:

```text
V_solution(t_solution)
        |
        v
Interpolation
        |
        v
V_solution(t_reference)
```

the two voltage signals can be compared directly.

---

## Dynamic overpotential comparison

The reference dynamic contribution is defined as the sum of five electrochemical-model quantities:

```text
X-averaged positive electrode reaction overpotential [V]

X-averaged negative electrode reaction overpotential [V]

Positive particle concentration overpotential [V]

Negative particle concentration overpotential [V]

X-averaged concentration overpotential [V]
```

Therefore:

```text
V_dynamic,reference =
    eta_reaction,pos
  + eta_reaction,neg
  + eta_particle,pos
  + eta_particle,neg
  + eta_electrolyte,concentration
```

---

## ECM dynamic contribution

For the equivalent circuit model, the dynamic contribution is reconstructed from the available RC-element overpotentials.

The function searches for:

```text
Element-1 overpotential [V]
Element-2 overpotential [V]
```

using:

```python
_sum_existing_solution_vars()
```

Only variables that exist in the current solution are included.

This allows the same comparison function to work with different ECM orders.

For example:

```text
1RC model
    |
    v
Element-1 overpotential

2RC model
    |
    v
Element-1 overpotential
+
Element-2 overpotential
```

The names actually found in the solution are returned in:

```python
results["used_solution_dynamic_vars"]
```

---

## Ohmic-loss comparison

The reference ohmic contribution is calculated as:

```text
V_ohmic,reference =
    positive-electrode ohmic losses
  + negative-electrode ohmic losses
  + electrolyte ohmic losses
```

using:

```text
X-averaged positive electrode ohmic losses [V]

X-averaged negative electrode ohmic losses [V]

X-averaged electrolyte ohmic losses [V]
```

For the ECM, the corresponding quantity is calculated from:

```text
R0 [Ohm]
Current variable [A]
```

as:

```text
V_ohmic,solution = ohmic_sign × R0 × I
```

The default is:

```python
ohmic_sign = 1.0
```

The argument allows the sign to be reversed if the current/voltage convention used by the compared models requires it.

---

## SOC for grouped evaluation

The ECM solution SOC is obtained from:

```text
SoC
```

and interpolated onto the reference time vector.

The resulting SOC signal is used to group the comparison metrics into operating-condition intervals.

---

## Error definition

The residual is consistently defined as:

```text
Residual = Reference - Solution
```

or:

```text
e[k] = y_ref[k] - y_sol[k]
```

Positive residuals therefore indicate that the reference quantity is larger than the ECM prediction.

---

## `_compute_error_metrics()`

```python
_compute_error_metrics(
    y_ref,
    y_sol,
)
```

### Purpose

Calculate the principal comparison metrics after removing non-finite points.

The function returns:

```text
Residual
MAE
RMSE
MBE
R²
Number of valid points
```

---

## Mean Absolute Error

```text
        1   N
MAE =  ---  Σ |e[k]|
        N  k=1
```

where:

```text
e[k] = y_ref[k] - y_sol[k]
```

MAE represents the average absolute magnitude of the prediction error.

---

## Root Mean Square Error

```text
              1   N
RMSE = sqrt( ---  Σ e[k]² )
              N  k=1
```

RMSE gives greater weight to larger residuals than MAE.

---

## Mean Bias Error

```text
        1   N
MBE =  ---  Σ e[k]
        N  k=1
```

Because the residual is:

```text
Reference - Solution
```

a positive MBE indicates systematic underprediction by the model, while a negative MBE indicates systematic overprediction.

---

## Coefficient of determination

The coefficient of determination is calculated as:

```text
             SS_res
R² = 1 - -----------
             SS_tot
```

where:

```text
SS_res = Σ (y_ref - y_sol)²

SS_tot = Σ (y_ref - mean(y_ref))²
```

If fewer than two valid reference points are available, or if the reference signal has effectively zero variance:

```text
R² = NaN
```

---

## Entire-profile summary

Metrics are calculated separately for:

```text
Voltage [V]

Reaction + concentration overpotential [V]

Ohmic losses [V]
```

and stored in:

```python
results["summary_entire"]
```

The DataFrame structure is:

| Column | Description |
| --- | --- |
| `comparison` | Quantity being evaluated |
| `MAE` | Mean absolute error |
| `RMSE` | Root mean square error |
| `MBE` | Mean bias error |
| `R_square` | Coefficient of determination |
| `n_points` | Number of valid comparison points |

There is one row per compared quantity.

---

## SOC-resolved metrics

The helper:

```python
_compute_metrics_by_soc_bins()
```

groups the comparison data by SOC.

The default:

```python
soc_bin_width = 0.01
```

creates approximately:

```text
1% SOC intervals
```

For example:

```text
0.00 - 0.01
0.01 - 0.02
0.02 - 0.03
...
```

SOC values are clipped to:

```text
0 <= SOC <= 1
```

before grouping.

---

## SOC-bin output

For every populated SOC interval, the following information is stored:

| Column | Description |
| --- | --- |
| `soc_bin` | Text representation of the SOC interval |
| `soc_bin_lower` | Lower edge |
| `soc_bin_upper` | Upper edge |
| `soc_bin_center` | Midpoint of the interval |
| `MAE` | Mean absolute error within the interval |
| `RMSE` | Root mean square error within the interval |
| `MBE` | Mean bias error within the interval |
| `R_square` | Coefficient of determination within the interval |
| `n_points` | Number of samples within the interval |

The grouped metrics for all three comparison quantities are combined into:

```python
results["summary_by_soc"]
```

---

## Residual time series

The function also creates:

```python
results["residuals"]
```

containing the aligned reference and model quantities at every reference time point.

The DataFrame includes:

```text
time [s]
SoC

voltage_reference [V]
voltage_solution [V]
voltage_residual [V]

dynamic_reference [V]
dynamic_solution [V]
dynamic_residual [V]

ohmic_reference [V]
ohmic_solution [V]
ohmic_residual [V]
```

This provides the complete point-by-point information behind the summary metrics.

---

## Diagnostic plots

When:

```python
plot=True
```

two diagnostic figures are generated.

### Reference vs solution

```python
_plot_reference_vs_solution_over_time()
```

creates a figure containing one subplot for each comparison:

```text
Terminal voltage

Reaction + concentration overpotential

Ohmic losses
```

Each subplot contains:

```text
Reference
Solution
```

over time.

---

### Residuals over time

```python
_plot_errors_over_time()
```

creates the corresponding residual plots:

```text
Reference - Solution
```

with a horizontal zero-error reference line.

---

## Plot storage

When:

```python
save_plots=True
```

and a value is provided for:

```python
save_dir
```

the figures are saved using suffixes:

```text
_reference_vs_solution_over_time.png

_errors_over_time.png
```

The figures are also returned through:

```python
results["figures"]
```

when plotting is enabled.

---

## Parameter-surface visualization

The module also provides:

```python
plot_parameter_surfaces_vs_c_rate_soc_temperature()
```

for visualizing estimated ECM parameter functions.

---

## `plot_parameter_surfaces_vs_c_rate_soc_temperature()`

```python
plot_parameter_surfaces_vs_c_rate_soc_temperature(
    param_fun,
    temperatures,
    c_rate_values,
    soc_values,
    capacity_ah=1.0,
    parameter_name="r_0",
    temperature_unit="°C",
    figure_size=(12, 9),
    alpha=0.65,
    save_path=None,
    show=True,
)
```

### Purpose

Evaluate an operating-condition-dependent parameter function over a regular grid and plot one 3D surface per temperature.

The axes are:

```text
X -> C-rate

Y -> SOC

Z -> Parameter value
```

Temperature is represented by separate surfaces.

---

## Inputs

| Parameter | Description |
| --- | --- |
| `param_fun` | Parameter function with expected signature `f(T, I, SOC)`. |
| `temperatures` | Temperatures at which the parameter surface is evaluated. |
| `c_rate_values` | C-rates used along the X-axis. |
| `soc_values` | SOC values used along the Y-axis. |
| `capacity_ah` | Nominal capacity used to convert C-rate to amperes. Default: `1.0 Ah`. |
| `parameter_name` | Name used for the Z-axis and plot title. |
| `temperature_unit` | Unit shown in the temperature legend. |
| `figure_size` | Matplotlib figure size. |
| `alpha` | Surface transparency. |
| `save_path` | Optional output file. |
| `show` | Whether to display the figure. |

---

## C-rate to current conversion

The parameter functions are evaluated using current in amperes.

Therefore:

```text
I [A] = C-rate × Capacity [Ah]
```

For example, for a 5 Ah cell:

```text
1C  -> 5 A
0.5C -> 2.5 A
2C -> 10 A
```

The sign of the C-rate is preserved.

---

## Parameter evaluation

For every point:

```text
Temperature
C-rate
SOC
```

the current is calculated and the parameter function is evaluated as:

```python
param_fun(
    temperature,
    current_a,
    soc,
)
```

The helper:

```python
_evaluate_pybamm_or_numeric_callable()
```

supports parameter functions returning:

```text
Python numeric values
NumPy scalar values
PyBaMM symbolic objects
```

PyBaMM symbolic outputs are numerically evaluated before being stored in the surface grid.

---

## Surface output

The function returns:

```python
fig, ax, surface_data_dict
```

where `surface_data_dict` contains one entry per temperature:

```python
{
    temperature: {
        "C_grid": ...,
        "SOC_grid": ...,
        "Z_grid": ...,
    }
}
```

This makes the underlying numerical surface available in addition to the plotted figure.

---

## Execution-result aggregation

After comparison metrics have been calculated, they can be stored using:

```python
append_execution_results()
```

---

## `append_execution_results()`

```python
append_execution_results(
    results,
    export_dir,
    model_type,
    param_set,
    method_type,
    solver_name_eval,
    test_protocol,
    test_protocol_eval,
    initial_cell_temp_k_text,
    max_time_step_eval_text,
    study_case,
    extra_metadata=None,
    export_soc_summary=True,
    export_residuals_per_run=False,
)
```

### Purpose

Append the results from one model-evaluation execution to common CSV files.

The function can generate:

```text
execution_summary.csv

execution_summary_by_soc.csv

residuals/<execution_id>.csv
```

---

## Execution metadata

Every execution is associated with:

```text
model_type
param_set
method_type
solver_name_eval
test_protocol
test_protocol_eval
initial_cell_temp_k_text
max_time_step_eval_text
study_case
```

Additional information can be supplied through:

```python
extra_metadata
```

---

## Execution identifier

A unique readable execution identifier is generated through:

```python
build_execution_id()
```

The general structure is:

```text
model
_parameter-set
_method
_solver
_training-protocol
_evaluation-protocol
_temperature
_time-step
_study-case
```

The exact fields are concatenated using underscores.

---

## Safe filename conversion

Before metadata are included in the execution identifier, they are passed through:

```python
_safe_text()
```

The helper replaces or removes characters that may be inconvenient in file names or identifiers, including:

```text
spaces
/
\
:
;
,
=
()
[]
{}
```

This allows the same execution ID to be safely reused in output file names.

---

## Global execution summary

The main output file is:

```text
execution_summary.csv
```

It contains:

```text
One row per execution
```

The original three-row metric summary is flattened using:

```python
_flatten_summary_entire()
```

---

## Flattened metric names

The comparison quantities are converted to prefixes:

```text
Voltage
    ->
voltage

Reaction + concentration overpotential
    ->
dynamic_overpotential

Ohmic losses
    ->
ohmic
```

The resulting columns include:

```text
voltage_mae
voltage_rmse
voltage_mbe
voltage_r_square
voltage_n_points

dynamic_overpotential_mae
dynamic_overpotential_rmse
dynamic_overpotential_mbe
dynamic_overpotential_r_square
dynamic_overpotential_n_points

ohmic_mae
ohmic_rmse
ohmic_mbe
ohmic_r_square
ohmic_n_points
```

Together with the configuration metadata, these produce one self-contained row for every evaluated configuration.

---

## Appending executions

If:

```text
execution_summary.csv
```

already exists, the new execution is appended using:

```python
mode="a"
header=False
```

If it does not exist, a new file is created with the column header.

Conceptually:

```text
Execution 1
Execution 2
Execution 3
...
        |
        v
execution_summary.csv
```

This creates a common comparison table covering multiple parameter-estimation configurations.

---

## Timestamp

Every exported execution receives:

```text
timestamp_utc
```

generated in the format:

```text
YYYY-MM-DD HH:MM:SS
```

The timestamp is created using UTC time.

---

## SOC-resolved export

When:

```python
export_soc_summary=True
```

the function also appends:

```python
results["summary_by_soc"]
```

to:

```text
execution_summary_by_soc.csv
```

Each SOC-bin row receives the complete execution metadata before export.

The resulting file therefore contains multiple rows per execution:

```text
Execution A - Voltage - SOC bin 1
Execution A - Voltage - SOC bin 2
...
Execution A - Dynamic - SOC bin 1
...
Execution B - Voltage - SOC bin 1
...
```

This allows errors to be compared across both configuration and operating SOC.

---

## Residual export

Detailed point-by-point residuals are optional.

When:

```python
export_residuals_per_run=True
```

the function creates:

```text
residuals/
```

inside the selected export directory.

Each execution is stored independently as:

```text
residuals/<execution_id>.csv
```

The default is:

```python
export_residuals_per_run=False
```

because residual datasets can be substantially larger than the aggregated metric files.

---

## Export directory

The requested export directory is created automatically using:

```python
Path(export_dir).mkdir(
    parents=True,
    exist_ok=True,
)
```

The returned value from `append_execution_results()` is a dictionary containing the paths of the files written during that execution.

For example:

```python
{
    "summary_file": ...,
    "soc_summary_file": ...,
    "residuals_file": ...,
}
```

Only paths corresponding to enabled exports are included.

---

## Result-file structure

A typical result directory can therefore contain:

```text
src/output/
│
├── execution_summary.csv
│
├── execution_summary_by_soc.csv
│
└── residuals/
    ├── <execution_id_1>.csv
    ├── <execution_id_2>.csv
    └── ...
```

The exact parent directory is supplied by the execution workflow.

---

## Complete evaluation workflow

The result-processing stage can be summarized as:

```text
Reference evaluation data
        +
Parameterized ECM solution
        |
        v
Time alignment
        |
        v
Construct comparable signals
        |
        +--> Terminal voltage
        |
        +--> Dynamic overpotential
        |
        +--> Ohmic losses
        |
        v
Residual = Reference - Solution
        |
        v
Calculate metrics
        |
        +--> MAE
        +--> RMSE
        +--> MBE
        +--> R²
        |
        +----------------------+
        |                      |
        v                      v
Entire profile             SOC bins
        |                      |
        +----------+-----------+
                   |
                   v
Diagnostic plots
                   |
                   v
append_execution_results()
                   |
        +----------+-----------+
        |                      |
        v                      v
execution_summary.csv     execution_summary_by_soc.csv
                               |
                               v
                       Optional residual files
```

---

## Relationship with parameter surfaces

The module also provides a second result-analysis path for the estimated parameters themselves:

```text
Estimated parameter function
        |
        v
Evaluate over:
- temperature
- C-rate
- SOC
        |
        v
3D parameter surfaces
```

This complements the voltage-error evaluation by showing how the estimated ECM parameters vary across operating conditions.

The result module therefore supports two complementary analyses:

```text
Model-response accuracy
        |
        +--> Reference vs ECM comparison

Parameter behavior
        |
        +--> R/C surfaces over operating conditions
```

Together, these outputs provide both predictive-performance information and insight into the parameterization produced by each estimation method.
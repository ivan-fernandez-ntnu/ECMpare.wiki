````markdown
Study cases are used to introduce controlled deviations into the synthetic reference data before parameter estimation.

Their implementation is located in:

```text
src/adapter_functions/data_to_method_functions.py
```

The main interface is:

```python
create_study_cases()
```

The framework currently defines five study cases:

| Study case | Measurement error | SOC error | OCV error |
| --- | --- | --- | --- |
| `sc-0` | No | No | No |
| `sc-1` | Yes | No | No |
| `sc-2` | No | Yes | No |
| `sc-3` | No | No | Yes |
| `sc-4` | Yes | Yes | Yes |

The transformations are applied to a copy of the original dataset, so the input DataFrame is not modified.

---

## Role in the framework

Study cases are introduced between the synthetic-data generation stage and the parameter-estimation stage:

```text
Synthetic reference data
        |
        v
create_study_cases()
        |
        v
Study-case dataset
        |
        v
Data-to-method adapter
        |
        v
Parameter estimation
```

The purpose is to evaluate how parameter-estimation methods behave when the information available to the estimator differs from the ideal synthetic reference data.

The underlying electrochemical simulation remains unchanged. Instead, controlled errors are introduced into the signals provided to the estimation workflow.

---

## `create_study_cases()`

```python
create_study_cases(
    data,
    study_case,
    *,
    voltage_col="Voltage [V]",
    current_col="Current [A]",
    positive_ocv_col="Positive electrode bulk open-circuit potential [V]",
    negative_ocv_col="Negative electrode bulk open-circuit potential [V]",
    negative_stoichiometry_col="Average negative particle stoichiometry",
    output_ocv_col="Open-circuit voltage [V]",
    output_soc_col="SOC [-]",
    measurement_error_seed=123,
    current_range=None,
    coverage_factor=3.0,
    soc_range_reduction=0.05,
    ocv_error_fraction=0.02,
    ocv_min_v=2.5,
    ocv_max_v=4.2,
)
```

### Purpose

Create an independent DataFrame containing the transformations associated with the selected study case.

The function performs three main tasks:

1. Applies the requested synthetic errors.
2. Reconstructs the full-cell OCV.
3. Calculates SOC from the negative-electrode stoichiometry.

The resulting OCV and SOC are stored as:

```text
Open-circuit voltage [V]
SOC [-]
```

---

### Main inputs

| Parameter | Type | Description |
| --- | --- | --- |
| `data` | `pd.DataFrame` | Original synthetic battery dataset. |
| `study_case` | `str` | Study-case identifier: `sc-0`, `sc-1`, `sc-2`, `sc-3`, or `sc-4`. |
| `voltage_col` | `str` | Terminal-voltage column. Default: `"Voltage [V]"`. |
| `current_col` | `str` | Current column. Default: `"Current [A]"`. |
| `positive_ocv_col` | `str` | Positive-electrode bulk OCP column. |
| `negative_ocv_col` | `str` | Negative-electrode bulk OCP column. |
| `negative_stoichiometry_col` | `str` | Negative-particle stoichiometry used to reconstruct SOC. |
| `measurement_error_seed` | `int` or `None` | Random seed used to generate reproducible measurement error. Default: `123`. |
| `current_range` | `float` or `None` | Current measurement range. If `None`, it is selected automatically. |
| `coverage_factor` | `float` | Coverage factor used to convert measurement specifications into standard deviations. Default: `3.0`. |
| `soc_range_reduction` | `float` | Fraction by which the SOC range is reduced. Default: `0.05`. |
| `ocv_error_fraction` | `float` | OCV error as a fraction of the full OCV range. Default: `0.02`. |
| `ocv_min_v` | `float` | Minimum value used to define the OCV range. Default: `2.5 V`. |
| `ocv_max_v` | `float` | Maximum value used to define the OCV range. Default: `4.2 V`. |

### Output

| Output | Type | Description |
| --- | --- | --- |
| `study_case_data` | `pd.DataFrame` | Independent copy of the input dataset containing the reconstructed OCV and SOC and any errors associated with the selected study case. |

Metadata describing the applied transformations are stored in:

```python
study_case_data.attrs["study_case"]
study_case_data.attrs["study_case_metadata"]
```

---

## Required input variables

Before creating the study case, the function verifies that the dataset contains:

```text
Voltage [V]
Current [A]
Positive electrode bulk open-circuit potential [V]
Negative electrode bulk open-circuit potential [V]
Average negative particle stoichiometry
```

If one or more required columns are missing, a:

```python
KeyError
```

is raised.

---

## `sc-0` — Original data

```text
sc-0
```

represents the baseline case.

No additional measurement, SOC, or OCV error is introduced.

However, `create_study_cases()` still derives the quantities required by the estimation framework:

```text
Electrode OCPs
      |
      v
Open-circuit voltage [V]

Negative-particle stoichiometry
      |
      v
SOC [-]
```

This means that `sc-0` is not simply a direct return of the original DataFrame; it is an independent copy containing the standardized OCV and SOC columns required by the downstream workflow.

---

## `sc-1` — Measurement error

```text
sc-1
```

adds synthetic measurement error to:

```text
Voltage [V]
Current [A]
```

using:

```python
apply_arbin_lbt_measurement_error()
```

The remaining study-case quantities are calculated from the original electrochemical-model outputs.

---

## `apply_arbin_lbt_measurement_error()`

```python
apply_arbin_lbt_measurement_error(
    data,
    voltage_col="Voltage [V]",
    current_col="Current [A]",
    current_range=None,
    seed=123,
    coverage_factor=3.0,
)
```

### Purpose

Introduce synthetic voltage and current measurement errors based on the measurement specifications encoded for an Arbin LBT21084HC system.

The DataFrame structure is preserved. Only the selected voltage and current columns are overwritten.

### Measurement specifications

The implementation uses:

```text
Voltage full-scale range = 5 V

Available current ranges:
30 A
5 A
0.5 A
0.02 A
```

The relative specifications are:

```text
Precision = ±0.01% FSR
Accuracy  = ±0.02% FSR
```

or:

```python
precision_fraction = 0.0001
accuracy_fraction = 0.0002
```

---

### Current-range selection

If:

```python
current_range=None
```

the function determines the maximum absolute current in the complete signal:

```python
max_abs_current = max(abs(current))
```

and calls:

```python
select_arbin_current_range()
```

The smallest available range that contains the entire current profile is selected.

For example:

```text
Maximum |I| <= 0.02 A -> 0.02 A range
Maximum |I| <= 0.5 A  -> 0.5 A range
Maximum |I| <= 5 A    -> 5 A range
Maximum |I| <= 30 A   -> 30 A range
```

If the current exceeds 30 A, a `ValueError` is raised.

---

### Measurement-error model

The implementation separates measurement error into:

```text
Systematic bias
      +
Time-dependent random noise
```

The absolute precision and accuracy limits are first calculated from the selected full-scale range.

For a generic full-scale range \(FSR\):

```text
precision_abs = precision_fraction × FSR
accuracy_abs  = accuracy_fraction × FSR
```

The systematic-bias bound is then calculated as:

```text
bias_bound = sqrt(accuracy_abs² - precision_abs²)
```

The corresponding standard deviations are:

```text
noise_std = precision_abs / coverage_factor
bias_std  = bias_bound / coverage_factor
```

With the default:

```text
coverage_factor = 3
```

the specified limits are interpreted approximately as three-standard-deviation bounds.

---

### Bias and random noise

One constant bias is generated for the complete experiment:

```text
voltage_bias
current_bias
```

and independent Gaussian noise is generated for each sample:

```text
voltage_noise[k]
current_noise[k]
```

The modified signals are:

```text
V_measured[k] = V_true[k] + voltage_bias + voltage_noise[k]

I_measured[k] = I_true[k] + current_bias + current_noise[k]
```

A fixed random seed can be used to make the generated study case reproducible.

---

## `sc-2` — SOC-range error

```text
sc-2
```

modifies the reconstructed SOC using:

```python
apply_soc_range_error()
```

The default range reduction is:

```text
5%
```

while the initial SOC value is preserved.

---

## SOC reconstruction

Before applying the study-case error, SOC is reconstructed from the average negative-particle stoichiometry.

The implementation obtains the minimum and maximum negative-electrode stoichiometries using PyBaMM:

```python
x_0, x_100, _, _ = pybamm.lithium_ion.get_min_max_stoichiometries(...)
```

SOC is then calculated as:

```text
SOC = (x - x_0) / (x_100 - x_0)
```

where:

```text
x       = negative-particle stoichiometry
x_0     = stoichiometry corresponding to 0% SOC
x_100   = stoichiometry corresponding to 100% SOC
```

### Current implementation detail

The SOC reconstruction currently obtains these stoichiometric limits using:

```python
pybamm.ParameterValues("Chen2020")
```

together with a DFN configured with particle-size distribution and lumped thermal behaviour.

Therefore, the SOC-reconstruction parameter set is currently explicitly fixed to `Chen2020` inside `create_study_cases()`.

---

## `apply_soc_range_error()`

```python
apply_soc_range_error(
    soc,
    range_reduction=0.05,
    clip=True,
)
```

### Purpose

Simulate an SOC error associated with overestimating the available battery capacity.

The first SOC value is assumed to be correct, while subsequent changes in SOC are compressed around that initial value.

For:

```text
r = range_reduction
SOC_0 = initial SOC
```

the modified SOC is:

```text
SOC_error = SOC_0 + (1 - r) × (SOC - SOC_0)
```

With the default:

```text
r = 0.05
```

the SOC variation is reduced by 5%.

---

### Examples

For an experiment beginning at:

```text
SOC_0 = 1.0
```

the theoretical SOC range becomes:

```text
0.05 -> 1.00
```

For:

```text
SOC_0 = 0.0
```

the range becomes:

```text
0.00 -> 0.95
```

For:

```text
SOC_0 = 0.8
```

the theoretical range becomes:

```text
0.04 -> 0.99
```

By default:

```python
clip=True
```

so the resulting values are restricted to:

```text
0 <= SOC <= 1
```

---

## `sc-3` — OCV error

```text
sc-3
```

introduces a systematic error into the OCV supplied to the parameter-estimation method.

The full-cell OCV is first reconstructed from the electrode potentials:

```text
OCV = Positive electrode bulk OCP
      -
      Negative electrode bulk OCP
```

The error is then introduced using:

```python
apply_pseudo_discharge_ocv_error()
```

---

## `apply_pseudo_discharge_ocv_error()`

```python
apply_pseudo_discharge_ocv_error(
    u_ocv,
    error_fraction=0.02,
    ocv_full_range_v=None,
    ocv_min_v=None,
    ocv_max_v=None,
    clip=False,
)
```

### Purpose

Represent the use of a pseudo-OCV discharge curve that contains residual overpotential and therefore underestimates the equilibrium OCV.

The applied error is a constant negative voltage offset.

The offset is:

```text
OCV_offset = error_fraction × OCV_full_range
```

and the resulting OCV is:

```text
OCV_error = OCV_true - OCV_offset
```

---

### Default OCV error

`create_study_cases()` supplies:

```text
error_fraction = 0.02
OCV_min = 2.5 V
OCV_max = 4.2 V
```

Therefore:

```text
OCV_full_range = 4.2 - 2.5
               = 1.7 V
```

and:

```text
OCV_offset = 0.02 × 1.7
           = 0.034 V
```

The default `sc-3` transformation therefore subtracts:

```text
34 mV
```

from the reconstructed OCV across the complete dataset.

The current call uses:

```python
clip=False
```

so the modified OCV is not clipped to the specified voltage range.

---

## `sc-4` — Combined error

```text
sc-4
```

combines all three transformations:

```text
Measurement error
        +
SOC-range error
        +
OCV error
```

The sequence inside `create_study_cases()` is:

```text
Original data
      |
      v
Voltage/current measurement error
      |
      v
OCV reconstruction
      |
      v
OCV error
      |
      v
SOC reconstruction
      |
      v
SOC-range error
      |
      v
Combined study-case dataset
```

This study case represents the simultaneous presence of the deviations considered individually in `sc-1`, `sc-2`, and `sc-3`.

---

## Study-case metadata

Each generated dataset stores information about the transformations that were applied.

The study-case identifier is available through:

```python
study_case_data.attrs["study_case"]
```

Detailed transformation information is stored in:

```python
study_case_data.attrs["study_case_metadata"]
```

The metadata structure contains:

```python
{
    "study_case": ...,
    "measurement_error": {...},
    "soc_error": {...},
    "ocv_error": {...},
}
```

This preserves information such as:

```text
Selected current range
Measurement-error seed
Generated voltage/current bias
Noise standard deviations
SOC range reduction
OCV offset
```

without altering the columns of the returned DataFrame.

---

## Data independence

The function begins by creating:

```python
study_case_data = data.copy(deep=True)
```

and the original DataFrame is therefore not modified.

This allows several study cases to be created independently from the same synthetic reference dataset:

```text
                 +--> sc-0
                 |
Reference data --+--> sc-1
                 |
                 +--> sc-2
                 |
                 +--> sc-3
                 |
                 +--> sc-4
```

Each branch starts from the same original reference data.

---

## Summary

The current study-case definitions can be summarized as:

| Study case | Description | Modified information |
| --- | --- | --- |
| `sc-0` | Original reference case | None |
| `sc-1` | Measurement uncertainty | Voltage and current |
| `sc-2` | SOC-range uncertainty | SOC |
| `sc-3` | Pseudo-discharge OCV deviation | OCV |
| `sc-4` | Combined uncertainty | Voltage, current, SOC, and OCV |

After the selected transformation is applied, all study cases provide the same standardized quantities required by the parameter-estimation workflow:

```text
Terminal voltage
Current
Open-circuit voltage
SOC
Temperature
Cycle information
```

This makes it possible to change the assumed data quality without changing the interface presented to the parameter-estimation methods.
````

Experimental protocols used for synthetic-data generation and model evaluation are defined in:

```text
hack/model/functions/protocol_functions.py
```

The module centralizes the protocol definitions used throughout the framework and converts a protocol identifier into a PyBaMM `Experiment`.

The main interface is:

```python
generate_experiment()
```

The currently implemented protocol families include **HPPC, GITT, ICI, ICA, APP, FUDS, DST**, and a simple step-response protocol.

---

## Role in the framework

Experimental protocols are used at two different stages of the framework.

### Synthetic-data generation

A characterization protocol is applied to an electrochemical reference model to generate synthetic measurements:

```text
Reference battery model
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

### Model evaluation

After parameter estimation, an evaluation protocol is applied to the parameterized model:

```text
Estimated parameters
        |
        v
Parameterized model
        +
Evaluation protocol
        |
        v
PyBaMM simulation
        |
        v
Predicted response
        |
        v
Reference comparison
```

The same `generate_experiment()` interface is used in both cases.

---

## `generate_experiment()`

```python
generate_experiment(
    protocol_name,
    fixed_period=False,
    period_value=0.01,
)
```

### Purpose

Create a predefined experimental protocol as a PyBaMM `Experiment`.

The function selects the requested protocol from `protocol_name`, constructs its sequence of operating steps, and returns an experiment that can be supplied directly to `pybamm.Simulation`.

### Inputs

| Parameter | Type | Description |
| --- | --- | --- |
| `protocol_name` | `str` | Identifier of the experimental protocol to generate. |
| `fixed_period` | `bool` | If `True`, a common output-sampling period is used for the protocol. Default: `False`. |
| `period_value` | `float` | Output-sampling period in seconds when a fixed period is used. Default: `0.01`. |

### Output

The function returns:

```python
experiment
```

| Output | Type | Description |
| --- | --- | --- |
| `experiment` | `pybamm.Experiment` | PyBaMM experiment containing the operating sequence associated with the selected protocol. |

### Example

```python
experiment = generate_experiment(
    protocol_name="HPPC_short_rest_100soc",
    fixed_period=True,
    period_value=0.1,
)
```

The resulting experiment can then be used to construct a simulation:

```python
sim = pybamm.Simulation(
    model,
    parameter_values=params,
    experiment=experiment,
    solver=solver,
)
```

---

## Output-sampling period

The protocol definition and the numerical solver use different time-related parameters.

The experiment period controls **which simulation points are returned and stored**:

```python
period=f"{period_value} seconds"
```

The solver maximum time step, by contrast, controls the numerical integration and is configured separately in `generate_solver()`.

Conceptually:

```text
Experiment period
        |
        +--> Output sampling

Solver maximum time step
        |
        +--> Numerical integration
```

These values can be equal, but they do not represent the same numerical setting.

---

## Fixed and step-specific sampling

When:

```python
fixed_period=True
```

the experiment normally uses:

```python
period=f"{period_value} seconds"
```

as a common output period.

Some protocol definitions also provide an implementation in which different steps use different sampling periods.

For example:

```text
Short current pulse     -> high-frequency sampling
Long relaxation period  -> lower-frequency sampling
Slow charge/discharge   -> lower-frequency sampling
```

This approach can reduce the volume of generated data while retaining high temporal resolution around fast transients.

Not every protocol variant currently implements both sampling modes.

---

## Implemented protocol families

| Protocol | Description | Main excitation |
| --- | --- | --- |
| HPPC | Hybrid Pulse Power Characterization | Charge and discharge current pulses |
| GITT | Galvanostatic Intermittent Titration Technique | Current pulses followed by relaxation |
| ICI | Intermittent Current Interruption | Constant-current operation interrupted by short rests |
| ICA | Incremental Capacity Analysis profile | Low-rate charge and discharge |
| APP | Analytical Pulsing Protocol | Multi-rate charge and discharge pulses |
| FUDS | Federal Urban Driving Schedule | Dynamic power profile |
| DST | Dynamic Stress Test | Dynamic power profile |
| STEP | Simple step-response protocol | Constant-current step |

A small protocol named:

```text
short
```

is also available as a compact test experiment.

---

## HPPC

The **Hybrid Pulse Power Characterization (HPPC)** protocol uses short discharge and charge pulses at different states of charge.

The main shortened implementation is:

```text
HPPC_short_rest_100soc
```

Its basic repeating block is:

```text
Rest 10 min
    |
    v
Discharge 1C for 15 s
    |
    v
Rest 10 min
    |
    v
Charge 1C for 15 s
    |
    v
Rest 10 min
    |
    v
Discharge 0.5C for 0.2 h
```

The final 0.5C discharge corresponds approximately to a **10% SOC decrease**.

This block is repeated while moving from high SOC towards the lower voltage limit.

Voltage terminations are included:

```text
Discharge limit -> 2.5 V
Charge limit    -> 4.2 V
```

After the discharge sequence, the implementation explicitly attempts to reach the lower voltage limit using:

```text
Discharge at 0.5C until 2.5 V
Hold at 2.5 V until C/20
```

The protocol then performs an analogous sequence in the charging direction, using approximately 10% SOC increments.

At the upper boundary it uses:

```text
Charge at 0.5C until 4.2 V
Hold at 4.2 V until C/20
```

The pulse sequence is also repeated close to both SOC boundaries.

### Main identifiers

```text
HPPC
HPPC_short_rest_100soc
```

The full `HPPC` definition contains additional conditioning and longer rest periods, while the `short_rest` variant is adapted for the comparison dataset.

---

## GITT

The **Galvanostatic Intermittent Titration Technique (GITT)** protocol alternates low-current excitation periods with relaxation periods.

The shortened implementation is:

```text
GITT_short_rest_100soc
```

The main discharge block is:

```text
Rest 5 min
    |
    v
Discharge at C/10 for 7.5 min
```

A C/10 current applied for 7.5 minutes corresponds nominally to approximately:

```text
1.25% SOC
```

per pulse.

The block is repeated 80 times to traverse approximately the complete SOC range.

Near the lower voltage boundary, the implementation uses:

```text
Rest 5 min
Discharge at C/10 until 2.5 V
Hold at 2.5 V until C/20
```

The procedure is then repeated in the charging direction:

```text
Rest 5 min
    |
    v
Charge at C/10 for 7.5 min
```

with the charge step repeated 80 times.

The final upper-SOC sequence uses:

```text
Rest 5 min
Charge at C/10 until 4.2 V
Rest 5 min
```

### Main identifiers

```text
GITT
GITT_short_rest
GITT_short_rest_100soc
```

The different definitions mainly vary in conditioning, relaxation duration, and the SOC range covered by the experiment.

---

## ICI

The **Intermittent Current Interruption (ICI)** protocol maintains a constant-current charge or discharge while periodically interrupting the current for a short period.

The main shortened implementation is:

```text
ICI_short_rest_100soc
```

It begins with:

```text
Rest 5 min
```

followed by repeated discharge blocks:

```text
Discharge at C/5 for 15 min
    |
    v
Rest 10 s
```

A C/5 current applied for 15 minutes corresponds approximately to:

```text
5% SOC
```

per current segment.

The block is repeated 20 times during discharge.

The protocol then attempts to reach the lower voltage boundary:

```text
Discharge at 0.5C until 2.5 V
Hold at 2.5 V until C/20
Rest 5 min
```

The charging section uses the corresponding sequence:

```text
Charge at C/5 for 15 min
    |
    v
Rest 10 s
```

repeated 20 times.

The final steps provide the corresponding behaviour near the upper SOC boundary.

### Main identifiers

```text
ICI
ICI_short_rest_100soc
```

---

## ICA

The **Incremental Capacity Analysis (ICA)** characterization profile uses slow charge and discharge sections across the operating voltage window.

The full protocol uses:

```text
C/40
```

for the principal charge and discharge sections.

The shortened implementation is:

```text
ICA_short_rest_100soc
```

and uses:

```text
Rest 5 min
    |
    v
Discharge at C/20 until 2.5 V
    |
    v
Rest 5 min
    |
    v
Charge at C/20 until 4.2 V
    |
    v
Rest 1 min
```

The slow current produces a densely sampled voltage-capacity trajectory that can subsequently be used for incremental-capacity-related processing.

### Main identifiers

```text
ICA
ICA_short_rest_100soc
```

---

## APP

The **Analytical Pulsing Protocol (APP)** implementation applies a sequence of charge and discharge pulses at multiple C-rates.

The main implementation is:

```text
APP_short_rest_100soc
```

The APP sequence contains multiple current levels, with rest periods separating the excitation steps.

### Block 1

```text
0.10C for 180 s
0.25C for 72 s
0.50C for 72 s
```

Each excitation is separated by:

```text
Rest 10 min
```

and corresponding excitation is subsequently applied in the opposite current direction.

### Block 2

```text
0.75C for 24 s
1.00C for 18 s
0.50C for 72 s
```

Again, the excitation steps are separated by 10-minute rest periods and are applied in both current directions.

### Block 3

```text
1.50C for 12 s
2.00C for 9 s
0.50C for 72 s
```

The corresponding charge and discharge pulses are also separated by 10-minute rest periods.

Current steps include the relevant voltage termination:

```text
Charge    -> until 4.2 V
Discharge -> until 2.5 V
```

After the pulse blocks, the implementation applies an SOC-changing discharge step before repeating the excitation sequence at another operating point.

---

### APP evaluation protocols

SOC-specific APP evaluation profiles are implemented for different operating points.

Their identifiers follow the structure:

```text
APP_short_rest_010soc_eval
APP_short_rest_020soc_eval
APP_short_rest_030soc_eval
APP_short_rest_040soc_eval
APP_short_rest_050soc_eval
APP_short_rest_060soc_eval
APP_short_rest_070soc_eval
APP_short_rest_080soc_eval
APP_short_rest_090soc_eval
APP_short_rest_100soc_eval
```

These profiles are used to evaluate the parameterized model around selected operating conditions.

The initial SOC of the model is configured separately by the execution workflow. Therefore, the SOC encoded in the protocol name should be used together with the corresponding simulation initial condition.

---

## FUDS

The **Federal Urban Driving Schedule (FUDS)** is implemented as a power-controlled drive cycle rather than as a sequence of constant-current steps.

The profile is loaded from:

```text
hack/model/drive_cycles/usabc_fuds_test_cycle.csv
```

The source file provides time and normalized power information.

The normalized power profile is scaled to an absolute power command and converted to the sign convention expected by PyBaMM.

Conceptually:

```text
FUDS drive-cycle file
        |
        v
Time + normalized power
        |
        v
Power scaling
        |
        v
Sign-convention conversion
        |
        v
pybamm.step.power()
```

In the implementation, positive power corresponds to discharge and negative power corresponds to charge after conversion to the PyBaMM convention.

Voltage termination conditions are included in the relevant definitions to prevent the drive cycle from operating outside the intended voltage range.

---

### FUDS characterization profile

The shortened full-SOC implementation is:

```text
FUDS_short_rest_100soc
```

It includes an initial rest period followed by repeated applications of the FUDS power profile.

---

### FUDS evaluation protocols

SOC-specific evaluation versions follow the naming structure:

```text
FUDS_short_rest_010soc_eval
FUDS_short_rest_020soc_eval
FUDS_short_rest_030soc_eval
FUDS_short_rest_040soc_eval
FUDS_short_rest_050soc_eval
FUDS_short_rest_060soc_eval
FUDS_short_rest_070soc_eval
FUDS_short_rest_080soc_eval
FUDS_short_rest_090soc_eval
FUDS_short_rest_100soc_eval
```

Each evaluation definition applies the corresponding FUDS drive-cycle profile.

The model initial SOC is assigned separately by the execution workflow.

---

## DST

The **Dynamic Stress Test (DST)** is also implemented as a power-controlled drive cycle.

The source data are stored in:

```text
hack/model/drive_cycles/usabc_dst_test_cycle.csv
```

Unlike FUDS, the DST source is represented as a sequence of stages containing information such as:

```text
Duration [s]
Discharge Power [%]
```

The table is converted into a regular time-power drive cycle using:

```python
build_drive_cycle_power_from_dst_table()
```

---

## `build_drive_cycle_power_from_dst_table()`

```python
build_drive_cycle_power_from_dst_table(
    df,
    duration_col="Duration [s]",
    pct_col="Discharge Power [%]",
    p_peak_w=80.0,
    dt=1.0,
    usabc_negative_is_discharge=True,
)
```

### Purpose

Convert the stage-based DST definition into a regularly sampled time-power array that can be supplied to `pybamm.step.power()`.

### Inputs

| Parameter | Type | Description |
| --- | --- | --- |
| `df` | `pd.DataFrame` | DataFrame containing the DST stage definition. |
| `duration_col` | `str` | Column containing the duration of each stage in seconds. |
| `pct_col` | `str` | Column containing the power command as percentage of peak power. |
| `p_peak_w` | `float` | Peak power used to convert percentage values into watts. Default: `80.0`. |
| `dt` | `float` | Time resolution of the generated drive-cycle array in seconds. Default: `1.0`. |
| `usabc_negative_is_discharge` | `bool` | If `True`, negative discharge values in the source table are converted to PyBaMM's positive-discharge convention. |

### Output

| Output | Type | Description |
| --- | --- | --- |
| `drive_cycle_power` | `np.ndarray` | Two-column array containing time in seconds and power command in watts. |

The resulting structure is:

```text
Column 0 -> Time [s]
Column 1 -> Power [W]
```

with the PyBaMM sign convention:

```text
Positive power -> discharge
Negative power -> charge
```

---

### DST data validation

The helper function performs consistency checks before generating the drive cycle.

Stage durations must be positive, and the total duration must be compatible with the selected time resolution.

If the required conditions are not satisfied, a:

```python
ValueError
```

is raised.

---

### DST characterization profile

The shortened characterization profile is:

```text
DST_short_rest_100soc
```

The DST drive cycle is converted into a power-controlled PyBaMM step and can be repeated as part of the characterization sequence.

---

### DST evaluation protocols

SOC-specific evaluation definitions follow:

```text
DST_short_rest_010soc_eval
DST_short_rest_020soc_eval
DST_short_rest_030soc_eval
DST_short_rest_040soc_eval
DST_short_rest_050soc_eval
DST_short_rest_060soc_eval
DST_short_rest_070soc_eval
DST_short_rest_080soc_eval
DST_short_rest_090soc_eval
DST_short_rest_100soc_eval
```

Each evaluation protocol contains a DST drive-cycle realization.

The corresponding model initial SOC is assigned separately by the execution workflow.

---

## STEP

A simple constant-current step-response experiment is implemented as:

```text
STEP_short_rest_050soc
```

The sequence is:

```text
Rest 10 s
    |
    v
Discharge at 0.2C for 1000 s
or until 2.5 V
    |
    v
Rest 10 s
```

The experiment uses the configured `period_value` for output sampling.

This protocol provides a compact excitation for studying the transient response of the model around the specified operating condition.

---

## Short test protocol

A compact protocol named:

```text
short
```

is also implemented for quick simulation tests.

Its sequence is:

```text
Rest 1 min
    |
    v
Discharge at 1C for 10 s
    |
    v
Rest 1 min
    |
    v
Charge at 1C until 4.2 V
    |
    v
Hold at 4.2 V until C/10
    |
    v
Rest 1 min
```

This protocol is primarily useful when a complete characterization experiment is unnecessary.

---

## Protocol naming convention

The protocol identifiers contain information about their configuration and intended use.

For example:

```text
APP_short_rest_050soc_eval
```

can be interpreted as:

```text
APP
 |
 +--> Protocol family

short_rest
 |
 +--> Shortened-rest implementation

050soc
 |
 +--> Intended operating point: 50% SOC

eval
 |
 +--> Evaluation protocol
```

The common naming components are:

| Component | Meaning |
| --- | --- |
| `HPPC`, `GITT`, `ICI`, etc. | Protocol family |
| `short_rest` | Modified implementation using shorter relaxation periods |
| `010soc` ... `100soc` | SOC associated with the protocol configuration |
| `eval` | Protocol intended for model evaluation |

The SOC encoded in an evaluation-protocol name does not by itself initialize the model at that SOC. The corresponding initial SOC must also be specified when the simulation is executed.

---

## Characterization and evaluation protocols

The framework distinguishes between protocols used to identify model parameters and protocols used to evaluate the resulting parameterization.

### Characterization protocol

```text
Reference model
       |
       v
Characterization protocol
       |
       v
Synthetic measurements
       |
       v
Parameter estimation
```

Examples include:

```text
HPPC_short_rest_100soc
GITT_short_rest_100soc
ICI_short_rest_100soc
ICA_short_rest_100soc
APP_short_rest_100soc
FUDS_short_rest_100soc
DST_short_rest_100soc
```

### Evaluation protocol

```text
Parameterized model
       |
       v
Evaluation protocol
       |
       v
Predicted response
       |
       v
Comparison with reference data
```

Examples include:

```text
APP_short_rest_030soc_eval
APP_short_rest_050soc_eval
APP_short_rest_070soc_eval

FUDS_short_rest_030soc_eval
FUDS_short_rest_050soc_eval
FUDS_short_rest_070soc_eval

DST_short_rest_030soc_eval
DST_short_rest_050soc_eval
DST_short_rest_070soc_eval
```

This separation allows parameters identified using one excitation profile to be evaluated under a different operating profile.

---

## Summary

The protocol-generation layer provides a common interface between protocol selection and PyBaMM:

```text
protocol_name
     +
fixed_period
     +
period_value
        |
        v
generate_experiment()
        |
        v
pybamm.Experiment
        |
        v
pybamm.Simulation
```

This centralization ensures that the same protocol definitions can be reused consistently during synthetic-data generation and model evaluation while keeping protocol implementation separate from the rest of the comparison workflow.
````

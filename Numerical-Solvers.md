````markdown
Numerical solver configuration is centralized in:

```text
hack/model/functions/solver_functions.py
```

The module provides two main components:

```python
generate_solver()
RaiseOnExperimentFailure
```

`generate_solver()` creates the numerical solver used by PyBaMM simulations, while `RaiseOnExperimentFailure` converts experiment failures into explicit exceptions that can be handled by the execution workflow.

---

## Role in the framework

The numerical solver is used after the battery model and experimental protocol have been defined.

```text
Battery model
      +
Parameter values
      +
Experimental protocol
      +
Solver configuration
        |
        v
pybamm.Simulation
        |
        v
Numerical solution
```

The same solver-generation interface can be used during:

```text
Synthetic-data generation
        |
        +--> Electrochemical reference model simulation

Model evaluation
        |
        +--> Parameterized model simulation
```

Centralizing the solver configuration helps keep numerical settings consistent across the different simulation stages.

---

## `generate_solver()`

```python
generate_solver(
    solver_name,
    output_vars,
    max_time_step=0.01,
)
```

### Purpose

Create and configure the numerical solver used by a PyBaMM simulation.

The function selects a solver according to `solver_name` and applies the solver-specific numerical configuration defined in the project.

### Inputs

| Parameter | Type | Description |
| --- | --- | --- |
| `solver_name` | `str` | Name of the numerical solver to generate. The current implementation explicitly supports `"IDAKLUSolver"` and `"CasadiSolver"`. |
| `output_vars` | `list` or `None` | Variables requested from the solver. Currently passed directly to `IDAKLUSolver`. |
| `max_time_step` | `float` | Maximum numerical time step used by the selected solver. Default: `0.01` s. |

### Output

| Output | Type | Description |
| --- | --- | --- |
| `solver` | PyBaMM solver object | Configured solver that can be passed to `pybamm.Simulation`. |

### Example

```python
solver = generate_solver(
    solver_name="IDAKLUSolver",
    output_vars=output_vars,
    max_time_step=0.1,
)
```

The returned solver can then be supplied to a simulation:

```python
sim = pybamm.Simulation(
    model,
    parameter_values=params,
    experiment=experiment,
    solver=solver,
)
```

---

## Supported solvers

The current implementation explicitly configures:

| Solver identifier | PyBaMM solver | Main use |
| --- | --- | --- |
| `"IDAKLUSolver"` | `pybamm.IDAKLUSolver` | Main solver configuration used by the framework |
| `"CasadiSolver"` | `pybamm.CasadiSolver` | Alternative solver configuration |

Any other value enters the fallback branch of `generate_solver()`.

---

## IDAKLU Solver

When:

```python
solver_name == "IDAKLUSolver"
```

the function creates:

```python
pybamm.IDAKLUSolver(...)
```

with project-specific solver tolerances and integration options.

The current configuration is:

```python
solver = pybamm.IDAKLUSolver(
    output_variables=output_vars,
    rtol=1e-6,
    atol=1e-6,
    on_failure="error",
    options={
        "dt_max": max_time_step,
        "dt_init": 0.0,
        "dt_min": 0.0,
        "max_num_steps": 200000,
        "num_threads": 1,
    },
)
```

---

### Output variables

For IDAKLU, the variables requested by the execution script are passed directly through:

```python
output_variables=output_vars
```

This allows the solver to restrict the generated solution to the variables required by the corresponding workflow.

For example:

```python
output_vars = [
    "Voltage [V]",
    "Current [A]",
    "X-averaged cell temperature [K]",
]
```

---

### Solver tolerances

The current tolerances are:

```python
rtol = 1e-6
atol = 1e-6
```

where:

| Parameter | Description |
| --- | --- |
| `rtol` | Relative numerical tolerance used by the solver. |
| `atol` | Absolute numerical tolerance used by the solver. |

Both are currently fixed inside `generate_solver()` rather than supplied by the execution script.

---

### Failure behaviour

The IDAKLU solver is configured with:

```python
on_failure="error"
```

Therefore, solver failures are treated as errors rather than warnings or ignored events.

This allows unsuccessful simulations to propagate to the error-handling logic of the framework.

---

### Maximum time step

The user-defined:

```python
max_time_step
```

is assigned to:

```python
"dt_max": max_time_step
```

This limits the maximum internal integration step that IDAKLU can take.

For example:

```python
max_time_step = 0.1
```

results in:

```text
dt_max = 0.1 s
```

This setting affects the numerical integration and should not be confused with the experiment output-sampling period.

---

### Initial time step

The current configuration uses:

```python
"dt_init": 0.0
```

A value of `0.0` allows the solver to select the initial integration step automatically.

---

### Minimum time step

The configuration also uses:

```python
"dt_min": 0.0
```

which allows the solver to determine the minimum integration step when required.

---

### Maximum number of steps

The maximum number of internal integration steps is:

```python
"max_num_steps": 200000
```

This provides a relatively high step limit for simulations containing long or numerically demanding experimental profiles.

---

### Number of threads

The current configuration uses:

```python
"num_threads": 1
```

Therefore, IDAKLU is currently configured to use one thread.

---

## IDAKLU configuration summary

| Option | Current value | Description |
| --- | --- | --- |
| `rtol` | `1e-6` | Relative solver tolerance |
| `atol` | `1e-6` | Absolute solver tolerance |
| `on_failure` | `"error"` | Raise an error when the solver fails |
| `dt_max` | `max_time_step` | Maximum internal integration step |
| `dt_init` | `0.0` | Solver selects the initial time step |
| `dt_min` | `0.0` | Solver determines the minimum time step |
| `max_num_steps` | `200000` | Maximum number of internal solver steps |
| `num_threads` | `1` | Number of solver threads |

---

## CasADi Solver

When:

```python
solver_name == "CasadiSolver"
```

the function creates:

```python
pybamm.CasadiSolver(...)
```

The current configuration is:

```python
solver = pybamm.CasadiSolver(
    mode="safe",
    dt_max=max_time_step,
    max_step_decrease_count=20,
    return_solution_if_failed_early=True,
)
```

---

### Safe mode

The solver uses:

```python
mode="safe"
```

This selects the safe execution mode provided by PyBaMM's CasADi solver.

---

### Maximum time step

As with IDAKLU:

```python
dt_max=max_time_step
```

uses the `max_time_step` argument supplied to `generate_solver()`.

---

### Maximum step decrease count

The current configuration uses:

```python
max_step_decrease_count=20
```

This allows the solver to repeatedly reduce its step size before reporting an integration failure.

---

### Partial solution on early failure

The solver is configured with:

```python
return_solution_if_failed_early=True
```

If the solver fails before completing the full experiment, PyBaMM can therefore return the portion of the solution obtained before the failure.

---

### Output variables

The `output_vars` argument is currently not passed to the CasADi solver.

In the implementation, the corresponding line is commented out:

```python
# output_variables = output_vars
```

Therefore, `output_vars` directly affects the IDAKLU configuration but not the current CasADi configuration.

---

## CasADi configuration summary

| Option | Current value | Description |
| --- | --- | --- |
| `mode` | `"safe"` | CasADi safe execution mode |
| `dt_max` | `max_time_step` | Maximum solver time step |
| `max_step_decrease_count` | `20` | Maximum number of successive step reductions |
| `return_solution_if_failed_early` | `True` | Return the calculated part of the solution after an early failure |

---

## Other solver names

If `solver_name` is neither:

```text
IDAKLUSolver
CasadiSolver
```

the current implementation enters:

```python
else:
    solver = pybamm.solver()
```

No additional solver-specific configuration is applied in this branch.

The two explicitly configured and documented solver choices in the current framework are therefore `IDAKLUSolver` and `CasadiSolver`.

---

## Experiment period and solver time step

The framework contains two different time-resolution settings:

```text
Experiment period
Solver maximum time step
```

They serve different purposes.

### Experiment period

The experiment period is defined when generating the experimental protocol:

```python
experiment = generate_experiment(
    protocol_name=test_protocol,
    fixed_period=True,
    period_value=period_value_protocol,
)
```

It controls the requested **output-sampling interval**.

Conceptually:

```text
Experiment period
        |
        v
Which solution points are stored
```

### Solver maximum time step

The solver time step is defined through:

```python
solver = generate_solver(
    solver_name=solver_name,
    output_vars=output_vars,
    max_time_step=max_time_step,
)
```

It limits the solver's **internal integration step**.

Conceptually:

```text
max_time_step
        |
        v
Maximum numerical integration step
```

Therefore:

```text
period_value != max_time_step
```

in meaning, even if the execution script chooses to assign the same numerical value to both.

---

## Error handling

The solver module also defines:

```python
class RaiseOnExperimentFailure(pybamm.callbacks.Callback)
```

This callback converts PyBaMM experiment failures into explicit `pybamm.SolverError` exceptions.

It is used during model evaluation as:

```python
solution = sim.solve(
    showprogress=True,
    callbacks=[RaiseOnExperimentFailure()],
)
```

This allows failures occurring inside a PyBaMM experiment to be caught by the surrounding execution logic.

---

## `RaiseOnExperimentFailure`

```python
class RaiseOnExperimentFailure(pybamm.callbacks.Callback)
```

### Purpose

Raise explicit exceptions when a PyBaMM experiment:

- produces a solver error,
- becomes infeasible because of an event, or
- terminates because of an unexpected time condition.

The callback implements three handlers:

```python
on_experiment_error()
on_experiment_infeasible_event()
on_experiment_infeasible_time()
```

---

## `on_experiment_error()`

```python
on_experiment_error(self, logs)
```

### Purpose

Handle errors reported during experiment execution.

### Input

| Parameter | Type | Description |
| --- | --- | --- |
| `logs` | `dict` | PyBaMM callback log containing information about the experiment error. |

The function extracts:

```python
error = logs.get("error")
```

If `error` is already an exception:

```python
if isinstance(error, Exception):
    raise error
```

the original exception is raised directly.

Otherwise, a new:

```python
pybamm.SolverError
```

is created:

```python
raise pybamm.SolverError(
    f"PyBaMM experiment solver error: {error}"
)
```

### Output

The function does not return a value. It raises an exception.

---

## `on_experiment_infeasible_event()`

```python
on_experiment_infeasible_event(self, logs)
```

### Purpose

Raise an explicit error when the experiment terminates because an infeasible event has been triggered.

The callback retrieves:

```python
termination
step_number
cycle_number
operating_conditions
```

from the PyBaMM log.

The generated error includes:

```text
Termination reason
Cycle number
Step number
Operating conditions
```

This provides contextual information about where the experiment failed.

### Extracted information

| Log entry | Description |
| --- | --- |
| `termination` | Reason reported for experiment termination |
| `cycle number` | Cycle in which the failure occurred |
| `step number` | Experiment step in which the failure occurred |
| `step operating conditions` | Operating condition associated with the failed step |

### Output

Raises:

```python
pybamm.SolverError
```

No normal value is returned.

---

## `on_experiment_infeasible_time()`

```python
on_experiment_infeasible_time(self, logs)
```

### Purpose

Raise an error when an experiment becomes infeasible because of a time-based termination condition.

The callback extracts:

```python
duration = logs.get("step duration", "unknown duration")
operating_conditions = logs.get(
    "step operating conditions",
    "unknown step",
)
```

The resulting error reports:

```text
Step duration
Operating conditions
```

### Output

Raises:

```python
pybamm.SolverError
```

No normal value is returned.

---

## Failure-handling workflow

The callback allows PyBaMM experiment failures to propagate through the comparison framework in a controlled way:

```text
PyBaMM simulation
        |
        v
Experiment failure
        |
        v
RaiseOnExperimentFailure
        |
        v
pybamm.SolverError
        |
        v
try / except
        |
        +--> Report failed configuration
        |
        +--> Continue comparison workflow
```

This is particularly important when multiple combinations of:

```text
Estimation methods
Study cases
Evaluation protocols
```

are being executed.

A failed simulation can be handled independently rather than terminating the complete comparison.

---

## Example with experiment-failure handling

```python
solver = generate_solver(
    solver_name="IDAKLUSolver",
    output_vars=output_vars_eval,
    max_time_step=max_time_step_eval,
)

sim = pybamm.Simulation(
    model_object,
    parameter_values=params_object,
    experiment=experiment,
    solver=solver,
)

solution = sim.solve(
    showprogress=True,
    callbacks=[RaiseOnExperimentFailure()],
)
```

The surrounding execution code can then handle:

```python
except pybamm.SolverError as err:
    print(err)
```

and continue with another configuration.

---

## Solver selection in the execution workflow

Solver selection is controlled through configuration variables such as:

```python
solver_name = "IDAKLUSolver"
max_time_step = 0.1
```

These values are passed to:

```python
solver = generate_solver(
    solver_name=solver_name,
    output_vars=output_vars,
    max_time_step=max_time_step,
)
```

The architecture therefore separates solver selection from solver construction:

```text
EXECUTION SCRIPT

Select:
- solver
- output variables
- maximum time step

        |
        v

generate_solver()

        |
        v

Configured PyBaMM solver

        |
        v

pybamm.Simulation
```

---

## Synthetic-data and evaluation solvers

The framework can configure the solver independently for the two main simulation stages.

### Synthetic-data generation

```text
Electrochemical reference model
        +
Characterization protocol
        +
Reference simulation solver
        |
        v
Synthetic dataset
```

### Model evaluation

```text
Parameterized model
        +
Evaluation protocol
        +
Evaluation solver
        |
        v
Predicted response
```

The execution workflow therefore maintains separate configuration variables such as:

```python
solver_name
```

for the reference dataset configuration and:

```python
solver_name_eval
```

for model evaluation.

Both are converted into PyBaMM solver objects through the same `generate_solver()` interface.

---

## Summary

The solver layer can be summarized as:

```text
solver_name
      +
output_vars
      +
max_time_step
        |
        v
generate_solver()
        |
        +--> IDAKLUSolver
        |
        +--> CasadiSolver
        |
        v
Configured solver
        |
        v
pybamm.Simulation
```

Experiment failures can additionally be converted into explicit exceptions through:

```text
PyBaMM experiment
        |
        v
RaiseOnExperimentFailure
        |
        v
pybamm.SolverError
```

Together, these components centralize the numerical configuration and failure handling used by the simulation workflows.
````

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Battery Models</h1><p>The synthetic-data generation workflow uses electrochemical battery models implemented in <strong>PyBaMM</strong>.</p><p>Model construction is centralized in:</p><pre><code class="language-text">hack/model/functions/model_functions.py
</code></pre><p>The main interface is:</p><pre><code class="language-python">generate_battery_model()
</code></pre><p>This function creates the selected PyBaMM model together with the parameter values required to simulate it.</p><hr><h2>Model-generation workflow</h2><p>Conceptually:</p><pre><code class="language-text">Model type
    +
Parameter set
    +
Model options
    │
    ▼
generate_battery_model()
    │
    ├── PyBaMM model
    └── Parameter values
</code></pre><p>Keeping model generation behind a common function allows the simulation scripts to select the reference model through configuration rather than constructing each model directly.</p><hr><h1><code inline="">generate_battery_model()</code></h1><pre><code class="language-python">generate_battery_model(
    model_type: str,
    param_set: str,
    options: dict,
)
</code></pre><h2>Purpose</h2><p>Create the electrochemical battery model used to generate synthetic reference data.</p><p>The function selects the requested model implementation, applies the corresponding PyBaMM model options, loads or prepares the associated parameter values, and returns the objects required to construct a PyBaMM simulation.</p><h2>Inputs</h2>
| Parameter | Type | Description |
| --- | --- | --- |
| `model_type` | `str` | Model to generate. Currently supports `"MP-DFN"` and `"MSMR"`. |
| `param_set` | `str` | Name of the PyBaMM parameter set associated with the model. |
| `options` | `dict` or `None` | Dictionary containing model-specific PyBaMM options, indexed by `model_type`. |

<p>For the current MSMR implementation, <code inline="">params</code> is set to <code inline="">None</code>.</p><h2>Use</h2><p>Typical usage:</p><pre><code class="language-python">model, params = generate_battery_model(
    model_type=model_type,
    param_set=param_set,
    options=model_options,
)
</code></pre><p>The returned objects can then be passed to <code inline="">pybamm.Simulation</code>.</p><hr><h1>MP-DFN</h1><p>The <code inline="">"MP-DFN"</code> option creates a Doyle–Fuller–Newman model with a <strong>particle-size distribution (PSD)</strong>.</p><p>Internally, the model is constructed using:</p><pre><code class="language-python">pybamm.lithium_ion.DFN(...)
</code></pre><p>with the options associated with:</p><pre><code class="language-python">options["MP-DFN"]
</code></pre><p>A typical configuration is:</p><pre><code class="language-python">{
    "particle size": "distribution",
    "thermal": "lumped",
    "surface temperature": "lumped",
    "current collector": "uniform",
    "dimensionality": 0,
}
</code></pre><p>The underlying parameter values are loaded with:</p><pre><code class="language-python">pybamm.ParameterValues(param_set)
</code></pre><p>The parameter set is then extended using:</p><pre><code class="language-python">pybamm.get_size_distribution_parameters(params)
</code></pre><p>to provide the additional parameters required by the particle-size-distribution formulation.</p><hr><h2>PSD parameter validation</h2><p>After augmenting the parameter set, the function checks that the required particle-size-distribution information is available.</p><p>The required entries include:</p><pre><code class="language-text">Negative area-weighted particle-size distribution [m-1]
Positive area-weighted particle-size distribution [m-1]

Negative minimum particle radius [m]
Negative maximum particle radius [m]

Positive minimum particle radius [m]
Positive maximum particle radius [m]
</code></pre><p>If any of these entries are missing, the function raises a <code inline="">KeyError</code>.</p><p>This validation prevents a simulation from proceeding with an incomplete PSD parameterization.</p><hr><h2>Parameter sets</h2><p>The implementation is designed to accept a PyBaMM parameter-set name through <code inline="">param_set</code>.</p><p>Examples used by the project include:</p><pre><code class="language-text">Chen2020
ORegan2022
</code></pre><p>Compatibility ultimately depends on whether the selected parameter set contains, or can be augmented with, the parameters required by the selected model configuration.</p><hr><h1>MSMR</h1><p>The <code inline="">"MSMR"</code> option creates a PyBaMM <strong>Multi-Species Multi-Reaction</strong> model:</p><pre><code class="language-python">pybamm.lithium_ion.MSMR(...)
</code></pre><p>The number of reactions is extracted from the model options:</p><pre><code class="language-python">"number of MSMR reactions"
</code></pre><p>with a default of:</p><pre><code class="language-python">("6", "4")
</code></pre><p>representing the configured numbers of reactions for the two electrodes.</p><p>A typical configuration is:</p><pre><code class="language-python">{
    "number of MSMR reactions": ("6", "4"),
    "thermal": "lumped",
    "surface temperature": "lumped",
    "current collector": "uniform",
    "dimensionality": 0,
}
</code></pre><p>The reaction-count option is removed from the general options dictionary before the remaining options are passed to the PyBaMM MSMR constructor.</p><hr><h2>Current parameter handling</h2><p>In the current implementation:</p><pre><code class="language-python">params = None
</code></pre><p>for the MSMR branch.</p><p>Therefore, although the function constructs the MSMR model, parameter-value handling for this branch is not currently implemented in the same way as for the MP-DFN model.</p><p>The code contains commented logic referring to <code inline="">MSMR_Example</code>, but this is not part of the active implementation and is therefore not treated as current behaviour in this documentation.</p><hr><h1><code inline="">get_default_options_for_fidelity()</code></h1><pre><code class="language-python">get_default_options_for_fidelity()
</code></pre><h2>Purpose</h2><p>Provide predefined model-option dictionaries for the supported electrochemical reference models.</p><p>This function is used when:</p><pre><code class="language-python">options is None
</code></pre><p>in <code inline="">generate_battery_model()</code>.</p><h2>Inputs</h2><p>None.</p><h2>Output</h2><p>Returns a dictionary containing default options for the supported models:</p><pre><code class="language-python">{
    "MP-DFN": {...},
    "MSMR": {...},
}
</code></pre><h2>Default MP-DFN options</h2><pre><code class="language-python">{
    "particle size": "distribution",
    "thermal": "lumped",
    "surface temperature": "lumped",
    "current collector": "uniform",
    "dimensionality": 0,
}
</code></pre><h2>Default MSMR options</h2><pre><code class="language-python">{
    "number of MSMR reactions": ("6", "4"),
    "thermal": "lumped",
    "surface temperature": "lumped",
    "current collector": "uniform",
    "dimensionality": 0,
}
</code></pre><h2>Use</h2><p>The function provides a convenient baseline configuration:</p><pre><code class="language-python">model, params = generate_battery_model(
    model_type="MP-DFN",
    param_set="Chen2020",
    options=None,
)
</code></pre><p>Explicit model options can instead be supplied by the execution script when a different configuration is required.</p><hr><h2>Error handling</h2><p><code inline="">generate_battery_model()</code> performs several configuration checks.</p><h3>Missing model options</h3><p>If the selected <code inline="">model_type</code> does not exist in the supplied options dictionary:</p><pre><code class="language-python">ValueError
</code></pre><p>is raised.</p><h3>Unsupported model</h3><p>If <code inline="">model_type</code> is not one of the implemented model types:</p><pre><code class="language-text">MP-DFN
MSMR
</code></pre><p>the function raises a <code inline="">ValueError</code>.</p><h3>Missing PSD parameters</h3><p>If an MP-DFN parameter set cannot provide all required PSD parameters after augmentation, the function raises a <code inline="">KeyError</code>.</p><hr><h2>Role in the framework</h2><p>The model-generation module belongs to the synthetic reference-data branch of the architecture:</p><pre><code class="language-text">Reference model configuration
        │
        ▼
generate_battery_model()
        │
        ├── model
        └── parameters
        │
        ▼
PyBaMM simulation
        │
        ▼
Synthetic reference data
</code></pre><p>These reference models are distinct from the equivalent circuit models whose parameters are estimated later in the comparison framework.</p></body></html><!--EndFragment-->
</body>
</html>
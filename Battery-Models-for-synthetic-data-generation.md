<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Battery Models for Synthetic Data Generation</h1><p>Synthetic reference data are generated using electrochemical battery models implemented in <strong>PyBaMM</strong>.</p><p>Model construction is centralized in:</p><pre><code class="language-text">hack/model/functions/model_functions.py
</code></pre><p>The module provides a common interface for creating the electrochemical model and its associated parameter values before constructing a PyBaMM simulation.</p><p>The main function is:</p><pre><code class="language-python">generate_battery_model()
</code></pre><hr><h2>Model generation workflow</h2><p>The model-generation stage receives three main configuration elements:</p><pre><code class="language-text">Model type
    +
Parameter set
    +
Model options
        |
        v
generate_battery_model()
        |
        +--&gt; PyBaMM model
        |
        +--&gt; Parameter values
</code></pre><p>The generated objects are subsequently combined with an experimental protocol and a numerical solver to produce the synthetic reference dataset.</p><pre><code class="language-text">Battery model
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
</code></pre><p>This model-generation stage belongs exclusively to the <strong>synthetic-data generation</strong> part of the framework. The models generated here should therefore be distinguished from the equivalent circuit models whose parameters are estimated later in the comparison workflow.</p><hr><h2><code inline="">generate_battery_model()</code></h2><pre><code class="language-python">generate_battery_model(
    model_type: str,
    param_set: str,
    options: dict,
)
</code></pre><h3>Purpose</h3><p>Create the PyBaMM electrochemical battery model used as the source of synthetic reference data.</p><p>The function:</p><ol><li><p>Selects the requested electrochemical model.</p></li><li><p>Retrieves the corresponding model options.</p></li><li><p>Constructs the PyBaMM model.</p></li><li><p>Prepares the associated parameter values.</p></li><li><p>Performs model-specific parameter checks.</p></li><li><p>Returns the model and parameter objects required by the simulation.</p></li></ol><h3>Inputs</h3>
Parameter | Type | Description
-- | -- | --
model_type | str | Electrochemical model to generate. The current implementation supports "MP-DFN" and "MSMR".
param_set | str | Name of the parameter set associated with the selected PyBaMM model.
options | dict or None | Dictionary containing the PyBaMM options associated with each supported model type. If None, the predefined options returned by get_default_options_for_fidelity() are used.

<h3>Example</h3><pre><code class="language-python">model, params = generate_battery_model(
    model_type="MP-DFN",
    param_set="Chen2020",
    options=model_options,
)
</code></pre><p>The returned objects can subsequently be used when creating the simulation:</p><pre><code class="language-python">simulation = pybamm.Simulation(
    model=model,
    parameter_values=params,
    experiment=experiment,
    solver=solver,
)
</code></pre><hr><h1>MP-DFN</h1><p>The <code inline="">"MP-DFN"</code> option represents a <strong>Doyle-Fuller-Newman model with a particle-size distribution</strong>.</p><p>The model is constructed from the standard PyBaMM DFN implementation:</p><pre><code class="language-python">pybamm.lithium_ion.DFN(...)
</code></pre><p>with the options associated with:</p><pre><code class="language-python">options["MP-DFN"]
</code></pre><p>A typical configuration used by the project is:</p><pre><code class="language-python">{
    "particle size": "distribution",
    "thermal": "lumped",
    "surface temperature": "lumped",
    "current collector": "uniform",
    "dimensionality": 0,
}
</code></pre><p>These options define the additional physical assumptions and spatial formulation applied to the base DFN model.</p><hr><h2>Particle-size distribution</h2><p>The defining modification of the MP-DFN configuration is:</p><pre><code class="language-python">"particle size": "distribution"
</code></pre><p>Instead of representing each electrode using a single characteristic particle radius, PyBaMM uses a particle-size distribution.</p><p>After loading the selected parameter set, the function augments it using:</p><pre><code class="language-python">pybamm.get_size_distribution_parameters(params)
</code></pre><p>This adds the parameters required by PyBaMM's particle-size-distribution formulation.</p><p>The resulting structure can be represented conceptually as:</p><pre><code class="language-text">PyBaMM parameter set
        |
        v
ParameterValues
        |
        v
get_size_distribution_parameters()
        |
        v
ParameterValues + PSD parameters
</code></pre><hr><h2>MP-DFN parameter set</h2><p>The base parameter set is loaded using:</p><pre><code class="language-python">params = pybamm.ParameterValues(param_set)
</code></pre><p>The value of <code inline="">param_set</code> is therefore expected to correspond to a parameter set available to PyBaMM.</p><p>Parameter sets used within the project include, for example:</p><pre><code class="language-text">Chen2020
ORegan2022
</code></pre><p>After loading the parameter values, the particle-size-distribution parameters are added before the model is used for simulation.</p><hr><h2>PSD parameter validation</h2><p>After augmenting the parameter set, the function explicitly verifies that the parameters required by the particle-size-distribution model exist.</p><p>The required entries are:</p><pre><code class="language-text">Negative area-weighted particle-size distribution [m-1]
Positive area-weighted particle-size distribution [m-1]

Negative minimum particle radius [m]
Negative maximum particle radius [m]

Positive minimum particle radius [m]
Positive maximum particle radius [m]
</code></pre><p>If any of these parameters are unavailable, the function raises:</p><pre><code class="language-python">KeyError
</code></pre><p>This prevents the simulation from continuing with an incomplete particle-size-distribution parameterization.</p><hr><h2>MP-DFN thermal configuration</h2><p>The default configuration uses:</p><pre><code class="language-python">"thermal": "lumped"
</code></pre><p>The lumped thermal model represents the cell using a spatially averaged temperature rather than resolving the complete temperature field.</p><p>The default configuration also specifies:</p><pre><code class="language-python">"surface temperature": "lumped"
</code></pre><p>for the treatment of the surface temperature.</p><p>These options can be replaced by explicitly supplying a different <code inline="">options</code> dictionary, provided that the selected combination is compatible with the PyBaMM model.</p><hr><h2>Current-collector configuration</h2><p>The default MP-DFN configuration uses:</p><pre><code class="language-python">"current collector": "uniform",
"dimensionality": 0,
</code></pre><p>The current collector is therefore represented using the spatially uniform zero-dimensional current-collector formulation.</p><hr><h1>MSMR</h1><p>The <code inline="">"MSMR"</code> option creates a <strong>Multi-Species Multi-Reaction</strong> electrochemical model using:</p><pre><code class="language-python">pybamm.lithium_ion.MSMR(...)
</code></pre><p>The model uses a different representation of electrode thermodynamics from the DFN parameterization and therefore has its own model configuration.</p><p>A typical options dictionary is:</p><pre><code class="language-python">{
    "number of MSMR reactions": ("6", "4"),
    "thermal": "lumped",
    "surface temperature": "lumped",
    "current collector": "uniform",
    "dimensionality": 0,
}
</code></pre><hr><h2>Number of MSMR reactions</h2><p>The number of reactions is obtained from:</p><pre><code class="language-python">options_dict["number of MSMR reactions"]
</code></pre><p>If it is not explicitly provided, the function uses:</p><pre><code class="language-python">("6", "4")
</code></pre><p>as the default.</p><p>The value is extracted before passing the remaining options to the PyBaMM model:</p><pre><code class="language-python">msmr_reactions = options_dict.pop(
    "number of MSMR reactions",
    ("6", "4"),
)
</code></pre><p>The MSMR model is then constructed using:</p><pre><code class="language-python">pybamm.lithium_ion.MSMR(
    {"number of MSMR reactions": msmr_reactions},
    options=options_dict,
)
</code></pre><hr><h2>MSMR parameter handling</h2><p>Parameter handling for MSMR is currently different from the MP-DFN implementation.</p><p>The active implementation assigns:</p><pre><code class="language-python">params = None
</code></pre><p>Therefore, <code inline="">generate_battery_model()</code> currently constructs the MSMR model but does not instantiate a corresponding <code inline="">pybamm.ParameterValues</code> object within this function.</p><p>This behaviour should be taken into account when using MSMR in the synthetic-data generation workflow.</p><hr><h1>Default model options</h1><p>If no options dictionary is supplied:</p><pre><code class="language-python">options is None
</code></pre><p><code inline="">generate_battery_model()</code> calls:</p><pre><code class="language-python">get_default_options_for_fidelity()
</code></pre><p>This function provides predefined configurations for the supported models.</p><hr><h2><code inline="">get_default_options_for_fidelity()</code></h2><pre><code class="language-python">get_default_options_for_fidelity()
</code></pre><h3>Purpose</h3><p>Return the default PyBaMM option dictionaries used for the supported electrochemical models.</p><h3>Inputs</h3><p>The function does not require any inputs.</p><h3>Output</h3><p>It returns a dictionary with one configuration for each supported model:</p><pre><code class="language-python">{
    "MP-DFN": {...},
    "MSMR": {...},
}
</code></pre><h3>Default MP-DFN configuration</h3><pre><code class="language-python">{
    "particle size": "distribution",
    "thermal": "lumped",
    "surface temperature": "lumped",
    "current collector": "uniform",
    "dimensionality": 0,
}
</code></pre><h3>Default MSMR configuration</h3><pre><code class="language-python">{
    "number of MSMR reactions": ("6", "4"),
    "thermal": "lumped",
    "surface temperature": "lumped",
    "current collector": "uniform",
    "dimensionality": 0,
}
</code></pre><h3>Use</h3><p>The predefined configuration can be used by passing:</p><pre><code class="language-python">options=None
</code></pre><p>For example:</p><pre><code class="language-python">model, params = generate_battery_model(
    model_type="MP-DFN",
    param_set="Chen2020",
    options=None,
)
</code></pre><p>Alternatively, the execution script can provide an explicit options dictionary.</p><hr><h1>Error handling</h1><p>The function performs several checks before returning the model.</p><h2>Missing model configuration</h2><p>If the requested model does not exist in the supplied options dictionary:</p><pre><code class="language-python">if model_type not in options:
</code></pre><p>a:</p><pre><code class="language-python">ValueError
</code></pre><p>is raised.</p><p>This prevents a model from being generated without a corresponding configuration.</p><hr><h2>Unsupported model type</h2><p>The current implementation accepts:</p><pre><code class="language-text">MP-DFN
MSMR
</code></pre><p>If another value is supplied as <code inline="">model_type</code>, the function raises:</p><pre><code class="language-python">ValueError
</code></pre><p>The model type must therefore be implemented explicitly inside <code inline="">generate_battery_model()</code> before it can be selected through the simulation configuration.</p><hr><h2>Missing particle-size-distribution parameters</h2><p>For MP-DFN, the augmented parameter set is checked for all required PSD parameters.</p><p>If one or more parameters are missing:</p><pre><code class="language-python">KeyError
</code></pre><p>is raised before the simulation is created.</p><hr><h1>Model selection in the synthetic-data workflow</h1><p>The battery model is selected in the synthetic-data generation script through configuration variables such as:</p><pre><code class="language-python">model_type = "MP-DFN"
param_set = "Chen2020"
</code></pre><p>and a model-specific options dictionary:</p><pre><code class="language-python">model_options = {
    "MP-DFN": {
        ...
    },
    "MSMR": {
        ...
    },
}
</code></pre><p>These values are passed directly to:</p><pre><code class="language-python">model, params = generate_battery_model(
    model_type=model_type,
    param_set=param_set,
    options=model_options,
)
</code></pre><p>This separates the <strong>selection of the simulation configuration</strong> from the <strong>implementation of the model construction</strong>.</p><pre><code class="language-text">Synthetic-data generation script
        |
        | model_type
        | param_set
        | model_options
        v
generate_battery_model()
        |
        +--&gt; model
        |
        +--&gt; params
        |
        v
PyBaMM simulation
</code></pre><hr><h1>Relationship with the comparison framework</h1><p>The electrochemical models described on this page are used to create the controlled reference datasets consumed by the comparison framework.</p><p>They should not be confused with the models being parameterized.</p><p>For example:</p><pre><code class="language-text">MP-DFN
Reference electrochemical model
        |
        v
Synthetic voltage/current data
        |
        v
Parameter-estimation method
        |
        v
Thevenin 1RC
Estimated model
</code></pre><p>The reference and estimated models can therefore have different mathematical structures.</p><p>This separation allows parameter-estimation methods for reduced-order models, such as ECMs, to be assessed against synthetic measurements generated from higher-fidelity electrochemical models.</p></body></html><!--EndFragment-->
</body>
</html>
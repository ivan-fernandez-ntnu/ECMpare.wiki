<html>
<body>
<!--StartFragment--><html><head></head><body><p>The page below is based on the current <code inline="">src/main.py</code> workflow, while intentionally excluding the future functionality you mentioned.</p><h1>Framework Architecture</h1><p>The comparison framework is structured as a sequence of independent stages that transform synthetic battery data into estimated model parameters and then evaluate the resulting model under selected test conditions.</p><p>The main workflow is coordinated by:</p><pre><code class="language-text">src/main.py</code></pre><p>Its role is primarily orchestration: configuration is defined at the beginning of the script, while the implementation of data transformations, estimation methods, model construction, simulation, and result processing is delegated to functions in the corresponding modules.</p><hr><h2>Overall workflow</h2><p>The main comparison process can be represented as:</p><pre><code class="language-text">Synthetic reference data
        │
        ▼
Study-case generation
        │
        ▼
Data-to-method adapter
        │
        ▼
Parameter-estimation method
        │
        ▼
Method-to-model adapter
        │
        ▼
Parameterized model
        │
        ▼
Evaluation protocol
        │
        ▼
Model simulation
        │
        ▼
Reference comparison
        │
        ▼
Metrics, parameter plots and results</code></pre><p>The architecture deliberately separates these stages so that different datasets, estimation methods, ECM structures, and evaluation protocols can be combined without requiring each component to use the same internal data representation.</p><hr><h2>Main configuration</h2><p>Before executing the comparison, <code inline="">main.py</code> defines the configuration of the experiment.</p><p>The configuration can be divided into four main groups.</p><h3>Reference data configuration</h3><p>This identifies the synthetic dataset used for parameter estimation.</p><p>Typical configuration variables include:</p><pre><code class="language-python">data_model_type
param_set
test_protocol
solver_name
max_time_step
initial_cell_temp_k
output_vars</code></pre><p>These variables identify how the synthetic reference dataset was originally generated.</p><p>For example, <code inline="">data_model_type</code> identifies the electrochemical model used as the reference system, while <code inline="">param_set</code> identifies the PyBaMM parameter set.</p><p>The framework does not regenerate the reference dataset during the comparison workflow. Instead, it loads previously generated data from:</p><pre><code class="language-text">hack/model/output/</code></pre><hr><h3>Study-case configuration</h3><p>The study cases define modifications applied to the original synthetic data before parameter estimation.</p><p>They are selected through:</p><pre><code class="language-python">study_case_list</code></pre><p>The current framework includes:</p>
Study case | Description
-- | --
sc-0 | Original synthetic data
sc-1 | Measurement error
sc-2 | SOC error
sc-3 | OCV error
sc-4 | Combined error

<hr><h2>Design objective</h2><p>The architecture is intended to make a comparison case configurable as a combination of:</p><pre><code class="language-text">Reference dataset
       ×
Study case
       ×
Estimation method
       ×
Model structure
       ×
Evaluation protocol</code></pre><p>Each component has a defined role and is connected through explicit interfaces.</p><p>This modular structure allows new methods and models to be introduced with limited changes to the rest of the workflow and, more importantly, ensures that different parameter-estimation approaches can be compared using the same reference data, study cases, and evaluation procedure.</p></body></html><!--EndFragment-->
</body>
</html>
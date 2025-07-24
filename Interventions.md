# Interventions Module

MIGHTI supports a modular intervention system built on top of the base capabilities provided by [StarSim](https://github.com/starsimhub/starsim) and [STI-Sim](https://github.com/starsimhub/stisim). These core frameworks already include common intervention types such as:

- **Testing** (e.g., HIV testing via `sti.HIVTest`)
- **Treatment** (e.g., ART via `sti.ART`, lifestyle or pharmacological care)
- **Prevention** (e.g., PrEP, VMMC)

We extend this by integrating disease-specific interventions as well as interventions for **social determinants of health (SDoH)**.

---

## Disease-Specific Interventions

Each disease class (e.g., `Type2Diabetes`, `AlcoholUseDisorder`) can include its own intervention logic. This allows interventions to:

- **Target affected individuals** (e.g., all with diabetes)
- **Modulate condition-specific outcomes** (e.g., reduce `rel_death` for treated individuals)
- **Enable flexible design** (e.g., coverage probability, eligibility functions)

### Example: Type 2 Diabetes (T2D)

```python
from mighti.diseases.type2diabetes import ReduceMortalityTx

t2d_treatment = ReduceMortalityTx(
    label='T2D Mortality Reduction',
    product=ss.Tx(df=tx_df),
    prob=1.0,
    rel_death_reduction=0.5,
    eligibility=lambda sim: sim.diseases.type2diabetes.affected.uids
)




<html>
<head>

</head>
<body>

<p class="p1">Yes! Here’s the <span class="s1"><b>Interventions Module</b></span> page in pure Markdown, ready to copy and paste directly into your wiki:</p>


<pre><code># 🩺 Interventions Module

MIGHTI supports a modular intervention system built on top of the base capabilities provided by [StarSim](https://github.com/starsimhub/starsim) and [STI-Sim](https://github.com/starsimhub/stisim). These core frameworks already include common intervention types such as:

- **Testing** (e.g., HIV testing via `sti.HIVTest`)
- **Treatment** (e.g., ART via `sti.ART`, lifestyle or pharmacological care)
- **Prevention** (e.g., PrEP, VMMC)

We extend this by integrating disease-specific interventions as well as interventions for **social determinants of health (SDoH)**.

---

## 🔬 Disease-Specific Interventions

Each disease class (e.g., `Type2Diabetes`, `AlcoholUseDisorder`) can include its own intervention logic. This allows interventions to:

- **Target affected individuals** (e.g., all with diabetes)
- **Modulate condition-specific outcomes** (e.g., reduce `rel_death` for treated individuals)
- **Enable flexible design** (e.g., coverage probability, eligibility functions)

### Example: Type 2 Diabetes (T2D)

```python
from mighti.diseases.type2diabetes import ReduceMortalityTx

t2d_treatment = ReduceMortalityTx(
    label=&#39;T2D Mortality Reduction&#39;,
    product=ss.Tx(df=tx_df),
    prob=1.0,
    rel_death_reduction=0.5,
    eligibility=lambda sim: sim.diseases.type2diabetes.affected.uids
)</code></pre>


<p class="p1">This intervention reduces the relative mortality for individuals with T2D who receive treatment, using a Starsim <span class="s1">Tx</span> product class.</p>
<p class="p2"><span class="s2"><hr></span></p>
<p class="p2"><span class="s2"><h2><b>🏠 SDoH Interventions (in<span class="Apple-converted-space"> </span></b></h2><h2><b>interventions.py</b></h2><h2><b>)</b></h2></span></p>
<p class="p3"><br></p>
<p class="p1">The file <span class="s1">mighti/interventions.py</span> is used to define interventions that act on <span class="s3"><b>social determinants of health</b></span>, including:</p>
<p class="p2"><span class="s2"><ul><li>
<p class="p1">Housing stability</p>
</li><li>
<p class="p1">Income or education uplift</p>
</li><li>
<p class="p1">Food or transportation support</p>
</li></ul></span></p>
<p class="p3"><br></p>
<p class="p1">These can modify:</p>
<p class="p2"><span class="s2"><ul><li>
<p class="p1">Eligibility for health interventions</p>
</li><li>
<p class="p1">Disease acquisition or progression probabilities</p>
</li><li>
<p class="p1">Adherence disruptors (via CASM module)</p>
</li></ul></span></p>
<p class="p3"><br></p>
<p class="p1">This design allows users to explore structural interventions and their downstream health effects.</p>
<p class="p2"><span class="s2"><hr></span></p>
<p class="p2"><span class="s2"><h2><b>🔧 Configuring Interventions in Simulations</b></h2></span></p>

Interventions are passed into the simulation as a list:

``
interventions = [
    sti.HIVTest(test_prob_data=...),
    sti.ART(coverage_data=...),
    t2d_treatment,
    sdoh_intervention  # e.g., Housing or Income support
]
``


They can be:
- Combined across diseases
- Stratified by year or population subgroup
- Turned on/off for scenario comparisons



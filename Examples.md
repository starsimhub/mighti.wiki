This page provides end-to-end examples of how to run simulations in MIGHTI using realistic input files and visualize key outputs such as prevalence and life expectancy.

---

## Getting Started

Make sure you've prepared all required input files as described in the [Parameter Preparation](https://github.com/starsimhub/mighti/wiki/Parameter-Preparation) page.

Typical inputs include:

- `eswatini_parameters.csv` — Disease parameters  
- `eswatini_prevalence.csv` — Target prevalence for calibration or initial conditions  
- `eswatini_age_distribution.csv` — Demographic data  
- `eswatini_mortality_rates.csv` — Mortality input  

---

## Running a Simulation

To run a basic simulation:

```python
# mighti_main.py (simplified)
import mighti as mi
sim = mi.prepare_data_for_year(
    year=2020,
    pop_size=50000,
    location='Eswatini',
    prevalence_file='data/eswatini_prevalence.csv',
    parameter_file='data/eswatini_parameters.csv',
    life_table_file='data/eswatini_life_tables.csv',
    pop_file='data/eswatini_population.csv',
)

sim.run()
```

This will initialize the population, assign health conditions, and simulate disease dynamics and interventions across the defined time horizon.

---

## Output Examples

After simulation, you can analyze:

1. Life Expectancy

```python
from mighti.life_expectancy import estimate_life_expectancy
le_df = estimate_life_expectancy(sim)
```

This returns a dataframe with life expectancy by sex and year.


2. Prevalence and Mortality

```python
from mighti.prevalence_analyzer import get_prevalence_df
df = get_prevalence_df(sim, condition='Type2Diabetes', by_sex=True)
```

This shows the modeled prevalence over time. Use this to compare against empirical data.

---

3. Plotting Results

```python
from mighti.plot_functions import plot_life_expectancy
plot_life_expectancy(sim)
```

This will generate a simple plot of life expectancy over time by sex and scenario.

---

Sample Use Cases
* Estimate health impact of interventions like ART, T2D treatment, or SDoH-targeting programs
* Compare scenarios with and without adherence disruption
* Validate fit to observed prevalence after calibration

 
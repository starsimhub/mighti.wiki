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
    sim = ss.Sim(
        n_agents=10_000,
        networks= [ss.MaternalNet(), sti.StructuredSexual()],
        start=2000,
        stop=2020,
        people=ss.People(n_agents, age_data=pd.read_csv(csv_path_age)),
        demographics=[ss.Pregnancy(pars=fertility_rate),  ss.Deaths(death_rates)],
        analyzers=[deaths_analyzer, survivorship_analyzer, prevalence_analyzer, death_cause_analyzer],
        diseases=['HIV','Type2Diabetes'],
        connectors=[mi.NCDHIVConnector(ncd_hiv_rel_sus)],
        interventions = [hiv_test, art, vmmc, prep, t2d_tx],
        copy_inputs=False,
        label='With Interventions'
    )

sim.run()
```

This will initialize the population, assign health conditions, and simulate disease dynamics and interventions across the defined time horizon.

---

## Output Examples

After running a simulation, you can analyze the results using the following methods:

1. Mortality

```python
from mighti.life_expectancy import calculate_mortality_rates
mx_df = calculate_mortality_rates(sim, deaths_module, endyear)
```

This returns a DataFrame with age- and sex-specific mortality rates for the specified year.


2. Life Expectancy

```python
from mighti.life_expectancy import calculate_life_table_from_mx
le_df = calculate_life_table_from_mx(sim, df_mx_male, df_mx_female)
```

This generates a life table and estimates life expectancy by sex for the given year.


3. Plotting Results

```python
from mighti.plot_functions import plot_mean_prevalence_plhiv
plot_mean_prevalence_plhiv(sim, prevalence_analyzer, 'Type2Diabetes')
```

This produces a plot of Type 2 Diabetes prevalence over time, stratified by sex and HIV status (with and without HIV).

---

Sample Use Cases
* Estimate health impact of interventions like ART, T2D treatment, or SDoH-targeting programs
* Compare scenarios with and without adherence disruption
* Validate fit to observed prevalence after calibration

 
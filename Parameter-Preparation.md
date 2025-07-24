## Purpose

This guide describes how to prepare disease-specific parameters and demographic input files for use with the **MIGHTI** simulation framework. These inputs are required to simulate population health dynamics, disease interactions, and intervention outcomes.

### This guide covers:

- Estimating `p_death`: annual conditional probability of death
- Calculating `dur_condition`: average disease duration in years
- Defining required parameter fields for each disease
- Preparing demographic files used in the simulation

---

## 1. Estimating `p_death`

**Definition:** Annual probability that a person with the disease will die from it (untreated).

**Formula:**

```
deaths = (deaths_per_100k × population) / 100,000
cases = prevalence × population
p_death = deaths / cases
```

**Example:**

- Death rate: 39.25 per 100,000  
- Prevalence: 0.0174  
- Population: 1,041,000  
- ➜ `p_death = 0.0226`

---

## 2. Estimating `dur_condition`

**Definition:** Average number of years an individual lives with the disease.

**Formula:**

```
dur_condition = prevalence / incidence
```

**Example:**

- Prevalence: 0.0174  
- Incidence: 0.00116  
- ➜ `dur_condition = 15.0 years`

---

## 3. Required Parameter Fields

These must be included in the disease parameter CSV (e.g., `eswatini_parameters.csv`):

| Field                  | Description                                               |
|------------------------|-----------------------------------------------------------|
| `p_death`              | Conditional probability of death without intervention     |
| `dur_condition`        | Mean duration of condition in years                       |
| `rel_sus`              | Relative susceptibility when co-occurring with HIV        |
| `remission_rate`       | Annual remission probability                              |
| `max_disease_duration` | Upper limit on disease duration (for remitting diseases)  |
| `affected_sex`         | `"male"`, `"female"`, or `"both"`                         |
| `disease_class`        | One of: `RemittingDisease`, `ChronicDisease`, `AcuteDisease`, or `GenericSIS` |

---

## 4. Initial Prevalence

- MIGHTI initializes prevalence using **age-sex-dependent functions**.
- Do **not** include `init_prev` in the parameter CSV.
- If no such function is available, hard-code a fixed value in the disease module using `ss.bernoulli()` or other Starsim distributions.

---

## 5. Demographic Input Files

Three core demographic files are required for each region in `mighti/data/`.

### 5.1 Fertility Rates — `{{region}}_asfr.csv`

Used by the `Pregnancy` module.

**Columns:**

| Column     | Description                             |
|------------|-----------------------------------------|
| `Time`     | Calendar year                           |
| `AgeGrp`   | Age in years (15–49)                    |
| `ASFR`     | Age-specific fertility rate (per 1000)  |

**Example:**
```csv
Time,AgeGrp,ASFR
1990,15,59.629
1990,16,103.224
...
```

---

### 5.2 Mortality Rates — `{{region}}_mortality_rates.csv`

Used to create life tables and simulate background mortality.

**Columns:**

| Column         | Description                          |
|----------------|--------------------------------------|
| `AgeGrpStart`  | Lower bound of age group             |
| `Sex`          | "Male" or "Female"                   |
| `Time`         | Calendar year                        |
| `mx`           | Annual mortality rate for that group |

**Example:**
```csv
AgeGrpStart,Sex,Time,mx
0,Female,2007,0.0571
0,Male,2007,0.0697
1,Female,2007,0.0095
...
```

---
### 5.3 Age Distribution — `{{region}}_age_distribution_{{year}}.csv`

Used to initialize population structure in the start year.

**Columns:**

| Column  | Description                                         |
|---------|-----------------------------------------------------|
| `age`   | Exact age in years (e.g., 0–100)                    |
| `value` | Proportion of the total population at that age      |

**Example:**
```csv
age,value
0,0.0329
1,0.0312
2,0.0303
...
```

**Note:** Values should sum to 1. The filename must include the starting year.

---


## 6. Estimating Incidence via Calibration

- MIGHTI does **not** require an `incidence` column.
- Instead, the acquisition probability (`p_acquire`) is inferred by calibrating the model to match observed prevalence data.
- Use a calibration script (e.g., `calibration_diseases.py`) to estimate `p_acquire`.

Then, update the disease module:

```python
self.pars.p_acquire = 0.018  # Example best-fit value
```

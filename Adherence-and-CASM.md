# Adherence and CASM Module

## What is CASM?

CASM stands for **Conditions Affecting Self-Management**. These are health or behavioral conditions that make it harder for people to stick to treatments like:

- HIV medication (ART, PrEP)
- Chronic disease care (e.g., diabetes, hypertension)

In MIGHTI, we model **how these conditions reduce adherence** and **how treating them can improve health outcomes**.

---

## What Conditions Are Included?

The following seven CASM conditions are modeled:

- **Depression**
- **Alcohol use disorder**
- **Anxiety**
- **Chronic pain**
- **Tobacco use disorder**
- **Opioid use disorder**
- **Stimulant use disorder**

Each condition increases the chance that a person will miss or stop treatment.

---

## How It Works in the Model

### Step 1: Profile Each Person

Each simulated person is checked to see which of the 7 CASM conditions they have. For example:

```
[alcohol, depression, anxiety, pain, tobacco, opioid, stimulant] = [1, 0, 1, 0, 0, 1, 0]
```

This gives them a **CASM profile** like `1010010`.

There are 128 possible combinations (2⁷ profiles).

---

### Step 2: Assign Adherence Probability

Each profile has an associated **adherence level** (a number between 0 and 1). For example:

| CASM Profile | Adherence Probability |
|--------------|------------------------|
| 0000000      | 1.00 (perfect adherence) |
| 0000001      | 0.77 |
| 1000000      | 0.78 |
| ...          | ... |

This table is stored as a CSV file and loaded by the simulation.

---

### Step 3: Adjust Interventions

The model reduces the effectiveness of treatments (e.g., ART) for people with lower adherence.

```python
intervention.rel_effect[uid] *= adherence
```

This ensures that simulated outcomes reflect real-world challenges.

## Treating CASM Conditions

Treating a CASM condition can improve adherence.

For example:
- If a person with depression receives successful treatment,
- Their adherence to HIV care or diabetes care might increase (spillover effect).

This is modeled through a **secondary connector** that:
- Detects treated CASM conditions
- Improves adherence to other interventions
- Optionally reduces other CASM conditions

---

## Where Do the Numbers Come From?

We use data from published studies, such as **Lancet HIV 2024**, to define how much each condition affects adherence. For example:

| Condition               | Odds Ratio (Lower Adherence) |
|-------------------------|------------------------------|
| Depression              | 2.21 |
| Alcohol use             | 1.41 |
| Anxiety                 | 2.04 |
| Chronic pain            | 1.34 |
| Tobacco use             | 1.18 |
| Opioid use              | 1.18 |
| Stimulant use           | 1.81 |

Odds ratios are converted into adherence probabilities and used to build the lookup table.

---

## Input Files

- **Odds Ratios Table:**  
  Google Sheet with each condition’s odds ratio  
  ➜ [View Odds Ratios Sheet](https://docs.google.com/spreadsheets/d/1nhCE-kVpYoVXi705__AQGhRar_unzrEFdBWP-2ESqPE/edit#gid=0)

- **Adherence Matrix CSV:**  
  Generated with a shared Google Colab notebook  
  ➜ [View Notebook](https://colab.research.google.com/drive/1KzId66a_C74JTbTv0VD5_ALy0i0C8EIg?usp=sharing)

---

## Summary

The CASM module helps MIGHTI simulate **realistic barriers to care** by:
- Assigning lower adherence to people with challenging conditions
- Allowing interventions to improve those conditions
- Capturing spillover effects where better mental health improves physical health

It brings us closer to modeling the **true complexity of human health behavior**.
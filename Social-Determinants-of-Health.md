# Social Determinants of Health (SDoH) in MIGHTI

MIGHTI includes flexible modules for simulating **social determinants of health (SDoH)** that affect disease risk, intervention access, and adherence outcomes. These modules capture individual-level social and structural conditions such as housing instability, education level, income, and trauma exposure.

SDoH are modeled as modular components that can be toggled, extended, and integrated into interactions with health conditions, interventions, and adherence disruptors.

---

## Core SDoH Modules

| Module | Description | Example Subclasses |
|--------|-------------|---------------------|
| `NeighbourhoodSituation` | Physical and environmental conditions such as housing, walkability, and public infrastructure | `Housing`, `Transportation`, `Park`, `Walkability` |
| `SocialContext` | Social dynamics including trauma, community ties, and justice system exposure | `ViolenceExposure_Trauma`, `SupportSystem`, `CommunityEngage`, `PolicingJustice` |
| `EducationSituation` | Educational attainment and literacy, which affect health literacy and access to care | `EarlyChildhoodEducation`, `Literacy`, `EducationStatus` |
| `EconomicSituation` | Income, employment, and financial stability | `Income`, `Employment` |
| `HealthCareSystem` | Access to health services, insurance coverage, and cultural/language appropriateness | `HealthCareAvailability`, `Language_Culture_Appropriate`, `HealthCareAccess_Insurance` |

Each module can define one or more `starsim.State` flags (e.g., `low_income`, `housing_unstable`) and update them dynamically over time through a `step()` method.

---

## Example Implementation: Housing Stability

```python
class NeighbourhoodSituation(ss.Module):
    """Models unstable housing as a binary state influenced by employment."""

    def __init__(self, prob=0.3):
        super().__init__()
        self.name = 'neighbourhood_situation'
        self.prob = prob
        self.housing_unstable = ss.State(name='housing_unstable', label='Unstable Housing')

    def step(self):
        ppl = self.sim.people
        if hasattr(ppl, 'employed'):
            employed = ppl.employed
            at_risk = self.housing_unstable & employed
            to_stabilize = at_risk[np.random.rand(len(at_risk)) < 0.3]
            self.housing_unstable[to_stabilize] = False
```

# Social Determinants of Health (SDoH) in MIGHTI

MIGHTI includes flexible modules for simulating **social determinants of health (SDoH)** that affect disease risk, intervention access, and adherence outcomes. These modules capture individual-level social and structural conditions such as housing instability, education level, income, and trauma exposure.

SDoH are modeled as modular components that can be toggled, extended, and integrated into interactions with health conditions, interventions, and adherence disruptors.

---

## Core SDoH Modules

| Module | Description | Example Subclasses |
|--------|-------------|---------------------|
| `NeighbourhoodSituation` | Physical and environmental conditions such as housing, walkability, and public infrastructure | `Housing`, `Transportation`, `Park`, `Walkability` |
| `SocialContext` | Social dynamics including trauma, community ties, and justice system exposure | `ViolenceExposure_Trauma`, `SupportSystem`, `CommunityEngage`, `PolicingJustice` |
| `EducationSituation` | Educational attainment and literacy, which affect health literacy and access to care | `EarlyChildhoodEducation`, `Literacy`, `EducationStatus` |
| `EconomicSituation` | Income, employment, and financial stability | `Income`, `Employment` |
| `HealthCareSystem` | Access to health services, insurance coverage, and cultural/language appropriateness | `HealthCareAvailability`, `Language_Culture_Appropriate`, `HealthCareAccess_Insurance` |

Each module can define one or more `starsim.State` flags (e.g., `low_income`, `housing_unstable`) and update them dynamically over time through a `step()` method.

---

## Example Implementation: Housing Stability

```python
class NeighbourhoodSituation(ss.Module):
    &quot;&quot;&quot;Models unstable housing as a binary state influenced by employment.&quot;&quot;&quot;

    def __init__(self, prob=0.3):
        super().__init__()
        self.name = &#39;neighbourhood_situation&#39;
        self.prob = prob
        self.housing_unstable = ss.State(name=&#39;housing_unstable&#39;, label=&#39;Unstable Housing&#39;)

    def step(self):
        ppl = self.sim.people
        if hasattr(ppl, &#39;employed&#39;):
            employed = ppl.employed
            at_risk = self.housing_unstable &amp; employed
            to_stabilize = at_risk[np.random.rand(len(at_risk)) &lt; 0.3]
            self.housing_unstable[to_stabilize] = False</code></pre>
```

Future extensions may define similar logic for Transportation, Walkability, and Park access.

## How SDoH Are Used in MIGHTI
SDoH modules influence multiple aspects of simulation logic:
* Intervention Eligibility: Individuals with low_income or low_education may have reduced access or coverage.
* Adherence Disruption: CASM-based adherence can be compounded by SDoH factors (e.g., unstable housing, trauma).
* Health Disparities: SDoH can modify acquisition and mortality probabilities (rel_acquire, rel_death) for health conditions.
* Intervention Targeting: Policies can be applied to improve SDoH directly (e.g., a housing support intervention).

## Planned Subclass Extensions
Subclass | Associated Outcomes
-- | --
EarlyChildhoodEducation | Long-term improvements in health literacy and prevention behavior
ViolenceExposure_Trauma | Increases risk of depression, PTSD, and adherence barriers
SupportSystem | Buffers the effect of CASM conditions on treatment success
Walkability | Affects obesity, cardiovascular health, and physical activity
Language_Culture_Appropriate | Modulates access to culturally responsive healthcare

Each subclass may inherit from a core SDoH module and define its own states and update logic.

⸻

## Customization

All SDoH modules are designed to be extensible. You can:
* Define new binary states (e.g., insured, trauma_exposed)
* Modify step() methods to simulate transitions over time
* Connect them to interventions (e.g., housing-first policy)
* Use them in eligibility or adherence logic

⸻

Want to add your own SDoH module? Simply create a new subclass inheriting from ss.Module or ss.Connector, and register any new State variables in __init__().


For example:

```python
class MyCustomSDoH(ss.Module):
    def __init__(self):
        super().__init__()
        self.my_state = ss.State(name='my_state')

    def step(self):
        # Logic to update self.my_state
        pass
```


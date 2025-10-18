MIGHTI includes flexible modules for simulating **social determinants of health (SDoH)** that affect disease risk, intervention access, and adherence outcomes. These modules represent individual-level social and structural conditions such as housing instability, educational attainment, income, and community violence exposure.

SDoH are modeled as modular components that can be toggled, extended, and integrated into interactions with health conditions, interventions, and adherence disruptors.

---

## Core SDoH Modules

| Module | Description | Example Subclasses |
|--------|-------------|---------------------|
| `NeighbourhoodSituation` | Physical and environmental conditions such as housing, walkability, and public infrastructure | `Housing`, `Transportation`, `Park`, `Walkability` |
| `SocialContext` | Social dynamics including trauma, community ties, and justice system exposure | `ViolenceExposure_Trauma`, `SupportSystem`, `CommunityEngage`, `PolicingJustice` |
| `EducationSituation` | Educational attainment and literacy — higher levels are associated with better health outcomes and access to resources” | `EarlyChildhoodEducation`, `Literacy`, `EducationStatus` |
| `EconomicSituation` | Income, employment, and financial stability | `Income`, `Employment` |
| `HealthCareSystem` | Access to health services, insurance coverage, and cultural/language appropriateness | `HealthCareAvailability`, `Language_Culture_Appropriate`, `HealthCareAccess_Insurance` |

These state variables are created using `ss.BoolArr` and are available as `sim.people.neighbourhood_situation`, etc., without requiring the module to define them.


---

## Inheritance at Birth

MIGHTI supports automatic inheritance of SDoH states from mother to child via the MaternalNet in StarSim. Inheritance can be:
* **Complete** (e.g., all newborns match the mother’s state), or
* **Probabilistic** (e.g., 90% inherit, 10% randomized), allowing for flexible modeling of intergenerational transmission.

## How SDoH Are Used in MIGHTI

SDoH modules influence multiple aspects of simulation logic:
* Intervention Eligibility: Individuals with low_income or low_education may have reduced access or coverage.
* Adherence Disruption: CASM-based adherence can be compounded by SDoH factors (e.g., unstable housing, trauma).
* Health Disparities: SDoH can modify acquisition and mortality probabilities (rel_acquire, rel_death) for health conditions.
* Intervention Targeting: Policies can be applied to improve SDoH directly (e.g., a housing support intervention).

Note: Many SDoH-health relationships are bidirectional. For example, poor health may also lead to lower income or hinder educational attainment. MIGHTI currently treats these as unidirectional effects, but future versions may extend support for feedback loops.


## Customization and Extension

All SDoH modules are designed to be extensible. You can:
* Define new binary states (e.g., insured, trauma_exposed)
* Modify step() methods to simulate transitions over time
* Connect them to interventions (e.g., housing-first policy)
* Use them in eligibility or adherence logic


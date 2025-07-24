Interactions Module

MIGHTI allows structured interactions between multiple health conditions. These interactions can affect susceptibility, mortality, and other health outcomes, and are defined explicitly in connector modules.

Types of Interactions
1. HIV → Health Conditions (HCs)
* HIV increases susceptibility to certain conditions (e.g., tuberculosis, cervical cancer).
* Specified using rel_sus in the parameter file.
2. HC → HC
* E.g., Obesity increases risk of Type 2 Diabetes.
* E.g., Depression increases risk of Alcohol Use Disorder.

Implementation

Interactions are implemented via Starsim’s connector architecture.
* NCDHIVConnector: Modulates susceptibility for people living with HIV.
* DiseaseInteractionConnector: Handles other binary-to-binary disease interactions.

Input Format

Interactions are read from CSV files, with the following structure:

condition1,condition2,mechanism,value
obesity,type2diabetes,sus,1.8
depression,alcoholusedisorder,sus,1.6

* condition1: Source condition
* condition2: Target condition
* mechanism: Currently supports sus (susceptibility)
* value: Relative risk multiplier

How to Use
* Define interaction CSV in data/rel_sus.csv or another filepath
* Load into the simulation via:

interaction_df = pd.read_csv("mighti/data/rel_sus.csv")
connectors = mi.create_connectors(interaction_df)


* Add connectors=connectors in your ss.Sim() arguments

Example

If HIV increases the risk of cardiovascular disease by a factor of 2.1, then in eswatini_parameters.csv:

condition,rel_sus
cardiovasculardisease,2.1

And in your code:

ncd_hiv_rel_sus = df.set_index('condition')['rel_sus'].to_dict()
ncd_hiv_connector = mi.NCDHIVConnector(ncd_hiv_rel_sus)
interactions = [ncd_hiv_connector]

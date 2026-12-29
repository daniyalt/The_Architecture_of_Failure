# The_Architecture_of_Failure
Computational research accompanying an IAPEX 2027 paper, investigating residential spatial configurations, functional robustness and household adaptation under environmental and infrastructural disturbances.

# The Architecture of Failure
### What a Home Retains When Conditions Fail

**IAPEX 2027 | Computational Research Repository**

## Overview

This repository accompanies the research paper *The Architecture of Failure: What a Home Retains When Conditions Fail*, submitted to IAPEX 2027.

The study investigates how residential spatial configurations influence the retention of everyday domestic activities during environmental and infrastructural disturbances.

Rather than evaluating a dwelling solely by the spaces it provides under normal conditions, the research examines what functionality remains when parts of the dwelling become unavailable or compromised.

## Research Question

How much of a household's domestic functionality can be retained when environmental or infrastructural conditions disrupt the use of its spaces?

## Methodology

The dwelling is represented through interconnected spatial graphs:

- **Physical access:** Represents movement and accessibility between spaces.
- **Environmental exchange:** Represents potential environmental relationships between spaces and exterior exposures.

Spatial configurations are generated while maintaining a constant residential programme. Each configuration is evaluated against a set of disturbance scenarios.

The model records:

- Retention of domestic activities.
- Relocation and rescheduling requirements.
- Additional access and circulation demands.
- Occupancy beyond reference capacity.
- Compromised environmental conditions.
- Privacy and spatial conflicts.

## Disturbance Scenarios

The experiments investigate:

- Heat exposure.
- Power outages.
- Heavy rainfall.
- Localised water interruptions.
- Compound disturbances.

## Computational Approach

The research uses graph-based modelling and computational experiments to examine relationships between spatial configuration, environmental conditions and domestic activity.

**Tools and technologies:**
- Python
- NetworkX
- Pandas
- Google Colab

## Experimental Scope and Limitations

The experiments operate through explicitly defined spatial, environmental and activity-based assumptions.

Environmental exposure profiles are simplified ordinal representations used to test model sensitivity. They do not constitute measured climatic conditions or validated predictions of indoor thermal performance.

Similarly, potential ventilation paths represent opportunities for environmental exchange rather than simulated airflow.

The findings describe the behaviour of the computational model under its stated assumptions and should not be interpreted as measured household outcomes.

## Repository Contents

The repository contains the computational notebooks, experimental outputs, analysis files and supporting visualisations associated with the research.

Refer to the individual notebooks and accompanying documentation for details of each experiment.

## Reproducibility

The experiments are developed in Google Colab.

To explore the computational work:

1. Open the relevant `.ipynb` notebook in Google Colab.
2. Review the methodology and parameter definitions.
3. Upload or mount the required input files.
4. Execute the notebook sequentially.
5. Review the generated tables, datasets and visualisations.

Results may depend on the parameter settings and assumptions specified within each notebook.

## Research Context

**Paper:** The Architecture of Failure: What a Home Retains When Conditions Fail  
**Conference:** IAPEX 2027  
**Research Area:** Computational Design, Spatial Configuration, Residential Resilience

---

*This repository documents the computational methods and experimental work supporting the research. It is intended for academic scrutiny, methodological transparency and further experimentation.*

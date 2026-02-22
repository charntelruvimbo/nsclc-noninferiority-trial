# Phase III Non-Inferiority Clinical Trial Simulation (Metastatic NSCLC)

## Project Overview

This project develops and evaluates the statistical design of a Phase III randomized non-inferiority clinical trial for metastatic non-small-cell lung cancer (NSCLC).

The objective is to determine whether a lower-cost PD-1 inhibitor can preserve the survival benefit of pembrolizumab while improving treatment accessibility.

The trial design is calibrated using published survival outcomes from the KEYNOTE-024 study.

---

## Statistical Framework

- Primary endpoint: Overall Survival (OS)
- Model: Cox Proportional Hazards
- Non-inferiority margin: Hazard Ratio (HR) < 1.2
- One-sided α = 0.05
- Administrative censoring at 60 months

Survival times were simulated under an exponential model calibrated to the reported median OS (26.3 months) from KEYNOTE-024.

---

## Simulation-Based Power Analysis

A Monte Carlo simulation (5,000 replications) was conducted to:

- Evaluate the non-inferiority decision rule
- Quantify sampling variability in hazard ratio estimates
- Determine the minimum sample size required to achieve 90% power

Power was estimated empirically as the proportion of simulated trials rejecting the non-inferiority null hypothesis.

---

## Key Results

- Required sample size: **650 participants per arm (1,300 total)**
- Estimated empirical power: **≈ 0.90**
- Design balances statistical rigor and enrollment feasibility

---

## Technical Skills Demonstrated

- Survival analysis
- Cox proportional hazards modeling
- Hazard ratio interpretation
- Monte Carlo simulation
- Simulation-based power calculation
- Clinical trial design principles
- R programming

## Files Included

- `NSCLC_NonInferiority_Report.Rmd` - Full analytical report
- `NSCLC_NonInferiority_Report.html` - Rendered report output
- `Simulation_Code.Rmd` - Power simulation implementation
- `NSCLC_NonInferiority_Presentation.pdf` - Final presentation slides

# HLATN Plaquette Holonomy

**ID:** `eq-hlatn-plaquette-holonomy`  
**Tier:** derived  
**Score:** 64  
**Units:** OK  
**Theory:** PASS-WITH-ASSUMPTIONS  

## Equation

$$
\Theta_p = \sum_{e \in \partial p} \sigma_{p,e}\, \theta_{R,e}
$$

## Description

Plaquette holonomy computed as signed sum of resolved edge phases around a plaquette boundary. Combined with winding number w_p = round((Theta_p - Theta_p0)/(2pi)), this defines the Z2 parity locking order parameter.

## Assumptions

- Edge orientations sigma_{p,e} are consistent with plaquette boundary convention
- Resolved phases theta_{R,e} follow branch-safe update rule
- Winding number is well-defined via rounding of holonomy difference
- Z2 parity b_p = (-1)^{w_p} is the locking order parameter

## Repository Structure

```
images/       # Visualizations, plots, diagrams
derivations/  # Step-by-step derivations and proofs
simulations/  # Computational models and code
data/         # Numerical data, experimental results
notes/        # Research notes and references
```

## Links

- [TopEquations Leaderboard](https://rdm3dc.github.io/TopEquations/leaderboard.html)
- [TopEquations Main Repo](https://github.com/RDM3DC/TopEquations)
- [Certificates](https://rdm3dc.github.io/TopEquations/certificates.html)

---
*Part of the [TopEquations](https://github.com/RDM3DC/TopEquations) project.*

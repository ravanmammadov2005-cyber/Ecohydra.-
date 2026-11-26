# EcoHydra — Gas Hydrate Prevention & Inhibitor Optimization

> An independent engineering project exploring MEG–PVCap hydrate inhibition through a simplified Python simulation.

## Introduction

Gas hydrates can restrict or block pipelines, creating flow-assurance challenges in oil and gas production. Building on hydrate-inhibition research conducted by companies such as BP, EcoHydra explores a combined Monoethylene Glycol (MEG) and Polyvinylcaprolactam (PVCap) approach using a simplified simulation model.

## Project Objectives

- Compare MEG and PVCap using a mathematical model.
- Explore the potential effect of combining both inhibitors.
- Visualize estimated inhibition scores.
- Demonstrate a computational approach to hydrate prevention.

## Selected Inhibitors

| Inhibitor | Type | Main mechanism |
|---|---|---|
| **MEG** | Thermodynamic | Shifts hydrate formation conditions |
| **PVCap** | Kinetic | Delays hydrate nucleation and crystal growth |

MEG and PVCap act through different mechanisms. Their combination may be useful in selected operating conditions, but performance depends on the gas composition, pressure, temperature, and water content.

## Simulation Model

The model uses an illustrative dose-response equation:

`E = 1 - exp(-k × C)`

The combined score is calculated as:

`E_combined = 1 - (1 - E_MEG) × (1 - E_PVCap)`

Here, `E` is a dimensionless score, `k` is an assumed response coefficient, and `C` is inhibitor concentration in wt.%. The model assumes independent effects; its coefficients are illustrative, not experimentally measured.

## Python Simulation

Save as `app.py` and run with Python 3.

```python
import math

# Illustrative coefficients, not measured chemical properties
K_MEG = 0.035
K_PVCAP = 0.80

def inhibition(concentration, coefficient):
    return 1 - math.exp(-coefficient * concentration)

def main():
    meg = float(input("MEG concentration (wt.%): "))
    pv_cap = float(input("PVCap concentration (wt.%): "))

    if not (0 <= meg <= 100 and 0 <= pv_cap <= 100):
        raise ValueError("Concentrations must be between 0 and 100.")

    e_meg = inhibition(meg, K_MEG)
    e_pvcap = inhibition(pv_cap, K_PVCAP)
    combined = 1 - (1 - e_meg) * (1 - e_pvcap)

    print("\nIllustrative inhibition scores")
    print(f"MEG:      {e_meg * 100:.2f}%")
    print(f"PVCap:    {e_pvcap * 100:.2f}%")
    print(f"Combined: {combined * 100:.2f}%")

    print("\nNote: These are model scores, not validated field predictions.")

if __name__ == "__main__":
    main()
# Ecohydra.-
Gas hydrate prevention is a critical flow-assurance challenge in the oil and gas industry. Building on hydrate-inhibition research conducted by companies such as BP, EcoHydra explores a combined MEG–PVCap approach through a simplified simulation model to evaluate inhibitor performance.


# EcoHydra — Gas Hydrate Prevention & Inhibitor Optimization

## Introduction

EcoHydra is an educational Python project focused on gas hydrate prevention in oil and gas production systems.

The project explores the combination of two hydrate inhibitors: Monoethylene Glycol (MEG) and Polyvinylcaprolactam (PVCap).

It provides a simplified simulation to compare their individual effects and estimate the potential benefit of using both inhibitors together.

The main objective is to demonstrate how chemical inhibition can help reduce hydrate formation risk and support reliable gas transportation.

## Project Objectives

- Understand the formation of gas hydrates.
- Explore thermodynamic and kinetic hydrate inhibition.
- Compare MEG and PVCap using a simple mathematical model.
- Simulate the combined effect of two inhibitors.
- Visualize the estimated inhibition performance.
- Support educational research in petroleum engineering and flow assurance.

## Selected Chemical Reagents

### 1. Monoethylene Glycol (MEG)

MEG is a thermodynamic hydrate inhibitor widely used in oil and gas production.

It reduces the temperature at which hydrates can form at a given pressure.

Advantages:
- Established industrial application.
- Effective when applied at an appropriate concentration.
- Can be recovered and recycled in suitable facilities.

Limitations:
- Requires relatively high concentrations.
- Regeneration and reclamation can require significant energy.
- Environmental performance depends on containment, handling, and treatment.

### 2. Polyvinylcaprolactam (PVCap)

PVCap is a water-soluble polymer used as a kinetic hydrate inhibitor.

It delays hydrate nucleation and crystal growth, providing additional time before hydrates can form.

Advantages:
- Can be effective at lower concentrations than conventional thermodynamic inhibitors.
- Can delay hydrate formation during transportation.
- May reduce the amount of thermodynamic inhibitor required in suitable systems.

Limitations:
- Performance depends on gas composition, temperature, pressure, and water content.
- Effectiveness must be evaluated using representative fluids.
- It does not eliminate hydrate formation under all conditions.

## Why Combine MEG and PVCap?

MEG changes hydrate equilibrium conditions, while PVCap delays hydrate formation.

Combining these mechanisms may improve hydrate management in selected operating conditions.

However, the combination is not guaranteed to be more effective or more economical in every system.

The optimum formulation must be determined through laboratory testing, thermodynamic modeling, and engineering evaluation.

## Simulation Model

EcoHydra uses a simplified dose-response model to compare the inhibitors.

The model calculates an illustrative inhibition score based on the concentration of each reagent.

### Individual Inhibitor Model

The estimated inhibition score is calculated using:

`E = 1 - exp(-k × C)`

Where:

- E = Illustrative inhibition effectiveness, between 0 and 1.
- k = Assumed response coefficient.
- C = Inhibitor concentration in weight percent.

### Combined Inhibitor Model

The combined score is calculated using:

`E_combined = 1 - (1 - E_MEG) × (1 - E_PVCap)`

This assumes that the two modeled effects act independently.

The combined score is not a measured hydrate inhibition efficiency and does not represent a validated physical model.

## Python Simulation

Save the following code as `app.py`.

```python
"""
EcoHydra - Gas Hydrate Prevention Simulation

Educational dose-response model comparing MEG and PVCap.

IMPORTANT:
This model is illustrative only.
It does not predict real hydrate formation or certify
a chemical formulation for field use.
"""

import math


# Illustrative model coefficients.
# These are assumptions, not experimentally measured values.
MEG_RESPONSE_COEFFICIENT = 0.035
PVCAP_RESPONSE_COEFFICIENT = 0.80


def get_number(prompt, minimum=0, maximum=None):
    """Read and validate a numeric input."""

    while True:
        try:
            value = float(input(prompt))

            if value < minimum:
                print(f"Value must be at least {minimum}.")
                continue

            if maximum is not None and value > maximum:
                print(f"Value must not exceed {maximum}.")
                continue

            return value

        except ValueError:
            print("Please enter a valid number.")


def calculate_inhibition(concentration, coefficient):
    """
    Calculate an illustrative inhibition score.

    The result is a dimensionless model score,
    not a real-world hydrate prevention probability.
    """

    return 1 - math.exp(-coefficient * concentration)


def calculate_combined_effect(meg_effect, pv_cap_effect):
    """
    Combine two assumed independent inhibition effects.
    """

    return 1 - (1 - meg_effect) * (1 - pv_cap_effect)


def main():

    print("=" * 55)
    print("      ECOHYDRA - GAS HYDRATE SIMULATION")
    print("=" * 55)

    print("\nEnter inhibitor concentrations in weight percent.")
    print("Use the same concentration basis for both inputs.\n")

    meg_concentration = get_number(
        "MEG concentration (%): ",
        0,
        100
    )

    pv_cap_concentration = get_number(
        "PVCap concentration (%): ",
        0,
        100
    )

    meg_effect = calculate_inhibition(
        meg_concentration,
        MEG_RESPONSE_COEFFICIENT
    )

    pv_cap_effect = calculate_inhibition(
        pv_cap_concentration,
        PVCAP_RESPONSE_COEFFICIENT
    )

    combined_effect = calculate_combined_effect(
        meg_effect,
        pv_cap_effect
    )

    print("\n" + "=" * 55)
    print("              SIMULATION RESULTS")
    print("=" * 55)

    print(
        f"MEG inhibition score: "
        f"{meg_effect * 100:.2f}%"
    )

    print(
        f"PVCap inhibition score: "
        f"{pv_cap_effect * 100:.2f}%"
    )

    print(
        f"Combined inhibition score: "
        f"{combined_effect * 100:.2f}%"
    )

    print("\nMODEL INTERPRETATION")

    if combined_effect > max(meg_effect, pv_cap_effect):
        print(
            "The combined model score is higher "
            "than either individual score."
        )
    else:
        print(
            "The combined model score does not "
            "exceed the strongest individual score."
        )

    print("\nIMPORTANT LIMITATIONS")
    print(
        "These scores are mathematical illustrations, "
        "not measured hydrate inhibition efficiencies."
    )
    print(
        "The coefficients are assumed and must not "
        "be interpreted as validated chemical properties."
    )
    print(
        "Real performance requires laboratory testing "
        "and a validated thermodynamic model."
    )


if __name__ == "__main__":
    main()
```

## Example Simulation

Example inputs:

| Parameter | Value |
|---|---:|
| MEG concentration | 20 wt.% |
| PVCap concentration | 0.5 wt.% |

Expected illustrative results:

| Output | Approximate score |
|---|---:|
| MEG inhibition score | 50.34% |
| PVCap inhibition score | 32.97% |
| Combined inhibition score | 66.72% |

These values are generated by assumed mathematical coefficients. They are not laboratory measurements, field data, or actual hydrate prevention percentages.

## Requirements

- Python 3
- No external Python packages required

## Installation and Usage

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/EcoHydra.git
cd EcoHydra
```

Run the simulation:

```bash
python app.py
```

## Project Structure

```text
EcoHydra/
├── app.py
├── README.md
└── requirements.txt
```

## Environmental Considerations

The environmental impact of hydrate inhibitors depends on their chemical properties, concentration, release pathways, and treatment or recovery systems.

MEG recovery and recycling can reduce chemical consumption and waste when properly designed.

PVCap may reduce the amount of thermodynamic inhibitor required in some applications, but its environmental performance must be evaluated using relevant biodegradation, toxicity, and discharge data.

EcoHydra does not certify either chemical as environmentally safe.

## Limitations

This project is an educational simulation.

It does not:
- Predict hydrate equilibrium conditions.
- Calculate real hydrate formation time.
- Determine a safe field injection rate.
- Model pressure, temperature, gas composition, or water production.
- Guarantee hydrate-free operation.
- Replace laboratory tests or professional engineering.

Real applications require verified fluid properties, representative laboratory testing, validated thermodynamic models, and qualified flow assurance engineering.

## Future Improvements

- Add temperature and pressure inputs.
- Add gas composition and water content.
- Compare MEG-only, PVCap-only, and combined scenarios.
- Add graphical charts.
- Add CSV export for simulation results.
- Integrate validated laboratory data.

## References

1. Kannan, S. N. et al. (2024). *Synergistic effect of Kinetic Hydrate Inhibitor (KHI) and Monoethylene Glycol (MEG) in gas hydrate management.* Fuel.
   https://doi.org/10.1016/j.fuel.2024.131326

2. Kelland, M. A. et al. (2025). *Key Structural Features for an Effective Kinetic Hydrate Inhibitor—You Need Them All!*
   https://doi.org/10.1021/acs.energyfuels.5c01744

3. *The Research and Application of Low-Dose Inhibitors for Solid Hydrate Prevention in Multiphase Transportation Pipeline* (2025).
   https://doi.org/10.1016/j.jpse.2025.100427

## License

This project is intended for educational and research purposes.


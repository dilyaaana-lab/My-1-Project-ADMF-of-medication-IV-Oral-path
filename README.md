# My-1-Project-ADMF-of-medication-IV-Oral-path
ADMF of medication IV Oral path

# Pharmacokinetics Simulation: ADME of IV vs. Oral Administration

A Python and Jupyter Notebook project that simulates and visualizes the **ADME** (*Absorption, Distribution, Metabolism, and Excretion*) processes of a hypothetical drug (**Example Antibiotic X**) using a one-compartment pharmacokinetic model.

The project compares **Intravenous (IV) Bolus** administration and **Oral (Tablet)** administration, calculating key pharmacokinetic parameters and plotting plasma concentration-time profiles as well as absorption/excretion dynamics.

---

## Features & Calculations

* **Basic Pharmacokinetic Parameters:**
  * Elimination half-life ($t_{1/2}$)
  * Total systemic clearance ($Cl_T$), Renal clearance ($Cl_R$), and Hepatic clearance ($Cl_H$)
* **Intravenous (IV) Bolus Model:**
  * Initial/maximum plasma concentration ($C_0$)
  * Plasma concentration over 24 hours ($C_{IV}(t)$)
  * Cumulative urinary excretion
  * Area Under the Curve ($AUC_{0 \to 24h}$ via the trapezoidal rule and $AUC_{0 \to \infty}$)
* **Oral Administration Model (First-Order Absorption):**
  * Time to reach peak concentration ($t_{\max}$) and maximum concentration ($C_{\max}$)
  * Plasma concentration over 24 hours ($C_{oral}(t)$)
  * Remaining drug amount in the gastrointestinal (GI) tract ($D_{GI}$)
  * Cumulative urinary excretion and $AUC$
* **Data Visualization:** Side-by-side plots of Plasma Concentration (AUC) and Absorption/Excretion Dynamics.

---

## Default Simulation Parameters

| Parameter | Description | Value |
| :--- | :--- | :--- |
| `D` | Administered dose | `500.0 mg` |
| `Vd` | Apparent volume of distribution | `25.0 L` |
| `ke` | Elimination rate constant | `0.231 h⁻¹` |
| `ka` | Absorption rate constant (oral) | `1.2 h⁻¹` |
| `F` | Oral bioavailability | `0.80` (80%) |
| `fe` | Fraction excreted unchanged via kidneys | `0.75` (75%) |

---

## Example Output

```text
=== PHARMACOKINETIC PROJECT: Example Antibiotic X ===
Administered dose: 500.0 mg | Volume of distribution (Vd): 25.0 L
Half-life (t1/2): 3.00 h (complete elimination in ~15.0 h)
Total clearance: 5.78 L/h (Renal: 4.33 L/h | Hepatic: 1.44 L/h)

--- RESULTS FOR INTRAVENOUS (IV) ADMINISTRATION ---
Maximum concentration (C0 at hour 0): 20.00 mg/L
AUC (0 -> 24 h): 86.25 mg*h/L
AUC (0 -> infinity): 86.58 mg*h/L
Excreted in urine over 24 h: 373.53 mg

--- RESULTS FOR ORAL ADMINISTRATION (TABLET) ---
Maximum concentration (Cmax): 10.80 mg/L (occurs at 1.70 h)
AUC (0 -> 24 h): 68.91 mg*h/L
AUC (0 -> infinity): 69.26 mg*h/L
Excreted in urine over 24 h: 298.55 mg

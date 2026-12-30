# Z-Bus Matrix Formation Using Y-Bus Inversion (MATLAB)

A MATLAB mini-project that calculates the bus impedance matrix ($Z_{\text{bus}}$) of a three-bus power system by forming and inverting the reduced bus admittance matrix ($Y_{\text{bus}}$).

## Overview
1. **Line Data Input:** Reads sending bus, receiving bus, resistance ($R$), and reactance ($X$) for each transmission line.
2. **Y-Bus Formation:** Computes $Z = R + jX$ and $Y = 1/Z$ to populate the $3 \times 3$ $Y_{\text{bus}}$ matrix.
3. **Reference Bus Reduction:** Selects Bus 1 as the reference bus and removes its row and column to obtain a non-singular $2 \times 2$ reduced matrix ($Y_{\text{red}}$).
4. **Z-Bus Calculation & Verification:** Computes $Z_{\text{bus}} = Y_{\text{red}}^{-1}$ and verifies that $Y_{\text{red}} \times Z_{\text{bus}} \approx I$.

## Sample Output ($2 \times 2$ Z-Bus Matrix)

| Bus | 2 | 3 |
| :--- | :--- | :--- |
| **2** | `0.010675 + 0.023197i` | `0.004847 + 0.012695i` |
| **3** | `0.004847 + 0.012695i` | `0.007877 + 0.020629i` |

## How to Run
1. Open `zbus_formation.m` in **MATLAB**.
2. Click **Run** to view the $Y_{\text{bus}}$, $Y_{\text{red}}$, $Z_{\text{bus}}$, and identity verification matrix in the Command Window.

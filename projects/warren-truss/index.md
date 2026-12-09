---
layout: default
title: Lightweight Pedestrian Bridge — Warren Truss
---

# Lightweight Pedestrian Bridge

ENGRD 2020 · Fall 2026

## Executive summary

A 12 m pedestrian bridge uses two identical A36 steel Warren trusses, 2 m high and 2 m apart. Solid 45 × 45 mm members give a governing buckling safety factor of 3.02, midpoint deflection of 0.765 mm and combined truss mass of approximately 1177 kg.

## Geometry and loading

![Hand-drawn side elevation]({{ '/assets/side-elevation.png' | relative_url }})

*Figure 1. Hand-drawn side elevation of the selected Warren truss.*

Joint coordinates (m): A (0,0), B (4,0), C (2,2), D (6,2), E (8,0), F (10,2), G (12,0). Pin at A, roller at G. Five horizontal members of 4 m and six diagonals of 2.8284 m give 36.9706 m total length per truss.

The 30 kN pedestrian load is split equally, giving 1.25 kN/m per truss. A36 steel has E = 200 GPa, yield strength 250 MPa and density 7860 kg/m³. Area = 2025 mm²; I = 341718.75 mm⁴. Member weight per length is 0.15614 kN/m. Half of each member weight is assigned to each end.

![Hand-drawn free-body diagram]({{ '/assets/free-body.png' | relative_url }})

*Figure 2. Applied nodal loads and support reactions including self-weight.*

| Joint | Pedestrian (kN) | Self-weight (kN) | Total (kN) |
|---|---:|---:|---:|
| A | 2.5 | 0.5331 | 3.0331 |
| B | 5 | 1.0662 | 6.0662 |
| C | 0 | 0.7539 | 0.7539 |
| D | 0 | 1.0662 | 1.0662 |
| E | 5 | 1.0662 | 6.0662 |
| F | 0 | 0.7539 | 0.7539 |
| G | 2.5 | 0.5331 | 3.0331 |

Total load is 20.773 kN per truss. By symmetry and equilibrium, Ay = Gy = 10.3863 kN, Ax = 0.

## Member forces

At A, vertical equilibrium gives AC = (3.0331 − 10.3863)/sin45° = −10.399 kN; horizontal equilibrium gives AB = 7.353 kN. At C, BC = (7.3532 − 0.7539)/sin45° = 9.333 kN and CD = −13.953 kN. At B, BD = −0.754 kN and BE = 14.486 kN. Remaining forces follow from symmetry.

| Member | Length (m) | Pedestrian only (kN) | With self-weight (kN) | Type |
|---|---:|---:|---:|---|
| AB | 4 | 5 | 7.353 | T |
| AC | 2.8284 | −7.071 | −10.399 | C |
| BC | 2.8284 | 7.071 | 9.333 | T |
| CD | 4 | −10 | −13.953 | C |
| BD | 2.8284 | 0 | −0.754 | C |
| BE | 4 | 10 | 14.486 | T |
| DE | 2.8284 | 0 | −0.754 | C |
| DF | 4 | −10 | −13.953 | C |
| EF | 2.8284 | 7.071 | 9.333 | T |
| EG | 4 | 5 | 7.353 | T |
| FG | 2.8284 | −7.071 | −10.399 | C |

## Strength and buckling

Maximum axial stress = 14486/2025 = 7.153 MPa. Minimum yielding safety factor = 250/7.153 = 34.95.

Euler critical load Pcr = π²EI/L² for ideal pin-ended members.

| Compression members | Critical load (kN) | Buckling FS |
|---|---:|---:|
| AC, FG | 84.32 | 8.11 |
| CD, DF | 42.16 | 3.02 |
| BD, DE | 84.32 | 111.8 |

Governing safety factor 3.02 exceeds the required 2.

## Vertical deflection

A downward 1 kN virtual load at D gives reactions of 0.5 kN each. The normalized virtual member forces are:

| Member | n | NnL (kN·m) |
|---|---:|---:|
| AB | 0.5 | 14.706 |
| AC | −0.7071 | 20.798 |
| BC | 0.7071 | 18.666 |
| CD | −1 | 55.810 |
| BD | −0.7071 | 1.508 |
| BE | 1.5 | 86.914 |
| DE | −0.7071 | 1.508 |
| DF | −1 | 55.810 |
| EF | 0.7071 | 18.666 |
| EG | 0.5 | 14.706 |
| FG | −0.7071 | 20.798 |

Using unrounded values, ΣNnL = 309.89 kN·m and EA = 405000 kN. Therefore δD = ΣNnL/EA = 0.7652 mm downward, below the 25 mm limit at the evaluated joint.

## Mass and recommendations

Volume per truss = 0.002025 × 36.9706 = 0.0748655 m³. Combined longitudinal truss mass = 2 × 7860 × 0.0748655 ≈ 1176.88 kg.

The baseline design is feasible within the idealized planar model. Smaller tension and lightly loaded compression members could reduce mass while preserving buckling resistance of critical members. No optimized alternative is claimed. Deck, connections and transverse bracing are excluded from the analysis.

## Final engineering drawing

The side elevation in Figure 1 and the following conceptual views document the final geometry.

![Hand-drawn top view]({{ '/assets/top-view.png' | relative_url }})

*Figure 3. Top view showing the 12 m span and 2 m width.*

![Hand-drawn end view]({{ '/assets/end-view.png' | relative_url }})

*Figure 4. End view showing the two longitudinal trusses and deck level.*

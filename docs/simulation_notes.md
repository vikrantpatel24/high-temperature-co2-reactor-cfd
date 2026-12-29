# Simulation notes

## Geometry and meshing

The fluid domain is a cylindrical reactor of length 350 mm with a nominal internal diameter of 27 mm. The two 2.5 mm tangential inlet openings are near z = 5 mm. The outlet is at z = 350 mm.

The tetrahedral meshes were generated with NETGEN 1D-2D-3D in SALOME and exported as UNV files. OpenFOAM imported the mesh with ideasUnvToFoam. Coordinates were converted from millimetres to metres. The boundary groups are inlet1, inlet2, outlet and walls; walls has patch type wall.

| Mesh | Nodes | Cells | Maximum non-orthogonality | Maximum skewness | Under-determined cells |
|---|---:|---:|---:|---:|---:|
| L1 | 29,110 | 138,406 | 55.68° | 0.643 | 134 |
| L2 | 77,474 | 408,735 | 53.99° | 0.687 | 171 |
| L3 | 131,505 | 694,138 | 53.55° | 0.579 | 220 |

The extended checkMesh run flagged the cell determinant in all three meshes. The corresponding cell sets matched those containing cells with only two internal faces. The fractions of flagged cells were approximately 0.097%, 0.042% and 0.032%. The other reported topology and geometry checks passed. This does not constitute a clean pass of every mesh check.

For L2, NETGEN used a maximum size of 1.6 mm, minimum size of 0.12 mm, and 0.25 mm inlet local sizes. For L3, the corresponding values were 1.28 mm, 0.096 mm and 0.16 mm. Both used growth rate 0.2, two segments per edge, three per radius, curvature limitation and optimization. These are requested mesh sizes, not measured edge lengths.

## Numerical setup

A cold flow was first computed with rhoSimpleFoam. The 5 slm cold-flow and subsequent heating calculations used rhoPimpleFoam, localEuler, a cell-limited linear gradient and first-order upwind convection. The turbulence model is RAS kOmegaSST. The thermophysical model uses hePsiThermo, pureMixture, perfectGas, sensibleEnthalpy and Sutherland transport. Constant Cp = 846 J/(kg K) was used at 0 and 10 W; JANAF coefficients were used at 25–100 W.

Boundary conditions in the final 100 W L3 case:

| Field | Inlets | Outlet | Walls |
|---|---|---|---|
| U | flowRateInletVelocity; 8.175 × 10⁻⁵ kg/s per inlet at final operating point | pressureInletOutletVelocity | noSlip |
| p | zeroGradient | fixedValue, 6000 Pa | zeroGradient |
| T | fixedValue, 300 K | inletOutlet, 300 K for reverse flow | zeroGradient |
| k | uniformFixedValue, 93.75 m²/s² | inletOutlet, 0.1 m²/s² for reverse flow | kqRWallFunction |
| omega | uniformFixedValue, 100000 s⁻¹ | inletOutlet, 1000 s⁻¹ for reverse flow | omegaWallFunction |
| nut | calculated | calculated | nutkWallFunction |
| alphat | calculated | calculated | compressible::alphatWallFunction |

The prescribed inlet mass flow was ramped during cold-flow initialization and held at the final value thereafter. The final CO₂ mass flow is 1.635 × 10⁻⁴ kg/s. The reported static pressure difference subtracts the outlet pressure from the inlet area-weighted pressure. It is not a stagnation-pressure loss.

A cell zone was selected with topoSet using cell centres inside a cylinder from (0,0,0.02) to (0,0,0.06) m with a radius of 0.006 m. Heating was applied to sensible enthalpy h using scalarSemiImplicitSource in absolute volume mode. The nominal cylindrical volume is about 4.52 × 10⁻⁶ m³. The discretized L1 zone is 4.54095 × 10⁻⁶ m³ (2678 cells). L3 contains 16452 selected cells. The total specified power, rather than a fixed power per cell, was held constant across the mesh comparison.

The same heating-zone definition and operating point were used for the 100 W L1 to L3 comparison. The L2 calculation was initialized from the L1 solution by mapFields, then L3 was initialized from the continued L2 solution.

## Results and checks

The comparison uses reconstructed iterations 14000, 23400, 30800, 38400 and 42000 for the L1 power sweep, 45800 for L2 100 W and 48800 for L3 100 W. Because local time stepping is enabled, these labels are iteration indices and do not represent physical residence times.

### Mass balance

The outlet mass flow is the sum of the boundary face mass flux phi. Inlet fluxes are negative under the outward-positive sign convention. The relative imbalance is 100 × |net outward mass flux| / total inlet mass flow.

The L1 cold-flow case has a residual mass imbalance of 0.1136%, slightly above the project criterion of 0.1%. The thermal cases have imbalances below 0.1%; L2 and L3 at 100 W are about 0.0335% and 0.0439%.

### Advective energy balance

The net advective energy flux was evaluated from the signed boundary mass fluxes, multiplying each face flux by the sum of sensible enthalpy relative to 300 K and specific kinetic energy. Sensible enthalpy was calculated from the heat capacity model used in each simulation.

| Power / mesh | Net advective flux [W] | Flux minus input [W] |
|---|---:|---:|
| 0 W, L1 | −0.04795 | −0.04795 |
| 10 W, L1 | 9.95999 | −0.04001 |
| 25 W, L1 | 24.97694 | −0.02306 |
| 50 W, L1 | 49.99432 | −0.00568 |
| 100 W, L1 | 99.99113 | −0.00887 |
| 100 W, L2 | 99.96981 | −0.03019 |
| 100 W, L3 | 100.04098 | +0.04098 |

The cold-flow outlet is warmer than the specified inlet temperature even with no applied heat. This is consistent with conversion of inlet kinetic energy into sensible enthalpy as the gas slows down. The L1 cold-flow advective balance gives about +1.445 W of sensible enthalpy and −1.493 W of kinetic energy relative to the inlet reference. Boundary conductive fluxes were not evaluated independently, so this is not a complete energy-budget verification.

### Temperature uniformity

At 100 W, L3 gives a peak local temperature of about 2407 K and a mass-flux-weighted outlet temperature of 887.94 K. Its area-weighted outlet temperature standard deviation is 0.090 K, whereas its volume-weighted temperature standard deviation is about 188 K. The narrow outlet distribution does not imply uniform temperature throughout the reactor.

The maximum cross-sectional mean temperatures at 100 W are 1024 K for L1, 1070 K for L2 and 1110 K for L3. Their positions are z = 52, 20 and 20 mm. Differences persist within and near the heat source while the downstream bulk temperatures nearly overlap. Those maxima are cross-sectional averages, not local cell maxima.

### Mesh sensitivity and limitations

L2 to L3 changes are approximately 0.07% for the outlet temperature, 0.13% for the volume-mean speed, 6.10% for peak cell temperature and 5.28% for the static pressure difference. The local peak rises with refinement, and the axial temperature profiles indicate that the heating region is not yet resolved to a mesh-independent result.

Because the refinement ratios are unequal, the meshes are unstructured and the selection of heating cells is discrete, no formal grid-convergence index is claimed. First-order convection introduces numerical diffusion. A finer or locally adapted mesh and higher-order schemes would be needed to assess the near-source temperature and static pressure difference more reliably.

This is a non-reacting, adiabatic thermal-flow calculation with a prescribed source. Plasma electromagnetic fields, finite-rate chemistry, radiative losses, CO₂ dissociation and heat transfer through the solid walls are not represented. In particular, the high predicted local temperatures should not be interpreted as measured plasma temperatures. Experimental validation has not been performed.

## Data

The files results/comparison/case_summary.csv and results/comparison/mesh_quality.csv contain the scalar results. Axial profiles are stored in results/axial_profiles/axial_profiles.csv as area-weighted quantities on 135 internal cross-sections per case. Temperature, velocity magnitude and signed axial velocity are kept separate. The shaded region in the profile plots indicates the axial extent of the heat source.

Case settings and selected baseline input files are retained for inspection. The full local restart data and refined meshes are not included; reproducing the run requires those files or regeneration of the meshes and initial fields.

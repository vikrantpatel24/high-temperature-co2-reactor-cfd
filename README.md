# High-temperature CO₂ reactor CFD

Vikrant Patel

This project studies the flow and temperature distribution in a small CO₂ reactor with two opposed tangential inlets. A simplified volumetric heat source represents energy deposited in the gas. The aim was to examine heating power, thermal uniformity and the influence of mesh resolution.

The geometry and meshes were made in SALOME 9.16.0. The calculations used OpenFOAM v2312, and the results were processed in ParaView.

![Temperature distribution at 100 W, L3](results/thermal_L3_5slm_100W_paraview/11_temperature_axial.png)

## Model

| Parameter | Value |
|---|---:|
| Reactor length | 350 mm |
| Main reactor diameter | 27 mm |
| Inlet diameter | 2.5 mm (each) |
| Total CO₂ mass flow | 1.635 × 10⁻⁴ kg/s (5 slm) |
| Inlet temperature | 300 K |
| Outlet static pressure | 6000 Pa (absolute) |
| Heat source | 0, 10, 25, 50 and 100 W |
| Source radius and axial extent | 6 mm; z = 20–60 mm |

Compressible RANS calculations used rhoPimpleFoam with local time stepping and the k–ω SST turbulence model. The gas was modelled as pure CO₂ with a perfect-gas equation of state and Sutherland transport. The walls were adiabatic and no-slip. Local time stepping was used to obtain stationary solutions, not to resolve physical transients.

## Heating-power sweep

All five cases below use mesh L1.

| Power [W] | Outlet T [K] | Maximum cell T [K] | Static pressure difference [Pa] |
|---:|---:|---:|---:|
| 0 | 310.65 | 310.66 | 1045.89 |
| 10 | 379.66 | 449.83 | 1048.68 |
| 25 | 474.85 | 675.76 | 1051.83 |
| 50 | 621.41 | 1101.85 | 1056.38 |
| 100 | 887.69 | 2069.96 | 1063.90 |

Outlet temperatures are mass-flux-weighted. All five cases use temperature-dependent JANAF thermodynamics. The original constant-heat-capacity 0 and 10 W runs are not used in the comparison.

![Outlet and peak temperature versus heating power](results/comparison/01_temperature_vs_power.png)

## Mesh sensitivity at 100 W

| Mesh | Cells | Outlet T [K] | Maximum cell T [K] | Static pressure difference [Pa] |
|---|---:|---:|---:|---:|
| L1 | 138,406 | 887.69 | 2069.96 | 1063.90 |
| L2 | 408,735 | 887.32 | 2268.44 | 1083.55 |
| L3 | 694,138 | 887.94 | 2406.71 | 1140.80 |

The outlet temperature changes by about 0.07% between L2 and L3. With adiabatic walls and fixed heat input and mass flow, this is largely constrained by the energy balance and does not demonstrate local grid independence. The peak cell temperature changes by 6.10%, while the static pressure difference changes by 5.28%. The latter two quantities therefore remain sensitive to mesh refinement.

![Axial temperature and velocity profiles for L1, L2 and L3](results/axial_profiles/02_mesh_comparison_T_U.png)

## Laminar and SST comparison at 100 W

At 300 K, the nominal tube Reynolds number is about 515 and the inlet-jet Reynolds number is about 2,783, calculated using the inlet mass flow, diameters and Sutherland viscosity. The jets therefore motivate testing a turbulence model, but the bulk flow is at a much lower Reynolds number. A laminar calculation was started from the 100 W L1 SST solution and continued to iteration 45000. The mesh, heating source, thermophysical properties and discretization schemes were unchanged.

| Quantity | k-omega SST | Laminar |
|---|---:|---:|
| Mass-weighted outlet T [K] | 887.69 | 887.62 |
| Peak cell T [K] | 2069.96 | 2073.24 |
| Static pressure difference [Pa] | 1063.90 | 1062.08 |
| Volume-mean speed [m/s] | 12.8838 | 12.8843 |
| Mass imbalance [%] | <0.001 | 0.0100 |

The outlet temperature, peak cell temperature and static pressure difference differ by less than 0.2% on L1. The cross-sectional mean temperature differs by up to 16.6 K near z = 8 mm. This comparison does not establish that the local flow is accurately resolved, or that SST is necessary. A refined-mesh model comparison would be needed before drawing that conclusion.

![L1 laminar and SST axial profiles](results/axial_profiles/06_laminar_comparison.png)

## Flow and temperature distribution

The opposed tangential inlets generate a high-speed swirling flow near the bottom of the reactor. The cross-sectional mean speed decreases downstream. The largest differences in temperature occur around the heat source, while the mean temperature profiles approach one another further downstream.

![Streamlines at 100 W](results/thermal_L3_5slm_100W_paraview/15_streamlines_side.png)

Mass imbalance is below 0.1% for the five L1 power-sweep cases and below 0.05% for the three SST meshes at 100 W. The net advective energy flux for L3 is approximately 100.04 W for a 100 W input. These checks indicate good mass conservation and approximate advective energy closure; they are not experimental validation.

The model does not include plasma chemistry, CO₂ dissociation, radiation, or wall heat losses. These omissions matter at the predicted peak temperatures, which rise with each mesh refinement and should not be treated as physical plasma temperatures. All three meshes also have a small number of under-determined cells flagged by the extended mesh checks.

## Repository contents

- geometry: baseline SALOME study.
- mesh: baseline mesh export.
- cases: OpenFOAM settings and baseline initial fields.
- results: ParaView figures, numerical summaries and comparison plots.
- docs: numerical setup, interpretation and limitations.

Large reconstructed solution fields and refined mesh files are kept locally. The repository contains selected case inputs and processed results rather than a complete restart archive. Post-processing was scripted in ParaView/Python; the local plotting utilities are not included.

Further details: [Simulation notes](docs/simulation_notes.md).

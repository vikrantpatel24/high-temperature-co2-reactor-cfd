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
| 0 | 310.44 | 310.52 | 1030.47 |
| 10 | 382.66 | 462.59 | 1048.80 |
| 25 | 474.85 | 675.76 | 1051.83 |
| 50 | 621.41 | 1101.85 | 1056.38 |
| 100 | 887.69 | 2069.96 | 1063.90 |

Outlet temperatures are mass-flux-weighted. The 0 and 10 W cases use constant heat capacity; the 25–100 W cases use temperature-dependent JANAF thermodynamics. Consequently, the full sweep does not isolate heating power alone.

![Outlet and peak temperature versus heating power](results/comparison/01_temperature_vs_power.png)

## Mesh sensitivity at 100 W

| Mesh | Cells | Outlet T [K] | Maximum cell T [K] | Static pressure difference [Pa] |
|---|---:|---:|---:|---:|
| L1 | 138,406 | 887.69 | 2069.96 | 1063.90 |
| L2 | 408,735 | 887.32 | 2268.44 | 1083.55 |
| L3 | 694,138 | 887.94 | 2406.71 | 1140.80 |

The outlet temperature changes by about 0.07% between L2 and L3. The peak cell temperature changes by 6.10%, while the static pressure difference changes by 5.28%. The latter two quantities therefore remain sensitive to mesh refinement.

![Axial temperature and velocity profiles for L1, L2 and L3](results/axial_profiles/02_mesh_comparison_T_U.png)

## Flow and temperature distribution

The opposed tangential inlets generate a high-speed swirling flow near the bottom of the reactor. The cross-sectional mean speed decreases downstream. The largest differences in temperature occur around the heat source, while the mean temperature profiles approach one another further downstream.

![Streamlines at 100 W](results/thermal_L3_5slm_100W_paraview/15_streamlines_side.png)

Mass imbalance at 100 W is below 0.05% for all three meshes. The net advective energy flux for L3 is approximately 100.04 W for a 100 W input. These checks indicate good mass conservation and approximate advective energy closure; they are not experimental validation.

The model does not include plasma chemistry, CO₂ dissociation, radiation, or wall heat losses. Results in the hottest region should therefore be interpreted with particular care. All three meshes also have a small number of under-determined cells flagged by the extended mesh checks.

## Repository contents

- geometry: baseline SALOME study.
- mesh: baseline mesh export.
- cases: OpenFOAM settings and baseline initial fields.
- results: ParaView figures, numerical summaries and comparison plots.
- docs: numerical setup, interpretation and limitations.

Large reconstructed solution fields and refined mesh files are kept locally. The repository contains selected case inputs and processed results rather than a complete restart archive. Post-processing was scripted in ParaView/Python; the local plotting utilities are not included.

Further details: [Simulation notes](docs/simulation_notes.md).

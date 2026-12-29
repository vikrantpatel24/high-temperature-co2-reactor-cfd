# High-temperature CO2 reactor: comparison results

Source: final exported ParaView statistics and reconstructed OpenFOAM fields. Power sweep uses L1 at 5 slm, with 0, 10, 25, 50 and 100 W. Mesh comparison uses 100 W at L1, L2 and L3. All five cases use temperature-dependent JANAF thermodynamics. Wall yPlus was not exported for the 0 and 10 W reruns; the corresponding CSV entries are blank. Peak temperatures are cell maxima, not measured plasma temperatures.

Mass imbalance uses outward-positive boundary fluxes, normalized by total inlet mass flow. Outlet temperature is weighted by face mass flux. Other area/volume measures are from ParaView exports. Static pressure difference is inlet area-weighted pressure minus outlet area-weighted pressure, not total pressure loss.

Energy audit integrates signed face mass flux times [h(T)-h(300 K)+|U|^2/2], with sensible enthalpy evaluated using each case's thermophysicalProperties. This is only an advective energy balance; conductive boundary fluxes are not independently evaluated. The cold case is shown in watts rather than percentage error.

CheckMesh reported under-determined cells on all three meshes; those sets matched the cells having two internal faces. No claim of full mesh acceptance or grid independence is made. The outlet temperature changes little, but peak temperature and pressure difference remain mesh-sensitive. This is a simplified non-reacting thermal model without plasma chemistry or radiation; it is not experimental validation. Local time stepping indices are iteration labels, not physical elapsed time.


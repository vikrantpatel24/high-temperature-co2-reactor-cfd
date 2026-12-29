# Axial profiles

The reconstructed OpenFOAM solutions were read in ParaView and the internal volume mesh intersected with 135 planes normal to the z-axis (0.5 mm; 1–80 mm at 1 mm spacing; 85–345 mm at 5 mm spacing; 349.5 mm). Each plane contains the complete fluid cross-section, including inlet extensions where present. The original cell-centred values were assigned to the cut polygons and weighted by their polygon areas. The temperature standard deviation describes the cross-sectional variation, not numerical uncertainty. The local peak is the maximum of the intersected cell values; it is not an interpolated point maximum. Velocity magnitude and signed axial velocity are reported separately. Temperatures in these plots are area-weighted, not mass-flux-weighted. The shaded band indicates the axial extent of the applied cylindrical heat source (20–60 mm), not the full cross-section occupied by the source.

The five L1 cases comprise the heating-power sweep at 5 slm. The three 100 W cases comprise the mesh comparison. All five cases use JANAF heat capacity. These profiles are numerical predictions from a non-reacting thermal model, not measured reactor data.

The L1 laminar check at 100 W uses the same planes. The separate laminar_comparison.csv and 06_laminar_comparison.png compare it with the SST solution.


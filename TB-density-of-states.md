The tight-binding module allows to calculate the density of states (DOS) either calculating in real-space `do_dos_r` or in reciprocal space `do_dos_k`.

 Since the DOS in principle is a way do visualize the distribution of all energy-values of a system in real-space this only makes sense for large super-cells and/or in the case of many orbitals. Otherwise, one will only resolve a few discrete energy states in which case it might be more instructive to directly look at the energy spectrum. Furthermore the calculation in the real-space only makes sense if a spatial inhomogeneity (eg. magnetic texture) is present. 

Alternatively, one can meaningfully calculate the DOS is reciprocal space, still including the supercell effect or just considering one unit-cell. The k-grid on which the DOS is calculated is specified by the `dos_kgrid` keyword, which effectively samples the states which extend over multiples of the supercell. Consequently, the k-space calculation with `dos_kgrid 1 1 1` in principle corresponds to the real-space calculation. As the periodic images are considered, this setup only makes sense for periodic boundaries in the considered dimensions. 

The huge advantage of the k-space DOS-calculation is that higher accuracy can be achieved by including more k-points, which scales much better than increasing matrix sizes as in the real-space case. Also parallelization over the different k-points is much simpler than parallelization of the diagonalization of one large matrix.


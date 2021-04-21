This page contains most of the input necessary for control of the tight-binding part of the code.

## Control of functionalities
### real-space

`do_TB_r`  use real-space TB-module (logical)

`do_spec_r`  print out the energy spectrum (logical)

`do_dos_r`  calculate density of states (logical)

`do_fermi_r`  calculate Fermi energy  (logical)

`do_occ_r`  print occupation distribution at the Fermi energy (logical)

`do_occ_mult_r`  print occupation distribution at several energies (logical)

### reciprocal-space

`do_TB_k`  use reciprocal-space TB-module (logical)

`do_dos_k`  calculate density of states (logical)

`do_fermi_dos_k`  calculate Fermi energy projections (logical)

`do_highs_k`  calculate bandstructure (logical)

## Hamiltonian setup
### Hamiltonian input
A description of the necessary input for the different terms can be found [here](https://github.com/bertdupe/Matjes/wiki/Tight-Binding#hamiltonian-setup).

`TB_hopping`  hopping parameters

`TB_delta`  s-type delta

`TB_scfdelta` self-consistent s-type delta

`TB_Jsd` Jsd coupling

`TB_Efermi` modifies Fermi level (real, default 0)

`wann_ham` wannier Hamiltonian (string)

`wann_up_ham` wannier Hamiltonian for up-states only (string)

`wann_dn_ham` wannier Hamiltonian for down-states only (string)

### Diagonalization options
`TB_sparse` Decides if sparse or dense diagonalization routines are used (logical, default false)

`TB_diag` Integer choosing between diagonalization routine in the dense case (1:zheevd, 2:zheev, 3:feast, 4:zheevr) (integer,default:1)

`TB_diag_acc` Accuracy for diagonalization algorithms (real, default:1d-12)

`TB_diag_Ebnd` minimal and maximal eigenvalue energy for diagonalization where that matters (2 reals, default 0.0 0.0)

`TB_diag_Emin` alternative input for TB_diag_Ebnd(1) (real)

`TB_diag_Emax` alternative input for TB_diag_Ebnd(2) (real)

`TB_diag_estNe` estimation for number of eigenvalue or energy subspace size in considered energy range where that matter (integer, default:0)

### Self-consistent superconductivity

`TB_scf_print` print intermediate delta steps (logical, default: false)

`TB_scf_loopmax` maximal number of self-consistenct loop (integer default: 100)

`TB_scf_Ecut` Energy cutoff for scf delta calculation (real default: -1.0 <- no cutoff)

`TB_scf_kgrid` k-grid dimension for scf-loop (3 integers, default: 10 10 1)

`TB_scf_kmesh_file` file name for kmesh integration grid input (string)

`TB_scf_diffconv` convergence criterion for self-consistent loop (real default: 1.0d-6)



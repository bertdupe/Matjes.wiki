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

`wann_ham` wannier Hamiltonian

`wann_up_ham` wannier Hamiltonian for up-states only

`wann_dn_ham` wannier Hamiltonian for down-states only


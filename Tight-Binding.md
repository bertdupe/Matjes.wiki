This section describes the input files as necessary for the tight-binding part of the code.

# Hamiltonian setup
The main property of the tight-binding part is the electronic Hamiltonian which is described in this section
## Prerequisites
In order to correctly input the Hamiltonian first one has to set up the geometry correctly as described [here](https://github.com/bertdupe/Matjes/wiki/Geometry-setup). 

What is of particular importance is the number of orbitals and whether a state has a magnetic moment or not. The input number of orbital is independent of whether magnetism or superconductivity is considered. 
In case that any atom has both a non-vanishing magnetic moment and non-zero number of orbitals the final number of orbitals is automatically doubled to account for the spin degeneracy. If superconductivity is included, then the total number of states again doubles to include the holes for the BdG-transformation.

## Hamiltonian input
This section describes the different Hamiltonian terms implemented for tight-binding. Most terms are defined by a keyword followed by several lines of input where each line describes on particular term. No empty lines or comments should be put in-between as this stops the reading at the previous line.


### Hopping Hamiltonian
The keyword `TB_hopping` allows to insert 


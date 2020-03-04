* #le chat mange la souris     Nom de la simulation
* simulation magnet-dynamics   type de simulation (magnet-dynamics , spin-dynamics, metropolis, GNEB, parallel-tempering, minimization, entropic, tight-binding)
* H_ext 0.0 0.0 0.0      Champ magnétique externe en Tesla
* E_ext 0.0 0.0 0.0      Champ électrique externe en V/nm
* Tini 1.0d0      température initiale en Kelvin
* Tfin 1.0d0      température finale en Kelvin
# constantes d'échanges en eV
* J_1 10.0d-3     constante d'échange premier voisin en eV
J_2 1.0d-3       constante d'échange deuxième voisin
* ME_sym_1 0.0d-3         couplage ME symétrique
* ME_antisym_1 0.0d-3.      couplage ME antisymétrique
* J_B 0.0        Biquadratic Spin exchange constant
* ani_1 0.0d-3 0.0d-3 -1.0d-4         anisotropic constant (0,0,-1.0d-4)
* K_1 0.0        interaction 4-spin
* DMI_1   0.0d-3        DMI premier voisin
DMI_2   0.0d-3        DMI deuxième voisin
# input/ouput
* gra_topo .F.
Periodic_log .T. .T. .F.
gra_fft .F.
gra_log .F.
gra_freq 100
#writting deleting
CalTheta .F.
Energy_Distrib .F.

# parameters of the lattice
Nsize 10 10 1
alat 1.0 1.0 1.0
lattice
1.0 0.0 0.0
0.0 1.0 0.0
0.0 0.0 1.0
#0.5 -0.86602540378 0.0
#0.5 0.86602540378 0.0
#0.0 0.0 1.0
motif 1 atoms
Fe 0.0 0.0 0.0 0.5
#Ir 0.33333333 0.666666666 -0.5 0.0

#input for the dynamic
integration 1  (1: simple integration 2:Heun  3: SIB ) 
timestep 100.0  (fs)
duration 10000  (in units of dt)
damping 0.0
resolution 500 500
torque 0.0000
damptorque 0.0
Ipol 0.0 0.0 0.0
adia 0.0
nonadia 0.0
stmtorque .F. 1.0 1.0 0.0
Ffield .F
STMtemp .F.
Efreq 10
#dipdip .true.

# update time
update_time .false.
discretization 15

#heavyside_1 T Efield 0.0 0.0 20.0 0.0 0.0 0.0 1 600      !field initial_value(3) end_value(3) t_start t_end
#shape plane 0.0 0.0 0.0 0.0               ! shape center cutoff 

write_ham .true.

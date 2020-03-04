* #le chat mange la souris     Nom de la simulation
* `simulation` magnet-dynamics   type de simulation (magnet-dynamics , spin-dynamics, metropolis, GNEB, parallel-tempering, minimization, entropic, tight-binding)
* `H_ext` 0.0 0.0 0.0      Champ magnétique externe en Tesla
* `E_ext` 0.0 0.0 0.0      Champ électrique externe en V/nm
* `Tini` 1.0d0      température initiale en Kelvin
* `Tfin` 1.0d0      température finale en Kelvin

# constantes d'échanges en eV
* `J_1` 10.0d-3     constante d'échange premier voisin en eV
`J_2` 1.0d-3       constante d'échange deuxième voisin
* `ME_sym_1` 0.0d-3         couplage magnétoélectrique symétrique premier voisin (affecte l'échange) en eV.nm/V
* `ME_antisym_1` 0.0d-3      couplage magnétoélectrique antisymétrique premier voisin (affecte le DMI) en eV.nm/V
* `J_B` 0.0        Biquadratic Spin exchange constant
* `ani_1` 0.0d-3 0.0d-3 -1.0d-4         anisotropic constant (0,0,-1.0d-4)
* `K_1` 0.0        interaction 4-spin
* `DMI_1`   0.0d-3        DMI premier voisin
`DMI_2`   0.0d-3        DMI deuxième voisin

# input/ouput
* `gra_topo` .F       trace la distribution de charge topologique
* `Periodic_log` .T. .T. .F        conditions périodiques
* `gra_fft` .F       calcul la FFT
* `gra_log` .F       calcul les fichiers Povray et les fichiers de configurations (Mx,My,Mz)
* `gra_freq` 100.       fréquence d'écriture des fichiers (ici tout les 100 itérations)
* `CalTheta` .F.       calcul les fichier de configuration en fonction de theta et phi
* `Energy_Distrib` .F.     calcul le densité de distribution de l'énergie
* `write_ham`.true.        écriture de l'Hamiltonian

# paramètre du réseau
* `Nsize` 10 10 1        taille du réseau
* `alat` 1.0 1.0 1.0        paramètre de maille
* `lattice`            réseau en cartésien
`1.0 0.0 0.0`
`0.0 1.0 0.0`
`0.0 0.0 1.0`
#0.5 -0.86602540378 0.0
#0.5 0.86602540378 0.0
#0.0 0.0 1.0
* `motif` 1 atoms           motif de la cellule unité en coordonné interne (x*R(:,1)+y*R(:,2)+z*R(:,3))
`Fe 0.0 0.0 0.0 0.5`              atome name, position, magnetic moment en magnéton de Bohr
(`Ir 0.33333333 0.666666666 -0.5 0.0`)

# input for the dynamic (unité fs)
* `integration` 1             (1: simple integration 2:Heun  3: SIB ) 
* `timestep` 100.0         (pas de temps en fs)
* `duration` 10000         (in units of dt)
* `damping` 0.0            damping de la dynamique no units
* `resolution` 500 500     résolution des images Povray (ne sert plus)
* `torque` 0.0000          torque SOT field like no units
* `damptorque` 0.0         torque SOT damping-like no units
* `Ipol` 0.0 0.0 0.0       polarisation du courant
* `adia` 0.0       torque adiabatique Slonceswki (dépend de gradient de M) no units
* `nonadia` 0.0       torque non-adiabatique Slonceswki (dépend de gradient de M) no units
* `stmtorque` .F. 1.0 1.0 0.0.         torque SOT créé par STM (True/fasle tip radius / tip height / strength)
* `Ffield` .F.        calcul la densité de distribution de la force
* `STMtemp` .F.         calcul la température créée par la pointe
* `Efreq` 10         fréquence d'écriture en dynamique (toute les 10 itérations)
* `dipdip` .true.       dipole dipole
* `update_time` .false.       pas de temps adaptatif
* `discretization` 15       nombre de point par période

# champ non uniforme
* `heavyside_1` T Efield 0.0 0.0 20.0 0.0 0.0 0.0 1 600      !field initial_value(3) end_value(3) t_start t_end
* `shape plane` 0.0 0.0 0.0 0.0               ! shape center cutoff 

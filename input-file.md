* #le chat mange la souris     Nom de la simulation
* `simulation` magnet-dynamics   type de simulation (magnet-dynamics , spin-dynamics, metropolis, GNEB, parallel-tempering, minimization, minimize_infdamp, entropic, tight-binding)
* `convergence_criteria` 1.0d-8 dimensionless max torque component for minimize_infdamp routine
* `H_ext` 0.0 0.0 0.0      Champ magnétique externe en Tesla
* `E_ext` 0.0 0.0 0.0      Champ électrique externe en V/nm
* `Tini` 1.0d0      température initiale en Kelvin
* `Tfin` 1.0d0      température finale en Kelvin

# Exchange parameters (eV)
* `J_1` 10.0d-3     constante d'échange premier voisin en eV
`J_2` 1.0d-3       constante d'échange deuxième voisin
* `ME_sym_1` 0.0d-3         couplage magnétoélectrique symétrique premier voisin (affecte l'échange) en eV.nm/V
* `ME_antisym_1` 0.0d-3      couplage magnétoélectrique antisymétrique premier voisin (affecte le DMI) en eV.nm/V
* `J_B` 0.0        Biquadratic Spin exchange constant
* `ani_1` 0.0d-3 0.0d-3 -1.0d-4         anisotropic constant (0,0,-1.0d-4)
* `K_1` 0.0        interaction 4-spin
* `DMI_1`   0.0d-3        DMI premier voisin
`DMI_2`   0.0d-3        DMI deuxième voisin
* `enable_zeeman`   .T. logical variable which enables the zeeman-exchange irrespective of `H_ext` 

# input/ouput
* `gra_topo` .F       trace la distribution de charge topologique
* `Periodic_log` .T. .T. .F.        conditions périodiques
* `gra_fft` .F       calcul la FFT
* `gra_log` .F       calcul les fichiers Povray et les fichiers de configurations (Mx,My,Mz)
* `gra_Beff` .F.     outputs local effective field at the frequency gra_freq
* `gra_freq` 100.       fréquence d'écriture des fichiers (ici tout les 100 itérations)
* `CalTheta` .F.       calcul les fichier de configuration en fonction de theta et phi
* `Energy_Distrib` .F.     calcul le densité de distribution de l'énergie
* `energy_detail` .F.     keeps more detail about the origin of the Hamiltonian energy output (e.g. for Energy_Distrib)
* `write_ham`.true.        écriture de l'Hamiltonian

# Lattice parameters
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

# Dynamics (fs)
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
* `print_Econt` .F.     write out the energy decomposition on different Hamiltonian terms during dynamic steps (depends on `Efreq` and `energy_detail`)
* `dipdip` .true.       dipole dipole
* `update_time` .false.       pas de temps adaptatif
* `discretization` 15       nombre de point par période
 
Infinite damping minimization
* `convergence_criteria` 1.0d-10 dimensionless convergence criteria on max torque

# Monte Carlo
* `n_Tsteps` 21 for the loop on T: start with Tini, finish with Tfin and do n_Tsteps
* `Total_MC_Steps` 1000 
* `T_relax` 20 number of thermalization steps
* `T_auto` 5 measure steps occur every T_auto autocorrelation steps
* `tracker` .F. tracks skyrmions
* `ising` .T. Ising model: only up and down orientations
* `print_relax` .F.

# GNEB
* `momfile_i`  'image-GNEB_saved_1.dat'          File name for initial magn. configuration, must include .dat extension, used only for initpath  1
* `momfile_f`  'image-GNEB_saved_11.dat'        File name for final magn. configuration, must include .dat extension, used only for initpath  1
* `restartfile_if`  'image-GNEB_saved'	        	Name of the files of initial and final states needed to restart GNEB calculations
* `restartfile_path`  'image-GNEB_saved'		      	Name of the files of intermediate images needed to restart GNEB calculations
* `amp_rnd`  0.0 					coefficient that radomizes the initial configurations (0 no randomization - 1 fully random)
* `amp_rnd_path`  0.0 				coefficient that radomizes the initial path (0 no randomization - 1 fully random)
* `min_ftol`  1.0d-8   				tolerance for the convergence of the simulation (max dimensionless true force on the images)
* `mintraj_step`  500       			Save configuration every 'mintraj_step' step during energy minimization
* `vpo_dt`  0.01d0    				VPO timestep
* `vpo_mass`  1d0    				VPO mass
* `min_itrmax`  100000000
* `initpath`  3    			     Path initialization method (1=geodesics and use minimization routine for i-f states, 2=read from file,3=use infinite damping method to relax i and f states (?))
* `spring`  1.0d0 Dimensionless spring constant
* `mep_ftol`  1.0d-5 Convergence criterion for GNEB
* `mep_ftol_ci`  1.0d-7 Convergence criterion for CI-GNEB
* `mep_itrmax ` 100000000 		     max number of iterations for gneb and ci-gneb
* `meptraj_step ` 100			     print out output files every meptraj_step steps
* `do_gneb_simple` .F. 			     do GNEB calculations
* `do_gneb_ci` .T. 			     do (only) ci-GNEB calculations
* `do_norm_rx` 'Y' Renormalize the reaction coordinate
* `en_zero`  'I' 				     Ref level of zero energy. 'I' - initial state; 'F' - final state; 'N' - 0.0
* `nim `11				     number of images
* `sample_num` 500 			     number of points in energy interpolation

# Minimization
* `steps` very large number                #maxmimal number of steps to try to satisfy convergence criterium  
* `masse` 1.0d0                            #mass used in minimize  
* `timestep` 0.1d0                         #timestep used in minimize  
* `min_Efreq` 100                          #frequency of writing out energy and torque information  
* `convergence_criteria` 1.0d-6            #torque convergence criteria  

# Excitations
* `num_excitations` 2   total number of excitations       
* `EMwave_1` `T` `Efield` 0.0 0.0 0.0 0.0 0.0 0.0 0 0        time function (heavyside_i, rampe_i, TPulse_i, EMwave_i) where i is the excitation index, boolean (T/F), order parameter name (Bfield, Efield, temperature), initial_value(3 or 1), end_value(3 or 1), t_start(fs) t_end(fs). For EMwave and Tpulse only time function, T/F and order parameter are used.
* `TPulse_2` `T` `temperature` 0.0 0.0 0.0 0.0
* `shape` `plane`   25.0 25.0 0.0 10.0               spatial shape (square, plane, cylinder,gaussian), centre(x y z), cutoff distance

##  Temperature pulse 

in default form, the pulse has the following form:
<a href="https://zupimages.net/viewer.php?id=20/20/gbxu.png"><img src="https://zupimages.net/up/20/20/gbxu.png" alt="" /></a>

with with
 t<sub>0</sub>=t<sub>exp</sub>+t<sub>start</sub>-3&sigma; in default or t<sub>0</sub>=t<sub>exp</sub>-3&sigma; in exponential

t<sub>1</sub>=t<sub>exp</sub>+t<sub>start</sub> in default or t<sub>1</sub>=t<sub>exp</sub>+3&sigma; in exponential,

t<sub>M</sub>=t<sub>exp</sub>,

t<sub>m</sub>=t<sub>frac</sub>



* `T0` 1.0                initial temperature (K)
* `t_start_pulse` 0       t_0, controls start of pulse in default form (integer, number of timesteps)
* `alpha` 1.0d0           dimensionless factor used to renormalize to T_c
* `I_exp` 20.0d0          I_0, amplitude of pulse (K) (exponential prefactor)
* `I_over_x` 5            I_1, in default form this is used as coefficient for cooling phase
* `t_exp` 16              controls the start time of the pulse (fs). In exponential form, pulse starts for t > t_exp - 3*sigma and ends for t> t_exp + 3*sigma 
* `t_frac` 19.62          t_m in default form (fs), used in default form for cooling
* `expo` 0.47             k, exponent of inverse time polynomial during cooling in default form
* `sigma` 5               mean width of pulse (fs), also controls time when pulse starts
* `t_cut_pulse` 2500      in default form, controls time when cooling stops (fs) when time > t_cut_pulse+t_start_pulse
* `forme` `exponential`    will be default if unspecifed

## EM wave

The EM wave has the form

E <sub>x,y,z</sub>(t) = E<sub>0</sub> cos(&omega;<sub>l</sub> t ) exp(- (t-t<sub>0</sub>)/&tau; )<sup>2</sup>
 
with

 
E<sub>0</sub> = &alpha; I<sub>0</sub> the maximum amplitude in V/nm
and


&omega;<sub>l</sub> = 2&pi;c / &lambda;<sub>l</sub> the temporal frequency of the laser in fs<sup>-1</sup>. c is the speed of light in a vacuum (nm/fs) and  &lambda;<sub>l</sub> is the spatial wavelength of the laser (nm).

* `t_start` -1       -t_start will be used as start of wave if t_start < 0 (fs)
* `t_cut` -20        -t_cut will be used as end of wave if t_cut < 0 (fs)
* `lambda_l`          10.0d0   spatial wavelength of the laser (nm)
* `Tau` 100.0d0       controls damping of the gaussian enveloppe (fs), time width of pulse will be 6*Tau centred on t_0 if t_start > 0, t_cut > 0, otherwise it will be t_cut-t_start
* `I_0` 1.0d7        amplitude of pulse in W.cm<sup>-2</sup>, the code will convert back to V/nm
* `t_0` 7.0d0        time shift of pulse (fs)


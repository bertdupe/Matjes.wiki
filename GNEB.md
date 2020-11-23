
### Input parameters choosing the intitial magnetic configuration
Parameters which determine from which files the initial configurations are read
* `momfile_i`  'momfile_i'         #File name for initial magn. configuration, takes precedence over `restartfile_if`
* `momfile_f`  'momfile_f'        #File name for final magn. configuration, takes precedence over `restartfile_if`
* `restartfile_if`  'nofile'	          #Name of the file with initial and final states needed to restart energy minimization calculations (adding eg. "_1.dat" for the initial image)
* `restartfile_path`  'nofile'		      	#Name of the file with the path needed to restart GNEB calculations (adding eg. "_2.dat" for respective image)

Parameters which determine how the initial configuration is prepared

* `gnebinit_read_path` F #Reads the magnetic input textures for the entire path using the `restartfile_path`-parameter and disables the alternative geodesic interpolation to initialize the state
* `gnebinit_read_outer` T #Reads the initial/final magnetic state using `restartfile_if`
* `gnebinit_min_type` 1 #Sets the method to initially minimize the initial/final GNEB-image (0: no minimization, 1: minimize_infdamp, 2: minimize)

Furthermore, there is the legacy input variable `initpath` which sets the previous 3 parameters prior to processing their input
* `initpath`  -1    #Legacy input variable which controls (`gnebinit_read_path`,`gnebinit_read_outer`,`gnebinit_min_type`) as following: 1:(F,T,0), 2:(T,T,2), 3:(T,T,1)


### Other GNEB input
* `amp_rnd`  0.0 					#coefficient that randomizes the initial configurations (0 no randomization - 1 fully random)
* `amp_rnd_path`  0.0 				#coefficient that randomizes the initial path (0 no randomization - 1 fully random)
* `min_ftol`  1.0d-8   				#tolerance for the convergence of the simulation
* `mintraj_step`  500       			#Save configuration every 'mintraj_step' step during energy minimization
* `vpo_dt`  0.01d0    				#VPO timestep
* `vpo_mass`  1d0    				#VPO mass
* `min_itrmax`  100000000   #max number of iterations for minimization? should be able to turn off
* `spring`  1.0d0 #spring constant
* `mep_ftol`  1.0d-5 #tolerance on gneb force
* `mep_ftol_ci`  1.0d-8 #tolerance on ci-gneb force
* `mep_itrmax`  100000000 				#max number of iterations for ci-gneb and gneb? should be able to turn off
*` meptraj_step`  10 				#print out output files every meptraj_step steps
* `do_gneb_simple` .F. 				#do GNEB calculations
*` do_gneb_ci` .T. 				#do ci-GNEB calculations (only ci-gneb if gneb is F)
* `do_norm_rx `'Y'  #normalize reaction coordinate
* `en_zero`  'I' 				#Level of zero energy. 'I' - initial state; 'F' - final state; 'N' - 0.0
* `nim` 10						#number of images
* `sample_num` 500 					#number of points in energy interpolation

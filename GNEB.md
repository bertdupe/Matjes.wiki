* `momfile_i`  'image-GNEB-ask_1_saved.dat'         #File name for initial magn. configuration, used only for initpath = 1
* `momfile_f`  'image-GNEB-ask_10_saved.dat'        #File name for final magn. configuration, used only for initpath = 1
* `restartfile_if`  'image-GNEB'	          #Name of the file with initial and final states needed to restart energy minimization calculations
* `restartfile_path`  'image-GNEB'		      	#Name of the file with the path needed to restart GNEB calculations
* `amp_rnd`  0.0 					#coefficient that radomizes the initial configurations (0 no randomization - 1 fully random)
* `amp_rnd_path`  0.0 				#coefficient that radomizes the initial path (0 no randomization - 1 fully random)
* `min_ftol`  1.0d-8   				#tolerance for the convergence of the simulation
* `mintraj_step`  500       			#Save configuration every 'mintraj_step' step during energy minimization
* `vpo_dt`  0.01d0    				#VPO timestep
* vpo_mass  1d0    				#VPO mass
* `min_itrmax`  100000000   #max number of iterations for minimization? should be able to turn off
* initpath  3    					#Path initialization method (1=geodesic, 2=read from file,3=minimize i-f states with inf-damp routine I think)
* `spring`  1.0d0 #spring constant
* `mep_ftol`  1.0d-5 #tolerance on gneb force
* `mep_ftol_ci`  1.0d-8 #tolerance on ci-gneb force
* mep_itrmax  100000000 				#max number of iterations for ci-gneb and gneb? should be able to turn off
*` meptraj_step`  10 				#print out output files every meptraj_step steps
* `do_gneb_simple` .F. 				#do GNEB calculations
*` do_gneb_ci` .T. 				#do ci-GNEB calculations (only ci-gneb if gneb is F)
* `do_norm_rx `'Y'  #normalize reaction coordinate
* `en_zero`  'I' 				#Level of zero energy. 'I' - initial state; 'F' - final state; 'N' - 0.0
* `nim` 10						#number of images
* `sample_num` 500 					#number of points in energy interpolation

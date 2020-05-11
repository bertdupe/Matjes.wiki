# GNEB input file description

The GNEB input file is called GNEB.in. It contains a lot of parameters
* ` momfile_i     = 'momfile_i' ` Name of the input files containing the spins, the magnetic field... The format is the same as in the rest of the code. There can be as many input files as images. `character(len=35)`
* momfile_f     = 'momfile_f'  Name of the out files containing the spins, the magnetic field... The format is the same as in the rest of the code. `character(len=35)`
* restartfile_if = 'nofile' Name of the file containing the initial configurations, `character(len=35)`
* restartfile_path = 'nofile' Name of the file containing the MEP which you want to restart from. The format is all previous images happened in the file. `character(len=35)`
* `amp_rnd = 0.0` coefficient that radomizes the initial configurations (0 no randomization - 1 fully random)
* `amp_rnd_path = 0.0` coefficient that radomizes the initial path (0 no randomization - 1 fully random)
* `minftol = 0.000000001d0` tolerance for the convergence of the simulation
* mintraj_step = 100
* vpodt = 0.01d0
* vpomass = 1d0
* minitrmax = 10000000
* initpath = 1
* spring = 0.5d0
* mepftol = 0.001d0
* mepftol_ci = 0.00001d0
* mepitrmax = 10000000
* `meptraj_step = 10` print out output files every meptraj_step steps
* `do_gneb = 'Y'` do GNEB calculations
* `do_gneb_ci = 'N'` do ci-GNEB calculations
* do_norm_rx = 'N'
* en_zero = 'N'
* `nim = 10` number of image
* sample_num = 500

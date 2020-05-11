# GNEB input file description

The GNEB input file is called GNEB.in. It contains a lot of parameters
* ` momfile_i     = 'momfile_i' `     Name of the input file 
momfile_f     = 'momfile_f'
restartfile_if = 'nofile'
restartfile_path = 'nofile'
amp_rnd = 0.0
amp_rnd_path = 0.0

minftol = 0.000000001d0
mintraj_step = 100
vpodt = 0.01d0
vpomass = 1d0
minitrmax = 10000000

      !Parameters for GNEB calculations
initpath = 1
spring = 0.5d0
mepftol = 0.001d0
mepftol_ci = 0.00001d0
mepitrmax = 10000000
meptraj_step = 10
do_gneb = 'Y'
do_gneb_ci = 'N'
do_norm_rx = 'N'
en_zero = 'N'
nim = 10

    !Parameters for energy interpolation along the MEP
sample_num = 500

This page contains most of the input necessary for control of the tight-binding part of the code.

## Control of functionalities
### real-space
`do_TB_r`  use real-space TB-module

`do_TB_r`  use real-space TB-module

`do_TB_r`  use real-space TB-module

`do_TB_r`  use real-space TB-module

`do_TB_r`  use real-space TB-module

`do_TB_r`  use real-space TB-module


    call get_parameter(io,fname,'do_dos_r',flow%dos_r)
    call get_parameter(io,fname,'do_occ_r',flow%occ_r)
    call get_parameter(io,fname,'do_spec_r',flow%spec_r)
    call get_parameter(io,fname,'do_fermi_r',flow%fermi_r)
    call get_parameter(io,fname,'do_occ_mult_r',flow%occ_mult_r)

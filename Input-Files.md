The following sections provide examples of the basic input files used for running [[Hercules]]. These examples are non-biding, and some modifications may be done by the user depending on the desired options.

## Parametes.in ##

This is the main input file necessary to run the program. It contains information that point to the various input and output directories and files. Here, we assume this file is in the `inputfiles/` subdirectory in the running directory from where the code is being executed.

``` {.haskell .numberLines startFrom="100"}
# --------------------------------------------------------
# Some Basic IO Files
# --------------------------------------------------------

cvmdb_input_file               = inputfiles/etree.e
planes_input_file              = inputfiles/parameters.in

monitor_file                   = outputfiles/monitor.txt
mesh_etree_output_file         = outputfiles/mesh.e
4D_output_file                 = outputfiles/disp.out

# --------------------------------------------------------
# The Main Parameters
# --------------------------------------------------------

simulation_wave_max_freq_hz    =   4
simulation_start_time_sec      =   0
simulation_end_time_sec        =  10.002
simulation_delta_time_sec      =   0.002
simulation_node_per_wavelength =   8
simulation_shear_velocity_min  = 200

# --------------------------------------------------------
# Rarely used options
# --------------------------------------------------------

print_matrix_k = no

# comment if want it to be 100e6
# forces_buffer_size            = 1000000000

# uncommment if want to activate solver barriers
# enable_timing_barriers        = 1

# ----------------------------------------------------------------------------

softening_factor               = 4
use_progressive_meshing        = 3

# ----------------------------------------------------------------------------

type_of_damping                = bkt
simulation_velocity_profile_freq_hz = 1
use_infinite_qk                = yes

# ----------------------------------------------------------------------------

region_origin_latitude_deg     =   34.12054900
region_origin_longitude_deg    = -119.28884200
region_depth_shallow_m         =    0.00000000

region_length_east_m           = 180000.0
region_length_north_m          = 135000.0
region_depth_deep_m            =  61875.0

# ----------------------------------------------------------------------------

```

## Source.in ##

Pending.
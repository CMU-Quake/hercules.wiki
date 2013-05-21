The following sections provide examples of the basic input files used for running [[Hercules]]. These examples are non-biding, and some modifications may be done by the user depending on the desired options. Lines starting with # are comments that are ignored by the program.

## Parametes.in ##

This is the main input file necessary to run the program. It contains information that point to the various input and output directories and files. Here, we assume this file is in the `inputfiles/` subdirectory in the running directory from where the code is being executed.

```bash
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

simulation_wave_max_freq_hz    =   2
simulation_start_time_sec      =   0
simulation_end_time_sec        =  10
simulation_delta_time_sec      =   0.01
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

# --------------------------------------------------------

softening_factor               = 4
use_progressive_meshing        = 3

# --------------------------------------------------------

type_of_damping                = bkt
simulation_velocity_profile_freq_hz = 1
use_infinite_qk                = yes

# --------------------------------------------------------

region_origin_latitude_deg     =   34.12054900
region_origin_longitude_deg    = -119.28884200
region_depth_shallow_m         =    0.00000000

region_length_east_m           = 180000.0
region_length_north_m          = 135000.0
region_depth_deep_m            =  61875.0

# --------------------------------------------------------

# Set to 1 if the results are needed. 0, otherwise.

output_mesh                    = 0
output_displacement            = 0
output_velocity                = 0
output_parallel                = 0
simulation_output_rate         = 1

output_displacement_file       = disp.h4d
output_velocity_file           = vel.h4d
output_stats_file              = output-stats.txt

simulation_displacement_out    = 0
simulation_velocity_out        = 0
simulation_output_rate         = 0

# --------------------------------------------------------

region_azimuth_leftface_deg    = 0
source_directory               = inputfiles/extended-chenji+ricardo
source_directory_output        = outputfiles/srctmp

# --------------------------------------------------------

mesh_coordinates_for_matlab    = no
mesh_coordinates_directory_for_matlab  = outputfiles/matlabmesh

mesh_corners_matlab            =

    00000  00000  00000  00000  00000  00000
#   -----  -----  -----  -----  -----  -----
#   min_x  min_y  max_x  max_y  min_z  max_z

# --------------------------------------------------------

stiffness_calculation_method   = effective

# --------------------------------------------------------

the_threshold_damping          = 0.05
the_threshold_Vp_over_Vs       = 3.0
do_damping_statistics          = 0

# --------------------------------------------------------

# Checkpointing parameters
# use_checkpoint 0 - no or 1 -yes
# rate is in steps, if 0 do not write

use_checkpoint                 = 0
checkpointing_rate             = 0
checkpoint_path                = outputfiles/checkpoints

# --------------------------------------------------------

include_nonlinear_analysis     = no

geostatic_loading_time_sec     = 0
geostatic_cushion_time_sec     = 0

nonlinear_shear_velocity_cut   = 0

material_model                 = linear
material_properties_type       = alphakay
material_properties_count      = 0
material_properties_list       =

     000        000        000          000          0.00
# ------   --------   --------   ----------   -----------
#     Vs      alpha        kay   strainrate   sensitivity : alphakay     <
#     Vs   cohesion        phi                            : cohefriction

# --------------------------------------------------------

include_buildings              = no

number_of_buildings            = 0
min_octant_size_m              = 0
surface_shift_m                = 0
buildings_n_factor             = 0

consider_fixed_base            = no
fixedbase_input_dt             = 0.00
fixedbase_input_dir            = results/3rd-round/00bldgs/stations
fixedbase_input_sufix          = station
fixedbase_input_startindex     = 000

building_properties            =

  00000  00000   0000   0000   0.00   00.00  000  000   000    000  000   000
# -----  -----  -----  -----  -----  ------  ---  ---  ----    ---  ---  ----
# min_x  max_x  min_y  max_y  depth  height   Vp   Vs   Rho     Vp   Vs   Rho 
#                                            --------------  ----------------
#                                            building props  foundation props

# --------------------------------------------------------

# DRM Information

implement_drm                  = no
drm_directory                  = outputfiles/drm

which_drm_part                 = part1
drm_edgesize                   = 0

part1_delta_t                  = 0.0
drm_print_rate                 = 0

drm_offset_x                   = 0
drm_offset_y                   = 0

drm_boundary                   =

        0        0        0        0        0
  -------  -------  -------  -------  -------
#   min_x    min_y    max_x    max_y    depth

# --------------------------------------------------------

# Output Plane Information 

number_output_planes           = 1
output_planes_print_rate       = 2
output_planes_directory        = outputfiles/planes

domain_surface_corners         =

   -119.288842     34.120549
   -118.354016     35.061096
   -116.846030     34.025873
   -117.780976     33.096503
# ------------   -----------
#        y-lon         x|lat 

#          0.0           0.0
#          0.0      135000.0
#     180000.0      135000.0
#     180000.0           0.0

output_planes                  = 

  34.120549    -119.288842      0    500    271    500    361      0      0 
  34.120549    -119.288842      0   1000    136   1000    181      0      0 
# ---------  -------------  -----  -----  -----  -----  -----  -----  -----  
#     x|lat          y-lon      z     dx     nx     dy     ny   strk     dp

# --------------------------------------------------------

# Output Stations (observation points)

number_output_stations         = 5
output_stations_print_rate     = 10
print_station_velocities       = yes
print_station_accelerations    = yes
output_stations_directory      = outputfiles/stations

#    x|lat      y-lon     z.dpth
# ..............................

output_stations                =

   33.9270  -117.8030       0.00
   33.9900  -117.7180       0.00
   33.9990  -117.6800       0.00
   33.8630  -117.7420       0.00
   34.0560  -117.7490       0.00

```

## Source.in ##

Pending.
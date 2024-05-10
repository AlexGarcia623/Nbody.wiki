## Warning about all parameters

All of the inputs are **cAsE SEnSiTivE** (including booleans)! 
Refer to [explanation of parameters](#explanation) for correct cases.

## Parameters Text File

For an example, see [default_simulation_params.txt](https://github.com/AlexGarcia623/Nbody/blob/main/default_simulation_params.txt). 
This is the formatting accepted by the code.
See the [explanation](#explanation) of all the parameters below

### Passing your own custom parameters 

You can make your own parameters file!

```
vi my_params.txt # or your favorite text editor
## Enter your params in the file
```

Compile the code
```
make all
```

Run the code with your parameters file
```
./main my_params.txt
```

## <a name="explanation"></a>Explanation of parameters

- `Merger` - boolean: default True - Flag for setting up merger initial conditions
- `Cosmology` - boolean: default False - Flag for adding cosmological expansion
- `Halo_finder` - boolean: default False - Flag for making collections of particles into "halos" (**BETA**)
- `Save_output` - boolean: default False - Flag to save output
- `Edge` - boolean: default False - Flag to place center of uniform IC on the edge of box. This is for a demonstration in Test 1
- `Snapshot_cadence` - int - Number of steps to take before saving output
- `delta_t` - float - integration timestep
- `feedback` - float - Subgrid feedback strength (0 is none, 32 is fiducial bursty)
- `N_particles` - int - Number of particles in simulation
- `M_particles` - float - Maximum mass of particles (masses are randomly drawn and are outputted into the CSV files if saving output)
- `V_prt_init_max` - float - Maximum velocity of particles (velocities are randomly drawn and are _not_ output into the CSV file)
- `L_box` - float - Maximum initial position of particles in each dimension
- `Hubble_Param` - float: default 0.7 - Reduced Hubble parameter (i.e., Hubble constant / 100). Used when `Cosmology : True` 
- `Omega_m` - float: default 0.3 - Matter density of the Universe. Used when `Cosmology : True` 
- `Omega_Lambda` - float: default 0.7 - Energy density of the Universe. Used when `Cosmology : True` 
- `N_bins_hf` - int - Number of mass bins to generate when using halo finder. Used when `Halo_finder : True` 
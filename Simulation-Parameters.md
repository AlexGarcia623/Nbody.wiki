## Warning about all parameters

All of the inputs are **cAsE SEnSiTivE** (including booleans)! 
Refer to [explanation of parameters](#explanation) for correct cases.

## Parameters Text File

Below is a copy of the contents of `default_simulation_params.txt`. 
This is the formatting accepted by the code.
See the [explanation](#explanation) of all the parameters below

```
### Simulation State Variables
Cosmology: False
Halo_finder: False
Save_output: True

### Particle Paramters
N_steps: 50
N_particles: 3
M_particles: 15
V_prt_init_max: 2
L_box: 10

### Cosmology Parameters
Hubble_Param: 0.7
Omega_m: 0.3
Omega_Lambda: 0.7

### Halo Finder Parameters
N_bins_hf: 50
```

### Passing your own custom parameters 

Make your own simulations parameter file (see above)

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

- `Cosmology` - boolean: default False - Flag for adding cosmological expansion
- `Halo_finder` - boolean: default False - Flag for making collections of particles into "halos" (**BETA**)
- `Save_output` - boolean: default False - Flag to save output
- `N_particles` - int - Number of particles in simulation
- `M_particles` - float - Maximum mass of particles (masses are randomly drawn and are outputted into the CSV files if saving output)
- `V_prt_init_max` - float - Maximum velocity of particles (velocities are randomly drawn and are _not_ output into the CSV file)
- `L_box` - float - Maximum initial position of particles in each dimension
- `Hubble_Param` - float: default 0.7 - Reduced Hubble parameter (i.e., Hubble constant / 100). Used when `Cosmology : True` 
- `Omega_m` - float: default 0.3 - Matter density of the Universe. Used when `Cosmology : True` 
- `Omega_Lambda` - float: default 0.7 - Energy density of the Universe. Used when `Cosmology : True` 
- `N_bins_hf` - int - Number of mass bins to generate when using halo finder. Used when `Halo_finder : True` 
## Parameters Text File

Below is a copy of the contents of `default_simulation_params.txt`. 
This is the formatting accepted by the code.
See the (explanation)[#explanation] of all the parameters below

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

- `Cosmology`
- `Halo_finder`
- `Save_output`
- `N_particles`
- `M_particles`
- `V_prt_init_max`
- `L_box`
- `Hubble_Param`
- `Omega_m`
- `Omega_Lambda`
- `N_bins_hf`
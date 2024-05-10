The output of the simulation is all of the particles positions at each snapshot in a CSV file.
While this output is not particularly difficult to read-in, we provide a Python function for doing so for convenience.

# Read Cosmo Nbody

[link to file](https://github.com/AlexGarcia623/Nbody/blob/main/read_Cosmo_Nbody.py)

## Example Usage

```
import read_Cosmo_Nbody as rcn

## Parameters file lives in ./TestThreeParams/ directory
## Simulation Output lives in ./output/test3_strong_fb/ directory
strong = rcn.Particle('./output/test3_strong_fb/','./TestThreeParams')
strong.make_movie(projection='3d')
```

See also any of the Test jupyter notebooks for usage of (almost all) of the functionality of this package.

## Particle Class

### Initialization

Initializes a Particle object.

#### Parameters

- `out_directory` (str): Path to the directory containing particle data files.
- `params_dir` (str): Directory containing parameter files (default is 'TestOneParams').

#### Attributes

- `positions` (ndarray): Array containing particle positions over time.
- `Nbody` (int): Number of particles.
- `Ndim` (int): Number of dimensions (always 3).
- `Nstep` (int): Number of steps.
- `cadence` (int): Snapshot cadence.
- `Nsnaps` (int): Number of snapshots.

#### Methods

- `get_positions()`: Retrieves particle positions from data files.
- `show_initial_condition(projection='xy')`: Displays initial particle distribution.
- `make_movie(interval=40, repeat=False, projection='xy')`: Creates an animation of particle motion.
- `center_of_mass_plot()`: Plots center of mass evolution over time.
- `dispersion_plot()`: Plots dispersion of particles over time.
- `density_profile(snap=800, sep=10)`: Plots density profile at a specified snapshot.

### Package Dependencies

- `numpy`
- `matplotlib`
- `re`
Welcome to the Nbody wiki!

````markdown
  /$$$$$$   /$$$$$$   /$$$$$$  /$$      /$$  /$$$$$$ 
 /$$__  $$ /$$__  $$ /$$__  $$| $$$    /$$$ /$$__  $$
| $$  \__/| $$  \ $$| $$  \__/| $$$$  /$$$$| $$  \ $$
| $$      | $$  | $$|  $$$$$$ | $$ $$/$$ $$| $$  | $$
| $$      | $$  | $$ \____  $$| $$  $$$| $$| $$  | $$
| $$    $$| $$  | $$ /$$  \ $$| $$\  $ | $$| $$  | $$
|  $$$$$$/|  $$$$$$/|  $$$$$$/| $$ \/  | $$|  $$$$$$/
 \______/  \______/  \______/ |__/     |__/ \______/ 
                                                     
                                                     
                                                     
 /$$   /$$ /$$$$$$$   /$$$$$$  /$$$$$$$  /$$     /$$ 
| $$$ | $$| $$__  $$ /$$__  $$| $$__  $$|  $$   /$$/ 
| $$$$| $$| $$  \ $$| $$  \ $$| $$  \ $$ \  $$ /$$/  
| $$ $$ $$| $$$$$$$ | $$  | $$| $$  | $$  \  $$$$/   
| $$  $$$$| $$__  $$| $$  | $$| $$  | $$   \  $$/    
| $$\  $$$| $$  \ $$| $$  | $$| $$  | $$    | $$     
| $$ \  $$| $$$$$$$/|  $$$$$$/| $$$$$$$/    | $$     
|__/  \__/|_______/  \______/ |_______/     |__/     
````

## <a name="params"></a> Parameters File

The parameters of the N-body integration can be read in via a .txt file. 
An example for the format of the parameter file can be found [here](https://github.com/AlexGarcia623/Nbody/blob/main/default_simulation_params.txt) and a more detailed explanation of the parameters can be found [here](https://github.com/AlexGarcia623/Nbody/wiki/Simulation-Parameters)

## <a name="compile"></a>Compilation

The compilation of the code is straight-forward.
Simply `make all` in the directory containing the `main.c` file.
This will compile:

- main.c
- read_params.c

## <a name="running"></a>Running Nbody Integrator 

Steps to running the code:

1. [define the parameters](#params) for the integration.
1. [compile main.c](#compile)
1. execute `./main` with the name of your parameter file afterwords (e.g., `./main params.txt`)
    - The C code will read in the parameters file and assign variables accordingly
    - If you do not specify a file to read in the parameters [default_simulation_params.txt](https://github.com/AlexGarcia623/Nbody/blob/main/default_simulation_params.txt) will be used

## <a name="reading"></a>Reading Output

In order to save the output your parameter file needs to have the `save_output : True` Flag activated (see more on [parameters](https://github.com/AlexGarcia623/Nbody/wiki/Simulation-Parameters)).

### <a name="output"></a>Understanding the output

Each simulation creates output file when the `save_output : True` flag is activated.
This triggers a function inside of `main.c` to save the particle positions (probably should be more than positions) to a CSV file.
The format of the CSV file is as follows:

|  | X | Y | Z |
|--------|----------|----------|----------|
| Particle 1 |  X position  |  Y position   | Z position   |
| Particle 2 |  X position  |  Y position   | Z position   |
| ... | ... | ... | ... |


### Machine Reading

For your convenience, a python package is provided to read in the raw particle data at each time step.
See [Read Cosmo Nbody](https://github.com/AlexGarcia623/Nbody/wiki/Read-Cosmo-Nbody-Python-Package) documentation

## <a name="delete_output"></a>Deleting unneeded output

Done with your data? Need to clear out disk space? We provide a convenient [shell script](https://github.com/AlexGarcia623/Nbody/blob/main/clear_particle_data.sh) to remove data from your output directory.

You can run this script as normal (`./clear_partcile_data.sh`) then specify either (i) the directory you want to clear within `/output/` or (ii) the name of the file that you used to create your simulation with.

Example

````
./main my_params.txt
## need to have save_output : True flag on
## Saves to /output/my_params

./clear_particle_data.sh my_params.txt
## OR
./clear_particle_data.sh my_params
````

## Tests

The output of the tests is included in the files for this github repo.
I summarize the thought process behind each test on the [tests](https://github.com/AlexGarcia623/Nbody/wiki/Tests) page

- [Test 1](https://github.com/AlexGarcia623/Nbody/blob/main/Test1.ipynb) - Test of fiducial Nbody set-up
- [Test 2]() - Test of mock cosmology
- [Test 3](https://github.com/AlexGarcia623/Nbody/blob/main/Test3.ipynb) - Test of Baryonic Physics Model

## Possible Extensions

See our [Extensions](./extensions) page

## Known Bugs

- Parameter files with comments that start with anything less than two `#` will output as a simulation parameter (does not prevent compilation or running of simulation)
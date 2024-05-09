# Potential Future Extensions 

Due to a number of different factors, this project has a fairly modest scope.
However, it was constructed in such a manner that extensions to this project should be relatively feasible.
Here we list some project extensions that could be implemented and how we could consider implementing them.

## Machine Learning Application: Learning Cosmology and Feedback Parameters

Unintentionally, I made this simulation suite able to function as a bootleg [CAMELS](https://www.camel-simulations.org/).

Since the parameters files allow us to specify the assumed cosmological parameters and feedback parameters, it is entirely possible to systematically vary them. 
In particular, it would be a trivial effort to run a NxN grid (where N=3, for each cosmological/feedback parameter we allow to vary) of N-body simulations.

With the particle outputs (and the halo finder) it is a solved problem to train a neural network to [learn cosmological parameters](https://ui.adsabs.harvard.edu/abs/2024MNRAS.527..739R/abstract).
The methodology of Rose+(2024a) includes a Convolutional Neural Network (CNN) trained on a number of different realizations of the dark matter in the IllustrisTNG model.
Similarly [Rose+(2024b; including Garcia)](https://ui.adsabs.harvard.edu/abs/2024arXiv240500766R/abstract) demonstrates similar machine learning applications by varying over astrophysical and cosmological parameters.
With some modifications to the output of these N-body simulations, a very similar analysis could be run here.
While not a perfect one-to-one comparison, owing largely to the primitive nature of this final project, a density field could *technically* be reconstructed given the masses and positions of the simulation particles.

## Adding Hydrodynamics

Incorporating hydrodynamics into cosmological simulations adds a layer of complexity and realism that can significantly enhance our understanding of the universe's large-scale structure and evolution.
One approach to integrating hydrodynamics into cosmological simulations involves simulating the behavior of baryonic matter—such as gas, stars, and galaxies—alongside dark matter within the framework of gravitational interactions governed by general relativity.

At the heart of such simulations lies the Navier-Stokes equation, which describes the motion of fluids under the influence of various forces, including pressure gradients, viscous forces, and external gravitational fields.
Solving these equations numerically in a cosmological context requires sophisticated algorithms and computational resources due to the vast range of spatial scales and dynamic processes involved.

One common technique is to employ mesh-based methods like smoothed particle hydrodynamics (SPH) or grid-based methods such as adaptive mesh refinement (AMR) or moving mesh methods. 
These methods discretize the fluid properties onto a computational grid or set of particles, allowing for the evolution of the fluid's density, velocity, and pressure fields over time. 
Coupled with gravity solvers that account for both dark matter and baryonic matter, these hydrodynamical simulations can capture the complex interplay between gas dynamics, star formation, and galaxy evolution within a cosmological context.

However, challenges remain, particularly in accurately modeling processes such as gas cooling, star formation, and feedback mechanisms from supernovae and active galactic nuclei. 
These phenomena operate on scales much smaller than the typical resolution of cosmological simulations, necessitating the use of subgrid models to approximate their effects. 
Additionally, accounting for the impact of magnetic fields, cosmic rays, and other physical processes introduces further complexities that require careful consideration and parameterization.

Despite these challenges, incorporating hydrodynamics into cosmological simulations holds immense promise for advancing our understanding of galaxy formation, cosmic structure formation, and the interplay between baryonic and dark matter components in the universe. 
As computational power continues to increase and numerical methods become more sophisticated, future simulations are poised to provide unprecedented insights into the rich tapestry of cosmic evolution.
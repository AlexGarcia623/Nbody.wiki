# Test 1 - Fiducial Simulation Code

# Test 2 - "Cosmology"

# Test 3 - Modeling Baryonic Physics

In test 3, we demonstrate the phenomenological baryonic feedback prescription for our simulation.
Briefly, though our simulation is meant to be a realization of a dark matter density field, in reality there should be baryons impacting the density field.

The first galaxy simulations (e.g., [Springel et al. 2005](https://ui.adsabs.harvard.edu/abs/2005Natur.435..629S/abstract)) were Nbody DM-only simulations.
These first simulations overproduced massive galaxies.
The solution? Baryonic physics must be regulating the mass of galaxies.
The last ~20 years of galaxy evolution simulations have been nearly entirely dedicated to finding the most realistic way to remove matter from galaxies.

One such method of removing matter is through baryonic effects.
At the end of their lives, stars either explode is supernovae or release winds.
Both of these processes contribute to "baryonic feedback".
Mass is being moved through the galaxy -- sometimes even being ejected entirely.
Since DM is thought to interact only gravitationally, by moving (a lot of) baryons one can move the dark matter.

Current galaxy simulations are too low resolution (mass resolutions of, at best, ~1000s of $M_\odot$, at worst $10^9 M_\odot$) to resolve individual stars and stellar feedback events $^1$.
Therefore, stellar feedback is modeled with some phenomenological implementation.

This test is a demonstration of a type of phenomenological feedback within galaxies.

## Methodology of Feedback

If the particles are all densely packed (specifically, 5% of all particles are within 10% of the box width), we turn on feedback.
This is (at least in theory) equivalent to dense gas forming new stars.
We make an assumption of instantaneous feedback from very massive stars.
In reality, the feedback takes ~10 Myr, but we assume our timestep is > 10 Myr.

This feedback is just some prescribed acceleration radially outwards from the center of mass of the system.

I present the results and discussion of this feedback implementation in [Test3.ipynb](https://github.com/AlexGarcia623/Nbody/blob/main/Test3.ipynb)
________________
$^1$ however, see more recent work in explicit feedback models 
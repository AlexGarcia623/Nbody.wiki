# Test 1 - Fiducial Simulation Code

Test 1 is a check of many of the aspects of the code that will be factored in later in the project.

We check and discuss:
- the set-up for a uniform box
- the set-up for a merger
- the box wrapping 
- gravitational softening

See [Test1.ipynb](https://github.com/AlexGarcia623/Nbody/blob/main/Test1.ipynb)

# Test 2 - "Cosmology"

In this test, I examine the cosmology acceleration aspect of this code.

In order to actually implement cosmology, one would need to solve the friedmann equations.
However, in doing so one much also convert their simulation into co-moving coordinates.
While not a particularly difficult task, it is a highly time-consuming task that I did not leave myself enough time for.

Instead of solving the Friedmann equations, I implement a radial force from the center of the box.
This force starts at some fiducial value at snapshot 0 and then is decreased until timestep 2000 (to mimic an inflationary period).
From there the force is reduced to 1/300 of its initial power.
While not really physical, I hope that it apparent that this is somewhat physically motivated.

I test the "cosmology" on a uniform box-type simulation. 
I find that the additional radial force prevents the entire box from gravitational collapse as well as increases the fragmentation of the systems within the box.

See [Test2.ipynb](https://github.com/AlexGarcia623/Nbody/blob/main/Test2.ipynb)

## Methodology of Cosmological acceleration

Instead of a cosmological expansion, we have an `EXPANSION_FACTOR` variable in the C code.
It is implemented such that 

(0.3 / OMEGA_M) * (OMEGA_LAMBDA / 0.7) * (h / 0.7); 

$${\rm Expansion\ Factor} = C \left(\frac{0.3}{\Omega_m}\right)\left(\frac{\Omega_\Lambda}{0.7}\right)\left(\frac{h}{0.7}\right)$$

This is meant to mimic the physical impact that each of these variables have in the Universe.
If you have more matter (higher $\Omega_m$) compared to fiducial, expansion will be slowed down.
If you have a larger $\Omega_\Lambda$ (more dark energy) expansion should increase.
Similarly, if your expansion rate is higher than expansion should be more effective.

We tune $C$ to produce reasonable results (i.e., not blowing all of the particles to the corners) for the fiducial cosmology.

Next, we implement the timing of the expansion to be a linearly decreasing factor from snapshots 0 to 2000 from $100\%$ to $\sim3\times10^{-3}\%$.
Past snapshot 2000 it keeps this value of $3\times10^{-3}\%$.

This is meant to mimic an inflationary period at the beginning of the Universe, followed by constant expansion.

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

See [Test3.ipynb](https://github.com/AlexGarcia623/Nbody/blob/main/Test3.ipynb)

## Methodology of Feedback

If the particles are all densely packed (specifically, 5% of all particles are within 10% of the box width), we turn on feedback.
This is (at least in theory) equivalent to dense gas forming new stars.
We make an assumption of instantaneous feedback from very massive stars.
In reality, the feedback takes ~10 Myr, but we assume our timestep is > 10 Myr.

This feedback is just some prescribed acceleration radially outwards from the center of mass of the system.
________________
$^1$ however, see more recent work in explicit feedback models 
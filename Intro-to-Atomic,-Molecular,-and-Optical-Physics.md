# Start Here!


[This YouTube video](https://www.youtube.com/watch?v=8p6P-QTQM2M&t=522s) is a good introduction to the subject of ion trapping, with a lot of helpful visuals. In the rest of this document, I'll try to explain the subject in a bit more detail, as the video glosses over some topics (and some of the algebra). I will also include other relevant topics that aren't touched on in the video (like the details of our experiment). In general, I would also recommend reading Wikipedia, as a lot of the articles are maintained by actual AMO researchers at UCSB.

This document is intended to be accessible at the undergrad level, but assumes familiarity with electricity & magnetism and some familiarity with quantum mechanics.

# Doppler Cooling (i.e. Laser Cooling)

While trapping ions, we want them to have as little thermal motion as possible. Since temperature is a measure of this motion (or energy, if you prefer to think of it that way), the process of reducing the motion of atoms is usually referred to as "cooling". We can use lasers to achieve this goal, as interacting with photons will change the momentum of an atom/molecule.

Let us start with the simple case of an ion that is constrained to move in one dimension, x. As shown in the diagram, we have two lasers, one pointing in the positive x-direction and the other pointing in the negative x-direction. We then introduce an ion traveling in the positive x-direction (to the right). Both lasers are set at a frequency slightly below that of an electronic transition in the atom, $\omega_{L}$. 

<div align="center">
<img src="https://github.com/user-attachments/assets/136ef165-b36c-4cd5-91eb-08b7a3e53b4c" width=600>
</div>


> Electronic Transitions
>
> As we know from quantum mechanics, electrons within atoms have distinct, discreet energy levels. They can absorb photons to transition to a higher (excited) level, or release photons to transition down a lower energy level. The most stable configuration for an electron is in the ground state, or lowest energy state; higher energy states tend to be unstable, and atoms will usually return to the ground state after some amount of time.
> The uncertainty principle sets a fundamental limit on the precision of both the energy and lifetime of the excited state of atom. This effect is referred to as "lifetime broadening", and the result is that an electronic transition is defined by a distribution of energy values rather than a singular value. In the case of lifetime broadening, the distribution has a [Lorentzian shape](https://chem.libretexts.org/Bookshelves/Physical_and_Theoretical_Chemistry_Textbook_Maps/Supplemental_Modules_(Physical_and_Theoretical_Chemistry)/Spectroscopy/Fundamentals_of_Spectroscopy/Lineshape_Functions), but this is not particularly relevant to understanding the basic idea of doppler cooling. There are [other factors](https://en.wikipedia.org/wiki/Spectral_line_shape) that can affect the shape of a spectral line, but they aren't necessary for this topic either.

Since the frequency of the lasers is below that of an electronic transition, a stationary atom will not interact with either laser very often. However, our atom is traveling to the right, so the photons from the laser on the right will appear to be doppler shifted to a higher frequency $\omega_{L}'$ (blueshifted). Similarly, the photons from the laser on the left will appear to be doppler shifted to a lower frequency $\omega_{L}''$ (redshifted). As we can see in the absorption spectrum, the blueshifted photons are more likely to be absorbed, while the redshifted photons are less likely to be absorbed; thus, the ion will mostly absorb photons that are traveling directly opposite to its motion. 

<div align="center">
<img width="600" alt="Screenshot 2025-07-16 at 8 48 31 AM" src="https://github.com/user-attachments/assets/2c0dd78d-c61c-4b90-b895-0279f62957a5" />
</div>

Conservation of momentum requires that the total momentum of the system remains the same after a collision, so the ion must slow down after it absorbs a photon traveling to the left. Then, since the ion is now in an excited state, it will eventually undergo spontaneous emission; the ion will transition back to the ground state by emitting a photon in a random direction. Importantly, since the direction is random, the net effect over a large number of emissions is to leave the momentum of the ion unchanged. Thus, since the initial absorption reduces the ion's momentum, and the spontaneous emission doesn't change its momentum, the overall effect is to reduce the ion's momentum in the direction that it is traveling. 

<div align="center">
<img src="https://github.com/user-attachments/assets/efaab31f-ed21-4ddb-9bca-1c1ee8f50f52" width=600>
</div>

> Spontaneous Emission
>
> As mentioned above, spontaneous emission is the process through which a particle transitions from an excited state to a lower energy state. To do so, the particle emits a photon with energy equal to the difference in the energy levels, and the photon is emitted in a random direction. This is as much as one needs to know in order to understand doppler cooling - the reason that this process happens is explained by quantum electrodynamics (which you can read about [here](https://en.wikipedia.org/wiki/Spontaneous_emission)).

## Optical Molasses

Doppler cooling can be extended to three dimensions to produce a phenomenon known as optical molasses, through which particles can cooled to extremely low temperatures (e.g. in the microkelvin range). With one set of oppositely directed lasers for each spatial direction, the momentum of the particle is correspondingly reduced. Compared to its normal speed, a particle appears to be moving through "molasses", hence the name. [Wikipedia](https://en.wikipedia.org/wiki/Optical_molasses) has a nice visualization:  

<div align="center">
<img src="https://github.com/user-attachments/assets/18d1739e-41cd-4ff5-aec5-37c94b46147b" width=600>
</div>

## How it works in the Ion Trap

For a free particle, we need two cooling lasers for each degree of freedom that the particle has - otherwise the particle wouldn't actually get cooled. For example, let us revisit our idealized one dimensional scenario; if we had only one laser, we would continuously impart a negative momentum on the particle, and eventually the particle would start to get accelerated in the negative x-direction. 

However, in the ion trap itself, the particle is not free to move in all directions. As will be explained in the next section, the ions in the trap are confined by a harmonic potential. You can imagine this as a particle sitting at the bottom of a parabola. When an ion in the trap is hit by a laser, it is pushed against the "wall" that is the potential, and cannot leave the trap because it doesn't have enough energy to travel up the walls. Physically, the electric field pushes the particle in opposite direction of the laser, which keeps it in place. As a result of the trap "assisting" with keeping the particle in place, we can use one laser to cool an ion (in one direction) rather than two. This is the 422 nm blue-ish laser that you can see in the lab. In practice, this laser is split into two separate beams and directed at the ion from two different directions (radial and axial). These directions will be explained more later.

<div align="center">
<img width="600" src="https://github.com/user-attachments/assets/318432e9-8e3c-4f41-bf19-5e1215cbbded" />

*Radial and axial cooling of ions in a double well trap*
</div>

It is also important to note that molecules don't always decay directly from an excited state back to the ground state. In some cases, there is another possible (but less probable) energy state in between the two. Our lab uses Strontium ions ($\text{Sr}^{88+}$), which have the 422 nm "s" to "p" transitions mentioned above. These transitions happen rapidly (the excited state lasts for a time on the order of milliseconds), and keep the atom cold. However, about every 1 in 12 transitions results in the ion decaying from the "p" state to the slightly lower energy "d" state, which is undesirable. The "d" state is meta-stable, which means that it can last for a few seconds. While the atom is in this state, it can no longer absorb the 422 nm photons, and will stop getting cooled. To fix this issue, there is a second, near-IR laser at 1092 nm, which pushes the Strontium atoms from the "d" state back to the "p" state. This keeps the ions "bouncing" between the "s" and "p" states, just like we want.

<div align="center">
<img width="600" alt="image" src="https://github.com/user-attachments/assets/25bef2f4-5345-4a93-8138-bb0d8da8ff4a" />

*Simplified level structure diagram of* $Sr^{88+}$
</div>

## Sympathetic Cooling

If you are unfamiliar with the setup of our ion trap, you can skip this part and come back later. 

While the Strontium atom in the trap is directly cooled by the laser, we also want the molecule that we are studying to be cooled as well. Most molecules have a level structure that is not conducive to cooling, so they don't interact with the 422 nm laser (this is also why we can't see it using a camera). However, we can take advantage of the fact that the Strontium ion and the molecule form a Coulomb crystal inside the trap, and are therefore coupled together. The Coulomb crystal is one "object", such that cooling one of its internal parts will also cool the rest. This process is known as sympathetic cooling, and allows for the molecule in the trap to be cooled by simply cooling the strontium itself.

# Ion Trap

## Earnshaw Theorem

Before we discuss how to trap ions, it is important to understand why we cannot use solely an electrostatic field to do so. The result is known as the Earnshaw Theorem, which states that there are no points of stable equilibrium in an electrostatic field.  We can derive the result from Gauss's Law, which states that the divergence of an electric field in free space must be zero:

<div align="center">

$\nabla \cdot \vec{E}=\frac{\rho}{\epsilon_{0}},\quad \rho=0\implies \nabla \cdot \vec{E}=0$

</div>


The electric field is also defined to be the negative gradient of the scalar potential:

<div align="center">

$\vec{E}=-\nabla \varphi$

</div>

We can further restrict the properties of the electric field in free space by combining Gauss's Law with the definition of the electric field:

<div align="center">

$\nabla \cdot(-\nabla \varphi)=0\implies \nabla^{2}\varphi=0$

</div>

If we write out the equation explicitly, we see that:

<div align="center">

$\frac{ \partial^{2}\varphi }{ \partial x^{2} } +\frac{ \partial^{2}\varphi }{ \partial y^{2} } +\frac{ \partial^{2}\varphi }{ \partial z^{2} } =0$

</div>

Thus, all of the second derivatives of the electric potential must sum to zero. This means that there must either be no electric potential (which would not be useful), or that the second derivatives must have opposite signs. At a point of equilibrium, the latter scenario corresponds to a saddle point, which is not stable in all directions. Even slowly moving atoms do not stay in one place, and would therefore fly out of any "trap" composed of only electrostatic fields.

<div align="center">
<img width=600 src="https://github.com/user-attachments/assets/be90d14c-95dd-4ef9-9327-105bfefea671" />

*A saddle point*
</div>

One can also think of the theorem more conceptually. That is, the only way to keep a charged particle in a stable electrostatic equilibrium is for all of the electric field lines to point radially inward towards the equilibrium point. However, the only field that looks like this is a that of negative point charge, which is not possible in free space. Thus, an electrostatic field will always have at least one direction that is unstable, such that a charge traveling in that direction would experience a force pushing it away from equilibrium.

## (Linear) Paul Trap

In general, a Paul trap (quadrupole ion trap) uses an oscillating quadrupole field combined with a static field generated by two end caps to trap an ion. The 3d Paul trap consists of a hyperbolic ring electrode and two hyperbolic end caps, as pictured below.

<div align="center">
<img width=500 src="https://github.com/user-attachments/assets/26231afc-2460-481a-9cc8-87d246d49eeb" />
</div>

More relevant to us, however, is the linear Paul trap. This variation uses four cylindrical rods placed at the corners of a square to generate the quadrupole field, in which the adjacent corners are oppositely charged with an alternating current. The quadrupole field confines the radial motion of the ions (i.e. within the x-y plane). Two cylindrical end caps charged with a direct current confine the axial motion of the ions (i.e. in the z-direction). The setup looks like the following:

<div align="center">
<img width=600 src="https://github.com/user-attachments/assets/b80815f2-3b22-4e18-b41a-26b0a0703dd6" />
</div>

> Cylindrical Rods
>
> As you might see in some other sources, the ideal shape of the rods that form the quadrupole is technically hyperbolic (rather than cylindrical). However, the cylindrical rods also create a quadrupole field that is good enough for trapping, so we use them due to their ease of machining. You can think of the cylindrical rods as a very good approximation to hyperbolic rods (as far as the electric field is concerned). 

To understand quantitatively why the ions are trapped, we will first find the electric field generated by the rods, and then use the result to find the potential. Then, we will superpose the potential of the rods with the potential of the end caps, and use the resulting potential to find the equations of motion of the trapped ions.

### The Quadrupole

First, we can find the electric field of a cylinder using Gauss's Law:

<div align="center">

$\oint \vec{E}\cdot d\vec{A}=\frac{q_{enc}}{\epsilon_{0}}$

</div>

Since a cylinder is rotationally symmetric about its axis, its electric field must share the same symmetry. That is, if we rotate the cylinder, we are dealing with the same physical scenario as before, so the electric field must be the same. This symmetry rules out any "kinks" in the electric field, which must therefore point radially outward. Thus, if we choose a cylinder as our Gaussian surface, the electric field will always be parallel to the normal vector of the surface. We can therefore get rid of the dot product, such that we are left with:

<div align="center">

$\oint \left| \vec{E} \right| dA=\frac{q_{enc}}{\epsilon_{0}}$

</div>

Furthermore, since the magnitude of the electric field will only depend on the radius, we can take it out of the integral. We have:

<div align="center">

$\left| \vec{E} \right| \oint dA=\frac{q_{enc}}{\epsilon_{0}}\implies \left| \vec{E} \right| A=\frac{q_{enc}}{\epsilon_{0}}$

</div>

Our Gaussian surface has radius $\rho$ and length $L$. The rod has radius $d$, length $L$, and surface charge density $\sigma$, such that:

<div align="center">

$\left| \vec{E} \right| (2\pi \rho L)=\frac{2\pi Ld\sigma}{\epsilon_{0}}$

</div>

Then, in cylindrical coordinates, the electric field is given by:

<div align="center">

$\vec{E}=\frac{\sigma d}{\epsilon_{0}\rho}\hat{\rho}$

</div>

Next, we recall that the potential associated with an electric field is given by:

<div align="center">

$\varphi(\vec{r})=\int \vec{E}\cdot d\vec{r}$

</div>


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

If we choose our path to be radially outward, the integral becomes:

<div align="center">

$\varphi(\vec{r})=\int_{\rho}^{d}\left( \frac{\sigma d}{\epsilon_{0}\rho'}\hat{\rho}' \right)\cdot \hat{\rho}'d\rho'=-\frac{\sigma d}{\epsilon_{0}}\int_{d}^{\rho} \frac{1}{\rho'}d\rho'=-\frac{\sigma d}{\epsilon_{0}}(\ln \rho-\ln d)=-\frac{\sigma d}{\epsilon_{0}}\ln\left( \frac{\rho}{d} \right)$

</div>

We can also write this as is done in the video (note that $\varphi$ is only a function of $\rho$):

<div align="center">

$\varphi(\rho)=-\frac{\sigma d}{2\epsilon_{0}}\ln\left( \frac{\rho^{2}}{d^{2}} \right)\implies \varphi(x,y)=-\frac{\sigma d}{2\epsilon_{0}}\ln\left( \frac{x^{2}+y^{2}}{d^{2}} \right)$

</div>

Now, we consider all of the rods together, with the origin placed at the center of the square. We will now align the y-axis with rods $A$ and $C$, while the x-axis is aligned with rods $B$ and $D$. If $a$ is the distance between the origin and the center of the rods, then the potential due to rod $A$ is:

<div align="center">

$\varphi_{A}=\frac{V_{0}}{4}\cos(\Omega t)\left[ \ln\left( \frac{x^{2}+(y-a)^{2}}{d^{2}} \right)+1 \right] =\frac{V_{0}}{4}\cos(\Omega t)\left[ \ln\left( \frac{x^{2}+(y-a)^{2}}{a^{2}} \right)+2\ln\left( \frac{a}{d} \right)+1 \right]$

</div>

Here, we have essentially renamed the quantity $\frac{\sigma d}{\epsilon_{0}}\equiv \frac{V_{0}}{2}$, and you should check that the dimensions are correct. We can similarly compute the potential for the other rods:

<div align="center">

$\varphi_{B}=-\frac{V_{0}}{4}\cos(\Omega t)\left[ \ln\left( \frac{(x-a)^{2}+y^{2}}{a^{2}} \right)+2\ln\left( \frac{a}{d} \right)+1 \right]$

</div>

<div align="center">

$\varphi_{C}=\frac{V_{0}}{4}\cos(\Omega t)\left[ \ln\left( \frac{x^{2}+(y+a)^{2}}{a^{2}} \right)+2\ln\left( \frac{a}{d} \right)+1 \right]$

</div>

<div align="center">

$\varphi_{D}=-\frac{V_{0}}{4}\cos(\Omega t)\left[ \ln\left( \frac{(x+a)^{2}+y^{2}}{a^{2}} \right)+2\ln\left( \frac{a}{d} \right)+1 \right]$

</div>

The sum of these potentials will be the total potential due to the quadrupole:

<div align="center">

$\small\varphi_{quad}=\frac{V_{0}}{4}\cos(\Omega t)\left[ \ln\left( \frac{x^{2}+(y-a)^{2}}{a^{2}} \right)+\ln\left( \frac{x^{2}+(y+a)^{2}}{a^{2}} \right)- \ln\left( \frac{(x-a)^{2}+y^{2}}{a^{2}} \right)-\ln\left( \frac{(x+a)^{2}+y^{2}}{a^{2}} \right)\right]$

</div>

To get a more workable expression, we will assume that the ion stays close to the origin, i.e. $\left| \frac{x}{a} \right|,\left| \frac{y}{a} \right|\ll 1$. We can now Taylor expand to second order:

<div align="center">

$\ln\left( \frac{x^{2}+(y-a)^{2}}{a^{2}} \right)=\ln \left( \frac{x^{2}}{a^{2}}+\frac{y^{2}-2ay+a^{2}}{a^{2}} \right)$

</div>

Let $\frac{x}{a}\equiv \alpha$ and $\frac{y}{a}\equiv \beta$, such that:

<div align="center">

$\ln\left( \frac{x^{2}+(y-a)^{2}}{a^{2}} \right)=\ln(\alpha^{2}+\beta^{2}-2\beta+1)$

</div>

If we then define $\gamma=\alpha^{2}+\beta^{2}-2\beta$, we have:

<div align="center">

$\ln(\gamma+1)\approx \gamma-\frac{\gamma^{2}}{2}+\frac{\gamma^{3}}{3}+\dots$

</div>

Since we are expanding to second order in $\alpha$ and $\beta$, we can discard higher order terms. In particular, $\gamma^{2}$ will result in terms that are higher than second order, except for $4\beta^{2}$. Thus,

<div align="center">

$\ln(\gamma+1)\approx \alpha^{2}+\beta^{2}-2\beta-2\beta^{2}=\alpha^{2}-\beta^{2}-2\beta$

</div>

We therefore have:

<div align="center">

$\ln\left( \frac{x^{2}+(y-a)^{2}}{a^{2}} \right)\approx\left( \frac{x}{a} \right)^{2}-\left( \frac{y}{a} \right)^{2}-2\left( \frac{y}{a} \right)$

</div>

Next, we can extrapolate the expansions for the other terms from the original one:

<div align="center">

$\ln\left( \frac{x^{2}+(y+a)^{2}}{a^{2}} \right)=\ln(\alpha^{2}+\beta^{2}+2\beta+1)\approx\left( \frac{x}{a} \right)^{2}-\left( \frac{y}{a} \right)^{2}+2\left( \frac{y}{a} \right)$

</div>

<div align="center">

$- \ln\left( \frac{(x-a)^{2}+y^{2}}{a^{2}} \right)=-\ln(\alpha^{2}-2\alpha+\beta^{2}+1)\approx\left( \frac{x}{a} \right)^{2}-\left( \frac{y}{a} \right)^{2}+2\left( \frac{x}{a} \right)$

</div>

<div align="center">

$-\ln\left( \frac{(x+a)^{2}+y^{2}}{a^{2}} \right)=-\ln(\alpha^{2}+2\alpha+\beta^{2}+1)\approx\left( \frac{x}{a} \right)^{2}-\left( \frac{y}{a} \right)^{2}-2\left( \frac{x}{a} \right)$

</div>

If we add all the terms together, we get:

<div align="center">

$\varphi_{quad}=\frac{V_{0}}{4}\cos(\Omega t)\left[ 4\left( \frac{x^{2}-y^{2}}{a^{2}} \right) \right] \implies \varphi_{quad}=V_{0}\cos(\Omega t)\left( \frac{x^{2}-y^{2}}{a^{2}} \right)$

</div>

I would refer to the video for a nice visualization of this potential, which could be referred to as some kind of "oscillating saddle".

### The end caps

If the two end caps are supplied with a constant potential $V_{c}$ and separated by a distance $L$, the potential between them can be approximated by:

<div align="center">

$\varphi_{z}=\frac{V_{c}\alpha}{L^{2}}\left[ z^{2}+\frac{1}{2}(x^{2}-y^{2}) \right]$

</div>

Where $\alpha$ is a dimensionless parameter. In the z-direction in particular, we would refer to this as a "harmonic potential", as the result of applying it will be simple harmonic motion.

### The superposition

The total potential generated by the trap is given by:

<div align="center">

$\varphi_{t}=\varphi_{quad}+\varphi_{z}=V_{0}\cos(\Omega t)\left( \frac{x^{2}-y^{2}}{a^{2}} \right)+\frac{V_{c}\alpha}{L^{2}}\left[ z^{2}+\frac{1}{2}(x^{2}-y^{2}) \right]$

</div>

We can find the equations of motion from the force acting on a charge in the trap:

<div align="center">

$\vec{F}=e\vec{E}=e(-\nabla \varphi_{t})\implies m\ddot{\vec{r}}+e\nabla \varphi_{t}=0$

</div>

The gradient of the potential is:

<div align="center">

$\nabla \varphi_{t}=\frac{ \partial \varphi_{t} }{ \partial x } \hat{x}+\frac{ \partial  \varphi_{t} }{ \partial y } \hat{y}+\frac{ \partial \varphi_{t} }{ \partial z } \hat{z}$

</div>

Where:

<div align="center">

$\frac{ \partial \varphi_{t} }{ \partial x } =2V_{0}\cos(\Omega t)\left( \frac{x}{a^{2}} \right)+\frac{V_{c}\alpha}{L^{2}}x$

</div>

<div align="center">

$\frac{ \partial \varphi_{t} }{ \partial y } =-2V_{0}\cos(\Omega t)\left( \frac{y}{a^{2}} \right)-\frac{V_{c}\alpha}{L^{2}}y$

</div>

<div align="center">

$\frac{ \partial \varphi_{t} }{ \partial z } =\frac{2V_{c}\alpha}{L^{2}}z$

</div>

The equations of motion are therefore:

<div align="center">

$m\ddot{x}+\left[\frac{4e\alpha V_{c}}{L^{2}}+ \frac{2eV_{0}\cos(\Omega t)}{a^{2}} \right] x=0$

</div>

<div align="center">

$m\ddot{y}+\left[ -\frac{4e\alpha V_{c}}{L^{2}}-\frac{2eV_{0}\cos(\Omega t)}{a^{2}} \right]y=0$

</div>

<div align="center">

$m\ddot{z}+\frac{8e\alpha V_{c}}{L^{2}}z=0$

</div>

These equations end up being more useful if write them in terms of dimensionless parameters. In particular, let us introduce the parameters $\zeta_{x}=-\zeta_{y}=\zeta_{z}=\frac{16e\alpha V_{c}}{mL^{2}\Omega^{2}}$ and $\xi_{x}=-\xi_{y}=-\frac{e V_{0}}{ma^{2}\Omega^{2}}$. If we make the appropriate substitutions, we are left with:

<div align="center">

$\ddot{x}+\frac{\Omega^{2}}{4}\left[ \zeta_{x}-2\xi_{x} \cos(\Omega t) \right] x=0$

</div>

<div align="center">

$\ddot{y}+\frac{\Omega^{2}}{4}\left[ \zeta_{y}-2\xi_{y}\cos(\Omega t) \right] y=0$

</div>

<div align="center">

$\ddot{z}+\frac{\zeta_{z}\Omega^{2}}{2}z=0$

</div>

The equations of motion for the x and y directions are known as the Mathieu equations, which I will not go into the details of solving. The important characteristic of these equations is that within a certain range of the parameters $\zeta$ and $\xi$, the trap will be stable and the ions will move in closed orbits in the x-y plane. In the z-direction, we have a simple harmonic oscillator with frequency $\omega_{z}=\Omega \sqrt{ \frac{\zeta_{z}}{2} }$, such that the total effect of the ion trap is to keep a particle within the trap for at least some period of time. It is important to note that the trap does not keep the particle fixed in place, but rather constrains it move it a small region of space.

In general, you shouldn't worry about the specific values of the constants here, as it possible to define them differently. The important characteristic of these equations is that there are known parameters that we can control in the lab to ensure that the trap works as desired.

# Mass Spectrometry

One piece of data that we might like to know about atoms is their mass-to-charge ratio. For example, some ions have various isotopes, and we would like to know the relative abundance of each one. Since each ion will have the same charge, but a different mass, we simply use Newton's second law to figure out which ions are which. 

In particular, if the ions all start on the same trajectory, we can deflect them using some combination of electric and magnetic fields. The force due to these fields is given by:

<div align="center">

$\vec{F}=q\vec{E}+q\vec{v}\times \vec{B}=q(\vec{E}+\vec{v}\times \vec{B})$

</div>

And, since $\vec{F}=m\vec{a}$, we have:

<div align="center">

$m\vec{a}=q(\vec{E}+\vec{v}\times \vec{B})\implies \left( \frac{m}{q} \right)\vec{a}=\vec{E}+\vec{v}\times \vec{B}$

</div>

Thus, the acceleration of each charge is modulated by the mass-to-charge ratio $\frac{m}{q}$, so we can separate each isotope into distinct trajectories and then detect them. A basic setup would look like the following:

<div align="center">
<img width=600 alt="image" src="https://github.com/user-attachments/assets/3296fc1c-477b-4daf-92fe-1e9209868769" />
</div>

In general, one would perform some kind of ionization, and then accelerate the ions through a voltage. The ions then enter a magnetic field, where the lighter ions are deflected more than heavier ones. 

> Sector Mass Spectrometers
>
> Mass spectrometers that use a combination of static electric and magnetic fields (as discussed above) are often referred to as sector mass spectrometers. Commonly, a combination of electric and magnetic fields are used. 
>
> One interesting setup is to have a region of perpendicular electric and magnetic fields, such that the forces from either field point in exactly opposite directions. In this case, it is possible to have net force of zero, such that $q\vec{E}+q\vec{v}\times \vec{B}=\vec{0}$. This condition requires that $v=\frac{E}{B}$, and we know that any ion that satisfies this condition will travel in a straight line. Thus, if we set up a filter that only allows the passage of ions traveling in a straight line, we can work backwards and figure out its mass (since we control all the parameters of the spectrometer).

## Quadrupole Mass Analyzer

Another important tool for sorting particles by mass is the quadrupole mass analyzer, which operates on the same principle as the quadrupole trap. With an oscillating quadrupole field, particular ions will have stable trajectories, and this fact can be used to select for ions of a specific mass.

Unlike the quadrupole trap, the mass analyzer has no end caps, so the ions are free to move through it in the axial direction. As discussed in the [(Linear) Paul Trap](#linear-paul-trap) section, there is a particular region of stability governed by the parameters of the trap. Importantly, these trap parameters depend on mass, such that a similar geometry can be used to select for mass (with all of the other parameters controlled). Qualitatively, ions that are too heavy will not be given enough momentum to stabilize their trajectory, while ions that are too light will be given too much momentum and subsequently flung out of the trap. 

In our case, we mainly use the mass analyzer to load ions into the trap, rather than for spectroscopy. The process of ionization produces multiple different isotopes and fragments, but we only want $\text{Sr}^{88+}$ and the desired analyte molecule to enter the trap. The quadrupole analyzer filters everything else out.

<div align="center">
<img width=600 src="https://github.com/user-attachments/assets/cfa20cca-2213-4cae-a50e-bdd682701eaf" />
</div>

# Ionization

In order to study ions, we first need to produce them. There are a variety of techniques that can be used to do so, with the most simple example (that you might see in a chemistry class, perhaps) being electron ionization. While our group doesn't actually use this technique, the basic principles are similar and therefore worthy of a brief explanation. 

## Electron Ionization

The process of electron ionization produces positively charged ions by sending a beam of high energy electrons at a target particle. If an electron gets close enough to the target particle, it can interact with the particle's electron cloud and transfer some of its kinetic energy to the cloud. Then, if enough energy is transferred, it is possible for one of the target's valence electrons to be ejected. After losing an electron, the target particle becomes a positively charged ion. A basic schematic of the process would look like the following:

<div align="center">
<img width=600 src="https://github.com/user-attachments/assets/3a3cb310-0341-4600-b4ae-bff78ea3d469" />
</div>

Target particles (analyte) are loaded into the ionization chamber, where high energy electrons are produced by heating up a metal wire filament. The chamber also has a magnetic field running through it, which causes the electrons to travel in helical path; in turn, this path increases the amount of time that the electrons spend in the chamber and therefore also the likelihood of colliding with an analyte molecule. Finally, a slightly positive electron trap collects the unused electrons on the opposite side of the trap.

In the middle of the chamber, electrons interact with the analyte molecules and produce the desired ions. A repulsive electrode is used to push the ions out of the chamber for subsequent analysis. 

## Loading the trap

There are two types of ions that we need to produce for the trap: the analyte ion that we want to study, and the $\text{Sr}^{88+}$ ions, which are used to cool down and image the analyte ion. The Strontium ions are produced by shining a laser at a piece of solid Strontium, which ejects ions from the metal. While this is not exactly the photoelectric effect (which refers to the ejection of electrons in particular), the principle behind it is similar.  

Meanwhile, the analyte molecules usually start as a liquid, which is then heated up and evaporated. Once in the gaseous phase, the molecules are put into contact with a heated filament that ionizes and fragments them. In either case (Strontium or molecule), we don't have to worry about the extra "junk" that is produced, as the mass filter will ensure that only the correct particles make it into the trap. 

In order for the particles to be sent into the trap in the first place, they must have some kinetic energy. However, without any interference, they will fly right out of the trap, as their energy is greater than the top of the potential well. (Imagine a dip in the ground; in the absence of friction, if a ball starts at the top and rolls down, it will roll up and out of the dip due to conservation of energy). Thus, we need to slow the particles down somehow. We can do so by adding a buffer gas of neon in a separate region before the trap, which will collide with the particles being loaded and reduce their kinetic energy. The incoming particles are much heavier than the gas, so they lose energy without changing direction (kind of like air resistance on a car or other macroscopic object). Also, while some Ne will make it into the trap, it will get pumped out before measurements are taken.

The trap itself is essentially inside a box within a box, with the innermost part cooled to 7K and under a vacuum of around $10^{-8}\text{ Torr}$. The trap must be cold and under vacuum to prevent large numbers of random molecules from colliding with the trapped ions and knocking them out of the trap.

The specifics of the trap are described in great detail in [this paper](https://pubs.aip.org/aip/rsi/article/94/7/075105/2903543/A-cryogenic-ion-trap-for-single-molecule). Schematically, it looks like this:

<div align="center">
<img width=600 src="https://github.com/user-attachments/assets/80b89dd3-75f3-42ea-b1e4-817d9fdead99" />
</div>

# Infrared Spectroscopy

While mass spectroscopy and related techniques are useful for measuring or filtering particles based on their mass, those techniques don't tell us anything about the structure of the particles themselves. To learn about the structure of the molecules, we can use a technique known as infrared (IR) spectroscopy. 

IR spectroscopy relies on the fact that atoms inside molecules are coupled together, and often behave similarly to springs when excited. The various modes of vibration have characteristic resonant frequencies that fall within the IR range, and thus can be excited by IR radiation. Various functional groups, such as an $\text{OH}$ group, have distinct frequencies, so IR spectroscopy can be useful for determining the structure of a molecule. Typically, a wide range of radiation is sent through the molecule, and an absorption (or transmittance) spectrum is plotted. By analyzing the peaks (or troughs) of the spectrum, you can learn about the functional groups and structure within an atom. Below is an example spectrum:

<div align="center">
<img width=600 src="https://github.com/user-attachments/assets/8e519457-1608-4a99-8ace-aa9b38d35996" />
</div>

It is important to note that while the same principles apply to our experiment, we cannot directly perform infrared spectroscopy on a single molecule. Simply put, a single molecule does not produce anywhere near enough photons to detect. (It's not even close - you would need a macroscopic sample, on the order of $10^{16}$ or more molecules to detect anything). The techniques that can be used on a single molecule will be detailed in the next sections.

# Action spectroscopy

Since we are unable to directly perform IR spectroscopy on a single molecule due to the lack of photons, we need to employ a different method for detecting vibrational transitions in a trapped molecule. Rather than measuring the photons from the vibrational transitions directly, we can use various techniques to indirectly indicate when a transition is excited (i.e. an "event" occurs). This is what we refer to as action spectroscopy. 

There are some features that are common to the different methods of action spectroscopy. We always start by co-trapping at least one Strontium ion with the molecule we wish to study. The molecule is sympathetically cooled by the Strontium, which is itself cooled by the 422 and 1092 nm lasers described in the cooling section. Since the Strontium ion is emitting photons as it absorbs them, it will fluoresce; a fraction of these photons are captured, with 30% of the captured photons going to a charge-coupled device (CCD) camera and the other 70% going to a photomultiplier (PMT). Both of these devices are used to image the Strontium ion (and therefore molecule) in different ways. 

> Photomultiplier Tube
>
> A PMT is a device that detects photons through the emission of electrons. In particular, an incoming photon will strike a photocathode, which then releases electrons via the photoelectric effect. These electrons then strike a series of dynodes, which are electrodes of subsequently increasing potential. Each collision with a dynode releases more electrons (via secondary emission), so the combined effect of the apparatus is to multiply the number of electrons greatly (often by a factor of $10^{6}-10^{8}$). At the end of the dynode chain is an anode, which receives enough electrons for an appreciable current to be formed. Thus, a current can be detected from a very small number of photons. 

<div align="center">
<img width=600 src="https://github.com/user-attachments/assets/c60f39c2-29f8-46c0-bb92-4669a12c426f" />

*Schematic of a PMT*
</div>

Furthermore, the state and mass of the molecule under study are probed by what we call a "tickle". This technique relies on the fact that the Coulomb crystal in the trap has a particular secular (resonant) frequency that is determined by the mass of the crystal's constituent parts. (The crystal behaves like a coupled oscillator). To "tickle" the crystal, an alternating voltage is applied between the end caps of the quadrupole trap, which causes the crystal to vibrate when the frequency of the tickle matches the secular frequency of the crystal. Since the mass of the Strontium is known, the mass of the molecule in the trap can be determined from the secular frequency of the crystal. When looking at the view from the camera, you can see when the Crystal is being tickled at the secular frequency; the Strontium will appear to be blurred in a horizontal line due to its movement.

> Coulomb Crystals
>
> A Coulomb crystal is a phase of matter that is formed within ion traps, where the repulsive force from the charged particles in the trap is balanced by the confining electric field of the trap. The particles in the crystal have a much greater spacing than a traditional crystal, but behave similarly to one, hence the name. The key idea is that if the trap is unperturbed, there will be one "object" (crystal) sitting inside.

<div align="center">
<img width=600 src="https://github.com/user-attachments/assets/15f4bd41-05d1-49e7-b634-0c6449101920" />

*Examples of a Coulomb Crystal*
</div>

The other important part of the tickle is that the doppler effect comes into play when the Strontium starts moving. Since the doppler effect depends on velocity, the photons emitted from the Strontium will change frequency based on the phase of the oscillation that they are in (e.g. the frequency will be closest to 422 nm at the maximum amplitude of oscillation, since that is where velocity is minimum). If the crystal is intact, the pattern of fluorescence (which is measured by the PMT) should match the oscillating voltage (since the voltage drives the oscillation). To check this, there is a lock-in amplifier that measures the correlation between the voltage output and the fluorescence measured by the PMT; if the correlation drops below a certain threshold, the crystal must have been altered in some way (see the next few sections), and we know that an event has occurred. 

### GIF SHOULD GO HERE

Like with IR spectroscopy, vibrational excitations in the molecule are achieved with a mid-IR laser. By checking for the occurrence of an event, we can indirectly determine when the IR light is being absorbed by the molecule, and create a characteristic spectrum. Since we can observe the atom non-destructively for long periods of time, we can see rarer transitions and create precise spectra.

## Tagging Spectroscopy

The first version of the experiment used inert gas "tags" to measure the behavior of a Tropylium ($\text{Tr}^{+})$ molecule. A mixture of helium and nitrogen were pumped into the trapping region, which would eventually result in an $\text{N}_{2}$ molecule weakly adhering to (tagging) the $\text{Tr}^{+}$. The tickle was set to the secular frequency of the crystal containing the tagged molecule. Then, when the $\text{Tr}^{+}$ vibrated due to the IR laser, the tag would get kicked off, and the secular frequency of the crystal would be altered. As described above, this would cause the new crystal to stop vibrating, which would be detected by the lock-in amplifier. By sweeping through a range of frequencies, a vibrational spectrum of the $\text{Tr}^{+}$ molecule was obtained.

While certainly a decent method for single-molecule analysis, this technique has a few problems. The first (albeit minor) problem is that the tag is perturbative, such that the spectrum of the tagged molecule is slightly shifted. The major problem is that the resolution of the spectrum is limited by the tags; the de-tagging process occurs on the order of picoseconds, so the measurement time (and therefore resolution) is limited. Due to this limitation, the rotational spectrum (which is contained within the vibrational spectrum) of the molecule cannot be obtained from tagging spectroscopy. A rotational spectrum is a very important result, as it can allow you to determine the moments of inertia of a molecule, and therefore its shape. The shape of an unknown molecule is a crucial piece of information in determining its identity, which led the group to move on to a more sophisticated technique known as Inelastic Recoil Spectroscopy (IRS). 

The tagging experiment was an important stepping stone to the IRS experiment, and [this paper](https://www.nature.com/articles/s41586-023-06351-7) covers it in more detail.

## Leak Out Spectroscopy (LOS)

While not used in our lab, LOS is another important stepping stone to the method of IRS (and operates using similar principles). We again have ions in a Coulomb crystal within a quadrupole trap, but the potential of the trap is modified such that the barrier is slightly lower on one side. Like before, the molecule is vibrationally excited with an IR laser, but the crystal remains unchanged. Then, a buffer gas of nitrogen at around 40K is then pumped into the trap, and is able to collide with the molecule being studied. Most collisions will be elastic, in that only kinetic energy is transferred between the molecules, but this energy is not sufficient to knock the molecule out of the trap (due to the mass difference). However, some collisions will be inelastic, and will result in the transfer of vibrational energy to kinetic energy. After undergoing an inelastic collision, the molecule has enough energy to exit the trap, where it is then detected (and destroyed). The precision of this method is sufficient to resolve both the vibrational and rotational transitions, which can be used to create a ro-vibrational spectrum. The downside here is that this method is destructive, as the ions must be destroyed to be imaged by the detector. However, this experiment is still very important, and you can read it more about it in [this paper](https://arxiv.org/pdf/2209.13660).

<div align="center">
<img width=500 src="https://github.com/user-attachments/assets/906ceae6-06b8-4d92-8a6b-e1fbc895d412" />
</div>

## Inelastic Recoil Spectroscopy (IRS)

The success of LOS leads us to IRS - we want to obtain the ro-vibrational spectrum of a molecule without destroying it. There actually two methods that can be used to do so; one uses a double-well configuration, while the other uses a single well.

The double well configuration is exactly what it sounds like; instead of having a potential barrier that is slightly lower on one side, we instead split the well into two halves with a lower barrier in the middle. This split is achieved with an additional electrode in the middle of the trap. On one side of the well, the molecular ion under study is loaded together with one or two strontium atoms. Similarly to previous experiments, the strontium performs sympathetic cooling on the molecule, and also allows us to visually image it. The other well in the trap is loaded with a single strontium ion. We use a buffer gas of helium at 10K, and the inelastic collisions of the He with a vibrationally excited molecular ion provide enough energy for the ion to be pushed to the other side of the trap. The amount of time taken for the molecule to flip sides is used to estimate a rate of flipping, which can then be used to plot a spectrum. This process is described in more detail in [this paper](https://journals.aps.org/pra/abstract/10.1103/PhysRevA.108.062819). Note that this configuration was set aside in favor of the single well configuration, as the single well turned out to be more straightforward and to have a faster data acquisition cycle.

<div align="center">
<img width=500 src="https://github.com/user-attachments/assets/aba415db-ee12-40ed-80e9-cdeeea985aa6" />
</div>

Here is an actual picture of atoms/molecules in the double well trap:

<div align="center">
<img width=600 src="https://github.com/user-attachments/assets/90f803bb-0fbb-457b-a536-6d65d1851f19" />
</div>

The single well configuration is very similar to that of tagging spectroscopy, just without the tags. Instead of a vibrationally excited ion kicking off a tag, inelastic collisions with the 10K helium buffer gas knock the vibrationally excited ion out of the Coulomb crystal (but not the trap). When the molecule leaves the crystal, its secular frequency changes, and the loss of correlation between the tickle and fluorescence is once again recorded by the lock-in amplifier. While the molecular ion will naturally undergo spontaneous emission and return to the Coulomb crystal, collisions with the buffer gas serve to accelerate the process by kinetically cooling the molecule. It is important to note that the molecular ion is at a temperature in the ~ mK range while inside the crystal, but at a much higher ~1000K when outside the crystal. Thus, it is possible for the buffer gas to both knock the molecule out of the crystal and cool it down (back into the crystal), despite the similar nature of both collisions. The amount of time taken for the molecule to recoil can then be used to plot the characteristic ro-vibrational spectrum, hence the name IRS. While the single well setup is also described in the previously mentioned paper, it is the sole focus of this [more recent paper](https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.134.153002). In this paper, the ro-vibrational spectrum of the molecule is resolved for the first time, so the information is more recent and more relevant to current experiments.
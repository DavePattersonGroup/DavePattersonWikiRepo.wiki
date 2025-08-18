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


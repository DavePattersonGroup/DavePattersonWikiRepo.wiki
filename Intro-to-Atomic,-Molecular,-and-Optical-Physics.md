# Start Here!


[This YouTube video](https://www.youtube.com/watch?v=8p6P-QTQM2M&t=522s) is a good introduction to the subject of ion trapping, with a lot of helpful visuals. In the rest of this document, I'll try to explain the subject in a bit more detail, as the video glosses over some topics (and some of the algebra). I will also include other relevant topics that aren't touched on in the video (like the details of our experiment). In general, I would also recommend reading Wikipedia, as a lot of the articles are maintained by actual AMO researchers at UCSB.

This document is intended to be accessible at the undergrad level, but assumes familiarity with electricity & magnetism and some familiarity with quantum mechanics.

# Doppler Cooling (i.e. Laser Cooling)

While trapping ions, we want them to have as little thermal motion as possible. Since temperature is a measure of this motion (or energy, if you prefer to think of it that way), the process of reducing the motion of atoms is usually referred to as "cooling". We can use lasers to achieve this goal, as interacting with photons will change the momentum of an atom/molecule.

Let us start with the simple case of an ion that is constrained to move in one dimension, x. As shown in the diagram, we have two lasers, one pointing in the positive x-direction and the other pointing in the negative x-direction. We then introduce an ion traveling in the positive x-direction (to the right). Both lasers are set at a frequency slightly below that of an electronic transition in the atom, $\omega_{L}$. 

![IMG_0E25034F3913-1](https://github.com/user-attachments/assets/136ef165-b36c-4cd5-91eb-08b7a3e53b4c)


> Electronic Transitions
>
> As we know from quantum mechanics, electrons within atoms have distinct, discreet energy levels. They can absorb photons to transition to a higher (excited) level, or release photons to transition down a lower energy level. The most stable configuration for an electron is in the ground state, or lowest energy state; higher energy states tend to be unstable, and atoms will usually return to the ground state after some amount of time.
> The uncertainty principle sets a fundamental limit on the precision of both the energy and lifetime of the excited state of atom. This effect is referred to as "lifetime broadening", and the result is that an electronic transition is defined by a distribution of energy values rather than a singular value. In the case of lifetime broadening, the distribution has a [Lorentzian shape](https://chem.libretexts.org/Bookshelves/Physical_and_Theoretical_Chemistry_Textbook_Maps/Supplemental_Modules_(Physical_and_Theoretical_Chemistry)/Spectroscopy/Fundamentals_of_Spectroscopy/Lineshape_Functions), but this is not particularly relevant to understanding the basic idea of doppler cooling. There are [other factors](https://en.wikipedia.org/wiki/Spectral_line_shape) that can affect the shape of a spectral line, but they aren't necessary for this topic either.

Since the frequency of the lasers is below that of an electronic transition, a stationary atom will not interact with either laser very often. However, our atom is traveling to the right, so the photons from the laser on the right will appear to be doppler shifted to a higher frequency $\omega_{L}'$ (blueshifted). Similarly, the photons from the laser on the left will appear to be doppler shifted to a lower frequency $\omega_{L}''$ (redshifted). As we can see in the absorption spectrum, the blueshifted photons are more likely to be absorbed, while the redshifted photons are less likely to be absorbed; thus, the ion will mostly absorb photons that are traveling directly opposite to its motion. 
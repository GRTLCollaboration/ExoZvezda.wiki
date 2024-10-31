The code is designed for numerical relativity simulations of exotic compact objects, in particular spherically symmetric boson stars (BSs). ExoChombo is capable of evolving both single and binary spacetimes and contains a range of built-in diagnostic tools like the [Apparent Horizon Finder](https://github.com/GRTLCollaboration/GRChombo/wiki/Apparent-horizon-finder), star tracking, flux calculations and many more. 

The code features an in-built BS solver developed [here](https://www.repository.cam.ac.uk/items/9e5f4bd8-93a2-4aa9-8967-39a93906205f) and is able to compute 1D single spherically-symmetric BS solutions in isotropic gauge. This BS solution is then interpolated onto the 3D grid. This is done once or twice, depending if one evolves a single BS or a binary system. 

**Capabilities of Evolving Binary Boson-Star Systems**
* Equal-mass binaries. Our previous work featured many head-on and grazing collisions, see e.g. [arXiv:2108.11995](https://arxiv.org/abs/2108.11995) and [arXiv:2207.05690](https://arxiv.org/abs/2207.05690). The key ingredient in facilitating successful binary evolution in our code is a new initial data superposition for equal-mass binaries, which we call the _equal-mass fix_. Our code also allows for evolutions with plain superposition often used in the literature, but we advise against its use, due to its inherent spurious features. Please refer to [arXiv:2108.11995](https://arxiv.org/abs/2108.11995) to find out about why we use _equal-mass fix_ instead of plain superposition. 
* Unequal-mass binaries. Our work on equal-mass binaries has also been extended in [arXiv:2212.08023](https://arxiv.org/abs/2212.08023) to unequal-mass binaries, where we use a newly developed _unequal-mass fix_. 
* High-precision quasi-circular inpirals, first presented in [arXiv:2406.02715](https://arxiv.org/abs/2406.02715). 
* Star tracking using non-linear least-squares fitting (i.e. you can track the position of the BSs through the evolution). 
* Apparent Horizon Finder, also available in the main GRChombo code.    
* Calculation of fluxes as per [arXiv:2203.13845](https://arxiv.org/abs/2203.13845). 

**Future Capabilities/Our wish-list**
* Addition of Proca stars (vector cousins of boson stars). 
* Addition of mixed binaries. 
* Full elliptic initial condition solver for boson star binaries.
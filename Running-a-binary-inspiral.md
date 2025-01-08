After running a binary BS head-on collision, you may find it interesting to consider something a little bit more complicated, like an inspiralling systems of two equal-mass boson stars. In the repository we provide an example of the parameter file `params_inspiral.txt` for such a configuration, where the initial velocities have been calibrated as to achieve low eccentricity, so the binary follows quasi-circular orbits. The binary completes around 15 orbits before merging and forming a black hole remnant post-merger. 

Note that here we set up a larger grid with `L=1024`, which is especially important for gravitational-wave extraction and making sure that the binary domain is sufficiently far from the extraction zone. 

Below we attach a similar figure to the previous example, showing rescaled stars' $x$-positions, the maximum of the scalar field amplitude and the mass of the black hole that is formed after merger. 

<p align="center">
<img src="https://github.com/user-attachments/assets/a9c1029f-8957-43de-be0b-861571ce34db" alt="equal-mass-inspiral" width="400" height="300">
</p>

Additionally, we plot the real part of the (22)-mode of the gravitational wave signal resulting from this run:

<p align="center">
<img src="https://github.com/user-attachments/assets/dca31b68-0386-4317-805a-1ea482d778bb" alt="Weyl4-inspiral" width="400" height="300">
</p>




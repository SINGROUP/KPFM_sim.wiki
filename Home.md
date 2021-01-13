# Intro:

The **KPFM_sim** is an *python*,*cython* and *shell* package managing DFT level simulation of [nc-AFM](https://en.wikipedia.org/wiki/Non-contact_atomic_force_microscopy) or [KPFM](https://en.wikipedia.org/wiki/Kelvin_probe_force_microscope) measurements.

![](Img/Intro_image.png)

It contains shell scripts for running important task on the super-computer environments or for the post processing. 

The DFT part is operated by an open-source [CP2K code](https://www.cp2k.org) which is LCAO & PW hybrid with a high amount of options. (!!! Safety warning -- CP2K is an bio-hazard tool -- NEVER, EVER expect proper manual from it, or safe settings for stable, converging calculations. Those do not exist. It has 1000s of options for different types of calculations, but they develop very rapidly and what was working couple of versions ago becomes obsolete quickly. Also the manual is super outdated. Prepare for blood and tears, while working with it. !!! ). However in order to communicate with CP2K via python, the scripts are using a [pycp2k package](https://github.com/SINGROUP/pycp2k) and [CP2k_mtools](https://github.com/SINGROUP/CP2k_mtools) for parsing the output or managing multiple run's. 

The (atomic) geometry is handled by the [Atomic Simulation Environment -- ASE](https://wiki.fysik.dtu.dk/ase/index.html) also together with the previously mentioned suspects -- [pycp2k package](https://github.com/SINGROUP/pycp2k) and [CP2k_mtools](https://github.com/SINGROUP/CP2k_mtools). 

The electric field (TO BE UPDATED !!!) for the KPFM simulations - is handled by [KPFM_FEM](https://github.com/SINGROUP/KPFM_FEM) and [DFT_gridIO](https://github.com/SINGROUP/DFT_gridIO).

Finally, the results (and the planned task) is kept in an *SQL* database file (`xxx.db`), which is handled through an [sqlite3](https://docs.python.org/3/library/sqlite3.html).

# How to run it and how it goes?

First prepare the system -- the sample and tip model all together. But the tip and sample part has to be separated by the order: tip can be the first and sample the second, or the other way round, we have example scripts for both. Beware the **vertical axis** is the *y* axis. So you need to translate your coordinates accordingly (For right angle boxes the transition is as follows: *x* -> *x*, *y* -> *z*, *z* -> -*y* + *new-cell-y* ).

Also prepare two files with indices of fixed atoms for the tip parts.

Under development!!!


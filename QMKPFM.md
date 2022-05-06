# Project Overview:

**Quantum approach to modelling high resolution Kelvin Probe Force Microscopy**

This project has received funding from the European Union’s Horizon 2020 research
and innovation programme under the Marie Skłodowska-Curie grant agreement No. 85060. One of the main output of the project is this [**KPFM_sim**](https://github.com/SINGROUP/KPFM_sim/wiki) code, that allows for (automated) calculation of the [non-contact Atomic Force Microscopy (nc-AFM)](https://en.wikipedia.org/wiki/Non-contact_atomic_force_microscopy) and (still non-contact) [Kelvin Probe Force Microcopy (KPFM)](https://en.wikipedia.org/wiki/Kelvin_probe_force_microscope) on a [Density Functional Theory (DFT)](https://en.wikipedia.org/wiki/Density_functional_theory) level.

![](Img/flag_yellow_.png)

The project was (most) active in between _1/2020_ -- _3/2022_ . 

## Video Abstract:

[![Youtube Video showing KPFM on different scales](Img/Intro_image.png)](https://youtu.be/lSe8-NoOTmo)

## Project Abstract:

Kelvin probe force microscopy (KPFM) is one of the latest scanning probe microscopy techniques that uses a very sharp tip to measure the electrostatic forces and charge transfer on the surface of a sample. However, the theory that underlies such measurements and all physical interactions between the tip and the sample are not well understood, especially in very close scans. Funded by the Marie Skłodowska-Curie programme, the QMKPFM project will use density functional theory calculations to reveal the unknown physics of close KPFM scans. The work will enable researchers to derive additional information about the composition of the local structures on the surface of a sample.

## Project Objectives:

Kelvin Probe Force Microscopy (KPFM) is one of the newest scanning probe microscopy techniques, that enables us to obtain information about electrostatics and charge transfer on a surface, measured via very sharp tip moving above a sample. However, the theory behind the KPFM measurements and all physical interactions between the tip and sample are not fully understood, especially for very close scans. We plan to use density functional theory calculations to reveal the unknown physics of close KPFM scans. We will prepare multiscale simulation package for the KPFM, which will work on quantum theory level as well as simplified fast mechanistic model level and which will cover a wide range of experimental conditions. This work will enable us to get additional information about the physics going on the scanned sample from the KPFM measurements and to employ KPFM as an additional source of information for structural identification. Finally, it can lead to general theory for chemical resolution in scanning probe microscopy.

# Dissemination and Communication:

## Youtube Video Channel:

The video abstract together with other (possibly interesting) videos and video-posters are freely available on the [QMKPFM youtube video channel.](https://www.youtube.com/channel/UCy8Xzh_qbf8vNa2o34T0DDQ)

[![QMKPFM video channel](Img/channel.png)](https://www.youtube.com/channel/UCy8Xzh_qbf8vNa2o34T0DDQ)

## Conferences, Seminars and Workshops:

The results of this project were disseminated and communicated on these conferences and workshops:

* 08/2019 **Nc-AFM 22**, Regensburg, Germany – conference on high resolution non-contact atomic force microscopy concerning topics of surface science, physics and on-surface chemistry – POSTER

* 06/2020 **FHI-aims meeting**, on-line (Germany & USA) – meeting of developers and users of the FHI-aims code for DFT and quantum chemical computations connecting people from material science, computational physics and chemistry – [video POSTER](https://youtu.be/hbAlABSMaRg)

* 10/2020 **Nanoscience Days**, on-line (Finland) – conference on nanoscience concerning topics from biology, medicine and physics – POSTER

* 03/2021 **DPG spring meeting**, on-line (Germany) – conference on material science – POSTER

* 03/2021 **Physics Days**, on-line (Finland) – conference on general physics in Finland – TALK

* 04/2021 **Seminar of Department of Surface and Plasma Science**, Charles University, on-line (Czech Republic) – TALK

* 12/2021 **MRS autumn meeting**, (USA) – conference on Material Science – TALK 

* 01/2022 **Seminar of Institute of Theoretical chemistry**, Ulm University, on-line (Germany) – TALK 

* 03/2022 **Physics Days**, on-line (Finland) – conference on general physics in Finland – TALK

# Outcomes of the project

## Software:

The main outcome of this project is the [**KPFM_sim**](https://github.com/SINGROUP/KPFM_sim/wiki) software, that allows to connect the atomic and electronic structure computing DFT code [CP2K](https://www.cp2k.org) with a database with planing tasks and stored results. The calculations are mainly focusing on computations of geometries and total energies once a model of tip is approaching (_z_) a model of sample above different _x_ and _y_ points of the sample. Later it can approximate the electronic field around the tip and sample, once the voltage are applied between those and then it can calculate the total energy of the _x_,_y_,_z_ point depending on the applied voltage _V_.

In addition to this, we came up with simple mechanical models, that can explain or approximate the source of KPFM signal, when the tip-apex is relaxing. These models are part of the [Probe Particle (AFM) Model](https://github.com/ProkopHapala/ProbeParticleModel) and they are openly available under the MIT License. These models and how to run them is explained in the [Probe Particle (AFM) Model wiki](https://github.com/ProkopHapala/ProbeParticleModel/wiki/KPFM-approximations).

## Publications in peer-reviewed journals:

K. Nakamura, Q. Q. Li, **O. Krejčí**, A. S. Foster, K. Sun, S. Kawai, and S. Ito, _On-Surface Synthesis of a π-Extended Diaza[8]circulene_, **J. Am. Chem. Soc. 142**, p. 11363–11369 (2020)
DOI: [https://doi.org/10.1021/jacs.0c02534](https://doi.org/10.1021/jacs.0c02534); or
[green open ccess version.](https://acris.aalto.fi/ws/portalfiles/portal/43925467/SCI_Nakamura_On_surface_synthesis_JACA.pdf)

L. Yan, O. J. Silveira, B. Alldritt, **O. Krejčí**, A. S. Foster and P. Liljeroth, _Synthesis and Local Probe Gating of a Monolayer Metal‐Organic Framework_, **Adv. Funct. Mater. 2021**, 2100519 (2021)
DOI: [https://doi.org/10.1002/adfm.202100519](https://doi.org/10.1002/adfm.202100519) (Open Access)

J. Järvi, B. Alldritt, **O. Krejčí**, M. Todorovic, P. Liljeroth and P. Rinke, _Integrating Bayesian Inference with Scanning Probe Experiments for Robust Identification of Surface Adsorbate Configurations_, **Adv. Funct. Mater. 2021**, 2010853 (2021)
DOI: [https://doi.org/10.1002/adfm.202010853](https://doi.org/10.1002/adfm.202010853) (Open Access)

Q. Fan, L. Yan, M.W. Tripp, **O. Krejci**, S. Dimosthenous, S. R. Kachel, M. Chen, A. S. Foster, U. Koert, P. Liljeroth, Peter; M. J. Gottfried, _Biphenylene network: A nonbenzenoid carbon allotrope_, Science 372, 852-856 (2021)
DOI: [https://doi.org/10.1126/science.abg4509](https://doi.org/10.1126/science.abg4509); or
[green open-access version.](https://acris.aalto.fi/ws/portalfiles/portal/63251807/Fan_Biphenylene_Network.abg4509_for_acris.pdf)

N. Oinonen, C. Xu, B. Alldritt, F. F. Canova, F. Urtev, S. Cai, **O. Krejčí**, J. Kannala, P. Liljeroth, A. S. Foster, _Electrostatic discovery atomic force microscopy_, **ACS Nano 16**, 89–97 (2022)
DOI: [https://doi.org/10.1021/acsnano.1c06840](https://doi.org/10.1021/acsnano.1c06840) (Open Access)

# Computational Acknowledgements:

The project (funded by EU) would not be possible without access to High Performance Computing facilities through:

**Triton Aalto Cluster:**

![](Img/Triton_logo.png)

**CSC supercomputers** through projects no. _2003835_ and _ay6310_ .

![](Img/CSC_logo.png)

# Contact:

ondrej(dot)krejci(at)aalto(dot)fi -- Ondrej Krejci, Aalto University; Last updates 4/2022


# 1. Introduction

##  1.1. What is BUBBLES

<img src="http://ovilanova.github.io/BUBBLES/images/snapshot1.png" alt="alt text" height="200">
<img src="http://ovilanova.github.io/BUBBLES/images/snapshot2.png" alt="alt text" height="200">
<img src="http://ovilanova.github.io/BUBBLES/images/snapshot3.png" alt="alt text" height="200">

The application suite **BUBBLES**, which stands for "BUBBLES is a User-friendly Bundle for Bio-nano 
Large-scale Efficient Simulations", is a set of tools designed to simulate the interactions and kinetics of Nanoparticles (NP) in biological enviornments of aqueous solutions containing proteins.

This suite of codes is able to run on a cluster made of Graphical Processing Units (GPUs). Such GPU clusters are now considered to be the future of molecular simulation, because by using the computational power of modern GPUs, via general-purpose GPU (GPGPU) computing languages, they can perform calculations hundreds of times faster than those traditionally handled by the Central Processing Units (CPUs). 

All the tools and codes are freely available for download and installation, and the source code is distributed under a GNU GPL3 license. Theses pages contain detailed information of the installation and use of the codes, with some examples of use and representative case studies provided.

##  1.2. BUBBLES Features

* Supporting CUDA-capable devices (nVidia GPU's)
* Implicit solvent Molecular Dynamics
* Berendsen thermostat for equilibration
* Langevin thermostat for dynamics
* DLVO interaction potentials for colloidal particles
* Tabulated potentials involving 2-body and 3-body interactions
* Concentration control algorithms
* Up to 1 Nanoparticle in simulation box
* Up to 3 kinds of different proteins

The main part of source code is written under the CUDA-C language, which is intended to run over nVidia GPU's. The code implements Molecular Dynamics simulations with implicit solvent, using the Langevin equations of motion. Different types of thermostats have been implemented for different parts of the simulation such as equilibration and production runs. 

The interaction between Nanoparticles and proteins are described via effective potentials in the framework of the DLVO theory, while the protein-protein interactions are accounted for via the effective potentials initially introduced for the study of protein adsorption onto planar surfaces [Vilaseca et al. 2013]. More complex potentials involving 3-body interactions have been also implemented. These interactions have proved to be a crucial ingredient to simulate cases such as soft-corona and multilayer adsorption.

The code implements an in-house algorithm to control the protein and nanoparticles (NPs) concentration during the simulations. This method allows for the simulation of systems at experimental conditions, something that would have been unfeasible otherwise: e.g., very low concentrations of NPs in moderate-to-high protein concentration solutions. The NP concentration is controlled by varying the size of the simulated system containing one single NP and the protein concentration by means of a reservoir coupled to the system. 

In the spirit of the open-source philosophy, we encourage the community to contribute and modify these codes to extend its use and applications.

##  1.3. License and distribution

**BUBBLES** is [Free Software](https://www.fsf.org/about/what-is-free-software), distributed under the [GNU GPL3 License](dummy link).


##  1.4. Acknowledgment

This project was developed inside the [NanoTransKinetics](dummy link) project, 
funded by the European Commission under FP7 Cooperation Programme.

<!--- <img src="http://ovilanova.github.io/BUBBLES/images/NTK-logo.png" alt="alt text" height="200"> --->
<!--- <img src="http://ovilanova.github.io/BUBBLES/images/fp7-logo.jpg" alt="alt text" height="200"> --->

We thank the collaboration of **Marco Bernabei**, **Giancarlo Franzese** and **Oriol Vilanova**.

## 1.5. Contact

Plase send all your comments and questions to the following e-mail addess: **bubbles(at)ffn(dot)ub(dot)edu**

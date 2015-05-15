
# 2. Getting Started

##  2.1. BUBBLES source code contents

The major part of the source code of this project is written in the [CUDA-C](http://docs.nvidia.com/cuda/cuda-c-programming-guide/) language, with some scripts written in [shell](https://www.gnu.org/software/bash/bash.html) and [python](https://www.python.org/). Some utility scripts for plotting ([gnuplot](www.gnuplot.info/)) and visualization ([VMD](www.ks.uiuc.edu/Research/vmd/)) are also provided. The whole project size is relatively small and its file-structure is:

![](https://github.com/bubbles-suite/BUBBLES/blob/master/Utils/FileTree.png)


The [Information for developers](https://github.com/bubbles-suite/BUBBLES-test/wiki/Information-for-developers#8-information-for-developers) section contains a detailed description on the structure and 
operation of the code.


##  2.2. Installign CUDA

First check that the system is running a CUDA-enabled device: 
https://developer.nvidia.com/cuda-gpus. In UNIX-like environments 
the easiest way is using the following command:   
`$ lspci | grep VGA`   

 For example:   
`$ lspci | grep VGA`   
`01:00.0 VGA compatible controller: NVIDIA Corporation GK106 [GeForce GTX 660] (rev a1)`   
this system is running a GeForce GTX 660 graphics card.

Next, install the nVidia propietary drivers and the CUDA toolkit: 
http://docs.nvidia.com/cuda/cuda-getting-started-guide-for-linux/   
In order to check that the toolkit is succesfully installed, 
the command `nvcc --version` should inform the current CUDA toolkit installation version.
The version of the current nvidia driver can be checked with the 
command:   
`$ cat /proc/driver/nvidia/version`.

##  2.3. Building BUBBLES

[Download](https://github.com/bubbles-suite/BUBBLES/archive/master.zip) the current version 
of the project and uncompress it. Inside a terminal enter:   
`$ wget https://github.com/bubbles-suite/BUBBLES/archive/master.zip`   
`$ unzip master.zip`

Inside the project main directory, run the following commands in order to build the executable:   
`  $ cd src/`   
  `$ sh compile.sh`   
  `$ cd .. `

In case that the compilation ends succesfully, a binary with the name 
**mdgpu_np** should have been created.


## 2.4. Creating the initial configuration of a simulation

[Edit](https://github.com/bubbles-suite/BUBBLES-test/wiki/How-to%27s#41-configuring-the-simulation-box) the simulation box script generator **genConfig.py** and run it:   
`  $ ./genConfig.py`   
or alternatively:   
`  $ python genConfig.py`

This creates the file **config/init.dat** which is an input of the simulation.

## 2.5. Running BUBBLES

[Edit](https://github.com/bubbles-suite/BUBBLES-test/wiki/How-to%27s#42-setting-the-parameters-of-a-simulation) the simulation setup file **setup.dat**.
Run the executable followed by the configuration data file:   
`  $ ./mdgpu_np setup.dat`

Alternatively, in order to run a simulation in background, unattached from the user, enter:   
`  $ nohup ./mdgpu_np setup.dat &`   
This can be useful for running long simulations on a remote server.

##  2.6. Command-line options

There is a single command-line option for **mdgpu_np**, which is the name 
of the specified file of simulation parameters. If unspecified, the default 
setup filename is **setup.dat**. 


##  2.7. Screen output

At runtime, the simulation prints out some information at each stage 
of the execution in case that the `verbose` flag was selected in **setup.dat**. 

During initialization, it prints out some information about the simulation 
parameters and the geometry of the simulation box. A sample output of this 
stage is:

```
user@machine ~/BUBBLES-master $ ./mdgpu_np setup.dat 
Configuration file is: setup.dat
setup.dat: setup.dat
number of equilibration timesteps set to: 100000
number of simulation timesteps set to: 5000000
number of rdf measure timesteps set to: 100000
number of movie period steps set to: 100000
number of thermo steps set to: 100000
number of keep ratio steps set to: 100000
number of rdf period steps set to: 10000
Timestep set to dt=0.050000
Starting temperature set to Tinit=1.000000
Thermostat objective temperature set to T0=1.000000
Langevin Heat-bath coupling Gamma=0.005000
Using GPU number 0
Number of GPU threads set to 256
Verbose mode activated
root:./
init.dat: ./config/init.dat
nRef 0: 2458285
nRef 1: 0
nRef 2: 12474882
K_pp: 66.000000
EpsDiag: ON
Debye length: 0.508000
Parameter R_NP = 50.000000
Parameter cutoff radius rc0: 25.500, rc1: 8.500, rc2: 15.700, 
Parameter verlet radius rc0: 38.250, rc1: 12.750, rc2: 23.550, 
Parameter verlet skin: 15.406
Neighbor list allocated
Verlet list allocated
GPU Neighbor parameters allocated
Init config read
Configuration read
Number of particles: 1280
Computing potential tables
End of Computing potential tables
Temperature: 1.000363

Starting simulation with 1280 particles
Stop time: 0
Stop mol 0: False
Stop mol 1: False
Stop mol 2: False
Stop time mol 0: 0
Stop time mol 1: 0
Stop time mol 2: 0
Step 0 Config 	 Etot 0.0000 Epot 0.0000 Ekin 1.4987 P 0.0000 T 0.9991
Setting concentrations
Setting concentrations
Setting concentrations
Setting concentrations
Setting concentrations
Setting concentrations
Setting concentrations
Setting concentrations
Setting concentrations
Setting concentrations
Verlet list computed 651 times. Update period is: 101
```

Inside the main loop, it prints out periodic information about the current 
simulation step, temperature and number of adsorbed proteins. Each time 
the concentration of the simulation box is set up using the external buffer, 
the concentration of proteins in each zone is also informed.
A sample output of this stage is:

```
Step 2200000 Config 	 Etot 0.0000 Epot 0.0000 Ekin 1.4831 P 0.0000 T 0.9888
Adsorbed: 254
Total:         252	0	1028	
Hard Corona:   46	0	198	
Soft Corona 1: 2	0	2	
Soft Corona 2: 4	0	2	
Conc. obj. type 0: 1.771649e-06	 Act. Conc.: 1.888889e-06
Conc. obj. type 1: 0.000000e+00	 Act. Conc.: 0.000000e+00
Conc. obj. type 2: 8.990502e-06	 Act. Conc.: 9.074074e-06
Step 2300000 Config 	 Etot 0.0000 Epot 0.0000 Ekin 1.4655 P 0.0000 T 0.9770
Adsorbed: 247
Total:         252	0	1028	
Hard Corona:   46	0	196	
Soft Corona 1: 1	0	0	
Soft Corona 2: 3	0	1	
Conc. obj. type 0: 1.771650e-06	 Act. Conc.: 1.814815e-06
Conc. obj. type 1: 0.000000e+00	 Act. Conc.: 0.000000e+00
Conc. obj. type 2: 8.990506e-06	 Act. Conc.: 9.333333e-06
Step 2400000 Config 	 Etot 0.0000 Epot 0.0000 Ekin 1.5007 P 0.0000 T 1.0005
Adsorbed: 250
Total:         252	0	1028	
Hard Corona:   46	0	198	
Soft Corona 1: 1	0	4	
Soft Corona 2: 1	0	0	
Conc. obj. type 0: 1.771651e-06	 Act. Conc.: 1.925926e-06
Conc. obj. type 1: 0.000000e+00	 Act. Conc.: 0.000000e+00
Conc. obj. type 2: 8.990502e-06	 Act. Conc.: 9.629630e-06
```


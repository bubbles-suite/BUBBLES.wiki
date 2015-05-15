
# 4. How-to's
 
##  4.1. Configuring the simulation box

All the settings and parameters regarding the geometry and the contents of the simulation box can be edited in the file **genConfig.py**. All these parameters can be modified directly in the script, with any text editor, but they can also be set as command-line arguments. For example:   
`$ python genConfig.py -N 1000`   
creates a simulation box containing 1000 proteins.
All the available parameters are well documented in the source code of the script, some of the 
most relevant are:
* **N**: The total number of proteins
* **kT**: The temperature of the system (in KbT units)
* **L**: The lateral size of the box (in nanometers)
* **RNP**: The radius of the NP (in nanometers)
* **C_NP**: The concentration of NP (in mg/ml)
* **C_Prot(n)**: The concentration of the (n)th protein type (in mg/ml)
* **R(n), Rs(s)**: The radii of the proteins (in nanometers)
* **M(n)**: The mass of the proteins (in kDa)


##  4.2. Setting the parameters of a simulation

All the following parameters, among others, can be set inside the configuration 
file with the default name **setup.dat**.

The basic setup parameters needed to run a simulation are typically: 
* **equilTIme**: the number of equilibration time-steps
* **simulTime**: the number of time-steps after equilibration
* **dt**: the time-step length (in internal time units)
* **moviePeriod, thermoSteps, keepRatioPeriod, rdfPeriod**: the various sampling periods 

other settings related to the hardware where the simulation is running such are:
* **gpuId**: the GPU identifier of the target device to use 
* **nThreads**: the number of GPU parallel threads to be used at runtime



##  4.3. Setting a protein buffer

In some situations, very low concentrations of NPs might become 
unpractical to simulate, for example concentrations in the range of a few microgams per milliliter. In these conditions, a simulation box containing even one single protein is so big, that the number of proteins, even at moderate concentrations, can reach prohibitive levels. 

Since the most important events occur in the vicinity of the NP, one possible solution is to keep the NP fixed in the center of the simulation box, and to divide the available space into two regions. An inner region, which contains the NP, that we call the _reaction region_; and an outer region, between the limits of the reaction region and the walls of the 
simulation box, that we call the _buffer region_. 

The simulation uses the buffer region as a protein reservoir to control the concentration of proteins in the reaction region. This trick allows for the simulation of systems 
at very low concentrations of NPs with relatively small simulation boxes and number of proteins. 

The initial concentration of proteins is set in the script **genConfig.py**, during the stage of generation of the simulation box. While the simulation is running, it periodically checks whether the concentration of _free_ proteins (number of proteins that are not adsorbed to the NP) in 
the inner region is lower or higher than the concentration of a virtual reference system that is 
not using the buffer. It then adjusts the concentration by letting a certain amount of proteins interchange between the inner and the outer regions of the simulation box. The only limitation here, is that the initial number of proteins in the buffer region needs to be high enough for the system to be able to supply proteins during the simulation without running out of proteins in the 
outer region. This parameter can also be set in **genConfig.py**.



##  4.4. Restarting a simulation

The file **setup.dat** contains an option that permits to restart a simulation from a previous run using the keyword **restart**. This option makes the simulation load the file **config/lastconfig.dat** (which is always created at the end of any simulation) during the initialization stage. 
All the outputs of the new simulation will be appended to the pre-existent output files in the **results** directory. 


##  4.5. Computing the Diffusion Coefficient of proteins
 

The diffusion coefficient (D) of the proteins can be computed from the mean 
squared displacement (MSD) computed during a simulation. The relationship between 
these quantities is:   
![equation](http://latex.codecogs.com/gif.latex?D%20%5Cequiv%20%5Clim_%7Bt%5Crightarrow%20%5Cinfty%7D%20%5Cfrac%7B1%7D%7B6t%7D%20%5Cmathrm%7BMSD%7D(t))   
with   
 ![equation](http://latex.codecogs.com/gif.latex?%5Cmathrm%7BMSD%7D(t)%20%5Cequiv%20%5Cleft%3C%7C%5Cvec%7Br%7D(0)-%5Cvec%7Br%7D(t)%7C%5E2%5Cright%3E).    
It is important to note that the MSD(t) is only computed in simulations ran without the **restart** option. The use of a buffer may greatly affect the results of the computation of the MSD(t), leading to an incorrect estimate of the diffusion coefficient _D_. The best approach to compute _D_ is running a simulation without a buffer of proteins.

The results of the mean square displacement are written to the file **results/msd/msd.dat**.
 

##  4.6. Computing the density distribution of proteins around a NP
 
At the end of each simulation, the radial distribution function _rdf_ (or _g(r)_) of proteins 
around the central NP is computed. This function is related to the concentration (or density) of proteins in solution around the NP, and can be useful to characterize the structure of the protein corona. The number of cycles used to compute the _rdf_ and the sampling period are determined with the keywords **rdfTime** and **rdfPeriod** inside the file **setup.dat**.

The results of the radial distribution function are written to the file **results/rdf/rdf.dat**.

##  4.7. Visualizing the trajectories with VMD

[VMD](www.ks.uiuc.edu/Research/vmd) is a great visualization tool, aimed to molecular simulation, that can be used to analyze the configurations and time evolution of a simulation graphically. 

The simulation outputs the trajectories of all the proteins and the NP in the folder **results/movie**. The file format is plain text with the extension '\*.xyz'. The two basic 
output files found in this directory are: **movie.xyz** and **movieLog.xyz**. 

The file **movie.xyz** contains the trajectory in linear time with an offset between frames 
defined in **setup.dat** by the keyword **moviePeriod**. The file **movieLog.xyz** 
contains the same information but in logarythmic time. The former is more suitable 
to visualize the dynamics at long times, and the latter is preferable to visualize the dynamics at early stages. 

There are two sample VMD scripts inside the **Utils** directory that load the trajectories of a XYZ movie file. These files are named **viewstate.vmd** and **viewstateLog.vmd**. 
The settings of these scripts can be modified from the GUI of the program to the specified geometry of the NP and proteins used in the simulation. Or, alternatively, they can also be 
modfied directly with any text editor.

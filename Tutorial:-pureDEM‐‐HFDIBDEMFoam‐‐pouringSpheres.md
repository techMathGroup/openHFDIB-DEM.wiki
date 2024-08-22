# Case description
This tutorial represents a situation where a mono dispersion of 100 spherical particles is poured into a rectangular domain. The goal is to introduce the HFDIBDEMFoam solver and the use of spherical geometry with our solver.
# Geometry and boundary conditions
The test case is built with dimensions (3cm x 10cm x 3cm) defined as a single block, as the figure below depicts. The active boundaries prescribed with type `wall` are highlighted in green, and the inactive boundaries prescribed with type `patch` are highlighted with blue. For geometry settings, see 

`"tutorialDirectory"/system/blockMeshDict`

![DomainOutlineWB](https://github.com/user-attachments/assets/0f802738-48e0-461a-be3a-0fc67bf1042c)

Please note that this solver does not require specific boundary conditions settings. However, as the solver is based on the openHFDIB-DEM library, the U and p files must be present. This does not directly affect the DEM solver's results.



# DEM material properties

# Running the case
The case is run using `./Allrun &` or `bash Allrun &` script:
```
`#!/bin/sh
. $WM_PROJECT_DIR/bin/tools/RunFunctions

rm -rf 0/

cp -r 0.org/ 0

runApplication blockMesh     # mesh generation, see system/blockMeshDict

application=`getApplication` # selects application (HFDIBDEMFoam) from system/controlDict

runApplication $application  # run the simulation itself

paraFOAM -touch # to create .OpenFOAM file for visualisation in paraview
```
after the simulation ends, you may proceed to visualization and optional post-processing.
# Results visualization
# Case description
This tutorial represents a situation where a mono dispersion of 100 spherical particles is poured into a rectangular domain. The goal is to introduce the HFDIBDEMFoam solver and the use of spherical geometry with our solver.
# Geometry and boundary conditions
The test case is built with dimensions (3cm 10cm 3cm) defined as a single block, as the figure below depicts. The active boundaries prescribed as type `wall` are highlighted in green. These boundaries are prescribed with `zeroGradient` boundary condition for pressure and `noSlip` for fluid velocity. The remaining type `patch` boundary, highlighted in blue, is prescribed with `fixedValue` set to `uniform 0` boundary condition for pressure and `zero gradient` for fluid velocity. For details, see the files

`"tutorialDirectory"/system/blockMeshDict`

for details regarding mesh construction and see 

`"tutorialDirectory"/0.org/U` and `"tutorialDirectory"/0.org/p`

for details regarding boundary and initial condition settings
![DomainOutlineWB](https://github.com/user-attachments/assets/0f802738-48e0-461a-be3a-0fc67bf1042c)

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
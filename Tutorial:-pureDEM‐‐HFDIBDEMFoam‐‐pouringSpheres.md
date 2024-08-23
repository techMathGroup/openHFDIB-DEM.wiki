# Case description
This tutorial represents a situation where a mono dispersion of 100 spherical particles is poured into a rectangular domain. The goal is to introduce the HFDIBDEMFoam solver and the use of spherical geometry with our solver.
# Geometry and boundary conditions
The test case is built with dimensions (3cm x 10cm x 3cm) defined as a single block, as the figure below depicts. The active boundaries prescribed with type `wall` are highlighted in green, and the inactive boundaries prescribed with type `patch` are highlighted with blue. For geometry settings, see 

`"tutorialDirectory"/system/blockMeshDict`

![DomainOutlineWB](https://github.com/user-attachments/assets/0f802738-48e0-461a-be3a-0fc67bf1042c)

Please note that this solver does not require specific boundary conditions settings. However, as the solver is based on the openHFDIB-DEM library, the U and p files must be present. This does not directly affect the DEM solver's results.



# DEM material properties
The DEM solver is configured via the HFDIBDEMDict found at path

`"tutorialDirectory"/constant/HFDIBDEMDict`

The file used in this tutorial is
```
/*--------------------------------*- C++ -*----------------------------------*\
| =========                 |                                                 |
| \\      /  F ield         | OpenFOAM: The Open Source CFD Toolbox           |
|  \\    /   O peration     | Version:  3.0.x                                 |
|   \\  /    A nd           | Web:      www.OpenFOAM.org                      |
|    \\/     M anipulation  |                                                 |
\*---------------------------------------------------------------------------*/
FoamFile
{
    version     2.0;
    format      ascii;
    class       dictionary;
    location    "constant";
    object      HFDIBDEMDict;
}
// * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * //
bodyNames ("bodysphere");

interpolationSchemes
{
  U cell;
}
surfaceThreshold    1e-4;
stepDEM     	    0.01;
geometricD          (1 1 1);
recordSimulation    true;
recordFirstTimeStep false;
nSolidsInDomain     100; 

outputSetup
{
    basic 	     true;
    iB  	     true;
    DEM 	     false;
    addModel 	     false;
    parallelDEM      false;
}
DEM
{
    materials
    {
        particle
        {
            Y       1e8;
            nu      0.5;
            mu      0;
            adhN    0;
	    eps     0.75;
        }
        
        wall
        {
            Y       1e8;
            nu      0.5;
            mu      0;
            adhN    0;
	    eps     0.75;
        }

		LcCoeff 0.55;		
    }

    collisionPatches
    {
            wall0
            {
                material wall;
                nVec (1.0 0.0 0.0);
                planePoint (0.015 0.00 0.0);
            }
            wall1
            {
                material wall;
                nVec (0.0 -1.0 0.0);
                planePoint (0.00 -0.05 0.0);
            }

            wall2
            {
                material wall;
                nVec (-1.0 0.0 0.0);
                planePoint (-0.015 0.0 0.0);
            }

            wall3
            {
                material wall;
                nVec (0.0 0.0 1.0);
                planePoint ( 0.0 0.0 0.015);
            }

            wall4
            {
                material wall;
                nVec (0.0 0.0 -1.0);
                planePoint (0.0 0.0 -0.015);
            }
    }
}

bodysphere
{
	fullyCoupledBody;
	rho      rho [1 -3 0 0 0 0 0] 4000;
	material 		particle;
	updateTorque 		true;
	sdBasedLambda		false;
	interfaceSpan 		1.0;
	startSynced 		false;
	timesToSetStatic 	80;
	bodyGeom 		sphere;
	sphere
	{
		radius 0.002;
		startPosition (0 0.035 0);
	}	
	bodyAddition
	{
		addModel onceScatter;
		onceScatterCoeffs
		{
			addMode fieldBased;
			fieldBasedCoeffs
			{
				fieldName lambda;
				fieldValue 0.1;
			}
			addDomain boundBox;
			boundBoxCoeffs
			{
				minBound (-0.015 -0.04 -0.015);
				maxBound (0.015 0.05 0.015);
			}
			
			scalingMode    noScaling;
			noScalingCoeffs{}
			
			rotationMode   randomRotation;
			randomRotationCoeffs{}
		}
	}	
}
// ************************************************************************* //
```

Going from top of the file, in the list `bodyNames()` the particle names that shall be active in the simulation are defined; if the particle is based on STL surface mesh, an STL file with a matching name has to be present in the directory `constant/triSurface/`. Here, we work with a particle named "bodysphere", which should be linked to the file:

`"tutorialDirectory"/constant/triSurface/bodysphere.stl`

However, if you wish to define a particle as a sphere, you don't need to use any file.
The global solver configurations are: 
* `interpolationSchemes` setting for the immersed boundary method 
* `surfaceThreshold` threshold for particle projection and interpolation schemes, 
* `stepDEM` integration step for DEM solver defined as fraction of the global integration step defined in `"tutorialDirectory"/system/controlDict`. Consequently, the inverse value is the amount of DEM steps per one CFD iteration
* `geometricD` solution directions, active directions: 1; inactive: -1
* `recordSimulation` boolean option to separately record the position of particles at a given time 
* `recordFirstTimeStep` boolean option to record initial position of particles added to the domain
* `nSolidsInDomain` maximum number of particles that can be active within the domain, if not present, 1000 is used


The control of the outputs set up through the `outputSetup` dictionary where the following outputs may be enabled 
* `basic` simulation time, and body velocities and locations per CFD step
* `iB` detailed info regarding particle properties per DEM step
* `DEM` detailed info regarding particle contact treatment
* `addModel` detailed info regarding particle addition into the computational domain
* `parallelDEM` detailed info regarding particle contact treatment from all subdomains for parallel computations

The `DEM` dictionary is used to set materials of solid phase and collision patches. The `materials` dictionary is split into sub-dictionaries where multiple materials might be defined using 
* `Y` - Young Modulus (material stiffness), 
* `nu` - Poisson ratio,
* `mu` - static friction coefficient,
* `adhN`- normal adhesion coefficient,
* `eps` - coefficient of restitution (dissipation).
Next the curvature coefficient `LcCoeff` represents the local curvature of the considered solids. 
`collisionPatches` dictionary is split into sub-dictionaries while each sub-dictionary contacns a definition of a collision boundary for DEM which may or may not correspond to a system boundary. In this specific case, each `wall` is defined as a dictionary consisting of 
* `material` enter the name of a material defined in `materials` dictionary,
* `nVec` outer normal vector to the boundary, and 
* `planePoint` arbitrary point located in the collision boundary. 


Finally, each particle listed in `bodyNames()` has to have its properties defined. This is done via a dictionary named according to the entry in `bodyNames()`, in this case, `bodysphere{}`. Within the dictionary, it is necessary to define: mode of particle motion, particle material and density, type of particle geometry, mode of particle addition into the domain, and additional settings for the solver numerics. Note that the combination of the particle listed `bodyNames()` and the corresponding dictionary acts as a template for generation and treatment of arbitrary number of particles based on the selected mode of addition.

In this tutorial, the particles motion is fully coupled with the fluid, and the particles have the density of 4000 kg/m3 and are of the `particle` material as defined in `DEM.materials`. The corresponding entries in the `bodysphere` template dictionary are:
* `fullyCoupledBody;` if you wish to determine initial velocity you may enter `fullyCoupledBody{velocit (0 1 0);}`. 
* to enable particle rotation, define `updateTorque` and set it `true`
* for particle to start synchronised with fluid velocity and rotation, set `startSynced true` in this case we assume zero initial velocity for particle
* `material particle`
* `rho         rho [1 -3 0 0 0 0 0] *value*;`, where `rho` is the standard OpenFOAM `dimensionedScalar` variable.

From the point of geometry, the `bodysphere` particle is a sphere, which leads to the `bodyGeom sphere;` entry this requires an additional dictionary `sphere{}` consisting of 
* `radius ` defining sphere's radius
* `startPosition` start position of the sphere

Also, there is an option to freeze the simulated particle at a place after a prolonged period of it not moving. This is done via `timesToSetStatic 80`, which means that the `fullyCoupledBody` will be converted to `static` after 80 DEM steps of inactivity.

In this tutorial, considered particles are scattered at the beginning of the simulation. The corresponding add model is `addModel onceScatter` with the following settings 
```
addModel onceScatter;
onceScatterCoeffs
{
	addMode fieldBased;                              //selecting mode to condition particle addition
	fieldBasedCoeffs
	{
		fieldName lambda                         //name of the indicator field
		fieldValue 0.1;                          //target integral of the field over the addDomain
	}
	addDomain boundBox;                              //choosing to create new particles within the bounding box
	boundBoxCoeffs
	{
		minBound (-0.015 -0.04 -0.015);          //(-15 -40 -15) mm
		maxBound (0.015 0.05 0.015);             //(15   50  15) mm
	}
	
	scalingMode    noScaling;                        //added particles will not be additionally rescaled
	noScalingCoeffs{}
	
	rotationMode   randomRotation;                   //added particles will not be additionally rescaled
	randomRotationCoeffs{}
}
```
the case setting is then concluded by defining the gravity in 

`"tutorialDirectory"/constant/g`

with `value           (0 -9.81 0 );`

Case settings not explicitly mentioned above are similar for all the OpenFOAM cases based on the pimpleFOAM solver. However, for this solver does not have much effect.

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
Several approaches might be used to visualize the results of the DEM simulation depending on the required level of detail. 

First is the minimalistic approach based only on Paraview and standard OpenFOAM-like postprocessing. Paraview with OpenFOAM plugin is started by running the command 

`paraFOAM`

from the case directory, which results in opening of a Paraview with a loaded file, in this case: "pouringSpheres.OpenFOAM." To set a suitable display, check the boxes marked within the red borders in the figure below and then click Apply.
![PWoutputDEM1 0](https://github.com/user-attachments/assets/270234ab-3256-441b-9005-9e9841893253)
Below, we show an example of visualization of the simulation's initial state. Note that lambda is the indicator field marking the particle positions. The `Treshold` filter is used to display only particle positions inside the system. 
![PWoutputDEM2 0](https://github.com/user-attachments/assets/1f9de883-1f3a-4a99-afdf-910cc804b9e1)
* The more advanced approach enables the display of full particle geometries. However, it requires additional postprocessing steps before launching Paraview. First, the initial time step has to be removed by running

`rm -rf 0/`

in the case folder, to be followed by

`python3 sync_time_levels.py`

Next, to covert all individual particle data into one file for each time level, the following script is to be executed

`python3 merge_SphereData_to_VTK.py` 

If everything proceeded correctly, the time levels present should be renamed to integer values starting with 0, and a new directory `VTKReconstruct/` should be present in the case folder.

With the data prepared, the results are displayed in Paraview similarly as above. The VTK files for postprocessing `ParticleData..vtk` have to be loaded from `VTKReconstruct/` as shown in yellow-outlined boxes below. The loaded VTK files may be treated as common in Paraview. However, for VTK files surface option shows only particle centers, for the best view follow options highlighted in red-outlined boxes below, a possibility to change the solid particles color is depicted.
![PWoutputDEM3 0](https://github.com/user-attachments/assets/a706b9c0-dc7b-43ac-af13-919264fee4a1)

Questions regarding the tutorial may be posed in `Discussions` here on github or via email `openhfdib-dem@it.cas.cz`.
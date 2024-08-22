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
bodyNames ("sphere");

interpolationSchemes
{
  U cell;
}
surfaceThreshold    1e-4;
stepDEM     		0.01;
geometricD 		    (1 1 1);
recordSimulation 	true;
recordFirstTimeStep false;
nSolidsInDomain 	100; 

outputSetup
{
    basic 			true;
    iB  			true;
    DEM 			true;
    addModel 		false;
    parallelDEM 	true;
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
			eps	 	0.75;
        }
        
        wall
        {
            Y       1e8;
            nu      0.5;
            mu      0;
            adhN    0;
			eps	 	0.75;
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

sphere
{
	fullyCoupledBody;
	rho        			rho [1 -3 0 0 0 0 0] 4000;
	material 			particle;
	updateTorque 		true;
	sdBasedLambda		false;
	interfaceSpan 		1.0;
	startSynced 		false;
	timesToSetStatic 	80;
	bodyGeom 			sphere;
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
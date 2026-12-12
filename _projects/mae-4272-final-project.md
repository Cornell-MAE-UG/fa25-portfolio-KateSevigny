---
layout: project
title: MAE 4272 Final Project
description: Blade Design
technologies: LabViewVI, Wind Tunnel, ANSYS Fluent, MatLab
image: /assets/images/Iso View.png
permalink: /projects/MAE-4272-Final-Project/
---

## Project Overview

We were tasked with designing a wind turbine blade to operate under our groups specified conditions. 

## Design Process

The nature of a wind turbine blade is to utilize an airfoil cross section twisted and extruded as such to harvest the kinetic energy of the oncoming wind. As this design’s main objective is to maximize power production at lower wind speeds, it is necessary to select an airfoil that maximizes lift at lower Reynolds numbers and a realistic angle of attack. The chosen airfoil of SG6043, max thickness 10% at 32.1% chord and max camber 5.1% at 53.3% chord, provides these metrics. It is relatively thick, which is acceptable given the small scale of the wind turbine, and cambered, which is necessary to generate useful force to provide torque. This airfoil maximizes  ClCd at Re = 50,000 at 
α = 8.75゜. The blade during design conditions approaches these optimal values at  Re = 19583  -  39280  and α =  8.4165゜ - 7.2877゜.

The blade is twisted such that the blades work with the counterclockwise direction the rotor requires. Also, there is the hub attachment piece at the root of the blade necessary for testing. The tip of the blade is tapered to maximize aerodynamic efficiency. The tapered chord distribution and twist is clearly shown in figure 2.
	
Once the blade was designed, it is necessary to evaluate the equipment operating constraints imbued by the torque break and material selection a matlab model was developed from Blade Element Momentum theory. Meaning, the blade geometry is split up into stations and are then evaluated at given conditions. Major assumptions include the exclusion of tip losses, a Weibull Wind Distribution of oncoming air, and an axial induction factor of ⅓ to calculate the wind speed at the rotor. The airfoil polars used for the SG6043 airfoil are from https://foil.tools/foil/sg6043 , which operate under the assumption of fixed operating conditions. Additionally, to further prevent failure the mechanical stresses along the blade were evaluated at operating conditions. A safety factor of 1.5 was embedded in all calculations to account for 3D-printing material imperfections, vibrations, resonance, and an overall increase of safety margin if the design conditions differ . 

At a high level, the matlab model inputs blade geometry, material properties, environmental conditions, and a design wind speeds for force evaluation. A wind sweep is conducted to calculate torque and peak bending stress at each wind speed between 0-12 m/s. Then, a design wind speed can be chosen to evaluate the bending stress along the radius of the blade. Through these tests, the predicted torque of 2.18 N-cm and power of 4.57 W was calculated. The estimated torque values for a range of wind speeds is shown in figure 3. At design conditions of U = 6 m/s the peak bending stress is modeled in figure 4. Both figures show how the design conditions should not result in any turbine failure.

![MAE 4272 Final Project]({{ "/assets/blade.png" | relative_url }})

## Testing Summary 

To have a benchmark comparison, Lab 4 Blade 7 data was compared. It was found that this blade generated 4.2X the Lab 4 power output, a measured 1.57 W. The blade was put in the tunnel and the tunnel was brought up to the test speed. Then, a torque was applied via torque wrench to simulate the power output. The Power vs Rotation graph is shown below. The resultant power coefficient (cp) is 0.3 which is respectable considering the time constraints of one attempt.

![MAE 4272 Final Project]({{ "/assets/test resolution.png" | relative_url }})

## My Contribution

I spearheaded the design and modeling of the blade. I found the airfoil and created the CAD model. Given my designed geometry, I modified the matlab script from Lab 5 and inputted my new geometry. From there, I consulted with the group about the operating conditions and possible experiments to test the blades.



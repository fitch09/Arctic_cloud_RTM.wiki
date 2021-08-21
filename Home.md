# PROJECT TITLE: Monte Carlo Numerical Simulations for the use of Multidirectional Oxygen A-band Measurements in Estimating Cloud Top Height and Cloud Geometric Thickness for Arctic Mixed-Phase Clouds 

Principle Investigator:	Lt Col Kyle Fitch, Air Force Istitute of Technology

Intern:	Chance Starr, University at Buffalo

## Motivation and Goals
Arctic Temperatures are increasing at 2 to 3 times the rate of other regions, opening up the region to increased competition for territory and access to natural resources.  Mixed-phase clouds are the dominant cloud type in the Arctic. The goal is to model monolayer mixed-phase Arctic clouds over four different surface boundaries: snow-covered land, bare tundra, frozen (ice-covered) ocean, and open ocean, with solar zenith angles to represent spring, summer, and autumn seasons. We will vary optical and geometric thicknesses to test the limits of the model and estimate cloud top height and geometric thickness.

## Background
Photons from the sun enter the atmosphere, striking the cloud and being reflected back into a satellite detector. At a known rate, some photons will be absorbed by oxygen (21% of dry air by volume in troposphere). Satellite detectors measure reflected photons from multiple directions at wavelengths around 760 nm.  At around this wavelength, clouds act as a reflector. Knowing the initial photon count, the rate at which photons are absorbed by oxygen in the atmosphere, and the angles of the sun and satellite, one can decipher the distance the photons traveled, and calculate the cloud top height.

![](https://github.com/fitch09/Arctic_cloud_RTM/blob/main/ImagesForWiki/BackgroundPhotons.png)

However, clouds are not ideal reflectors. Therefore, photons will penetrate the cloud top surface. By taking data from multiple viewing angles, and using the standard deviation of the apparent pressure from these different viewing angles, we may calculate the cloud geometric thickness.

![](https://github.com/fitch09/Arctic_cloud_RTM/blob/main/ImagesForWiki/BackgroundReflect.png)

Below is an equation which demonstrates the relationship between photon penetration distance <Z> and geometrical thickness H.

![](https://github.com/fitch09/Arctic_cloud_RTM/blob/main/ImagesForWiki/EquationZandH.png)

## Methodology

Monte Carlo numerical simulations are used to predict the probability of different outcomes when random variables are present (in our case, photons, being absorbed and scattered).

We used MCARaTS software (Monte Carlo Atmospheric Radiative Transfer Simulator) to run the calculations.  And will model the cloud/atmosphere/surface system in this software.

We used GrADS (Grid Analysis and Display System) to plot the  MCARaTS output data.

## The Current Model Specs

### Layers

The model currently has three layers (not including the Surface): The Atmosphere below the cloud layer, the cloud layer itself, and the Atmosphere above the cloud layer.

### Layer Content

Oxygen (O2) will be present in all three layers.  The initial model contains only a cloud water layer to test that it is producing reliable results.  Later on, the model will be switched to a mixed phase ice/water cloud layer.

### Sun Zenith Angles
Currently the model is set to a Sun Zenith Angle of directly above the cloud.  Later on, it will be switched to solar zenith angles to represent spring, summer, and autumn seasons.  The reason for the current choice is to produce a plot similar to Figure 2 in the following paper to check our work: 

Toward New Inferences about Cloud Structures from Multidirectional Measurements in the Oxygen A Band: Middle-of-Cloud Pressure and Cloud Geometrical Thickness from POLDER-3/PARASOL by Ferlay et al.

![](https://github.com/fitch09/Arctic_cloud_RTM/blob/main/ImagesForWiki/FerlayFigure2.png)

Above is the plot from the above paper we seek to reproduce to check our programs.

### Surface

Right now, the model only contains a simple black surface.  Later on, it will be switched to a surface representing the Arctic with now-covered land, bare tundra, frozen (ice-covered) ocean, and open ocean surface conditions modeled separately.

### Satellite Detector Angles

Found articles listing POLDER viewing angle range from -60 degrees to 70 degrees with 14 different viewing angles.

![](https://github.com/fitch09/Arctic_cloud_RTM/blob/main/ImagesForWiki/PolderAngles.png)

Mcarats software only allows ￼angles greater than zero degrees.  Current attempt at negative values for Theta_rad also resulted in errors.  Current allowed range for the software resulted in using viewing angles for the satellite detector of 5-65 degrees in 10 degree increments.  The viewing angles of 5,15,25,35,45,65 were chosen currently to aid the in replication of the Ferlay Figure 2 image above to test the model.

![](https://github.com/fitch09/Arctic_cloud_RTM/blob/main/ImagesForWiki/McaratsViewingCoords.png)

Note: Had to make a very large cloud of 20 km on x and y axis because Satellite at a height of 700 km resulted in a duplicate domain error, caused by the satellite not seeing the cloud at certain angles from that height (which results in a constant field when plated in grads).

### Phase Functions

Obtained from Mie Theory using code (used in many scientific papers to obtain phase functions) from the site libRadtran.

Oxygen used a Rayleigh scattering phase function which is built into Mcarats, so only phase functions for the water and ice cloud are necessary to generate.  Use the words 'water, and 'ice' respectively when generating the phase functions, see README.md for more details on use.  Particles of 10 micrometer size were used across the model, and should be specified in the mie code when generating these phase functions.

### Temperatures

Method was to obtain Temperatures for the layers based off of the surface temperature and formulas I found on the web.

Temperatures in the troposphere (0 to 10 km) drop an average of 6.5 degrees C per kilometer, Formula: Surface Temp - ( altitude in kilometers x 6.5) for answer in Celsius.

NASA supplies a formula that calculates the expected stratospheric (10 km to 50 km) temperature, Formula: T = -131 + (0.003 * altitude in meters) for answer in Celsius.

Current program for water cloud layer uses surface temperature of the Arctic on its Warmest recorded day (for water cloud): 118 F (320.928 K) on June 20th, 2021.



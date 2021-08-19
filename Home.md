# PROJECT TITLE: Monte Carlo Numerical Simulations for the use of Multidirectional Oxygen A-band Measurements in Estimating Cloud Top Height and Cloud Geometric Thickness for Arctic Mixed-Phase Clouds 

Principle Investigator:	Lt Col Kyle Fitch, Air Force Istitute of Technology

Intern:	Chance Starr, University at Buffalo

## Motivation and Goals
Arctic Temperatures are increasing at 2 to 3 times the rate of other regions, opening up the region to increased competition for territory and access to natural resources.  Mixed-phase clouds are the dominant cloud type in the Arctic. The goal is to model monolayer mixed-phase Arctic clouds over four different surface boundaries: snow-covered land, bare tundra, frozen (ice-covered) ocean, and open ocean, with solar zenith angles to represent spring, summer, and autumn seasons. We will vary optical and geometric thicknesses to test the limits of the model and estimate cloud top height and geometric thickness.

## Background
Photons from the sun enter the atmosphere, striking the cloud and being reflected back into a satellite detector. At a known rate, some photons will be absorbed by oxygen (21% of dry air by volume in troposphere). Satellite detectors measure reflected photons from multiple directions at wavelengths around 760 nm.  At around this wavelength, clouds act as a reflector. Knowing the initial photon count, the rate at which photons are absorbed by oxygen in the atmosphere, and the angles of the sun and satellite, one can decipher the distance the photons traveled, and calculate the cloud top height.

*INSERT BACKGROUND 1 IMAGE*

However, clouds are not ideal reflectors. Therefore, photons will penetrate the cloud top surface. By taking data from multiple viewing angles, and using the standard deviation of the apparent pressure from these different viewing angles, we may calculate the cloud geometric thickness.

*INSERT BACKGROUND 2 IMAGE*

Below is an equation which demonstrates the relationship between photon penetration distance <Z> and geometrical thickness H.

*INSERT EQUATION IMAGE*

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

*INSERT FIGURE 2 TRUE*

Above is the plot from the above paper we seek to reproduce to check our programs.

### Surface

Right now, the model only contains a simple black surface.  Later on, it will be switched to a surface representing the Arctic with now-covered land, bare tundra, frozen (ice-covered) ocean, and open ocean surface conditions modeled separately.

### Satellite Detector Angles

### Phase Functions

### Temperatures



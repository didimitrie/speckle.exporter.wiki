#How to use the Speckle Grasshopper Exporter

##Intro
It is important to keep in mind that Speckle is a _communication_ tool and not a collaborative design tool. It is geared towards presenting your parametric design and not towards allowing others to edit your design.

##1. Getting Started
Make sure you have the components properly installed (check for any blocked dlls, etc.). For a guide on how to install Grasshopper Components, please use google.

##2. The Speckle Exporter Component
The input parameters are as follows: 
###**SLD**: 
__The Parameters:__ Here you need to connect the sliders that vary your geometry. 

Behavior: 
- Integer Sliders: Speckle will iterate through ALL the values in the slider's range. I.e. if you have a slider that goes from 0 to 10, this will contribute with 11 instances.
- Double Sliders: Speckle will iterate through 6 values within the sliders's range. I.e., if you have a slider that goes from `0.00 to 1.00` speckle will iterate it at the following values: `0.00, 0.25, 0.5, 0.75, 1.00`.

###**PRF**: 
__Performance Measures:__ Here you need to connect all the **panels** that represent your evaluation criteria. 

Here's a possible list of what you might want to calculate for your design: surface areas, cost calculations, floor-to-area ratio, compactness factor, volume, printing time - the sky is the limit. Whatever you can compute in grasshopper and is a numeric value can become a performance measure. 



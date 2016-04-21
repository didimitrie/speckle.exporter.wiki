#How to use the Speckle Grasshopper Exporter

##Intro
It is important to keep in mind that Speckle is a _communication_ tool and not a collaborative design tool. It is geared towards presenting your parametric design and not towards allowing others to edit your design.

##1. Getting Started
Make sure you have the components properly installed (check for any blocked dlls, etc.). For a guide on how to install Grasshopper Components, please use google.

##2. The Speckle Exporter Component
The input parameters are as follows: 
###**SLD**: 
__The Parameters:__ Here you need to connect the sliders that vary your geometry. 

####Behavior: 

[integer slider screenshot]
- __Integer Sliders:__ Speckle will iterate through ALL the values in the slider's range. I.e. if you have a slider that goes from `0 to 10`, this will contribute with `11 instances`.


[double slider screenshot]
- __Double Sliders:__ Speckle will iterate through 6 values within the sliders's range. I.e., if you have a slider that goes from `0.00 to 1.00` speckle will iterate it at the following values: `0.00, 0.25, 0.5, 0.75, 1.00`.

- __Slider Names__: Name your sliders (right click and type something in the name box)! These will be transferred to the online viewer. If you don't do that, you will be stuck with the default `Unnamed Parameter`. Not so cool :-1: 

####The Curse of Dimensionality: Does your intended audience really need that much variation?
It's a simple curse. Consider the fact that your model is driven by two integer sliders, going from `0 to 100`. Each slider contributes `101` instances to the parameter space. This results in `101^2 = 10201` instances. __10201__!  That's a lot. Imagine you now add a third slider, this time a double number. That will add `6` instances to the parameter space, blowing things up to __61206 instances :goberserk:__. Does your intended audience really need that much variation?

Consider restricting your sliders' ranges carefully, and if that is still not enough, use a remap component to sample through the range in a more efficient manner (TODO). 

###**PRF**: 
__Performance Measures:__ Here you need to connect all the **panels** that represent your evaluation criteria. 

Here's a possible list of what you might want to calculate for your design: surface areas, cost calculations, floor-to-area ratio, compactness factor, volume, printing time - the sky is the limit. Whatever you can compute in grasshopper and is a numeric value can become a performance measure. 

__Note__: All performance measures MUST be named Grasshopper Panel Components! 

###**OBJ**:
__Dynamic objects__: Plug in here ANYTHING that moves/changes if you change the sliders! Simple as that. We're currently supporting the following: 
- Points
- Lines
- Polylines
- NurbsCurves
- Surfaces 
- Breps
- Meshes
- Coloured Meshes

__NOTE__: The simpler the mesh, the smaller the file size and the snappier your model will be when online :yum: You are encouraged to use the `simple mesh` grasshopper component, but that fails on a wide array of stuff, so... use it when you can. No official policy. 

###**STA**:
__Static objects__: Plug in here anything that DOESN'T move/change if you change the sliders. Can be seen as your "context" model. 

Supported object types: same as above :+1: 





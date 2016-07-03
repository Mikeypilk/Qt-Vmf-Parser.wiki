# Task
I want to model this on the .vmf (valve map format file) 
https://developer.valvesoftware.com/wiki/VMF

Each 3D "brush" should be in the following structure

`"plane" "(0 0 0) (0 0 0) (0 0 0)"`

Target:
Creating the model to hold the solids then I will create a openGL view to manipulate them

# Manipulating 3D Shapes
* [x] Instantiate a valid plane
* [x] Instantiate a valid brush
* [x] Calculate bounding box for the brush for multiple axis configurations

# Using matrices you can kill alot of birds with one stone...
* [x] Transform using the bounding box for the brush for multiple axis configurations
* [ ] Transform individual vertexes from a given coordinate on multiple axis configurations
* [ ] Scale the vertices that aren't part of the bounding box i.e when the brush is not a cube
* [ ] Rotate the vertices about the center
* [ ] Translate the vertices relative to a point
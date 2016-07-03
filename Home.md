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

* [ ] Translate any block with given bounding box to origin in 2D space
-----------
* [x] Transform using the bounding box for the brush for multiple axis configurations
* [ ] Transform individual vertexes from a given coordinate on multiple axis configurations
----------
* [ ] Scale the vertices 
* [ ] Rotate the vertices 
* [ ] Translate the vertices
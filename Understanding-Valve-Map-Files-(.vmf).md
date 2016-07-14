Im creating 2 Dimensional view ports for my solids and for this I need to render a 2 dimensional wire frame representation of the solid. 

Each 'plane' in the solid is composed of 3 points in the .vmf file. These three points actually make up vertices on the plane and the other vertices that are on the plane are implicit. 

For example a cube is a plane with 4 points

 a side in a solid you use 3 points to define a plane, then you calculate where all the planes intersect to 
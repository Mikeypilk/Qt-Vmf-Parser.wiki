In order to create 2 Dimensional view ports for my solids, I need to render a 2 dimensional wire frame representation of the solid.

Each 'plane' in the solid is composed of 3 points in the .vmf file. These three points actually make up vertices on the plane and the other vertices that are on the plane are implicit. Ive found that beyond a 4 sided cube/square that you need to connect together subsequent vertices with a line depending on which one is closest on the 2 dimensional plane. This means that it is impossible for you to have a brush that is concave because that is an exception to the rule. Hammer will complain about invalid brushes if you define a shape that is concave or overly complex.

In the case of an octagonal brush for instance, the x/y axis showing an octagon the plane for that is defined just be 3 of the coordinates. All of the other coordinates are provided by the other side planes. 

If you can create the solid by chanfering away corners nothing can ever go wrong!
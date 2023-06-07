How to use the Metal_Routing?!

This is written for KLayout Software, and in order to work, one should run it using Klayout's macro development environment.
An additional feature for scripted layout design...

This Script is based on turtles, and to use the script please follow the below steps.
1) Specify the specific metal layer
2) Specify the width of metal traces
3) Define the direction matrix. The first element in the direction matrix is always the angle (to specify the movement direction for turtles). Second value is the length in the specified direction.
4) Specify the source-coords as an initial coordinate to draw the metal trace
5) In the current version, dest_coords, and pad_name are not operational and you can use any value you want for these 2 parameters.

`metal_2_pad_route(Layer, width_metal, Direction_Matrix, source_coords, dest_coords, pad_name)`

For example:

`metal_2_pad_route(ly.layer(LayerInfo(105, 0)), 20, [_**0**_, 100, _**90**_, 150, _**0**_, 50, _**90**_, 100, _**0**_, 60], [0.0, 0.0], [21.0, 25.0], 'test_trace')`

![image](https://github.com/SadraRK/Metal_Routing/assets/91319411/e7ad6bf0-56e2-4d07-8833-a375efd2928a)


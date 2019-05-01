There are some tools to analyse the mesh terrain you create while you create it.  

### Comparing two terrains against each other:
You can compare one terrain mesh against another one by using the "Terrain Diff" component. This will compare each vertex point of one mesh to the corresponding point on another. It shown the height difference on the Z axis from one terrain to the other and can therefore tell you how much one terrain differs from the other in its height.  
The result is shown graphically by coloring hte mesh according to the height deviation. You can specify at which height the mesh is fully colored and use that to specify a minimum or maximum deviation.

[IMAGE: Terrain diff]

### Analyzing the slope of the terrain:
You can analyze the slope of a terrain mesh by using the "Terrain Slope" component.  
This will calculate the angle of each face on the mesh and color it from blue to red according to how much its normal deviates from vertical. Blue means a horizontal flat surface and red means 90 degrees perpendicular.

[IMAGE: Terrain slope]
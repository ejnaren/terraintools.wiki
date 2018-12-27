First of, these tools are made for Rhinoceros and Grasshopper.
So make sure you have the latest Rhino and GH installed and lets get started.

The folowing is a nice little run though of the typical workflow for using the terrain tools.
Its kept simple by design so if you need more info on a particular component you can find it in the documentation section of this wiki.

To create a terrain you start out by using curves to describe the shape of the terrain.
You can create a series of curves yourself or you can use contour curves from CAD files that describe an area.
Its rather easy to explain the workflow by running through each component. If you need to read more about each input and output of the components you can visit the documentation section. Here goes:

### 1: Create Terrain:
You use the "CREATE TERRAIN" components to create a mesh terrain from a set of curves. You can set the initial degree of details in the resolution input. The resolution is based on the document units. So if you work in meters a resolution of 5 means the terrain would be defined by points at approximately 5m along each of the input curves.

[IMAGE:Create terrain comp]

When you have created a terrain you can now export it as you wish or further detail and analyse it with the following other terrain tools:

### 2: Edit Terrain:
If you are not satisfied with the initial terrain or you need to have areas with more  or less detail you can adapt areas of the terrain created by putting the terrain mesh through the "EDIT TERRAIN" component.
This works in much the same way as when you create terrain from scratch but instead works on an existing mesh terrain and modifying it.  

[IMAGE:Edit Terrain Comp]

You can get quite far with just these two components by chaining more "EDIT TERRAIN" components after each other with more and more detailing.

[IMAGE: Chained Edit Terrain comp]

### 3: "Flatten Terrain"
Sometimes you need a larger area of the mesh adapted or flattened. This can be tedious to do with the open curves approach mentioned above.  
This problem can be solved with the "FLATTEN TERRAIN" component. This component works with closed curves and creates a linear area of levelled terrain inside the curve.

[IMAGE: Flatten Terrain comp]

### "Split Terrain" and "Seperate Terrain":
These two components makes it possible to divide the terrain into smaller areas. This is very useful for isolating editing of a large mesh for performance reasons or just to have different areas of the terrain have different functions, like Roads, fields and water.
The difference bewteen the two is that one actually splits the mesh faces (which is performance heavy) and the other one sorts the mesh faces based on the inclusion inside an area. Knowing when to use each is very important to get a nice, smooth performance while editing large terrains.

[IMAGE: Split Terrain comp]

These few components actually make up the core of the tools for creating and manipulating the terrain.  
But there are also some components to help analyze the terrain you work with:

### "Terrain Contours:
This component creates contour curves from the terrain based on a certain height distance. These can be smoothed for a little more visually pleasing style by sacrificing a little accuracy to the original mesh.

[IMAGE:Terrain Contours]

### "Terrain Slope":
To visualize how steep the terrain you create is, you can use the "Terrain Slope" component. It will colour the mesh based on the angle of the mesh from horizontal.

[IMAGE:Terrain Slope]

### "Terrain Diff":
When you adapt one terrain based on another it can be useful to visualize the difference from on mesh to another.
The "Terrain Diff" component does this by measuring the difference in height between the two meshes.

[IMAGE:Terrain Diff]

Apart from the tools to work on the mesh terrain itself there are also some utility tools to work with the curves that form the base for the terrain creation.  

### "Curve elevation":
This simple component shows the height of a curve along its length to help control the height of the terrain while you create it.

[IMAGE:Curve Elevation]

### "Project to terrain":
This component projects a set of curves horizontally onto the terrain surface.

[IMAGE:Project to terrain]

### "Curve on terrain"
This component creates a loose copy of a curve on a terrain surface. Useful for creating smooth paths or roads.

[IMAGE:Curve on terrain]

### "Terrain Pts":
This component creates a list of XYZ coordinates for each point defining the mesh terrain.  
This is very useful to transfer your terrain to other applications that might not support the mesh directly, ie. Revit.

[IMAGE:Terrain Pts]

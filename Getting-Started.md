#Getting Started using terrain tools.

First of, these tools are made for Rhinoceros and Grasshopper.
So make sure you have the latest Rhino and GH installed and lets get started.

The folowing is a great little run though of the typical workflow for using the terrain tools.
Its kept simple by design so if you need more info on a particular component you can find it in the documentation section og this wiki.



### Getting started:
To create a terrain you start out by using curves to describe the shape of the terrain.
You can create a series of curves yourself or you can use contour curves from large CAD files that describe a whole area.  

Its rather easy to explain the workflow by running through each component. If you need to read more about each input and output of the components you can visit the documentation section. Here goes:

### 1: Create Terrain
You do this by using curves that will form the mesh making out the terrain.

### 2: Edit Terrain
There are special components to edit the terrain you just created or in fact any mesh terrain that you might find also those that is not created with these tools.

### 3: Bake or Export Terrain
When you are finished you can either bake the terrain or you can export it as a mesh or simply as a list of XYZ points for use in other software.

There are more tools than those mentioned above. You can find a detailed walkthrough detailing the process as mentioned in this wiki.



### 1: Create Terrain:
You use the "CREATE TERRAIN" components to create a mesh terrain from a set of curves. You can set the initial degree of details in the resolution input. The resolution is based on the document units. So if you work in meters a resolution of 5 means the terrain would be defined by points at approximately 5m along each of the input curves.

### 2: Adapt Terrain:
If you are not satisfied with the initial terrain or you need to have areas with more  or less detail you can adapt areas of the terrain created by putting the terrain mesh through the "ADAPT TERRAIN" component.  

This works in much the same way as when you create terrain from scratch but instead works on an existing mesh terrain and modifying it.  

You can get quite far with just these two components by chaining more "ADAPT TERRAIN" components after each other with more and more detailing.

### 3: "Flatten Terrain"
Sometimes you need a larger area of the mesh adapted or flattened. This can be tedious to do with the open curves approach mentioned above.  
This problem can be solved with the "FLATTEN TERRAIN" component. This component works with closed curves and creates a linear area of levelled terrain inside the curve.

These few components actually make up the core of the tools for creating and manipulating the terrain.  
But there are also some components to help analyze the terrain you work with:

### "Terrain Contours:
This component creates contour curves from the terrain based on a certain height distance. These can be smoothed for a little more visually pleasing style by sacrificing a little accuracy to the original mesh.

### "Terrain Slope":
To visualize how steep the terrain you create is, you can use the "Terrain Slope" component. It will colour the mesh based on the angle of the mesh from horizontal.

### "Terrain Diff":
When you adapt one terrain based on another it can be useful to visualize the difference from on mesh to another.
The "Terrain Diff" component does this by measuring the difference in height between the two meshes.

Apart from the tools to work on the mesh terrain itself there are also some utility tools to work with the curves that form the base for the terrain creation.  

### "Curve elevation":
This simple component shows the height of a curve along its length to help control the height of the terrain while you create it.

### "Project to terrain":
This component projects a set of curves horizontally onto the terrain surface.

### "Curve onto terrain"
This component creates a loose copy of a curve on a terrain surface. Useful for creating smooth paths or roads.

### "Terrain Pts":
This component creates a list of XYZ coordinates for each point defining the mesh terrain.  
This is very useful to transfer your terrain to other applications that might not support the mesh directly, ie. Revit.

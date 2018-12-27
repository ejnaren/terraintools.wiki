#Getting Started using terrain tools.

First of, these tools are made for Rhinoceros and Grasshopper.
So make sure you have the latest Rhino and GH installed and lets get started.

The folowing is a great little run though of the typical workflow for using the terrain tools.
Its kept simple by design so if you need more info on a particular component you can find it in the documentation section og this wiki.

# Terrain Tools
## The what...
These components help create large mesh terrain formations in Rhinoceros easily be using curves and Grasshopper.  
This toolbox consists of several components to help create, edit and export these formations in and from Rhino. The components can be changed to get different results as shown in the introduction section.

## The why...
Traditionally several workflows are used to create terrain in different applications. But many of these has undesired side effects. In example extruding contour curves results in stepped terrain. Triangulation based on points are impossible to work with for smooth terrains, paths and roads. Subdivision surfaces have limited control of the detailing of the terrain.

These terrain tools solve this by using easily editable curves and by ellting the user define the degree of detailing.
Apart from that there are several utilities to help analyze the terrain on the way.

## The how...
Following section describes how to get started using these tools.

### Installation:
All the terrain tools are independant Grasshopper components. They are easily used by copying them from the TerrainTools.gh file. If you want to have them in the toolshelf of Grasshopper you can copy them into the User Object folder like any other comonent.

### Contribution:
These tools are regular clusters made of regualar GH components and there is nothing stopping anyone from opening them up and looking inside or change them. This is deliberately to help share the thinking behind the tools and to encourage sharing. Its considered polite curtesy to share comments and any improvements made to these tools in the spirit of Open Source software. Thank you.

### Getting started:
To create a terrain you start out by using curves to describe the shape of the terrain.
You can create a series of curves yourself or you can use contour curves from large CAD files that describe a whole area.  

Its rather easy to explain the workflow by running through each component. If you need to read more about each input and output of the components you can visit the documentation section. Here goes:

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

## Roadmap and plans for the future:
I have plans to support these tools and try to fix any bugs reported and to further optimize and streamline them if I find ways to do so.  
There are not planned any new features right now as they support all the use cases in my workflows.  
That being said if anybody finds ways to improve the tools or have ideas for new ones I am happy to listen to them although my time is limited and I cant guarantee to find time to solve everything.

## Thanks
I created these tools to help solve annoying problems in my workflows and by releasing them I hope they can be of help to others as well. Thank you to the McNeel team who make these amazing tools a possibility.

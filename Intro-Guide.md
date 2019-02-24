First of, these tools are made for Rhinoceros and Grasshopper.
So make sure you have the latest Rhino and GH installed and lets get started.

The folowing is a nice little run though of the typical workflow for using the terrain tools.
Its kept simple by design so if you need more info on a particular component you can find it in the documentation section of this wiki.

To create a terrain you start out by using curves to describe the shape of the terrain.
You can create a series of curves yourself or you can use contour curves from CAD files that describe an area.
Its rather easy to explain the workflow by running through each component. If you need to read more about each input and output of the components you can visit the documentation section. Here goes:

### 1: Create Terrain:
You use the "CREATE TERRAIN" components to create a mesh terrain from a set of curves. You can set the initial degree of details in the resolution input. The resolution is based on the document units. So if you work in meters a resolution of 5 means the terrain would be defined by points at approximately 5m along each of the input curves.

![Create Terrain geometry](https://github.com/ejnaren/terraintools/raw/master/Docs/Imgs/Create%20Terrain%20Geometry.png)
![Create Terrain components](https://github.com/ejnaren/terraintools/raw/master/Docs/Imgs/Create%20Terrain%20Components.png)

In the above example we create a terrain by feeding contour curves into the Create Terrain component (A) and get the mesh terrain out as a result (B).  
When you have created a terrain you can now export it as you wish or further detail and analyse it with the following other terrain tools:

### 2: Edit Terrain:
If you are not satisfied with the initial terrain or you need to have areas with more  or less detail you can adapt areas of the terrain created by putting the terrain mesh through the "EDIT TERRAIN" component.
This works in much the same way as when you create terrain from scratch but instead works on an existing mesh terrain and modifying it.  

![Create Terrain geometry](https://github.com/ejnaren/terraintools/raw/master/Docs/Imgs/Edit%20Terrain%20Geometry.png)
![Create Terrain geometry](https://github.com/ejnaren/terraintools/raw/master/Docs/Imgs/Edit%20Terrain%20Components.png)

In the above example we added a house and therefore edit the terrain we just created by adding a driveway and a flat area at the back of the house.  
You can get quite far with just these two components by chaining more "EDIT TERRAIN" components after each other with more and more detailing.

![Create Terrain geometry](https://github.com/ejnaren/terraintools/raw/master/Docs/Imgs/Chain%20Terrain%20Geometry.png)
![Create Terrain geometry](https://github.com/ejnaren/terraintools/raw/master/Docs/Imgs/Chain%20Terrain%20Components.png)

In the above example we further edit the terrain by adding a flat area in front of the house as well by chaining the first edited terrain with another Edit Terrain component. Notice that the terrain near the curve is following the curve but there is some terrain sticking up near the house because it is too far away from the curve to be affected by it.

### 3: "Flatten Terrain"
Sometimes you need a larger area of the mesh adapted or flattened. This can be tedious to do with the open curves approach mentioned above.  
This problem can be solved with the "FLATTEN TERRAIN" component. This component works with closed curves and creates a linear area of levelled terrain inside the curve.

![Flatten Terrain Geometry](https://github.com/ejnaren/terraintools/raw/master/Docs/Imgs/Flatten%20Terrain%20Geometry.png)
![Flatten Terrain Components](https://github.com/ejnaren/terraintools/raw/master/Docs/Imgs/Flatten%20Terrain%20Components.png)

In the above example we make the area under the house flat by using the Flatten Terrain component.

### "Split Terrain" and "Seperate Terrain":
These two components makes it possible to divide the terrain into smaller areas. This is very useful for isolating editing of a large mesh for performance reasons or just to have different areas of the terrain have different functions, like Roads, fields and water.
The difference bewteen the two is that one actually splits the mesh faces (which is performance heavy) and the other one sorts the mesh faces based on the inclusion inside an area. Knowing when to use each is very important to get a nice, smooth performance while editing large terrains.

[IMAGE: Split Terrain comp]

In the above example we split the driveway into its own area using the Split Terrain component.

These few components actually make up the core of the tools for creating and manipulating the terrain.  
But there are also some components to help you work with curves, analyze the terrain you are working on or exporting it to other applications.  
Follow the additional guides to learn more.

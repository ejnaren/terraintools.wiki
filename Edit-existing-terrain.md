### Step 1: Get a mesh terrain

To edit a mesh terrain you of course need a mesh terrain to edit.  
There are lots of ways to get one, but most often you either reference an existing mesh directly from rhino or you can use the mesh terrain output from one of the other components of the Terrain Tools.  
To edit this terrain you feed it into the [Mesh] input of the "Edit Terrain" component.  

![Edit Terrain Component](https://github.com/ejnaren/terraintools/raw/master/Docs/Imgs/Edit%20Existing%20Terrain%200.png)

### Step 2: Design you edits

You then need to describe how you want the terrain to change. You do this by feeding the component one or more curves that describe how you want the terrain to be shapes in some area. This is exactly like when creating a terrain from scratch but the edits can be isolated to smaller areas of the whole terrain if you want. No need for curves where you dont want the terrain to change.  

![Edit Terrain Component](https://github.com/ejnaren/terraintools/raw/master/Docs/Imgs/Edit%20Terrain%20Components.png)

The component also wants a [Res] input. This is the same as when creating a terrain from scratch and describes the resolution to use for the curves you use to edit the terrain. Be careful that you input numbers that make sense in regards to you files units. Dont input millimeters if your file is in meters.  
The [Res] input of the "Edit Terrain" curve is seperate from the one in the "Create Terrain" component and you can therefore create areas with finer detailing by using smaller [Res] values. More on this in the "Chaining components" guide.  

![Edit Terrain Component](https://github.com/ejnaren/terraintools/raw/master/Docs/Imgs/Edit%20Existing%20Terrain%201.png)
![Edit Terrain Component](https://github.com/ejnaren/terraintools/raw/master/Docs/Imgs/Edit%20Terrain%20Components.png)

## Step 3: Adjust the affected radius

The last step is to decide the distance from the editing curves you want the terrain to be affected.  
You set the [Radius] input to the distance you want the the curves to have an effect. Say for intance that you input "5" into the [Radius] input in a rhino file with meters as units. The curve will then change the terrain and control its shape but only withing 5 meters of itself.

![Edit Terrain Component](https://github.com/ejnaren/terraintools/raw/master/Docs/Imgs/Edit%20Existing%20Terrain%202.png)
![Edit Terrain Component](https://github.com/ejnaren/terraintools/raw/master/Docs/Imgs/Edit%20Terrain%20Components.png)

And thats it. You can now go and edit the digital world as you see fit.
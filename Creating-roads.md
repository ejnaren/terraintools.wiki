### Step 1: Create freeform curves
Roads are typically made in two steps. One to shape the raod geometry and another one to seperate the road part of the mesh to give it another material or color.  
There are many different ways to create the road shape with these Terrain Tools.  
Usually roads are either formed by (A) directly drawing them into the contours that define the terrain.  
Or alternatively (B) they are added to the terrain in a sepreate step.

#### Method A: Create freeform road as part of initial terrain:

![Road as part of the contours](https://github.com/ejnaren/terraintools/blob/master/Docs/Imgs/Road%20Freeform%20Terrain.png)

You can choose to create a road in your terrain by drawing its shape into the terrain curves as part of the contours.  
This method is often used when you get map data where the roads are already part of the contours. In this case the road is baked into the terrain and they can be difficult to manipulate, so in meny cases the secons method is more convenient:

#### Method B: Create a terrain and add the road afterwards:

![Add road shape to terrain as seperate step](https://github.com/ejnaren/terraintools/blob/master/Docs/Imgs/Edit%20Existing%20Terrain%201.png)

This method uses the fact that you can chain components. First use the "Create Terrain" component to create a full terrain with little concern of the road. Afterwards you create a set of freeform curves that describe the road shape and you can then use the "Edit Terrain" component to adapt the terrain mesh to the road curves.  
This way you nicely seperate the two processes and keep everything tidy and easy to edit.

### Step 2: Seperate the material for the terrain and the road
After creating the road with either method A or B you can seperate the mesh part made up by the road curves and give it another material.  
To do this you need to make sure the roade curves form only closed curves and then use the "Seperate Terrain" component to isolate the mesh faces inside the road curve.

And thats all there is to it. Now you can make roads from here to Rome if you need to.
### Step 1: Create freeform curves
There are many different ways to create roads with these Terrain Tools but i usually make use of either of two ways:

#### Method A: Create freeform road as part of initial terrain:

[IMAGE: Freeform Road Curves]

You can choose to create a road in your terrain by simply drawing it into the terrain curves as freeform curves.  
This method is suitable for when you are creating a terrain or part of a terrain from scratch as you dont have to worry too much about about contour curves to cross the road curves and create a messed up mesh.

#### Method B: Create a terrain and add the road afterwards:

[IMAGE: Terrain + added road]

This method uses the fact that you can chain components. First use the "Create Terrain" component to create a full terrain with little concern over the road. Afterwards you create a set of freeform curves that only describe the road shape and you can then use the "Edit Terrain" component to adapt the terrain mesh to the road curves.  
This way you nicely seperate the two processes and keep everything tidy.

### Step 2: Seperate the material for the terrain and the road
After creating the road with either method A or B you can seperate the mesh part made up by the road curves and give it another material.  
To do this you need to make sure the roade curves form only closed curves and then use the "Seperate Terrain" component to isolate the mesh faces inside the road curve.

And thats all there is to it. Now you can make roads from here to Rome if you need to.
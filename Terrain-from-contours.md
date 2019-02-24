### Step 1: Feed the "Create Terrain" component

To create a terrain from a set of contour curves you will use the "Create Terrain" component.
In this example we use "contours" as in flat curves that describe the terrain.  
Its important to note that the component does not care if the curves are not flat as long as they are not on top of eac other. Contour lines do never cross each other.

![Create Terrain geometry](https://github.com/ejnaren/terraintools/raw/master/Docs/Imgs/Create%20Terrain%20Geometry.png)
![Create Terrain components](https://github.com/ejnaren/terraintools/raw/master/Docs/Imgs/Create%20Terrain%20Resolutions.png)

You feed the contour curves into the component via the [Crvs] input.  
You can do this directly or ie. use the "pipeline" component of Grasshopper to create a realtime link to creating your terrain when you draw you curves.

### Step 2: Set the resolution.

You also need to set the [Res] input to something reasonable. This is simply the approx. distance between the sampled points on the curves that will make up the vertices on your terrain mesh.  
A good rule of thumb here is to use a value that is somewhere near the average distance between you contour curves when seen from above (on the XY plane).
As shown on the figures below, the component will try and respect the hape of the curves even though the resolution is much bigger. It does this by detecting the changes in the curve direction to optimize the shape.

![Different resolutions](https://github.com/ejnaren/terraintools/raw/master/Docs/Imgs/terrain%20from%20contours%20steps%20resolution.jpg)

And of course be sure to take into account the units your rhino file is using. If you file is using mullimeters but you input "5" into the [Res] component because you meant 5 meters between each sample point... you will get a lot (!) of vertices on your mesh and Rhino might very well decise to stop cooperating. Fair warning.

And thats it. You have created a terrain from a set of contour curves.


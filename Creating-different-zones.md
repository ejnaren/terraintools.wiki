You can use the "Seperate Terrain" and "Split Terrain" components to create different zones or areas of a single mesh terrain. It is also very useful to isolate smalle areas of a terrain for better performance. 

### Step 1: Get a curve for the seperation

If you have a mesh you want to split inmto two areas, you first need to have a curve that shows where you want the border between the two areas to be. This curve needs to be closed or otherwise the splitting algorithm does not know how to sort faces from one side of the curve from the other. But it does not need to be lying on the mesh terrain and can be a totally flat curve hanging in above the terrain is you want. 

[IMAGE: Seperated terrain + road]

Connect this curve and the terrain mesh to either of the "Seperate Terrain" or the "Split Terrain" component.  
The component will then output two meshes. One with all the faces from the inside of the splitting curve when seen from above and one with all the faces from the outside.  
Choosing which component to use is important and is explained a little further down in this text.  

### Step 2: You can chain splitting components.

From the first split or seperation you are handed two new meshes. And these can be split again by chaining on a new "Seperate Terrain" or "Split Terrain" component.  

[IMAGE: Splitting chaining x 3 (terrain + water + road + path]

As with the creation of the terrain itself there is not limit to how many times you can split a terrain and by chaining you get a very intuitive understanding of the heirarchy of the different areas. It is of course important to choose which areas are split in which order to get the right materials on the right areas as shown in the following illustration:



### When to use the "Seperate Terrain" and the "Split Terrain"?

[IMAGE: Split vs Seperate]
 
This guide uses the "Seperate Terrain" component, but it is identical to the "Split Terrain" component in most regrads. The difference is that the splitting component can split the terrain more precisely and will often be able to split the mesh triangles that make up the terrain mesh. This makes it easy to create rather precise cuts in the terrain.  
But the splitting function of of large meshes is not very stable and is very slow. It can create wierd artefacts at edges and it can make your Rhino application hang for a very long time if you are not careful.  

The "Seperate Terrain" component on the other hand only sorts which triangles are already inside a curve and which are not. This is very very fast compared to the splitting approac hand leads to xero artefacts. In cases where the terrain mesh faces are already marking two different areas, this is by all means the best way to create different areas of the mesh.  
An example of this could be when you use a curve to create a shape of a road and you can use the same curve to specify where you want to seperate the grass part of a terrain from the asphalt part of the terrain mesh.
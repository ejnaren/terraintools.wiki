### Step 1: Chains are made of links

The "Create terrain" component outputs a mesh terrain.  
The "Edit terrain" takes a mesh terrain and again spits out a mesh terrain.  
But if you create a terrain from a set of curves why would you want to edit it right after you created it? Why would you want to chain these components?  

[IMAGE: Create terrain -> edit terrain]

The answer is that you might want to create a large terrain at one resolution and then refine it in one small area at a finer detail. This can improve performance and quality of your workflow a lot.  
To do this you simply input the output from either the "Create Terrain", "Edit Terrain" or "Flatten Terrain" component into another "Edit Terrain" or "Flatten Terrain" component.

[IMAGE: Terrain with local refinement]

And as the "Edit Terrain" component outputs a new mesh terrain you can potentially add as many "links" to this chain as you want untill you have the terrain detail you want

[IMAGE: Large terrain -> local Roads -> sub roads -> house fit]

Actually there no more to it than that. So thats it. You can now edit 
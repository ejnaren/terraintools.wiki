### Step 1: Chains are made of links

The "Create terrain" component outputs a mesh terrain.  
The "Edit terrain" takes a mesh terrain and again spits out a mesh terrain.  
But if you create a terrain from a set of curves why would you want to edit it right after you created it? Why would you want to chain these components?  

[IMAGE: Create terrain -> edit terrain]

The answer is that you might want to create a large terrain a one resolution and then refine it in one small area at a finer detail. This can improve performance and wuality of your workflow a lot.  

[IMAGE:]

And 
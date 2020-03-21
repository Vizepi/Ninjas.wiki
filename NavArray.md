# Description
The navigation graph is a grid that encompass the whole level and defines space properties for each 1mx1m square of the level. This system is used for enemies navigation (patroling and chasing), but other mecanisms are used for combat related behaviours (detection, attack...)

# Graph structure
The graph is built as an octree (quadtree in our case because it is for 2D usage). Each node of the graph contains children nodes or an array of cells, and in case of children nodes, . As an exemple:

This is a simple scheme of a level<br/>
[[https://github.com/Vizepi/Ninjas/blob/master/Wiki/technical_documentation/navgraph/level_scheme_0.png|alt=Scheme of the level]]<br/>
Then we have the quadtree on top of it<br/>
[[https://github.com/Vizepi/Ninjas/blob/master/Wiki/technical_documentation/navgraph/level_scheme_1.png|alt=Level with quad tree]]<br/>
And finally we can ignore some nodes as they are empty<br/>
[[https://github.com/Vizepi/Ninjas/blob/master/Wiki/technical_documentation/navgraph/level_scheme_2.png|alt=Remove empty nodes]]<br/>

The final description of the NavGraph looks like this:

# Description
The navigation graph is a grid that encompass the whole level and defines space properties for each 1mx1m square of the level. This system is used for enemies navigation (patroling and chasing), but other mecanisms are used for combat related behaviours (detection, attack...)

# Graph structure
The graph is built as an octree (quadtree in our case because it is for 2D usage). Each node of the graph contains children or an array of cells.
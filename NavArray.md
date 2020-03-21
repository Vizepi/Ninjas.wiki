# Description
The navigation array is a grid that encompass the whole level and defines space properties for each 1mx1m square of the level. This system is used for enemies navigation (patroling and chasing), but other mecanisms are used for combat related behaviours (detection, attack...)

# Array structure
The NavArray is built as 2D array where each entry contains a sub-array of 1m*1m cells. As an exemple:

This is a simple scheme of a level<br/>
[[https://github.com/Vizepi/Ninjas/blob/master/Wiki/technical_documentation/navgraph/level_scheme_0.png|alt=Scheme of the level]]<br/>
Then we have the quadtree on top of it<br/>
[[https://github.com/Vizepi/Ninjas/blob/master/Wiki/technical_documentation/navgraph/level_scheme_1.png|alt=Level with quad tree]]<br/>
And finally we can ignore some nodes as they are empty<br/>
[[https://github.com/Vizepi/Ninjas/blob/master/Wiki/technical_documentation/navgraph/level_scheme_2.png|alt=Remove empty nodes]]<br/>

The NavArray contains null entries where there is nothing, and generates cell sub-arrays in other cases.

# Cell sub-array


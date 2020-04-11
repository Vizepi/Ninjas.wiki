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
Each non-null entry in the NavArray contains a square array of cells. Each cell defines a number of properties as a bitfield:
- <b>Does the cell have ground</b>, meaning that an agent can walk on it
- <b>Does the cell have ceiling</b>, mening that an agent can jump
- <b>Does the cell have a left wall</b>
- <b>Does the cell have a right wall</b>
- <b>Does the cell conatins a ladder</b>
- <b>Does the cell contains a hideout</b> meaning that the player can be hidden here
- <b>Is the ground thin</b>, only relevant if cell has ground
- <b>Is the ceiling thin</b>, only relevant if cell has ceiling

# Serialization
The NavArray is read from a file when the level is loaded. The file should be generated during the level conception phase. The format of the file can be represented with the following C structure:

In the following structure the lengths of types are:
| Type name | Size    | Notes    |
|-----------|---------|----------|
| byte      | 1 byte  | unsigned |
| char      | 1 byte  |          |
| short     | 2 bytes |          |
| int       | 4 bytes |          |
| float     | 4 bytes | IEEE-754 |

```csharp
struct NavArrayFile {
    short     version;        // Version of the NavArray
    byte      cellSquareSize; // Size of the square of block, 10 means 10x10 cells
    short     broadphaseXMin; // Minimal x position of the broadphase, in cellSquareSize
    short     broadphaseYMin; // Minimal y position of the broadphase, in cellSquareSize
    short     broadphaseXMax; // Maximal x position of the broadphase, in cellSquareSize
    short     broadphaseYMax; // Maximal y position of the broadphase, in cellSquareSize
    byte *    blockBits;      // Bitfield of used blocks.
    short **  blocks;         // Content of each blocks
};
```

Here is a description of each field:

- <b>version</b> is incremented at each new revision of the file format.
- <b>cellSquareSize</b> is the length of the side of a square of cells. It defines the size of each block.
- <b>broadphase</b> fields define the rectangle that the NavArray encompass. To convert to world positions, they have to be multiplied by `cellSquareSize`.
- <b>blockBits</b> is a bitfield containing the state of each entry in the NavArray. If the bit is 0, then the entry is null. The number of bytes in `blockBits` can be computed by `(((xMax-xMin)*(yMax-yMin)+7)&7)>>3`.
- <b>blocks</b> is the array containing cells. Each pointeur points to a `cellSquareSize*cellSquareSize` long array of short. Each short encodes the properties of the cell with bitfield. The null entries are not in this array; each entry in the array correspond to the next high bit in the `blockBits` field.
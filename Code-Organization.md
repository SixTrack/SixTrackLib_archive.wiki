SixTrackLib contains parametric maps that track particle coordinates. The parameters of the all maps, organized as elements of different types, are stored in two monodimensional arrays: `seqf` stores all the floating point parameters and `seqi` serves as a index to obtain the data associated to an element and the integer parameters. An element is indentifiend by the index `elemid` in seqi from where the element data starts.

| pos       | name | description |
| ----      | ---  | --- |
| ...       |  previous elements |
| elemid+0  | type | integer that identifies the type of map to which the data belong|
| elemid+1  | indexf | index from which the floating point parameters starts in `seqf`|
| elemid+...| integer parameters needed by the map if any |
|   ...  |   next element|

The particle data is store in two arrays: `coordf` containing constants and blocks of coordinates, `coordi` contains structural constants like the number of coordinates per particle and the number per particle


SixTrackLib uses 2 arrays (`seqi`, `seqf`) that contains the lattice information and 2 arrays (`coord`,`coordf`). The arrays are needs to be built according to the following structures.

## Sequence data

Each element is defined through a defined number of floating point and integer parameters pa

# Introduction
SixTrackLib contains parametric maps that track particle coordinates.

## Sequence Data
The parameters of the all maps, organized as elements of different types, are stored in two monodimensional arrays: `seqf` stores all the floating point parameters and `seqi` serves as a index to obtain the data associated to an element and the integer parameters. An element is indentifiend by the index `elemid` in seqi from where the element data starts.

`seqi` structure

| pos       | name | description |
| ----      | ---  | --- |
| ...       |  previous elements |
| elemid+0  | type | integer that identifies the type of map to which the data belong|
| elemid+1  | indexf | index from which the floating point parameters starts in `seqf`|
| elemid+...| integer parameters needed by the map if any |
|   ...  |   next element|

`seqf` structure

| pos       | name | description |
| ----      | ---  | --- |
| ...       |  previous elements |
| indexf+0  | <arg1> | first argument used by the map|
| indexf+...| any other argument used by the map |
|   ...  |   next element|

The maps are list here [MapList](wiki/MapList) where the name and the order in `seqi` and `seqf` file are specified.

## Particle Data

The particle data is store in two arrays: `coordf` containing constants and blocks of coordinates, `coordi` contains structural constants like the number of coordinates per particle and the number per particle.

`coordi` structure
| pos       | name | description |
| ----      | ---  | --- |
| 0     |  `npart` | number of particles |
| 1     |  `ndim`  | number coordinates per particle |
| 2     |  `startf`  | index in the `coordf` where the coordinates start|
| 3     |  `ndimi`   | number of integer constants per particle|
| 4     |  `starti`  | index in the `coordi` where the per particle integer data start|
| ...   |  ....    | user defined integer constants |
| `istart + ndimi*i + 0`| per particle integer constants |
| `istart + ndimi*i + ...`| per particle integer constants |

`coordf` structure
| pos  | name | description |
|----|-----|
| `0`    | .. | first floating point constant |
| ...   |  ....    | other floating point constants |
| `startf + ndim * i + j` | coordinate `j` of particle `i` |
 



| elemid+0  | type | integer that identifies the type of map to which the data belong|
| elemid+1  | indexf | index from which the floating point parameters starts in `seqf`|
| elemid+...| integer parameters needed by the map if any |
|   ...  |   next element|



SixTrackLib uses 2 arrays (`seqi`, `seqf`) that contains the lattice information and 2 arrays (`coord`,`coordf`). The arrays are needs to be built according to the following structures.

## Sequence data

Each element is defined through a defined number of floating point and integer parameters pa

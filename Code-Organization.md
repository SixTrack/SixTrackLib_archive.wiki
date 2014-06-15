# Introduction
SixTrackLib contains parametric maps that track particle coordinates. All data read and written is organized in 4 arrays

| name | type | Description|
| ----- |-----| ------
| seqi | int array | Sequence integer data|
| seqf | double array | Sequence floating point data|
| coordi | int array | Coordinate integer data|
| coordf | double array | Coordinate floating point data|

## Sequence Data
The parameters of the all maps, organized as elements of different types, are stored in two monodimensional arrays: `seqf` stores all the floating point parameters and `seqi` serves as a index to obtain the data associated to an element and the integer parameters. An element is indentifiend by the index `elemid` in `seqi` from where the element data starts.

`seqi` structure

| pos       | name | description |
| ----      | ---  | --- |
| ...       |  previous elements |
| elemid+0  | itype | integer that identifies the type of map to which the data belong|
| elemid+1  | idxsf | index from which the floating point parameters starts in `seqf`|
| elemid+...| integer parameters needed by the map if any |
|   ...  |   next element|

`seqf` structure

| pos       | name | description |
| ----      | ---  | --- |
| ...       |  previous elements |
| idxsf+0  | <arg1> | first argument used by the map|
| idxsf+...| any other argument used by the map |
|   ...  |   next element|

The maps are list here [MapList](wiki/MapList) where the name and the order in `seqi` and `seqf` file are specified.

## Particle Data

The particle data is store in two arrays: `coordf` containing constants and blocks of coordinates, `coordi` contains structural constants like the number of coordinates per particle and the number per particle.

`coordi` structure

| pos       | name | description |
| ----      | ---  | ----------- |
| 0     |  `npart` | number of particles |
| 1     |  `ndim`  | number coordinates per particle |
| 2     |  `idxpf`  | index in the `coordf` where the coordinates start|
| 3     |  `ndimi`   | number of integer constants per particle|
| 4     |  `idxpi`  | index in the `coordi` where the per particle integer data start|
| ...   |  ....    | user defined integer constants |
| `istart+ndimi*i+0`| per particle integer constants |
| `istart+ndimi*i+...`| per particle integer constants |

`coordf` structure


| pos  | name | description |
|----|-----|----------|
| `0`    | .. | first floating point constant |
| ...   |  ....    | other floating point constants |
| `idxpf+ndim*i+j` | coordinate `j` of particle `i` |

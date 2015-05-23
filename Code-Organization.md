# Introduction
SixTrackLib contains parametric maps that track particle coordinates. Map parameters are organized in elements. From an element All data is organized in 4 arrays

| name | type | Description|
| ----- |-----| ------
| `elemi` | int array | Element integer data|
| `elemf` | floating point array | Element floating point data|
| `parti` | int array | Particle integer data|
| `partf` | floating point array | Particle floating point data|

Each element is identified by an index `elemid` such that 

* `mapid=elemi[elemid]` where `mapid` identify the associated map
* `mapst=elemi[elemid+1]` and `elemf[mapst]` is the first floating point map parameters
* `elemi[elemid+2]` if the first integer map parameter if any

Similarly a particle is associated with a `partid` such that:

* `partf[partid]` is the first floating point coordinate of the particles
* `parti[partid]` is the first integer coordinate of the particles
* `npart=parti[0]` is the total number of particles
* `ndimf=parti[1]` is the number of floating point coordinates per particle
* `ndimi=parti[2]` is the number of integer coordinates per particle


Each elem has an associated methods:

* `elem_init(elemi, elemf, elemid)`: to be called any time the parameters are updated to ensure consistency between derived inter-dependent parameters
* `elem_map(elemi, elemf, elemid, parti, partf, partid)`: maps that track one particle and substitute final coordinate to initial coordinates
* `elem_mapv(elemi,elemf, elemid, parti, partf, partid, partn)`: same as before, but track multiple particles whose id are `partid+i*ndimf` for `i` in `0..partn-1`.


The maps are organized in groups sharing the same coordinate conventions and are listed here:
* [[Generic Maps]] Generic maps like: elem loop, parameters expression, counters
* [[Sixtrack Maps]] Maps implementing SixTrack tracking engine
* [[Nd Maps]] Abstract 2D, 4D, 6D maps



listed here [MapList](wiki/MapList) where the name and the order in `elemi` and `elemf` arrays are specified.

## C coding conventions

Each map is defined in one file. The header starts with

    #ifndef FLOAT
    #define FLOAT double
    #endif

    #ifndef INT
    #define INT int
    #endif

    int <elemtype>_init(...)
    int <elemtype>_map(...)
    int <elemtype>_mapv(...)
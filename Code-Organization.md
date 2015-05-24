# Introduction
SixTrackLib contains parametric maps that track particle coordinates.

##Data structure

Map parameters are organized in elements. From an element All data is organized in 4 arrays

| name | type | Description|
| ----- |-----| ------
| `elemi` | integer array | Element integer data|
| `elemf` | floating point array | Element floating point data|
| `parti` | integer array | Particle integer data|
| `partf` | floating point array | Particle floating point data|

Each element is identified by an index `elemid` such that 

* `mapid=elemi[elemid]` where `mapid` identify the associated map
* `mapst=elemi[elemid+1]` and `elemf[mapst]` is the first floating point map parameters
* `elemi[elemid+2]` if the first integer map parameter if any

Similarly a particle is associated with a `partid` such that:

* `npart=parti[0]` is the total number of particles
* `ndf=parti[1]` is the number of floating point coordinates per particle
* `ndi=parti[2]` is the number of integer coordinates per particle
* `stf=parti[3]` is the shift for partf
* `sti=parti[4]` is the shift for parti 
* `partf[stf+partid*ndf]` is the first floating point coordinate of the particles
* `parti[sti+partid*ndi]` is the first integer coordinate of the particles

Each elem has an associated methods:

* `elem_init(elemi, elemf, elemid)`: to be called any time the parameters are updated to ensure consistency between derived inter-dependent parameters
* `elem_map(elemi, elemf, elemid, parti, partf, partid)`: maps that track one particle and substitute final coordinate to initial coordinates
* `elem_mapv(elemi,elemf, elemid, parti, partf, partid, partn)`: same as before, but track multiple particles whose id are `partid+i*ndimf` for `i` in `0..partn-1`.


The maps are organized in groups sharing the same coordinate conventions and are listed here:
* [[Generic Maps]] Generic maps like: elem loop, parameters expression, counters
* [[Sixtrack Maps]] Maps implementing SixTrack tracking engine
* [[Nd Maps]] Abstract 2D, 4D, 6D maps

## C coding conventions

The maps are written in a portable C

Each map is defined in one file. The header starts with

    #ifndef FLOAT
    #define FLOAT double
    #endif

    #ifndef INT
    #define INT int
    #endif

    INT <elemtype>_init(INT elemi[], FLOAT elemf[], INT elemid) {
    INT <elemtype>_map(INT elemi[], FLOAT elemf[], INT elemid, INT parti[], FLOAT partf[])
    INT <elemtype>_map_vec(INT elemi[], FLOAT elemf[], INT elemid,
                        INT parti[], FLOAT partf[], INT partid, INT partn)
    INT <elemtype>_map_kcuda(INT elemi[], FLOAT elemf[], INT elemid,
                        INT parti[], FLOAT partf[], INT partid)
    INT <elemtype>_map_kopencl(INT elemi[], FLOAT elemf[], INT elemid,
                        INT parti[], FLOAT partf[], INT partid)


Element parameters are extracted starting from elemid:

         INT esf=elemi[elemid+1];
         FLOAT <fparam0>= elemf[esf];
         FLOAT <fparam1>= elemf[esf+1];
         ...
         INT <iparam0>= elemf[elemid+2];
         INT <iparam1>= elemf[elemid+3];
         ....

Particle parameters are extracted starting from partid:


    INT ndf=parti[1];
    INT ndi=parti[2];
    INT pnf=parti[3];
    INT pni=parti[4];
    FLOAT <fcoord0> = partf[pnf+ndf*partid];
    FLOAT <fcoord1> = partf[pnf+ndf*partid+1];
    ...
    FLOAT <icoord0> = partf[pni+ndi*partid];
    FLOAT <icoord1> = partf[pni+ndi*partid+1];
    ...


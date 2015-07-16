# C coding conventions

The maps are written in a portable C

Each map is defined in one file. The header starts with

    #ifndef FLOAT
    #define FLOAT double
    #endif

    #ifndef INT
    #define INT int
    #endif

Each map file defines a set of functions.

Calculation for tracking a particle:

    INT <elemtype>_calc(<specific arguments>, <reference to result array>) 
      <calculate map for one particle based on specific arguments on the results array>

Update element attributes:

    INT <elemtype>_update(INT elemi[], FLOAT elemf[], INT elemid)
      <update dependent attritubes upon changes>

Track a single particle in the particle arrays:

    INT <elemtype>_single(INT elemi[], FLOAT elemf[], INT elemid,
                        INT parti[], FLOAT partf[], INT partid)
      <extract parameters for tracking from element attributes>
      <elemtype>_calc(<specific arguments>, <reference to result array>);

Track a set of particles in particle arrays:

    INT <elemtype>_map(INT elemi[], FLOAT elemf[], INT elemid,
                        INT parti[], FLOAT partf[], INT partid, INT partn)
      <extract parameters for tracking from element attributes>
      <loop from partid to partid+partn>
         <INT <elemtype>_calc(<specific arguments>, <reference to result array>)>

Track a particle in a context of cuda kernel:

    INT <elemtype>_map_kernel(INT elemi[], FLOAT elemf[], INT elemid, INT parti[], FLOAT partf[])
      <get partid from process>
      <extract parameters for tracking from element attributes>
      <elemtype>_calc(<specific arguments>, <reference to result array>);


Element parameters are extracted starting from `elemid`:

         INT etyple=elemi[elemid];
         INT esf=elemi[elemid+1];
         INT <iparam0>= elemf[elemid+2];
         INT <iparam1>= elemf[elemid+3];
         ....
         FLOAT <fparam0>= elemf[esf+0];
         FLOAT <fparam1>= elemf[esf+1];
         ...

Particle parameters are extracted starting from `partid`:


    INT ndf=parti[1];
    INT ndi=parti[2];
    INT pnf=parti[3];
    INT pni=parti[4];
    FLOAT <fcoord0> = partf[pnf+ndf*partid+0];
    FLOAT <fcoord1> = partf[pnf+ndf*partid+1];
    ...
    FLOAT <icoord0> = parti[pni+ndi*partid+0];
    FLOAT <icoord1> = parti[pni+ndi*partid+1];
    ...


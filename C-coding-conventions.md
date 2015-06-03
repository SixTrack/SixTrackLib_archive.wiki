# C coding conventions

The maps are written in a portable C

Each map is defined in one file. The header starts with

    #ifndef FLOAT
    #define FLOAT double
    #endif

    #ifndef INT
    #define INT int
    #endif

    INT <elemtype>_init(INT elemi[], FLOAT elemf[], INT elemid)
    INT <elemtype>_calc(<specific to the element>) 
    INT <elemtype>_map(INT elemi[], FLOAT elemf[], INT elemid,
                        INT parti[], FLOAT partf[], INT partid, INT partn)
    INT <elemtype>_map_kcuda(<to be defined>)
    INT <elemtype>_map_kopencl(<to be defined>)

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


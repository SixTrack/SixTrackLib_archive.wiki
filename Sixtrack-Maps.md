#Sixtrack Maps

## Coordinate definitions

The particle floating point constants are:

| `partf` | name  | Description |
| ----- |-----| ------ |
| 0   | p0 | Reference momentum [eV/c] |
| 1   | beta0  | Reference relativistic beta|
| 2   | gamma0 | Reference relativistic gamma |
| 3   | m0     | Reference rest mass [eV/c^2] | 
| 4   | E0     | Reference energy [eV] |
| 5   | q0     | Reference charge [e] |

The particle floating point coordinates are (indicated is the offset such that
`partf[stf+ idx + partid * ndf]` is the coordinate `idx` of particle `partid`):

| `idx` | name  | Description |
| ----- |-----| ------ |
| 0  | x   | _x_  [m] |
| 1  | px  | _px_  [m] |
| 2  | y   | _y_  [m] |
| 3  | py  | _py_  [m] |
| 4  | dt  | _Delta t_  [m] |
| 5  | pt  | _Delta Energy/(P0_ particle C) 0 [] |
| 6  | s   | _s_  [m] |
| 7  | chi | `(q0/q)*(m/m0)`  |
| 8  | q   | charge state |

The particle integer coordinates are ((indicated is the offset such that
`parti[sti+ idx + partid * ndi]` is the coordinate `idx` of particle `partid`):

| `idx` | name  | Description |
| ----- |-----| ------ |
| 0   | pid[0]    | ID of particle 0|
| 1   | tlost[0]  | Turn lost |
| 2   | parent[0] | parent particle |


## Maps

### Drift

### DriftExact

### SBend

### SBendExact

### Multipole

### RFMultipole

### Solenoid

### BeamBeam

### Wire

### FringeBend

### FringeQuad







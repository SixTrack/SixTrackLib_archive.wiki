#Sixtrack Maps

## Coordinate definitions

The particle set constants are:

| `partf` | name  | Description |
| ----- |-----| ------ |
| 0   | p0 | Reference momentum [eV/c] |
| 1   | beta0  | Reference relativistic beta|
| 2   | gamma0 | Reference relativistic gamma |
| 3   | m0     | Reference rest mass [eV/c^2] | 
| 4   | E0     | Reference energy [eV] |
| 5   | q0     | Reference charge [e] |

The particle floating point coordinates are 

| `partf` | name  | Description |
| ----- |-----| ------ |
| 0  | x   | _x_ of particle 0 [m] |
| 1  | px  | _px_ of particle 0 [m] |
| 2  | y   | _y_ of particle 0 [m] |
| 3  | py  | _py_ of particle 0 [m] |
| 4  | dt  | _Delta t_ of particle 0 [m] |
| 5  | pt  | _Delta Energy/(P0_ particle C) 0 [] |
| 6  | s   | _s_ particle 0 [m] |
| 7  | chi | `q0/q m/m0` of particle 0 |
| 8  | q   | charge state particle 0|

The particle integer coordinates are:

| `parti` | name  | Description |
| ----- |-----| ------ |
| 5   | pid[0]    | ID of particle 0|
| 6   | tlost[0]  | Turn lost |
| 7   | parent[0] | parent particle |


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







#Sixtrack Maps

## Coordinate definitions

| `parti` | name  | Description |
| ----- |-----| ------ |
| 0   | `partn` | total number of particles in the `parti` and `partf`|
| 1   | `ndf=10` | number of floating point coordinates|
| 2   | `ndi=1` | number of integer coordinates |
| 3   | `psf=5` | shift first particle in partf |
| 4   | `psi=5` | shift first particle in parti|
| ----- |-----| ------ |
| 5   | pid[0]| charge of particle 0|
| ----- |-----| ------ |

| `partf` | name  | Description |
| ----- |-----| ------ |
| 0   | p0 | Reference momentum [eV/c] |
| 1   | beta0  | Reference relativistic beta|
| 2   | gamma0 | Reference relativistic gamma |
| 3   | m0     | Reference rest mass | 
| 4   | E0     | Reference energy |
| --- | ----   | ---- |
| 5   | x[0]   | _x_ of particle 0 [m] |
| 6   | px[0]  | _px_ of particle 0 [m] |
| 7   | y[0]   | _y_ of particle 0 [m] |
| 8   | py[0]  | _py_ of particle 0 [m] |
| 9   | ct[0]  | _y_ particle 0 [m] |
| 10  | delta[0] | _DeltaP/P0_ particle 0 [] |
| 11  | pt[0]   | _Energy/P0_ particle 0 [] |
| 12  | s[0]  | _s_ particle 0 [m] |
| 13  | m[0]  | rest mass divided by `m0` of particle 0 |
| 14  | q[0]  | charge state particle 0|
| --- | ----   | ---- |
| ...  | ... | ...|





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







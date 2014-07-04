**For coord Array:**

|  coord |    SixTrackLib |        SixTrack   | Description                |
| ------- |----------------|-------------------|----------------------------|
|  0        | x    |  xv(1,j)          | x-horizontal position [mm] |
|  1        | y    |   xv(2,j)         | y-vertical position  [mm]  |
|  2      | xp    |  yv(1,j)     | x'-horizontal direction [1e-3]  |
|  3      |  yp     |   yv(2,j)     | y'-vertical direction [1e-3]  |
|  4        |RatioPtoPj	    |    oidpsv(j)       |p / p(j)    |
|  5      |  PathLengthDiff     |  sigmv(j)   | Path length difference [mm] |
|  6      | EnergyOfParticle     |   ejv(j)      | Total energy [MeV]  |
|  7      | MomentumOfParticle      | ejfv(j)     | Momentum [MeV/c]   |
|  8      |  RatioDeltaPtoPj        |   dpsv(j)      | Delta(p) / p  |
|  9      | RatioDeltaPtoPj1      |  dpsv1(j)      |1000*(Delta(p)/p)/(1+Delta(p)/p) |
|  10        | OnePlusRatioDeltaPtoP     |   dpd(j)          | 1+Delta(p)/p   |
|  11        | SqrtOnePlusRatioDeltaPtoP	    |   dpsq(j)          |sqrt(1+Delta(p)/p )  |
|  12        |  RatioBetaToBetaj	    | rvv(j)         | Beta / Beta(j) |
|  13        | MomentumOfParticle0     | ejfv0(j)        | -- |
|  14     | crxbj     |  crxb(j)        | -- |
|  15      | crzbj     |  crzb(j)          | --  |
|  16     | cbxbj     |  cbxb(j)         | -- |
|  17     | cbzbj     |  cbzb(j)         | -- |
|  18    |  xbbj     |   xbb(j)         | -- |
|  19       |zbbj     | zbb(j)      | --  |           
|  22   |crkvebj     |  crkveb(j)         | --  |
|  23     |cikvebj     |  cikveb(j)         | -- |
|  24      | rkb(j)     |  rkb(j)       | -- |
|  25  | ModifiedX     |  thin6d(1,j)          | Modified value of x for Hirata BeamBeam |
|  26    | ModifiedXp     |  thin6d(2,j)          | Modified value of x' for Hirata BeamBeam  |
|  27  | ModifiedY     |  thin6d(3,j)        | Modified value of y for Hirata BeamBeam  |
|  28   |  ModifiedYp     |  thin6d(4,j)           | Modified value of y' for Hirata BeamBeam  |
|  29  | ModifiedSigma     |  thin6d(5,j)        | Modified value of Sigma for Hirata BeamBeam |
|  30  | ModifiedDelta     |  thin6d(6,j)        |Modified value of Delta for Hirata BeamBeam |

**For argf Array:-**									

Horizontal dipole:

| argf | SixTrackLib             |     SixTrack  |       Description        |
| -----| ----------------------  | ------------- | -------------------------|
| 0    |  PhysicalLengthOfBlock  |   strack(i)   |   BLOC : physical length [m] |
| 1    |  TiltComponentCos  |   tiltc(i)  |  cos(extalign(i,3)*c1m3)  |  
| 2    |  TiltComponentSin  |   tilts(i)  |  sin(extalign(i,3)*c1m3)  |

Vertical dipole:

| argf | SixTrackLib             |     SixTrack  |       Description        |
| -----| ----------------------  | ------------- | -------------------------|
| 0    |  PhysicalLengthOfBlock  |   strack(i)   |   BLOC : physical length [m] |
| 1    |  TiltComponentCos  |   tiltc(i)  |  cos(extalign(i,3)*c1m3)  |  
| 2    |  TiltComponentSin  |   tilts(i)  |  sin(extalign(i,3)*c1m3)  |

Normal Quadrupole, Normal Sextupole, Normal Octupole, Normal Decapole, Normal Dodecapole, Normal 14-pole, Normal 16-pole, Normal 18-pole, Normal 20-pole:

| argf | SixTrackLib             |     SixTrack  |       Description        |
| -----| ----------------------  | ------------- | -------------------------|
| 0    |  PhysicalLengthOfBlock  |   strack(i)   |   BLOC : physical length [m] |
| 1    |  TiltComponentCos  |   tiltc(i)  |  cos(extalign(i,3)*c1m3)  |  
| 2    |  TiltComponentSin  |   tilts(i)  |  sin(extalign(i,3)*c1m3)  |
| 3    | CurrentEntryDisplacementX   | xsiv(1,i) |displacement of current entry in the horizontal direction|
| 4    | CurrentEntryDisplacementY   | zsiv(1,i) |displacement of current entry in the vertical direction |


Skew Quadrupole, Skew Sextupole, Skew Octupole, Skew Decapole, Skew Dodecapole, Skew 14-pole, Skew 16-pole, Skew 18-pole, Skew 20-pole:

| argf | SixTrackLib             |     SixTrack  |       Description        |
| -----| ----------------------  | ------------- | -------------------------|
| 0    |  PhysicalLengthOfBlock  |   strack(i)   |   BLOC : physical length [m] |
| 1    |  TiltComponentCos  |   tiltc(i)  |  cos(extalign(i,3)*c1m3)  |  
| 2    |  TiltComponentSin  |   tilts(i)  |  sin(extalign(i,3)*c1m3)  |
| 3    | CurrentEntryDisplacementX   | xsiv(1,i) |displacement of current entry in the horizontal direction|
| 4    | CurrentEntryDisplacementY   | zsiv(1,i) |displacement of current entry in the vertical direction |

Exact Drift:
| argf | SixTrackLib             |     SixTrack  |       Description        |
| -----| ----------------------  | ------------- | -------------------------|
| 0    |  PhysicalLengthOfBlock  |   strack(i)   |   BLOC : physical length [m] |
| 1    |    |    |    |
| 1    |    |    |    |
| 1    |    |    |    |
| 1    |    |    |    |
| 1    |    |    |    |
| 1    |    |    |    |
| 1    |    |    |    |
| 1    |    |    |    |





| Description                |        SixTrack   |    SixTrackLib |
|----------------------------|-------------------|----------------|
| BLOC : physical length [m]  |  strack(i)          |  PhysicalLengthOfBlock    |	
| strack(i)*tiltc(i)   |   strackc(i)          | LengthElementTiltCos	     |	
| strack(i)*tilts(i)    |   stracks(i)        | LengthElementTiltSin	     |	
| cos(extalign(i,3)*c1m3)  |   tiltc(i)          | TiltComponentCos	      |	
| sin(extalign(i,3)*c1m3)    |   tilts(i)             |  TiltComponentSin     |	
| displacement of current entry in the horizontal direction |   xsiv(1,i) | CurrentEntryDisplacementX |	
| displacement of current entry in the vertical  direction |  zsiv(1,i)|CurrentEntryDisplacementY |
| Frequency Of Crab Cavity |  crabfreq    | FrequencyCrabCavity       |	
| Amplitude crab cavity order2  |  crabamp2           | AmplitudeCrabCavity2 |	
|  Phase of crab Cavity order2 |  crabph2(ix)        | PhaseCrabCavity2  |	
| First Additional Datum  |  ed(ix)        | FirstAdditionalDatum      |	
| Second Additional Datum  |  ek(ix)      |  SecondAdditionalDatum   |	
| total energy of the reference particle [MeV] |   e0          | EnergyOfReferenceParticle   |
| momentum of the reference particle [MeV/c]  |   e0f          | MomentumOfReferenceParticle   |
| rest mass of the tracked particles [MeV/c^2]  |   pma     | RestMassOfParticle |
| Path Length Offset  |   sigmoff(i)       |  PathLengthOff     |
| second datum in element declaration, interpreted as type |  xv(1,j)          | x=coord[0]       |
| x-horizontal position [mm] |   kz(ix)          |  ElementType   |
| x-horizontal position [mm] |  xv(1,j)          | x=coord[0]       |
| x-horizontal position [mm] |  xv(1,j)          | x=coord[0]       |
| x-horizontal position [mm] |  xv(1,j)          | x=coord[0]       |
| x-horizontal position [mm] |  xv(1,j)          | x=coord[0]       |
| x-horizontal position [mm] |  xv(1,j)          | x=coord[0]       |
| x-horizontal position [mm] |  xv(1,j)          | x=coord[0]       |
| frequency' of the cavity     |    hsyc(ix)   |   FrequencyOfCavity |
| lag phase of the cavity|     phasc(ix) |   LagPhaseOfCavity	|
| voltage of each cavity |     hsy(1)    |   VoltageOfCavity	|
| RF frequency of the cavity   |     hsy(3)    |   RFFrequencyOfCavity	|
| horizontal bending kick [rad] of a multipole block  |    dki(ix,1)  | HorizontalBendingKick		|
| Switch to turn on linear coupling (0: off, 1: on)     |    ibbc | SwitchToLinearCoupling	|
| Closed Orbit X coordinate    |  clobeam(1,imbb(i)) |    ClosedOrbitBeamX		|
| Closed Orbit Y coordinate    |  clobeam(2,imbb(i)) |    ClosedOrbitBeamY		|
| Closed Orbit Sigma coordinate|  clobeam(3,imbb(i)) |    ClosedOrbitBeamSigma		|
| Closed Orbit Px coordinate   |  clobeam(4,imbb(i)) |    ClosedOrbitBeamPx	|
| Closed Orbit Py coordinate   |  clobeam(5,imbb(i)) |    ClosedOrbitBeamPy			|
| Closed Orbit Delta coordinate|  clobeam(6,imbb(i)) |    ClosedOrbitBeamDelta	|
| Square Of SigmaN for X |  sigman2(1,imbb(i)) |    SquareOfSigmaNX		|
| Square Of SigmaN for Y |  sigman2(2,imbb(i)) |    SquareOfSigmaNY		|
| Beam Offset X    |   beamoff(1,imbb(i))|     BeamOffsetX	|
| Beam Offset Y    |   beamoff(2,imbb(i))|     BeamOffsetY	|
| Beam Offset Sigma|   beamoff(3,imbb(i))|     BeamOffsetSigma		|
| Beam Offset Px   |   beamoff(4,imbb(i))|     BeamOffsetPx	|
| Beam Offset Py   |   beamoff(5,imbb(i))|     BeamOffsetPy		|
| Beam Offset Delta|   beamoff(6,imbb(i))|     BeamOffsetDelta	|
|  --     |   bbcu(imbb(i),11)  |     bbcu11		|
|  --   |   bbcu(imbb(i),12)  |     bbcu12		|
		
		

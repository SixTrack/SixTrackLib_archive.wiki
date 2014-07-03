For coord Array:


| Description                |        SixTrack   |    SixTrackLib |
|----------------------------|-------------------|----------------|
| x-horizontal position [mm] |  xv(1,j)          | x=coord[0]       |
| y-vertical position  [mm]  |   xv(2,j)         | y=coord[1]       |
| x'-horizontal direction [1e-3]  |  yv(1,j)     | xp= coord[2]     |
| y'-vertical direction [1e-3]  |   yv(2,j)     |  yp = coord[3]     |
|p / p(j)    |    oidpsv(j)       |RatioPtoPj	=coord[4]       |
| Path length difference [mm] |  sigmv(j)   |  PathLengthDiff = coord[5]     |
| Total energy [MeV]  |   ejv(j)      | EnergyOfParticle = coord[6]     |
| Momentum [MeV/c]   | ejfv(j)     | MomentumOfParticle  = coord[7]     |
| Delta(p) / p  |   dpsv(j)      |  RatioDeltaPtoPj    = coord[8]     |
|1000*(Delta(p)/p)/(1+Delta(p)/p) |  dpsv1(j)      | RatioDeltaPtoPj1  = coord[9]     |
| 1+Delta(p)/p   |   dpd(j)          | OnePlusRatioDeltaPtoP =coord[10]       |
|sqrt(1+Delta(p)/p )  |   dpsq(j)          | SqrtOnePlusRatioDeltaPtoP	=coord[11]       |
| Beta / Beta(j) | rvv(j)         |  RatioBetaToBetaj	=coord[12]       |
| -- | ejfv0(j)        | MomentumOfParticle0 =coord[13]       |
| -- |  crxb(j)        | crxbj = coord[14]    |
| --  |  crzb(j)          | crzbj = coord[15]     |
| -- |  cbxb(j)         | cbxbj = coord[16]    |
| -- |  cbzb(j)         | cbzbj = coord[17]    |
| -- |   xbb(j)         |  xbbj = coord[18]   |
| --  | zbb(j)      |zbbj = coord[19]      |           
| --  |  crkveb(j)         |crkvebj = coord[22]  |
| -- |  cikveb(j)         |cikvebj = coord[23]    |
| -- |  rkb(j)       | rkb(j) = coord[24]     |
| Modified value of x for Hirata BeamBeam |  thin6d(1,j)          | ModifiedX = coord[25] |
| Modified value of x' for Hirata BeamBeam  |  thin6d(2,j)          | ModifiedXp = coord[26]   |
| Modified value of y for Hirata BeamBeam  |  thin6d(3,j)        | ModifiedY = coord[27] |
| Modified value of y' for Hirata BeamBeam  |  thin6d(4,j)           |  ModifiedYp = coord[28]  |
| Modified value of Sigma for Hirata BeamBeam |  thin6d(5,j)        | ModifiedSigma = coord[29] |
|Modified value of Delta for Hirata BeamBeam |  thin6d(6,j)        | ModifiedDelta = coord[30] |

For argf Array:									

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
		
		
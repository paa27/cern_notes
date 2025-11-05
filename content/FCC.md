links: 
tags: #project 

- [x] #task Add final contributions to FCC feasibility study report ⏫ 📅 2024-11-20 ✅ 2024-12-05
- [x] #task Send Jorg the bending arrangement of the FCC transfer line 🔼 📅 2025-01-22 ✅ 2025-01-15
- [x] #task Complete a list of needed equipment for FCCee transfer line ⏫ 📅 2025-04-30 ✅ 2025-05-02
- [ ] #task Implement Christian Carli's spin rotator idea onto transfer line 🔼 📅 2025-10-06 

# Notes

- Injector complex
	- 200 Hz duty cycle
- Booster + Collider:
	- Duty cycle: 1 min
	- Booster injection: 
		- on axis, fast injection
		- Not enough dynamic aperture for off axis
	- Booster extraction:
		- Fast extraction
	- Collider injection: 
		- off axis, transverse offset injection. 
		- One turn closed bump with fast kickers

# Studies



## Feasibility report

Writing plan: https://cernbox.cern.ch/files/spaces/eos/project/a/abt-group/Projects/FCC/2024%20FSR/writing



## High energy transfer from LINAC to collider tunnel

- [x] #task Send survey file of FCC transfer line (need to get starting point from Sen) 🔼 📅 2025-05-06 ✅ 2025-04-22
- [x] #task Update the magnets EDMS with corrected apertures ⏫ 📅 2024-12-12 ✅ 2025-01-13
- [x] #task Test LISA optics DBA-TME-DBA for FCCee transfer line 🔼 📅 2024-12-12 ✅ 2025-04-22
- [x] #task Load madx sequence uploaded by Wolfgang for LINAC to Booster 🔼 📅 2024-08-13 ✅ 2024-08-07
- [x] #task Compute numbers for uturn transfer line FCCee ⏫ 📅 2024-09-26 ✅ 2024-10-02
	- [x] Table for emittance growth and emittance budget found [here](https://docs.google.com/spreadsheets/d/1qPyr8YWQChVHC_QEGvX3FsmE-Br0H4WD5py4XfcKQMg/edit?usp=sharing)

repo: https://gitlab.cern.ch/abt-optics-and-code-repository/projects/fccee-he-linac-to-booster/

the goal is that for a given sequence we should compute:
- energy loss
- increase in momentum spread
- increase in bunch length
- transverse emittance growth
- Coherent synchrotron radiation

Parameters from HE-LINAC:

Option 1: energy compressor upstream of the transfer line:
	1. Energy spread ~0.1-0.15% may be possible
	2. Bunch length tuned for the booster ring to 4 mm rms
	3. Projected emittance x ~ 2 mm.mrad, projected emittance y << 1 mm.mrad
	4. Q = 5 nC

Option 2: energy compressor downstream of the transfer line:
	1. Energy spread ~0.7%
	2. Bunch length~1 mm rms
	3. Projected emittance x ~ 2 mm.mrad, projected emittance y << 1 mm.mrad
	4. Q = 5 nC

Details (S. Bettoni): [https://indico.cern.ch/event/1298458/contributions/5977871/attachments/2873363/5033931/2024_FCCWeek_Bettoni_New.pdf](https://indico.cern.ch/event/1298458/contributions/5977871/attachments/2873363/5033931/2024_FCCWeek_Bettoni_New.pdf)

### Coherent synchrotron radiation

- Action: One can consider 1D CSR when
	
	$$\sigma_{x, y} << \sigma_z^{2/3}\rho^{1/3}$$
	Is this satisfied for our transfer line?
- Action: Only light with longer wavelength than the bunch length can be considered to be coherent. What is this wavelength in the transfer line? How much power is stored there?

	![[image_20240809-6.png]]
	For practical purposes, vacuum chambers usually shield below 1THz, $\lambda = 300 um$ from [here](https://www-linac.kek.jp/mirror/icfa-bd/Newsletter35.pdf)

Same explanation, but a bit more detail:

![[image_20240822.png]]

- Need filling scheme to understand the main frequencies of the CSR:

### Ocelot

I assume that the charge is given in Coulomb, since CSR track uses these units: https://www.desy.de/fel-beam/csrtrack/files/CSRtrack_User_Guide_(actual).pdf

![[image_20240828.png]]
... and ocelot seems to be importing from it naively.

### Lattice

- Decided to go for half-bend approach to kill dispersions.
	- Need a bit of space in the beginning for a 5-cells dispersion bump.
	- Currently, need 1 extra cell, since we have ~200 meters in P1toP2 and we need 250.
- Matching section between long fodo and short FODO
	- Will extend P5 to P6 from 39 meters to 100 meters.

**First attempt: matching section of 80 m with 7 quads**

![[image_20250703-4.png]]

![[image_20250703-3.png]]

![[image_20250703-1.png]]

![[image_20250703-2.png]]
**Second attempt, 6 quads**

![[image_20250703-5.png]]
![[image_20250703-6.png]]

![[image_20250703-7.png]]

Even with tilt, the vertical dispersion closes for free! (due to the half bend scheme?)
![[image_20250808-2.png]]

Other beam, thick quads, tilted:

![[image_20250703-11.png]]
Emittance blow-ups:
![[image_20250808-3.png]]

**Understanding why vertical emittance blow-up is so small**
The small vertical emittance blow-up is consistent with previous studies. In previous studies, the largest blow-up was occurring in P6toP7, but the vertical dispersion was not well matched. Now, with the half bend scheme, this works much better.


**Using steep FCC line**

Slope in best case scenario: 244/1367 = 0.178 -> 10 degrees (Not reasonable)

**Adjusting bending radii**

For a perfect match of the horizontal profile, we will need to slightly adjust the bending angles

![[image_20250808.png]]

![[image_20250808-1.png]]
### Understanding tilt

- The tilt with respect the global system is equal to ψ + TILT

Using survey to understand the orientation of the bends and the quads:

![[image_20250812.png]]



Using tracking to understand the orientation of the bends and the quads:

Both dipole and quad with explicit tilt on xsuite:
![[image_20250807-1.png]]
Only dipoles with explicit tilt in xsuite:
![[image_20250807-2.png]]
Conclusions: 
- Right now, we are simulating a situation where the vertical slope $\phi$ is constant for all elements.
- This means that the dipoles start acquiring a tilt with respect to the local reference frame, which rotating like a corkscrew due to the interleaving of horizontal and vertical bends.
- On the other hand, the quadrupoles have zero local tilt, which means that they focus/defocus on the eigenplanes of the beam, but it means that they have an increasingly large global tilt as we approach the collider.
- Question: is it possible to also "tilt" the dipoles in a way that avoids the introduction of dispersion on both planes?


### Instrumentation needed for FCCee transfer line

Entire complex needs to run at  50Hz!

- Magnets
	- Dipoles
	- Quads
	- Correctors
	- Need any higher order multipoles?
- Power converters: Matching quads
- BIDs
	- Dumps to block output of Linac? 
	- Dumps for synchrotron radiation?
- BPMs -> Every quad?
	- Screens: After each sector?
- Beam profile monitors: OTR, synchrotron radiation monitors 
- BLMs -> To be checked, similar to Ti2, Ti8
- Fast BCTs -> Start, before sharp turn, end.
- Bunch length -> Start, before sharp turn, end. -> Streak camera
- Vacuum levels?
- Interlocks?
- Alignment issues?

Existing facilities: SuperKEKB, PETRA4, ILC

**SuperKEKB/KEKB**

- SuperKEKB TDR: https://www-linac.kek.jp/linac-com/report/skb-tdr 
- Transfer line details: https://www-linac.kek.jp/linac-com/report/skb-tdr/10_BT_Revised2020_10_20.pdf
- Beam instrumentation in SuperKEKB (ring): https://accelconf.web.cern.ch/eefact2018/papers/tupbb05.pdf
- KEKB instru: https://www2.ung.si/~sstanic/belle/nim/kekb/NIMA499-8.pdf
- Instru summary (each line is ~500 m long):
	- Beam size -> wire scanners
	- BPM: stripline electrodes (placed at 45 deg to avoid synchrotron rad) -> one per quad (around 40 quads per line!)
	- Wire scanners in each straight section (zero dispersion) and just before injection. One wire scanner in dispersive region for momentum measurement (only for positrons in KEKB).
	- Besides wire scanners, 40 profile monitors and 23 beam-loss monitors utilizing air-filled coaxial cables have been installed for the lines. The profile monitors have played a great role in checking the validity of the optics matching.

- Possibly need to add sextupoles in high-dispersion regions (super KEKB): For both lines sextupole magnets are installed in the dispersive section in ¬order to correct high-order dispersion, Because of low emittance it emerges as one of major sources of the emittance degradation
- Dispersion is reversed mid-arc to keep R56 small. This approach demands, however, that almost all quads are powered independently
![[image_20250422-2.png]]

**ILC**
https://linearcollider.org/files/images/pdf/Acceleratorpart2.pdf

ILC beam energy very similar to our transfer line: 15 GeV

- emittance monitoring via 3 laser wire scanners
- cavity-type BPMs with H and V readout at every quad -> bunch by bunch!
- each stage of the Bunch Compressor contains arrival-time (phase) monitors, beam position monitors at dispersive locations, X-ray synchrotron-light monitors, and two types of bunch-length monitors (a passive device based on measuring the RF spectrum of the bunch, and an active device based on transverse deflecting cavities
- train-to-train (5Hz) trajectory feedback available
- 3 beam dumps available
- Beam-ion instabilities put a limit on the vacuum (2uPA)

![[image_20250423-2.png]]
- Residual gas will lead to halo formation (2e-6 Pa for ILC)
- Preservation of the vertical emittance in the RTML is a challenging task (need to come up with beam-based alignment algos)

**FCCee**

line length: 5560 m
beam energies 20 GeV
number of bends: 286x6=1716
- Bipolar bends: 192x6=1152
- In series per sector? 4 sectors.
number of quads:  338
- Bipolar quads: 162
- Power in series per sector? 10 sectors.
- Matching quads: 8 at exit of line, 8x2 at entry of booster.
- Skew quads: 
correctors: 338/224
BPM boxes (both planes): 338

### Extending straight section P1toP2 & P5toP6

Some trigonometry is needed to find out the new bending radii of the bending sections, if one wants to lengthen/shorten the straights while keeping the entry and exit points unchanged.

Suppose that we want to lengthen the incoming and outgoing straights by $\Delta$, what will be the new radius r? The old radius $R$ and the new radius $R$ are related by:

$$\frac{r}{R} = 1 - \frac{\Delta}{R\tan\frac{\theta}{2}},$$

where $\theta$ is the bending angle.

# Resources

## Theory

Emittance blow-up: https://cas.web.cern.ch/sites/default/files/lectures/erice-2011/storageringdesign1-handout.pdf

Double bend achromat: https://journals.aps.org/prab/pdf/10.1103/PhysRevAccelBeams.23.034002

Dispersion suppression strategies:

https://cas.web.cern.ch/sites/default/files/lectures/trondheim-2013/holzerins.pdf

Dispersion suppression with partial cells: https://nicadd.niu.edu/~syphers/tutorials/DispersionKillers.html

Different equilibrium emittances for different lattice designs:
https://cds.cern.ch/record/1982424/files/245-294%20Wolski.pdf

![[image_20241003.png]]

https://cas.web.cern.ch/sites/default/files/lectures/trondheim-2013/wolski2.pdf

Chicanes:

Wolski: https://indico.cern.ch/event/279729/contributions/1626357/attachments/512324/707055/NonlinearDynamics.pdf

https://uspas.fnal.gov/materials/15Rutgers/Lecture_Mo3.pdf
## General FCCee

FCCee CDR: https://link.springer.com/article/10.1140/epjst/e2019-900045-4
On page: 327
Optics repo: https://gitlab.cern.ch/acc-models/fcc/fcc-ee-lattice

![[image_20240322-2.png]]

![[image_20240322-3.png]]

## Damping ring

- [x] #task Read through the resources given by Yann 🔼 📅 2024-04-08 ✅ 2024-04-18
	- presented at the Rome meeting [here](https://indico.cern.ch/event/1326738/) and the last few CHART meetings [there](https://indico.cern.ch/event/1369775/) (C. Milardi's presentations). Note that INFN studies are not progressing fast. Also, you could look at the CLIC pre-damping ring which design we might be getting very close to or even copy-pasting since we'd be increasing the energy.

Main challenges:
- SR-induced tune shift
- e-cloud effects to be studied

[CLIC and ILC damping rings](https://accelconf.web.cern.ch/e06/PAPERS/WEYPA02.PDF)
[CLIC CDR](https://cds.cern.ch/record/1500095/files/CERN-2012-007.pdf)
- 50 Hz rep rate
- Both for e- and e+
- Racetrack design with 180 deg bends
- 2 trains of 156 bunches with a gap between them: whole pulse extracted an once.
- 

Damping ring design (May 2022): https://indico.cern.ch/event/1064327/contributions/4888539/attachments/2453310/4204736/220531_fccweek_drsummary_adesantis.pdf

- Injection timing details (two bunch train injected at a time from LINAC):
![[image_20240418-1.png]]

- Extraction timing details (two bunch train extracted at a time from damping ring):
![[image_20240418.png]]

Design considerations (2023): https://cds.cern.ch/record/2886032/files/document.pdf

![[image_20240322-1.png]]

Positron production: 
- Initially 4.46 GeV electrons on target
- Now 6GeV electrons on target: https://cds.cern.ch/record/2886196/files/document.pdf

Length: 240 m -> 800 ns
Energy: 1.54 GeV (chosen to avoid spin resonances)
Cooling time: 10 ms
Injection/extraction
- Region of 7.4 m in straight section
- Energy acceptance: $\pm 7.8 \%$ or $\pm 3.5 \%$ to avoid emittance dilution from coherent synchrotron radiation

![[image_20240322-4.png]]

- Suggestion 1: On-axis injection -> https://cds.cern.ch/record/2713264/files/tupab03.pdf

## Booster

![[image_20240322-5.png]]
Injection energy: 20 GeV
## Collider ring

Major limitations:
- Beam effects, beamstrahlung -> reduction of dynamics aperture.

Reasons for two rings
- For high current operation (Z pole) too many parasitic collisions would happen.
- Without tapering, loss is 1 pct between RF sections

Energy calibration: critical for Z and W
- wait until enough electrons spontaneously polarise ~o(1h)
- Spin precession frequency is energy-dependent
- Excite spin resonance with kicker 
- Measure electron and photon recoil to recover resonant energy

## FSR

ABT contribution to FSR: https://zenodo.org/records/14534061
Published FSR: https://cds.cern.ch/record/2928793

## Transfer line

Magnet specs: [https://edms.cern.ch/document/3121188/3](https://edms.cern.ch/document/3121188/3)

# Meetings

## 20250807, meeting with Christian and Jorg

- Spin rotator in the beginning of the line by interleaving vertical and horizontal bends: idea is to bring the spin back to new vertical plane.
- Check if steep option is too steep with civil engineering -> yes, too steep (at least ~17% slope, with limit from CE being 10%)

## 20241017, meeting with magnet team

- Quad gradient could go up to 50 T/m (e.g. AD, 50 mm aper)
- Combined function magnets? How do they affect synchrotron radiation?

## 20240606, Sen rehearsal

- How much oscillation do we get from kicker fall time in booster?
- 

## 20240117



## 20231121



## 20231107, injector complex



## 20231024, pre-injector

- Cannot do a single ring because the ring is too full and because the dipole field must decrease to follow the loss in synchrotron radiation.
- The collider's bunch population feeds back to the RF gun (to cover effects slower than 200 Hz)
- [x] #task Find timeline from Yann ⏫ 📅 2023-10-24 ✅ 2023-10-24
- PFN vs. half sine?
- the injection must be done in one of the bends, with no services for 1 km.

## 20231019, kickoff

slides: https://indico.cern.ch/event/1334974/contributions/5621739/attachments/2738382/4762744/2023_10_19_FCC_ABT_strategy.pdf
- feasibility study before the end of 2025
- timeline:
![[Pasted image 20231024154704.png]]




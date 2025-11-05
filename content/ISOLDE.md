links: 
tags: #project 

- [x] #task Check and enroll for the necessary trainings to access ISOLDE ⏫ 📅 2023-08-04 ✅ 2023-07-31
- [x] #task Re-email Stefano Marzani 🔼 📅 2023-09-07 ✅ 2023-08-11
- [x] #task Provide lukas with resources on the CAD models for ISOLDE 🔼 📅 2023-10-27 ✅ 2023-10-27
- [x] #task Recommend Quentin to submit abstract to ISOLDE workshop 🔼 📅 2025-10-01 ✅ 2025-09-24
	- Link: https://indico.cern.ch/event/1576520/


# TODO


Integration/dimensions
- [ ] Check correct length of kicker electrode
- [x] Improve model of switchyard dimensions. Small accumulated offset due to difference in length/angle (see studies/yca0toyrc6.ipynb)
- [ ] Improve distance from kicker to switchyard (find integration drawing)
- [ ] Improve distance from instru box to switchyard (find integration drawing)
- [ ] Include tape station in CA0
- [ ] Ask survey team to re-measure the following quad assemblies:
	- YLA3, YRB0, YCD0, YRC2, YRC3
- [ ] Questions from survey 2013:
	- How did they fit SW in RC2? 
	- Is the SW in RC6 a 5way?
![[image_20240531-4.png]]

Modelling
- [x] Utilise tracking method instead of optical propagation method (I expect things to be very tight at the switchyards).
- [ ] Improve quadrupole model -> We are using physical electrode length, but simulation shows that a slightly longer length (1.1x) integrates the kick closer to measurement
	- [ ] Add fringe field effects approximated by a linearly decaying function, or as a set of small quads: [Wiedemann 3.3](https://link.springer.com/chapter/10.1007/978-3-319-18317-6_7)
	
- [x] Understand this from Elisa's report:
![[image_20240531-8.png]]
- [ ] Handle the qs correctly: right now I first focus and then bend, instead of combi function
Measurements
- [ ] Use pyda_lsa with linient trims
- [x] Acquire several BSCs at the same time (are they non-destructive enough?)
- [ ] Remove subscription based approach and do things in terms of gets and sets 
- [x] Add all quads, all BSC and the downstream BFC to all acquisitions
- [ ] Active learning/efficient sampling to obtain optical parameters each time target is obtained.
- [x] Incorporate measurement uncertainty in optical parameter estimation. Continue work from here: [[Quad scan for ISOLDE]]/Studies/Computation of uncertainties
- [ ] #idea Create virtual faraday cup. Get data with beam scanner and faraday cup in, for different beam sizes at the cup. Use the beam scanner data (non-invasive) to estimate the total current on the faraday cup. Remove the faraday cup and simply use the estimation from the beam scanner.

Others
- [ ] Possible loose cable on YRC2.ZQP.0200 since the focussing is extremely strong for Kr stable beams (if we divide by two it is reasonable). See studies/Stitched model YCA0 to YRC6
- [ ] Tomography


# Tools

- Equivalent of Autocad: bricsCAD

# Studies

## Differentiable line matching for transmission

Opti time: 20 s (macbook pro M3)

![[image_20250129-1.png]]
![[image_20250129-2.png]]


![[image_20250129.png]]

Loss function for 3 quads:

![[image_20250203.png]]


![[image_20250204-2.png]]

![[image_20250204-3.png]]

![[image_20250204-4.png]]

## Implementing electrostatic elements into xsuite

Cylindrical bender, computable from toroidal bender.

Source 1:

![[image_20240801.png]]

Source 2:
![[image_20240801-1.png]]
![[image_20240801-2.png]]

Elisa is probably correct about the sqrt(2) business. In the non-relativistic limit, $\beta = 0$, one gets the equivalent focusing as an sbend with a factor sqrt(2) on the length.

![[Scanned_20241014-1418.pdf]]


## Becoming familiar with facility

[[Intro to ISOLDE facility]]
## Comparison in dimensions between drawings, Simon's sheet and Elisa's report (See all of them in resources)

- The horizontal aperture of the 3way SWY is 30 mm in total, not pm 30 (See drawing C 18 176 0, view C-C)
- The vertical aperture of the 3way switchyard seems closer to 102 mm, instead of pm 60 mm ()See drawing C 18 176 0, view A-A)
- The bending angle of 27.5 deg seems consistent, which starts with a 7.5 inclination with respect to the incoming pipe and the curves to 35 deg.
- E-quad electrode length of 300 mm is consistent with drawing EP 326264
- For a doublet, the vacuum chamber measures 1020 mm (See drawing C-18/67-0)
- Quadrupole aperture at magnet entrance seems to be 125.5 mm in total and not pm 70. pm 70 seems to be the internal aperture, once the entrance is passed (See drawing C-18/102-2)
- Quadrupole vacuum chamber length for single quadrupole is confirmed to be 450 mm (EP 304490), with an additional 78.5 mm before and after the doublet as connection.
- Kicker horizontal aperture confirmed to 40 mm in total (pm 20 mm) from drawing C 18 227 2
- Length of quadrupole and kicker in Simon's geometry file matches the values by Elisa on the electrode length (300 and 110 mm respectively).
- 5way switchyard seems to also have a 600 mm bending radius with a horizontal aperture of 30 mm in total (pm 15). See drawing JPL 10_03_92 hung in my office. The bending radius agrees with Simon's excel sheet
- 5 way switchyard seems to have a 25 deg (not 25.5 deg?) bending angle for the first channel and 50 deg for the second channel. For the first channel the upstream kicker must give 5 deg and for the second one 10 deg. The bending angle is summed in addition to this, resulting in 30 and 60 deg total bending, respectively. See drawing JPL 10_03_92 hung in my office. These values agree with Simon's excel sheet.
- 

## Parser from excel to optics

notebook: le-isolde/studies/build_optics_file.ipynb

I built a parser + plotter that takes excel sheet and produces a layout. By eye it looks quite similar to the layout file (See Resources). Example:

![[Pasted image 20230811171752.png]]
![[Pasted image 20230811171802.png]]

Math for bending elements:

![[Pasted image 20230814174226.png]]

Notes:
- Should I have RBARC true or FALSE?
- Incorporate ZERO point?
- Careful, some of the magnets were not ordered by START
- The XT lines do not have the angle for the bending magnets 'MB'
- I had to modify the XL line at MQ.1100, MQ.1200, MQ.1300 since there was a negative drift
- WARNING: Figure out whether to use rbends or sbends for kickers
- Initial-corrector slot names renamed to fit the OP names in YGPS, YHRS, YGLM, YGHM
- In YRBO, YRB0.QS.0400 is written twice, with different coordinates
- There are inconsistencies between the OP names and the SLOT NAME names, where they clearly point to different types of elements. I fix this in YGPS for elements QS40 and QS50
- 




## Optics backpropagation from YRC6

Not very successful... Maybe I had the wrong model at that time.

notebook: le-isolde/studies/yrc6_full_optics_model_emit_meas.ipynb

We could use the emittance measurement from Lukas. It was performed at this moment in time: [https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3660587](https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3660587).

Backpropagation of Lukas' initial conditions (probably optics parameters are wrong or mean something different):

![[20231106_RC6_Transfer_Beamline_Slides.pdf]]


Measurement is performed at the end of YRC6, after last triplet:
- eps_y = 6.07pi mm.mrad
- alf_y = 0.28
- bet_y = 0.19 mm / mrad
- gamm_y = 0.12 mrad / mm

Horizontal plane called Z
- eps_x = 8.38pi mm.mrad
- alf_x = -0.28
- bet_x = 0.15 mm/mrad
- gamm_x = 0.1 mrad/mm

Optics parameters computed by Niels here: https://indico.cern.ch/event/1336672/contributions/5626757/attachments/2754216/4795386/ISCC98_bidault_seniorFellowsipActivities.pdf

Details on EDMS docu: https://edms.cern.ch/ui/#!master/navigator/document?D:101410492:101410492:subDocs


## Layout to optics model


- [x] #task Document the procedure to extract the madx sequences for ISOLDE from old survey file + Simon's excel sheet 🔼 📅 2024-09-02 ✅ 2024-09-10
- [x] #task Send excel sheets for CA0, CA0toLA0 and LA0toLA1 ⏫ 📅 2025-02-20 ✅ 2025-02-20
- [x] #task Chat with Simon about the managament of LayoutDB 🔼 📅 2025-03-04 ✅ 2025-02-20

[[ISOLDE layout to optics model]]


## Strategy for operation

- [x] #task Ask Alberto about magnetic separators in terms of modelling. Can we build optics out of it? 🔼 📅 2023-10-24 ✅ 2023-10-11

Principles:
- Work with the same optics in the regions where the isotopes have already been filtered
- Use the GPS and HRS as matching sections to the low-energy lines
	- Try to use the final few elements after the separators and the RFQ to match to the low-energy optics
	- Use the other elements to ensure transmission (optics will be ill-defined in this region due to the variety of isotopes)
- 

## EM model of elements

### Electrostatic quad

[[EM model of ISOLDE quad]]


## Measurement scripts

### Quad scan

[[Quad scan for ISOLDE]]


# Elements

[Gitlab repo](https://gitlab.cern.ch/parrutia/le-isolde)

- [x] #task Send Stefano a drawing of the switchyard and the quadrupoles to build a basic model 🔼 📅 2023-08-29 ✅ 2023-10-09

## 5-way switchyard

`/eos/project/i/isolde-operation/Isolde drawings/`

## 3-way switchyard

Cylindrical electrodes

![[3-way_switchyard_electrodes.pdf]]

![[Isolde 3 Switchyard UHV Ensemble 1.tif]]

tif drawing: `<eos isolde>/Isolde drawings/Switchyard/3-way switchyard`

Bending radius, external electrode: 615 mm
Bending angle: 27.5 deg
Straight length: 295.42 mm

Bending radius internal electrode: 600 mm

Length along central path: deg_to_rad(27.5) x (615 + 600)/2 = 

## Electrostatic quad

Characteristics:
- Maximum voltage: 3500 V

- Length (elength) 300 mm
- electrode radius inside: 157.1/2 mm
- electrode radius outside: 160.55/2 mm
- cord length = 111.3 mm
- electrode arc length (degrees) = 2arcsin(cord_length/2/electrode radius inside) = 90.22 deg
- aperture radius: 140/2

- Disk length: 75 mm 
- Disk inner radius (disk_radius_inside): 125.5/2
- Disk outer radius: 206/2
- Disk delta radius: 40.25

- Tank inner radius: 125.8 
- Tank inner radius - disk_outer_radius = 125.8 - 103 = 22.8
- Tank outer radius: 151.2
- Tank delta radius: 25.4


Single:

![[image_20240220-4.png]]

![[Isolde 3 Quads Electrode.tif]]



![[image_20240220.png]]
![[image_20240220-2.png]]

Doublet:

![[image_20240220-7.png]]

![[image_20240220-6.png]]

![[image_20240220-5.png]]

Triplet:

![[image_20240220-3.png]]



## Kickers

tif drawing: `<eos project>/ISOLDE drawings/Electrostatic elements`


## GPS bender

Cad model: /eos/project/i/isolde-operation/Isolde drawings/GPS/imgps011

## HRS bender

60 deg bender:

![[image_20240220-1.png]]

## Scanners

BI contacs:
- HW: Michel
- SW: Stephane Barthes (?)

- Single wire on a 45 degree holder
- First the H wire passes and then the V wire

Wire thickness: 100 um

## Faraday cups

Diameter: 30 mm

# Resources

## Operations

[2024 operations schedule until June](https://isolde.web.cern.ch/sites/default/files/2024.03.08_W14-W24_3.pdf)
[ISOLDE schedule]([https://cernbox.cern.ch/s/QRU5UOnXRQ9Fcud](https://cernbox.cern.ch/s/QRU5UOnXRQ9Fcud))
Equipment array:  /acc/java/data/isoop/appData/equipmentArray

## Theory

[Electrostatic devices](https://cds.cern.ch/record/1005034/files/p27.pdf): quad, accelerating tube lens, toroidal bend
[Electrostatic benders](https://www.researchgate.net/publication/256981568_Electrostatic_Bender_Optics): cylindrical and spherical benders


Normalisation:

![[Pasted image 20231010153843.png]]
![[Pasted image 20231009173928.png]]

Quad:
![[Pasted image 20231009173848.png]]

Fringe fields:
- [Introduction to fringe fields](https://arxiv.org/pdf/1404.4687.pdf)
- [Fancy Lie algebra and FEM](https://www.bmtdynamics.org/pub/papers/FieldICAP18/FieldICAP18.pdf)
- [Doublet coupling](https://accelconf.web.cern.ch/e04/PAPERS/TUPLT039.PDF)
- 

## Basement

- Switchward 3-way electrodes: N8 ISOLDE 3, troncon entre, -monitor tape, -switchard, quads, doublet
- Electrostatic quad electrodes: dfs 
- 5-way switchward: booster isolde beam lines
- 
## Gitlab
https://gitlab.cern.ch/parrutia/le-isolde

- [x] #task Develop workflow to load spreadsheet into python, allowing to generate synoptic of the line 🔼 📅 2023-08-21 ✅ 2023-08-11
	- Try to develop a parser that puts everything into a pandas dataframe? Then move from this to a sequence file in madx?


## CERNBOX

[Geometry](https://cernbox.cern.ch/files/spaces/eos/project/i/isolde-operation/ISOLDE_geometry?tiles-size=1&items-per-page=100&view-mode=resource-table&sort-by=mdate&sort-dir=desc)
[Drawings](https://cernbox.cern.ch/files/spaces/eos/project/i/isolde-operation/Isolde%20drawings?tiles-size=1&items-per-page=100&view-mode=resource-table&sort-by=name&sort-dir=asc)

## Webs

[ISOLDE](https://isolde.web.cern.ch/)
[Isolde OP](https://isoldeop.web.cern.ch/)

## DFS 
(from Alberto, collected by Didier Voulot)
 - `\Departments\AB\Projects\ISOLDE`
	 - Switchyard drawings: `\\cern.ch\dfs\Departments\AB\Projects\ISOLDE\Drawings\Scanned drawings\`
	 - Electrostatic quad: `\\cern.ch\dfs\Departments\AB\Projects\ISOLDE\Drawings\Scanned drawings\Electrostatic elements\Isolde quadrupole\`
 - `\Departments\AB\Projects\REX`
 - `\Departments\BE\Projects\HIE-ISOLDE`
- All old drawings: ` \Workspaces\o\OldDrawings\Complexe_PS\Isolde\Cxx\`
	- 1000: some sort of separator
	- 2000: some sort of magnetic device
	- CH-xxxx: circuits and beam testing device
	- Cxx
		- C03: couvercle
		- C08: bobine
		- C09: quad support
		- C12: support
		- C17: support
		- C18: **Ensemble doublet (C18-67-0A)**, **60 deg bender (C-18-105/0)**, **Quads ensemble doublet (C181770)**
		- c22: support
		- c24: nothing interesting, many drawings
		- c25: nothing interesting
		- c26: nothing interesting
		- c27: nothing interesting
		- c30: **Quads ensemble double (EP 304490)**
		- c31: some apertures
		- c32: quad bague protecteur (EP 326263)
		- c33: nothing interesting
	- IS:
		- 100: Nothing useful
		- 200: Nothing
		- 300: Nothing
		- 400: Nothing
		- 500: Nothing
		- 600: Nothing
		- 700: Nothing
		- 800: Nothing
		- 900: Nothing
		- 1000: Nothing
		- 2000: Nothing
		- 3000: Nothing
	- 

## Layout drawings:

[Low-Energy Experimental Hall](https://edms.cern.ch/ui/#!master/navigator/document?P:1863723036:100767537:subDocs) 
[Rex-LINAC_HIE](https://edms.cern.ch/ui/#!master/navigator/document?D:100958762:100958762:subDocs)
[Rex low energy](https://edms.cern.ch/ui/#!master/navigator/document?D:100676691:100676691:subDocs)
[GPS and HRS](https://edms.cern.ch/ui/#!master/navigator/document?D:100765238:100765238:subDocs)
 

## Geometry/GEODE:
[https://edms.cern.ch/document/2782373](https://edms.cern.ch/document/2782373)
local version: ![[ISOLDE_geometry_EDMS2782373.xlsx]]
BTY references: 
![[20210902_BTY_Quad_to_target_GEODE.xlsx]]
## The layout database

[https://layout.cern.ch/search](https://layout.cern.ch/search)
Jira issue for low-energy line: [https://its.cern.ch/jira/browse/E2A-193](https://its.cern.ch/jira/browse/E2A-193)


## Survey

Survey data: https://edms.cern.ch/document/1281872
Survey database: https://apex-sso.cern.ch/pls/htmldb_accdb/f?p=GEODEAPEX
Good practices: https://edms.cern.ch/document/2708664/LAST_RELEASED

From Pierre Valentin:
- It was decided to transfer the geometry of the target ISOLDE side to the ISOLDE hall one using the survey data collected in 2013/2014
- In parallel, we decided to perform a new measurement between both side of the BOOSTER shielding through the dedicated survey line of sight
- This survey was attempted during YETS22-23, but due to very bad atmospheric conditions in the 25m length pipe, the results don’t reach the accuracy needed
- A new survey using another technical approach should be carry out during EYETS23-24, without insurance of results but looking promising
- Then, the transfer of geometry till ISOLDE hall will be possible, “simply” by updating the old computation with the updated real positions of components in target area
- In parallel, Matt and me still have to solve the small inconsistency we noticed in the MADX sequence regarding the BTY slope section (BOOSTER area)


## Others

[MADX report with 3D element modelling](https://indico.cern.ch/event/539089/attachments/1282779/1906563/Alignment-20160519Report_Madx.pdf)

![[Pasted image 20230913133840.png]]

[Beam characterisation by Niels](https://cds.cern.ch/record/2845748)
![[Pasted image 20231107161116.png]]

[Hi ISOLDE electrostatic simulations](https://cds.cern.ch/record/1668145/files/HIE-ISOLDE-PROJECT-Note-0027.pdf)
- [Yann notes on ASACUSA electrostatic quadrupoles](https://codimd.web.cern.ch/cYp2GLkrQFqZ3p2ObvrBfw#)

[Work by Ludmila Temple, child of personnel](https://cernbox.cern.ch/files/spaces/eos/project/i/isolde-operation/ISOLDE_geometry/ludmila?items-per-page=100&view-mode=resource-table&tiles-size=1&sort-dir=desc)

# People

OP
- Simon Mataguez: created the excel
- Alberto Rodriguez: gave us the drawings
- Niels Bideaut
- Erwin Siesling
- Emiliano Piselli: software
Survey:
- Antje Behrens
- Alban Vieille, Solomon Kamugasa: 3D scan.
Stefano Marzani: designer, integration
Pierre Valentin, Jean-Christophe Gayde: survey people BTY
Joachim Vollaire: Budget code for survey, technical coordination
Survey ISOLDE: Mateuzs Boruchowski
Thomas Birtwistle: Layout DB (keep it low-key)

# Acronyms

ISOLDE: Isotope Separator On Line DEvice
REX-ISOLDE: Radioactive beam EXperiment
HIE-ISOLDE: High Intensity and Energy

# Meetings

[[Meetings ISOLDE]]




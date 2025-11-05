links:
tags:

Theoretical parameters (and some measured) in this docu: https://accelconf.web.cern.ch/cl07/PAPERS/THM1I01.PDF

![[image_20240826-2.png]]


# Level of involvement

- [x] #task Ask Chiara to specify about the Merit goal of LEIR document ⏫ 📅 2023-10-27 ✅ 2023-10-23

# Studies

- [x] #task Contact **Stephan RUSSENSCHUCK**[TE-MSC-MMM](https://phonebook.cern.ch/search?q=TE-MSC-MMM) for LEIR magnetic measurements in LEIR (Dominique Bodart cc) 🔼 📅 2025-05-28 ✅ 2025-05-23
- [x] #task Send reminder to Marco Buzio about LEIR magnetic measurements 🔼 📅 2025-06-30 ✅ 2025-08-05

## Aperture scan at injection septum


logbook: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/4414459

Fit using LSA bump value
![[image_20251022.png]]
Fit using UEH11 BPM reading:

![[image_20251023.png]]
Actually, the plots above are wrong, since we don't know if both sides of the curve have identical aperture limitations (actually they probably don't):
![[image_20251023-2.png]]

## Survey studies of transfer lines

- [x] #task Take a look at matching Pierre Valentin's values for LEIR transfer line 🔼 📅 2025-09-15 ✅ 2025-09-22

- [ ] TODO: wrong initial conditions in gitlab for LEIR injection survey (Need to correct)
- TODO: different quad length between survey and gitlab
- [x] TODO: different angle at straight section 1 between Pierre's email and Layout DB (1.5 rad difference!) -> mistake from Pierre
- [ ] TODO: differences in vertical bending angles for EI line.
- [ ] TODO: differences in bend lengths between gitlab and survey for ITE.

![[image_20250804.png]]
Not to scale! Vertical highly exagerated:

![[image_20250804-1.png]]

To scale:
![[image_20250804-2.png]]
Initial survey:
![[image_20250804-3.png]]

Corrected initials:

![[image_20250804-4.png]]



## Stray fields

- BCT LINAC3, BCT LEIR, Injection timing
- 

![[image_20250521.png]]

## Additional correctors for LEIR

dir: LEIR/studies/new_correctors_leir.ipynb

Current state of correctors in ITE, ETL:

ITE: 
- No actual correctors, main h-bends used for steering.
- one bpm per sector of the bend.
- proposal: correctors (H+V) on each ear of the bend.

ETL:
- One corrector at start of line. Bends also used for correction.
- Four BPM-like devices.
- proposal: four correctors.

dir: 1_Projects/LEIR/studies/new_correctors_leir.ipynb
![[image_20250404.png]]
TODO:
- Find a reasonable max angle for the correctors: 5 mrad
- Optimize transmission + final conditions (x, xp, y, yp), given additional correctors.
- Level of misalignment (approx.) from [this document](https://indico.cern.ch/event/1161114/contributions/4876452/attachments/2443781/4187183/2022-02-11_LEIR-status.pdf)  


Four correctors seem goo enough to restore decent transmission, but not enough to also control the incoming trajectory of the beam:

![[image_20250416-4.png]]

Corrected for transmission (tried to also centre the beam at the end of the line, x=0, px=0, y=0, py=0)

![[image_20250416-5.png]]

![[image_20250416-6.png]]

Maciej's values from optimizer:
![[image_20250416-7.png]]


Safe option, install six extra correctors (worst case scenario):

![[image_20250416-8.png]]

- [ ] ![[image_20250416-9.png]]

It looks like Pierre's plot in the presentation is not consistent with GEODE (highlighted value):

![[image_20250416-3.png]]

## Active compensation for the PS stray fields (ITE, ETL)

Launched due to this meeting: https://indico.cern.ch/event/1526599/
Studies about stray fields: https://indico.cern.ch/event/1139824/
IPAC paper after installation of shielding: [https://accelconf.web.cern.ch/ipac2023/pdf/MOPL016.pdf](https://accelconf.web.cern.ch/ipac2023/pdf/MOPL016.pdf "https://accelconf.web.cern.ch/ipac2023/pdf/MOPL016.pdf")
Magnetic measurements before installation of shielding [Source](https://indico.cern.ch/event/1034144/):
![[image_20250423-1.png]]

Magnetic measurements after installation of shielding:
- https://indico.cern.ch/event/1134997/contributions/4762128/attachments/2408622/4120922/shielding%20ITE%20measurement%20results.pdf
- One of the locations has essentially no reduction in field ~30%.
- To understand the total impact on the orbit, one needs to simulate how these kicks add up.
- Additionally, one should not focus on impact on orbit, but impact on injection efficiency.

![[image_20250422.png]]

![[image_20250422-1.png]]


- Action 1: propose number and location of correctors for ITE, ETL
- Action 2: quantify the impact of stray fields -> transmission

To mention:
- Smoothing to be performed in LS3 should significantly improve steering.
- Figure of merit is transmission, since beam is cooled in LEIR -> should be more robust to orbit shifts.
- How would one correct, if syper-cycle in PS is changing? Hard-code by hand all possibilities? Have feed-forward script? e.g. new correction is PS B-field x prop constant? Non-linear mapping from hall probe?
- Can you quantify the benefit of the shielding? why is not enough?
- If loses along TL are not a problem, only need 2 horizontal ppm/function-based correctors to inject with same pos and angle into LEIR (assuming vertical stray B-field, otherwise 2 in V also). 

Proposed test:
- Keep one injection in LEIR, move cycle around w.r.t. PS super-cycle, observe impact on transmission (as secondary observable one could include orbit, only for understanding).

Strange stuff:
- It looks like Niccolo Biancacci did not successfully address this issue and now they are trying to get ABT involved.
- All field was supposed to be shielded, but only factor 2 reduction was achieved!: DB has tested different sheet heights. The choice of 600 mm allows to catch up all the magnetic field lines. The sheets can be arranged in a sandwich manner around a Vetronite G11 insulating laminate. The first layer will catch 95% of the field, the second all the rest. DB did not consider mu-metal as low carbon steel is much easier to use and comes for free. Lamination sheets are already available. EM asks which material he plans to use. DB replies the standard used in magnetic applications, stainless steel SS270.
- temporary shielding test was proposed, but never performed!
- In another presentation, a roof shield is proposed: One way to get the efficiency to a higher level is to install a top shield either over the point 2 or all along the existing shielding. The main reason for not having it done before is that time played against us and it was already a good point to have the magnetic screen installed during last YETS 2021-22. Improvement can be studied and prepared for the next YETS 2022-23. [Source](https://indico.cern.ch/event/1165062/)
- Why do we only see an impact if the field is at 12kG and not at 10kG? Shouldn't the stray increase linearly (unless strong saturation on current)? [Source](https://indico.cern.ch/event/1196875/)
![[image_20250423.png]]
- Little effect on intensity loss checked on EARLY. To be checked on NOMINAL, but should be similar. [Source](https://indico.cern.ch/event/1196875/)
- 


## Beam sizes at BTVs for Stephane

- [x] #task Obtain emittances for LEIR injection and compute beam sizes at BTVs ⏫ 📅 2024-08-28 ✅ 2024-08-26
- [x] #task Write short report for Stephane on LEIR ⏫ 📅 2024-10-08 ✅ 2024-10-03
- [x] #task Prepare Quad scan for BTVs in LEIR transfer lines 🔼 📅 2024-10-14 ✅ 2024-10-24
- [x] #task Ask LEIR team about separation between injected beam and circulating beam in LEIR ring 🔽 📅 2025-11-01 ✅ 2025-10-23

document: https://codimd.web.cern.ch/722x_wKGROy1SZVjBTmdrw#

Injection:
- EI.BTV10, EI.MTV10 -> [EI.BPMI10/PositionAcquisition#beamSigmasHorizontal](https://ccde.cern.ch/nxcals/device/1592597?subscriptionId=34156018 "Open in CCDE"), [EI.BPMI10/PositionAcquisition#beamSigmasVertical](https://ccde.cern.ch/nxcals/device/1592597?subscriptionId=34156018 "Open in CCDE")
- EI.BTV20, EI.MTV20 -> 
- ER.BTV12
- -----------
Extraction:
- EE.BTV10

Theoretical emittance: 1 mm.mrad
Measured emittance (V): 1.6 mm.mrad
Momentum spread (remember that in madx Dx depends on beta_r): 4e-3

dir: 1_Projects/LEIR/leir_beam_envelope_for_Stephane_Burger.ipynb

Controls and acquisitions:


## Old optics v. rematched optics in LEIR injection

The optics in LSA are NOT the ones that produce a smaller vertical beam size:

![[image_20240826.png]]

![[image_20240826-1.png]]

## Wrong beam size, 20230905

notebook: https://swan-k8s.cern.ch/user/paarruti/notebooks/Repos/acc-models-tls/leir_injection/ith_ite_etl_ei/line/leir_inj_quad_scan_20230905.ipynb

Quad scan at 17:23. Error identified: wrong voltages in linac.

## ITH triplet replacement

I had a quick look at the magnets in NORMA. The [old linac 1 quads](https://norma-db.web.cern.ch/magnet/idcard/1802/ "https://norma-db.web.cern.ch/magnet/idcard/1802/") (installed in ITHQ11, 12, 13) have an aperture of 120 mm and a maximum integrated gradient of 0.93 T, while the [linac7 quads](https://norma-db.web.cern.ch/magnet/idcard/1732/ "https://norma-db.web.cern.ch/magnet/idcard/1732/") (e.g. installed in ITH.Q09) have an aperture of 103 mm and a maximum integrated gradient of only 0.75 T (the magnets are much shorter). It seems to me that the aperture reduction is ok, looking at the optics. For the integrated-gradient reduction, I see that ITH.QDN12 is already powered at 83% of its max. current in the nominal optics (LEI.USER.NOMINAL -> Working set -> ITH-PARTIAL). With the new magnet, the max integrated gradient would only be 81% of the old max, so slightly below operational (if I assume linear I-to-K). Is this an issue?

Of course. ITH.QDN12 is operated at 8.32 Amps and the NORMA specifies 10 Amp as peak current (also the parameter ITH.QDN12/OpConfig#op_max is set to 10).

# Resources
- [Design Note](https://cds.cern.ch/record/279362/files/ps-93-062.pdf)
- [CodiMD](https://codimd.web.cern.ch/zaua3FuUS0SPyhmoXxTECA)

## Sketch of line

![[image_20250331.png]]

# Meetings

## 20250819, meeting with Mariano

- [x] #task Follow up with Mariano for LEIR magnetic measurements 🔽 📅 2025-09-19 ✅ 2025-09-09

Topic: installing a magnetic probe near the ITE transfer line to correlate measurements with PS mains stray fields.
- We will use an old probe (max. field ~20mT, min. field ~1mT) for an initial test.
- The probe will be located near the ITE loop, at the location where D. Bodart measured the highest stray fields (See here: https://indico.cern.ch/event/1139824/contributions/4788861/attachments/2411718/4127029/Stray_fields_21032022_NB.pdf)
- The probe will run with ~1kHz acquisition for a few days during ion run.
- The technical stop could be used to record a baseline B-field.
- Depending on outcome, we will use a more sensitive probe, which can go up to (max field ~1mT, min field ~1uT).

Actions:
- @Mariano will prepare the probe and let us know when ready (~1 month).
- @Theo will plan a visit to study the available space in the region.
- @Mariano will consult with @Marco about budget situation from MSC.
- @Theo will follow up on budget from OP.
-  @Teo will discuss intervention to install probe with PS-OP.



## 20250509, discussion with Pierre Valentin

- [x] #task Come back to optics modelling LEIR (with offsets) in July  📅 2025-07-01 
	- Talk to Chiara about giving priority to LEIR injection alignment.
	- Pierre will send me proposed angles to align the theoretical model to the real model.
	- Keep Pierre on the loop for ISOLDE separators model

## 20250423, LEIR additional correctors

indico: https://indico.cern.ch/event/1535296/

Outcome:
- Pablo will get misalignments for transfer lines from GM
- Felix claims that there is not much difference between first and last injection, once field decay of ITE.BHZ for first injection was matched to other injections
- ICU project needs info on correctors by the end of 2026 (full details)
- Maciej justifies adding correctors to "reduce manpower"

- [x] #task Follow up issue about correctors on LEIR 📅 2025-07-23 ✅ 2025-08-28
	- Install hall probe or other field measurement in the ITE region
	- Check real impact of stray fields on injection efficiency
	- Obtain positions at quads and BPMs in simulation

## 20250319, LEIR oxygen commissioning

• FCEN lockout removal from today (with equipment groups)
• This week not an “official” IST period, but IST could be
advanced if requested:
• HWC starts during Easter period
• Use HWC Checklist as previous years
• Start Beam Permit procedure 2nd week of HWC to prevent delays


## 20240716, TL commissioning

https://indico.cern.ch/event/1424702/

- Summarise the status of smoothing and decision for LS3.
- Summarise what has been done (Francesco, Pierre, Richard)/
- Propose possible measurements: optics, beam-based alignment.

- [x] #task Prepare talk for LEIR 🔼 📅 2025-04-23 ✅ 2025-04-22

## 20240319, HW and beam commissioning plans

indico: [https://indico.cern.ch/event/1391149/](https://indico.cern.ch/event/1391149/)
zoom: [https://cern.zoom.us/j/7408278755](https://cern.zoom.us/j/7408278755)

## 20240117, LEIR quads

Action: Dominik will profile the new magnets and see if he can reach the integrated field of the old magnets.
- Could you send docs?
- Is the magnetic field saturating already?
- Current pattern of the upstream magnets can be used
- 

## 20231128, ABTEF presentation

Title: Introduction to LEIR

- [x] #task Put together 15 min worth of slides for ABTEF on LEIR 🔼 📅 2023-11-28 ✅ 2023-11-28

- [CERN articles](https://home.web.cern.ch/tags/leir)
- [BioLeir](https://cds.cern.ch/record/2260516/):
![[Pasted image 20231124141511.png]]

![[Pasted image 20231127102906.png]]

![[Pasted image 20231124141831.png]]

![[Pasted image 20231124141917.png]]

[Incline electrostatic septum](https://cds.cern.ch/record/2692719/)

![[Pasted image 20231124142821.png]]

![[Pasted image 20231124142927.png]]

[Original feasibility study](https://cds.cern.ch/record/279362)

- Want to provide LHC with dense lead ion bunches to have high enough luminosity. This luminosity is limited by nuclear beam-beam scattering (for Pb), but to reach this limit the available infrastructure was not sufficient. A cooling + accumulating scheme was envisioned to fullfill the request.
- LEAR was only a possibility in 1993 ('are you done yet?' joke). LEAR stopped in 1996, but the AD was built in 2000 to satisfy the antiproton needs.
- Rep rate of 10Hz/low-energy -> automation/machine learning
	- https://cds.cern.ch/record/2845859
	- 

![[Pasted image 20231124143732.png]]

Injection:
- Multi-turn injection with no fast kicker. Beam is fast bumped in and out with a tune of 2.3

![[Pasted image 20231124165516.png]]

[Injection line](https://cds.cern.ch/record/971897/):
![[Pasted image 20231124173326.png]]

[Injection septum](https://cds.cern.ch/record/841091/)
- The electrostatic septum is tilted by 30 deg to cope with the longitudinal and trasverse injection scheme.

![[Pasted image 20231124173851.png]]

![[Pasted image 20231124174151.png]]

Injection beam dynamics
- https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=749900

![[Pasted image 20231127163423.png]]

https://cds.cern.ch/record/311680/files/ps-96-037.pdf
![[Pasted image 20231127164315.png]]

Momentum stacking: https://cds.cern.ch/record/388111/

![[Pasted image 20231127173059.png]]
![[Pasted image 20231127173126.png]]

Beam lifetime limitation due to 
- electron recombination with ions?!
- Stripping from residual gas is small
- Intra beam scattering is negligible compared to cooling time


Shared transfer line: ITE, ITH
- Magnets powered in opposite directions injection v. ejection
- 

Mention Oxygen
- LHC luminosity limited by detector count rate
- Space charge effects in LEIR become dominating effect as luminosity is pushed

Historical artifacts:
- An alternative ring
![[Pasted image 20231124171408.png]]


## 20231122, Smoothing of ITH, ITE

- We do nothing until next year when we have a single species
- Richard is very insistent on us checking the impact of the misalignments on the beam trajectory, but in fact this has already been done before by Francesco
- Francesco recommends that I take the data from Pierre and simply refer back to the previous conclusions.
- Pierre's result on alignment: https://indico.cern.ch/event/1161114/contributions/4876452/attachments/2443781/4187183/2022-02-11_LEIR-status.pdf
- Study from Francesco on optics: https://indico.cern.ch/event/1199826/contributions/5048024/attachments/2511541/4317049/leir_kr_analysis_nb.pdf


## 20230817, Commissioning

## 01082023

- Beam in two weeks (16th august)
## 04072023

- [x] Confirm that ISTs for ABT HW commissioning are ok for this year: [https://checklist.cern.ch/machine/11/node/12548?tree=open](https://checklist.cern.ch/machine/11/node/12548?tree=open)
- 
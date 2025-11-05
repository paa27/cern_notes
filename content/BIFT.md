links:
tags: #project

# Studies

## Location for cryogenic current comparator

Discussion points in: https://codimd.web.cern.ch/ZxlTywKjTpmJx5-_kHbXvw#
Slides: https://docs.google.com/presentation/d/1sawnhSzjf1Be5x6Xs9aKqcZ17uMshA4kOV7Hdb4JvqQ/edit#slide=id.g2e340a5e865_0_23
### Docu by Jocelyn: 

![[XCCC Funct_Specification_v.0.1.docx]]
Questions
- Is calibration for ions critical? Should we spec the ccc for it?
- It is not clear to me that the bandwidth needs to be specked up to 43 kHz.
- Can benchmark with foils too (Marteen)?

Notes:
- Electronics can withstand 1kGy/year
- Far from pulsed elements

Sketch of lines:
![[image_20240603-1.png]]

Pulsed elements (PPM compatible):
![[image_20240603.png]]
from https://cds.cern.ch/record/2847433/files/PBC%20ECN3%20TF%20Final%20Report.pdf

HTML of transfer line:
![[bsg_tt20p42_unsplit.html]]

Location considerations
- Upstream or downstream of TED -> Can use during commissioning
	- Probably not so useful. We want to focus on operational beam
- P42/TCD8 -> Focuses on SHiP:
	- Pros
		- Most demanding user anyway.
		- Beam is unsplit -> Avoids uncertainty at splitting
	- Cons:
- Ease of access
- Radiation levels
	- Summary here: [https://indico.cern.ch/event/1382452/#5-north-area-post-ls2-radiatio](https://indico.cern.ch/event/1382452/#5-north-area-post-ls2-radiatio)
	- Activation P42 ![[P42_activation-run21_run22_run23.xlsx]]
	- 
- Calibration of SEM grids/BSIs

### TT21

Not promising, high activation

![[image_20240603-24.png]]

![[image_20240603-25.png]]

### TT22

Not promising, high activation

![[image_20240603-26.png]]

### TT24

Somewhat promising:
![[image_20240603-27.png]]

### P4

### P4/P6

### P42

Maybe? But it will become a primary line with a lot more flux

![[image_20240603-28.png]]


# Meetings

- [x] #task Look at David's engineering specs 🔼 📅 2023-11-29 ✅ 2023-12-04

- [x] #task Look at Fedrico's spill monitor document and add table, etc. 📅 2023-09-13 🔼  https://www.overleaf.com/project/64d37b258e9d3110cce37a7c ✅ 2023-09-22

- [x] #task Respond to Jocelyn with a few comments on the cryogenic current monitor ⏫ 📅 2023-09-29 ✅ 2023-09-28
- [x] #task Revive discussion on CCC (cryogenic current comparator) with Jocelyn 🔼 📅 2024-05-26 ✅ 2024-05-22
	- Matt proposes TCC8 for absolute proton count for SHiP
	- He is worried about radiation and electromagnetic background.

- [x] #task Look at Federico's spill monitor document 🔽 📅 2023-11-12 ✅ 2023-11-02


## 20241104

- Integration of BLM's in and around T4 target and XTAX: we need these to be well-placed and interlocked
- Long story for longitudinal BLMs (fibres) still be developed (I think the R&D is in PBC)
- BSGs for target steering (we want to add one BSG in addition inside the TBIU to see the dedicated beam) -> waiting for approval of EDMS (https://edms.cern.ch/ui/file/2897766/0.1/SPSX-B-ES-0003-0.1.pdf). BE-EA needs to clarify alignment specs: https://its.cern.ch/jira/projects/BIFT/issues/BIFT-24?filter=allopenissues
-


## 20231002

Yann's comments:
- Could you remind them of my request to read both planes simultaneously of FTA grid 9027. 
- The other point is that I should have written the specs request for the BPMs in FTA and FTN. Well, I did not but will do it now, those are need for the cons-day(s). Could you ask them also when those cons-days are. 21st october
## 06072023, coffee with Marek and Diogo

- 1 ms is the fundamental limit due to the decay time of the circuit response (inductance). 
- Increasing the inductance by increasing the number of coils ($N^2$), will decrease the current through the secondary winding ($N$).
- The technical limit that can be attempted is 10 uA in 1 ms.
- Adding 200MHz structure to the beam adds technical challenges: bandwidth. But it is not a fundamental challenge like the one for 10 ms extraction.
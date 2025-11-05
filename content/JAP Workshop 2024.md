tags: #conference 

# Ideas from WS

- [x] #task Follow up JAP actions ⏫ 📅 2024-12-19 ✅ 2025-03-18
	- Send Barbara SOX draft
	- Include DIP feedback from ion users?
	- Use Gaussian processes to build dependence of targets on duty cycle (focusing for maxima?).
	- Use steering for ucap on le-ISOLDE 
	- Incorporate pylayout: https://gitlab.cern.ch/layout/pylayout/


# TODO

- [x] #task Follow-up action from JAPW session ⏫ 📅 2024-11-28 ✅ 2024-12-05

Foteini:
- 5000e11 sent to ISOLDE. Vistar screenshot.
- Measured brightness curve for ISOLDE.
- Plots on intensity vs beam sizes -> get contact from student who worked on it.
- ISOLDE + nTOF, 3+1 ring -> include in proton sharing.

Chiara Antuono 
- if she has a plot of the working point estimation 

- Loss in transmission in MTE is coming from the fact that they delivered a larger vertical emittance -> Not needed for SHiP
- For future, we hope we can adapt beam size with optics -> transfer function studies identified qpl and qtn



# Resources

Title: Fixed Target Beams & Challenges for the Future

key points: https://codimd.web.cern.ch/2DjlMqkCQ3uI1X-RiXJkKw?both#

- Prospect of running ISOLDE with higher intensity per shot in 2025 in view of future proton sharing, and status of upgrade project
	- Check in IPP: Foteini, GP
- Higher intensity for TOF
	- Check in IPP: Yann and Alex Huschauer
- TODO: check with Yann about TOF.
- Fixed-target beams: bunch length/momentum spread/beam size (PSB, PS), spill quality (PS/SPS), losses
	- Coordinate with Macjek
	- No EAST
- Higher intensity requests for North-Area post-LS3 + Beamline acceptance.
	- More focus on what is left to be done
	- Contact Tirsi
- Beam for BDF/SHiP and intensity increase to 7e13, future beam sharing (different scenarios for proton sharing in the SHiP-BDF time) MDs related and proposed tests before LS3.
- Where do we stand concerning losses and activation for high intensity beams?

Topics
- North Area magnet transfer functions

------------------

Giovanni Rumolo (IEFC, big summary): https://indico.cern.ch/event/1436724/
Matt's ABTEF (small summary): https://indico.cern.ch/event/1449161/contributions/6212690/attachments/2960779/5207434/MFraser_ABTEF_FutureOP.pdf

**Feedback from last year session 6**: https://indico.cern.ch/event/1356904/contributions/5712971/attachments/2773124/4835587/Session6_WrapUp.pdf
	- Decouple SPS SFTPRO vertical emittance request from PSB -> MDs needed. Timeline before LS3 (MDs 2025, 2026)
	- Prepare for operational roll-out of LSS4 crystal Downstream mask / thicker crystal / high-level controller. Timeline for 1.8 mm crystal to be defined.
	- Set up EBC monitoring tool in UCAP -> automatic alignment of bucket developed (high-levels knobs missing from RF, I bypass them by trimming functions directly)
	- up a small taskforce to follow the studies on the intensity measurement of DC beams -> BI may not have the resources to support such an effort (Matt from Thibeau)
	- Set up priorities and timeline for the list of planned improvements for the coming years for ISOLDE ()
	- Schedule MDs for future optics and beam delivery studies for High Intensity ECN3 projects.
	- Characterise measurement noise when magnets are off for low frequency spill quality

**Feedback from last year session 1**: https://indico.cern.ch/event/1356904/contributions/5712971/attachments/2773124/4835574/Debrief_S1.pdf
- Controller for crystal shadowing + mask for downstream quad, make non-local shadowing operational -> Check with Luigi. No worry from Helmut from RP point of view.
- Review optics for transfer to n_TOF (hot spots); cycle with longer bunch length during certain periods?
- Test introduction of crystal to reduce TT20 splitter losses; in the meantime define ideal V emittance independent of intensity and where it will be adjusted (PSB or SPS?)
- NA experiments: several individual wishes for improvements in slides
	• Improve stability and reproducibility → continue implementation of automatic optimisation


**ISOLDE (2024)**: https://indico.cern.ch/event/1383227/

- Show plot of high intensity with no losses
- optics optimisation
- 3 rings, 1 ring split
- [ ] Optics model update? Talk to Alberto
- 2 GeV operation flexibility -> 

Experiment:
- Could one add MED as a user in the supercycle (Simplifies accounting for protons)
- ppp switching of DVT tested already with BE-OP teams 2023
- Larger beam size should not be compensated with intensity -> Suggests MD to find a balance
	- Better focus with higher energy – as expected
- 

![[image_20241101.png]]

- New FE design / target development / maintenance paradigm required to
accept higher average intensities.
- IEFC talk (2015): https://edms.cern.ch/ui/file/1497700/1/IEFC_2015-03-20_Richard-Catherall.pdf
	-  Issues
	- Activation
	- Radiation hardness of materials in the target and Frontend
	- Interventions will be more demanding in terms of collective dose
	- But these can be partially mitigated with improved shielding and minor modifications to the target and FE systems
	- 1.4GeV and 2μA (and even less) should still be available

![[image_20241101-2.png]]
Operation:
- Up to 1.78x1013 injected protons per ring:

![[image_20241101-3.png]]

- Parasitic operaton?
	- Need faster switching magnet between ISO and PS (~200 ms, currently ~1 s
	- New timings to offset ring 3 extraction process
	- Separate septum tank and power converter for BE3.SMH15 (~200k CHF)
	- Dedicated R3 synchronization reference)
	- Inverted flattop seems to work. First 2 GeV, then 1.4 GeV.

![[image_20241101-4.png]]

 - Limitations at 2 GeV not yet known, longitudinal and transverse stability issues are expected (TOF-like is possible from all rings

**ISOLDE IEFC**: https://indico.cern.ch/event/1436724/
- Plot for high intensity
- [ ] Ask sebastian
	- about development of optics optimisation (Lyn Li) for increased yield.
	- Online yield monitoring and publishing 
- Want to remain flexible with energy 1.4-2 GeV
- [x] Mention to Kevin -> Schedule planning depending on time of the year.
- [ ] Contact Simon about latest developments on 3+1 rings

**Resources for High-intensity TOF**:
Old: https://indico.cern.ch/event/1389179/
New: https://indico.cern.ch/event/1452666/
Experiment
- Instantaneous flux = SBR (radioactive samples) -> 850e10 p+/bunch
- Continuous flux (statistics) -> 1e17 p+/day ~2.2e19 p+/year
- Isotope half-lives of hours/days status quo is fine
- Isotope half-lives of seconds/minutes prefer a focused beam delivery, i.e all bunches in a row (220e10 p+/s)
-  BAT TOF: two TOF bunches, 1 BP booster, 2 BP PS
- Shorter pulses with lower intensity (15 ns instead of 28 ns). Useful only for certain experiments.
- Plans: intensity increase
	- Target can take 1.9e17 p/day. Currently 1e17.
	- Ideally increase average (number of cycles/higher duty cycle)
	- increase flux -> challenging for detectors. FTN modification to increase beam size at target.
- Option to do 2 bunches (instead of 1), but at 12 GeV/c instead of 20? In principle 20% gain in neutron yield.

Operations:
- Nominal TOF 850e10, Parasitic TOF 350e10 (with EAST).
- Transverse limitations:
	- Injection: injection bump opti, working point study for space charge.
	- transition crossing: adjusting chromaticity, optimise gamma jump.
	- extraction -> improved since removal of TPS15 (SMH16 vertical extraction is limiting factor)
- Longitudinal:
	- Steep front edge needed.
	- For parasitic: Flux vs bunch length/short front tail: which is more important?
- Transport:
	- The post-LS2 target requires a large beam size which the line was not designed to provide
	- Strong aperture limitations prevented to cleanly deliver the required beam size
	- With strong aperture limitation the precise control of trajectory is critical
	- Initial trajectory established at the start of 2023 but >mm drift over weeks and months
	- Using the deformation of the phase space near a betatron resonance to control the beam phase space and possibly limiting the physical extension of tails

**Resources for North Area, fixed target**
Matt & Richard desiderata and next steps: https://indico.cern.ch/event/1397871/
- What do the other facilities request post-LS3?
- Can we use empty booster rings for ISOLDE?

![[image_20241101-5.png]]

PS to SPS transfer: 

## Notes from Foteini

nTOF:

- PSB:
	- Extraction kicker limiting at 1.7 GeV.
	- Changed working point to move instability beyond 2GeV. 
		- Instability here: https://indico.cern.ch/event/1360706/contributions/5728177/attachments/2793286/4871922/PSB_Instability_CAntuono_MDdays_05Feb.pdf
		- Looking much better this year, transmission up: [https://indico.cern.ch/event/1448006/contributions/6097042/attachments/2913592/5160852/psbMpc2024W39.pdf](https://indico.cern.ch/event/1448006/contributions/6097042/attachments/2913592/5160852/psbMpc2024W39.pdf)
		- [ ] Added to all TOF beams -> Could we have matched optics for new working point? Talk to Matt

![[image_20241107.png]]

## Notes from Alex H:

- [ ] Check with Yann about double-TOF interlock

- High flux period in August:
	- 920 on dedicated.
	- 800-850 on 2 out of 3 EAST and one EAST with 350.
	- Double TOF: 2x700 -> could be increased.
- Beam size interlock in front of target being changed to brightness interlock
- To be checked with RP survey if we can continue with high flux:
	- Instrumentation in the line
	- magnets
- 44 ns bunches is standard. increased activation,
	- But it benefits the beam quality for EAST
	- And benefits second TOF on double TOF.
- 220e10 protons/s, now running at approx. 200e10, close to limit.
	- TOF can now increase the accumulated intensity per experiment.

- Fixed target at PS:
	- With lower intensity and emittance -> it's harder to have a nice splitting bc TFB needs to be pushed harder (possibly keep horizontal emittance constant as function of intensity from PSB)
	- Ask Heiko for input about barrier bucket (4e13 or higher. 2.5 should be better). Beam loading compensation needed to make bucket shape constant.
		- Action: Heiko -> ongoing MDs.
	- 
- No AD for the moment

Double TOF: Risk of sending both TOF at once -> interlock needs to be fixed.

## Notes from Simon

Bottlenecks
- Limit on RMS
	- Over accelerate ISOLDE ok.
	- Otherwise, might inject TOF at 1.7 GeV in PS instead of 2GeV 
- booster extraction
	- early extraction is possible
	- spacing extractions not tests
- destination switching
	- Switching magnet
		- simon will send me email. Required power converter sits between beefy and not beefy
	- Alternative to replace with fast kicker
- Booster beam dynamics
	- To be seen impact on beam quality.
	- tested to over-accelerate ISOLDE -> worked ok on intensity side

Benefits:
Needed synch
- while taking 1.4 GeV
- while both nTOF and ISOLDE in supercycle
- single TOF only.
- Double TOF being studied -> right now interlock problem with sending both TOF at the same time.
	- Possibly 1+2 could be done.
- while ISOLDE takes only 3 rings and not 4 rings (or can take both)

Budget
- EPC would need to look into magnet power converter -> FTE
- RMS current -> FTE
- 




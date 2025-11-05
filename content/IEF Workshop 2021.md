links: [[PS]], [[Sloex]]
tags: #conference #slides 

final slides: https://indico.cern.ch/event/1063281/contributions/4468575/attachments/2360034/4028438/IEF%20WS%20EAST%283%29.pdf

# Schedule

EAST weeks go from 33 (16082021) to 45 (15112021).
EAST_T8: from 23082021 (12 weeks), 91.7 av
EAST_N: from 27092021 (7 weeks), 92.7 av
EAST_T9: from 25102021 (3 weeks), 94 av


# Tune control

![[Pasted image 20211123160703.png]]
![[Pasted image 20211123160727.png]]
![[Pasted image 20211123160740.png]]

# COSE
No correction:

![[Qmeter.png]]

With correction:

![[Pasted image 20211123160817.png]]

## useful logbook links

For (i) you can find the same measurements for PFW MAIN OFF and VAR ON: (a) Q and QP trims [https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3344972](https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3344972), [https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3344917](https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3344917), I iterated again: [https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3344982](https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3344982) (b) ramp settings: [https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3343088](https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3343088) (c) Cycle for RAMP ON, PFW MAIN ON and VAR ON [https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3345339](https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3345339) (d) Generating PFW settings: [https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3344882](https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3344882), [https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3344948](https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3344948)

Cool, I will be around so can help you set up

[8:25 AM](https://mattermost.web.cern.ch/abpcomputing/pl/odqqie7fibdjudups8mdrpibsc)

For (ii) we can try together but I need to upload the correct optics to YASP so we can do the correction: [https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3344882](https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3344882)

# IRRAD Profiles

![[capture_irrad_-_Mozilla_Firefox_2021-09-02T18_19_32_by_cpsop.png]]

# EAST dump

![[capture__2021-08-25T15_07_22_by_cpsop.png]]

Commissioning: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3358441

# Autospill

Auto-spill with high level tune knob: [https://be-op-logbook.web.cern.ch/elogbook-server/GET/showEventInLogbook/3417775](https://mmm.cern.ch/owa/redir.aspx?C=pLHragj_7zKE2_AiKWQ20rKildf7TsX0HSpD1d07N7Ji3VkCdKrZCA..&URL=https%3a%2f%2fbe-op-logbook.web.cern.ch%2felogbook-server%2fGET%2fshowEventInLogbook%2f3417775) .

Auto-spill with QSE:

![[Pasted image 20211118101847.png]]
![[Pasted image 20211118101907.png]]

Auto-spill with PFWs

![[November_12th_2021_17_32_29.png]]
![[capture_Acc_Autospill_2021-11-12T17_31_45_by_cpsop.png]]
![[capture_Acc_Autospill_2021-11-12T16_50_20_by_cpsop.png]]

# Current overshoot

![[Pasted image 20211129184044.png]]

# Spill quality

Did not find any strong component at 250 Hz in the PFWs, but did find 100 Hz:

![[Pasted image 20211123165916.png]]

Did not find any strong component at 250 Hz in the main units:

![[Pasted image 20211123165302.png]]

Sike! It was because of log scale, gotta be very careful:

![[Pasted image 20211123172659.png]]

# Imperfect debunching

Tomoscope #measurement 

![[Time structure at FREV through the EAST spill 1.png]]

# Momentum scaling

We can program ramp functions on the transfer line magnets to compensate for changing momentum that leaves the machine

Eliott's link for trim made by hand: [https://be-op-logbook.web.cern.ch/elogbook-server/GET/showEventInLogbook/3361227](https://be-op-logbook.web.cern.ch/elogbook-server/GET/showEventInLogbook/3361227)

# Beam from booster

Beam characteristics (pre-ls2): https://wikis.cern.ch/display/PSOP/EAST+-+2018 

# Cycle stability

• Revolution frequency excursion had been different on EAST  
	- identified as Btrain setting with wrong value
	
Varying f-rev captures: https://indico.cern.ch/event/1094714/contributions/4604564/attachments/2341412/3991802/PS20211108_PSCoordinationMeeting.pdf

Shots from Oct 25th to Oct 30th:

![[Pasted image 20211206120011.png]]

Shots from Nov 10th to 15th, excluding the channelling shots:

![[Pasted image 20211206120038.png]]

Preceding cycles that produced an outlier:

![[Pasted image 20211206133144.png]]

Comparison of shots that have an EAST cycle before them and those who don't (pink is those who don't, blue those who do):

![[Pasted image 20211206135428.png]]

# Emittance measurements

[https://be-op-logbook.web.cern.ch/elogbook-server/GET/showEventInLogbook/3417028](https://be-op-logbook.web.cern.ch/elogbook-server/GET/showEventInLogbook/3417028)

Injection:

![[capture_Tomogram_-_EAST_T8_21_2021-11-10T23_16_08_by_cpsop.png]]

![[capture_acc-app-wirescanner_2021-11-11T01_53_21_by_cpsop.png]]

![[capture_acc-app-wirescanner_2021-11-11T02_22_15_by_cpsop.png]]

# Primary line

## Questions

- Are all kickers horizontal?
- Why can we assume that the FMHW stays constant as a function of time? Are we modeling the plate as a heat equation?


## Remnant effect
![[withback.jpeg]]

![[withoutback.jpeg]]

## Kick response

With non-linear:

![[F61.PE.SMH57_F61D.png]]

Without non-linear

![[F61.DHZ01_F6D.png]]

Entire matrix:

![[kick_response_t8_cleaned_data_comparison.png16


# Transmitted intensity

https://gitlab.cern.ch/vbaggiol/try-nx-montreux/-/blob/master/README.md

# Faults

aft.cern.ch (CERN network only)
Fault tracker or Statistics
- Only blocking portions
- Search faults, filter
- Filter by destination
- Weekly availability by destination

# BLMs

![[Pasted image 20211129112049.png]]
![[Pasted image 20211129112110.png]]

# Intensity calibration

![[Pasted image 20211202133723.png]]

Reference: https://indico.cern.ch/event/1099820/contributions/4627271/attachments/2351776/4021784/2021-12-01_EA-IRRAD_performance_updated.pdf

![[Pasted image 20211202133802.png]]

# Ions

## B-field scaling
![[mcb_scaling_factor.png]]
![[November_12th_2021_10_26_48.png]]

link: [https://be-op-logbook.web.cern.ch/elogbook-server/GET/showEventInLogbook/3417574](https://be-op-logbook.web.cern.ch/elogbook-server/GET/showEventInLogbook/3417574)

# Current overshoots

## MD 09112021

- Data acquisition on 09112021. Before 1212 a few shots of nominal EAST4 to look at the overshoot.
- Some rubbish until 1257
- shots without the coincidence, because the 8 ns timestamp really reduces the coincidence (even time of flight can affect this).
- A few more shots with nominal settings at 1515
- Shots with power converters: 1546

![[capture_LSA_Applications_Suite__v_15.13.3___2021-11-18T14_30_49_by_paarruti.png]]


# Meeting 09112021

- Show slide with availability and beam performance.
- Performance metrics: spill quality, protons on target, BPM reproducibility at IRRAD, contact presenter and give them one slide.
- Use CERN template


# Links

Matt's slides: https://indico.cern.ch/event/1092618/contributions/4594789/attachments/2340195/3989585/IEFC_MFraser_EastCommissioning.pdf

SWAN: https://swan001.cern.ch/user/paarruti/notebooks/PS/operation/ief_overshoot.ipynb
https://swan002.cern.ch/user/paarruti/notebooks/PS/operation/ief_spill_quality.ipynb
Supercycle composition: https://cernbox.cern.ch/jupyter/eos/user/p/paarruti/PS/operation/SC_composition.ipynb

Indico of IEF: https://indico.cern.ch/event/1063281/

PS meetings:  [ https://indico.cern.ch/event/1099190/](https://mmm.cern.ch/owa/redir.aspx?C=vWpzhqPccdfcNYfOjzjRrpjbPi_y6J59nIb6orq9rS_3FGr7aa_ZCA..&URL=https%3a%2f%2findico.cern.ch%2fevent%2f1099190%2f).

zoom: https://cern.zoom.us/j/68279480977?pwd=NTQ1WnI3YnViOVJtU1NFRVlzS3AyQT09

# Workshop notes

Brennan's summary of important aspects:

![[Pasted image 20211206140559.png]]

## R. Steerenberg

Schedule establishment flow:

![[Pasted image 20211209083825.png]]

How to improve?

- Earlier preliminary decisions (june)
- Consolidated schedule by end of september for oct SPSC meeting
- Approve schedule in Dec research board
- Group activities instead of spreading in parallel
- Schedule in single sheet and more detailed version on ASM


LHC and injectors schedule -> basic supercycle -> calculate production curves -> Establish and agree high level KPIs

Supercycle constraints

- Supercycle structure is determined by SPS
- Primary and secondary lines can impact beam production
- Hardware limitations to pulse/cycle fast enough
- Organisational constraints like respecting schedule

Improve throughput, e.g. adjust SPS flattop, adjust PS flattop for sloex, combine ISOLDE and nTOF beam production in PSB.

Adding an extra level to the supercycle? Spare of a spare, probably need automation.

Conclusion:

![[Pasted image 20211209085400.png]]

QandA

fboattin.to Q: POPS is currently not compatible with cycle proposals for double nTOF? 

Denis: Yes, the cycle has been tested and pulsed.

fboattin.to : In theory this should not work, so the PC software might break at some point if the cycle is pulsed repeatedly.

J.P. Tock: We need to work together with ACE for scheduling.

B. Goddard: How does the 5 injection scheme for LHC impact the inefficiency?

R. : It will make it even worse on the rest of the program?

B. G. : Is it worth it then to do the 5 injections?

R. : It is not happening often but should be taken into account.

E. V. Holzer: Which proposal could we already implement for the beginning of next year?

R. : None is present to be ready at startup or end of 2022.

B. Milujec : Discussions will take place in a mini-workshop

G.P. Di Giovanni: Combining nTOF and ISOLDE in the same PSB cycle will require big studies, as they are extracted at different energies.

G. Kruk: Will making the basic period be 900 ms improve operation instead of 1.2 ms?

B. Goddard: The ideal situation is to get rid off the concept of basic period.

G. Kruk: We could make the basic period much shorter and take several bp even for the shortest cycle.

## F. Pedrosa

- There's no such thing as a standard YETS.
- Several changes since 2016.
- Analysis per machine:
	- LINAC4 minimum duration would be 11 weeks:
		-  32 days for maintenance and 19 days for re-commissioning (Saturdays and Sundays included).
	-  PSB: same analysis as LINAC4. 13 weeks needed with 40 days for maintenance and 23 days for recommissioning.
- PS Ring and T2: 13 weeks (47 days maintenance and 23 days recommissioning)
- SPS: Driver is standard detection systems.
	- 16 weeks needed (54 days maintenance, 33 days recom.)
- Minimum duration + strategy for RUN3 -> optimized YETS.
- Groups must declare known activities asap!
- Detailed planning of teams to respect short intervention periods.
- Bottlenecks and warnings:
![[Pasted image 20211209092628.png]]

Conclusion:
![[Pasted image 20211209092848.png]]

QandA:

M. Brugger: The flowchart is not an actual schedule and it must be built.

D. Nisbet: We could move things around to make everything start at the same time. Let's have a discussion. What would be the process to extend a YETS?

F. : The goal is to already prepare in January. Groups should announce as early as possible if they need more time.

B. Goddard: Is the information for LS3 requested from all the groups?

J. P. : This is out of scope of my mandate and we need an LS3 coordinator.

V. Kain: All of this is driven by hardware constraints, so software is pretty much frozen.

F. : How can we get the software input in an efficient way?

V. Kain: We need to come up with a medium, but it is not easy to quantify.

M. Bernardini: The current effort for coordinating control is done in parallel to the global coordination and afterwards integrated in the global consolidation.

## B. Salvant

Eli and I are taking like 50% of MD requests in PSB and PS (also Matt et. al).

- Bottleneck for SPS is creating new cycles.
- No UA9 requests for 2021-2022
- Too many dedicated MDs: solution?
	- Can some be done during commissioning?
	- Can crab cavities be in during COLDEX run?
	- Move from dedicated to parallel?
	- MD plan does not look fully doable.
- Long parallel SPS MDs:
	- Mainly LIU beam production.
- Should commissioning time for MDs be counted as MD time?
- Are MD procedures needed in the injectors?

QandA:

whofle: Conflicts between dedicated MDs in the SPS and those in other machines like AD. Could we add the AD machine to the scheduling or move to a different day?

Lponce: Since AD cannot get beam when other machines do dedicated MDs it doesn't make sense to us to move to a different day if we won't have beam on Wed. We can try to negotiate with the users.

S. Gilardoni: No requests for UA9 is confirmed, but there could be parasitic tests for hardware.

B. Mikulec: It is that it's impossible to precommission all beams needed for MD.

V. Kain: there's a lot of operational development in the operational beam and try to stay transparent. Certainly some things will have to go in the MD plan scheduling.

M. Fraser: Currently the North Area cannot veto bad shots but it would certainly be of interest.

K. Li: Do we expect the heavy outgassing from the vacuum chamber next to crab cavity?

C. Pasquino: This will be coated and it will be solved.

## A. Huschauer

- PSB 
	- surpasses LIU target intensity
	- Longitudinal emittance for PS space charge mitigation must be achieved.
	- Triple harmonic buckets can be used to decrease the charge density.
	- Reduction of vertical tails coming from resonance by using new multiple power converters.

- PS
	- Remaining difference for LIU performance is transverse emittance by longitudinal blow-up, decrease blow up during the cycle

- PS-SPS transfer can be optimized in terms of longitudinal emittance. Currently tails are shaved in the PS to reduce SPS loses.

- SPS:
	- Vertical instability from fast coupled-bunch.
	- Chroma and tune must be slightly shifted but this gets challenging to fit the beam in the tune diagram.
	- Horizontal instability observed: mitigation techniques to be studied.
	- New automated tools to optimize longitudinal stability.
	- Need to replace regular, manual tools by automated tools. Across machine synergies need to be considered!


Conclusion:
![[Pasted image 20211209104008.png]]

QandA:

whofle: wideband feedback system in the context of the horizontal instability but why can't we use it for the vertical plane?

A. Since we can resolve the vertical instability via optimising the working point we did not find it necessary.

C. Zannini : for horizontal we still need to verify the stability, in the vertical plane we are confident we can modify the working point.

H. Bartosik: Monitoring tools must be improved.

F. Velotti: In other machines we can exploit the great models that we have to feed into optimization framework. It needs to be streamlined.

P. Skowronski: What is the reason for the drift? It would be ideal to identify the cause and apply a local correction.

GP Di Giovanni: Shaving in the PSB is not highly reproducible so we have to be careful.

S Albright: We would probably need to keep multiple cycles if we want highly reproducible intensity-emittance pairs.

## R. Alemany

- Slip-stacking successful:
	- Improve capture losses, optimize transition crossing, improve beam quality.
	- Decision needed if we stick to 50 ns or 75 ns time structure: main driver feasibility for unequal bunch by bunch parameters.
- Oxygen for LHC: run in 2023. Work packages
	- Beam stoppers
	- Interlock access system
	- Integration
	- Oxygen beam induced effects in LINAC3: high-Z materials are efficient for neutron shower reduction.
	- RP recommendations: use high-Z materials, reduce generation of radiation by technical means.
	- De-cabling in LINAC3 should be anticipated to Q1 2022.
	- Share services-resources with other machines to be addressed.
- New ions in the complex
	- Intention to extend ions to run 5.
	- No obvious ways to increase for Pb ions
	- Achievable bunch intensities smaller than the ones initially anticipated.
	- Small working group estimations

![[Pasted image 20211209112849.png]]

- Roadmap proposal:

![[Pasted image 20211209113021.png]]

EAST area, 2 weeks of lead ions per year.
- Take care of CHIMERA, better understanding of BI

QandA

Tom Levens: Any updates on beam instrumentation in LEIR?
R. : BI Fellow was cut that would look into the impact on the electronics. Budget was allocated to install rp monitoring devices. 

Y. Papaphilippou: at some point we must narrow down the ion program scope. We have clear limits on resources and budget.

B. Holzer: are there requests for ions in other lines of east area?

J. Bernhard: ions are not safe for other areas other than t8. This also applies to lower rigidity beams.

R. Scrivens: increase of ions does not linearly scale resources since each of them brings its own challenges. 

fboattin: Some ions require an even lower plateau and it's not really feasible at the moment with the power converters. Perhaps an ecr could be helpful.

## J. Bernhard

#funny : there's a 120 order of magnitude difference between the vacuum energy in field theories and in GR.

The physics we know:

![[Pasted image 20211209115249.png]]

- A broad exploration needed
- At the energy frontier LHC is the flagship.
- In the intensity frontier we have the 400 GeV/c fixed target beam.

- PBC organization

![[Pasted image 20211209115731.png]]

- SHiP is a discovery experiment as it can reconstruct dark matter and other candidates.
- NA62 beam dump exploit the already existing proton dump.
- High intensity leads to higher secondary production like muons. 
- Spill quality is extremely important, specially in the high frequency range.
- AMBER: how did matter emerge? For example the proton radius measurement gives different results depending on the probe used.
- NA61: ions for QCD diagram.
- Gamma factory.
- Tagged neutrino beams
- Test beams.

D. Gamba: Is there a need for more cycles or more intensity per cycle?

J. : The main goal is to increase statistics. I would suggest that more protons per extraction.

R. Jacobsson: Whichever experiment is chosen we will surely want to exploit the full power of the SPS. Are there efforts for interlocks to stop the slow extraction?

V. Kain: There are efforts to install better mechanisms in the transfer lines.

B. Goddard: let's review the priorities on the slow extraction side and establish priorities.

## Y. Dutheil

Initiatives:

- Crystal shadowing: 
	- currently used to shadow the electrostatic septum.
	- Non-local VR, simulations predict further loss reductions.
	- Splitting efficiency in TT20
- LHC fixed target
	- Use crystals to bend halo and use for gas experiment. 
	- Call for larger synergy between LHC and SPS.
- Barrier bucket channelling
	- Fully demonstrated in the PS
	- No dedicated equipment in SPS but potential to exploit 200 MHz cavities.
- Beam instrumentation in TT20
- Intensity limits in CERN complex
- Gamma factory:
	- Photon-ion collider and fast cooling of high energy ion beams.
- cpEDM: study of electric dipole moment

S. Gilardoni: Next year we will discover if crystal tech is sufficiently sound.

B. Goddard: I thought PBC is not supposed to focus on recovering physics and demonstrating LIU. For the octupole folding will we need to collaborate with the experiments?

M. Fraser: For now we will use the transfer line dump.

D. Nisbet: 

## S. Gilardoni

- Isolde has produced 1300 isotopes out of the 3000 discovered and out of the predicted 6000.
- 1.4 GeV into target -> extraction optics -> mass separator
- Proposed roadmap:
	- secure the future of ISOLDE as leader in nuclear physics
	- consolidation needed
	- More capacity needed (too many users!)
	- Staged effort planned to follow budget constraints of CERN.
- Consolidation
	- Enlarge campus and bring a new hall (EPIC).
- Operability
	- Parallel operation of two front-ends
	- New target generation: nano-material based targets.
- Fire-induced radiological release risks:
	- Smoke and fire dampers, ventilation, systems, HW relocation
	- Funding needed!
- High priority consolidation:
	- Beam dump renovation
	- Front-end replacement
	- Laser regular replacement.

Conclusion

![[Pasted image 20211209131647.png]]

QandA

B. Goddard: Are the beam dump and the 2GeV proposal a package? Is the timeline of 2023 not too late?

S. : The dump is necessary for the physics program. For the dump it is enough, for the line I do not know.




# Feedback

## Alex H.

slide 6: TOF fast extracted at 20 GeV

slide 7, on the momentum change that is not compensated: I think the situation here is different between different elements. In the ring some of the elements follow (or could follow, QSE and XSE), some are manually programmed to follow (PFW, but then there are corrections needed on top to keep tune constant for example) and then there are transfer line elements for which, as you say, not even logicals are available and cannot be scaled at all. Maybe you can mention that there are different approaches throughout the beam production

slide 9: POPS scales with momentum, it’s just that the B is the highest parameter. Agreed for PFW. 

slide 14: thanks for the explicit feature request, excellent!

slide 16: in the past there was an air quadrupole dedicated to ripple correction (p. 103 [https://cds.cern.ch/record/1359959/files/cern-2011-004.pdf](https://mmm.cern.ch/owa/redir.aspx?C=eILxiMj9ewOiW1I5GVIe8XszXSIpZpq7dtQmQR2l8xQB6072srjZCA..&URL=https%3a%2f%2fcds.cern.ch%2frecord%2f1359959%2ffiles%2fcern-2011-004.pdf)), if really required by the experiments we could think of something similar (as I think the LEQ will be too slow, but to be confirmed)

slide 23, 4th bullet point: I’d add: to improve operability of the line

## F. Ravotti:

1.  Slide 6 : 60e10 I would add the unit “p/spill” “pps” or “ppt”
2.  Slide 10: did I get it right that the “envelope width” (right y-axis of the right plots) is basically the longitudinal profile of our spill (e.g. what I also measure with the BPM in T8) ? if this is the case, I have the feeling that these plots are much “nicer” (even before the fix) that what I typically record with the BPM. It seems to me that the BPM measurements reproduce only the first 200-300ms resulting in a much more “picked” spill profile and I kind of loose (or not receive?) the remnant beam. Not for the workshop but, if you send me the time frames in which you sampled the 10k shots I can provide you with the corresponding BPM data for comparison – I think it would be nice to compare what you measure in the PS ring with what I measure down T8 [of course, if I got it right and we speak about the same thing 😉]
3.  Slide 17: I agree with Ruben’s comment and refer to IRRAD as the location chosen (providing more flexibility for performing these measurements)
4.  Slide 18: in the second part of the slide you could also refer to/mention (orally) that these points were also brought forward (as requests) in the talk of Blerina … actually on Tuesday just before yours … 😉
5.  Slide 20: in the reference, I would put an “and” such as << … Meeting and EDMS …. >> otherwise it seems a unique reference while the EABI-WG is the reference for the IRRAD BPM while the EDMS document is for the BLMs. About the IRRAD BPM, I would mention in the first bullet (or say it orally) that this is initially born as an “experimental” device for IRRAD:
    
    1.  Currently not implemented in OP control system (experiment device).
    

About the second bullet, from further discussions with had end of last week it seems that BE/CSS can give us a method to publish the BPM data in NXCAL directly from our acquisition server. This is seen as a better and reliable solution for the long term that what was proposed initially making a non-standard/supported UCAP device. Of course all of this to be implemented in the YETS and tested beginning of 2022.

6.  Slide 21, Transmission in TL: I would add a bullet about the new/upgraded beam instrumentation of T8 after the LS2:
    
    1.  Make profit of some of the new BI installed on T8 during LS2 [or something similar …]
    2.  << IRRAD XSECs … foils (fast/slow extraction) >> [the black points on the plot refer to the Al-foils exposed during the fast extraction]
    
7.  Slide 23, conclusions, bullet before the last: in my opinion, this statement for T8 would be better formulated saying that the T8 instrumentation does not need to be necessarily further upgraded (maybe this is the case for the common upstream/PS extraction parts) but properly commissioned and put in operation for BE-OP but also for the IRRAD/CHARM operation.

## Bettina Mikulec

- Slide 15: Courtesy of V. Kain and Denis (SPS OP) —> Courtesy of V. Kain and D. Cotte - to be consistent with names; also I would remove the brackets, as Denis is PS OP…

- Slide 19: from from —> remove one ‘from’

For the instrumentation upgrade request you could refer to the talk of Federico Roncarolo in session 3 - he will address this.

## Marc Delrieux

- Slides 10, 11 : right, but (unless I misunderstood something) this only  explains variations on the 2nd EAST cycle in an EAST-EAST sequence. It doesn’t explain the difference in extraction efficiency in sequences like, for instance, 26 GeV cycle – EAST VS BASICALLY ANYTHING ELSE - EAST (the tune seems to differ depending on the preceding functions of the PFW/W8L and I think this is still not fully understood/measured/compensated)

- slide 15  :  QSE  = **2** quads (one in SS29, the other in 87)

- slide 17 : if in kHz, then T_rev should be frev

- slide 21 : it seems that you mean we don’t use SEH23, which we do. Its position was not optimized (indeed due to mechanical issues), but we use it for protons (indeed, we don’t use it for ions since it strips them)

## Ruben Garcia

slide 17: though our diode was indeed placed in IRRAD (which turned out to be a very good location for it!) I would rather mention that the synergy is with the R2E project (i.e. we should more correctly refer to it as “R2E diode”), as the development, calibration and execution of the tests came from R2E students and fellows.
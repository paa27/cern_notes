links:
tags:


- [x] #task Ask Wesley to fill out the slow extraction for ions 🔼 📅 2024-01-17 ✅ 2024-01-18
- [x] #task Register for slow-extraction workshop 📅 2023-11-9 ⏫ ✅ 2023-11-08
- [x] #task Pay bills and get accommodation for WS ⏫ 📅 2023-11-22 ✅ 2023-11-16
- [x] #task Send Florian the SPS slow extraction sheet 🔼 📅 2024-01-29 ✅ 2024-01-25
- [x] #task Prepare slides for SX workshop 🔼 📅 2024-02-09 ✅ 2024-02-10
- [x] #task Submit abstracts for SX workshop 🔽 📅 2024-01-29 ✅ 2024-01-29
- [x] #task Answer Bhawin about xsuite model 🔼 📅 2024-03-10 ✅ 2024-03-04
- [x] #task Answer Kevin about BNL visit 🔼 📅 2024-03-10 ✅ 2024-03-04


link: https://indico.gsi.de/event/18184/

# Presentation 1: RF techniques for bunched/pulsed slow extractions from synchrotrons

20 minutes including questions (Wednesday 15:20h)

Motivation:
- Exotic beam requests with something in common: tailoring time structure
- RF techniques: can influence very fast structure (less than one turn), slower structure also, by dynamically changing their settings, i.e. voltage and frequency program
- Digital control systems, powerful simulation tools and good instrumentation give us a good mix to explore them.

Request 1: long spill (~1s) with 5ns nano-second time structure for SHiP
- Explain time of flight motivation
- Explain that this is an alternative mode to the debunched one

Method: EBC
- Pretty much compatible out of the box with COSE
- Mode of operation: arrive at flattop... EBC on or off?
- Compared to conventional bunching: small voltages can be used -> less lossy, bunch length independent from longitudinal emittance, some spill quality improvement (our harmonic is too high to get improvements in bunched mode)...


Results:
- Show 1D scan in phase space
- Show 1D scan in sigma
- Show final candidate

Challenges:
- Reduction in extracted intensity
- Possible mitigations

Request 2: Short spills (~10-100 ms), potentially with multiple pulses
- ENUBET, FLASH, CHIMERA/HEARTS
- For ENUBET, mention Michelangelo's work on ramping the quads

Method: RF phase displacement
- Reference ISR and the ideas in the PIMMS
- Turn the limitation on its head
- Show gif/3 stages

Tests:
- Test-bed in PS: machine availability, possible irradiation tests for ENUBET and CHIMERA
- Mode of operation: voltage and frequency programs
- Show single burst, multi-burst
- Show comparison between meas and sim.

Challenges:
- Burst shape: potentially would like rectangular -> tailor sweep?
- Extracted intensity -> difficult to get the whole beam out, some particles will cross to the other side of resonance
- Energy changes: no way to do them quickly
- Indeed it makes sense why RFKO is used a lot in this regime... For our machines, the power achievable with the RF systems is much greater (but many studies on RFKO! See Eliott)

Conclusion:



# Presentation 2: RF techniques for spill ripple improvement

20 minutes including questions (Monday 17h)

Motivation:
 - Improvement of SPS slow extracted spill quality
 - Show degradation in 2022 and briefly explain power converter investigations

Introduction:
- EBC: short history
- EBC: gif

Modelling:
- Follow from Michelangelo's work
- Extend to 4D -> reference past icfa and ifast-rex

Tests:
- From PS to SPS
- Sanity check: speed-up in the machine (could not pick up bunching though...)
- Ripple suppression results

Towards operation:
- Which RF system to use?
- Effects on extracted intensity
- Effects on losses, especially with silicon crystal installed

Final solution: large-offset EB
- Had already been observed empirically at MedAustron
- Similar idea to conventionally bunched beams
- Little perturbation on losses, extracted intensity and even longitudinal structure!
- Long-term -> we reach KPI

Conclusion:


# Meetings

- [x] #task Follow up SX WS ⏫ 📅 2024-02-21 ✅ 2024-02-16
	- Elli -> TU Wien
	- Cristopher -> Fellow, Map concatenation with ML
	- Elena -> NIMMS
	- Gianni -> Autodiff, electrostatic elements
	- Kevin -> PhD thesis, automation/ML/DigitalTwin

- [x] #task remind Matt of visit to BNL ⏫ 📅 2024-03-19 ✅ 2024-03-19
- [x] #task Submit travel request for June 24th 🔼 📅 2024-03-29 ✅ 2024-04-04

## Chat with Gianni

- Need to be compatible with combining electrostatic and magnetic elements
- Single pass
- Show him what I have so far

![[image_20240424-1.png]]

## Chat with Kevin

**Initial draft from me:**

During the Slow-Extraction Workshop I had a chat with Kevin Brown from BNL about possible collaborations. I just received an email with an invite to give a seminar in BNL and spend a few days there visiting their facilities, meeting their team and sitting in for an MD to see how they operate their machines. 

The idea would be to go while their irradiation facility for NASA is still running (late June/early July). I think it's a good chance to present our R&D and get a feeling of possibilities for collaboration (especially for the upcoming long shutdown). I see many synergies for the R2E ion programme for the East Area, as well as for Matthias' PhD on machine learning for non-linear beam manipulations. Kevin is leading both the ion programme and the machine learning initiatives for BNL.

As a nice addition, I have sent a couple emails to my mentors from my undergrad university (1h train ride from BNL) and they are keen to catch up. It's probably a stretch, but they could have some motivated undergrad/grad students who would like to join CERN in the near future. In any case, if I end up going, I might take a couple days off and say hi to them.

**Feedback from Matt** : use a bullet list, focus on ion WG

I met with Kevin Brown from BNL in the Slow Extraction Workshop and had a few interesting discussions. I just received an email from him inviting me to BNL this summer. The plan would be to: 

- Give a seminar about the status and progress of slow extraction R&D at CERN.
- Gather information for CERN's Future Ions Working Group by profiting from BNL expertise on ion operation.
- Visit BNL's facilities (irradiation facility for NASA, ion source, etc.) and discuss their upgrade plans for new facility (HEET).
- Meet with their team doing beam-dynamics simulation work.
- Sit in for some beam tests with ions to see how they operate the complex.
- Discuss possible collaborations, especially for beam time during LS3.

Let me know what you think. 
Cheers,
Pablo



-----------

Reasons for visit to BNL:
- Negotiate beam time for long shutdown, especially for non-linear beam manipulations (negotiations in parallel with MedAustron, but more constrained. e.g. no octupoles)

![[image_20240304-1.png|400]]

- understand possible collaboration points for irradiation facility, especially as discussions start to increase the ion program at CERN, possible slow extraction from LEIR, etc.
![[image_20240304-2.png]]

- get in touch with students, postdocs -> possible future recruitment at cern

Mixed beams/mixed field. Possible synergies with medical:

![[image_20240304-3.png]]

Kevin's proposal:
1. Some tours of NSRL, MCR, other areas = although we’ll be running.
2. Meetings with folks doing simulations work (including Lucy, who you haven’t met)
3. Hopefully you can sit in during some beam experiments. Too far in the future to know what can be planned at this point.
4. Seminar
5. Anything else that interests you.


## Chat with Elena

- Give presentation with focus on phase displacement
- Can I run a quick scan with reasonable NIMMS parameters?
- Mention RFKO R&D in PS

## Chat with Cristopher

Lab supervisor: Ilya Agapov
Uni supervisor: Wolfgang Hillert

- To finish PhD around the end of 2025
- Worried that he cannot get fellowship because he is from Mexico
- Would have to move to Switzerland with wife
- Excited to work on 
	- non-linear beam dynamics
	- crystal extraction
	- multi-turn `tracking` using ML (i.e. map initial conditions to extracted separatrix)
	- Beam halo manipulations with crystals: i.e. use in light sources to push beam back into the core.

Proposals discussed with Matt:
- FCCee
- Crystal slow extraction
- Stochastic RF noise extraction
- Transverse noise extraction

Details from R2E-CHIMERA

We have a position in ABT working together with the OP and R2E teams to get the HEARTS facility operational. He would help us do that but also have the freedom to do SX R&D in the PS with RFKO as a focus and other ideas to develop another beam line in the East Area or slow extract from LEIR.  
  
The first year(s) would be focussed on data taking / operational follow-up whilst we have beam before LS3, afterwards we can design the LEIR slow extraction system / East Area line.


### 20240314, confirmation with R2E

- Start date around ~Feb 2025?
- Pass by for a couple days in November/December to see how the facility is operated
- Apply to the April/May board.


### 20240308, proposal of research fellow

Actions: 
-  [x] Send Cristopher the master schedule, including the dates for the long shutdown.

For Chiara and Matt: 
- Cristopher has expertise in lepton physics: injection/extraction FCCe?
- Can a person start a research fellowship without PhD?
- Cristopher will ask supervisor if he can squeeze in PhD by the end of the year.
- Learn if we could get funding for Cristopher through SHiP
- Ideal start date for him would be July 2025

## Chat with Elli about sloex projects

[[MedAustron, TU Wien collaboration]]


 

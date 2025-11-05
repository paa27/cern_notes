
"Accounting of protons and ions"

# TODO

- [x] #task Follow up SOX 🔼 📅 2025-08-08 ✅ 2025-08-18

- [x] #task Schedule second meeting for SOX 🔼 📅 2024-10-18 ✅ 2024-10-14
- [x] #task Follow up pSAC + SOX tasks ⏫ 📅 2024-11-15 ✅ 2025-04-11

- [x] Action (Tirsi): How much intensity do we need to accelerate in SHiP cycle to really help injector complex?
- [x] Action (Pablo): ask Matt about the gain of interleaving ions
- [x] Action (Tirsi): Ask Reyes and Gianluigi about parallel ion and proton run
- [x] Action (Pablo): Ask Dipanwita about rate limits in T6
- [x] Action: Pablo. Is it accepted that SFTPRO will get less POT than 1.2e19.
- [x] Action: Alex. Create CodiMD to keep track of everything.
- [x] Action: Pablo. Add crystal investigations.
- [x] Action: Matt. temporal splitting of spill -> bump beam.
	- Bumpers can be changed quickly (~100-200 ms)
	- Optics much slower to change (~800 ms) -> tested by Matt without beam, one quad was not following correctly. Everything else OK
	- If nice option is found, we should re-discuss with EPC.
- [ ] Can we accelerate the beams together SHIP and SFTPRO and then slow extract? Accounting for 1 s waste.
- [ ] Splitting with bumper in time between SHIP and main user.
- [ ] Can we first extract the part with RF structure to a user who doesn't care and the second part to SHiP?
- [x] What are the flux limitations coming from the intercepting devices? Dipanwita says that they could not take twice the flux.
- [x] Can we stretch the momentum distribution beyond pm 1 bucket height?
- [x] Can we use crystal to set up parasitic splitting?
- Action: Follow up with Tirsi
- Action: follow up with EATM
- [x] Action (Tirsi): What is the ZEROs deficit in the PS when we increase ship intensity?
- [x] Action (Tirsi): mention the number of spills SFTPRO would gain if SHIP runs at higher intensity.
- [x] Action (Pablo + Dipanwita): schedule meeting with NA62 + AMBER + SHiP
	- Standard figure of merit for fast spill quality (RF structure)
	- Standard framework to log quantities and make them accessible through japc.
	- standard framework to request access to heavier data.
	- Consequences of a given ripple type: amount of downtime, can we afford an outlier once in a while?
- [x] Action (Alex): meet with Reyes and understand the request of parallel ions (bump around absorber block)
- [x] Action (Tirsi): if one keeps total SHIP total time constant and total POT constant, by how much must the flattop ppp have to increase for a given increase in flattop length?
	- Would the RMS current in the North Area be OK? Thomas Zickler

# Refactor SOX



# Feedback from IEFC on SOX

- [x] Follow up the current status of beam loss in North Area and the necessary improvements for the future -> to be followed up in the SLAWG.
- [x] Conclude with specific follow ups, no need to mention specific group or forum
- [x] Set up a small example of how to follow up on DIP for a specific KPI

Mandate:
- _Documentation of present and future experimental spill requirements, proton-flux and spill quality bottlenecks for North and East area users, taking into account possible PBC studies;_
- _Development of common terminology between the ATS technical groups and the EP users/experiments to characterize the spill by defining figures of merit with an agreed and relevant set of common Key Performance Indicators applicable for future needs;_
- Study and propose options to optimise beam delivery to the North Area with the aim to maximise its exploitation following the consolidation and taking into account BDF/SHiP operation

Editorial comments:
- [x] Several instances of “Fig:X” are present — minor, but worth correcting as this is an official document. -> could not find any.
- [x] On page 3, consider clarifying the scope by referencing Run 4 directly, e.g.:  
    _“In view of the necessity to deliver the required beam quality in the upcoming Run 4, the Spill Quality and...”_
- [ ] Table 3 overflows slightly — minor comment but maybe you want to correct.  
- [ ] Figure 6 appears may be unnecessary - you can just mention the relevant frequencies.  -> OK, should probably clean up this section.
- [x] Section 2.6: Update regarding the Water Cherenkov experiment — it is already completed.
- [ ] Section 3.3: The stated limit of 16×10¹³ seems sort-of arbitrary throughout the document. If this is based on STI feedback, please clarify and reference any document (even if still in preparation) -> OK

Technical clarifications:
- [ ] Pages 9–10: Please check the coherence of quoted limits with those in the bSAC document — they currently appear inconsistent (possibly because the first document refers to the primary intensities this one for the secondary?)  
- [ ] Would it be possible to include a summary table of BIDs limits across the injector complex? This is partially done for the EA but would be useful in full --> We understand a document is being prepared ?  
- [ ] p.11: The formulas/logic used to define “instantaneous rate” are unclear. Clarify how and by whom these are used (SPS operators? Experiments? Users?). Also, is this going to be a clear KPI ?
- [ ] General: We miss the KPIs, to us the table rather summarizes parameters but we would like to focus more on KPIs ?  
- [ ] Table 5: Please clarify if this includes upgrade assumptions. The conclusion that everything is limited by the target (150 units) links back to bSAC discussions with SY/STI. Also you claim at another point that the intensity is 1.6e13 protons. This is inconsistent with the 150 units mentioned in a different table.. Again, please clarify.  
- [ ] Clearly write up protons (and not units, or both). In some tables this is not clear.  
- [ ] MuonE request to 250 units — We understand that this -essentially- constitutes a limitation on running time (i.e, they can run longer). Please explicitly mention.  
- [x] “Beam loss during extraction and splitting have been ignored” — is this assumption reasonable and justified? We feel that this possibly should not be the case, but we would like the document checkers (use the same as bSAC) to confirm this.

Content scope and coverage:
- [ ] The report seems to exceed the intended mandate in some areas, e.g. the general discussion on higher intensities.  
- [ ] Emphasize clearly how the follow-up and coordination for the remaining open issues will be structured and communicated to contributors.

Spill requirements
- [ ] The section titled _“Spill Requirements”_ outlines issues but lacks a summary table of actual experimental KPIs, which was specifically requested.
- [ ] We felt that the **conclusion** on spill quality requirements is missing. Consider summarizing:
    - Required flatness
    - Noise amplitude limits / spike tolerances
    - Spill-length ranges
    - What constitutes "unacceptable conditions"
- [ ] KPI definitions for spill quality remain - in our opinion - very vague. Is there a collective framework for measurement, data analysis, and publication? (See discussion around Fig. 10 and Section 3.1.)

North and East Area
- [ ] For EAST: A more detailed analysis is encouraged. Even though current proton requests are vague, for example HEARTS has specific ion demands (intensity, spill quality, energy, etc.). Will this remain unchanged?
- [ ] Some of the mandated questions remain open (e.g. beam transport optimisation to NA).
- [ ] It's unclear whether Table 4 requirements apply to Run 4 — please specify.

Process and coordination
- [ ] It is important to clarify if the current limits (e.g. STI on BID) are referenced, and whether the SLAWG could be asked to provide a progress update — particularly since experiments are reportedly cutting ~200–500 ms of spill due to quality issues.
- [ ] Consider referring to or summarizing any SLAWG progress or relevant initiatives addressing spill quality challenges.

Chat with Dipanwita
- [ ] Reference losses section in limit diagram computation.
- [ ] Follow up on the need of veto at the beginning of the spill.
- [ ] Rewrite the part about slow debunching at the beginning of the spill.
- [ ] Spill metric should be less than a factor 2 than requested rate.
- [ ] Rewrite the procedure to create DIP device, since EA only plays a supporting role.

My feedback:
- Should we move the North Area BIDs info to the "intensity limitations" section?
- Should we combine spill requirements with experimental feedback? In my opinion, we can move all the experimental feedback details to the appendix,
- Replace "Summary of intensity limitations" with "Limitation diagrams for North Area"
- 

# SOX Report

- [x] #task Fill in SOX report with DIP device, table of user requirements & KPIs, and promising options to investigate for proton-sharing in the North Area 🔼 📅 2024-12-20 ✅ 2025-02-05

TODO:
- Rui: a few words on BIDs.
- Dipanwita: factor in feedback from experiments.
- Dipanwita: clean up intro: add figures, references.
- Pablo: clean up studies: add figures, references.
- Tirsi: work in reference to bSAC document.

- Action: create placeholders for reports, ATS note (Dipanwita)
- Action: Rui's feedback 

General: shorten document length??

# Resources

Hi-ECN3 TDR: https://www.overleaf.com/project/66f18516de30f0e3b60d68f2
CodiMD with materials: **[https://codimd.web.cern.ch/5QRPynpuSxK8QJPSCcsC4Q](https://codimd.web.cern.ch/5QRPynpuSxK8QJPSCcsC4Q)**


## input from AMBER

2025: 10^7 muons per spill -> units on target?
2029: 10^9 negative hadrons -> units on taget?

- Going from triggered to free-running DAQ
	- What is the timeline? Being deployed already
	- Coming in several steps.
- Position stability, FFT, dead time, all recorded.
- Beam position jumps in what time scale?
- Position stability in the beam line -> could be put on feed-forward?
- Veto percentage as kpi for high freq?
- Is it useful to have the profile upstream of AMBER?
- 10% intensity fluctuations -> spill to spill
- Beam position could be feedforwarded

- useful spill? Not that importart.
- delayed coincidence? at several timescales.
- Effective spill length -> portion of spill with variation less than 10 pct.
- FFT up to 4 GHz possible.
- Position on the fibres and slope in position.
- Mean of dead-times veto.

## input from NA64

NA64:
- Can convert these numbers to intensity on primary?
- Time-scale of intensity fluctuations -> around 10% spill-to-spill acceptable. Analysis removes pm 20%
- Spike not analysed online -> veto count implemented
- pile-up reduction also?
- Details for spill quality only offline.

could not reach 2e7 electrons

- DAQ standby time: 96 s
- Delayed coincidence or some other measure of spill variation.
- PMT stabilitations 300 ms

## input from SHiP

SOX - SHiP notes

- Commissioning:
    
    - No sweep, muon shield off, low intensity for alignment: need to check limits on target
    - SPS can go down to about ~ 5e11 ppp
    - No requirement on spill quality or beam size: no requirement on spill length (can be longer) to reduce occupancy in detector
    
- Beam size = 8 mm with 16 mm as option (but probably not preferable for neutrino physics programme)
    
- Beam angle:
    
    - Detector acceptance is +-40 mrad (most modes are flat in angle, some modes are more sensitive and will need to stay as well aligned the detector acceptance as possible )
    - < 1 mrad (any larger than this and over the 100 m drift distance we will miss the target!)
    
- If measured, the position should drift < cm
    
- Energy ramp is not an issue for rep +-0.1%
    
- Spiral caused by DP/P and P42 dipoles not ramping before LS4
    
- Beam position monitoring:
    
    - Logged as function in time
    - As close as target a possible reduce effect of (i) angle causing position shift on target (ii) secondaries produced in device
    
- Dedicated data acquisition needed for SHiP:
    
    - Intensity, beam position and rate sent straight to SHiP
    
- Spill quality:
    
    - 4e13 p, 1 second, as flat as possible to improve background rejection via cuts in time
    - SHiP is not sensitive to spikes: only regarding background rejection: we want to minimise chance of being unable to reject background events
    - We should be able to provide 200 MHz component
    
- Absolute intensity 5% for neutrino physics to normalise production cross-sections
    
- Fast spill rate normalised by the absolute intensity measurement
    
- FS to be drafted down by SHiP together with SY-BI:
    
    - Histograming of data (not FFT)
    - Resolution (smallest time binning)

## MUonE

- MUonE limited by the target intensity limit and not by rate.
# Studies

## UCAP device for spill quality

- [x] #task Build UCAP device for spill quality in the SPS 🔼 📅 2025-03-06 ✅ 2025-02-27

- DIP Browser in CCM
- [NA62 dip2rda](https://gitlab.cern.ch/acc-co/cmw/cmw-gateway/-/blob/develop/cmw-gateway-server/config/cmw-dip2rda-services/config.yaml?ref_type=heads)
- Construct UCAP converter to gather all metrics and standarise
- rda-subscribe DIP.NA62.BBQ/Acquisition

## Interleaved ions and protons

 Proposal to from NA60+ to operate ions in parallel to protons: need to check if this has been ruled out on safety grounds. If not ruled out, pSAC could show impact on length of proton run for SHiP if ions added in parallel (surely would reduce length of dedicated ion run)

What would be the impact on proton run?
- Scenario 1: 4 weeks dedicated NA60+, 4 weeks dedicated for NA61 in run 4.
- Scenario 2: 4 weeks dedicated NA60+, 4 weeks in parallel during run.

No difference on PoT because deGauss cycle only takes 3% of supercycle.

## Multi-user protons

- What are the limitations from the current targets? What would be the necessary upgrade to benefit from spatial splitting?
- 


Ideas: 

Multi-user (with ENC3) NA cycles: increase intenisty and change cycle destination on the flat top, options include:

      a. Split HI ECN3 beam on the SHiP cycle to a parasitic user in T6 with crystal shadowing at S1.

      b. Share HI ECN3 beam by first extracting to SHiP, before stopping extraction and:

              (i) changing bump to deliver dedicated beam to T6

              (ii) changing bump and optics to delver shared split beam to all targets T2, T4, T6

     c. Variable spill lengths possible with the above



## Higher intensity SHiP

- How many protons do we need to accelerate for SHiP to really help the injector complex? 5e13, 6e13?
	- This input can be then passed to STI for target design. The limitation will be on the dilution system.
- 

# Mandate SOX

“SOX” (Spill Optimisation for eXperiments) Action follow-up (Pablo and Dipanwita)

Context (general)

With a new dedicated experimental user (SHiP) joining the SPS North Area, a coherent strategy is needed to deliver the desired flux and quality to the different CERN facilities, of both protons and ions. A time-limited effort is needed to understand the proton sharing across the complex, the beam performance limits currently being investigated by the IPP, efficient operation and the different needs, constraints and limitations.

On this latter point, the intensity and spill quality requests and capabilities of current and future experiments and test-beam users need to be defined, with existing beam delivery limits. Improvement and R&D needs should be identified.

Action:

· Investigate and document the SX spill quality, intensity and spill length requirements of North and East Area test-beam and experimental users;

· Propose measures necessary to optimise the beam transport and beam delivery, including future R&D options for the accelerators and experimental areas to overcome limits.

The expected deliverables are:

· Documentation of present and future experimental spill requirements, proton-flux and spill quality bottlenecks for North and East area users, taking into account possible PBC studies;

· Development of common terminology between the ATS technical groups and the EP users/experiments to characterize the spill by defining figures of merit with an agreed and relevant set of common Key Performance Indicators applicable for future needs;

· Study and propose options to optimise beam delivery to the North Area with the aim to maximise its exploitation following the consolidation and taking into account BDF/SHiP operation;

This charge is mandated by the IEFC. The work will be done in collaboration with the EATM and the Action for study of the proton sharing across the complex (see below). The work is expected to be concluded by end of 2024. It is proposed that this Action initally be followed up by SLAWG, and then the preliminary conclusions discussed in the IPP, before summarising the results at the IEFC.


# Mandate pSAC

---------

“pSAC” (proton Sharing Across Complex) Action follow-up (Hannes, Alexander and Tirsi)

Context (general)

With a new dedicated experimental user (SHiP) joining the SPS North Area, a coherent strategy is needed to deliver the desired flux and quality to the different CERN facilities, of both protons and ions. A time-limited effort is needed to understand the proton sharing across the complex, the beam performance limits currently being investigated by the IPP, efficient operation and the different needs, constraints and limitations.

On the first point, the separate requests or targets for instantaneous and integrated flux for all facilities need to be defined following the overall strategy of the organisation in the short, mid and longer term, and the proton sharing scenarios to be accordingly adapted. The input on spill length and intensity from the SOX Action as well as the performance reach of the various machines will be needed as input. The results will help define the operational scenarios for the future, as well as defining the priorities for improvement to the beam performance and to the operational model.

Action:

· Study, analyse and document the different scenarios for proton sharing across the complex;

· Develop models to quantify the effects of different improvement options in overcoming any limits, and to propose measures to mitigate any bottlenecks.

The expected deliverables are:

· Provide a document summarizing the breakdown of Run4 P.o.T. needs for different facilities, including spill length and intensity targets over appropriate time windows (e.g. single spill, daily, weekly, annual);

· Develop and document various models, which include operational limitations such as maximum RMS power envelopes, super-cycle composition and overheads of change-over times;

· Investigate and document the necessary trade-offs for the beam delivery to different facilities and identification of specific limitations and (if available) associated mitigations measures;

This charge is mandated by the IEFC. The progress should be reported at the IPP, with the final conclusions presented to IEFC. The work is expected to be concluded by end 2024.


# Meetings

- [x] #task Follow up from SOX users meeting ⏫ 📅 2024-11-07 ✅ 2024-11-04

- Status of fast acquisition?
- Can you estimate the cross-section of the quartz bar given the length of the bar?
	- Action: can we have have the interaction cross-section with quartz.
	- Action: will halo have the same time structure as core

- NA62
	- How long to recover from DAQ trip?
	- Not ideal to have a sharp dip at the end of the spill.
	- Action: How do we quantify the initial and final bump?
	- Action: Is there a live metric we could have on 200, 800 MHz?

Actions:
- SHIP preliminary specs, ask Richard.
- Circulate CodiMD to Roberto and rest of the users.## 20250121

Tirsi's presentation in Chamonix 2025: https://cernbox.cern.ch/s/R469g4fO2nD4DMA

## 20250218, Hi-ECN3 TDR on Proton Sharing



## 20241129

- Action (Dipanwita): simplify table to POT and rate per target.
- 

## 20241106

- create pSAC document
- feedback from experiments
- 

## 20241001

- RF structure very present during first 500-1000 ms
- Experiment rates in MHz?
- Count coincidences exposed by experiments to NXCALS?
- Test case: RFKO for spill quality

- Action (Tirsi): What is the ZEROs deficit in the PS when we increase ship intensity?
- Action (Tirsi): mention the number of spills SFTPRO would gain if SHIP runs at higher intensity.
- Action: schedule meeting with NA62 + AMBER
- Action (Alex): can we bump around absorber for ions?
- IPP: discussion on future target technologies coming -> could justify higher flux over 1.2 seconds.
	- The key problem is the repetitive hitting.

- [x] #task Check with Markus, Dipanwita on mandate ⏫ 📅 2024-01-22 ✅ 2024-01-29
- [x] #task Check with Kevin Li if someone from OP can join SOX ⏫ 📅 2024-02-15 ✅ 2024-02-09

## 20240808, Dipanwita EATM

- I will give a presentation at the EATM. 
	- Get some feedback on relevant metrics that the use on the spill.



## 20240118, Chat with Dipanwita about mandate


- [x] Action: modify mandate
- [x] Action: Send to IEFC, Bren, Rhodri
- [x] Action: Send presentation about KPIs 
- 

- Discuss KPI parameters collected by BE. Iterate with experiments. First discussion here: https://indico.cern.ch/event/1350253/contributions/5694283/attachments/2761124/4808325/KPI-v2.pdf
- Bring NA62 in for the first meeting


## 20240116, Chat with Matt corridor

Barbara had forgotten about the wg already. 
The best way to go about it is to have a framework within the IPP for proton sharing in general, which then connects to the experiment spills through are working group.

Tirsi would be a good contact person for the ECN3 proton sharing, since he has done simulations of the different scenarios

- [x] #task check if the SOX working group was endorsed by the IFC. If not, contact the IFC/Bren to ask about it ⏫ 📅 2024-01-16 ✅ 2024-02-19
- [x] #task contact Hannes Bartosik with Tirsi to see if Tirsi could be the contact person for proton sharing in the context of ECN3 ⏫ 📅 2024-01-19 ✅ 2024-01-19

## 20230919, Chat with Matt for mandate

CodiMD: [https://codimd.web.cern.ch/ZA8izH01TKGXON8qOlXwjQ](https://codimd.web.cern.ch/ZA8izH01TKGXON8qOlXwjQ)

- [x] #task Prepare WG mandate ⏫ 📅 2023-09-26 ✅ 2023-09-22
	- [ ] Read a few other mandates and make the bullet points politically correct
	- [ ] Find out how will be responsible on BE and EP
	- [ ] Contact NA62 to do a mini-version of what we would like from all experiments
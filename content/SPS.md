tags: #machine 
Links: [[Spill]], [[Sloex]]

# Parameters

Length: 6911.5 m
$\gamma_{tr}$ = 23.26
Septum displacement:  20 mm
$\beta_x$ at septum:  81 m
$\alpha_x$ at septum: 2.04
Septum thickness (/effective): 500 um
Septum anode to cathode: 20 mm
Septum length: 16 m
Normalised sextupole strength: 169.3 $m^{-1/2}$
Extraction energy: 400 GeV
Intensity: 4e13 protons
$\epsilon_{x, N}$ = 8 mm.mrad
$\epsilon_{y, N}$ = 5 mm.mrad
Spiral step: 15 mm
Horizontal Tune: 80/3
Vertical Tune: 26.58
Chromax = -26.67
Chromay = 0.02
Phase advance from septum to sextupole: 0.88 rad
Phase advance from sextupole to septum 3.305 rad
Number of magnets: 1500 or so (for tracking)
RF harmonic: 4620 (but only 4200 or so filled to have abort gap).
Extracted intensity: 5e13
Active resonant sextupoles during slow extraction: lse.10602, 22402, 40602, 52402

# Notes

- [[Emittance]] can be measured with Beam Wire Scanner (BWS)
- Extracted [[Spill]] intensity is measured with the secondary emission intensity monitors (BSI) in the TT20 at 2kHz.
[[Spill]] quality, [[Duty factor]] for the SPS using the BSI. #measurement 

![[Pasted image 20210920141406.png]]
![[Pasted image 20210920141416.png]]


# Resources

- [x] #task Input preferences in SPS rota 🔼 📅 2024-11-24 ✅ 2024-11-12


- [Tune ripple measurement by Hannes](https://indico.cern.ch/event/828559/contributions/3528378/)
- [Coordination CodiMD 2025](https://codimd.web.cern.ch/Xu4nmubgSnSLhKzXnuQwwA#)
- [Coordination mandate](https://edms.cern.ch/document/2856137/1)
- [Coordination Tasks and Meetings from Tom Levens](https://codimd.web.cern.ch/Qnkm4w84QdG4bM2Ukn1noQ?view)
- [SPS coordination rota](https://op-webtools.web.cern.ch/planning/#/system/be:op:sps/group/383)
- [SPS coordination rota excel](https://cernbox.cern.ch/s/xolhCyRHCTv6O88)
- [Commissioning 2024](https://indico.cern.ch/event/1386039/)
- [Instruction for OP](https://gitlab.cern.ch/kli/sps-op-instructions)
- [x] #task Create a list of problem -> solution recipes for EBC on the OP instructions repository 🔼 📅 2023-08-25 ✅ 2023-09-14
- [x] #task Fill in rota for SPS coordination 🔼 📅 2024-04-10 ✅ 2024-04-02

- SPS [[Sloex]] characterization: https://cds.cern.ch/record/2207488/files/thpor055.pdf

- SPS [[Sloex]] Overview: https://indico.cern.ch/event/639766/contributions/2750883/attachments/1555334/2445643/SPS_slowExtraction_Overview_SEworkshop_9Nov2017.pdf
- SPS [[Sloex]] efficiency: https://cds.cern.ch/record/2301806/
- [[SPS]] [[Sloex]] [[Optics]]: https://acc-models.web.cern.ch/acc-models/sps/2021/scenarios/sftpro/1_q26_extraction/sps_ft_q26_extr.tfs
- Beam current transformers, BCT, DCCT #measurement https://indico.cern.ch/event/765294/contributions/3176786/attachments/1753224/2841748/SPS__DCCT_dIdt_1.pdf
- [UCAP Slow extraction monitoring](https://gitlab.cern.ch/sps-projects/ucap_sx_monitoring)
- [Schematics for extraction channel](https://accelconf.web.cern.ch/ipac2019/papers/wepmp022.pdf)

## Applications

- Breaking news -> change qh at sft flattop
- BIS -> beam interlock system
- SIS -> software interlock system
- Diamon console -> servers
- Multi measurements -> app from Kevin to monitor several aspects of the beam: fBCT, wire scanners, DCCTs
- SPS Girders -> take the crystal out (TECS)
## Devices, hardware, instrumentation

- [[Tomoscope]]
- [[Beam current monitor]]
- [[Diamond detector]]
- [[OTR-PMT]]

### TECS.21602, crystal

Settings in LSA: NON_MULTIPLEXED_SPS -> TECS.21602/Setting
OP application to take crystal out: SPS Girders

### RF 

- Resolution on revolution frequency setting ~0.5e-6 Hz (for example dfrev slip)
- Resolution on revolution frequency meas ~0.4e-3 Hz 

Plot from Arthur:
![[image_20240314.png]]

### SEM grids/BSGs

- They are put in and out through the YASP (Steering) application.
- To move in the ZS BSG we use Bostep Synobstacle.
- How to make acquisition through YASP:
	1. Particle transfer -> T2Transfer
	2. Beam processes -> select all
	3. Load selection
	4. Machine-specials -> SEM profiles
	5. Select SEM name -> Play button

### P42 spill monitor (FISC)

- Nominally at 200 Hz, but upgradable to 10kHz
- Name: BXFISC_0702
![[Pasted image 20220714153559.png]]

Devices:
![[Pasted image 20220714153617.png]]

### BSI

- Can be accessed via SPSQC/SPILL.QUALITY#bsi or directly on the device [BSESPS_BA2/Acquisition#bsiLgArray](https://ccde.cern.ch/nxcals/device/1671643?subscriptionId=37099776 "Open in CCDE")
- The sampling period is 20 us.
- Cleaned signal (only including shots where the beam was dumped at extractionstoptime - 40 ms): UCAP.SPS.SPILL.QUALITY/Feedback
- Downsampled BSI: **UCAP.SPS.SPILL.QUALITY.1K/Acquisition**



### TED.210358

- Beam stopper/collimator in the North Area
- Its position is logged in "TED.210358/Acquisition#property"

### 50/100 Hz controllers

`RPSMQ.BA3.SQF1/REF.V_HARMONICS.V_AC_HARMONIC_1`. 

Can change it from the japc navigator.



disable controllers:

![[image_20240816.png]]

change controllers start and end timing: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/4160750

Working-set -> EA-North -> SPS:TIMING_FOR_POWJC -> SX.{START/STOP}-HARMONICS
### TFB / ADT

Signal sent via BQ: SPS.BQ.CONT:ContinuousAcquisition:exDataH
Oasis measurement of signal on plates (did not manage to make it work): [https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3284106](https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3284106)

### Wall current monitor

Specifications: https://cds.cern.ch/record/1164165/files/CERN-BE-2009-006.pdf

# Studies

- TODO during coordination week: test automatic tune alignment (inform Panos)

## High frequency spill structure

![[image_20250402-1.png]]

No beam

![[image_20250402-2.png]]

- [x] #task Reverse engineer the momentum distribution of Giulia's settings: https://be-op-logbook.web.cern.ch/elogbook-server/GET/showEventInLogbook/4234013 📅 2025-04-29 ✅ 2025-05-02

## Commissioning 2025

planning: 

- [x] Voltage/freq scan of EBC, trying to construct spill quality + losses + transmission pareto front.
- [ ] RFKO test, pending RF team's support of activity -> upshot wrt. EBC: no transmission issues. Downshot/difference: RF perturbation is much lower freq.
- [ ] 50hz controller: UCAP node running "dumb" proportional correction of 50Hz. **Any operator who finds this interesting?**
- [x] SOX dashboard: **any operator who finds this interesting?**. Already possible to use NA62 BBQ.
- [x] #task Debug empty-bucket channelling commissioning script (rbac+gymnasium) 📅 2025-03-20 ✅ 2025-03-10


- [x] #task Ask Michael if he can help me with the 50/100Hz controllers. 🔼 📅 2025-02-28 ✅ 2025-03-13
- [x] #task 50/100Hz controllers test during commissioning ⏫ 📅 2025-03-25 ✅ 2025-03-25


## Test 50/100 controllers, 20250325

![[image_20250325.png]]

![[image_20250325-1.png]]

![[image_20250325-2.png]]




## SPS spill transfer function for different magnets, xsuite

dir: 1_Projects/SPS/operations/xsuite_ripple_estimation_all_magnets.ipynb

![[image_20240812-1.png]]

## HiRadMat HED

- [x] #task Cover for Francesco in HiRadMat experiment ⏫ 📅 2024-07-25 ✅ 2024-07-22

Covering for Francesco, I have to perform a dispersion measurement.
Resource: https://confluence.cern.ch/x/U4APFw

## Ripple is more pronounced at the end of the spill

dir: 1_Projects/SPS/operations/20240524_sps_50_100Hz_time_evolution.ipynb

![[image_20240524-1.png]]![[image_20240524-2.png]]

## HiRadMat extraction commissioning

- Flatten orbit near the extraction region.
- Scan bump with kicker off.
- Scan bump with kicker on.
- Check start and end of kicker waveform by adding delay and checking trajectory in transfer line.

~~~
mke_off_pos = np.array([48, 49, 50, 51, 52, 53, 54])
mke_off_loss = np.array([0, 0, 0, 0, 0.3, 0.8, 2.2])
~~~

## Commissioning 2024

- [x] #task Build automated freq + voltage scan for EBC (need make-rules from Anthony) 🔼 📅 2024-04-13 ✅ 2024-08-20
- [x] #task Ask Arthur about the resolution of the freq offset 🔼 📅 2024-03-15 ✅ 2024-03-14

logbook entry: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3984599

- Voltage scan
- Frequency scan
- Beam-offset scan (initial dpp)
- Can we turn voltage adiabatically?

### Initial scan with 0.5 MV

Start time 9:49am
End time: 9:56am
name: ebc_commissioning_2024

Good setting at 0.08 offset in freq.

### Scan with operational 0.2 MV

Start time: 10:15
End time: 10:32
name: ebc_commissioning_2024_0p2_bis

Good setting at 0.06 offset in freq.


### Scan with 0.7 MV

Start time: 10:50am
End time: 11:05am
name: ebc_commissioning_2024_1MV

Good setting at 0.08 offset in freq.

### Set correct values for EBC via python



# Contact people
Ring instrumentation:
 Giulia Papotti

Sloex:
 Francesco Maria Velotti
 Verena

RF:
 Ivan Karpov
 Heiko Damerau

Controls:
 Arthur Spierer

Operators:
- James
	- Glasses, british, shy
- Stephane
	- French, big guy
- Eric
	- French, short hair and beard
- Fabio
	- Italian
- Serge
	- French, a bit serious
- Dwane
	- Easter guy, young


# Benchmark simulation

I use the new tracking code xsuite to port the madx model of the sps here: https://swan006.cern.ch/user/paarruti/notebooks/SPS/empty_bucket_channelling/xsuite_test.ipynb

First slow extraction obtained:

![[Pasted image 20220518163128.png]]


# Slow extraction setup

Tips: equip state to check if things are active

- [x] Bumps off, sextupoles off. Set knob to 0 in LSA
- [ ] Flatten orbit in yasp. Save ref.
- [ ] Turn on extraction bump on steps. Nominal value is 1, which corresponds to 40mm.
- [ ] Leakage of 0.5 mm is ok. Save reference with bump on
- [ ] Remove beam.
- [ ] Reset chromaticity to natural value. SX sextupole to 1 and add the small tune ramp.
- [ ] Check that k values are correct.
- [ ] Put the beam back.
- [ ] Use the q-trim to find the edge of the resonance. Then move the reference tune to the value that barely touches (extracts) beam.
- [ ] Configure cose extraction.
- [ ] Perform ZS girder alignment
- [ ] Perform spill quality controller improvement
- [ ] Perform ZS alignment.

Procedure here: https://docs.google.com/presentation/d/1lkKBDQFD4pH76F05a9irHTPf4824W9D8AgOIbJuHNUQ/edit?usp=sharing

![[image_20241031.png]]

# Bunch rotation

![[Pasted image 20230413145415.png]]
![[Pasted image 20230413145423.png]]

![[Pasted image 20230413145432.png]]
![[Pasted image 20230413145439.png]]

# Meetings

## 20250513, EATM spill quality NA62
- [x] #task prepare slides for EATM on NA62 spill quality. 🔼 📅 2025-05-13 ✅ 2025-05-13
	- NA62 BBQ incorporation in spill quality app.
	- deployment of new EBC controls (easier for OP to optimize spill)
	- analysis of 50Hz at high intensity.
	- Brief explanation of RF manip. Is it better, is it worse? No difference?

## 20250304, SPS MPC #78

**Vacuum activities, Anthony Harrison**
- Metallic debris found during endoscopy in MBB.40090 -> magnet exchanged since the debris could not be completely cleaned away.
- TT40 reliability improved: new compressed air line for sector valves, additional gauges and sector valve consolidation.
- Leak redeveloped in cavity #5 coupler flange: had already been repaired during YETS2022-2023 -> during LS3 RF team should consider replacing these positions.
- Anthony gives summary of locations opened and opening duration (more/less than 24h).
	- ZS + RF cav 3 (critical sectors) opened for less than 1h.
	- Arc 3+ opened for ~5 days.
	- Vacuum sector 520 for BGI upgrade (4 weeks). Buffer sector to reduce impact on MKDV.

Discussion:

- The opening in sector 5 for crystal installation did not result in any significant increase in pressure at the end of the MKDH.
- The opening in sector 520 for the BGI should not be an issue, since the BGI runs at very low voltage, and the pumping in the buffer sector should minimise the impact on MKDV.

**TT20 optics knob, F. Velotti**

- New transfer function already uploaded in LSA for TT20: QTL, QNL, QTA
- Goal is to remove constraint on 4um norm. emittance from PSB and scale beam size at splitter in TT20 directly.
- At the moment, there will be a set of discrete optics for normalised vertical emittances between 2-5 um, with dedicated app to change optics.
- After LS3, a continuous knob could be envisioned, but need to think of how to implement this in LSA.

Discussion:

- Marteen would like to test the impact of the beam size/optics on the BSI intensity reading. 
- Francesco points out that the new knob only changes the size at the splitters, but a different test could be done during commissioning.
- Action: Marteen will check within BE-EA and propose a study to understand the BSI intensity response as a function of beam optics.

Actions:


Scrubbing:
- Lotta: put the machine in operational conditions -> raise the vacuum thresholds.
	- ZS is pulsed at the beginning of scrubbing without beam, and then the scrubbing is stopped during the slow extraction commissioning.
- Francesco: TT10 optics studies need a single batch MD2 cycle.
- Vacuum threshold 1e-6 in the arcs, possibly 1e-5. EDMS document with interlocks available.
- Indiv is injected and then remove the bump at the kickers -> to be done at the kickers.
- Kevin to follow up -> slot to remove the bump at the kickers.

![[image_20250304-1.png]]


![[image_20250304.png]]

## 20250218, SPS OP shutdown lecture

- [x] #task Deliver SPS shutdown lecture 🔼 📅 2025-02-18 ✅ 2025-02-18

notebook for plots: https://swan-k8s.cern.ch/user/paarruti/notebooks/1_Projects/SPS/empty_bucket_channelling/MD_OP/OP_lecture_20250218.ipynb

![[image_20250217.png]]
## 20250114, MPC planning



## 20241010

Verena and Michael fixed a major bug on their 50Hz controller: they were using the value from t-2 instead of t-1 for correction... this meant that in supercycles with several SFTPROs they would be unable to target the correct one.

## 202410

- [x] #task Give input to Marc about sloex docu: [https://www.overleaf.com/1283834552phnhxyxvmtsx#a66b01](https://www.overleaf.com/1283834552phnhxyxvmtsx#a66b01) 🔼 📅 2024-10-21 ✅ 2024-10-09

![[image_20241007.png]]
![[image_20241008.png]]

## 20241008, MPC

- [x] #task Chair MPC 🔼 📅 2024-10-08 ✅ 2024-10-08

## 20240827, BLMs in SPS for LS3

- [x] #task Chair MPC 🔼 📅 2024-08-27 ✅ 2024-09-02

Topics:
- BLMs around scrapper: LSS1 -> option to blind?
- BLMs near dump: LSS5 -> option to blind?
- LSS2: keep same loss profile?
- How will the showers develop downstream of the scraper? Luigi might have an idea

Minutes:

Luigi's presentation:
- LHC BLM signal lower by a factor 20-30 compared to the SPS BLM if under QD. Factor 2-5 smaller if under QF.
- Most of the dose comes from the showers upstream

Eva's presentation:

Francesco: what is the card used for LSS5 (sbds)?
Eva: will have to check
Francesco: we will have to specify how to do the inhibit with a time domain signal.
Christos: this will be easier to do when we go digital.

Hannes Bartosik: maybe the dispersive losses are important, with off-momentum particles.
Eva: this is where we need the input from the beam physicists.



---------

Kevin: if the location of the BLMs is different, will 

- Some person: do you think the loss scenarios are sufficient?
- Hannes: Believes that the loss scenarios are not sufficient. We should consider the vertical losses causes by the MBB and MBA.
- Action: Luigi can discuss offline how to implement this source term.

Hannes: do we have movable BLMs?
Christos: We can move the standard BLMs.
Kevin: One thing that we talked about was about having mobile BLMs, additional ones.
Christos: the current system cannot be easily moved.
To be followed up offline


Participants: E. Calvo, Panos, Borja, Tom Levens, P. Arrutia, F. Velotti

![[image_20240827.png|400]]




## 20240716, EBC integration

- [x] #task EBC integration talk (Tutorial?) 🔼 📅 2024-07-16 ✅ 2024-07-16


## 20240408, RF manip discussions

- Chat with Wolfgang Hoffler
- Chat with Tom Levens
- 
![[LIU_V1_pages_485to486.pdf]]


## Discussion with Panos, 20240607

- Panos and I talked about how we can adjust the start of the spill for SFTPRO cycles
- We also discussed the FFT as a function of time

CodiMD: https://codimd.web.cern.ch/XwUKtzTMRI2QkdvH2_O82Q#

## 20240327, P42 mod



## SPS coordinators, 19022024

link to summary: 

- [x] #task Check that I am added to the necessary e-groups for SPS coordination 🔼 📅 2024-02-26 ✅ 2024-02-29
- Find Kevin's slides in MPC for SPS schedule
- [x] #task Can we add economy mode flag to nxcals? 🔼 📅 2024-03-22 ✅ 2024-03-19
	- SPS economy mode (ecomode) can be checked with this device: `BSHV.11771:Acquisition:inEcoMode`

## Giulia and Oleks, 28072023

slides: https://indico.cern.ch/event/1309923/contributions/5510052/attachments/2690038/4667908/25-07-2023_SPSPhaseJump_MPC.pdf

- Combine also 800MHz cavities? Oleks will think about ot
- Why is the distribution asymmetrical in this plot? Is it because of the loop freeze?
![[Pasted image 20230726085347.png|400]]
- Can we reduce the 200MHz structure at the beginning of the spill?
- Can we do an adiabatic debunching, opposite to what Simon does in LEIR to capture the ion beam?
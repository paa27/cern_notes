links: [[SPS]]

# Studies

## Coordination 20250702

![[image_20250702.png]]

## Coordination 20250428

Dedicated MD COAST:
- Start MD: 8:48am
- LHC fill: 13:36
- MD: 14:15
- LHC fill: 15:13
- MD: 16:11
- End of MD: 18:14

TBID vacuum issue:
- Already input for BA80.
- Will latch at end of cycle.
- Add CMW variable (similar to e.g. VAC.VPIA_4/PR#value)


![[image_20250430-6.png]]

![[image_20250430-4.png]]

## Coordination week 41 2024

TODO:
- [ ] Remove automation faults from Wednesday
- [ ] Unify BLM fault

- Access on Thursday, today: 3-5 pm, no NA beam.

TODO:
- Note about EPC mains: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/4156796

**For user meeting:**

- Tomorrow dedicated ion commissioning.

**Proposal LHC MD + AWAKE**
- Confirm proposal with Barbara:
- Parallel MD from 14/10 -> Wk 45

Monday 14/10:
- During day: Half day awake + SFTPRO (until 2pm), half day LHC MD prep
	- Prep tricky MDs when experts are around.
- Afternoon/night shift (max midnight, possibly earlier: LHC MD prep
- Rest of night: SFTPRO
- During MD prep, one cycle of SFTPRO in

Tuesday 15/10:
- Hopefully only physics: AWAKE + SFTPRO
- Back-up: some fine tuning of MDs

-----

Monday:
- Giulia and Tom have worked on the ion cycle:
	- After hardware exchange (new white rabbit to RF board)
	- debugged the fBCT.
	- debugged mountain range.
	- Now: beam is locked -> does not slip with respect to meas.
	- TODO: some fine tuning

Tuesday:
- The people from Lyon are still looking for the issue with the fire alarm.
- Ivan worked on AWAKE RF cycle.
- Ivan and Jake requested short parallel MD for today where they'd play AWAKE. Two follow ups:
	- Is it still interesting to do it with 200 GeV?
	- Is it possible to delay it to week 43 where there's no more AWAKE?
- What is the status with the LHC MD prep change? What would be the impact in the super-cycle for AWAKE?

Wednesday:
- Dedicated MD
	- SFTPRO3: octupole folding for loss reduction 
	- SFTPRO1: spill quality improvement via transverse excitation
	- BE-CSS: Hysteresis compensation

Thursday:
- Dedicated ion commissioning.

Sunday:
- Issue with FEC CFV-BA2-BLD for the BLM BA2 and LSS2, which either lost communication or the process BLRS_DU_M went in error. The FEC would autoreboot, but error came back every 10 minutes. Piquet went onsite and performed a manual reset. Appears to be better
- Cavity 6 200 MHz tripped: piquet called to change some modules.
- Cavity 2 800 MHz tripped several times
- Increased vacuum in VPIA 11692 but in VPIA 11698 we see nothing and between both measurment there is just the vacuum pipe for access and apparently the gauge in VGHB 11692 did not work.



## Coordination week 33 2024

### Issues

- [x] Florent Philippon: battery exchange needed for 1 rad mons NA (~1 h, interlocks beam) by end of week 
- [ ] Access needed to intervene in TDC2 (cooling circuit), may perturb beam.
- [ ] Table 2 of XTDV.042.572 needs follow up in CESAR (needs chain update, if TAX not repaired) -> check with Bastien Rae once back from holidays
- [ ] Access request: GPN network switch needs intervention in ECN3 / TCC8 during daytime hours.
- [x] Evaluate if OTR screen (F. Roncarolo) is kept in operationally and develop separate interlock for BTV thick screen (they currently share the same interlock, BTV_210352). -> Screen is OK, email sent to Federico to give Eric the necessary information.
    - Needs a SIS change to not interlock when OTR screen is in but still interlock for other screens -- need to check with Eric
- [ ] Masking of trajectory interlock for the SFTPRO beams: find slot to try "for real" once people back from holidays

For LHC beams:
- Check beam that goes through cycle
- Check BQM
- Emittance measurements at injection
- Compare extraction settings with operational


### Friday

- [x] Follow up: Wirescanner app breaks if tag title is empty: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/4126679

### Thursday

- NA62 will go back to kaon mode on Monday. They are scared about the spill quality, but I think it should be ok... I told them they can already check the current spills.
- [ ] Check if we can now increase the intensity on t10, since the losses seem better after the rebalancing of the splitting ratio.
- [x] Ask users if losses are better

Availability for users meeting:
![[image_20240815.png|300]]

### Wednesday

- We increased the target intensity in T2 to 50 units and adjusted the splitting ratio to see if this helped with the losses in T4
	- [ ] Action: check next morning if we keep it like this
- Degraded beam for NA from 9:30am to 4pm due to unauthorised trim of RF parameter
- LHC physics
- HRM run completed


### Tuesday

- HRM performed access (4h) in the morning LHC dump to be performed
- No beam until 13:30h: NA physics and LHC filling
- HRM takes beam at 4pm
	- Vertical beam size issues at the target
	- 10 shots left to perform
- Issues:
	- Water leak on Cavity 3 dispenser of charge
	- Blocked SEM grid. being checked by BI expert
	- MKP issue, thought to be a spark but probably an electronics issue -> BA1 access. 5h downtime.



### Monday
- QTN and QTL magnets have new transfer functions until the end of HRM run. We agree not to trim TT20 and LHC injection lines
- NA beam
- HiRadMat + NA62 from 13:30
- LHC fill at ~18h
- HiRadMat continued until midnight
- The field mouse has been rescued and returned to the wild.
- HiRadMat wanted to perform and access today at 10am, requiring the LHC to dump. I was not informed of this.
- Successful run by HRM. They estimate ~1-2 days left max.

- [x] Action: Send email to all SPS operators that they should not trim TT20 or LHC injection quadrupoles

### from previous week

LHC MDs
-  [x] Action: check with Maggi if she prepared 4 indivs in one injection (MD for Sofia) or maybe with Stefan if we can just use nominal LHC indiv -> It is indeed the nominal LHCINDIV with 4 rings in the booster
- Sofia's request:
	1. 4 single bunches q=1.4 (nominal BCMS), high ADT gain (10 turns)
	2. 4 single bunches: q=1.4, intermediate ADT gain (~100 turns)
	3. 4 single bunches: q=1.4, low ADT gain (~1000 turns)
	4. 36b: q=1.4, high ADT gain
	5. 36b: q=1.4, intermediate ADT gain
	6. 4 single bunches: q=~1, high ADT gain
	7. 4 single bunches: q=~1, intermediate ADT gain
	8. 4 single bunches: q=~1,low ADT gain
	9. 36b: q=~1, high ADT gain
	10. 36b: q=~1, intermediate ADT gain
- LHC MD in Monday morning requires nominal indiv.
- 

HiRadMat:
- HIRADMAT optics at 13:30: 1.55e11 0p1_0p5mm, 288 b: emittance 2.5 (up to 3 in H is OK)
- SX.RFPhaseLoopEnable -> Single bunch (timing -9000), multi-bunch (timing 0)


- 07:00 - 13:00: LHC MD beam prep. in agreement with NA and HRM (thanks a lot!)
    - 2x48 b standard, reached 2.3E11 ppb at flat top, with bunch length ~1.6 ns (rebalanced power), ~nominal scraping, 2.6 um (H), 2.1 um (V). MD users happy and can be considered ready (except for readjusting splitting, etc. on the day of MD), [logbook](https://be-op-logbook.web.cern.ch/elogbook-server/GET/showEventInLogbook/4122732).
        - Timing user: LHCMD4
        - LSA cycle: LHC_3inj_Nom_48b_Q20_2024_LHCMD.
    - 1x24 b BCMS, 2E11 ppb, low-tail version (heavy scraping)
        - Scraping needed to get q = 1 is about 17 % total (11 % H, 6 % V)
        - Longitudinally OK, but intensity per bunch at 1.9E11 ppb at flat top instead of 2E11 ppb -> need a bit more due to heavy scraping, atm causing some problems in PS
        - Timing user: LHCMD3
        - LSA cycle: LHC_3inj_BCMS_Q20_2024_LHCMD
        - Note that we removed the tune steps on QH / QV (not the Laslett) --> when using this cycle for the other LHC MDs with 3x36 b, need to reactivate.
        - Almost ready, but needs just a little bit more time to finalize
    - Need another cycle with 4 indiv injections (not yet prepared)
    - Ideally with 2 SFTs in parallel (at least 1 required) - spill quality less critical as in beam dump run mode.
- HRM
    - Need short access for a network switch (RP flush 1 h 40', split in 2 parts)
    - Indivs: V emittance too small, need adjustment in pre-inj.
    - Multi-bunch beams: FMCM errors on MBS - check by expert - similar problem as on Thursday. Replacing cards.
- BA7 rad mon battery exchange during LINAC fault
- Issues
    - 1 C5 vacuum spike and trip during the LHC MD beam prep.
    - LINAC issue
    - Mains trip during the night (SMD9)

## Coordination week 28 2024

Giulia offered to proof-read my summary

MDs next week:

![[image_20240712.png]]


### Monday

To raise in AFT meeting
- In principle cavity was recovered already at ~12h, check with expert? Logbook: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/4105083

- [x] Assign beam stop related to settings driving  LSA -> accelerator controls -> LSA-INCA
- [x] Deal with beam loss faults on Monday morning -> they should be non-blocking since they come from parallel MD
- [ ] Add Wednesday fault for TI2 power converter
### Sunday

### Saturday

- 17:27, cavity 3 trip -> adjusted gain
- ~2h downtime due to PSB kicker issue
- AWAKE: Losses at extraction -> flattened orbit in LSS4
- SFT: poor beam quality when coming back from beam out (PSB kicker issue)
- LHC: filling with low tails

### Friday


- cavity 3
	- 11:20, Second leak test performed, no leaks found.
	- 12:30, pumping and conditioning successfully finished.
- Mains tripped -> card exchange needed
- 15:00: beam back

AWAKE
- 14h, takes beam 3e11 single bunch

SFT:
- BE-EA performs transparent tests on H8

LHC:
- Filling, smooth




### Thursday

- SFT:
	- Work on stability of radial loop before transition crossing -> currently large oscillations in orbit and tune. 
- MD:
	- quick test with scraper on standard BCMS
	- main activity: LHC beam with 4 injections, 72 bunches.

- Beam stop at 13:02 due to vacuum leak in Cavity 3:
	- Cavity trips at 12:04, 12:06, 12:08 -> Reduce voltage at 12:45
	- 17:00, Leak test conducted -> burnt HOM coupler.
	- HOM coupler replaced, no other leaks found -> pumping started
	- To do: perform final leak test across full cavity with lower residual.

- Cavity 3 vacuum lost at 13:02
	- High-order mode coupler, burnt ceramic -> lost vacuum.
	- Plenty of spares -> easy replacement
	- need to pump the vacuum
	- start conditioning
- 

### Wednesday

- No beam from 9:10am to 10:52am. Issue created when when driving settings to HW when new cycle was mapped. Had to re-drive new settings.
- No beam 15:10-15:42. Damper tripped.
LHC
- Power converter in TI2 pulsed wrongly -> mini-quench.
- [x] #task Use Yann's script to check how big a miskick is needed in bends to perturb the injected beam by several sigma when injected into the LHC 🔽 📅 2024-07-25 ✅ 2024-07-29
SFT
- Intensity change on T4 from 50 to 20. All other targets are kept unchanged. New ratios:
	- 30, 20, 30
MDs
- Q26 growth rates -> requested cycle note mapped
- high intensity tune measurements
- stable islands at third-integer



### Tuesday

LHC:
- Continue filling with low tails

SFT:
- Having MD1 or another MD makes a difference on the orbit at injection (0.3 mm in H), which affects transmission by ~3-4% with losses during the ramp.
	- Without MD1: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/4103121
	- With MD1: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/4103122

AWAKE:
- They need an MD1 after to reset their clock (?!) -> why is this an issue?

MDs:
- 3rd integer islands
- ps-sps transfer  -> optimise bunch rotation in PS and look at transmission
- lhc single bunch tune measurement: try to characterise transmission at flatbottom

Notes:
- We put MD2 before SFTPRO1, so we have to re-optimise the injection.
- Some problems with super-cycle reproducibility due to MDs.
- 15:50-16:40h downtime due to LINAC4 issue.
- Testing adding the octupole and sextupole degauss on the MD cycles



### Monday 

OP summaries:
- Morning:
- 
- Afternoon:
	- LHC Fill was fulfilled wit no major issues just a brief problem with the BQM attenuator for pilot.  
	- Cavity 5 tripped and we could not reset. RF Power Piquet had to intervene to change an electronic card.  
	- AWAKE finished around 17:15  
	- NA62 has no night shift so left the experiment in safe mode.  
	- MD finished earlier due to the cavity problem, setting up of second injection was being carried out.  
	- AS agreed BTV TT20_BTV_210352_OUT is masked on SIS until further notice, and Screen must not be changed.

SHiP high intensity (parallel MD)
- Beam was not going through after second injection -> adjust bandwidth of damper
- Problems at 1000, so directly going to 2000. Still problems -> The extraction bump and the trajectory are not what is expected
	- We call Alex Huschauer to take a look -> Alex seems happy
	- Still problems with SPS losses at second injection
- 

LHC:
- We will continue running with low tails.

SFT
- Clear improvement when I optimised EBC this morning. Should come up with some kind of autopilot: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/4102597

-------------------

TODO: 
- [ ] Intensity increase on T4 next week on Wednesday (dedicated MD though)
- [x] Put OTR in and mask interlock
- [x] Open BQM for AWAKE beam to check bunch length: disable following LHC acquisition
- [ ] TT2 trajectory is not good. PS to SPS transport -> need to adjust in a coordinated manor between machines (Yann is checking with Marcel)
- [ ] monitor QD for spikes -> Panos will analyse the spills from the past week
- [x] The orbit regulation at low-energy needs to be followed up. The mains might not be regulating correctly. -> Organise MPC + Plan MD 
- [ ] Test change of supercycle with cherenkov to see if we create too many losses.
- [ ] Test how signal in OTR correlates with extraction losses during Alex Gorn's MD
- [ ] Develop different interlocks for the chromox and the otr screen.
- [ ] AWAKE need an MD1 after their cycle to reset their clock (?!) -> It can be avoided by delaying the awake timing on the next cycle
- [ ] Consider if FEI limits for certain bends in TI2 need to be checked along the pulse flattop and not only at a single point: RBIH.20150 didn't pulse correctly but still injected into LHC. See [here](https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/4103498)


---------

Follow-ups
- [ ] BPCE attenuation in LSS6 --> got BA6 data on Friday and need to analyze. Could not yet do: bump at LSS4 and LSS6 at *same time* to compare non-attenuated (LSS4) vs attenuated (LSS6) with same beam. Find LHC fill to take this data.
- [ ] Masking of trajectory interlock for the SFTPRO beams. Should be transparent --> this was done (interlock is masked at BIS); now set to start after Start SX (removed delay). Next: find slot to try "for real".
- [ ] Anthony to deploy EBC high level knob LSA
    - Waiting for input from Greg
- [ ] The LLRF switch in cavity 1 and 5 was disabled need to follow up Giulia is already informed
	- Giulia has been informed several times. Needs to be addressed maybe by Greg, but not enough time yet.
- [ ] Cavity 6 and 3 tripped by reverse protection a lot of time 
	- Increased limit for cav 6, Gino Cipolla
- [ ] LHC: Double check thresholds on the power converter FEI limits (RBIH.20150) since beam was being injected but then they could not accelerated: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/4103498

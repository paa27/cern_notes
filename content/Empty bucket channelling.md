tags: #theory
Links: [[RF]], [[Longitudinal beam dynamics]], [[Hamiltonian]], [[Sloex]]

# Resources

## Explanation of concept from different perspectives

### Potential well:

![[Pasted image 20230208173949.png]]

This is basically in analogy to channelling from high dpp to low dpp. The particle starts with high kinetic energy moving against the slope. The Kinetic energy gradually gets converted into potential energy, with a massive loss of velocity happening just before the turning point, where a massive amount of negative velocity is put back into the particle


## Formulas

The speed-up factor for $\Gamma = \sin\phi_s << 1$ and $\Delta E = 0$ (crossing the bucket right on energy)  is given by (Crescenti)

$$K = \sqrt{\frac{\pi}{\Gamma}}$$, since the gap in phase is roughly $\Delta\phi \approx 2\sqrt{\pi\Gamma}$ #eureka : this gives us a natural scale to present results of ripple suppression! The x-axis should be $1/\sqrt{\Gamma}$ to make the relationship linear in K.

As a simple calculation of the maximum K one can simple do

$$K_{max} = \frac{\frac{V}{\beta^2 E}}{\frac{(\Delta p / p)_{stack}}{N}}$$, where N is the number of turns for the full extraction. In other words, we divide the change in momentum at the peak of the RF wave by the change in momentum provided by the COSE ramp.



## Images

![[Pasted image 20211019115121.png]]

![[Pasted image 20211019115128.png]]

![[EBC.gif]]

![[EBC 1.gif]]

![[EBC 2.gif]]

[[Steinbach]] and [[Longitudinal beam dynamics]]:

![[EBC_stein.gif]]

Plots without extraction:
![[EBC 3.gif]]

Plots with extraction and 8th harmonic number:

![[EBC 4.gif]]

Plots on 2nd harmonic

![[EBC 5.gif]]

Steinbach 4th harmonic:

![[EBC_stein 1.gif]]


![[ebc_concept.png]]

![[Pasted image 20230526175106.png]]

![[image_20240716-1.png]]
## Links

-Presentation of [[MedAustron]] #measurement s: https://docs.google.com/presentation/d/1PbrBup-zJf4QHtiL5yjJgD4v0oq5NDWP8bdc5B3_OqM/edit#slide=id.gd69a40ec8b_1_15

Useful plot generation: https://swan-k8s.cern.ch/user/paarruti/notebooks/Repos/henontrack/notebooks/basic_plots.ipynb

## Slides

![[RF + Slow Extraction.pdf]]
![[SLAWG 69.pdf]]


### NA62 Feedback

![[EBC_feedback_na62-1.pdf]]

# Studies

## Surrogate model for EBC



## Wall current beam measurement

We can see the 800MHz structure in the ring! https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/4161013

Device/Prop: SR.TOMO-BCWLBO/Acquisition

![[image_20241014.png]]

## EBC automation

- [x] #task request my home on my vm to be a local /opt/ instead of /afs/ 🔼 📅 2025-03-18 ✅ 2025-03-13

Custom plotting: [https://gitlab.cern.ch/geoff/example-envs/leir-transfer-line/-/blob/master/src/cern_leir_transfer_line_env/injection/_env.py?ref_type=heads#L267](https://gitlab.cern.ch/geoff/example-envs/leir-transfer-line/-/blob/master/src/cern_leir_transfer_line_env/injection/_env.py?ref_type=heads#L267)
LSA transient trims: [https://gitlab.cern.ch/geoff/cernml-coi-utils/-/blob/master/src/cernml/lsa_utils/_utils.py?ref_type=heads#L146](https://gitlab.cern.ch/geoff/cernml-coi-utils/-/blob/master/src/cernml/lsa_utils/_utils.py?ref_type=heads#L146)
Env with variable number of actors: [https://gitlab.cern.ch/geoff/example-envs/cern-isolde-offline-env](https://gitlab.cern.ch/geoff/example-envs/cern-isolde-offline-env)



- Freeze controllers: NON MULTIPLEXED -> North Extraction -> SPSQC -> SPSQCNASpill/Setting -> SpsQCNASpillPro/Setting -> \#is%HzOn

![[image_20240813.png]]

![[image_20240814.png]]

- Choose a good objective function to regulate the freq offset for EBC: as simple as duty factor on BSI?
- Do we need to include losses explicitly?
- We could restrict the duty factor to certain frequencies?

List of tasks:
- [x] Define incorporator in real LSA
- [x] Find a good loss function. Initially, I suggest to optimise on the duty factor of some device directly
	- The duty factor at 1kHz from the bsi might be good enough, but there's still the option that it converges on the setting that leaves too much beam in the machine.
	- To fix this, we could multiply the duty factor by the percent of beam extracted (using also the SPSQC) -> Add this as a config?
	- [x] Add minimum extracted intensity as a config or perhaps control on dump time?
- Can we run the optimiser in parallel with the controllers or do we need to freeze them?
- The SPSQC sometimes returns the data for the wrong timing user:

![[image_20240816-1.png]]

The recursive call seems to fix it. They all share the cycle_stamp

![[image_20240816-2.png]]

Simple duty factor 1kHz

![[image_20240816-4.png]]
![[image_20240819-2.png]]

With extracted intensity:

![[image_20240819.png]]
![[image_20240819-1.png]]

![[image_20240819-3.png]]
Objectives, separated and combined:

![[image_20250218.png]]
Objectives from simulation:

![[image_20250220.png]]

##  Summary June 2024

Disabled and re-enabled EBC: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/4073413

Operators playing around with EBC
- Increased voltage: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/4054895
- https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/4054880

![[image_20240523.png]]

## New features from Anthony

- [x] #task Remind Giulia and Greg about new controls 🔼 📅 2024-6-15 ✅ 2024-07-08
- [x] #task Change the EBC procedure and the optimiser to act on the high-level LSA knobs. 🔼 📅 2025-05-29 ✅ 2025-05-30
- [x] #task Update Anthony with the two changes for EBC 🔼 📅 2025-05-15 ✅ 2025-05-08
	- Cav 1 timing does not take EBC offset into account.
	- When switching to EBC with group 2, we must move the 200MHz NCO to MEM_MAP0 and the 800MHz to MEM_MAP1.

Confluence: https://confluence.cern.ch/pages/viewpage.action?spaceKey=BERF&title=SPS+RF+Empty+Bucket+Channeling+%28EBC%29+Makerule

Change to Channelling, double L

SPSLowLevelRF/EmptybucketChanneling
- enabled
- startOffset
- msDuration
- c800Voltage
- cavitySelection
- frevSlipOffset
- frevSlipGroupSelection

Question: how does the slipgroupselection exactly work? Why do we need to vary it?

### Tests without beam (LSA propagation):

Set all settings to zero, pre-EBC machine:
- enabled: False
- startOffset: 0
- msDuration: 0
- c800Voltage: 0
- cavitySelection: 1, 2
- frevSlipOffset: 0
- frevSlipGroupSelection: 1, 2

Recover operational settings:
- enabled: True
- startOffset: 10 ms
- msDuration: 9240 - 4470 = 4770 ms
- c800Voltage: 0.2
- cavitySelection: 1
- frevSlipOffset: 0.095
- frevSlipGroupSelection: 1

Recover operational settings with cav2
- enabled: True
- startOffset: 10 ms
- msDuration: 4770 ms
- c800Voltage: 0.2
- cavitySelection: 2
- frevSlipOffset: 0.095
- frevSlipGroupSelection: 1 (?)

Vary cav1 voltage
- enabled: True
- startOffset: 10 ms
- msDuration: 4770 ms
- c800Voltage: 0.2, 0.5
- cavitySelection: 1
- frevSlipOffset: 0.095
- frevSlipGroupSelection: 1

Vary cav1 freq
- enabled: True
- startOffset: 10 ms
- msDuration: 4770 ms
- c800Voltage: 0.2
- cavitySelection: 1
- frevSlipOffset: 0, 0.095, 0.13
- frevSlipGroupSelection: 1

Change groupSelection?

### Tests with beam

Operational behaviour with cav2:
- enabled: True
- startOffset: 
- msDuration:
- c800Voltage: 
- cavitySelection: 2
- frevSlipOffset: 0.095
- frevSlipGroupSelection: 1 (?)

## Optimised small offset EBC

- [x] #task prepare EBC tools for commissioning, with emphasis on small offset implementation ⏫ 📅 2024-03-07 ✅ 2024-03-11


## Large offset, no momentum ramp

I show that the large-offset implementation does not require and accelerating bucket, since it exploits the tune oscillations from the empty bucket regardless:

I test it here: henontrack/notebooks/large_offset_eb_no_mom_ramp

($\Gamma = 0.02$, $\Delta=-2$, $h=4620$)

No EBC, momentum ramp:

![[image_20240219-5.png]]

![[image_20240219-9.png]]

EBC, momentum ramp:

![[image_20240219-10.png]]

![[image_20240219-11.png]]

No EB, Quad sweep:

![[image_20240219-12.png]]

![[image_20240219-13.png]]

EB quad sweep:

![[image_20240219-14.png]]

![[image_20240219-15.png]]


## xsuite features

### general knl ripple

example performed in /eos/user/p/paarruti/Repos/sloex/studies/knl_ripple.ipynb

k0l ripple:
![[Pasted image 20231212163030.png]]

k1l ripple of the same size:
![[Pasted image 20231212163814.png]]

Indeed the impact is much stronger for the quad. The next thing to look at would be how EBC affects this.

### tune ripple

notebook for prototyping: /eos/user/p/paarruti/Repos/sloex/studies/k1l_ripple.ipynb

I want to be able to inject ripple in my lattice. I also want to be able to exploit the calculations performed in henontrack to get the correct ripple size. For this one simply needs a proportionality constant between the deferred expression parameter and the tune. 

For now, however, I will just work in relative terms:
$$dQ/Q \approx dK/K$$

The implementation seems to work well. Here I have add a strong (10x the average tune speed) ripple to the F-quads:

![[spill_and_fspill_ 1.png]]


### EBC in xsuite for emittance

- [x] #task Complete analysis script for ebc_xsuite.py and send a scan to condor ⏫ 📅 2023-11-10 ✅ 2023-11-17

notebook for prototyping: /eos/user/p/paarruti/Repos/sloex/studies/ebc_emittance_bu.ipynb

![[Pasted image 20231103163304.png]]
![[Pasted image 20231103163317.png]]
![[Pasted image 20231103163332.png]]

script for condor submission: /eos/user/p/paarruti/PhD_scripts/ebc/ebc_xsuite.py

I don't manage to make it work when there is a frequency offset... why? The reference particle is always defined with respect to the RF. A 'time error' needs to be added to the lattice (example [here](https://github.com/xsuite/xtrack/blob/main/examples/radial_steering/000_radial_steering.py)):

![[Pasted image 20231201111733.png]]

With this, I can essentially reproduce the emittance and bunching studies performed in the past with my simplified model in this notebook: https://swan-k8s.cern.ch/user/paarruti/notebooks/SPS/empty_bucket_channelling/xsuite_emittance_v_freq_offset.ipynb

In terms of extracted emittance, the agreement is great in relative terms, but there is a shift in absolute:

![[Pasted image 20231201113757.png]]

In terms of bunch length, the agreement is quite good too:

![[Pasted image 20231201113814.png]]

In terms of extracted intensity, the agreements in not perfect, but it could be related to the fact that non all particles cross the resonance in the xsuite case. I need to add this metric to the analysis:

![[Pasted image 20231201114208.png]]

## Suppression formula for large bucket offsets

Let us start with the longitudinal equations of motion:

$$\frac{d\phi}{dt} = A\delta, \frac{d\delta}{dt}=B(\sin\phi - \Gamma)$$, where $A=2\pi h f_0 \eta$ and $B = \frac{e V f_0}{\beta^2 E}$ and they can be expressed in terms of the stationary bucket height $\frac{B}{A}=\frac{1}{4}\delta^2_b$ . For large bucket offsets, we may expand $\delta = \delta_0 + \delta_1$ and substitute into the equations to obtain:

$$\frac{d\phi}{dt} = A\delta_0, \frac{d\delta_1}{dt}=B(\sin\phi - \Gamma)$$, which allows us to solve for $\phi$:

$$\phi (t) = \phi_0 + A\delta_0 t$$
and then substitute back and average over a ripple period $T_i$:

$$<\frac{d\delta_1}{dt}>_{T_i}=\frac{B}{T_i}[\frac{1}{A\delta_0}(\cos\phi_0 - \cos(\phi_0 + A\delta_0T_i)) - \Gamma T_i]$$
The ratio between the first and the second term inside the square brackets will give us the additional speed provided by the RF i.e.

$K = 1 + \frac{RF}{DC}$

$$\frac{RF}{DC} = \frac{1}{\Gamma}\frac{1}{T_i}\frac{1}{A \delta_0}[\cos\phi_0 - \cos(\phi_0 + A\delta_0T_i)]$$

$$\frac{RF}{DC} = \frac{1}{\Gamma}\frac{f_i}{f_0}\frac{1}{\delta_0}\frac{1}{2\pi h \eta}[\cos\phi_0 - \cos(\phi_0 + A\delta_0T_i)]$$

The part outside the square bracket is easily identifiable as some kind of form factor that depends on machine parameters. Let's look at the part inside square brackets:

$$F = \cos\phi_0 - \cos(\phi_0 + C) = -2\sin(-C/2)\sin(\phi_0 + C/2)$$
$$F = 2\sin(C/2)\sin(\phi_0 + C/2)$$





## Spill ripple

To compute the effect of power converter ripple on the spill, a simplified approach is to look at how different perturbations change the size of the stable area in transverse phase space. This has been detailed in [[Dependence of spill quality on machine parameters]]. It was shown that quadrupole ripple mainly contributes to spill ripple by perturbing the reference tune of the machine, while dipole ripple mainly contributes by perturbing the reference momentum of the machine.

In a simplified picture of EBC, quadrupole ripple can be seen as an up and down shaking of the stopband-width. Dipole ripple can be seen as a modification of the $\Gamma$ parameter of the manipulation, since:

$$V |\Gamma| = 2\pi R \frac{d(B\rho)}{dt}$$

This observation was already made by [Maksikov](https://accelconf.web.cern.ch/e96/PAPERS/MOPG/MOP057G.PDF) here.  However, if ripple is fast enough, the deformation of the longitudinal phase space will be too quick for the trajectories to be affected by the oscillation. Indeed, for fast enough oscillations, one can average out the ripple and it becomes more useful to think of a picture where the empty-bucket geometry is fixed at the average value and the momentum ripple simply pushes the beam backwards and forwards (or modifies the pushing speed). If these intuitions are correct, one should expect a frequency dependence to momentum ripple suppression, with a cutoff near the synchrotron period. 

A simulation study was conducted in this notebook: https://swan-k8s.cern.ch/user/paarruti/notebooks/SPS/empty_bucket_channelling/spill%20macrostructure%20depending%20on%20bucket%20offset.ipynb

Indeed, the hypothesis is somewhat confirmed. For the case where the bucket is well aligned, Delta in (0, 1), the dipole and quadrupole ripples behave differently when below the synchrotron tune.

![[Pasted image 20230920103426.png]]
![[Pasted image 20230920103437.png]]

![[Pasted image 20230920103444.png]]

![[Pasted image 20230920103453.png]]

![[Pasted image 20230920103503.png]]

![[Pasted image 20230920103513.png]]

I will follow this up in xsuite, where I can inject dipole and quadrupole ripple more rigorously:

![[spill_and_fspill_ 2.png]]

## Spill macrostructure

 - [x] #task  How does EBC affect the spill macro-structure? Revise the files from the thesis 🔼 📅 2023-09-05 ✅ 2023-09-05

notebook: https://swan-k8s.cern.ch/user/paarruti/notebooks/SPS/empty_bucket_channelling/Spike%20from%20time-varying%20momentum.ipynb

![[Pasted image 20230918092258.png]]
![[Pasted image 20230918092332.png]]

notebook: https://swan-k8s.cern.ch/user/paarruti/notebooks/SPS/empty_bucket_channelling/spill%20macrostructure%20depending%20on%20bucket%20offset.ipynb

 Indeed, following the trend from the ripple study above, we expect the dipole ripple to only be suppressed above the synchrotron frequency, while the quad ripple will be suppressed for all low-frequency components. This poses an interesting challenge during COSE. If we replace the word 'ripple' for 'trim', now we see that the higher-order non-linear corrections to the momentum ramp will not be treated the same by EBC... Leading to a change in macro-structure, as already observed experimentally.

![[Pasted image 20230920120439.png]]

![[Pasted image 20230920120455.png]]

![[Pasted image 20230920120506.png]]

![[Pasted image 20230920120514.png]]



notebook: https://swan-k8s.cern.ch/user/paarruti/notebooks/SPS/empty_bucket_channelling/MD_OP/MD20230803.ipynb
Analysis of BSI as df (frequency offset) is being varied.  It is possible that that EBC breaks the ramping synchronicity of COSE, since it affects different spectral components differently (?)

![[Pasted image 20230919161924.png]]

## Semi-analytical speed-up and bunching

To calculate a universal speed-up and bunching we can rely on semi-analytic calculations. 
Relevant links:
- https://swan002.cern.ch/user/paarruti/notebooks/PS/rf/ps_semianalytical_channelling_tf_and_bunchness.ipynb

Examples:

![[semianalytical_Gamma_Delta_bunching.png]]

![[semianalytical_Gamma_Delta_extracted_onepass.png]]

![[semianalytical_Gamma_Delta_speedup.png]]


# Operations

- Can we use a small bucket to a bit of beam to ram it into the resonance and correlate it to the correct momentum offset of the resonance? It would basically be an unstacking ([[Unstacking]]) step.
- 


 - [x] #task Launch simulation with time-dependent momentum program. This might be responsible for the erratic behaviour for EBC global optimum. ✅ 2023-09-19
- [x] #task Add to Francesco's ucap node the frequency offset and the voltage of the 800MHz cavity. 🔽 📅 2023-09-24 ✅ 2023-10-11
- [x] #task Schedule meeting with Giulia for ucap 🔼 📅 2023-10-18 ✅ 2023-10-23
- [x] #task 📅 2023-10-30 Remind Giulia of meeting with Anthony 🔼 ✅ 2023-11-07
- [x] #task Remind Anthony ebc 🔼 📅 2023-11-21 ✅ 2023-11-15

## Commissioning

### 2025

Link to event: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/4221519

TODO:
- Update default value of SA.TWC200_NCO.C*/controlPPM#slipStacking to enabled.
- RF App all -> Timing -> `SX.SlipStackingStart` -> to enabled
- TWC800-1 RF on 2 -> set to disabled and set to 4470


## Interventions

## 20240912

50 Hz too high on spill -> Solution: Not an EBC problem

QD 50Hz:

![[image_20240912.png]]

Same plot, zoom in:

![[image_20240912-1.png]]

![[image_20240912-2.png]]

logbook entry: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/4142071

Check to set controllers to zero:
- Original gain settings: 19, 5, 0
### 20240418

Freq scan at 12:45
optimised value 0.067
last years setting is closer to 0.097


## UCAP node

- [x] #task Create UCAP node for ebc 📅 2024-01-01 🔼 [link here](https://gitlab.cern.ch/sps-projects/ucap_sx_monitoring) ✅ 2025-06-24

Being developed in /eos/user/p/paarruti/Repos/ucap-sx-monitoring-ebc

TODO:
- [ ] Program data processing for voltage and frev. Could not be done due to server update. The data processing can be debugged by using the ebc_data_debugging.ipynb notebook
- [ ] Fix docker (ask Francesco)
- [ ] Learn how to merge this with Francesco's crystal converter and start running converters.

### Data names

frequency field: 
'SA.RevFreq-ACQ/AcquisitionExpert'
SA.dFrevSlip.G1/Function


timings: 
SX.RFFB800C1-0-5/Delay/delay


voltage field: TWC800CAV1/VOLTAGE

error flags: 
SPS800.CavityLoop.c1/OpStatus#operationEnable => Should be true
SPS800.CavityLoop.c1/ModuleStatus#NoFaults => Should be true
SPS800.CavityLoop.c1/ModuleStatus#ClocksOK => Should be true
SPS.ASWITCHLIMIT.FB800C1/Status#vetoActive => Should be false


# Notes

- It would be good to get a transfer function from voltage, frequency pairs to particle distribution (either in time domain or in frequency domain). #idea: Compute the fundamental profile of a mono-energetic beam as a function of $\Gamma$ and time (effectively $\Delta$) and compare it to [[RF Phase Displacement]] (scattering theory). Note that one extreme (no voltage) we will have a uniform distribution and on the other one (infinite voltage) a periodic delta function: 
 
![[IMG_20211216_155358653.jpg]]

# TODO

Can we compare apples to apples between the Finemet and the main rf system by putting the finemet pulse-width at the main rf harmonic and same voltage for both?

#idea : The best way to perform empty bucket channelling must be by doing a 180 degree phase shift so that the beam ends up between two bucket heights instead of trapped on a bucket height:

![[Pasted image 20220503164633.png]]

#idea Can we compute the average speed up and use that in the [[Cornelis formula]] formula to predict the portion of particles that will leave the machine? Yes

#idea can we compute the longitudinal phase space for different transverse amplitude particles with the formula in [[Longitudinal beam dynamics]] for path length? Yes

- Academically it would be nice to see the distortion of large amplitude particles and also consider if I should incorporate the nonlinear dynamics in the code. I can decide that by computing the cumulative error in $dL / L$ (or even better $dt$) coming from this contribution. 
- #measurement  : Can we measure this by changing the bump height (extracted particles have smaller amplitudes) or changing the spiral step (extracted particles spend longer in the unstable region)?
- Can we measure this distortion in the machine by kicking the beam and seeing what happens to the buckets with a tomography?


# Paper 

Typos:
- delta rf is not 3, it's 3 bucket heights!

Paper on spill quality:
- Add comment about transit time spread in the intro
- Add plot of phase distributions and transit times in or after large offset ebc
- Add appendix with all average voltages and transit times


- [x] #task Answer to comments from Marco Pullia ⏫ 📅 2024-04-05 ✅ 2024-04-19
- [x] #task Produce paper on 'EBC for phase-space tailoring', which includes both transverse emittance and longitudinal bunch length manipulations 🔼 📅 2025-03-01 ✅ 2025-03-14

- Outline:
	- Theory:  bunching from [[RF Phase Displacement]], analytical formula when perfectly centred on the empty bucket, and bucket width as function of offset.
	- Introduce the normalised coordinates and show that buckets become a single parameter family on $\Gamma$.
	- Effects in transverse profile:
		- Coherent mean displacement, detune from channelling in crystal (angular misalignment can be fixed with resonant term).
		- Incoherent emittance blow-up, increased angular spread. Channelling less effective.
		- Measurement: Losses at septum as we dechannel, beam size at bsgs.


![[image_20240402.png]]

![[image_20240402-1.png]]

# Tips for presenting

- Emphasise that the bunched structure repeats periodically, so the bunching is only local. Maybe I can make a plot of several periods of buckets by aliasing at a lower frequency.
- The analogy of ripple suppression and increased tune speed can be thought with a carrot peeling analogy. I'm trying to get a long uniform peel (spill) but my pulse is shaky. What I can do is press harder on average and this way my shakes will be small in comparison to the average pressure. Of course this also means that I will get a thicker peel (a faster extraction).



# Meetings

- [x] #task Remind Giulia about EBC responsibilities, and propose contacting Daniel Beluch ⏫ 📅 2024-06-24 ✅ 2024-07-08

## 20240531, Checking makerules in ccc

Notes:
- Added the destination and particle type so that ebc is only on for protons
- Added the change of the start timing to follow startEBC
- Removed the EBCduration parameter since the cavity voltage cannot go to zero anyway (unless a new timing is added). RF off is always at beamOut
- The function rises 1 ms before the start of EBC, which is correct

ToDo
- Do we need additional timing changes when using cav1 v. cav2? Greg
- Anthony will separate the makerule into two makerules to incorporate the dependence on the RF on timing properly

## 20240222, Anthony chat make rules

- Only trim on proton cycle and not ion cycle
- Have option to switch between cavity 1 and 2
- Trim directly on total voltage
- [x] Send Anthony timing settings for EBC
- [x] #task Send Greg to have a statement about how to run with two cavities for ECN3. 🔼 📅 2024-04-04 ✅ 2024-04-04
- [x] #task Make list of use cases to test the LSA EBC implementation: switch on 2 cav, switch on the other... 🔼 📅 2024-04-21 ✅ 2024-05-23



## 20231023, Giulia about UCAP

- The voltage acquisition comes out a digital buffer and we only have one of these.
- Adding a second buffer would require hardware upgrades.
- So far, the request to have a low-rate acquisition of the whole voltage waveform is not necessary for operation
- New systems have independent buffers, but not the 800MHz system
- No analogue probe is exposed to the 'outside world'
- One can use the faults and the voltage setting (instead of the get), but this is an indirect measurement.
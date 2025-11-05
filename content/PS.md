tags: #machine 
Links: [[Sloex]]

- [x] #task Take a look at increasing beam size in IRRAD 🔼 📅 2025-07-23 ✅ 2025-08-05
# Parameters

Length: 628.3185 m
$\gamma_{tr}$ = 6.2
Septum displacement: 55 mm
$\beta_x$ at septum: 30 m
Normalised sextupole strength: 77.3 $m^{-1/2}$
$\epsilon_{x, N}$ = 1.5 mm.mrad
$\epsilon_{y, N}$ = 1 mm.mrad
Momentum: 24 GeV/c
Slow extraction intensity: 60e10

Min $\Gamma$ given current ramp rate and max voltage of 200kV is 0.0023 assuming $B=11395$ Gauss, $\dot{B}=0.105$ Gauss/ms

# Studies

## MTE second peak in splitting efficiency

Nominal sweep:
![[image_20251104.png]]
![[image_20251104-1.png]]

Experimental observation:
![[image_20251103-3.png]]
Description of the procedure:  

Working simulation:
![[image_20251103-1.png]]
![[image_20251103-2.png]]

Primary peak is there, but not secondary:

![[image_20251103.png]]

Have kind of something going...
![[image_20251103-4.png]]

![[image_20251103-5.png]]

![[image_20251103-6.png]]
![[image_20251103-7.png]]

## Control of beam size in IRRAD

- IRRAD is located in T8
- Problem: after addition of vacuum chamber in F61, beam size is now too small at test stands
- Solution: modify optics to find a parallel beam configuration with bigger beam size.

- Here Eliott gives us the initial conditions for the proton beam, measured from quad scans: https://gitlab.cern.ch/eljohnso/quad-scan-east/-/blob/master/quad_scan_t8_proton_data/bpm_alignement_data/bpm_alignement_t8.ipynb?ref_type=heads

Initial conditions for protons:
~~~python
# Matched initial parameters
betx0 = 154.0835045206266
bety0 = 5.222566527078791
alfx0 = -36.90472944993891
alfy0 = 0.2523074897915478
Dx0 = 0.13
Dy0 = 0.0
Dpx0 = 0.02
Dpy0 = 0.0
exn = 7.639770207283603e-06
eyn = 3.534081877201574e-06
sige = 0.000679081344780741
~~~
Inputs for K from this file verified against current WS EAST3 settings: https://gitlab.cern.ch/acc-models/acc-models-tls/-/blob/main/ps_extraction/f61t8/f61t8_2023.str?ref_type=heads

Nominal optics and bpm positions:

![[image_20250724.png]]

All quads:

![[image_20250725.png]]

![[image_20250725-1.png]]


Only T8:

![[image_20250725-2.png]]

![[image_20250725-3.png]]
## Worse ripple in 800 ms 15 GeV/c sloex

received email by Marc on 20240524
logbook entry: https://logbook.cern.ch/elogbook-server#/fullScreenImg?img=3603685

![[image_20240524.png]]

dir: 1_Projects/PS/ps_operation/20240524_15GeV_spill

![[image_20240524-6.png]]

![[image_20240524-7.png]]

![[image_20240524-4.png]]

![[image_20240524-5.png]]

Marc created a 15 GeV extraction with the same flattop: 400 ms

![[image_20240530.png]]

![[image_20240530-1.png]]

# Simulation

[[henontrack]] simplified model of the PS:

![[Pasted image 20220106155314.png]]

# Notes

- The [[RF]] control system has two main types of crates:
	- NIM: neutral, analog
	- VME: virtual machine environment, digital

# Spill

- [[250 Hz ripple correction in the PS]]

Typical [[Duty factor]] at  1kHz is 0.6, improved to 0.9 with empty bucket channelling.

The spill transfer function can be seen here at 50kHz:

![[Pasted image 20211029114254.png]]

And at 10kHz here:

![[Pasted image 20211029114320.png]]

shots taken with the LHC BLM F61.BLM008. 

## Data

Example spills taken with the [[PS Fast BLMs]] at 1kHz are saved in /user/paarruti/notebooks/PS/rf/ as csv files.

## Duty factor

1 kHz duty factor during the central 150 ms of the spill with channelling on and off:

![[Pasted image 20211117165105.png]]


# Contacts

cps.operations@cern.ch
Tel.: 76672

- Denis
- Jean michelle
	- Sampler expert
- Marc:
	- Extraction expert
- Marcel
	- BGI interface
- Sandy
- Cedric
	- remarkable
- Sara
	- spain
- Raul
	- murcia
- Oliver 

- Abdel

- Fabrice

- Joe



# Links

- sloex optics: https://acc-models.web.cern.ch/acc-models/ps/2021/scenarios/east/4_slow_extraction/ps_se_east.tfs

- MD planning schedule (inside CERN network only): https://asm.cern.ch/md-planning/schedule?schedule=PS&year=2021&week=44

- 10 MHz cavities response: https://cds.cern.ch/record/2207325/files/mopor013.pdf

# Hardware

#hardware 

- [[Finemet cavity]]
- RF systems: 
	- 10 MHz (h6 to h16)
	-  20, 40, 80 and 200 MHz

- Pole face windings (PFWs):
	- 'w8l': figure of 8 loop
	- 'wdni'
	- 'wdnp'- 'w8l': figure of 8 loop
	- 'wdni'
	- 'wdnp'
	- 'wdw'
	- 'wfni'
	- 'wfnp'
	- 'wfw'
	- 'wdw'
	- 'wfni'
	- 'wfnp'
	- 'wfw'


## TFB
Can be controlled via the BBQ app
- with a gain of 1 we have a 10 urad kick at 14 GeV/c (MTE) -> contact for this number: Oleksandr Naumenko
- Digital gain -> scales linearly the voltage

# Instrumentation

- [[Tomoscope]]
- [[PS Spill monitor]]
- [[Beam current monitor]]
- [[PS BCT]]
- [[PS Fast BLMs]]

# Meetings

## 20230920, Felix's work

- [x] #task prepare short presentation on felix's tool 📅 2023-09-22 ✅ 2023-09-21
- [x] #task Give Joe Felix's code to look at the KFA71 flattop ripple 🔼 📅 2024-06-04 ✅ 2024-05-29
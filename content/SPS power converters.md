links: [[SPS]]
tags: #project #hardware 


# Devices

qd: [RPPAG.BA3.QD/LOG.I#MEAS](https://ccde.cern.ch/nxcals/device/882191?subscriptionId=143855 "Open in CCDE")
qf: [RPPAG.BA3.QF/LOG.I#MEAS](https://ccde.cern.ch/nxcals/device/882189?subscriptionId=143857 "Open in CCDE")
mb: [RPPEL.BA3.MBI/LOG.I#MEAS](https://ccde.cern.ch/nxcals/device/882190?subscriptionId=115997 "Open in CCDE")
lse (extraction sext):
[RPPAY.BA1.LSE.12402/LOG.I.MEAS#value](https://ccde.cern.ch/nxcals/device/879714?subscriptionId=34159297 "Open in CCDE")
[RPPAY.BA2.LSE.20602/LOG.I.MEAS#value](https://ccde.cern.ch/nxcals/device/880031?subscriptionId=34159249 "Open in CCDE")
[RPPAY.BA5.LSE.50602/LOG.I.MEAS#value](https://ccde.cern.ch/nxcals/device/880010?subscriptionId=34159309 "Open in CCDE")
[RPPAY.BA6.LSE.62402/LOG.I.MEAS#value](https://ccde.cern.ch/nxcals/device/879716?subscriptionId=34159318 "Open in CCDE")
[RPPBY.BA1.LSE.10602/LOG.I.MEAS#value](https://ccde.cern.ch/nxcals/device/880167?subscriptionId=34159276 "Open in CCDE")
[RPPBY.BA2.LSE.22402/LOG.I.MEAS#value](https://ccde.cern.ch/nxcals/device/880168?subscriptionId=34159282 "Open in CCDE")
[RPPBY.BA4.LSE.40602/LOG.I.MEAS#value](https://ccde.cern.ch/nxcals/device/880306?subscriptionId=34159303 "Open in CCDE")
[RPPBY.BA4.LSEN.42402/LOG.I.MEAS#value](https://ccde.cern.ch/nxcals/device/879833?subscriptionId=34159264 "Open in CCDE")
[RPPBY.BA5.LSE.52402/LOG.I.MEAS#value](https://ccde.cern.ch/nxcals/device/879733?subscriptionId=34159300 "Open in CCDE")


lsd-f (chroma sext):
[RPPDJ.BB3.LSD.B/LOG.I.MEAS#value](https://ccde.cern.ch/nxcals/device/879837?subscriptionId=34159327 "Open in CCDE")
[RPPDJ.BB3.LSF.A/LOG.I.MEAS#value](https://ccde.cern.ch/nxcals/device/880292?subscriptionId=34159279 "Open in CCDE")
[RPPDJ.BB3.LSF.C/LOG.I.MEAS#value](https://ccde.cern.ch/nxcals/device/879686?subscriptionId=34159267 "Open in CCDE")

Octupoles:
[RPPDJ.BB3.LOD/LOG.I.MEAS#value](https://ccde.cern.ch/nxcals/device/880083?subscriptionId=34113774 "Open in CCDE")
[RPPDJ.BB3.LOF/LOG.I.MEAS#value](https://ccde.cern.ch/nxcals/device/879798?subscriptionId=34159270 "Open in CCDE")

Grid 50Hz: `RPSMQ.BA3.SQ<focus><number>MEAS.V.AC_HZ`

# Studies

Active sextupoles: lse5, lse6, lse7, lse9, lsd, lsf1, lsf2, 

- [x] #task Encode the power converter timestamp with a sinusoidal encoding at the ripple frequency 🔼 📅 2024-06-17 ✅ 2024-07-11
- [x] #task Perform FFT on 200MHz RF cavity phases 🔼 📅 2024-08-22 ✅ 2024-09-02

## WRAP dashboard for debugging
https://wrap.cern.ch/app/196964

## SineFit vs FFT algorithm for 50Hz amplitude extraction

- [x] #task Incorporate sinefit into SPS ripple controller (first test with measured freq on dataset) 🔼 📅 2025-09-01 ✅ 2025-09-10

Sinefit tested here: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/4384829

QD 50Hz:
![[image_20250827-16.png]]
![[image_20250827-17.png]]

QD 100Hz:
![[image_20250827-18.png]]
![[image_20250827-19.png]]

QF 50Hz:

![[image_20250827-15.png]]
Periods where freq is far from 50Hz.
![[image_20250901-3.png]]

When the frequency is far from exactly 50Hz, chunks of multiples of 50Hz (e.g. 100 or 300 samples at 1ms) are not exact multiples of the excitation frequency. This results in a sliding phase of the measured spectral component if not corrected:
![[image_20250901-4.png]]


However, this can be easily compensated, since we know the exact frequency measured by the FGC slave:

![[image_20250901-2.png]]



## Set all DCCTs to zero and look at spill

logbook entry: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/4298669

## 50Hz automatic controller

gitlab: https://gitlab.cern.ch/parrutia/sps-ripple-correctors

One shot calibration:
![[image_20250521-1.png]]

## Realistic xsuite model for ripples

- [x] #task Update xsuite ripple model with realistic ripples for the quads, dipole and sextupoles ✅ 2025-06-24

dir: 0_Tools/sloex/studies/circuit_by_circuit_ripple.ipynb

Approx. ripple: 2mA per circuit.
Nominal currents:
- Quads: 1.8kA
- Dipole: 4.8kA 
- Resonant sextupole: 77A 
- Chromatic sextupole d: 62A 
- Chromatic sextupole f: 38A

- Assume all ripples are in phase!

Local test for debugging: 50Hz ripple on qf with relative amplitude 1e-5. The spill is more that 100% modulated, showing bursts with a strong second harmonic.

![[image_20250618.png]]

The phase space also looks correct:
![[image_20250618-1.png]]

Proposed experiment:
- Ripple each of the different relevant power converts: mb, qf, qd, lse.
- For each of them, the ripple should be equivalent to a few mA.
- Do it for 50Hz and 100Hz.

**Initial experiment**:
- 50Hz ripple for all relevant converters: qf, qd, mb, lse, lsd, lsf at 1 mA, 5 mA, 10 mA

![[image_20250625.png]]

![[image_20250625-5.png]]
![[image_20250625-1.png]]
![[image_20250625-2.png]]
![[image_20250625-3.png]]

Conclusions: 
- qf is significantly dominant (5x qd and a 100x + for others).
- At 5mA in qf, the spill is already non-linearly modulated, introducing a 100Hz. component.
- mb, lse, lsf, lsd remain negligible even at 10mA.

**Realistic spill**

- Add effects to all circuits for 1mA and 5mA
- Add also 100Hz component?
- Maybe easiest to do a peak finding at the DCCT level and use these to extract the realistic ripple?
- Compare EBC on and EBC off



## Commissioning 2025

### Test April 4th

logbook: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/4229307

### Test March 31st

Start time of test: 20250327, 9:40

logbook entry: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/4223752

Test of Mar 31st:

![[image_20250331-1.png]]

![[image_20250331-2.png]]

![[image_20250401.png]]

![[image_20250401-1.png]]

![[image_20250401-2.png]]

![[image_20250402.png]]
## Data analysis project 2024

dir: 1_Projects/sps_pc_investigations

Features:
- Preceding cycle
- BSI.1K: 0, 50, 100, 150 and 164Hz -> amplitude, phase, freq. itself
- DCCTs QF, QD, MB 0, 50, 100, 150 and 164Hz -> amplitude, phase, freq. itself
- 50Hz freq measured from grid
- Controller gains and phases
- Extracted intensity
- Dump time

- [x] #task Follow up on tasks  from SPS pc investigations 🔼 📅 2025-01-03 ✅ 2025-01-23
	- [ ] UCAP node for controller
	- [ ] Look at data for MBIs
	- [ ] Look at data at Flatbottom
	- [ ] Look at data for MD1
	- [ ] If one uses the gains from the DCCTs and compares them to the gain used for the QF during slow extraction, do things add up?

### Observations cycle-by-cycle



### Offset between SFT and others?

It's coming from the longer flattop

![[image_20250122.png]]
Longer trend, for different cycles:
![[image_20250123-1.png]]

![[image_20250123-2.png]]

### Seasonal trends

![[image_20241125-7.png]]

![[image_20241125-8.png]]

![[image_20241125-9.png]]

![[image_20241125-10.png]]

![[image_20241125-11.png]]

![[image_20241125-12.png]]

### Principal components

![[image_20241125-13.png]]

![[image_20241125-14.png]]

![[image_20241125-15.png]]

![[image_20241125-16.png]]


### Using qd ripple to predict needed gain

#### 50Hz

![[image_20241125-3.png]]

![[image_20241125-2.png]]

![[image_20241125-1.png]]

The spill ripple is high when the MSE of the prediction is high, suggesting that the qd ripple is an even better predictor than the controller gain.

![[image_20241125.png]]

#### 100Hz

![[image_20241125-5.png]]

![[image_20241125-4.png]]

![[image_20241125-6.png]]

### Phase relations

![[image_20241216.png]]

![[image_20241216-1.png]]

![[image_20241216-2.png]]
## Check if any PC phase spectrum has the weird phase shape that BSI has

dir: 1_Projects/SPS/operations/sps_power_converters_slawg_20230829_extra

![[image_20240603-21.png]]

Not really, but ls8 is very suspicious again...

![[image_20240603-30.png]]

![[image_20240603-29.png]]

![[image_20240603-22.png]]
![[image_20240603-23.png]]
## Analysis ripple at flatbottom

At flatbottom, the ratio of signal to noise should be higher on the ripple components.

Still, the perturbation may be equally small, so not observable...

## Analysis of power converters when current regulated at min.

- [x] #task Analyse SPS power converters measurement when converters off 🔼 📅 2024-05-29 ✅ 2024-06-03

- You can check the logged data on the 17.4.2024 between 00.30 and 01:30. The mains tripped at 00:45 and were restarted at around 01:10.

dir: 1_Studies/SPS/operations/sps_power_converters_slawg_202406

I will compute the measurement margin relative to their flattop value:

![[image_20240903-4.png]]

![[image_20240903.png]]

Indeed, the LSEN has some strange behaviour, but we are still taking in the order of 1 milliampere?

![[image_20240903-2.png]]

![[image_20240903-6.png]]

![[image_20240903-3.png]]


It does look like the perturbation at flattop is visible, compared to the baseline noise from the power converters off. But the margin is actually not that high:

![[image_20240603-5.png]]

![[image_20240603-7.png]]

![[image_20240603-8.png]]

Sanity check:
![[image_20240603-10.png]]

From other magnets, lse8 has a lot of signal compared to the rest:

![[image_20240603-11.png]]

![[image_20240603-12.png]]

Sanity check... It even has more noise at 164Hz!!!!

![[image_20240603-13.png]]

lse8 is supposed to be off: 'LSEN.42402/LOG.I.MEAS#value'


At injection energy the ratios are somewhat similar:

![[image_20240603-14.png]]

![[image_20240603-15.png]]

Plot all together:

![[image_20240603-16.png]]

![[image_20240603-17.png]]

![[image_20240603-18.png]]

![[image_20240603-19.png]]

Resolution seems to be around 2e-4 Amp:

![[image_20240603-20.png]]

Does lse8 correlate more strongly with bsi after the event?


## Analysis with GTK during event

- [x] #task Look at GTK data during the moment when things go wrong 📅 2023-11-06 ✅ 2023-11-02

notebook: https://swan-k8s.cern.ch/user/paarruti/notebooks/SPS/operations/sps_power_converters_slawg_20231102.ipynb

![[Pasted image 20231102091650.png]]

![[Pasted image 20231102092014.png]]


![[Pasted image 20231102105350.png]]


![[Pasted image 20231102105318.png]]


## Analysis with GTK before and after event

notebook: https://swan-k8s.cern.ch/user/paarruti/notebooks/SPS/operations/sps_power_converters_slawg_20230929.ipynb

GTK files: /eos/experiment/na62/user/p/piandani/EBC_20230803/


![[Pasted image 20230915153834.png]]

## Analysis during summer 2023

notebook: https://swan-k8s.cern.ch/user/paarruti/notebooks/SPS/operations/sps_power_converters_slawg_202309.ipynb

The event happens precisely at: datetime(2022, 5, 12, 9, 34, 50) local time

![[Pasted image 20230824092540.png]]

![[Pasted image 20230828152820.png]]

- Check if ripple is present during entire spill uniformly -> Yes, it is. The same is true for 50, 150, 200 and 300Hz. For me, this suggests a change in beam dynamics since it's an amplification through all components, or a wideband filter has broken
![[Pasted image 20230816113148.png]]
It looks like the 250Hz component comes from the detector itself, which doesn't change:
![[Pasted image 20230816113221.png]]
This suggests that the BSI is not responsible for the increase (i.e.) change in gain.

Historicals:

![[Pasted image 20230821153653.png]]
![[Pasted image 20230821153701.png]]
![[Pasted image 20230821153715.png]]

![[Pasted image 20230821153724.png]]

![[Pasted image 20230821153751.png]]
![[Pasted image 20230821153800.png]]
![[Pasted image 20230821153808.png]]

Histograms:
![[Pasted image 20230821170749.png]]
![[Pasted image 20230821170756.png]]
![[Pasted image 20230821170804.png]]
![[Pasted image 20230821170812.png]]

Same computation before LS2 (July 2018). What are the units?

![[Pasted image 20230821171154.png]]
![[Pasted image 20230821171201.png]]

![[Pasted image 20230821171207.png]]

![[Pasted image 20230821171216.png]]



When computing the mean spectrum before and after the event this is what we get:


It looks quite clear to me that a wideband shift has occurred for frequencies larger than those correctible with autospill (approx. 25 Hz). The autospill portion comes mostly from momentum (i.e.) dipoles and would therefore not be amplified by a quad/sextupole issue.
![[Pasted image 20230816133545.png]]

We may compare three moments in time, one recent. Note that the sampling frequency is different for the recent shot:

![[Pasted image 20230822152334.png]]


The mean macrostructure remains mostly unchanged, while the variance increases substantially. Again, beam dynamics related to tune speed or quadrupole issues seem like the main explanations:

![[Pasted image 20230816133857.png]]

Comparison:

Before: 22:00-23:00 20231105
After: 17:22-18:22 20230513

![[Pasted image 20230828095628.png]]

![[Pasted image 20230828095637.png]]


![[Pasted image 20230828092733.png]]
![[Pasted image 20230828100132.png]]

![[Pasted image 20230828092746.png]]



I check the correlation between the quadrupole ripple phase and the spill ripple phase. The correlation seems to become weaker after the stop:

![[Pasted image 20230816174627.png]]

![[Pasted image 20230816174635.png]]

![[Pasted image 20230816174644.png]]

I compare all relevant converters for 50, 100 and 150Hz phases:

![[Pasted image 20230821132130.png]]

![[Pasted image 20230821132139.png]]

![[Pasted image 20230821132149.png]]

After change:

![[Pasted image 20230821165006.png]]
![[Pasted image 20230821165014.png]]

![[Pasted image 20230821165023.png]]

Comparison between BSI and GTK during an empty-bucket channelling setup, so that different ripple sizes are probed:

![[Pasted image 20230817174835.png]]

I think the controllers are really overfitting to the 50Hz on the BSI when applying their correction:

![[Pasted image 20230818161727.png]]
Note of caution: there are 336 BSI shots and only 242 GTK shots


## Analysis before summer 2023

swan notebook: https://swan-k8s.cern.ch/user/paarruti/notebooks/SPS/operations/11-12052022_sps_pcs.ipynb
codimd (all circuits): https://codimd.web.cern.ch/bZv3k7e_TAWO0cXvZKOrhA#

### 'The event'

During the beam stop on 2022-05-12 between roughly 4am and 8am something changes and the spill becomes much worse at all relevant frequencies:
![[Pasted image 20230815171656.png]]
![[Pasted image 20230815171704.png]]
![[Pasted image 20230815171716.png]]
![[Pasted image 20230815171725.png]]
In my opinion, the effect looks like a multiplicative factor since it increases both the amplitude and the spread. Is it by a similar amount?

Losses and extracted intensity seem to stay unaffected, so this reduces the number of beam dynamics culprits.

![[Pasted image 20230816141158.png]]

![[Pasted image 20230816141205.png]]

### QF

We must be careful with this circuit since it's used for ripple correction

![[Pasted image 20230706114002.png]]

![[Pasted image 20230706113838.png]]


![[Pasted image 20230706113422.png]]

![[Pasted image 20230706113602.png]]

### QD

![[Pasted image 20230706113947.png]]

![[Pasted image 20230706113816.png]]

![[Pasted image 20230706113415.png]]
![[Pasted image 20230706113612.png]]

### MB

![[Pasted image 20230706114019.png]]

![[Pasted image 20230706113910.png]]

![[Pasted image 20230706113428.png]]

![[Pasted image 20230706113622.png]]


# Resources
[Talk on SPS power converters](https://indico.cern.ch/event/675564/contributions/2764930/attachments/1564576/2464821/SPS_Power_converter_stability.pdf)
[Basic theory on vacuum chamber shielding](https://inspirehep.net/literature/156969)

# Meetings

- [x] #task Check with Charles on measurement of SPS DCCT noise. 🔼 📅 2024-03-20 ✅ 2024-04-24

## IPP 202505

- [x] #task Prepare a couple slides for IPP on SPS power converters. 🔼 📅 2025-05-19 ✅ 2025-05-22
## 20241203, chat before JAP

Charles:

```

I have checked the quadrupoles configurations in the past months and I can give you the exact time stamps of the config changes:

- The quadrupoles ran in normal configuration (SQF/SQD) from July 3rd  2:59pm until the November 11th 3:28pm
- Between November 11th 3.39pm and November 19th 11:32 am, the quadrupoles config was SQF/SQS (SQS replaced SQD)
- Since November 19th 11:36 am until now, the quadrupoles config has been SQS/SQD (SQS replaces SQF)
```

## 20240711

- [x] #task Invite Foteini, Stephane, Hannes, Kostas to SLAWG meeting on Thursday. ⏫ 📅 2024-07-08 ✅ 2024-07-08

indico: https://indico.cern.ch/event/1424650/



- To check: wide-band noise could come from RF? Kevin told me that they had this issue due to some space charge issues. In that case, spill quality would be intensity dependent.
- Priority: get the second spill monitor logging its data too
- [ ] Can we have a live monitoring the 200MHz spill component with OTR-PMT?
- [x] Follow-up on the servo spill issue: 
	- is the idea to put the feedforward on the servo power converter?
	- is the idea to inject harmonics using this device?
- 

- [x] **Test if the controllers are introducing wide-band noise**: (i) offset the phase, (ii) scan gain -> observe impact on BSI wide-band **(Pablo)**
- [x] **Request NA62 data precisely during the change in quality** **(Pablo)**
	- Not available due to bad spill quality -> trips
- [x] **test DCCTs with power converter off**  (**Charles, Quentin**)
	- See presentation
- [x] **Activate logging in ccde of RPSMQ.BA3.SQF2/MEAS.V.AC_HZ (Francesco)**
 - [x]  **Action: Verena to try and contact Federico Roncarolo or Stefano Mazzoni** **in case of problem.**
	 - See presentation

Actions:
- DCCTs corrections directly for sloex?
- Jaesper Nielson follow up 
- Send info about Bergoz
- Test: switch off one equipment after the other BSI, servo spill
- Servo fast converters decommissioned
- Check dispersion at location of quartz crystal

- [x] #task Contact Jesper Nielsen and ask about possible events that could have added electrical noise to the network on May 12th 2022. 🔼 📅 2024-07-26 ✅ 2024-07-29

## 20230928

- [x] #task Circulate meeting minutes 🔼 📅 2023-09-29 ✅ 2023-09-29

- offset the phase of the compensation in the corrector and see if wide-band gets worse (or even turn it off)
- na62 data during the change
- log reference of the quadrupoles
- It is hard to know in the DCCT if something is measurement noise or real ripple
- Can we check Raul's logging and put in ccde
- Find out noise baseline with power converter off
- On-going slow extraction related R&D for precise power-converter measurements
- 

## 20230829, SLAWG ripple 

- [x] #task Look at Roberto's FFTs ⏫ 📅 2023-09-15 ✅ 2023-09-04
- [x] #task Compare phases between 50Hz and 100Hz phase for same power converter 🔼 📅 2023-09-15 ✅ 2023-09-21

slides: 

TODOs
- Compare BSI to GTK
- Could not find quad currents before LS2
- Add logging of BSI phase at 50, 100, 150 and 300 Hz
- Add logging of reference current for QD, LSEs, LSD, LSFs and LOs.
- LSA trims during that time? Chroma, sextupole strength, momentum ramp -> No relevant trims (checked in LSA history)
- Check the normalised extracted intensity and losses. Change in beam dynamics should be visible.
- Why was there a change of name in the device logged in NXCALS?

## 20230824, coffee with Roberto

8:50 am to 14:26 pm on 20220512

![[Screenshot from 2023-08-24 09-42-56.png]]

22:05 20230511 to 8:08 20230512

![[Screenshot from 2023-08-24 09-45-17.png]]

11:46 to 18:22 20221305

![[Screenshot from 2023-08-24 09-59-35.png]]



## SLAWG 20230704
https://indico.cern.ch/event/1305433/?note=241652

- [x] #task Check if phase of ripple on converter DCCTs compared to spill constant 🔼 📅 2023-08-29 ✅ 2023-08-21
- [x] #task Check 100 Hz on QD before and after LS2 (no active ripple compensation before and after LS2) 🔼 📅 2023-08-29 ✅ 2023-09-05
- [x] #task Check OTR vs BSI phase shift variations (we already know ripple is real as NA62 report improvements when BSI used) 🔼 📅 2023-08-29 ✅ 2023-08-23
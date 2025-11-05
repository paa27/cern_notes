links: [[SPS]]
tags: #hardware 

Responsible: Federico Roncarolo

Optical transition radiation monitor

# Resources

My initial presentation triggering the request: https://indico.cern.ch/event/1258136/
David's presentation on implementation: https://indico.cern.ch/event/1249708/
David's EDMS on DAQ: https://edms.cern.ch/document/3160611/
Federico's EDMS on functional specs: https://edms.cern.ch/document/3091057/ 

# Notes

NXCALS, slow acquisition: SPS.BCSPILLSPS.BA2:RawDataSlowLogging#rawDataSlowInt

- The PMT voltage goes 0-3000 (operation 1000 with screen out). BI app launcher -> BHV204L -> add new device -> cfv-ba2-bse
- The timing for the device is in FESA -> cfv-ba2-bse -> LTIM -> Delay
- When looking in the time domain, as a rule of thumb do not let the voltage go under -1 V. You can take a look at acquisitions in the FESA navigator
- The acquisition for the spill in FESA: SB.FastSpillChannel1
- Fast acquisition: SB.FastSpillChannel1

# Studies

## Generating 200MHz component

- [x] #task Analyse data from OTR-PMT to check 200MHz component ⏫ 📅 2025-08-27 ✅ 2025-08-29
- [x] #task Follow up with Roberto about GTK/OTR-PMT test 🔼 📅 2025-09-05 ✅ 2025-09-30

**Test performed on 2025/23/09**

Dpps to scan: 3e-4, 1e-4, 0, -1e-4, -3e-4, 5e-4

- Disable RF 200MHz off
- Disable EBC
- Trim total voltage 200MHz
- 100kV on cavity 1

original data path: /eos/experiment/na62/user/p/piandani/FFT_2022/
Scanned param in LSA: SpsLowLevelRF/DpOverPOffset




**Test performed on 2025/13/08**

- Chunk length 20 ms
- Separation 500 ms
- Delay: 2.4 s
- Chunks 4
- Phase offset 20 deg
- Vary dpOverPOffset to go into EBC mode

acquisition script: 200MHz_component/vfc_hd_spill/sw/python/gui.py
data: 1_Projects/SPS/otr_pmt_analysis

Effective voltage comes out to 150kV (given the phase offset of 20deg and the nominal voltage of 500kV for each cavity)

Dpp scan:
![[image_20250829.png]]
Reference FFTs:
![[image_20250829-2.png]]
FFTs for EBC on:
![[image_20250829-3.png]]

# Electronics

## Meeting David 1502023

vme=virtual machine environment
dds=digital data storage
adc=analog to digital converter

- offload rate 20Mbyte/s max
-  16 bits per bin, with rate resolution 14 bit, effective 9.5 bit.
- 2 ns windows, i.e. 500MHz sampling rate is the standard
- Using this data: 10x10 ms chucks takes roughly 5 s to off-load, since 500MHz gives 50Msamples=100Mbytes. 

- slow spill fesa development starting soon
- transfer from fesa to ucap takes time.
- max for current project 800 MHz, maybe 1 GHz. Limits come from oscillator. Cable will limit.
- 8 ns precision on initial timing with global clock.
- dblm is decoupled from otr.
- the 800 MHz component can be observed by down-converting the RF signal with a mixer and filtering afterwards.
- At some point the PMT physics will introduce a low pass filter, and we will also have Poisson noise from not having enough counts.

## TODO

- bandwidth requirements for fast monitors?
- down-sampling amplitude is ok, but phase is difficult.
- Full spectogram future?
- how do we stop the system?
- maybe use number of triggers, similar to to wire scanner.


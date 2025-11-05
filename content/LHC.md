links:
tags:


# Resources

[LHC Long Shutdown Schedule](https://lhc-commissioning.web.cern.ch/schedule/LHC-long-term.htm)

Path to commissioning procedures: https://cernbox.cern.ch/files/spaces/eos/project/a/abt-group/Sections/BTP/LHC-Commissioning-Procedures

- Could we get a place with schematics? Maybe directly a jupyter notebook that downloads the optics-repo and can easily plot/find stuff?
- It might be helpful to have a gitlab with linked documentation?

LHC injection system: http://lhc-mp-review.web.cern.ch/documents/LHC-DR-InjS.pdf

# Studies

## Loss maps during asynchronous dump

BLM variable: "LHC.BLM.ACQUISITION/Logging"
ASD 2025: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/4245402
ASD 2024: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3997962
ASD 2023: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3760945

studies: 1_Projects/LHC/
## Proton commissioning 2025

### TCDI alignment




## Ion commissioning 2024

### 20241105

Need to re-align: tcdih.87606 -> https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/4178111 
- Realigned: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/4178133
- Opened gap: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/4178138
- Verified: 
Need to re-align tcdiv.87804 -> https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/4178124
- Realigned: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/4178137
- Opened gap: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/4178142
- Verified: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/4178151


### 20241104

summary: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/4177188

Wrong gain on BCT -> sigma not well estimated.

- Open issue on cern-general-devices for exponent not being read correctly for BCTFI

TCDI validation
- repo: https://gitlab.cern.ch/abt-optics-and-code-repository/commissioning-tools/tcdi_validation/
- datadir: /eos/user/f/fvelotti/Areas/lhc_injection

~~~python
PATH_SIMULATIONS: "/eos/home-f/fvelotti/data_validation_2022" #q26_optics
storage_path: "/eos/home-f/fvelotti/data_validation_2023"
measured_emittance: 2.3e-6
transfer_line: "ti2" #ti8
plane: "hor" #ver
bct: "tt60" #tt40
timing_user: "SPS.USER.LHCPILOT" 
intensity_cut: 4.0e+9 #min intensity to measure
amplitude: 5 #knob for amplitude (fixed)

ti2_calibration:
  tcdiv.29011: [5.68e-9, 5.57e-9]
  tcdih.29049: [6.83e-9, 6.43e-9]
  tcdih.29206: [2.54e-9, 2.53e-9]
  tcdiv.29233: [4.97e-9, 5.14e-9]
  tcdih.29464: [3.85e-9, 4.15e-9]
  tcdiv.29508: [3.82e-9, 3.8e-9]
ti8_calibration:
  tcdih.87606: [7.78e-9, 8.07e-9]
  tcdiv.87644: [6.48e-9, 6.43e-9]
  tcdiv.87804: [7.72e-9, 7.89e-9]
  tcdih.87822: [7.74e-9, 6.89e-9]
  tcdih.87939: [5.84e-9, 5.94e-9]
  tcdiv.88121: [3.64e-9, 3.6e-9]
collimator_blms:
  ti8:
    tcdih.87606: "SP.BLMI.87611.LLI_TI8"
    tcdiv.87644: "SP.BLMI.87649.LLI_TI8"
    tcdiv.87804: "SP.BLMI.87808.LLI_TI8"
    tcdih.87822: "SP.BLMI.87827.LTI_TI8"
    tcdih.87939: "SP.BLMI.87947.LLI_TI8"
    tcdiv.88121: "SP.BLMI.88125.LLI_TI8"
  ti2:
    tcdiv.29011: "SP.BLMI.29016.RLI_TI2"
    tcdih.29049: "SP.BLMI.29053.RLI_TI2"
    tcdih.29206: "SP.BLMI.29210.RLI_TI2"
    tcdiv.29233: "SP.BLMI.29234.RLI_TI2"
    tcdih.29464: "SP.BLMI.29468.RLI_TI2"
    tcdiv.29508: "SP.BLMI.29513.RLI_TI2"


~~~

rbac-authenticate -l

14695 cycle time
13970 injection time

## FEI interlock limits on TI2

I investigate what kick error is acceptable for each bending element in TI2.

dir: 1_Projects/LHC/current_limits_ti2.ipynb

![[image_20240729.png]]

![[image_20240729-1.png]]

Compared to Jorg's back of the envelope calculation, I predicted slightly larger oscillations for the same miskick. Jorg:

![[image_20240729-2.png]]

## Commissioning 2024

### TDI align

![[image_20240317.png]]

TDIA.B1 (L)

![[image_20240317-1.png]]

TDIB.B1 (R)

![[image_20240317-2.png]]

## Ideas for automation?
 
## TCLIA/B validation

- Open collimator limits: equip state application
- 
## LHC dump

- The knobs for the aperture checks on the dump channel have been renamed:
	- LHCBEAM1/APER_TD...
- checklist.cern.ch
- xpoc: for dumped beam shape

## LHC injection

### LHC injection kicker

#TODO:
- [x] Put the kicker limits back to where they were

- IPOC explorer to see the kicker waveforms and see whether the beam came through.
- MKI8: beam 2, MKI2: beam 1


### LHC injection steering

tricks:
- the steering for ti2 and ti8 is done via the sps yasp.

Collimator centroid computed from LHCCollimator/RequiredAbsPositionFunct
	87606: 1.65
	87822:  1.2
	87939: -1.19
	87644: -0.15
	87804: -0.4101
	88121: 1.98
![[Pasted image 20230412162428.png]]

![[Pasted image 20230412162438.png]]

One can check injection oscillations with the LHC injection quality check app.

Steps:
- Flatten injection oscillations
- Open collimator app and blm app
- Use sps collimator scan app: https://gitlab.cern.ch/acc-co/sps/beamtransfer/sps-app-py-collimator-scan/-/blob/master/sps_app_py_collimator_scan/gui/root_pane.py
- Open transfer line loss monitors
- start scan with a minimum of -5.5 and a maximum of 7.


### LHC ring collimators




## SPS extraction

codi: https://codimd.web.cern.ch/9Nhu96VsThGyf90oXoNyKQ#

- Setting up with steering with yasp.
- Select nominal optics
- Select timing 100 ms before end of the cycle
- Load the reference without bump and compare it to bump on to see leakage of ~1mm
- error in acq 11:59, wrong point at 30 mm


### SPS extraction kicker

The kicker script is run by first installing it as a module and then

~~~
python -m kicker-wf-scan
~~~

User: SPS.USER.LHCPILOT





## LHC collimator setup

- Load the generator application
- Load equip state application
- Load collimator status display
- Load LSA

- We will go group by group and set up in the following order:
	- Limit nsigma
	- warning nsigma
	- threshold function
	- energy-dependent threshold: only dump if bigger than val
	- move the collimator
- Check in the collimator application if all collimators are green, warnings are fine.

Tricks:
- Vertical collimators: left is top, right is bottom
- Sotware trigger needs to be checked for both and then unchecked for PRS.
- The SPS ccm needs to be opened to look at the transfer lines into the lhc.


# Meetings

## LMO 20240925
- Replacement of damaged cold compressor on Tuesday morning.
- Recovery of cryo expected this evening.
- MD block starts Thu 23h.

## LIBD meeting 30/05/2023

indico: https://indico.cern.ch/event/1232040/

- Tests with circulating beam assigned to me.
- [x] create sprint for lhc commissioning next year






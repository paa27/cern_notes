links: [[PS]], 
tags: #op #md 

# Notes

- CodiMD link: https://codimd.web.cern.ch/jEtT9GhTTYma114d9uBqBA#
- Responsible: Thomas Kramer
- gitlab repo (branch pablo): https://gitlab.cern.ch/mfraser/simple-scan/-/tree/pablo
- Set the voltage to the same voltage to other users other than SFTPRO. Preferably the minimum voltage DFA254: 5kV for all steps and max is 20.1 kV for first step and 30kV for the rest of steps.
- Reset voltage is half of the set voltage.
- Capabank has no active discharge so it is not a problem to repower it.
- Issue with PFN aqn, it takes 1 extra cycle to update
- Capabank half life is 14 s.
- DFA hand-optimised settings from 2021: https://be-op-logbook.web.cern.ch/elogbook-server/GET/showEventInLogbook/3311903
- DFA optimiser settings from 2022: https://be-op-logbook.web.cern.ch/elogbook-server/GET/showEventInLogbook/3535301

# TODO

- Get a set of constraints at a lower level of implementation so that we cannot fully destroy the hardware on accident.
- Calibration table by scanning every 1kV.
- The minimum voltage seems to be 8kV for the DFA254 instead of 5kV.
- It took roughly 40 seconds to go down from 30kV to 5kV.
- Aquisition#kickStrengthAcq is one cycle behind.

## Issues with SPS dampers

issue: Thursday, September 15, 2022 11:40 AM

[https://issues.cern.ch/browse/APS-9749](https://mmm.cern.ch/owa/redir.aspx?C=nafVOqssA9fe22f4WrLjcYxJsTXGRqWzwwy7lveqzPlA4GAlAJfaCA..&URL=https%3a%2f%2fissues.cern.ch%2fbrowse%2fAPS-9749)

- F16%POS% (TT2 BPMs)
- TT10%BPCL% (TT10 BPMs)
- TT10%BCT%
- SPSQC/spsTotalInjectedIntensity

- Can we see anything by putting it in s. 

The same pattern repeats with intensities for all horizontal trips:

![[Pasted image 20220915181410.png]]

First intensity reaching SPS degrades, then trip happens.

For vertical trips everything is much wilder.

Typical signature of a trip:

![[Pasted image 20220920110000.png]]

Our guess is that something goes wrong in the ring, which messes up the timing of the dfa kick.

I plotted correlation plots between two BPMs, which in some sense give us the initial position and angle of each shot, island by island. After the DFA the difference is clear:

![[Pasted image 20220920142401.png]]

![[Pasted image 20220920142439.png]]

Matt told me to take a look at the PFNs, see if they fire or we can see something in their timings.

- PE.KFA4/BatchAcquisition#kickStrengthAcq
- PE.KFA13/BatchAcquisition#kickStrengthAcq
- PE.KFA21/BatchAcquisition#kickStrengthAcq
- PE.KFA71-V/Acquisition#kickStrengthAcq, ~#acqCNano

- PE.BFA9P-V/Acquisition#kickStrengthAcq
- F16.DFA242S1-V/Acquisition#kickStrengthAcq
- ~254~S1-S5

links: [[SPS]], [[Empty bucket channelling]]
tags: #procedure

# RF-controls

## Procedure

Drafted by: Gregoire Hagmann

![[EBC 1.pdf]]

## Checklist of timing changes

Descriptions for each change in document above

- [ ] LSA -> `SA.TWC200_NCO.C*/ControlPPM#amForce` -> disabled
- [ ] LSA -> `SA.TWC200_NCO.C*/ControlPPM#amSlipEnable` -> disabled
- [ ] LSA -> `SA.TWC200_NCO.C*/ControlPPM#slipStacking` -> enabled
- [ ] LSA -> `SA.TWC200_NCO.C*/FTWSources#diffH1Slippage` -> WR_SLIP1
- [ ] LSA -> `SPSFrfRef800/RF*NCOControl#diffH1Slip` -> WR_SLIP0
- [ ] LSA -> `SPSFrfRef800/RF*NCOControl#slipStackingEnable` -> enabled
- [ ] LSA -> `SA.NCO_CG*.BC/ControlPPM#slipStacking` -> disabled
- [ ] RF App all -> Timing -> `SX.SlipStackingStart` -> enabled. delays: 0, 10 ms. reference: SX.S-FTOP-CTML
- [ ] RF App all -> Timing -> `SX.LoopFreeze` -> enabled. 2 ms
- [ ] RF App all -> Timing -> `SX.LoopUnFreeze` -> enabled. delay: 1 ms

All of the above should be already in for normal operation, since they are transparent. To finally activate EBC:

- [ ] Working set -> Cavity control 800MHz -> `SX.RFFB800C1-0-5` (TWC800-1 RF on 2) -> enabled, delay: 4470 ms

Comments:
- In Greg's original implementation `SA.TWC200_NCO.C*/ControlPPM#slipStacking -> disabled` and `SA.TWC200_NCO.C*/FTWSources#diffH1Slippage -> MEM_MAP` but this seemed to make the 200MHz system still follow the slipstacking offset. Giulia and Arthur decided to change these two settings, making the 200 MHz system follow `SA.dFrevSlip.G2`, which is kept at 0. See this presentation for the perturbation on the beam dynamics: https://indico.cern.ch/event/1296821/

# Beam-dynamics control

- To change the RF voltage (minimum of 0.2 MV and maximum of 0.7 MV): LSA -> `TWC800CAV1/VOLTAGE` . Play with the voltage values at ctime 4461 and 9239.
- WARNING: Using the total voltage instead now: LSA -> `TWC_800/TOTAL_VOLTAGE`

![[Pasted image 20230727093927.png]]

![[Pasted image 20230727094020.png]]

- To change the RF frequency offset: LSA -> `SA.dFrevSlip.G1/Function#functionData`. Play with the frequency values at ctimes 4470 and 9240.

![[Pasted image 20230727094330.png]]

![[Pasted image 20230727094358.png]]

# Ripple-reduction procedure

- [ ] Start by ensuring that the 800MHz cavities turn back on at the desired timing. For this, set the frequency offset to 0 and observe the fBCT. A small amount of beam should be re-captured and not extracted from the ring.
- [ ] Scan the frequency offset towards the resonance, with a step size of one bucket height at a time (notebook to compute step size: https://swan-k8s.cern.ch/user/paarruti/notebooks/SPS/empty_bucket_channelling/RF_channelling_first_numbers.ipynb)
- [ ] At some point, we will stop capturing beam and the 50Hz and 100Hz ripple should be substantially suppressed. If one keeps going, the extracted intensity will go down again, reaching a minimum when empty bucket and resonance are perfectly aligned. If one keeps going even more, the extracted intensity will go back to its nominal value still with some ripple suppression. Full landscape at V=0.2MV:

![[Pasted image 20230727141310.png]]

plot obtained from: https://swan-k8s.cern.ch/user/paarruti/notebooks/SPS/empty_bucket_channelling/MD_OP/MPC20230620.ipynb
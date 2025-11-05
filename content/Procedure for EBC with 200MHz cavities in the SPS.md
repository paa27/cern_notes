links: [[SPS]], [[Empty bucket channelling]]
tags: #procedure 

# RF-controls

## Checklist of timing changes and descriptions

- [ ] LSA -> `SX.TWC200_RfOff2.C*` -> disabled. Description: Keeps 200MHz system on until the end of the cycle
- [x] LSA -> `SA.TWC200_NCO.C*/ControlPPM#slipStacking` -> disabled. Description: disables dfrev function for 200 MHz system
- [x] LSA -> `SA.TWC200_NCO.C*/FTWSources#diffH1Slippage` -> MEM_MAP. Description: 200MHz system follows the memory map settings
- [x] LSA ->`SX.SlipStackingStart` -> enabled. triggerType: single. Description: unknown
- [x] LSA-> `SX.RFFB800C*-0-7` -> outEnable: True. Description: turns off 800MHz system at start flattop
- [x] LSA -> `SX.RFFB800C*-0-5` -> outEnable: False. Description: Do not turn 800MHz cavities back on at flattop.
- [ ] LSA -> `SX.VoltJumpEnable/Settings` -> delay: 2.8 ms. Description: This is a hack by Giulia. It gives us 0.35 ms w.r.t. nominal settings to change the voltage of the 200MHz system before it goes in counterphase. Needs to be coordinated with `TWC200/TotalVoltage` (see Beam-dynamics control below)
- [ ] LSA -> `SX.VoltJumpDisable/Settings` -> delay: 100 ms. Description: We let the beam debunch for 100 ms and then bring the voltage back in-phase for EBC. Needs to be coordinated with `SpsLowLevelRF/DpOverPOffset` (See Beam-dynamics control below)

Comments:
- The procedure above is a workaround of the original procedure used in the 2022 implementation. When following the old procedure, the 200MHz cavities interlock as soon as `TWC200/TotalVoltage` is trimmed during counterphasing. According to Giulia and Greg, the cavities should be following a scalar value and not the function. To be followed up with Arthur.


# Beam-dynamics control

- To change the RF voltage we use LSA -> `TWC200/TotalVoltage`. If the value goes below (3MV partial counterphasing will be used). Points must be added with respect to `SX.VoltJumpEnable` at -0.35 ms and -0.05 ms, and one close to the end of the cycle. One can then play with the voltage:

![[Pasted image 20230727105444.png]]

![[Pasted image 20230727105502.png]]

- To change the RF frequency we use LSA -> `SpsLowLevelRF/DpOverPOffset`. Points must be added with respect to `SX.VoltJumpDisable` at -10 ms and -9 ms, and one just before the end of the cycle. Then one can play with the offset:
![[Pasted image 20230727105924.png]]

![[Pasted image 20230727105911.png]]


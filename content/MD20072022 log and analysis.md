links: [[MDs 2022]], [[Empty bucket channelling]]
tags: #md 

- Make list of trims to revert back!!!
- Measurement -> MD -> SPS Beam monitor

Tasks:
- No extraction:
	- Calibration between PA.FREV and DpOverPOffset.
	- Alignment of bucket and beam via fBCT.
	- Test of alignment both for 200 MHz and 800 MHz cavities.

MD notes

- The PMT voltage goes 0-3000 (operation 1000). BI app -> BHV204L
- The timing for the device is in FESA -> cfv-ba2-bse -> LTIM -> Delay
- dpOverpoffset of 2.2e-3 is good alignment with buckets. Seen at 1544
- Turn off bunch rotation at 1547
- The average of the PMT should not be above 200 mV (units of the data is in mV).
- Turn on bunch rotation 1558
- Add Giulia to the credits!!

MD log:

- Linearised momentum (deleted points, linear ramp from 400-400.5)
- Voltage settings to run 3MV, 1MV, 0.3MV, 0.03MV (?)
- Moved the phasejump to 400 ms.
- Turned off 200MHz and turned on 800MHz
- Moved phasejump to 300 ms.
- I decrease the speed of the momentum ramp to prepare for extraction with 800 MHz.

data for fBCT: /user/spsscrub/2022/sps_beam_monitoring/sps_beam_monitoring/data/fbct_ring/SPS.USER.SFTPRO2
data for settings: $AFS_WORK/op/rfdisplacement/ScanResults/2022-07-20

# Analysis

The momentum compaction factor agrees within 1 pct with the expected from theory, eta is 0.001842

![[SPS_eta_momentum_compaction_1660308173.png]]
links: [[MDs 2022]], [[SPS]], [[Empty bucket channelling]]
tags: #md #measurement 

logbook: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3539746
- [x] Ask Giulia to send me the images and monitor settings (in Nicky's) from last MD. 
- I followed the same recipe from last MD, but I added two extra points to the DpOverPOffset at 4466 and 4470 to move to the new radial position after the loops go off at 4465.
- Expected longitudinal picture more or less:

![[Pasted image 20220421085523.png]]
- There seemed to be trapping at dpp=-0.001 so I increased it to -0.0015 and now the fast BCT looks debunching.
- RF manipulation timeline:
![[Pasted image 20220504160522.png]]
- I get rid off the autospill trim and make a linear one:
	- Momentum at start flattop: ctime: 4460, p=400
	- Momentum at end of flattop: ctime: 9240, p=400.499
- TWC200/TotalVoltage in LSA for adjusting voltage.
	- I add an extra point at 4470 and one at 4485. The initial value was 6.6965
- When making the jump 0, a recapture happens, although not of the entire beam.
- 1354 I adjust the radial offset between 7.5e-4 and -5.9e-4
- 1401 I bring the voltage down to 1MV
- 1408 radial loop 7.5e-4 to -2.5e-4
- Scan with FBCT (kevin has the data):
	- 1430, 4 MV
	- 1431, 1 MV
	- 1434, 6 MV
	- 1443, 0 MV (by phasing)
	- 1446 end meas without extraction
	- directory: /user/spsscrub/2022/sps_beam_monitoring/sps_beam_monitoring/data/fbct_ring/SPS.USER.SFTPRO2
- We revert back to nominal momentum trim
- SX.VoltJumpDisable, Delay 4800, no extraction
- 1609 scan with the wall current monitor.
	- 1609 0.5MV, 116
	- 1610 2MV, 117
	- 1612, 4MV, 118
	- 1613, 6MV, 119 (bad shot, linear ramp between 6 to 4MV)
	- 1614, 6MV, 120
	- 1615, 0MV, 121 (error, can't set with totalV)
	- 1616, 0MV, 122 (with dephasing).
- Now we try extraction
	- We revert and check orbit in yasp.
	- We only allow for 70 ms of flattop to verify. This is done with beam dump kickers.
	- We check losses: Beam loss monitors.
	- I can calibrate for frequency offset by the slipping speed of the bunch in the fBCT.
	-**Remember that NXCALS is in UTC so one needs to sbtract 2h to the times below**
	- Trim on dpOverPOffset (starts at 7.5e-4 before jump):
		- 
		- 1700:33 -5e-4
		- 1701:43 -2.5e-4
		- 1706:55 0
		- 1723:53 2e-4
		- 1726:37 3e-4
		- 1728:34 5e-4
		- 1732:22 0
		- 1733:14 -2.5e-4
		- 1743:31 -7e-4
	- Trim on TWC200/TotalVoltage (in MV, maximum is 7ish)
		- 1637:11 0.5
		- 1702:55 1
		- 1717:19 2
		- 1742:57 6
	- Trim on SX.VoltJumpDisable/Settings (if time at 30 there's channelling, if at 4800 no channelling since the cavities are rephased at the end of the cycle)
		- 1616:37 4800
		- 1652:32 30
		- 1718:15 4800
		- 1720:43 30

## 800 MHz set-up, preparation

- Settings to be found in the working set: RF-spec -> SPS: Timing - Cavity control 800 MHz
- RF on 1 after transition
- RF off 2 after flattop
- We need to use RF on 2 : SX.RFFB800C1-0-5
- RF off 1 end of cycle
- Trim the 800 ratio, VoltageRatio, ACTwc800/VoltageRatio
- Can still use dpOverpOffset, 800 locks to 200.

New protocol:

- We corrected the 200 MHz counterphase settings to those of the operational cycle.
- We enable the 800 MHz cavities at the flattop by turning FALSE SX.RFFB800C1-0-7 and * C2 * as well.
- We make a bump in the voltage program via TWC_800/TOTAL_VOLTAGE
- Turn the 200MHz off with the timing TWC200 RF OFF 2 at 300 ms from start flattop. They are found in WS-> RF-spec -> SPS: Timing-Cavity Control 200MHz -> RF off 2 (cavity 1-6), SX.TWC200 RfOff2.C1-6



### Analysis MD 21042022 and prep for next MD:

link: https://swan006.cern.ch/user/paarruti/notebooks/SPS/rf/MD21042022.ipynb

### BSI

I'm not sure if we are seeing much in the BSI in terms of signal. It's stuck around the 0 mean all the time... We are! Keep reading

![[Pasted image 20220502122326.png]]

I think the 50 Hz component is problematic. Looking at the amount of 50 Hz when there's no beam it seems like this component going up or down depends on the relative phase between the instrument ripple and spill ripple. On the other hand the 100Hz does seem to track the extracted intensity (the legend shows the number of bins over which I summed in the FFT):

![[Pasted image 20220503131131.png]]

In a more general fashion, I compute the 20 largest peaks of the FFT for each shot and flag with a red vertical line the shot where there was no beam. We can see that the 100 Hz line looks like a good marker since it only appears when there's beam. Other lines like 50, 150, 250 and 350 don't show this behaviour:

![[Pasted image 20220503135922.png]]

As I said the 50 Hz correlates in the opposite direction (we should look at what happens to the phase).

![[Pasted image 20220503143033.png]]

The 100 Hz does get well reduced:

![[Pasted image 20220503131706.png]]
![[Pasted image 20220503131717.png]]
![[Pasted image 20220503143041.png]]

The dpp offset seems to be quite important:

![[Pasted image 20220503143840.png]]
![[Pasted image 20220503143857.png]]

In terms of the phase distributions I don't see any clear pattern:

![[Pasted image 20220503141823.png]]

Maybe I need to do a more rigorous analysis like the one I did for the PS.

Anyway, let's drop the 50 Hz component and work with the 100 Hz and normalise to the total extracted intensity and to the dc component (see if they are related first) 

For large ranges it doesn't really work:

![[Pasted image 20220503144524.png]]

For smaller ranges the relationship is somewhat linear

![[Pasted image 20220503144530.png]]

Correcting for extracted intensity does not change much:

![[Pasted image 20220503145611.png]]
![[Pasted image 20220503145618.png]]

Given the sweep speed and the cavity voltage how big is the expected bucket w.r.t the shift in dpOverPOffset? I feel like we should start to trap some beam. In principle, yes. The bucket is quite close to the beam, less than a full bucket height for some of the settings.

![[Pasted image 20220503165122.png]]

We can express it as a ratio:

![[Pasted image 20220503165532.png]]

I can calculate the expected slippage of the phase given a chosen jump in $\Delta p / p$. It does not look like dephasing accounts for not trapping, unless the dephasing occurs in some other fashion. This is bc of what we see in the plot below. The dephasing is very small for the shots that are very close (small bucket height offset):

![[Pasted image 20220504141751.png]]

As a check, I plot the 100 Hz component at different moments in the spill (split the spill into 10ths) and it seems to remain quite constant for all shots so taking the component from the entire spill looks reasonable:

![[Pasted image 20220504152804.png]]

This is the same plot for shots with no beam:

![[Pasted image 20220504152949.png]]


### Wall current monitor (fBCT)

Even for the case with no voltage, the debunching doesn't look that good at all (probably because the momentum spread is too small)

![[Pasted image 20220504173449.png]]

For the case with channelling we have something like this:

![[Pasted image 20220504173511.png]]

We can use the fBCT to measure what the average momentum is doing. This can be achieved because the time offset variable relates to the momentum offset simply via:

$$\frac{d\phi}{dt} = h\omega_0 \eta \Delta p/p$$, so, by computing the time derivative of the phase slip, we can recover the time evolution of the momentum (with the units of $h\omega_0\eta$). This allows us to reproduce a plot that was very useful in the PS (in that case produced via the mean x displacement in the BGI, see [[Channelling no Sloex in the PS]]):

![[fBCT_mean_dpp_1660649247.png|300]]

![[fBCT_std_phi_1660649247.png|300]]

The time profiles look like this:
![[fBCT_v_0_MV_1660649246.png]]

![[fBCT_v_1_MV_1660649246.png]]

![[fBCT_v_4_MV_1660649246.png]]

![[fBCT_v_6_MV_1660649246.png]]

The difference in final displacement approximately follows a sqrt law:

![[Pasted image 20220707115240.png]]

in simulation I can vary the total momentum spread of the beam and get an idea of how the centre of mass evolves
![[dpp_mean_sim_4MV_width_scan_1660649796.png|300]]

In measurement, it looks like the beam takes around 1s to complete the bucket turning for a voltage of 4 MV, so let's see what that corresponds to in terms of momentum spread.


From this scan, using a factor 5-10 reduction seems reasonable. Now I perform the scan in voltages with this number into account:
![[mean_and_std_sim_voltage_scan_rf_displacement_1660664489.png]]

More voltages:

![[mean_and_std_sim_voltage_scan_rf_displacement_1660666292.png]]

We can plot the final difference (we expect a shift of 1 bucket height):


![[final_dpp_vs_v_sim_in_area_rf_displacement_1660666327.png]]
![[total_dpp_rf_displacement_sqrt_dependence_1660666322.png]]




## 800 MHz

- RF on 1 after transition
- RF off 2 after flattop
- We need to use RF on 2 : SX.RFFB800C1-0-5
- RF off 1 end of cycle
- Trim the 800 ratio, VoltageRatio, ACTwc800/VoltageRatio
- Can still use dpOverpOffset, 800 locks to 200.
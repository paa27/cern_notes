links: [[RF Phase Displacement]]
tags: #md

logbook: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3645252

- Reference with bunch rotation acquired.
- I increase the POPS ramp to 0.3 Gauss/ms and move the MRPOS to 2.5
- I take shots in this setting (until 9:51). Both reference with bunch rotation and RF displacement blow-up with burst half length 15, 1 period, amplitude 170, init_frev 476920. Scan voltage from 0 to 70.
- Revert to no ramp to perform RF displacement 'noise' extraction (9:59).
- Delay the excitation to 1280, which is 960 + 320
- It works great! Let's do a couple quick scans. Repetition period and gain (RF voltage). Starting 10:14 Losses are too high, let's quit for now.
- Maybe we can do a trial to smooth out the spil (10:26).
	- Bring pops to 0.2 Gauss/ms
	- Bring MRP to 0.
	- Try to smooth out the spill.


![[Pasted image 20230209092551.png]]

![[Pasted image 20230117131257.png]]





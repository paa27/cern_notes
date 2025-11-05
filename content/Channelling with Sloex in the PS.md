links: [[PS]], [[Empty bucket channelling]], [[Sloex]]
tags: #experiment #md #measurement 


Channelling with sloex in the PS
===

PS Cycle: EAST_21_T8, destination PS_DUMP (but remember to power BHZ with negative current!)
MD6186


- We can locate the tune resonance by measuring the tune and frequency (f_rev) at two radial loop positions (with the B-ramp off) and then extrapolate into Q=1/3. 
- Can I make an opapp where you can visualize the empty bucket as a function of radial loop position and also draw the beam assuming certain momentum spread?
- Can we make the speed up so large that particles jump on the other side without getting extracted?

# Important

- We need to program the first dipole in F61 to steer the beam into the EAST dump. Pulsing with a push into saturation at the end of the spill.
- 

# Notes

- RF timing tree: PAX.TREEH8
- Debunching timing PAX.R4VMOD1 ctime=952.470
- Group 1 and 2 used for 10MHz, a few cavities in both groups.
- QSE ramp: ctime=926-1015
- XSE ramp: 980-1081
- Cavities are working at h8 by default
- POPS plateau start=882 ms, duration=720 ms, B=11395, Bdot=0.105
- f_RF before debunching 476760 Hz
- PAX.EPLH8, end of phase loop, ctime=1500
- To enable the spare bit 13 for the hardware bypass: WS->Longitudinal->LL_MD-> PAX_PLIPROG
- We found out that there is still some big contribution at the revolution frequency in the spill, see [[PS Irrad (R2E) Detectors and Measurements]]. It is coming from the debunching process not being fully accomplished. See: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3417222
- 

![[Time structure at FREV through the EAST spill.png]]

- I expect this to have a modulating effect on the spill, where we will see h_rf +- h1 and all harmonics. Result of simulation:

![[Pasted image 20211111180107.png]]

# Measurements

- Scan RF frequency until we see some capture in the tomo. We can do this for a couple voltages. We should expect that we need to be further and further as we increase the voltage. Bucket height $\sim \sqrt{V}$.
- Acquire on the BGI, at what radial position is the beam extracted? Does this change for channelling? (it shouldn't) We can correlate this with frequency if we are able to move the resonance away and radially steer the beam with the RF on (frequency-position correlation curve).
- Acquire the spill monitor. Can we see the reduction in the 50Hz?
- BLMs... Is there an increase in loses?


# Journal

## 12/10/2021

- What are the PFWs doing? Do we have tune and chroma as a function of time?
- Can we use the 'end of phase loop' timing? Currently at ctime=1500
- Do we have a tomography before and after RF gym?
- Is the internal dump on? Yes.
- Half the intensity in the PSB
- The phase loop timing actually works, but not as well as the hardware one? Offset of 40Hz and more jitter +-3 Hz instead of +-1.
- We can fixe the frequency, we can turn on the voltage, we can move both around
- Samplers #measurement #hardware 
    - We can use the common 'Samples' property and 'samples' field for most adquisition devices
    - The sampler app has the MATH channels, where you can device some function processing by hand.
    - WS -> PS:Sampler
- parse BTV instructions #measurement #hardware 
    - Measure -> BTV (VLC) -> F62.BTV002
    - Steps
        - Camera on
        - Lamp on (check you can see the screen)
        - Screen in (check you can see the beam)
        - Acquire
        - Remember to turn everything off!
- parse BHZ (dipole to direct to EAST dump) instructions #hardware 
    - WS -> EXTRACTION-61 -> F61-F62 ... -> F61.BHZ01.A
    - To direct to targets 540 A
    - To direct to dump -540 A
    - Caution, choosing the direction in the cycle only affects the timings, not the actual destination
    - To wash out hysteresis push to saturation -600 A


- Oasis scope #hardware #measurement 
    - We now have both spill monitor F61.SPILL-DS and F61.BLM008-DS
    - Settings for the scope: 
        - time: 50ms/div, 0s
        - voltage: 7mV/div, 0V
    - The little ruler gives you the chance to do FFTs

- Internal dump
    - WS -> INTERNAL-DUMP -> PX.SD47 (150 ms delay)

- [[Barrier bucket]]
    - WS -> RF-SPEC -> LL_CBFBL (cavity): PAX.SGAPCWB, PAX.EGAPWB (plays barrier bucket or couple bunch feedback to hardware)
    - WS -> RF-SPEC -> LL_BB (barrier) (4 knobs, board output, always playing, the )
    - Beam loading not a concern (3k 1e10, then you should worry)
    - Amplitude 100% is 3kV (for very sharp waveforms), but more like 6kV for something like h8.
    - To start the wavefirm mark both events as true: PAX.SGAPCWB, PAX.SBBCWB

- Set timings
    - GSFSIM and phase loop hardware off ctime 960
    - Voltage goes to 0 at 953
    - Voltage goes back up at 963
    - Must move the close relay timings too!

### Spill quality

Nominal [[Duty factor]], no correction (2.5kHz) #image:

![](https://codimd.web.cern.ch/uploads/upload_89567a8c21da2eb12a4227d7a98108e4.png)
![](https://codimd.web.cern.ch/uploads/upload_28c5f7036a1d829d1f004e42b34f0c73.png)
![](https://codimd.web.cern.ch/uploads/upload_b68c56f45b38876cc77534124ece180d.png)
(x-axis freq [Hz])

## 14/10/2021

We could not get the beam accelerated. It is related to bit 13.

Voltage choice from analytical: V=10kV will give us bucket height roughly 3 stopbandwidths

channelling on
- BLM sum at 8827 with channelling on
- 476830 I can see the channels in the tomo

channelling off:
- BLM sum at 8048-8900 with channelling off
- Intensity extracted around 20k on my monitoring routine

- Jean Michel put the BLMs in the oasis scopes. They are now in PS -> measure -> blm line f61/2/3

- Channelling on (until 14:42)
- Channelling off (at 14:42)
- Channelling on V=15pct, f=476830

## 15/10/2021

### Times

- time code hourminute
- Turning on the cycle (934), no beam
- The beam is here! (1040) Too much radiation
- Add stuff on spill, add stuff on beam dump blm
- vscan (1100 or so), stopped at (1127), f=476835
- fscan (1131), v at 20pcnt
	- Going to 476821 gets me too close
	- At 476855 nice reduction, maybe worth investigating voltage here

- vscan again (1209), fscan too. play around.
- maxvoltage (1218 or so) and fscan, end at (1238). Max voltage (group 2 means 80kV) and frev=476855 Hz gives a nice smoothing.
- Back on shift (1406) with a different data folder 15102021bis
- Cavity on at 100pct (1412),  cavity on at 50 pct and maybe 1 shot at 10pct (until 1442)
- back to reference (utntil 1446)
- I save some files in their own folder for the blm at 500kHz and other frequencies. I start at ctime=1300
- I put the blm at 20 us acquisition. Huge modulation for non-channeling at rounghly 500 x 20us / 2
- Folders with 40k_ns means acquisition frequency 40000 ns. The channeling on is 50pct voltage, f=476855
- Let's try barrier bucket (1559). 
- Saved acquisition at 500kHz for barrier bucket at blm_barrier_chan, just in case we can see the alias for the bunching frequency
- If I assume that the spill  signal is bigger with bigger bunching then my guess is the resonance is at roughly 476808. Hz. Is this reasonable? We can check by comparing the start of the extraction with the initial frequency at debunching.The beam is roughly 70 Hz in width if I assume dpp 0.006 total width and the debunching frequency is 476760. So+-35 Hz is reasonable!
- Radial trim attempt (1645). For a change of 35 Hz (half the stack width), we have a 5 mm trim. I'll trim 2 mm and see what happens. The mrp starts at -2.
- mrp at 0 (until 1706)
- mrp at 2. at 476785 we defintely capture beam. We can fit the bucket way more into the beam. It's great!
- at 476805 and 15 pct gives amazing spill quality.


### Notes

- Resolution in dpp (Assuming 8Hz f-resolution): 7e-4, the 1sigma stopbandwidth is roughly half of this. In fact, this resolution gives us quite a big uncertainty in the $\Delta$ variable of the bucket alignment. For mor details see the computation in: https://swan002.cern.ch/user/paarruti/notebooks/PS/rf/IRRAD_first_tests.ipynb under precision of bucket alignment section.

- BTV61D, to check centered in the dump
- Logbook link: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3392818

Settings for POPS, PFW current measurement in oasis #measurement [[CCC]] #md 

![[Current signals in OASIS.png]]

### Taking a look at data

[[Data analysis Channelling 15102021 and 06102021]]

## 20/10/2021

- Tune measurement to locate the resonance.
- To disable hardware bypass: WS->Longitudinal->LL_MD->PAX.PLIPROG
- The mrp radial loop measurement was turning off because of the PAX.TREV timing. It must be moved backwards.
- To find elements, magnets, it can be found in the layout database.
- I delayed PE2X.MC... timing to pulse everything later
- There are definitely two spill 'configurations' and sometimes we jump from one to another.
- The 10MHz group 2 still contains 4 cavities.

### Tune measurements

Taking all meas:

![[Pasted image 20211020162918.png]]

Resonant frev is 476.81290933421667 kHz

Taking only afternoon meas:

![[Pasted image 20211020162955.png]]

Resonant frev is 476.823673102676 kHz


### Timings

- I take tune measurements at mrp = 2 mm (start at 1000)
- I move to tune measurement with mrp=-2 (start at 1019)
- I take tune measurement with mrp=0 (start at 1041)
- I take tune measurement at mrp= -1 (start at 1330)
- I take tune measurement at mrp=-3 (start at 1337)
- tune meas mrp=-5 (start at 1341)
- tune meas mrp=-7 (start at 1346)
- tune mrp=-9 (start at 1359)
- tune mrp=3 (start at 1405)
- tune mrp=1 (start at 1415)
- Spill quality scans (start 1503)
- Scanning at v 10pct, 30pct, 60pct, f 476820, 476830, 476810, 476800?


## 22/10/2021

- Take a couple reference shots and do a scan on the barrier bucket, maybe also on the 10MHz for very far frequencies

### Timings

- Barrier bucket scan. (ends at 1100.)
- RF bucket rippling. 100-1000 turns = 5000Hz-500Hz

## 03/11/2021

Init delay values:

LTIMs:

-   F61X.SSPILL-TDC-N & F61X.ESPILL-TDC-N for the TDC
-   F61X.SSPILL-EA1-N-4 (700) & F61X.ESPILL-EA1-N-4 (1500) for the Scaler.

### Notes:

- Scaler cannot be subscribed to and the get gives different signals depending on the moment. It can only be subscribed to EAST2!
- The timings don't seems to have much effect on the signal (I moved them around to the end of the spill and it still produced a similar curve).
- The TDC server was still down after the reset.

## 11/11/2021

- We found out that there is still some big contribution at the revolution frequency in the spill, see [[PS Irrad (R2E) Detectors and Measurements]]. It is coming from the debunching process not being fully accomplished. See: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3417222
- I expect this to have a modulating effect on the spill, where we will see h_rf +- h1 and all harmonics. Result of simulation:

![[Pasted image 20211111180107.png]]

- I prepared the settings for Matt here: For weekend MD, logbook link: [https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3417336](https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3417336)


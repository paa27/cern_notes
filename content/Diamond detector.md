links: [[SPS]], [[PS]], [[MedAustron]]
tags: #hardware 

# SPS diamond detector

Contacts: Manuel Gonzalez Berges, Eva Calvo

- The hardware acquires at 650 MHz
- There is a low-pass filter at low level of the system. Could it be removed/adjusted to see other Nyquist bands?
- 1 million samples can be easily streamed via FESA. This would make a bit more than 1 ms.
- Current time window is: 2.4 ms (1.57 Msamples at 650 MHz)
- The trigger of the detector could be delayed wrt the extraction timing.
- Device in NXCALS: SP.BA2.BLMDIAMOND.2, property: Capture
- rawBuf1 is the column needed.
- Closest ele: QNLF.210600
- Device name: [BLMD.210558](https://wikis.cern.ch/display/BEBI/SPS.BLMD.210558+installation+details)

## [[Tasks]]

- Feature request: application with FFT and averaging? With the different available dBLMs?


## Tests

### 26042022

- Scan of delays starts at 9:56
 
- https://wikis.cern.ch/pages/viewpage.action?pageId=144214561
- We see harmonics of 25MHz and harmonics of 56kHz:
- Average over 10 shots:
![[Pasted image 20220426114649.png]]
- Shots in range (Delay 1 second):
```
start = np.datetime64("2022-04-26 10:50:00")
stop = np.datetime64("2022-04-26 11:08:00")
```

gives us a component at 200.3941
![[Pasted image 20220426130755.png]]
Normalised magnitude for this component: 8.789555e-07

Next time boundaries (delay 2 seconds)

```
start = np.datetime64("2022-04-26 11:08:00")
stop = np.datetime64("2022-04-26 12:25:00")
```

norm mag: 1.104891e-06

![[Pasted image 20220426140635.png]]

No beam time:
```
start = np.datetime64("2022-04-26 11:41:00")
stop = np.datetime64("2022-04-26 11:47:00")
```

It's gone!

![[Pasted image 20220426142124.png]]

The RF is also in the individual shots for the beam on case, but sometimes it hides in the noise. Visible:

![[Pasted image 20220426144153.png]]

Not visible:

![[Pasted image 20220426144210.png]]

Comparison:

![[Pasted image 20220426151905.png]]

### 11052022

the dBLM at the ZS:

![[Pasted image 20221124101836.png]]

![[Pasted image 20220511133046.png]]

I take the entire spectrum. It has lots of noise at the lower frequencies:

![[Pasted image 20220511134449.png]]

I can substract one from the other to get the 'beam' contribution

![[Pasted image 20220511134706.png]]

These are the main lines at high frequency:

![[Pasted image 20220511134830.png]]

the dBLM in TT20:

It has less noise at the lower frequencies:

![[Pasted image 20220511140457.png]]

It also has less signal:

![[Pasted image 20220511140514.png]]


#### varying the delay on dBLMs

All timings w.r.t extraction timing and at 1kHz
- I set it to 0 at 18:19
- I set to 1000 at 18:23
- I set to 2000 at 18:29
- I set to 3000, at 18:35
- I set to 4000, at 18:38
- 5000, 18:43
- stop 18:45

TT20 dBLM: ![[Pasted image 20220512171141.png]]
ZS dBLM: ![[Pasted image 20220512171207.png]]

### 12052022

WE change the delays of the dBLMs between 0 and 500 ms between times:

~~~
start = np.datetime64("2022-05-12 09:24:00")
stop = np.datetime64("2022-05-12 09:37:00")
~~~


## Changing delays in dBLMS

- it changes both ZS and TT20
- Fesa navigator
	- cfv-ba2-diamondblm
	- LTIM-.SPS.BLMD.CAPFRZ.BA2
	- With respect to extraction timing


## Signal with TED in?

link: https://swan005.cern.ch/user/paarruti/notebooks/SPS/empty_bucket_channelling/diamond_first_data.ipynb

I find a period on May 7th 2022 where the ted seems to go in and out several times:

- TT20 TED beam stopper position (0=unkown, 1=installation, 2=out, 3=in, 4=transport, 12=between_installation_beam, 24=between_beam_dump, 34=between_dump_transport)

![[Pasted image 20220510133443.png]]

It looks like they had a few shots with beam but also with the TED out, then they went to TED in again.

![[Pasted image 20220510135851.png]]

Not looking good...

![[Pasted image 20220510143445.png]]

I can merge the closest acqstamps and see if there are in fact any shots with ted in and extracted beam.

Nope, there's only one in transitional state:

![[Pasted image 20220510142352.png]]

As a sanity check I take out MD of april 21st 2022 where we extracted into the TED and I can indeed see some extracted intensity when position=3

![[Pasted image 20220510144357.png]]

Maybe something was being acquired on the dBLM then? Nope, the count is 0.

# PS diamond detector








links: [[250 Hz ripple correction in the PS]], [[Channelling with Sloex in the PS]], [[Data analysis Channelling 15102021 and 06102021]], [[PS]], [[PS Spill monitor]]
tags: #measurement #md #simulation 


# TODOs

- [x] Get power converter data for mains and pole-face-winding


# Goals

 (i) linking spectral lines in the spill with power converter current measurements (identify candidates) 
 
 (ii) quantifying what lines are important (I guess 250 Hz) and prioritise efforts to minimise them 
 
 (iii) phase stability of the low frequency lines 
 
 (iv) ideas to compensate... LEQ or installation of dedicated air-coil quad, or simply empty bucket channelling 
 
 (v) effect of vacuum chamber shielding: Do a ripple amplitude/frequency scan to get the linear transfer function.

 # Data retrieval

 These are the important properties needed from [[NXCALS]] for the analysis:

 
- 'w8l', RPAGB.355.PR.RW8L/LOG.OASIS.I_MEAS.DATA#value 
-  'wdni', RPAFQ.355.PR.RWDNI/LOG.OASIS.I_MEAS.DATA
-  'wdnp', RPAFQ.355.PR.RWDNP/LOG.OASIS.I_MEAS.DATA#value 
-  'wdw',  RPAFQ.355.PR.RWDW/LOG.OASIS.I_MEAS.DATA#value 
-  'wfni', RPAFQ.355.PR.RWFNI/LOG.OASIS.I_MEAS.DATA#value 
-  'wfnp', RPAFQ.355.PR.RWFNP/LOG.OASIS.I_MEAS.DATA#value
-  'wfw': RPAFQ.355.PR.RWFW/LOG.OASIS.I_MEAS.DATA#value 

- qse: 
- main units: 
~~~
"PR.BMEAS-B-ST/Samples"

~~~

Alex gave me these to take a look at:

![[Pasted image 20220209180140.png]]

 # Main units investigation

 #eureka : We can remove the background by subtracting the reference current!

 link: https://swan003.cern.ch/user/paarruti/notebooks/PS/operation/ief_spill_quality.ipynb

 
Spectral lines:
![[Pasted image 20211123172659.png]]

![[Pasted image 20220208104009.png]]
So from this log-log plot one can generate sinusoids of correct amplitude by taking a given peak, multiplying it by two (because of the negative freq) and multiplying it by the POPS main field to get the amplitude dB.

Goals:
 - Characterise all important lines in the main units compared to the spill.
 - Find out how to go from B-field meas to tune. 

## BXSCINT

The average spill composition for Oct 25-30 2021 (Frequency domain):

![[Pasted image 20220201165315.png]]

## BLM008

The average spill composition from Oct 25-30 2021 (Frequency domain):

![[Pasted image 20220208095041.png]]

# PFWs

link: https://swan003.cern.ch/user/paarruti/notebooks/PS/operation/pfw_signal.ipynb

First analysis with 43 shots:
![[Pasted image 20220209121854.png]]

Same thing, but subtracting the reference function instead of a linear fit. So that we are more exact. Pretty much the same outcome:

![[Pasted image 20220209171545.png]]


![[Pasted image 20220209112750.png]]

![[Pasted image 20220209115020.png]]

More data:

![[Pasted image 20220209171353.png]]

Time domain:

![[Pasted image 20220209172004.png]]

Transfer matrix at EAST flattop energy with PFWs:

![[Pasted image 20220210180239.png]]

Spectrum in tune:

![[Pasted image 20220216112035.png]]

# First attempt using TDC

link: https://swan002.cern.ch/user/paarruti/notebooks/PS/rf/transfer_functions_playing_around.ipynb

The TDC is the 10 kHz electronics hooked to the N2 scintillator in the transfer line

I take the one shot from the TDC and I play around with smoothing away the big frequency peaks and looking at the remaining transfer functions:

![[Pasted image 20220201154310.png]]

It's probably wiser to start with the original and remove the peaks:

![[Pasted image 20220201154403.png]]
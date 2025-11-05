links: [[PS Spill monitor]],
tags: #hardware , #measurement 


# Concept 

in collaboration with IRRAD, we are provided with fast spill data from their detectors

# Contact

Ruben Garcia Alia

# Detector details

Diode:

* Vanessa

* Thickness: 300 µm

* Active area: 300 mm2

* Bias voltage: +110V

* Leakage current before test: ~ 14.5 µA

Preamplifier:

* CIVIDEC 20dB C1HV0089

* Certified gain: 21.9dB

Setup details:

* The diode was wrapped with Al foil to shield it from light and from electromagnetic noise. A single layer of Al foil was placed on each side, i.e. front and back of the diode.

* The wrapped diode was placed in a “sandwich” between two square carton holders with a square opening in the center to avoid placing the carton in front of the active area. The two carton holders were taped together with Kapton tape on the sides.

* The diode sandwiched between the holders were placed on a plastic support, the connector of the diode facing downwards.

* The plastic support was fixed on the movable table denoted IRRAD-7, installed in the IRRAD zone 1.

* The preamplifier was placed on a cable rail close to the ground under the movable table to keep it as far as possible from the beam. Therefore, a cable of about 1.5m was necessary to connect the diode on the table to the preamplifier close to the ground. Since we didn’t have a micro-dot/sma cable of this length, a short microdot/sma cable of about 1feet was connected with an SMA-to-BNC connector to a BNC cable

# Meetings

# 5/11/2021
* There is a 1MHz cutoff from the amplifier
* Have a look at spark for parallel processing


# First tests

codiMD: https://codimd.web.cern.ch/spLTReYsSCykFPWTF9ER0Q

relevant SWANs:  

https://swan005.cern.ch/user/paarruti/notebooks/PS/rf/IRRAD_first_tests.ipynb

https://swan002.cern.ch/user/paarruti/notebooks/Repos/henontrack/notebooks/analyse_ps_chan_first_irrad_tests.ipynb

you can find the first PS beam data we took at IRRAD in this folder:

[https://cernbox.cern.ch/index.php/s/5XlVxD1DKjijBP9](https://mmm.cern.ch/owa/redir.aspx?C=GxbBzEBbGko5ShNvQTS0wgc91erYM7cr8mVEpeQ15d-LYbs7SKDZCA..&URL=https%3a%2f%2fcernbox.cern.ch%2findex.php%2fs%2f5XlVxD1DKjijBP9)

Datadir: /eos/project/r/r2e/Test_Campaigns/2021-11_IRRAD/


In the sub-folder 'oscilloscope' are stored single data frames obtained with the oscilloscope for three different positions of the centre of the detector with respect to the centre of the beam: 15mm, 12mm and 10mm. Each frame contains one full spill, i.e. 0.5s with a sampling frequency of 200MS/s. You can see the oscilloscope picture in .png format where the facility trigger is at the very left. The trigger data are stored as xxx_Ch1.csv and the beam data as xxx_Ch2.csv.

 
Then, the data taken with the digitizer are stored in different 'run' sub-folders and the details about different runs can be found in the IRRAD_logbook file. The digitizer data contain many data frames corresponding to the longest possible acquisition window, i. e. 1.835ms and the sampling frequency of 1GS/s. These data were obtained in self-trigger mode, so there is no time reference of the facility trigger. Any time the digitizer is ready and the signal is above trigger level (100 ADC counts here) the frame is acquired. Hence, in the data files you have 1.835ms long pieces of different spills, randomly taken in time.

## Setup

https://indico.cern.ch/event/1099820/contributions/4627337/attachments/2356894/4022236/211201_IRRAD_test_campaign_Emriskova.pdf

![[Pasted image 20220106153804.png]]

![[Pasted image 20220106153922.png]]

![[Pasted image 20220106153934.png]]



## Oscilloscope



I take a look at 15mm (shot 3) and 12 mm (shot 6) files as a quick check.

10mm oscilloscope:

![[Pasted image 20211105131646.png]]

Same oscillo, time and freq domain:

![[Pasted image 20211105135337.png]]
![[Pasted image 20211105135406.png]]

Digitizer shot (peak)

![[Pasted image 20211105165552.png]]

Digitizer different shot:

![[Pasted image 20211105170101.png]]

![[Pasted image 20211105170046.png]]

New data has different trigger (later to avoid the initial spike), so we must be careful when comparing. Here I use new data only:

![[Pasted image 20211110094042.png]]

### 20 ms acquisitions 

delay 0 ms:

![[Pasted image 20211110095806.png]]

delay 100 ms:

![[Pasted image 20211110095500.png]]

delay 200 ms:

![[Pasted image 20211110095825.png]]

delay 300 ms:

![[Pasted image 20211110100053.png]]

delay 400 ms:

![[Pasted image 20211110100231.png]]

### 100 ms acquisitions

![[Figure 4.png]]

We can clearly see the beam harmonics (a bit too well?), we are supposed to be debunched!!!

![[Figure 1.png]]

If we tajke 50 ms snapshots at 3 different parts of the spill it looks like the contribution of the RF does go down (although not the cleanest):

![[Figure 1(2).png]]

### Noise spectrum:

300 ms acquisition, huge peak at 3.1 MHz, big peak distribution at 1MHz, big peak at 3kHz and a bunch of others in different places: 

![[Pasted image 20211110152131.png]]

Comparison with a beam shot, it really does look like we can see the beam harmonics, but a bit too well?

![[Pasted image 20211110155010.png]]

Here same thing in linear scale:

![[Figure 1(5).png]]

Result of shot with noise substraction vs no noise substraction:

substraction:

![[Figure 1(3).png]]

no substraction:

![[Figure 1(4).png]]

Small impact, if anything.

## Digitizer

I see some big variation from shot to shot, but I guess this makes sense as we expect strong modulations from the slow DC component? Could also be related to the coarse frequency distribution? But the power still needs to be there!

![[Pasted image 20211110114647.png]]


![[Pasted image 20211110114703.png]]

Averaging shots in the frequency domain really digs out the noise quite a bit. Here I show the 10 mm shots at the 3 different triggers (runs 26, 27, 28):

![[Pasted image 20211110144338.png]]

If we compare a run at 30 mm (run 15), one at 20 mm (run 19) and one at 10 mm (run 27) and the same trigger  we see some differences but the peaks persist:

![[Pasted image 20211110144055.png]]


### Evolution of RF harmonics

Higher shot number indicates later in the cycle. I normalise by the total number of particles in the shot.

![[Pasted image 20211111105457.png]]

![[Pasted image 20211111105859.png]]

![[Pasted image 20211111114820.png]]

### Tune sidebands

![[tune_sidebands.png]]

## Questions

- The start and end times suggest that each measurement takes around 5 minutes. Is this fair to say?
- The noise acquisitions for the digitizer are really short. Can we get a longer shot? There's no resolution left for low frequencies (resolution is 333kHz, average over all shots):

![[Pasted image 20211110172350.png]]

# MDs

## 12/11/2021
#measurement 

First empty bucket channelling tests. Logbook entries from Matt, [[Channelling with Sloex in the PS]]:

[https://be-op-logbook.web.cern.ch/elogbook-server/GET/showEventInLogbook/3418055](https://be-op-logbook.web.cern.ch/elogbook-server/GET/showEventInLogbook/3418055) [https://be-op-logbook.web.cern.ch/elogbook-server/GET/showEventInLogbook/3418061](https://be-op-logbook.web.cern.ch/elogbook-server/GET/showEventInLogbook/3418061) [https://be-op-logbook.web.cern.ch/elogbook-server/GET/showEventInLogbook/3418064](https://be-op-logbook.web.cern.ch/elogbook-server/GET/showEventInLogbook/3418064) [https://be-op-logbook.web.cern.ch/elogbook-server/GET/showEventInLogbook/3418070](https://be-op-logbook.web.cern.ch/elogbook-server/GET/showEventInLogbook/3418070)

One shot (Look at those h8 peaks!), but somehow the spill looks much shorter...

![[Pasted image 20211119155042.png]]

This one looks better:

![[Pasted image 20211119164607.png]]

### Predictions from simulation

![[fspill.png]]

Even better!

![[fspill 1.png]]

Without h1 modulation:

![[Pasted image 20211124135323.png]]

### Measurements

Entire spectrum (scope):

![[Pasted image 20211130162020.png]]

0 voltage:

![[Pasted image 20220204160326.png]]

With fit to peaks included (scope19, voltage 20kV):

![[Pasted image 20211213184334.png]]

![[Pasted image 20211213184834.png]]

![[Pasted image 20211213191049.png]]

The result of the fit gives $t_{std}=2.2 \cdot 10^{-8} s$.

Since we are at h8 this gives $4 t_{std} f_{RF} = 0.33$. Not bad but I hope we can do better... We are not using the max voltage of the machine (40% of total in machine) and we have not optimized the frequency offset either.

For scope17 (voltage 40kV) we get 

![[Pasted image 20211214093652.png]]

$4 t_{std}f_{rf}=0.27$.

A similar calculation


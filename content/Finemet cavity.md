links: [[RF]], [[Barrier bucket]], [[PS]]
tags: #hardware #simulation 


# Contact

Mihaly Vadai

# Specs

- Maximum voltage is around 6kV but it can go down to 3kV if you push the pulse harmonic very high. Anything up to h8 should be fine.
- One voltage polarity creates barrier buckets, the other one isolated buckets.
- A lot of freedom, for example can do a barrier bucket followed by an isolated bucket.
- 3 main parameters
	- Pulse harmonic: wavelength of the voltage pulse
	- harmonic: frequency at which the pulse is repeated
	- voltage.

# Speed-up for channelling

- We can use the barrier buckets for [[Empty bucket channelling]].
-The parameters we have available for us to measure are the voltage V, the ramp rate $\dot{B}$, the main field B, the flattop duration T, the revolution frequency f and the beam energy E. We are interested in the stable phase:

$$\Gamma = \frac{V_0}{V}$$. $V_0$ is the effective acceleration rate in relative energy, which can be calculated via

$$V_0 = \frac{dE}{fT} = \frac{E\beta^2 dB}{f T B} = \frac{E \beta^2 \dot{B}}{f B}$$

This is calculated for typical extraction parameters B=11395 Gauss, $\dot{B}$=0.105 Gauss/ms, f=476800 Hz, E=23.1 GeV, $\beta \approx 1$ to be $V_0$ = 0.45 kV. Thus $\Gamma = 0.075$ for the largest voltage.

Using the linear approximation for the speed up given in [[Empty bucket channelling]], we get K = 6.5, which should provide decent ripple suppression.sps

# Waveform generation

![[Pasted image 20220106110434.png]]

Waveform generation for a conventional digital RF system [135] in the frequency
range up a few 100 MHz is typically achieved by using a direct digital synthe-
sizer (DDS) [136, 137]. The basic structure of a DDS consists of a phase accumu-
lator, a waveform look-up table and a digital to analogue converter (DAC). Most
implementations have a sine look-up table (e.g. [144–150]) in different configura-
tions or, alternatively use a CORDIC algorithm [151], such as [152]. Generating
a barrier bucket requires a wide band waveform with many harmonics, in which
case the previous solutions do not scale well. However, changing the sine only
look-up table of a conventional DDS to a programmable look-up table achieves
a compact arbitrary waveform generator based on the DDS principle. (Vadai's thesis, p. 54)

Clock from beam -> direct digital synthesis (https://en.wikipedia.org/wiki/Direct_digital_synthesis) ->Waveform lookup table -> Digital to analog converter -> cavity gap

# Hardware

The FINEMET is made out of a Fe alloy, which has a combination of amorphous and crystalline structures. The gaps are powered inductively (a bit more like an electromagnet, it's actually a transformer where the beam is the secondary winding) and therefore no narrow resonance needs to be exploited. Of course this will give us a low Q value but an extremely wide band impedance curve:

![[Pasted image 20220106112109.png]]

This proceeding is a good summary: https://accelconf.web.cern.ch/pac97/papers/pdf/8P041.PDF

# #image 

![[Pasted image 20211019115121.png]]

![[Pasted image 20211019115128.png]]

# Phase space, tomography, barrier bucket


![[barrier_voltage.png]]

![[barrier_tomo.png]]

![[barrier_phase_space.png]]

![[barrier_phase_space_colors.png]]
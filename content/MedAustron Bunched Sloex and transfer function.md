links: [[MedAustron]], [[Duty factor]], [[SHiP bunched beams]]
tags: #md 

# TODO

- Tune meas vs. radial loop (betatron core off)
- frev meas vs. radial loop, we already have it
- We need to change df depending of the final radial loop position to get to the same f location.
- Probably test by starting really far from the resonance, big radial loop and then keep getting closer and closer until we capture.
- Is there a low pass filter on the detector?

# Meetings

## 16/11/2021

- Dale asks for shift late january, we will see.
- Dale proposes doing tune measurements early january.
- 6 shifts next year.


# Goal

To reproduce the low frequency ripple suppression of the empty bucket rippling used in MedAustron. 


# Needs

## Script

- henontrack script that simulates the spill. Very similar to the one used for systematic studies of empty bucket channelling (probably with the new conventions used for flash studies for condor submissions).
- Things to do:
	- Think of ways of opening at gap between the stack and the resonance

## MADX

- Proportionality constant between k and Q for fquads and dquads. (from MADX or from document from Mauro)

The design report gives the following numbers:

|               | MQF1      |  MQF2     |    MQD      |
|--------------|-----------|------------|-------------|
| $dQ_x / d\Delta k$ | 2.8      | 2.5        | 1.3   |
| $dQ_y / d\Delta k$     | -1.61 | -1.4       | -3.55 |


From  the MADX files we get:

~~~
mqf1k1 := 0.294816627778;
mqdk1 := -0.509251176667;
mqf2k1 := 0.500167876389;
~~~

This notebook has my own computation that yields very similar results summarized in this plot: https://swan002.cern.ch/user/paarruti/notebooks/MedAustron/measurements/notebooks/Ripples.ipynb


![[Pasted image 20211101152948.png]]

Here the legend shows L for

$$\frac{dQ_x}{Q_x} = L \frac{dk}{k}$$,

which is related to the proportionality constants F in the table by


$$L =\frac{k F}{Q_x}$$,

with k being the non-integrated quadrupole strength (in units of $m^{-2}$).



## Measurements

link: https://swan002.cern.ch/user/paarruti/notebooks/MedAustron/studies/empty_bucket/low_freq_transfer_function_with_ebc.ipynb

- Current as a function of time for fquads and dquads (measurement). Found data from November 23rd gathered for the COSE studies.

The typical quadrupole ripple in units of tune is shown in this plot, both time and frequency domain (3 shots):

![[Pasted image 20211102113754.png]]
![[Pasted image 20211102114854.png]]

- Spill as a function of time measurement (with QIM).

Channelling on (left), off (right), both in time and frequency domain (3 shots):

![[Pasted image 20211102113849.png]]
![[Pasted image 20211102114950.png]]

## Simulation input

Combining the gains from the MADX simulation and the measurements from the power converters, an reasonable perturbation for the tune can be created to feed into the simulations. The created input is only specified at 2kHz, but a signal at the revolution frequency (2.3 MHz) is required for the simulation. Different options are available:

- Linear interpolation in the time domain. It actually corresponds to multiplication by the $sinc^2$ function in the frequency domain according to this article: https://ccrma.stanford.edu/~jos/pasp/Linear_Interpolation_Frequency_Response.html . I will try this first as it seems like the easiest to implement. As expected, we get attenuated side-lobes of the original signal 'contaminating' the spectrum, but they are small (couple orders of magnitude) compared to the main noise, so it should be ok:
![[Pasted image 20211102152023.png]]
The simulation input was stored in a dataframe: df_input_for_low_freq_transfer_function_with_ebc


- Linear sum of sine waves (from the frequency domain). Python implementation:

~~~python
sigma_signal = np.sum(mags*np.sin(2*np.pi*np.outer(tarray, freqs) + phases), axis=1)
~~~

I use this second method in ma_ebc_low_freq_df15kHz_v0p75kV_trial2

### Other options:

- Step function in the time domain. Basically 0th order interpolation instead of linear interpolation.

 
# Simulation

script: henontrack/scripts/ma_studies/ma_ebc_low_freq_transfer_function.py

## First attempt

analysis: https://swan002.cern.ch/user/paarruti/notebooks/MedAustron/studies/empty_bucket/low_freq_transfer_function_with_ebc.ipynb
data folder: ma_ebc_low_freq_df15kHz_v0p75kV

- Not the best... Somehow we are way too close for the bucket on case (look at RHS pink plot having a huge slope in the beginning):

![[Pasted image 20220208162056.png]]
- For the non-bucket case I got a '75 bus error'. It must be related to memory allocation issues. I bet it's because I'm trying to save data on the BPM too often.
- As a way to save the run I'm going to re-run the analysis for the bucket cases, but starting at 300 ms, when the spill looks quite flat.

With the FFT recomputed, it does look like the vacuum chamber has an important effect at starting to suppress ripple, compared to the simulation where the spectrum is pretty much flat:

![[Pasted image 20220208170256.png]]

![[Pasted image 20220208170344.png]]

I adjust the scaling factor by hand:

![[Pasted image 20220209091545.png]]

I can also verify that now the extraction is nice an linear:

![[Pasted image 20220208170409.png]]

***I think we definitely need to get the data with channelling off.***

I also think I need to normalise by the input to get the actual transfer function. Doesn't work:

![[Pasted image 20220208173654.png]] I think since we introduce lower and lower tune ripple amplitudes at high frequency the normalisation breaks down.

## Second attempt

data: ma_ebc_low_freq_df15kHz_v0p75kV_trial2


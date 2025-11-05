links: [[Sloex]], [[Transverse beam dynamics]], [[Longitudinal beam dynamics]], [[Tracking]]
tags: #simulation 

Repo: https://gitlab.cern.ch/parrutia/henontrack

# #idea

- [x] Implement analyser classes that take a specific dataframe as input and perform an operation/plot.
- [x] Add a script for semi-analytic transit time/transfer function computations
- [x] Add 'random septum' class for simplified extraction simulations. See [[Bernoulli slow extraction, random model]].
- Implement easy computation of lattice parameters via madx. See example here using ptc normal: http://frs.web.cern.ch/frs/mad-X_examples/ptc_normal/

# Relevant theory

- Concerns about number of particles to simulated: [[Poisson limit]]
- Generation of particles: [[Distributions]]
- Possible use of a random extraction model: [[Bernoulli slow extraction, random model]]
- Longitudinal tracking in [[Longitudinal beam dynamics]]
- Caution! I define the normalised sextupole S based on the conventions of M. Benedikt's k2 definition for sextupoles!!! Madx and xsuite differ by a minus sign.
- 
# Timings
On my local computer

![[septum_timings.png]]

![[timings_lattice 2.png]]
## CPU v. GPU

Tested on the SWAN CUDA gpu.
gpu lxplus-gpu

### Lattice (no RF):

![[Pasted image 20220826103351.png]]

Verify same curve with more steps (this shouldn't have an effect):

![[Pasted image 20220826103519.png]]

### Lattice (with RF)

![[Pasted image 20220826112755.png|500]]

## Implementing phase advance from sextupole to septum

There is an asymmetry between different multiples of 120 deg.

![[Pasted image 20221012144024.png]]

Of course, I had a bug. The problem is

$$\sin \neq \sqrt{1-cos^2}$$

It depends on the quadrant!

![[Pasted image 20221012161322.png]]

Separatrix reproduced great! 

![[Pasted image 20221012163930.png]]

# Xsuite and MADX

A simple benchmarking was performed by initialising particles with a 1 momentum stopband-width like shown here:

![[Pasted image 20221025104007.png]]

![[Pasted image 20221026134808.png]]

A simple aperture was set at the front face of the septum:

![[Pasted image 20221025103342.png|500]]

MADX and xsuite agree greatly, while henon captures the overall shape but not the amplitude detuning:

![[Pasted image 20221025103505.png]]


![[Pasted image 20221025103522.png]]


![[Pasted image 20221025103538.png]]



Transit time:

![[Pasted image 20221026141018.png]]


Xsuite rippling test

![[xsuite_rippling_test_22092022-172831.png]]


# BLonD

 Examples in https://github.com/blond-admin/BLonD/blob/master/__EXAMPLES/main_files/

 The RF noise example EX_03 is quite helpful.

- Blond stores the beam as an attribute for each tracking object (called maps in blond). Henontrack takes the beam as an input to the track method. This can be easily combined by just using the same beam object in both cases.

- Blond uses slightly different naming conventions for the longitudinal coordinates. We can solve this by wrapping the blond beam into a new beam class that includes such attributes as properties (or vice versa). e.g.

~~~python

class NewBeam(blond.beam.beam.Beam):
    @property
    def old_coord(self):
        return self.new_coord

    @old_coord.setter
    def old_coord(self, value):
        self.new_coord = value
~~~

- Probably a new method to go between energy deviation dE (blond coord) and dpp (henontrack) for transverse computations (or the PTC coordinate $p_t = \frac{\Delta E}{p_s c}$. We basically need relativistic beta $\beta_r$ to change between them. $\beta_r$ at each counter step seems to be stored in ```RingAndRFTracker.rf_params.beta[index]```. This also stores the the reference momentum ```RingAndRFTracker.rf_params.momentum[index]```. The tracker takes this from ```blond.input_parameters.rf_parameters.RFStation```, which takes it from ```blond.input_parameters.rf_parameters.Ring```. The latter is probably the best one. If there are multiple stations one gets a ```matrix[n_turns, n_sections]```.
- Finally we need a way of getting back to absolute time when extracting via the septum, a way of unfolding the distribution.


# RFKO

Implementation of monofreq. RFKO device here: henontrack/notebooks/RFKO_islands.ipynb

To get the correct frequency of the exciter, a particle has an oscillation frequency at the RF device given by:

$$f_p = [Q_0 + \delta \cdot Q']f_0 [1 - \eta \cdot \delta]$$



# Meetings

## Meeting with the BLonD team

- How do you deal with particles drifting back one turn? Now they should see the voltage of the previous turn...
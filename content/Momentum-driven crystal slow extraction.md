links: [[Sloex]], [[Crystal]]
tags: #idea 

- [x] #task Prepare a couple slides for Yann's thursday presentation on non-resonant slow extraction ⏫ 📅 2023-11-23 ✅ 2023-11-23
# Concept

The idea to replace septa during slow extraction has been around for a while, giving the possibility to reduce losses at the septum blade. Bent silicon crystals provide a unique way to do this. By pushing particles in a controlled fashion into the crystal surface, particles will get channelled between lattice planes and receive a large deflection kick.

Still, crystals are not efficient enough at providing this kick, since they have a limited angular acceptance as well as a finite potential barrier on their planes, which leads to only a fraction of particles that interact with it being channelled.

A way to ameliorate this problem is by allowing particles to pass through the crystal several times. This can be done thanks to the betatron oscillations inside the machine. in order to get a small angular spread, the optics are tuned so that a strong correlation is present between X and X' (converging or diverging beam). To deal with the finite momentum spread, the dispersion vector at the crystal location is manipulated so that it points in the direction of the betatronic correlation. In this way, one can execute precisely the same method as used nowadays for extraction, by ramping all magnetic strengths in the machine:

![[Pasted image 20231002120110.png]]

The condition needed is:

$$d = \frac{D'}{D} = tan\phi$$
where,
$$tan2\phi = \frac{2\alpha}{\gamma-\beta}=\frac{1}{A}$$
Combining these two we get,
$$tan2\phi = \frac{2\tan\phi}{1-tan^2\phi}$$
$$A = \frac{1-d^2}{2d} \rightarrow d^2 +2Ad - 1 = 0$$
$$d = -A \pm \sqrt{A^2 + 1}$$, which could be used for a matching routine.

The momentum stopband can be calculated in terms of the rms parameters of the beam and the free parameter of the magnitude of the dispersion vector.


## Advantages w.r.t. traditional sloex

- Can remove electrostatic septum
- Can use optics that allow to inject in SPS at higher energy (higher duty cycle ?)
- Can potentially reduce or relocate losses in thicker device?
- Encourages further R&D in crystal tech that could be exploited in other acc projects

# Resources

## Paper

**No septum? No resonance? No problem: A concept for crystal-driven slow extraction**

# Studies

Main directory: /eos/user/p/paarruti/0_Projects/SPS/momentum_driven_crystal_sx

Main conclusions:
- The limiting factor is the dechannelling phenomenon, coming at ~5%, which leads to particles hitting the MST 5 mm blade (some additional shadowing could be pursued)
- Xsuite crystal is ready, distribution generation is ready, simple MST aperture definition is ready, matrix tracking is ready.
- TODO: full xsuite tracking
- TODO: understand better injection aperture limitations (how many sigma? Can we play with the optics to move the momentum bottleneck somewhere else?)
- 

## Linear theory

[[Linear theory of non-resonant crystal extraction]]

## Optics in the SPS

notebook: https://swan-k8s.cern.ch/user/paarruti/notebooks/SPS/crystals/momentum_driven_nr_crystal_extraction.ipynb

I use the LHC q20 optics since they have the largest beta functions and dispersion. Find [here](https://acc-models.web.cern.ch/acc-models/sps/2021/scenarios/lhc_proton/0_q20/) 

We need a location with good phase advance to the MST and with a large beta and dispersion. Here are a few candidates (I only allow a 10 deg deviation from the optimal 90/270 deg phase advance):

![[Pasted image 20231122133739.png]]

For current tests, the q22 optics seems to have the largest dispersion at the existing non-local crystal (TECA.41777) with around 1.6 meters. This could perhaps be enhanced by using the feed-down effect of chromatic sextupoles?



## Preliminary tracking study (dummy crystal)

notebook: https://swan-k8s.cern.ch/user/paarruti/notebooks/SPS/crystals/simulation_momentum_driven.ipynb

- I pick a location that seem to have a decent phase advance and optical properties: lsf.43605

- I design a dummy crystal element for simple tracking, where each regime is defined as uniform distributions with a given mean and width of kick.
	- the model doesn't include losses due to large angle nuclear interactions or partial kick due to dechannelling 

![[Pasted image 20231122134433.png]]

![[Pasted image 20231122134455.png]]

The idea is to track a stopband-width in momentum as it is moved into the crystal... I start with very optimistic (but not crazy) values:

![[Pasted image 20240108184520.png]]



![[Pasted image 20240108183246.png]]

![[Pasted image 20240108183439.png]]

**Ideally one would stick the crystal at the centre of a quad**

The number of kicked particles is (all of them!):

![[Pasted image 20240108184610.png]]

## Real xsuite crystal tracking

Now it's time to move to a realistic crystal in xsuite, which I compare to the dummy crystal tracking for debugging:

![[Pasted image 20240109110350.png]]

![[Pasted image 20240109110440.png]]

Looking good. Now we are ready to do some tracking with this realistic crystal.

![[Pasted image 20240109121556.png]]

The next step is to simulate a real transport to the MST and count the losses there, instead of using the angle as proxy (or alternatively we can transport the MST jaw back? but this requires some knowledge of the momentum distribution). I have now split the tracking into two matrices and can get the kicked beam at the MST:

![[Pasted image 20240109145953.png]]

Now I perform a somewhat realistic simulation, treating the MST as a black body. I put the fake MST on the inside of the machine for the time being:

![[Pasted image 20240109152549.png]]

![[image_20250124.png]]

TODO: Make the beam approach the crystal from the other side and kick down, so that the gap is opened at the MST on the outside instead of the inside.

## Generation of initial correlated distribution

Analogous to resonant chromatic extraction, the particles in the beam are correlated in betatronic amplitude and momentum as they interact with the crystal. Therefore, we can save ourselves some simulation time by already correlating the beam by hand (real xsuite beam shown in red, everything else is compute semi-analytically):

![[Pasted image 20240110183750.png]]



## TODO: Momentum aperture at injection energy

## TODO: how crazy is it to split a quad?

As discussed previously, the momentum driven crystal extraction wants to have a crystal at a location where betx and dx are maximum, i.e. at the center of the f-quad. Is it possible to come up with a split quad arrangement, where a quad is replaced for two quads with half the strength? I wonder if this could be made feasible.

## Crystal parametrisation

Using the Everest crystal from xsuite I characterise the crystal efficiency here: /eos/user/p/paarruti/0_Projects/SPS/momentum_driven_crystal_sx

Here's an example output of the fitting procedure to get the amorphous and channelling kicks. Two Gaussians are fitted:

![[Pasted image 20240115101530.png]]



The idea is to scan the bending radius and the kick angle and see the percentage of the different processes when perfectly aligned with the crystal (best case scenario):

![[Pasted image 20240112173802.png]]

The efficiency must be balanced between dechannelling (bigger for smaller bending radius, i.e. longer crystal for fixed kick) and losses (bigger for longer crystal). **The dechannelling effect seems much more significant for some 200 urad kick, so I would a priori go for a longer crystal with bigger bending radius!!** 

However, the amorphous RMS scattering will increase with a longer crystal so, we must be weary of that effect. Actually... the smaller dechannelling might just come from the wider scattering rms of the long crystals (small bending radius):

![[Pasted image 20240115101426.png]]

For a slightly different comparison, I will fix some value for the spread and calculate the same quantities around the mean of each kick. Indeed in this case the advantage of the longer crystal is not seen anymore:

![[Pasted image 20240115110619.png]]

Something interesting is the following studies:


A. Fix the kick angle, show a heatmap of the kick distributions as a function of bending radius.

![[Pasted image 20240115112628.png]]
As the bending radius is increased (longer crystal to achieve the same kick), the amorphous region slowly widens, as expected.

B. Fix the bending radius, show a heatmap of the kick distribution as a function of kick angle

![[Pasted image 20240115113706.png]]



At this point, I think one would have to simulate



## Impact of ripple on spill quality

We can build an analogous model to chromatic extraction, with the spill rate given by:

$$\frac{dN}{dt} = \rho \frac{d}{dt}x$$

$$\frac{dN}{dt} = \rho \frac{d}{dt}[D\delta + A\cos(\omega t)]$$
$$\frac{dN}{dt} = \rho [Dv_0 - A\omega\sin(\omega t)], \ v_0 = \frac{\delta_{stack}}{T_{spill}}$$

We can say that,

$$A = D \frac{dB}{B} $$

To get the amount of modulation, we may get the ratio between the driving term and the modulation:

$$r = \frac{A}{v_0} = \frac{\frac{dB}{B}T_{spill}\omega}{\delta_{stack}}$$

For the 50Hz ripple in the SPS on the SHiP cycle, this approx. yields:

$$r \approx \frac{10^{-6} \times1\times2\pi\times50}{10^{-3}} = 0.314...$$


The part missing is to compute A, so that we can compare it to the driving term. Indeed, it looks like the orbit error can be seen as the equivalent momentum error:

![[image_20250619.png]]

![[image_20250619-1.png]]

## Kick to MST

- [x] #task Compute a reasonable routine to show the kicked particles at the MST (ideally using the numerical selection inside the crystal). 🔼 📅 2023-11-02 ✅ 2023-10-30




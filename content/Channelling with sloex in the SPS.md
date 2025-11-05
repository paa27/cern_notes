links: [[Empty bucket channelling]], [[Sloex]], [[SHiP bunched beams]], [[SPS]], [[MDs 2022]]
tags: #simulation 

# Scope

Main Goals: 
- Find setting for slow extraction for best ripple suppression and small RF signature.
- Find setting for slow extraction with best bunching.

Side goals:
- Find general dependence between (voltage, df) and bunching (Theory: discover if my semi-analytical calculation holds)
-  Find general dependence between (voltage, df) and speed-up (Theory: discover if my semi-analytical calculation holds)
- Find general dependence between (voltage, df) and beam that stays in the machine (Theory: Discover if Cornelis formula holds)

1. Choose an RF system. e.g. the 200MHz
2. Find the minimum Gamma that it can provide and scan upwards from there in (Gamma, Delta) space.
3. Compute: 
	1. particles left in machine
	2. Bunching from frequency domain
	3. Bunching from time domain
	4. Speed-up during crossing of resonance boundary
	5. Bunching and speed-up from formula
	6. Particles left in machine from formula

# No extraction tests

![[channelling_no_sloex.pdf]]

# Analytical calculations

## With 200 MHz cavity

Notebook: https://swan002.cern.ch/user/paarruti/notebooks/SPS/rf/RF_channelling_first_numbers.ipynb

harmonic: 4620

Phase space at 7 MeV

![[Pasted image 20220131154109.png]]

The stopband is tiny! That's very good, I expect really good bunching. 

The maximum bunching is 95.82%, with a speed of 122 times the nominal speed. The cornelis formula predicts that a large proportion of particles (60%) will not get extracted due to their high speeds. Probably need to prepare a script and actually run the sim.

Smallest $\Gamma$ is 0.0008

The harmonic number is too large for the data processing of the entire spill. It tells me that it need to allocated to much memory and it crashes. Since I know the RF frequency I should be able to work at some alias frequency?

# Thick barrier buckets

Unlike other circular accelerators where special broad band cavities had to be installed for  barrier bucket operation, a special form of these longitudinal potential wells can be generated  in the SPS thanks to the short filling time of the RF cavities with respect to the revolution  period. The standard acceleration system in the SPS consists of four accelerating cavities each of which is composed of either 43 or 54 cells. As these cavities are operated in traveling wave (TW) mode, the filling time, which is 567 ns for the two structures with 43 cells and 712 ns for  the two 54 cell cavities, is much shorter than the revolution time of 23.1 μs. By switching the amplifiers of the TW cavities on and off twice during each revolution period  for some 800 ns, RF wave packages with about 1.4 μs length and a 200 MHz substructure are formed, actually a simple fast amplitude modulation of the 200 MHz RF signal. The RF voltage in the cavity is increasing and decreasing linearly as the group velocity (cf. Tab. A.3) along  
the TW cavities is constant.

# Simulations

# First test

folder: /eos/project-s/sloex/paarruti/henontrackData/sps_first_Gamma_Delta_scan

- Pretty big disaster. I'm pretty sure the initial momentum generation is wrong as indicated by these shots (e.g. shot 11 with $\Delta=0.5$):
![[Pasted image 20220207185445.png]]
- We need to run the simulation for longer. Most of the beam does not have enough time to leave the machine (here shot 3 but it's the case for most):
![[Pasted image 20220207185258.png]]

The perfectly aligned shots are the only ones that look good $\Delta=0$ (shots 3 and 10 and 17)
![[Pasted image 20220207185336.png]]
![[Pasted image 20220207185401.png]]
![[Pasted image 20220207185551.png]]

Fixed! I had to plot the RF on step 0, when the phase is 0. The bunching with full voltage and perfect alignment is around 84 percent. With 10 pct voltage it's 78 pct and with 1 pct voltage it's 70 pct. With 0.1 pct it's 25 pct.

For next trial:
- More turns
- Think if we want to use the alias frequencies to fit the peaks

# Second test

Really successful overall I think!

folder: sps_bunch_speed_Gamma8em4to24em3_Deltam0p6to0p6

- First observation. As expected $\Gamma$ is negatively correlated with the extracted intensity. $\Delta$ is positively correlated which I would not have necessarily guessed. It also looks perfectly symmetric around 0


![[Pasted image 20220210113651.png]]
![[Pasted image 20220210114411.png]]

![[Pasted image 20220210114424.png]]

![[Pasted image 20220210114539.png]]

contours:

![[Pasted image 20220210115249.png]]
![[Pasted image 20220210120350.png]]
![[Pasted image 20220210120400.png]]
I floored the bunching at 0, negative bunchings don't make much sense. Very nice plot:

![[Pasted image 20220210145234.png]]

The spills look fine to me:

![[Pasted image 20220210122637.png]]

The duration of the spill can be assessed by looking at the time needed to extract 1-99th percentile of particles (to exclude the tails):

![[Pasted image 20220707174641.png]]

If one takes even more restrictions, 10 to 90th percentile then all differences vanish (I suspect they are coming from the initial non-adiabatic perturbation):

![[Pasted image 20220707174753.png]]

Let's have a look at the bunch structures:

![[Pasted image 20220210124921.png]]

Ok, lots to deconvolve in this case. I'll split plots by $\Gamma$.

![[Pasted image 20220210130734.png]]

I can further separate shot by shot:

![[Pasted image 20220505181123.png]]

For Richard:

![[Pasted image 20220506134654.png]]

![[Pasted image 20220517150614.png]]


It looks like if our offset is too large (both positive an negative $\Delta$) we can get secondary structures arising. My guess is that they come from particles crossing the resonance and coming back to be extracted. Scatter plots confirm this. 

Momentum distributions, you can see that we somewhat perturb it for very fast crossings:

![[Pasted image 20220210144700.png]]

This plot is really cool! It shows the evolution of the structure as a function of bucket offset:

![[Pasted image 20220210142353.png]]

## Comparison with semi-analytical

I compute these in: https://swan005.cern.ch/user/paarruti/notebooks/SPS/rf/RF_channelling_first_numbers.ipynb

We have analytical or semi-analytical predictions for:
- particles staying the machine
- bunch length
- Speed-up across resonance boundary (related to ripple suppression)

Here are heat maps analogous to the ones produced numerically:

![[Pasted image 20220308104420.png]]

![[Pasted image 20220308104429.png]]

I think a useful way of constraining the semi-analytical prediction is to discard anything where not the entire beam can be integrated across in the bucket (i.e. the beam is too close to the edges). Let's see how I can do that. To deal with it I added a valid flag to the computation. If we can't fit nsigma within the bucket height the flag is set to False. e.g. here:

![[Pasted image 20220308111628.png]]


But if it fits we can set it to True.

![[Pasted image 20220308111710.png]]

So now I will set my computation in a way where I take this into account:

![[Pasted image 20220308112735.png]]
![[Pasted image 20220308112742.png]]

Quite interesting! A final plot could be from the speed-up to compute the number of particles that are extracted:

![[Pasted image 20220308113727.png]]

In reality much more beam is extracted. This is mainly due to the fact that the speed is not constant across the resonant region and that particles may come back on a subsequent libration around the bucket and get extracted.

# bunch length and speed-up convergence test

link: https://swan006.cern.ch/user/paarruti/notebooks/SPS/rf/RF_channelling_first_numbers.ipynb

I decrease the number of particles and the momentum spread to see if we still get a viable result (to speed-up simulation in the future)

dir: /eos/project-s/sloex/paarruti/henontrackData/sps_bunch_speed_convergence_scan

I probably should have extended the momentum spreads to larger values than just shy of a stopband-width... I can always compare it to other scans I've done in the past. I compute both the mean and relative variation (over 3 shots) of the speed-up and the bunching at two different $\Gamma$ and $\Delta=0$:

![[Pasted image 20220413120130.png]]
![[Pasted image 20220413120137.png]]
![[Pasted image 20220413120148.png]]
![[Pasted image 20220413120155.png]]

For bunching, we seem to be robust very quickly, at around 1000 particles and little impact from the momentum spread. I imagine that the stretching in momentum done from the empty bucket channelling has an impact in bringing us close to the stopband-width in practice. I can test this hypothesis by plotting the momentum distributions at the septum.

****

# Ripple injection

link: https://swan002.cern.ch/user/paarruti/notebooks/SPS/rf/RF_channelling_first_ripples.ipynb

folder: /eos/project-s/sloex/paarruti/henontrackData/sps_ripple_50to150Hz_Gamma8em4to24em3_Deltam0p6to0p6

We can re-run the parameter scan above while injecting some ripple on the tune program. We can use this to characterise the ripple suppression as well as seeing whether the bunch structure is perturbed. I take instructive ripple values from M. Pari's thesis in this plot (legend in units of tune):

![[Pasted image 20220211155344.png]]

And this plot (different units but it teaches us the amplitude in the actual machine):

![[Pasted image 20220211155233.png]]

I'll take 3 cases for now: 1e-8, 1e-7, 1e-6. I know that the last one I made up, but I want to keep the order of magnitude scaling... For the frequencies let's take 50, 100, 150.

I replicate this simulation here for the transfer function (clearly the smallest setting is close to saturation, the black line showing the Poisson limit):

![[Pasted image 20220711184043.png]]

Let's try to do the original analysis with a [peak filter](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.iirpeak.html) . I'm not sure what to set the quality factor Q to, which is defined as:

$$Q = \frac{f}{\delta f}$$ for the intensity to decrease by 3 dB. We probably need something quite narrow... In the order of a few Hz. Let's say Q=10 is good. I tried it in [[Signal Processing]] filter section and saw that there was quite a bit of loss of power.

Results are not as nice as I expected... I wonder if it's related to the zero padding of the spill... Cumulatives look ok:

![[Pasted image 20220221161730.png]]
No correlation between $\Gamma$ or $\Delta$ and ripple amplitude:

![[Pasted image 20220221161921.png]]

It seems like we are simply sampling the noise. It might be because we don't have enough particles or because we need a cleaner analysis:

![[Pasted image 20220221173502.png]]

The tune function definitely has the ripples, although the amplitudes seem a bit smaller than what I wanted. Must be some sort of problem with leakage:

![[Pasted image 20220221174147.png]]

So what could we look into? Michelangelo's injected ripples were all too small (maybe not if he was measuring them in units of $\Delta Q / Q$ instead of Q). The linear cut-off is given by:

$$A = \frac{\Delta Q}{\Delta T}\frac{1}{2\pi f} = \frac{Q' \Delta p/p}{\Delta T}\frac{1}{2\pi f}$$

for the SPS this value comes out as 

$$A = 0.0027 \frac{1}{f}$$, which gives $5.3 \cdot 10^{-5}$ for 50 Hz in units of tune. So next time let's inject stuff closer to this limit.

For the analysis I am also considering doing [NAFF](https://github.com/nkarast/PyNAFF) instead of FFT. Let me investigate how that works: it works great on the input but nothing on the output. How close are we to having problems with Poisson stats? Oh no, using the formula from [[Duty factor]] for the Poisson duty factor and the one for the ripple duty factor at 50 Hz with the maximum amplitude of $10^{-6}$ I get that the duty factor will be bigger for the ripple than for the Poisson, i.e. the ripple is washed out by the statistics... So we need more particles! I'm not sure if having several periods helps though. 

I developed a more rigorous approach to treating 'Poisson wash-out' in [[Poisson limit]]. It gives me a number for the total ripple I must inject as a function of number of particles. Using that I can generate the following plot:

![[Pasted image 20220223144743.png]]

As we can see, our ripple of maximum 1e-6 was probably too small (under the 4e5 line). I think that for the next simulation we can go up to 1e-5 in the ripple amplitude (linear) and also do 1e-4 and 1e-3 for the non-linear stuff. For that range we can keep the number of particles at 1e6 and maybe only simulate 1/2 of the extraction (to be decided.). 

I am stubborn and I take a look at the RF off case with the ripples that are 'too small' (I had already ran it so...). The biggest amplitude gives us some hope!

![[Pasted image 20220223152820.png]]

This makes (some) sense, but it should still be too small with the settings we have chosen. Let's actually take a look at the Fourier spectra:

![[Pasted image 20220223154035.png]]

Nothing to be seen... It was probably a fluke that it looks kind of correct.

Taking the observations above I rerun the ripple injection with larger particles, less turns and more particles. folder: sps_ripple_50to250Hz_1em5to1em3_Gamma_and_Delta_scan

Now we start to see some more promising stuff. These are the transfer functions normalised to the reference case for different frequencies:

![[Pasted image 20220301101921.png]]

![[Pasted image 20220301101930.png]]

The first row should be in the linear limit of ripple and the second one in the non-linear limit. Let's do some checks to verify that the simulation ran well:

- Spills look linear?
Mostly yes, but some of the maximum $\Gamma$ shots have some curvature to them
![[Pasted image 20220301110303.png]]
- Spill looks jagged for non-linear case?
At first glance it's hard to see much other than the fact that the variations seem larger for the linear case:
![[Pasted image 20220301111618.png]]
![[Pasted image 20220301111625.png]]

Let's try to nail down case by case:

![[Pasted image 20220301112925.png]]

![[Pasted image 20220301112931.png]]

We can clearly see the passing from linear to non-linear regime!
- Ripple harmonics appear in frequency domain for the non-linear case?

Yes, and not for the linear:

![[Pasted image 20220301114506.png]]

![[Pasted image 20220301114514.png]]

- Frequency ripple stays above noise?

It does for the non-linear, so we can conclude that the reduction is fair. For the linear, ripple goes down to the noise level.

- Frequency components coming from edges of spill do not 'hide' the ripple?

It seems like the edges die off just before the first injected ripple at 50 Hz. However, it might be a good idea to run the simulation without the trapezium and with a longer momentum spread than the number of turns. For this we might need to design a way of stopping the simulation early if all particles have crossed the boundary.

- Have all particles crossed the resonance boundary?
For the smallest $\Gamma$ this is not the case! So we should ignore those data points.

![[Pasted image 20220301115648.png]]

Since the smallest $\Gamma$ is not really valid, I'd like to do a shot by shot analysis (or maybe all $\Delta$s in the same plot but everything else separate). This is the result of that in frequency domain (the dashed black line is the Poisson limit):

![[Pasted image 20220301160857.png]]

![[Pasted image 20220301160904.png]]

![[Pasted image 20220301160910.png]]

![[Pasted image 20220301160916.png]]

![[Pasted image 20220301160921.png]]

![[Pasted image 20220301160931.png]]

The ripple suppression is nicely seen! I wonder what happens in the non-linear regime, since buckets must be flipping direction when the tune speed is negative... The simple interpretation of channelling between buckets loses some meaning. Indeed the channels flip in direction:

forward: ![[Pasted image 20220301172252.png]]
backwards: ![[Pasted image 20220301172303.png]]

In other words the speed-up is always multiplicative and not additive (as it would be with noise techniques). This is nicely explained in this paper, where one sees that the dipole ripple affects the effectiveness of channelling: https://accelconf.web.cern.ch/e96/PAPERS/MOPG/MOP057G.PDF

In the time domain we can see the same thing, although for the smallest $\Gamma$ things get a bit wild (the faint grey line is the 1-std Poisson limit):

![[Pasted image 20220301164812.png]]
![[Pasted image 20220301164825.png]]
![[Pasted image 20220301164842.png]]
![[Pasted image 20220301164850.png]]
![[Pasted image 20220301164903.png]]
![[Pasted image 20220301164910.png]]

I tried to rerun with higher granularity here: '/eos/project-s/sloex/paarruti/henontrackData/sps_ripple_50n100Hz_Gamma_100pctto1pct_Delta_m2to2'

But too many shots crashed I think. To be looked into more in depth.

![[Pasted image 20220531152910.png]]

![[Pasted image 20220531152929.png]]

After fixing the crash (in different units for the x axis):

![[Pasted image 20220624122815.png]]

![[Pasted image 20220624122824.png]]

## Emittance blow-up

Investigation in https://swan005.cern.ch/user/paarruti/notebooks/SPS/empty_bucket_channelling/RF_channelling_first_numbers.ipynb

For large voltages, the perturbation from the RF can become significant, as the momentum change during extraction is substantial compared to the stopband-width. This can be quantified by the emittance blow-up of the extracted distribution:

![[Pasted image 20220704112358.png]]

Since we know that the average speed-up approximately grows with the square root of the voltage, we might expect these two phenomena to relate via a square root law:

![[Pasted image 20220704112752.png]]

![[Pasted image 20220705131645.png]]

Indeed the agreement is quite compelling. The correspondence with the blowup:

![[Pasted image 20220704132438.png]]

![[Pasted image 20220705131956.png]]

![[Pasted image 20220704133002.png]]

![[Pasted image 20220704131743.png]]

We can estimate the increase in losses from this emittance blow-up by drifting this distribution with a constant electric field. Starting with the extracted separatrix I will move the extraction line inwards by an offset $x_{offset}$, centre the distribution and then apply the following loss conditions. For particles with $x<x_{offset}$ the lost condition is:

$$(x-x_{offset})<x'L$$

and for the particles where $x>x_{offset}$ we are in the septum and will follow a quadratic trajectory:

$$F_x =\frac{dp_x}{dt} = qE$$

$$\frac{dp_x}{ds}\frac{ds}{dt} = qE$$, $$\frac{dp_x}{ds} = \frac{qE}{\beta c}$$, $$\frac{d^2x}{ds^2} = \frac{qE}{\beta c p_o} = \alpha$$
So we integrate twice and come up with the inequality for losses:

$$x=x_o + x'_oL + \alpha L^2<x_{offset}$$

The nominal emittance as a function of time looks like this:



## How far can we place the buckets and still get a reduction?

There is a trade-off between bunching (undesired for normal operation) and ripple suppression (desired for normal operation). Here I try to see to what extent we can exchange one for the other to get a nice ripple suppression without getting the experiments too mad. The data for the first simulations is stored in sps_Gamma_and_Delta_extremes_scan.
****
Ripple suppression looks promising for one full bucket offset but at 5 offsets it's already way too much (I should explore points in between):

![[Pasted image 20220314195331.png]]


![[Pasted image 20220314195340.png]]

I also break down the transfer functions by Delta to give a bit more insight. Here I only show the ones at 50 Hz since there are too many:

![[Pasted image 20220314195436.png]]

![[Pasted image 20220314195452.png]]

Here we go:
![[Pasted image 20220315095807.png]]

It's probably interesting to generate longitudinal phase space plots to get an idea of the dynamics (at least more intuitively).

# Phase space deformation

- For large voltage case the spill becomes less and less square and more triangular. Why is this? Need to investigate. Is it because of the perturbation of the RF on the initial beam distribution?! I am not turning it on slowly. Let's run an experiment to check this in a dedicated jupyter notebook: https://swan001.cern.ch/user/paarruti/notebooks/SPS/rf/adiabatic_turn_on.ipynb

Indeed, a non-uniform distribution appears:

![[Pasted image 20220303123438.png]]

The effect can be further reproduced for the simulation settings (V=6MV , **momentum width 1/10th of nominal**), ramp in 1 turn:

![[Pasted image 20220303153121.png]]

What happens if we ramp over many turns? No blow up, but distortion still there (less pronounced. This was a ramp over 10000 turns)

![[Pasted image 20220303153803.png]]

Indeed, the voltage ramp is correctly following: ![[Pasted image 20220303145159.png]]

An important question is how big these oscillations are w.r.t the stack width. Let's calculate that from the longitudinal Hamiltonian, which for the single cavity case can in general be represented by (see [[Longitudinal beam dynamics]]):

$$ H = \frac{\lambda}{2}p^2 - \omega^2(\cos q - \Gamma q)$$, in some pair of canonical coordinates (q, p) in the longitudinal phase space. 

Now we want to know the amplitude of the oscillations for a set of trajectories within the momentum distribution width $p \in (p_0, p_0 + \Delta p)$ . For this we can simply compute an initial range for the Hamiltonians: $H \in (H(0, p_0), H(0, p_0 + \Delta p))$. We then compute the amplitude of the momentum oscillation for those initial conditions. Solving for p and setting $\Gamma = 0$ (Otherwise trajectories simply grow):

$$p = \sqrt{\frac{2}{\lambda}(H + \omega^2\cos q)}$$. Let's ignore anything tricky inside the buckets (we don't need it anyway) and realise that the max and minimum will simply occur when $\cos q = \pm 1$. So we finally get:

$$p_{\pm}= \sqrt{\frac{2}{\lambda}(H \pm \omega^2)}$$, we can get the oscillation amplitude by subtracting the two extrema and dividing by 2:

$$\Delta p = \frac{p_+ - p_-}{2}$$

After way too much fiddling around than I expected I implemented this equation in this [notebook](https://swan001.cern.ch/user/paarruti/notebooks/SPS/rf/adiabatic_turn_on.ipynb). As an example look at the cyan trajectory and the black limits. They agree very nicely!

![[Pasted image 20220304170547.png]]

Note also that if $\omega^2 << H$ (kinetic energy much bigger than potential) we can expand the square roots to get:

$$\Delta p = \frac{1}{2} (\sqrt{\frac{2}{\lambda H}}\omega^2) \approx \frac{\omega^2}{\lambda p}$$.

We can further use the fact that the bucket height is $p_b = \frac{2\omega}{\sqrt{\lambda}}$ to arrive to the elegant result:

$$\frac{\Delta p}{p_b} = \frac{1}{4\Delta}$$.

This is the asymptotic solution, clearly shown down here:

![[Pasted image 20220322151127.png]]

All (stationary) buckets are self-similar up to a scaling in the y-axis. for this reason we can normalise everything in terms of the bucket height to get a general relationship between the perturbation size and the distance from the bucket edge. The plot comes out as follows:

![[Pasted image 20220304173650.png]]

The result tends to 1 as we get closer and closer to the separatrix, which makes sense.  

A very similar result can be obtained numerically by comparing the standard deviation before and after (**dpp 1/10th of nominal**, to make effect more visible):

![[Pasted image 20220317175556.png]]

A similar curve is also obtained by comparing the total spread:

![[Pasted image 20220317180138.png]]
## Converting to a uniform frame

Converting to a frame where the beam is uniform. If the transformation is slow enough the distribution of Hamiltonians should remain unchanged. For this we notice that what we have to do is subtract the oscillations from the voltage as particles should be following the new hamiltonian contours. Thus
$$H = \frac{\lambda}{2}p_f^2 - \omega^2\cos q_f = \frac{\lambda}{2}\overline{p}^2$$, which allows us to easily solve for $\overline{p}$:

$$\overline{p} = \sqrt{p^2 -\frac{2\omega^2}{\lambda}\cos q}$$
- If the transformation is slow we should have $f(H_i)=f(H_f) \rightarrow f(\overline{p})=f(p_i)$, where f is the probability density function. Note that this transformation is not canonical, in fact:

$$[q, \overline{p}]_{q, p} = \frac{p^2}{\sqrt{p^2 - 2\frac{\omega^2}{\lambda}\cos q}} \neq 1$$. This simply tells us that the new coordinate makes up a pseudo-hamiltonian and thus does not reproduce the dynamics of the system. Note that as $p^2>>2\frac{\omega^2}{\lambda}$, we recover the zero voltage Hamiltonian and the Poisson bracket becomes 1 as expected.

-  **dpp 1/10th of nominal**, to make effect more visible

If we ramp very fast (1 turn):

![[Pasted image 20220317192813.png]]

if we ramp slow (20k turns):

![[Pasted image 20220317192849.png]]

We can see the difference very clearly! 

One important number is how long one needs to wait to get a reasonable debunching. For this we simply compute the number of turns needed to the stack to spread for one turn:

$$\frac{\Delta T}{T} = \eta \delta$$
so assuming no significant change in $\delta$:

$$N = \frac{1}{\eta\delta}$$. For the SPS this number is 180 000 turns! We could make it less stringent and just say the number of turns to reach the next bucket (so we divide by h=4620) to get 40 turns. 

Now I calculate the increase in momentum spread as a function of ramp turns (after correcting for the transformation). Again, this has been computed with 1/10th of the SPS momentum spread:

![[Pasted image 20220318110639.png]]

Now the same but with several $\Delta$ from the bucket:

![[Pasted image 20220318111438.png]]

It works exactly as expected! Very close to the separatrix the timescale for adiabatic behaviour goes to infinity, but as soon as we move out the conditions become much more relaxed. The blow-up also follows a similar dependence on $\Delta$ as the one we found before (probably need a factor 1/2 to compare to theory):

![[Pasted image 20220318113448.png]]

With the actual momentum spread of the beam these problems become almost negligible: ![[Pasted image 20220318113930.png]]

However, the blow-up relationship still holds really nicely:

![[Pasted image 20220318114027.png]]

The agreement with theory is really good: ![[Pasted image 20220318120648.png]]

The disagreement starts to come from the next bucket, which is located at:

$$\Delta_{next} = \frac{1}{\eta h \delta_{bucket}} = 111$$

![[Pasted image 20220321155354.png]]


## the adiabatic condition of the process

From [[Longitudinal beam dynamics]] the adiabatic condition can be stated as

$$\alpha = \frac{T}{r}\frac{dr}{dt} << 1$$.

- T: Remember we are outside the bucket so we can take T as the time a particle takes to change its phase by $2\pi$, in other words to move from above one stable (or unstable) fixed point to the next one. 

- r: We can take r as the area A the stack occupies in longitudinal phase space, but since the beam is debunched it will only be the momentum spread that can change, so we take $r=\Delta p /p_{stack}$, the full width of the stack.

- dr/dt : we will compute the rate of change of this quantity as the size of the biggest oscillation amplitude in momentum divided by the time we take to ramp the RF. 

For all computations we will again use the Hamiltonian form:

$$H = \frac{\lambda}{2}p^2 - \omega^2 \cos q$$,

where p is the relative momentum deviation and q is the phase.

### Computing T

From Hamilton's principle we can compute that

$$\frac{dq}{dt} = \lambda p \rightarrow dt = \frac{dq}{\lambda p}$$.

And we can substitute the Hamiltonian back in to get

$$dt = \frac{dq}{\lambda \sqrt{\frac{2}{\lambda}(H + \omega^2\cos q)}}$$.

Now we 'just' have to integrate in $[0, 2\pi]$. Important: remember that H is a constant since we are integrating along trajectories. The easiest option is to fix q at either 0 or $pi$ and vary p to get different values of H:

$$H_{\pm} = \frac{\lambda}{2}p_0^2 \pm \omega^2$$

This problem is quite a famous one and therefore we can copy the procedure for finding the frequency of a physical pendulum. The main idea is to convert the integral into the elliptical integral of the first kind, which in [scipy](https://docs.scipy.org/doc/scipy/reference/generated/scipy.special.ellipkinc.html#scipy.special.ellipkinc) it looks like:

$$K(\phi, m) = \int_0^\phi (1 - m\sin^2 \phi')^{-1/2}d\phi'$$.

After some massaging we can write our integral $I$ as

$$I = M K(\pi, m)$$,

with 

$$M = \sqrt{\frac{2/\lambda}{H+\omega^2}} \ \ , m = \frac{2\omega^2}{H+\omega^2}$$.

I use this formula for both $H_\pm$ to create an envelope for T. An asymptotic envelope can also be computed by taking the momentum constant. We get:

$$\frac{\Delta T}{T} = \eta \frac{\Delta p}{p}$$ per turn, so we have that it takes n turns:

$$n = \frac{1}{\eta \frac{\Delta p}{p} h}$$

to move by one bucket. For $\Delta p / p$ we can use both $\Delta p_b$ and $(1 + \Delta p_b)$ to get the envelope, where $p_b$ is the bucket height. 

To complete the picture the number of turns can also be computed numerically from tracking. All three methods are shown 

![[Pasted image 20220322164021.png]]

Error between elliptic and asymptotic:

![[Pasted image 20220322164038.png]]

As we can see, the error converges towards 0.

### Putting things together

A typical suggested value for the adiabatic coefficient is 0.05. We can now solve for a time interval $\Delta t$ so that we achieve this number. In general we have

$$\Delta t = \frac{T}{\alpha}\frac{\Delta p_{deformation}}{\Delta p_{stack} }$$

Here we get our final answer:

![[Pasted image 20220322172008.png]]

This will of course be a worst case scenario since the deformation that we are taking is the absolute worst. We can get close to this case by making the stack very thin and computing the blow-up:

![[Pasted image 20220322173523.png]]

It looks reasonable to take 1000-10000 turns as the moment when it becomes stable, since curves approach the $\Delta=10$ curve.

# Meetings

## 13102022

### Questions:

- What are the maximum voltages for the 200 MHz and the 800 MHz equipment?
- How many cavities are there and how are they distributed?
- How easy would it be to turn the RF back on at an offset frequency? In the PS we had to set up a hardware bypass. What is the resolution on the setting of the frequency?
- How precise would be the voltage and phase program? Can we measure them? To what accuracy/precision?
- Is there any longitudinal noise generation device?
- Thick barrier buckets...
	- I've heard you pulse the cavities with short bursts for conditioning of the cavity surface. Are there results from these tests that can be used to characterise the barrier bucket generation?
links: [[ISOLDE]]
tags: #study #measurement 
![[isohall_quad_scan.png]]

- [x] #task  Remind Alberto about the quad scans in ISOLDE ⏫ 📅 2024-01-15 ✅ 2024-01-18

Doublet scan:
- Doublet: YCB0.QS.040, YCB0.QP.050
- Scanner: YCB0.BSC.0800.
- Goal: characterise linearity, i.e. scaling of K with voltage
- Procedure:
	- Turn off one quad, scan the other one.
	- Scan both quads in a small grid (check for decoupled).

Triplet scan:
- Triplet: YLA0.QS.020, YLA0.QS.030, YLA0.040
- Scanner: YLA0.BSC.0800
- Goal: characterise linearity, i.e. scaling of K with voltage
- Procedure:
	- Turn off one quad, scan the other one.
	- Scan all three quads in a small cube (check for decoupled).


Status:

Developing in le-isolde/studies/measurement_scripts/quad_scan.py

- Tried to do things with pyda, but ISOLDE inca accelerator could not be explicitly specified, so I moved to pyjapc.
- Got first scan results, but needed to download the pyQt backend for matplotlib. The tk backend was giving me an error.
- [x] TODO: plot beam size as a function of quad strength
- [x] TODO: plot beam profiles themselves 
- [x] TODO: save all data and make sure I can load it and reanalyse it
- [x] TODO: make plots pretty
- [x] TODO: Abstract the differences between QP and QS -> Create function that makes abstract object just from name -> add Setting.focus and Acquisition.focus attributes somehow
- [x] TODO: Start scanner from script instead of manually
- [ ] TODO: use pylsa instead of japc to set new values (overload their server otherwise)
- [ ] TODO: doublet/triplet scans:
	- Plots cross sections of quad1 vs. quad2 (3 plots if triplet)
	- plots pairwise heat-maps


# Computation of uncertainties

dir: 0_Projects/le-isolde/studies/uncertainties_quad_scan.ipynb

I'd like to have a way of estimating the uncertainty on the fits performed after a quad scan. I first explore this with a very simple example where I try to fit a parabola.

The first approach is to use traditional curve fit and then employ the covariance matrix to sample over the distribution of fitted parameters. I explore it for different amounts of Gaussian noise (error):

![[image_20240731.png]]

If the function is sampled over a larger domain, this will help reduce the uncertainty (especially on the quadratic term):

![[image_20240731-1.png]]

Even larger domain:

![[image_20240801-4.png]]

We can systematically study this by scanning and plotting errors vs. reference:

![[image_20240801-5.png]]

In this plot, the parabola has the form $$y = a(x-b)^2 + c$$
The parameters in the plots, from left to right, are a, b, c. As we can see, the knowledge of c is basically given by the size of the error. The knowledge of the other two does increase as the range is increased.

## Playing around with Bayesian methods:


A more fancy approach can be followed using Bayesian methods, in particular MCMC (Markov chain Monte Carlo). This allows us to also fit the error, if it is unknown (e.g. in a measurement):

![[image_20240731-2.png]]

The method tries to find the stationary distribution most likely to produce the data. We may look at cross-sections of this distribution. When the error is small:

![[image_20240731-3.png]]

When the error is bigger:

![[image_20240731-4.png]]

The bayesian approach allows us to explore certain interesting scenarios. For example, if the trough of the parabola is not sampled, it is very difficult to gain any information about c and remains a uniform distribution. C will be very much related to the estimation of the emittance:

![[image_20240731-5.png]]

![[image_20240731-6.png]]
For now, I only implement the least squared fit:

![[image_20240731-7.png]]

I also add a pymc sampler. the cool thing about it is that one can also fit the error/uncertainty of the measurement as a random variable:

![[image_20240801-3.png]]

In this case, the least square fit is extremely consistent with the bayesian fit, but additionally we also get an estimate of the error. In this case, the resolution seems to be around 400 microns. We can also nicely see the correlations between s_ij.





# Smart analysis

dir: studies/measurement_scripts/quad_scan_theory.ipynb
dir: studies/measurement_scripts/quad_scan_analyse.ipynb

Gaussian beams can be compared using the KL divergence analytically: https://stats.stackexchange.com/questions/7440/kl-divergence-between-two-univariate-gaussians

$$KL = \log(\sigma_2/\sigma_1) + \frac{\sigma_1^2 + (\mu_1 - \mu_2)^2}{2\sigma_2^2} -1/2$$

If we assume the thin lens approximation, we will in general have:

$S_f = M F S_s F^T M^T,$

where S are the sigma matrices, M is a general transport matrix and F is the thin lens quadrupole matrix. Let $1/f = K$, then the quadratic equation relating the final beam size to the rest of parameters is:

$$s_{11, f} = K^{2} m_{12}^{2} s_{11} + K \left(- 2 m_{11} m_{12} s_{11} - 2 m_{12}^{2} s_{12}\right) + m_{11}^{2} s_{11} + 2 m_{11} m_{12} s_{12} + m_{12}^{2} s_{22},$$
which has the form $y = AK^2 + BK + C$ 

and the initial parameters can be reverse engineered one by one.

In the simpler case where there is only a drift between the quad and the screen:

$$ K^{2} L^{2} s_{11} + K \left(- 2 L^{2} s_{12} - 2 L s_{11}\right) + L^{2} s_{22} + 2 L s_{12} + s_{11} $$

In the general case one gets the relations:

$$s_{11} = \frac{A}{m_{12}^2}$$
$$s_{21} = \frac{B + 2m_{11}m_{12}s_{11}}{-2 m_{12}^2}$$
$$s_{22} = \frac{C - m_{11}^{2} s_{11} - 2 m_{11} m_{12} s_{12}}{m_{12}^2}$$

Careful with the sign of the focusing term!! This can be solved by $B \rightarrow -B$ when dealing in the vertical plane.

By using this simplified guess, we get an initial condition that is not `terrible`:

![[image_20240328.png]]

which we can then improve upon with the optimiser:

![[image_20240328-1.png]]

For two different quad scans the emittances agree almost perfectly already from the initial guess:

![[image_20240328-2.png]]

![[image_20240328-3.png]]

Horizontal plane:

![[image_20240328-5.png]]

Vertical plane:

![[image_20240328-4.png]]

Sometimes we get convergence issues:

![[image_20240328-6.png]]
- [x] Check definition of voltage on hardware: is there a factor 2 missing? NO
- [ ]

I thin the quad that I'm scanning (since this is an assumption of the parabola fit). I use this to check that the routine is working. Indeed, when thinned everything agrees perfectly:

![[image_20240403.png]]

Try to fit the thick quad directly:

$$ 
m_{11} \left(\left(s_{11} \left(- \sqrt{k} m_{12} \sin{\left(L \sqrt{k} \right)} + m_{11} \cos{\left(L \sqrt{k} \right)}\right) 
+ s_{12} \left(m_{12} \cos{\left(L \sqrt{k} \right)} + \frac{m_{11} \sin{\left(L \sqrt{k} \right)}}{\sqrt{k}}\right)\right) \cos{\left(L \sqrt{k} \right)} + \frac{\left(s_{12} \left(- \sqrt{k} m_{12} \sin{\left(L \sqrt{k} \right)} + m_{11} \cos{\left(L \sqrt{k} \right)}\right) + s_{22} \left(m_{12} \cos{\left(L \sqrt{k} \right)} + \frac{m_{11} \sin{\left(L \sqrt{k} \right)}}{\sqrt{k}}\right)\right) \sin{\left(L \sqrt{k} \right)}}{\sqrt{k}}\right) + m_{12} \left(- \sqrt{k} \left(s_{11} \left(- \sqrt{k} m_{12} \sin{\left(L \sqrt{k} \right)} + m_{11} \cos{\left(L \sqrt{k} \right)}\right) + s_{12} \left(m_{12} \cos{\left(L \sqrt{k} \right)} + \frac{m_{11} \sin{\left(L \sqrt{k} \right)}}{\sqrt{k}}\right)\right) \sin{\left(L \sqrt{k} \right)} + \left(s_{12} \left(- \sqrt{k} m_{12} \sin{\left(L \sqrt{k} \right)} + m_{11} \cos{\left(L \sqrt{k} \right)}\right) + s_{22} \left(m_{12} \cos{\left(L \sqrt{k} \right)} + \frac{m_{11} \sin{\left(L \sqrt{k} \right)}}{\sqrt{k}}\right)\right) \cos{\left(L \sqrt{k} \right)}\right)
$$

One needs to fit three parameters  for s11, s12 and s22 where the values of the coefficients are:

$$
s_{11} \left(- 2 \sqrt{k} m_{11} m_{12} \sin{\left(L \sqrt{k} \right)} \cos{\left(L \sqrt{k} \right)} + k m_{12}^{2} \sin^{2}{\left(L \sqrt{k} \right)} + m_{11}^{2} \cos^{2}{\left(L \sqrt{k} \right)}\right)
$$

$$
s_{12} \left(- 2 \sqrt{k} m_{12}^{2} \sin{\left(L \sqrt{k} \right)} \cos{\left(L \sqrt{k} \right)} - 2 m_{11} m_{12} \sin^{2}{\left(L \sqrt{k} \right)} + 2 m_{11} m_{12} \cos^{2}{\left(L \sqrt{k} \right)} + \frac{2 m_{11}^{2} \sin{\left(L \sqrt{k} \right)} \cos{\left(L \sqrt{k} \right)}}{\sqrt{k}}\right)


$$

$$
s_{22} \left(m_{12}^{2} \cos^{2}{\left(L \sqrt{k} \right)} + \frac{m_{11}^{2} \sin^{2}{\left(L \sqrt{k} \right)}}{k} + \frac{2 m_{11} m_{12} \sin{\left(L \sqrt{k} \right)} \cos{\left(L \sqrt{k} \right)}}{\sqrt{k}}\right)

$$

For the d-quad the expression is similar but with sinh and cosh.

By using this fit, we get the correct answer on one shot without the need for an optimiser:

![[image_20240403-1.png]]
![[image_20240403-2.png]]
Remember that we are not considering dispersive effects. Both the horizontal and vertical emittances are within 20 pct., which is good news. The optical functions have a strange correlation between alpha and beta:

![[image_20240403-5.png]]

The measurements are perfectly correlated, so this looks like a reproducible systematic error:

![[image_20240404.png]]

- [ ] Error study on K value (i.e. effective length)
- [ ] Error study on resolution (additive factor on $\sigma$)
- [ ] Error study on grid scale (multiplicative factor on $\sigma$)

- [x] #task Ask Alberto and Simon to check the quads in my line ⏫ 📅 2024-04-05 ✅ 2024-05-22

# Optics YCA0 to YCC0 from data taken in 20240612

### 20240612

logbook: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/4085865
logbook: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/4085898

CB0.QP50:
- Waist H, range: 
- Waist V, range: 1000, 200
CB0.QS40:
- Waist H, range: 600, 150
- Waist V, range: 550, 150
CC0: Will need to combine the two acquisitions to go through the waist properly.
# Optics YCB0 from data taken in 20240328

CB0, CC0, CR0 -> RC4

script dir: le-isolde/studies/quad_scan_analyse.ipynb
datadir: le-isolde/database/MDs/2024-03-28

Fits to data:

![[image_20240429.png]]

Ellipses:



Full optics:

![[image_20240426-1.png]]


### Quad scan 20240325

Settings: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3993315
Other screenshots: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3993362

YCB0 doublet
- YCB0.QS40-V
- YCB0.QP50-V
- YCB0.BSC0800

Starting vertical scan on qp50 at 16:12
Starting horizontal scan on qp50 at 16:27

Starting vertical scan on qp40 at 16:57 (min at less than 900)
Starting horizontal scan on qp40 at 16:45 (min at 1400)

- [ ] TODO: add feature to save other quads while scanning one of them
- [ ] Add notebook to analyse data pseudo-live

### Quad scan 20240326

Settings: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3993520
Other screenshots:
- https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3993530
- https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3993606

YLA0 Triplet:
- YLA0.QP20-V: 300V
- YLA0.QP30-V: 702V
- YLA0.QS40-V: 984V
- YLA0.BSC.0800

Started playing around at 14:10

- Scan YLA0.QS40-V with other quads at zero.
	- Horizontal waist: around 850. 
		- Narrow scan starts at 14:21 -> horizontal_yla0_qs40 (duration approx. 5 min)
		- Broad scan starts at 14:26 -> horizontal_yla0_qs40_broad_range
	- Vertical waist: less than 0, out of scope... I take a measurement at very small voltages anyways 14:40 -> vertical_yla0_qs40_close_to_zero
- Scan YLA0.QP30-V with other two quads at zero.
	- Horizontal waist: less than 0
	- Vertical waist: less than 0
	- Take a single scan at low voltage and move on: 14:47 -> both_yla0_qp30_close_to_zero

- Scan YLA0.QS20-V with other quads at zero.
	- Horizontal waist: bullshit
	- Vertical waist: bullshit


- Scan YLA0.QS40-V with other quads at nominal:
	- Horizontal waist: 1100 -> horizontal_yla0_qs40_nominal
	- Vertical waist: around 500 -> vertical_yla0_qs40_nominal
- Scan YLA0.QP30-V with other quads at nominal:
	- Horizontal waist: 450 -> horizontal_yla0_qp30_nominal
	- Vertical waist: 800 -> vertical_yla0_qp30_nominal
- Scan YLA0.QP20-V with other quads at nominal:
	- Horizontal waist: 500 -> horizontal_yla0_qp20_nominal_redo
	- Vertical waist: 200 -> vertical_yla0_qp20_nominal

- Scan YLA0.QS40-V with other quads at nominal extended range:
	- Horizontal waist: 1100 -> horizontal_yla0_qs40_nominal_extended
	- Vertical waist: around 500 -> vertical_yla0_qs40_nominal_extended
- Scan YLA0.QP30-V with other quads at nominal extended range:
	- Horizontal waist: 450 -> horizonal_yla0_qp30_nominal_extended
	- Vertical waist: 800 -> vertical_yla0_qp30_nominal_extended


Log:

Something changed at around 15:10? I had to set the kicker to zero


- [ ] TODO: create dictionaries to submit scans. Should be compatible with both sim and meas.


### Quad scan 20240327

settings: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3994332

Two doublet scan (YRC0.BSC.0800):
- YRC0.QP.040
- YRC0.QS.050

- YRC0.QP.020
- YRC0.QP.030

Scan QS.050 at nominal:
- Horizontal waist:
- Vertical waist: 900 -> vertical_yrc0_qs50: very noisy

Too big an offset in beam-line...

I will try to go back to YCC0:

- YCC0.QP.040
- YCC0.QS.050

- YCC0.QP.020
- YCC0.QP.030

Scan YCC0.QS.050 at nominal:
- Horizontal waist: 900 -> horizontal_ycc0_qs50
- Vertical waist: 250 -> vertical_ycc0_qs50

Scan YCC0.QS.040 at nominal:
- Horizontal waist:
- Vertical waist: 

### Quad scan 20240328

settings: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3994332
Other screenshots: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3995424

![[image_20240328-7.png]]

YCB0 (YCB0.BSC0800):
- YCB0.QP.0200
- YCB0.QS.0300
- YCB0.QS.0400
- YCB0.QP.0500

- YCB0.QP.0500
	- Horizontal waist: 750
	- Vertical waist: 1300 (redo with two reps per setting and wider range)

- YCB0.QS.0400
	- Horizontal waist: 1400 (1100, 1700)
	- Vertical waist: 850 (600, 1200)

- YCB0.QS.0300
	- Horizontal waist: 1000 (950, 1050)
	- Vertical waist: 930 (830, 1000)
	- (one with shared the same scan

- YCB0.QP.0200
	- Horizontal waist: 1050 (980, 1150)
	- Vertical waist: 1150 (1130, 1180)


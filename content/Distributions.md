tags: #simulation #theory #measurement 
Links: [[Emittance]], [[Transverse phase space]], [[Tracking]]

# Intro

It is important to understand how to generate distributions for simulations, as well as for characterizing real life measurements.

# Covariance matrix

Let's start with something we can measure in the accelerator that there is no confusion about: the covariance matrix. For 1D phase space $\underline{z} = (x, x')$ it is given by

$$\Sigma = \begin{bmatrix} <x^2> & <x x'> \\ <x' x> & <x'^2> \end{bmatrix}$$.

We may note that the volume of an ellipse is given by 

$$V = \frac{\pi^{n/2}}{\Gamma(1+n/2)}\sqrt{|\Sigma|}$$

if the ellipse is defined via the relationship

$$\underline{z}^T \Sigma^{-1} \underline{z} = 1$$. We may define the [[Emittance]] $\epsilon$ as simply the volume in units of $\pi^{n/2}$.

This formalism is convenient, since we have associated the moments of our distribution to a simple geometric shape with a specified area, which must stay constant due to [[Liouville's theorem]]. In fact, we see from the equation that we have defined a conserved bilinear form that thus:

$$z_0^T \Sigma_0^{-1} z_0^T = z_1^T \Sigma_1^{-1} z_1^T = (M z_0)^T \Sigma_1^{-1} (M z_0)$$

to get $\Sigma_1 = M \Sigma_0 M^T$.

## Computation from ensemble

If we define a beam matrix $Z=(z_1, z_2, ..., z_n)$ the covariance matrix is easily obtained from

$$\Sigma = \frac{1}{n} Z Z^T$$

# Normalized phase space

If we remember from [[Linear optics]], we can move to a normalized phase space via the transformation L. We know that 
1. L is symplectic and therefore the area of the ellipse must be conserved
2.  Particles describe circular trajectories in normalized phase space and thus the covariance matrix is diagonal with identical variances for both dimensions.

Thus we obtain

1. $$\Sigma = \frac{1}{n} Z Z^T = \frac{1}{n} (L Z_n) (L Z_n)^T =L\Sigma_n L_T$$,
2. $|\Sigma_n| = \epsilon^2$

And we can explicitly link the moments to the optical parameters as

$$\Sigma = \epsilon \begin{bmatrix} \beta & -\alpha \\ -\alpha & \gamma \end{bmatrix}$$.

That's a remarkable result!

This emittance is usually called $\epsilon_{rms}$ as it is linked to the RMS parameters of the beam. As it can be seen, in the normalized space we have the relationships 

$$<X^2> = <X'^2> = \epsilon_{rms}$$.

# Gaussian distribution

If we want to create a Gaussian with the RMS parameters described above, this is given by the pdf

$$\rho (X, X') = \frac{1}{2\pi\epsilon_{rms}}\exp(-\frac{X^2 + X'^2}{2\epsilon_{rms}}), \ dA = dX dX'$$

For the same distribution in non-normalised coordinates, one gets:

$$\rho (x, p) = \frac{1}{2\pi \sqrt{|\Sigma|}}\exp \bigg(-\frac{1}{2|\Sigma|}z\Sigma z^T\bigg), dA=dxdp$$

# Action-angle variables

As described in [[Transverse phase space]] and [[Linear optics]] a convenient coordinate system for normalized phase space is that where 

$$X = \sqrt{2J}\cos\mu, \ X' = \sqrt{2J}\sin\mu$$.

The first question one might ask is, how is the action related to the emittance? After all, they both seem to quantify the amplitude in phase space even though the former is a description of a single particle and the latter of the distribution.

Well, let us take a beam distributed uniformly in $\mu$ (i.e. rotationally symmetric) and compute the moments:

$$<X^2> = \epsilon_{rms} = <2J\cos^2\mu> = <J>$$.

The emittance is the expected value of the actions!

Another similar but slightly different question is, what single particle trajectory travels along the limit of the RMS ellipse defining some sort of boundary? For this we must have

$$(X^2 + X'^2)\pi = \epsilon_{rms} \pi$$

and so we find that $$2J = \epsilon_{rms}$$. Very often, this definition is extended to an extreme where emittance can be used as 'twice the action of a particle whose phase space ellipse would encompass a beam distribution of emittance equal to $\epsilon$'. This is a bit of a mouth-full so people will just say single particle emittance and go on with their lives. In this sense we get the definition

$$\epsilon = 2J = (X^2 + X'^2)$$.

We can compute particle distributions of a Gaussian using the action angle variables and we would get

$$\rho (J, \mu) = \frac{1}{2\pi\epsilon_{rms}} \exp(-J / \epsilon_{rms}), \ dA = |\frac{\partial (X, X')}{\partial (J, \mu)}| dJ d\mu$$
Computing the Jacobian we get

$$dA = 1 dJ d\mu$$. For an angularly uniformly distributed beam we can integrate the angle away to get

$$\rho(J) = \frac{1}{\epsilon_{rms}}\exp(-J/\epsilon_{rms})$$

Reference Lee 4th edition p. 59.

One can indeed verify by integration by parts that

$$<J> = \epsilon_{rms}$$.

# Implementation

When generating a distribution, the easiest way is to create actions with an exponential (truncated if some values are not allowed) and to create the angles with a uniform distribution. 

Typically, the truncation is done in $\epsilon$ so that $\epsilon_{max} = n^2\epsilon_{rms}$, giving in action:

$$2J \leq \epsilon_{max} = n^2 \epsilon_{rms}$$.

This corresponds to the python implementation via scipy of

~~~python

import scipy.stats as sst

phi_array = sst.uniform.rvs( loc=0, scale=2*np.pi, size=n_part)
jx_array = sst.truncexpon.rvs( b=np.power(n_sigmas,2)/2, loc=0, scale=emit_x, size=n_part)
norm_x_array = np.sqrt(2*jx_array)*np.cos(phi_array)
norm_px_array = np.sqrt(2*jx_array)*np.sin(phi_array)

~~~

This definition, in a Gaussian distribution produces the following percentages of beam inside the volume:

- In 1D $(n^2, \%)$: (2, 63), (4, 86), (6, 95), (8, 98)
- In 2D $(n^2, \%)$: (2,40), (4, 74), (6, 90), (8, 96) 


# Correlated distribution for sloex

Here I describe an efficient way to generate an initial correlated distribution that matches the slope of the Steinbach.

## NORTA method

The NORTA method is described in this paper http://citeseerx.ist.psu.edu/viewdoc/download;jsessionid=360A5B12B5BBE0CDFD9151241B7EBCEC?doi=10.1.1.48.281&rep=rep1&type=pdf

The basic idea is: 

1. Generate random samples from bivariate standard normal with desired correlation matrix \\(\Sigma\\). This will give us two vectors x and y.

2. Get the cdfs of the random samples Fx = CDF(x), Fy = CDF(y).

3. If our desired variables have cdfs Fw and Fz, then w = CDF-1 (Fx) and z = CDF-1 (Fy), where -1 represents the inverse.

This method is actually approximate and in general corrections need to be applied to the initial sigma matrix in order to get the desired correlation in the output. We ignore this for now.

Our output variables are 

$$w = \sqrt{2J_x} = r, z=\delta p$$, 

which have a chi (k=2) and uniform distributions, respectively. The correlation coefficient is related to the slope of the Steinbach 

$$slope=\pm \sqrt{48\pi\sqrt{3}}\frac{Q'}{S}$$


## Ugly method

Due to its really strong sextupole strength and large emittance (w.r.t the chromaticity) the MedAustron simulations need a minimum number of turns in the order of 1e7 to simulate a complete stopband width that includes all amplitudes. In order to help with the efficiency, I added a routine that shapes the momentum distribution to be a trapeze, following the steinbach diagram-like shape:

action vs. dpp:

![](https://codimd.web.cern.ch/uploads/upload_5c4aa2099dd454e50e220f88cb049b83.png)

The cuttoff action is given by:

$$ 2\pi J < \frac{48 \sqrt{3} Q'^2 \delta p^2 \pi^2}{S^2} $$,

which comes from setting the maximum phase space area equal to that of the largest stable triangle. See PIMMS equation (2.30). I compare the trapezium to the no-trapezium in this notebook: https://swan-k8s.cern.ch/user/paarruti/notebooks/Repos/henontrack/notebooks/check_trapezium_vs_no_trapezium.ipynb

I show that indeed after particles settle in both distributions look very similar. For the trapezium version only 80 particles out of 10k are extracted, compared to 3400 for the no trap. I mask the trap to look like the no trap and compare:

Initial distributions:

![[Pasted image 20220818171702.png]]
![[Pasted image 20220818171714.png]]

Final distributions (masked not shown):

![[Pasted image 20220818174748.png]]
![[Pasted image 20220818172927.png]]


I also set a speed option, which allows to run the ramp faster, for different checks.

Benchmarking of trapezium method vs. no trapezium:

1. Choose machine: MA
2. Choose routine: extraction WITH coords
3. Choose frequency: 1e3
4. Choose amplitudes: 10x breakdown
5. Choose time span: 1x bandwidth, 0.1x bandwidth
6. Choose number of particles: 10x n-turns
7. Compare to nominal NO trapezium

In time:

![](https://codimd.web.cern.ch/uploads/upload_ed55d0f838433bdc49bbda76dc28a0e1.png)

![](https://codimd.web.cern.ch/uploads/upload_53beaeb9535a72bb6524a01883670cec.png)

![](https://codimd.web.cern.ch/uploads/upload_aa19a2752542ecc859410d46ca96f486.png)


In frequency:

![](https://codimd.web.cern.ch/uploads/upload_d60b10380b0b51febe82707cb3afc1a8.png)

![](https://codimd.web.cern.ch/uploads/upload_215d68bc333a6077acba2696464fd75e.png)

![](https://codimd.web.cern.ch/uploads/upload_3df4eea48810206447ad95831123f1d3.png)



# Longitudinal phase space

I added a little function to the hamilton module that gives the linearly matched distribution function for a single bucket:

![[Pasted image 20220622160918.png]]

This could be expanded to a more sophisticated non-linear generation using the tricks in [[Generation of non-linear matched beam distributions]]. For now I think this will suffice.
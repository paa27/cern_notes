tags: #simulation #theory 
Links: [[Sloex]], [[Duty factor]]

Useful: https://swan001.cern.ch/user/paarruti/notebooks/sloex_random/sloex_ode.ipynb

#eureka #idea : The probability distribution for the random variables can simply be taken from Pullia's computation of the slow extracted band! We can still include recapture via the bernoulli trials, although I guess this will somewhat affect the distribution?


In this implementation, when particles cross the resonant momentum, they are not immediately extracted. Instead, they become part of a random draw. It works like this:

- We start with N particles in the machine
- The average number of turns for extraction is estimated. This can be done with the calculations from Pullia in PIMMS or with an empirical technique of choice. Let's call this number T. A very simple model of this would rely on the [[Cornelis formula]]:

$T = \frac{8}{S\sqrt{\epsilon}}$

- Every turn an array of size N of random integers are drawn from a uniform distribution in the range [0, T]. 
- Each element of the array is asigned to a particle. if a particle draws the number T AND it is also in the unstable region, the particle is considered extracted.
- The momentum of the particles is updated according to the sweep function and/or other longitudinal kicks.
- back to first step.

The model is intrinsically wrong. The main assumption here is that extraction from turn to turn is uncorrelated, which we know to be absolutely false (particles gradually gain amplitude until they are extracted). But in the limit where we have many particles this might not be so bad.

# Impulse response

Statistically, each particle goes through a series of Bernoulli trials with p=1/T (or to avoid normalisation issues we can say $p=1/(1+T)$, the success outcome being getting extracted. The success distribution of Bernoulli trials should follow a geometric distribution (i.e. our extracted stopband or impulse response is a geometric distribution with $p=1/(1+T)$). Again, we know this is not the case, but how bad is it. For geometric

$$\mu = 1/p, \sigma^2 = \frac{1-p}{p^2}$$

The mean coincides with the expected mean and in fact for small p:

$$\sigma \sim \frac{1}{p}$$,

which means that the spread of the extraction is around the same as the mean! This is emulating the well-known spread of sloex, which should reflect into a low pass filter effect. 

Indeed we can do a simple numerical experiment where we put a bunch of particles in the unstable region and simply wait. We see that the extracted profile is given by the geometric distribution:

![[Pasted image 20211125153225.png]]
![[Pasted image 20211125153235.png]]

The impulse response of the geometric distribution is given by $\rho(n) = (1-p)^n p$, for $n \geq 0$ and $\rho = 0$, elsewhere. Note that we can convert this to exponential form by defining $\exp(\lambda)=(1-p)$, which gives us $\lambda = \ln (1-p)<0$, since $0<p<1$. This is a great finding because we can now write:

$$\rho(n) = pe^{\ln(1-p)n}u(n)$$, with u being the unit step function, which is exactly the response of a first order filter!!!!!!

The impulse response of a 2nd order low pass filter goes like $te^{-t/\tau}$, which looks something like this:

![[Pasted image 20220721153255.png]]

This tells me that we probably need a way of creating that rising edge of the distribution (perhaps by adding an emittance dependent delay? See section below)

# Transfer function

Probability distributions have what is known as the characteristic function, which is basically the Fourier dual of the pdf. Just what we need! For the geometric distribution it's given by:

$$\frac{p}{1 - (1-p)e^{i\omega}}$$ for

$\omega < -ln(1-p)$

Now this is not very illuminating, since it is not expressed in the traditional transfer function representation of the form

$$H(\omega) = \frac{Z(\omega)}{P(\omega)}$$, where Z and P are polynomials. by eye it looks like the slope is around 10dB per decade, which is less than a first order low-pass filter (20dB per decade). Filters like this one can indeed by physically manufactured: https://electronics.stackexchange.com/questions/200583/is-it-possible-to-make-a-weak-analog-low-pass-filter-with-less-than-20-db-decade

As we can see, this extremely simple model already exhibits low pass filter behavior like the one in sloex (but here the roll off is first order):

![[Pasted image 20211130170434.png]]

I can get the magnitude of the transfer function analytically by using the sympy package in python. We get:

$$H(\omega) = p \sqrt{\frac{1}{p^2 + 2p\cos\omega -2p -2\cos\omega +2}}$$

# Combining impulse responses

Note that a n-th order low pass filter can be constructed by 'cascading' (putting one after another) n 1st order low pass filters. This is most clearly seen in the frequency domain where:

$$T_n(i\omega) = c_0 \prod_j^n \frac{1}{(c_j - i\omega)}$$
gives us the desired filter. This product can be converted to the time domain and it will become a convolution:

$$I_n(t) = \circledast_j^n I_j
$$

This tells us that we can perform one bernoulli process after another one to get a second order low-pass filter! Their time constants need not be the same and now we have 2 free parameters to play with.

We can find the conversion between time domain and frequency domain in this link: https://www.tutorialspoint.com/control_systems/control_systems_response_first_order.htm

# Estimation of cut-off frequency from considerations above

Let's assume it takes time $T_1$ to travel along the triangle edge and time $T_2$ to exit along the separatrix arm, with the time constants relating to the machine parameters in a simple way:

$$T_{1,2} = \frac{c_{1,2}}{S\sqrt{\epsilon}}$$

For each of the systems we have a Geometric response of the form:

$$\rho_i(n) = p_i \exp (n\ln (1-p_i)) u(n)$$

From this link https://www.tutorialspoint.com/control_systems/control_systems_response_first_order.htm we want to put the expression in the following form to be able to perform the Laplace transform (where I have replaced $\tau=1/\omega$ for convenience later):

$$\frac{1}{\tau}\exp (-\omega t) \rightarrow \omega\frac{1}{(s + \omega)}$$

In our case, we can let $\omega_i = - \ln(1-p_i) = \ln (1 + 1/T_i)$ to arrive at the transform:

$$\rho_i(s) = p_i \omega_i \frac{1}{\omega_i}\frac{1}{(s + \omega_i)} =  p_i\frac{1}{(s + \omega_i)}$$

So, to get, the joint response:

$$\rho(s) = \rho_1\rho_2 = \frac{p_1p_2}{(s + \omega_1)(s + \omega_2)}$$

Or in expanded form:

$$\rho(s) = \rho_1\rho_2 = \frac{p_1p_2}{s^2 + (\omega_1+\omega_2)s + \omega_1\omega_2}$$

We can inverse Laplace transform to find the equivalent damped harmonic oscillator that models slow extraction by saying that $\rho (s) = X(s)/U(s)$:

$$\frac{d^2}{dt^2}x + (\omega_1 + \omega_2)\frac{d}{dt}x + \omega_1\omega_2x = p_1p_2u(t),$$
where we can identify the classical parameters:

$$\alpha = \frac{(\omega_1 + \omega_2)}{2}, \ \  \omega=\sqrt{\omega_1\omega_2}$$
We know from basic control theory that $\omega$ will be the cut-off frequency of our system... Can we estimate it? How far are we from the measured SPS value of $\omega_c = 2\pi \times 90Hz$?

Let's take the simple assumption that both time-constants are the same and given by $T_{1,2} = \frac{4}{S\sqrt{\epsilon_{rms}}}$. 

So for the cut-off frequency (in $2\pi/turn$ units) we get:

$$\omega_c = \ln (1 + \frac{S\sqrt{\epsilon_{rms}}}{4})$$, which we can move to Hz easily:

$$f_c = f_0 \frac{\omega_c}{2\pi}=\frac{43kHz}{2\pi} \ln (1 + \frac{S\sqrt{\epsilon_{rms}}}{4})$$

Using some typical parameters of $S=169 m^{-1/2}$ and $\epsilon=1.9e-8 m.rad$, we get a corner frequency of $f_c=40 Hz$, which is a factor 2 off, but could be worse. Since $S \sqrt{\epsilon} << 1$, for typical values, we can expand the cut-off frequency to be:

$f_c \approx \frac{f_0}{2\pi} \frac{S\sqrt{\epsilon_{rms}}}{4}$


# Why is sloex (close to) a second order low pass filter?

Now that we have understood that the concatenation of two bernoulli processes renders a 2nd order low pass filter, we may wonder if this conceptualisation can be given a physical interpretation within the context of the physics of slow extraction. The illustration underneath provides a plausible narrative:

![[Pasted image 20220804105202.png]]

Two random processes are responsible for the transport of particles from stable to extracted. The first one accounts for the fact that starting at different points in the triangle edge will take different amounts of time to get to the separatrix arm. The second one accounts for the fact that different momenta have different separatrix arm lengths. This makes some interesting claims. For example, we would expect non-chromatic extractions to only have the first component of the low pass filter (1st order), but not the second one, since all triangles have the same size.

Creating a simple model for these dynamics is quite simple by adding an extra intermediary domain between unstable and extracted. The impulse response is indeed second order, as well as the transfer function:

![[Pasted image 20220804105416.png]]

![[Pasted image 20220804105427.png]]





# Another approach: Time delay

#idea : manually add a time delay that is a random variable in itself.

If one picks something like a Gaussian for the impulse response, its characteristic function is given by:

$$H(\omega) = \exp(i\omega\mu)\exp(-\sigma^2\omega^2/2)$$

The first exponential is a time delay and the second one a low pass filter. To compute the transfer function we can use:

$$|H|^2 = HH^{*}=\exp(-\sigma^2\omega^2)$$

so $H(\omega)=\exp(-\sigma^2\omega^2/2)$.

We may expand this formula in Pade approximants using 

$$\exp(x)\approx {\frac {1+(1/2)x+(1/9)x^{2}+(1/72)x^{3}+(1/1008)x^{4}+(1/30240)x^{5}}{1-(1/2)x+(1/9)x^{2}-(1/72)x^{3}+(1/1008)x^{4}-(1/30240)x^{5}}}$$

to recover the typical representation of transfer functions. We may also play around with $\sigma$ to find the correct scale (probably related to the corner frequency?).

If we choose the Chi-square distribution it has characteristic function:

$$H(\omega) = (1-2i\omega)^{-k/2}$$.

For a choice of k=4, one arrives at a second order low pass filter:

$$|H| = \frac{1}{1+4\omega^2}$$

In general, Wolfram alpha tells me that the solution for arbitrary k is:

$$|H|=\frac{1}{\sqrt{(1+4\omega^2)^{k/2}}}$$

# Low pass filter

And we do have the low pass filter (The title shows the time constant T, i.e. the average number of turns to get extracted) :


![](https://codimd.web.cern.ch/uploads/upload_14c592ca8f0f222e0abf83561de9e633.png)

![](https://codimd.web.cern.ch/uploads/upload_d30e61ad94fa6c5cd232d88b2701e178.png)

Look at the [[ripple]] at 0.01 disappearing as we increase T from 10 to 100!

# Frequency mixing

Another well-known effect is the non-linear sum of frequencies. Fast frequencies can smooth out slow ones. Again:

![](https://codimd.web.cern.ch/uploads/upload_3fb0860e5cd6e377a0d117434d559374.png)

![](https://codimd.web.cern.ch/uploads/upload_ae5763a6b3883df8f928251d2e108654.png)


It remains to be tested whether these features are close to the real world quantitatively, but the model provides a nice toy to clearly show the nature of slow extraction.



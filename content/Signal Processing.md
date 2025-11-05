tags: #theory 
Links: 

# Concept

Compilation of different useful knowledge in FFT, Fourier transforms, signal processing in general.


# Fourier transform

Let us define the Fourier transform as (this is known as the non-unitary definition)

$$\Phi(f) = \int_{-\infty}^{\infty}\phi(t)\exp(-i 2\pi f t)dt$$

$$\phi(t) = \int_{-\infty}^{\infty}\Phi(f)\exp(i 2\pi f t)df$$
where $f$ is the frequency.

This definition is close to that for the characteristic function in wikipedia (https://en.wikipedia.org/wiki/Characteristic_function_(probability_theory)), where the characteristic function $P(f)$ of a pdf p(t) is given by

$$P(f) = E[p(t)\exp(i 2\pi f t)]$$, where the difference is in the minus sign.

# Discrete Fourier transform

Typical detection systems sample a signal at discrete intervals. In fact, in beam dynamics, this discrete nature is quite fundamental, as particles ultimately come out one by one as little delta functions in space/time... but let's not worry about that just yet. To discretize the definitions from above we basically substitute the integral by  a sum, the factor $2\pi$ by a factor N (which can be taken to infinity if needed) and write everything in terms of vector indices:

$$\Phi[k] = \sum_{n=0}^{N-1}\phi[n]\exp(-i 2\pi k\frac{n}{N})$$
and the inverse is

$$\phi[n] = \frac{1}{N}\sum_{k=0}^{N-1}\Phi[k]\exp(i2\pi n\frac{k}{N})$$
These are the conventions in the scipy implementations for [fft](https://docs.scipy.org/doc/scipy/reference/generated/scipy.fft.fft.html) and [ifft](https://docs.scipy.org/doc/scipy/reference/generated/scipy.fft.ifft.html), respectively and I stick to them in my code. Note that in this convention to get the sinusoid amplitude at frequency k ones needs to divide by $N$ and multiply by two (negative and positive frequencies share half each), otherwise we are getting the (half) sum count at that specific frequency.

For different normalisations of the DFT concerning power spectra read here: https://www.hep.ucl.ac.uk/~rjn/saltStuff/fftNormalisation.pdf

## Perseval's theorem

In general, any well behaved Fourier transform definition must satisfy Perseval's theorem:

$$ \sum_{n=0}^{N-1} x^2 [n] = \frac{1}{N}\sum_{k=0}^{N-1}X^2[k]$$.

This is fundamentally a statement about energy conservation between the two domains. In the continuous domain it can be stated as:

$$$$$$\int_\infty |x(t)|^2 dt = \int_\infty |X(2\pi f)|^2 df $$



# Dirac comb

source: https://www.ocean.washington.edu/courses/ess522/lectures/06_diraccomb.pdf

The dirac comb function $w_T$ (although usually represented by the cyrillic leter sha) is given by

$$w_T(t) = \sum_{k=-\infty}^{\infty} \delta(t-kT)$$,

where T is the period of the comb. As you might be able to see, its Fourier transform is also a dirac comb function:

$$w_T(f) = \frac{1}{T}\sum_{n=-\infty}^{\infty} \delta(f -\frac{n}{T})$$,

It looks like this

![[Pasted image 20220204100758.png]].

Looking at the frequency representation we can see that it can be represented as a fourier series:

$$w_T(t) = \frac{1}{T}\sum_{n=-\infty}^{\infty} \exp(\frac{2\pi n}{T}t) = \frac{1}{T}(1 + \sum_{n=1}^{\infty} 2\cos(\frac{2\pi n}{T} t)$$.

The dirac comb fundamentally links the continouos fourier transform with the discrete fourier transform. I really recommend reading the reference. The basic idea is:

1. Multiplying by the dirac comb is equivalent to sampling at a period T. In the dual domain multiplication becomes convolution. Convolution of the dirac comb is equivalent to repeating the spectrum periodically. Think of sliding the original frequency spectrum and bumping into a dirac delta every 1/T. This is exactly the phenomenon of aliasing! By sampling you spawn all possible harmonics of you actual frequency spectrum:

![[Pasted image 20220204112617.png]]

2. Convolving with the dirac comb is equivalent to replication. In the dual domain this must be equal to sampling, as this is just the reverse of 1. So basically convolving with dirac comb is equivalent to assumming that your signal is periodic. At this point only the frequencies located at spacings of 1/T must be non-zero:

![[Pasted image 20220204112551.png]]

Either 1, 2, 1 and 2 or neither 1 nor 2 are possible outcomes of a dual operation.

# Aliasing

When a signal is sampled at a sampling frequency $f_s$, one can only reliably resolve frequencies up to the Nyquist frequency $f_N = f_s / 2$. Frequencies higher than that will get folded into the Nyquist band as shown here (of course one can choose a particular band different from n=0 if some extra information let's determine this). This phenomenon should be somewhat intuitive from thinking of a clock. If one looks at the clock once a day and always sees the same time it is impossible to know if it never moved, if it turned one full day's worth of rotations, if it turned twice as fast as it should and so on. Heck you can't even know if it's turning backwards at precisely one day per day (this is the intuition about 'negative frequencies')! This is the curse of discrete sampling.

Basically one is stuck with choosing one black branch and one grey branch from this stack and projecting the entire (infinite) stack onto them. Typically the grey branch is chosen (0, $f_N$) and the black branch is chosen ( -$f_N$, 0) as this makes the representation of real signals quite convenient since

$$\cos(x) = \frac{1}{2}(\exp(ix) + \exp(-ix))$$

and a similar expression of sine.

![[Pasted image 20220203145551.png]]
So the obvious question becomes, what is the formula that projects any frequency into the Nyquist band of choice? Intuitively we know the answer: we must simply project the real frequency into the chosen band of the correct colour. To solve this problem numerically we first choose a working band with n=N and a frequency f which will be projected into that band and become frequency $f_{alias}$. As it can be seen from the diagram two options are possible for the black branches: either above or below the grey one. 

$$grey \in (n f_s, n f_s + f_s/2), \ black \in (nf_s \pm f_s/2, (n+1/2)f_s \pm f_s/2)$$.

We will solve the problem in two steps: 

1. Find the location of f within its band, we will chose the minus convention from above for the black bands. This doesn't affect the calculation due to the projection. We can see that the key variable is the distance to the closest sampling harmonic $kf_s$, so we calculate:

$$\Delta f_k = f - kf_s, $$

with $k=round(f/f_s)$ is the rounding operation rounding 0.5 up. Finally the alias frequency will be given by

$$grey: \Delta f_k > 0 : Nf_s + \Delta f_k$$
$$black: \Delta f_k < 0 : (N+1/2)f_s \pm f_s/2 - |\Delta f_k|$$

Voila! Here's a simple python implementation

~~~python
def f_alias(f, f_s, nband=0, sign=-1):
    k = np.round(f/f_s)
    df = f - k*f_s
    if df >= 0:
        return nband*f_s + df
    else:
        return (nband+0.5)*f_s + sign*0.5*f_s + df
~~~

which was tested here: https://swan002.cern.ch/user/paarruti/notebooks/SWAN_projects/DFT/Aliasing.ipynb

and produces clean results:

![[Pasted image 20220203155535.png]]
![[Pasted image 20220203155549.png]]
![[Pasted image 20220203155557.png]]
# Windowing

The main trade off when choosing a window is between
- high dynamic range: Need to resolve frequencies with different amplitudes (the large one could obscure the other one through spectral leakage), but not too close in frequency.

- low dynamic range/high sensitivity: Can resolve frequencies that are near to each other and have similar amplitudes. Good for noisy environments. e.g. Rectangular window.

For a simple analogy, all filters need to distribute some leakage volume in the FFT. High dynamic range filters do so near the peaks, allowing to have low leakage far from the peak. Low dynamic range filters leak far from the peak, which makes the peaks sharper but everything else more blurry. In other words, you choose a balance between a wide central lobe and small tails or vice versa.

There's no solutions, only trade-offs! #eureka 

![[IMG_20211123_142002696.jpg]]


## Rectangular window

It is given by

1 if $-\frac{T}{2} \leq t < \frac{T}{2}$
0 else

It's Fourier transform is given by

$$F(f) = \frac{\sin(T f)}{T f}$$

In the discrete domain where the sampling is not infinite but a certain number M, we have

$$F[\omega] = \frac{\sin(M \omega /2)}{M \sin(\omega/2)}$$

# Auto-correlation and power density


Auto-correlation is the correlation of a signal with a time displaced version of itself:

$$R_{xx}(t_1, t_2) = E[x(t_1)x^{*}(t_2)]$$,

where E is the expected value calculation. We can think of it as how predictable the next sample is compared to past samples, with R=1 meaning certainly predictable (think of a constant signal for which R=1 $\forall t_1, t_2$) and R=0 meaning impossible to predict (think of white noise for which R=0 $\forall t_1, t_2, t_1 \neq t_2$).

If we focus on wide-sense stationary processes, where the mean does not change over time and the variance is only a function of how long you wait, then we have

$$R_{xx}(\tau) = E[x(t+\tau)x^{*}(t)]$$

The remarkable result known as the Wiener-Khinchin theorem tells us that for processes of this kind the power spectral density is the Fourier dual of the auto-correlation function:

$$S_{xx}(f) = \mathcal{F}\{R_{xx}\}$$

We can connect this result with a typical LTI system with input x, output y, impulse response h and transfer function H to say that:

$$R_{yy}(\tau) = R_{xx}(\tau) * h(\tau) * h(-\tau)$$

and more importantly:

$$S_{yy}(f) = S_{xx}(f) H(s) H^{*}(s) = S_{xx}(f) |H(s)|^2$$

# Ergodicity

An ensemble of trials at a specific moment in time has the same statistical properties as a single trial over a long period of time. In some sense, no trial is special if you run it for long enough.

# Frequency domain analysis

We can analyse spills or other periodic signals in their frequency representation and extract important time domain data. For example, the characteristic function of a Gaussian pdf is also a Gaussian:

$$\mathcal{F} \bigg\{\frac{1}{\sigma\sqrt{2\pi}}\exp\big(-\frac{1}{2}(\frac{t-\mu}{\sigma})^2\big)\bigg\} = \exp(i\mu 2\pi f)\exp(-\sigma^2 (2\pi f)^2/2)$$

We can observe from this relationship that the frequency representation is also a Gaussian with standard deviation $\sigma_f = \frac{1}{2\pi \sigma_t}$. 

It could be interesting to extend this approach to compute higher moments or other distributions different from Gaussian by using their characteristic function. It is also possible to convert back to time domain, but the uncertainty principle would not be our friend. Here we have the CF for a skew normal for example: https://en.wikipedia.org/wiki/Skew_normal_distribution

# Filters

intro: https://community.sw.siemens.com/s/article/introduction-to-filters-fir-versus-iir

exploration: https://swan003.cern.ch/user/paarruti/notebooks/SWAN_projects/DFT/Filters.ipynb

- FIR (Finite impulse response) filter: input is convolved with some weighting function in the time domain once.
- IIR (Infinite impulse response) filter: input is convolved recursively with weights and output of previous convolution.

FIR filters are faster, but they can produce unstable behaviour and non-constant phase shifts.

Quick test with peak detection filter: [scipy.iirpeak](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.iirpeak.html) for peak detection to be used in finding transfer functions at specific frequencies. I wonder what happens to the negative pair. Does the signal become complex?

The negative complex is still there but amplitudes are not as well conserved as I thought:

![[Pasted image 20220215174320.png]]


# Acquisition length, wer, noise to signal ratio

When one is looking for a specific frequency contribution in a spectrum, several things can be done in terms of statistics (averaging in time, averaging in frequency, prolonging acquisition...). How does each of these help with the noise to signal ratio?

If the noise comes from a random process (like a Poisson distribution, which is a typical assumption) one expects to get a flatish noise floor. Read more about this here: [[Poisson limit]]. The main takeaway is that the signal to noise ratio improves with $\sqrt{N}$ for both increasing the acquisition time or averaging over several acquisitions.

# Histograms

If we know the expected frequency we are looking for in a dataset, say, for example, injected ripple in a spill, we may start by binning the data in the correct way to minimize the leakage of the FFT. For an array of timestamps $\bar{t}$ and frequency $f$, we may be interested in computing the FFT so that the first $n$ harmonics of $f$ match perfectly with the FFT bins. To achieve this, we will compute the number of bins needed in the frequency domain and then compute the correct binning interval $\Delta t$ and number of bins $N$.

We know that our frequency bins must have size $\Delta f = \frac{f}{m}$, where m is an integer. This will align our frequencies the way we want. Now we exercise the two main constrains:

$$N\Delta f = N\frac{f}{m} \geq 2 n f$$ and $$N\Delta t \geq t_{max}-t_{min}$$. We can use the basic Nyquist identity $\Delta f = \frac{1}{N\Delta t}$ to arrive at (from the second inequality):

$$m \geq f (t_{max} - t_{min})$$. We will take the minimum 'required' by simply computing the ceiling of the l.h.s. Then this can be plugged into inequality 1 and again we can take the ceiling (which is kind of unnecessary since n and m are already integers and so we can replace the inequality for an equation if we simply want the lowest number). Now one can get $\Delta t$ from the Nyquist inequality and we are set! We histogram in bins of length $\Delta t$ and we need N of those (you actually need N+1 if you are using numpy, since it will give you the edges, which you then need to convert to one less centres, see my implementation below). The we can feed this to an fft and profit!:

~~~python
def bin_array(xarray, freq, plot=False, nnyquist=10):  
    """  
    Bins an array to ensure a particular Nyquist frequency.  
    The maths are explained in my obsidian file: Signal Processing.md , section 'histograms'.  
    Parameters    ----------    xarray: np.array    freq: float    plot: bool    nnyquist: int  
    Returns    -------    dict  
    """  
    min_x, max_x = np.min(xarray), np.max(xarray)  
    dx = max_x - min_x  
    m = ceil(dx*freq)  
    df = freq/m  
    N = 2*nnyquist*m  
    dt = 1/N/df  
    bins = np.arange(min_x, min_x + (N + 1)*dt, dt)  
    hist, bedges = np.histogram(xarray, bins=bins)  
    benters = 0.5 * (bedges[1:] + bedges[:-1])  
    print('update 3')  
    fig, ax = None, None  
  
    if plot:  
        fig, ax = plt.subplots(2, 1, figsize=(20, 14))  
        ax[0].plot(benters, hist, color='skyblue')  
        ax[0].set_xlabel('Time [arb.]')  
        ax[0].set_ylabel('Intensity [arb.]')  
  
        ax[1].plot(benters, np.cumsum(hist), color='pink')  
        ax[1].set_xlabel('Time [arb.]')  
        ax[1].set_ylabel('Integrated intensity [arb.]')  
  
    return {'x': benters, 'y': hist, 'fig': fig, 'ax': ax}
~~~



links: [[MDs 2022]], [[MedAustron]], [[Empty bucket channelling]]
tags: #md 

CIVIDEC data: [https://cernbox.cern.ch/index.php/s/22EnuHtGIqj7yLD](https://mmm.cern.ch/owa/redir.aspx?C=N87jRwd9YQZq3ZldxsZU62YBZR-IbM0cnAA_MrhKPLH5vf5wRw7aCA..&URL=https%3a%2f%2fcernbox.cern.ch%2findex.php%2fs%2f22EnuHtGIqj7yLD)

first numbers: https://swan006.cern.ch/user/paarruti/notebooks/MedAustron/studies/empty_bucket/speed_up_and_bunching_first_numbers.ipynb

- [x] Compute the dependence between voltage and frequency offset
![[Pasted image 20220325112428.png]]
- [ ] Dependence between frequency offset and radial loop: 1 mm -> 120 Hz
- [x] Semi-analytical or numerical dependence of bunch length
![[Pasted image 20220325112448.png]]
![[Pasted image 20220325112504.png]]
- [x] Semi-analytical or numerical dependence of particles out

![[Pasted image 20220325112821.png]]

![[Pasted image 20220325112809.png]]



- [x] Semi-analytical or numerical dependence of speed-up

![[Pasted image 20220325112834.png]]

![[Pasted image 20220325112844.png]]
- [x] Prepare little script/notebook for computing bunch length from Fourier

~~~python

import matplotlib.pyplot as plt  
import scipy.fftpack as sfft  
import scipy.signal as signal  
import numpy as np  
import seaborn as sns  
  
from functools import partial  
from scipy.optimize import curve_fit  
from scipy.signal import find_peaks  
  
  
# Fitting:  
# ----------  
  
def centred_gauss(x, *p):  
    """  
 Computes gaussian pdf with zero mean.  
 Parameters ---------- x: np.array Coordinates in pdf. p: 2-tuple Amplitude (Normalisation constant), standard deviation.  
 Returns ------- np.array  
 """  
 A, sigma = p  
    mu = 0  
 return A * np.exp(-(x - mu) ** 2 / (2. * sigma ** 2))  
  
  
def fit_gaussian_from_freq_peaks(freqs, fspill, freq, npeaks=2, plot=False, complex_spill=None):  
    """  
 Finds frequency peaks of Fourier spectrum and fits a centred gaussian.  
 Parameters ---------- freqs: np.array Frequencies. fspill: np.array Fourier mode magnitudes (real, non-negative). freq: float Frequency of first harmonic. npeaks: int Number of peaks to search for. plot: bool Plot the output fit. complex_spill: np.array Complex amplitudes.  
 Returns -------  
 """ dfreq = (freqs[1] - freqs[0])  
    fnorm_floor = int(np.floor(freq / dfreq))  
    fnorm_ceil = int(np.ceil(freq / dfreq))  
    max_fnorm = (npeaks+1) * fnorm_ceil  
    trimmed_freqs = freqs[fnorm_floor: max_fnorm]  
    trimmed_fspill = fspill[fnorm_floor: max_fnorm]  
  
    peaks = find_peaks(trimmed_fspill, distance=fnorm_floor, height=fspill.mean())  
  
    heights_peaks = peaks[1]['peak_heights']  
    fnorms_peaks = peaks[0]  
    freqs_peaks = trimmed_freqs[fnorms_peaks]  
  
    # Add the DC component  
  
 if np.any(freqs==0):  
        dc_peak = float(fspill[freqs==0])  
        heights_peaks = np.append(dc_peak, heights_peaks)  
        freqs_peaks = np.append(0, freqs_peaks)  
  
    # p0 is the initial guess for the fitting coefficients (A, mu and sigma above)  
 p0 = [heights_peaks.max(), freqs_peaks[1]]  
    coeff, var_matrix = curve_fit(centred_gauss, freqs_peaks, heights_peaks, p0=p0)  
    f_std = coeff[1]  
    t_std = 1 / (2 * np.pi * f_std)  
  
  
    # Grab complex information  
  
 if complex_spill is not None:  
        trimmed_complex = complex_spill[fnorm_floor: max_fnorm]  
        complex_peaks = trimmed_complex[fnorms_peaks]  
        if np.any(freqs==0):  
            complex_peaks = np.append(dc_peak, complex_peaks)  
    else:  
        complex_peaks = None  
  
 # Get the fitted curve and plot  
  
 f, ax = None, None  
  
 if plot:  
        hist_fit = centred_gauss(freqs, *coeff)  
        f, ax = plt.subplots()  
        for f_peak, height_peak in zip(freqs_peaks, heights_peaks):  
            ax.scatter(f_peak, height_peak, color='red', marker='s')  
        ax.plot(freqs, fspill, label='Data', color='skyblue')  
        ax.plot(freqs, hist_fit, label='Fit to peaks', color='fuchsia', linestyle='none', marker='.', alpha=0.5)  
        ax.legend()  
        ax.set_xlabel('freq. [Hz]')  
        ax.set_ylabel('Intensity [arb.]')  
        ax.set_title(r'$\sigma_t$={} [1/f]'.format(t_std*freq))  
  
    extra_dict = {'heights': heights_peaks,  
 'freqs': freqs_peaks,  
 'complex': complex_peaks,  
 'fig': f, 'ax': ax, 'coeff': coeff}  
  
    return t_std, extra_dict

~~~

# Notes

jupyter: https://swan004.cern.ch/user/paarruti/notebooks/MedAustron/studies/empty_bucket/MD%20March%2026%202022.ipynb
logbook: https://easyredmine.medaustron.at/issues/22729

- The QIM already has its own 4kHz line, but it should be much smaller than the ripple.
- I think 100 ms should be more than enough for the high freq measurements since we get a df of roughly 10 Hz and the computation takes under 5 s (Dependence should be $O(n\log n)$)

![[Pasted image 20220326225036.png]]
- Taking a look at the old channelling on shot:
![[Pasted image 20220326232617.png]]
- From old measurement, channelling on bunch length estimation looks really consistent, for channelling off one of the shots goes a bit crazy:
![[Pasted image 20220326233950.png]]
Actually it seems to fit correctly:

![[Pasted image 20220326234219.png]]

For the other shots it doesn't even find the peak: ![[Pasted image 20220326234332.png]]

- The 4kHz line looks relatively stable (300 ms window, it gets better with longer windows probably because of leakage):
![[Pasted image 20220327014641.png]]

- I also checked that I am indeed detecting the correct amplitude:

![[Pasted image 20220327014706.png]]
- The settings from extrapolating from carbon already shows better bunching than the nominal setup:
![[Pasted image 20220327031153.png]]
- The first shot looks especially nice:

 ![[Pasted image 20220327031223.png]]


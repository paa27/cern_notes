links: [[Signal Processing]]
tags: #theory #simulation 

# Chunky DFT

Instead of trying to compute the Fourier transform of all frequencies we focus on a small chunk that is specified by the user. For example, for empty bucket channelling structures it is ridiculous to compute the FFT from 0 to 200 MHz if we know the region of interest is within 1kHz of 200 MHz and its harmonics.

My first question is whether there is a way of still keeping it Fast by exploiting the same tricks as in the FFT. NO

Implementing this naively gives us the following. We are only interested in n frequencies and our time signal has N points. Computing the entire FFT gives us time $O(N\log N)$, whereas this naive technique gives us $O(nN)$. So it will only be faster if $n < log N$ . This really makes you appreciate the speed of the FFT.

The fact that I want neighborhoods of frequencies might help! https://www.reddit.com/r/learnpython/comments/nr1zw5/compute_fft_for_only_a_subset_of_frequencies/ I can multiply by the carrier (central) frequency exponential,  low pass filter, decimate, and fft (this is the [heterodyne](https://en.wikipedia.org/wiki/Heterodyne) process).

Maybe this implementation? https://www.mathworks.com/help/dsp/ref/dsp.zoomfft-system-object.html

python implementation:  https://github.com/lidapang/zfft/blob/master/zfft/zfft.py

# Non-uniform  FFT

python implementation: https://pypi.org/project/pynufft/


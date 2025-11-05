
# Review II

**Summary**

I appreciate the authors’ revisions and supplementary material. However, two main concerns remain: (1) the quantitative link between halo bandwidth and spill quality is still largely empirical, with limited theoretical foundation; and (2) the measurement section does not substantively support the paper’s core hypothesis due to the choice of dp/p spread.

Overall, I find the topic timely and potentially impactful, and I believe addressing these points would significantly strengthen the paper.

**Questions/Comments**

III. Schottky spectra of strong nonlinear beam motion
- Figure 4: The authors state that the "solid lines are added purely to guide the eye". However, it is clear that the data point have not been "naively" connected and that a functional form has been assumed instead. The authors should comment on that.
- Eq. 4: the authors have now put forward an equation relating spill quality to the halo's frequency spread, trying to quantify how the halo's frequency spread impacts spill quality. However, is there any theoretical foundation for this relationship?  It is difficult to see why this formula should hold in general, when no mechanism is provided for it. For example,
	- The authors draw an analogy between their system and the theory of excited resonators, mentioning "resistive" and "reactive" coupling. Can any of the theory in this domain help them arrive at Eq. 4?
	- Is c_{v, \infty} the coefficient of variation obtained from the Poisson spill, which would act as the noise floor limit?
	- Can we relate the fitting parameter b to an asymptotic minimum of the relative frequency spread? It seems to be playing such a role.
	- Alternatively, if no foundation can be provided, the authors should emphasise the empirical nature of the equation.

IV. Comparison to dual and many-band excitation
- L. 412-423: The authors attempt to qualitatively explain why the dual-band excitation provides an improvement that is larger than the one predicted by combining Eq. 4 plus the "bandwidth averaging" rule introduced for multi-band excitations. They attribute the discrepancy to the "nonlinear nature of the particle dynamics", combined with the fact that the "detuning corresponds to a frequency change in opposite directions for upper and lower sidebands". Could they provide some evidence for this mechanism?

V. Comparison to measured spills

In my view, the authors should be able to show that the functional dependencies predicted in simulation (e.g. Fig. 4) are reproduced in measurement, at least to some degree. Such dependencies are the core contribution of the paper, along with the hypothesis to explain them via the frequency spread of the beam halo.

Instead, the measurements were taken with a beam with very small dp/p spread. In this regime, the coefficient of variation is practically insensitive to the excitation harmonic and the pile-up is dominated by the Poisson-rate cutoff. While the authors’ theory does predict this insensitivity (cf. Figs. 10 and 13), this raises the question of why a working point was not chosen where the studied effect has a measurable impact on spill quality.

I understand that machine time is constrained, but it would greatly strengthen the paper if data were collected at a working point where spill quality clearly depends on the excitation harmonic. The simulations (Fig. 4) suggest this should be feasible, for instance by deliberately increasing the dp/p spread before extraction.

If acquiring new data is not possible, I would suggest removing or significantly shortening the measurement section. This would help the paper remain focused on its core claim without potential distractions.





# Text II
![[nc10503z_resub.pdf]]

![[NC10503Z-1.pdf]]

# Review

**Summary**

The authors aim to understand how the RFKO excitation of different betatron sidebands relates to spill quality. Their key contribution, in my view, is that they identify an important relation between the betatron spectral width of the excited sideband and the obtained spill quality. In particular, they observe that the wider the betatron bandwidth of the beam halo (i.e. particles near the extraction separatrix), the better the spill quality. They also propose a plausible mechanism for this: the exciter's spectrum, which must be wide enough to excite the whole beam spectrum, will couple more effectively to the halo if itself has a larger bandwidth (i.e. the two spectra will have a larger overlap). Then, they show how this hypothesis allows them to explain certain parametric dependencies both in simulation and measurements. 

I believe that the study has merit and I am not aware of an equivalent study in the literature. However, I am missing a few links that would help me see the connection they are trying to make in a clear way. I summarise my main points below. I leave more concrete feedback in the **Questions/Comments** section and point out a few minor corrections in the **Style/Grammar** section.

1. In my opinion, the agreement between simulation and measurement is not displayed in a clear enough manner, e.g. by plotting both in the same figure or, at the very least, side by side. When checking by eye, the agreement looks at most qualitative. The authors even state that the parameters used in simulation (in particular the momentum spread) were very different from the ones used in measurements. Could you please re-run the simulations with settings that allow for a fair comparison? I worry that the carry-over may be limited from the insights in simulation to the real machine.
   
2. The authors nicely show how to estimate the width of the betatron sideband. Furthermore, they have the interesting insight that one should focus on the particles near the separatrix when analysing the spectrum. However, they shy away from quantifying the connection between this bandwidth and spill quality. Especially, when comparing the case with multi-band excitation, this concept seems to be abandoned. Could we, for example, build a notion similar to that of beam-coupling impedance where we multiply the excitation spectrum by the beam-halo spectrum to get a sense of "excitation efficiency"? 
   
3. A very interesting literature exists concerning longitudinal noise slow extraction. The authors in fact quote two of the main papers ([7] and [9]). I'd encourage the authors to look at the connections a bit more deeply, since many concepts carry over nicely from the longitudinal to the transverse plane. For example, [7] gives the theoretical framework to relate band-limited noise to a diffusion constant, which is then related to the impact on spill quality. I wonder of the authors could use this diffusion constant to quantify the "excitation efficiency" mentioned above. Moreover, [9] (and its theoretical basis: https://cds.cern.ch/record/2814645) show that one can improve spill quality by applying a higher-power noise only near the resonance boundary, an analogous argument to the study of the beam halo in this paper.


**Questions/comments:**

I. Introduction
- Could you please mention the longitudinal distribution of them beam? Is it bunched? If debunched, does it cover the entire ring longitudinally? If not, this might couple to the exciter harmonic.
- L. 99: why are the pile-up time intervals chosen differently between measurement and simulation?
- L. 112: Id' be curious to know how this signal is generated. In particular, how uniform can you make the spectral density, especially near the edges of the bandwidth?
- L. 113: A band-filtered noise will still be coherent in the timescale ~1/df, where df is the bandwidth. Can you comment if this has any impact on your studies? It looks like for your machine df~50kHz, so it's probably too fast to significantly degrade your spill.

II. Spill quality for single-band excitation
- L. 218: Could you define the chromaticity in the intro, since it's already introduced then? Also, why not use the differential definition of the chroma as dQ/d\delta? 

III. Schottky spectra of strong nonlinear beam motion
- Eq. 3, L. 272: how does the fitted nu_det compare to the same term computed by analysing the beam either semi-analytically or numerically? 
- L. 278: we take the spectrum of the halo to find the correct side-band width, but how is this halo defined? Are your results robust to a different halo width?
- L. 319-327: I think the transit time spread is helpful for low frequencies, but will do nothing beyond frev/3. If the excitation is done at harmonic h, the spill will still keep structure at harmonic h. Can you please help me understand a bit better this statement? "... The overhanging excitation frequencies to be transformed onto the spill structure in baseband..."
- L. 327: for me, it is not obvious why a single sinusoid helps reduce the imprint. Perhaps it will become obvious when you help me understand the statement above.

IV. Comparison to dual and many-band excitation
- The paper had built up a qualitative explanation for the single band behaviour, where it is argued that the key is the efficient power transfer from the exciter to the beam halo. This idea is quite similar to beam coupling impedance, where one takes the product of the beam spectrum and the external spectrum. Why do we abandon this framework when trying to explain the multi-band scenario? Instead, we are asked to think of the many-band system in terms of a linear superposition of single-band cases. While intuitively reasonable, I don't think it is clearly demonstrated in Fig. 8, partially because the power does not remain constant across settings.

V. Comparison to measured spills
- L. 477: Why is the simulation not performed with the same settings as the measurement? The authors' hypothesis would be strengthened if simulation and measurement were directly compared and showed quantitative agreement.
- Fig. 9, Fig. 12: The lack of direct comparison to simulation makes it hard for me to understand how well we understand the dependence of cv w.r.t. Q_ex. For example, why does cv degrade again beyond Q_ex = 6 for Fig. 12?
- Fig. 10: why can we not explain this pile-up behaviour simply in terms of Poisson rate/number of particles? The acquisition is at 4MHz = 0.25 us. The pile-up is fairly constant below Q_ex = 2 -> 4.6MHz and starts to decrease beyond that, since there are not enough particles per exciter period. Perhaps this is also what the authors mean, but it is not clear enough in the section.
- Fig. 10, 13: why don't we see similar dependencies to those in Fig. 4? The authors told us earlier that cv and the pile-up follow similar curves (Fig. 1, Fig. 3), but, in measurement, the characteristic peak studied in detail in Fig. 4 seems to be lacking. Is this expected? 


VI. Conclusion
- Perhaps should be adjusted, depending on the responses to the concerns raised above.


**Style/Grammar**

- Interchangeable use of lowercase q_ex and uppercase Q_ex (e.g. Fig. 8 vs. Fig. 9) should be made consistent.
- L. 22: particle becomes unbound -> particle motion becomes unbound
- L. 26: A particular challenge IS. Need to rephrase to match the subject and verb.
- L. 35: to show, that -> to show that
- L. 57: Q_x,ref not defined
- L. 60: qx is defined as the distance between Qx and the nearest integer
- L. 65: it seems much more natural to use something like n instead of t for a unitless turn number.
- L. 68: the beta-function and the phase ARE given by
- L. 70: the spectrUM of the transverse beam motion IS
- L. 73: accounts -> account
- L. 88: corresponds -> correspond
- L. 172: at a higher revolution harmonic
- L. 173: both the ... and the ... are suppressed (no need for -)
- L. Fig. 2: could you make the grey shading slightly more opaque? Difficult to catch at first sight.
- L. 201: is subject to
- L. 306: means that
- L. 349: is a determining factor
- L. 418: were measured
- L. 470: the spill quality, measured ... as stated above, ...
- L. 572: a higher harmonic OR higher harmonics
- L. 591: the present study shows that

**For editor**

I believe that the authors should strengthen their case by quantifying their hypothesis and including direct comparison of simulation to measurement. In my opinion, the current argument relies too strongly on qualitative explanations. That being said, I think the idea has potential for publication, if the authors address this explanatory gap. 

# Text



![[NC10503Z.pdf]]








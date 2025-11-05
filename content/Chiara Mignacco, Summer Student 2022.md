links: [[Sloex]]
tags: #simulation 

# Chiara Mignacco

-  +39 3756195646
-   chiara.mignacco@outlook.com
- Preferred dates: -   13 weeks: 27 June to 23 September
- Computer name: pcte25462

# Report/Presentation


------

- Introduce the problem of power converter ripple (probably draw from Michelangelo Pari's paper). Make a clear explanation of source of ripple (quadrupole power converters), to beam (ripple in tune), to experiments (ripple of the extraction rate) and the problems for the experiments (big variations in intensity lead to buffer overflow and events are lost).
- Explain the importance of modelling it and the complications from using an element by element approach. Highlight that simplified models have already had success (point to Michelangelo's paper). 
	- Random models allow us to get rid of the rotation in particle tracking, which is applied to all particles in the deterministic henon model. 
	- Speed-up can also be achieved by simulating model at different time resolutions, since amplitude growth is not required!!
- Introduce basics of sloex and the idea of the Steinbach diagram in your coordinate system. Explain dQ and A=sqrt(emittance), the septum and amplitude growth in the unstable region until reaching the septum. Explain how power converter ripple enters into the picture.
- Explain the concept of transit time. Reference perhaps to slides 30-33 of the presentation from Bryant and something from Pullia (PIMMS is comprehensive: https://cds.cern.ch/record/385378?ln=en). You can take some plots from there to illustrate the point of finite transit time and spread of transit times.
- Explain the replacement of the deterministic amplitude growth with the spread coming from different initial conditions to a model where all particle have same initial conditions but the process is modelled randomly. With enough particles models should be 'close'.
- Introduce your basic model with stable, unstable and extracted and the parameters.
- Talk about how ripple suppression can be understood in time domain (impulse response) and frequency domain (transfer function) and how already the simplest bernoulli draw has both properties that are not so far from slow extraction. (maybe mention that bernoulli -> geometric -> cf of geometric gives us even an analytical expression for this one).
- Start to show your different models and their results, and how we built up in complexity and how we quantified the order of the filter and son on. Perhaps try to stick to physical units (Hz) when discussing frequencies. **You have very nice results, so don't hesitate to spend some time on them!**
- Show that the model is scale independent (we can go less granular than one turn for speed and more granular for precision/sub turn effects)

# Important motivation of project

- First step towards fully probabilistic/bayesian models of slow extraction
- Random models allow us to get rid of the rotation in particle tracking, which is applied to all particles in the deterministic henon model. However, this could still be said about a deterministic model in A.
- Speed-up can also be achieved by simulating model at different time resolutions, since amplitude growth is not required!!
- Simulate longitudinal dynamics only, by sticking the random model on $\Delta p / p$, i.e. replacing rotations and quadratic kicks for restricted random draws.

# Meetings

## 22082022

- We found that that fitting on the square of the inverse $f$ is not a good idea, since the error is small then, but gets multiplied by $f^4$ when going back. So we get errors under-weighted in the most important part of the domain!
- The new routine is 30 times slower or so, mainly due to the histogram at the end. Chiara will attempt to make it fast again by discretizing the extraction times and adding 1 in the array.
- Chiara proposed taking the average geometric response and sliding it across the delay distribution.
- If routine cannot be made fast, I'd suggest going to the double random draw approach.
- I asked chiara to implement a flexible timestep approach.
- I asked chiara to re-run the Michelangelo paper without harmonics of each other and with a larger amplitude of the non-linear ripple.

## 17082022

- Move to a representation of the ripple amplitude in tune, instead of momentum.
- Take the plots from Michelangelo's paper and try to reproduce them.
	- Fig 3. 50 Hz, 70 Hz, 50 + 70 Hz, above and below linear threshold.
	- Fig. 4. Same as 3 but with frequencies past the cutoff: 180 and 200.
	- Fig 5. linear alone, linear + non-linear of 350 Hz (GSI)
	- Fig. 17: scan in chroma and sextupole strength
- Ability to change basis step from turn to some longer period!
- Include empty bucket channelling.
	- 

## 07072022

- Asked to perform a scan on T, the average number of turns to get extracted.
- Asked to get $\Delta$ (change of tune per turn) on a reasonable range w.r.t tune distribution.
- Asked to create a grid of ($A_{in}, f_{in}$)

Source on spectral leakage: https://www.gaussianwaves.com/2011/01/fft-and-spectral-leakage-2/
Source on aliasing: http://ece.uccs.edu/~mwickert/ece2610/lecture_notes/ece2610_chap4.pdf
https://courses.engr.illinois.edu/ece401/fa2020/slides/lec23.pdf


-   Paper on transfer function model of slow extraction: [https://journals.aps.org/prab/pdf/10.1103/PhysRevAccelBeams.24.083501![](https://twiki.cern.ch/twiki/pub/TWiki/TWikiDocGraphics/external-link.gif)](https://journals.aps.org/prab/pdf/10.1103/PhysRevAccelBeams.24.083501)
-   Bode plots: [https://pressbooks.bccampus.ca/engineeringsystems/chapter/frequency-analysis-bode-plots-and-transfer-function/![](https://twiki.cern.ch/twiki/pub/TWiki/TWikiDocGraphics/external-link.gif)](https://pressbooks.bccampus.ca/engineeringsystems/chapter/frequency-analysis-bode-plots-and-transfer-function/)
-   Source on spectral leakage: [https://www.gaussianwaves.com/2011/01/fft-and-spectral-leakage-2/![](https://twiki.cern.ch/twiki/pub/TWiki/TWikiDocGraphics/external-link.gif)](https://www.gaussianwaves.com/2011/01/fft-and-spectral-leakage-2/)
-   Source on aliasing: [http://ece.uccs.edu/~mwickert/ece2610/lecture_notes/ece2610_chap4.pdf![](https://twiki.cern.ch/twiki/pub/TWiki/TWikiDocGraphics/external-link.gif)](http://ece.uccs.edu/~mwickert/ece2610/lecture_notes/ece2610_chap4.pdf)
-   Source on aliasing: [https://courses.engr.illinois.edu/ece401/fa2020/slides/lec23.pdf![](https://twiki.cern.ch/twiki/pub/TWiki/TWikiDocGraphics/external-link.gif)](https://courses.engr.illinois.edu/ece401/fa2020/slides/lec23.pdf)

-   Transverse dynamics 1. [https://cds.cern.ch/record/2234830?ln=en![](https://twiki.cern.ch/twiki/pub/TWiki/TWikiDocGraphics/external-link.gif)](https://cds.cern.ch/record/2234830?ln=en)
-   Transverse dynamics 2. [https://cds.cern.ch/record/2235740?ln=en![](https://twiki.cern.ch/twiki/pub/TWiki/TWikiDocGraphics/external-link.gif)](https://cds.cern.ch/record/2235740?ln=en)
-   Transverse dynamics 3. [https://cds.cern.ch/record/2265117?ln=en![](https://twiki.cern.ch/twiki/pub/TWiki/TWikiDocGraphics/external-link.gif)](https://cds.cern.ch/record/2265117?ln=en)

-   slides on slow extraction: [https://cas.web.cern.ch/sites/default/files/lectures/erice-2017/bryant.pdf![](https://twiki.cern.ch/twiki/pub/TWiki/TWikiDocGraphics/external-link.gif)](https://cas.web.cern.ch/sites/default/files/lectures/erice-2017/bryant.pdf)
-   useful basic accelerator physics: [https://cds.cern.ch/record/235242/files/CERN-94-01-V1.pdf![](https://twiki.cern.ch/twiki/pub/TWiki/TWikiDocGraphics/external-link.gif)](https://cds.cern.ch/record/235242/files/CERN-94-01-V1.pdf)
-   Details of resonant extraction: [https://cds.cern.ch/record/2646489/files/CERN-2018-008-SP%20.pdf![](https://twiki.cern.ch/twiki/pub/TWiki/TWikiDocGraphics/external-link.gif)](https://cds.cern.ch/record/2646489/files/CERN-2018-008-SP%20.pdf)



## Lectures & Docu

Hi Chiara,

I have prepared a couple resources below so that you can get familiar with the typical jargon of accelerator physics and get a sense of the project before you arrive. If you don't have time to look at everything it's not a problem, I ordered them from more basic to more advanced and you can continue reading/watching once you arrive here.

There are 3 video-lectures of transverse beam dynamics by B. Holzer, each of them is roughly 1h. Don't get too bogged in the details, but try to get familiar with the concepts of phase space, emittance, tune and chromaticity.

We use the theory from transverse beam dynamics to formalise the process of slow extraction. I link some slides that give a good summary of slow extraction. They key concepts to understand are that of a resonance, the steinbach diagram representation and the transit time (the time individual particles take to leave the machine). 

Finally, this last paper explains the concept of a transfer function applied to slow extraction. A transfer function maps an input frequency spectrum to an output frequency spectrum. An example of a transfer function would be a low-pass filter. A low-pass filter allows low frequencies to stay in the signal, but suppresses high frequencies above certain cutoff f_{max}. So a low-pass filter applied on an audio file would kill the high pitches and make it sound deeper. Slow extraction has a similar effect on the beam. When inside the machine, the beam is shaken by undesired noise coming from the power supplies powering the electromagnets. This noise is also present in the intensity profile that comes out of the machine, but high frequencies get attenuated. You'll play with a model that reproduces this effect.

I think with this you'll have a good set of references to prepare and also come back to during the project. Please let me know if you have any questions.

Cheers

Pablo

References:

- Transverse dynamics 1. https://cds.cern.ch/record/2234830?ln=en
- Transverse dynamics 2. https://cds.cern.ch/record/2235740?ln=en
- Transverse dynamics 3. https://cds.cern.ch/record/2265117?ln=en 

- slides on slow extraction: https://cas.web.cern.ch/sites/default/files/lectures/erice-2017/bryant.pdf

- Paper on transfer function model of slow extraction: https://journals.aps.org/prab/pdf/10.1103/PhysRevAccelBeams.24.083501

- Bode plots: https://pressbooks.bccampus.ca/engineeringsystems/chapter/frequency-analysis-bode-plots-and-transfer-function/

Others:

- My masters thesis on slow extraction. Sections 2.1 and 2.2 could be helpful: https://cds.cern.ch/record/2749240?ln=en

- useful basic accelerator physics: https://cds.cern.ch/record/235242/files/CERN-94-01-V1.pdf
- Details of resonant extraction: https://cds.cern.ch/record/2646489/files/CERN-2018-008-SP%20.pdf


Can we reproduce something like this plot?

![[Pasted image 20220622173557.png]]



# Meetings

## 20042022

- Logistics: arrival, housing, HR, contract.
- Technical material: CAS videos, something on pdf? Will send a couple light resources
- Project questions, concerns.



----------------

# Recruiting

link: https://recruitment.cern.ch/recruitment/secure/summer/2022

Tips and criteria from Matt to select a student:

1. Quality of student: sometimes hard to tell but don’t let the presentation of the CV fool you ;) … pretty good indicator is motivation in work experience (other studentships) and technical projects done outside university or supporting university life, exam results are important but not critical

2. Length of stay as long as possible

3. As advanced in study path as possible but not yet clear on PhD direction (to give us the best chance of welcoming the student back as DOCT or TECH)

## #funny

- That's deep brah
![[Pasted image 20220302131833.png]]

- This person is already busy for the internship dates: ![[Pasted image 20220302132004.png]]

 - This person is a ![[Pasted image 20220302132159.png]]

- easy game: ![[Pasted image 20220302132559.png]]

- Watch out, cold-blooded physicist: ![[Pasted image 20220302133740.png]]

- Butcher under pressure: ![[Pasted image 20220302173048.png]]
- This person likes cinema (a lot): ![[Pasted image 20220303101221.png]]
- He wanna prove he knows the names of languages in other languages:
![[Pasted image 20220303110057.png]]

## Student ranking

### By Matt

1.  Chiara Mignacco
2.  Christoforos Iakovou
3.  Anna Villani
4.  Matej Vedak
5.  Martin Vasar
6.  Martin Fanev
7.  Christopher Cotsford
8.  Maarten Volkaerts
9.  Oskar Soop
10.  Kieran McDowall
11.  Martina Koppitz
12.  Farad Ali Khan

### By me

1.  Chiara Mignacco
3. Ana Villani
4.  Christoforos Iakovou
5. 10. Martej Vedak
6. Christopher Cotsford
7. Martin Vasar
8. Maarten Volkaerts
9. Martin Fanev
10. Oskar Soop
11. Kieran McDowall
12. Martina Koppitz
13. Fawad Ali Khan



# Lessons learnt

- Don't write long paragraphs, they will just be skimmed.
- Emphasise experience with specifics.
- Don't go over the top with the formatting.
- Be humble, but hit some key words (mainly for HR)
- Put your money where your mouth is. If you are passionate about a topic, show me some activity where you explored the subject. Sentences on the CV have no opportunity cost, but projects imply time spent!

# Submission

link: https://cernbox.cern.ch/index.php/s/sJ2j5E3GJwXbBxL
file: \eos\user\p\paarruti\doc\Summer_2022_Arrutia.docx

## Version 1

 Project Title:

Development of simplified Super Proton Synchrotron models for efficient slow extraction simulations
  

Project Proposal:

The CERN Super Proton Synchrotron (SPS) delivers spills of particles to fixed target experiments in the CERN North Area (NA). Extraction is performed with a $\frac{1}{3}$rd integer betatron resonance and takes around one hundred thousand turns. Current efforts to improve the microstructure of the spill as well as new experimental requests for bunched beams for dark matter searches call for a better understanding of the impact of longitudinal beam dynamics on transverse beam dynamics and losses. The student will work with the ABT Beam Transfer Physics section to develop a particle tracking model that reduces the approximately 1500 magnets of the SPS to a few elements, exploring the trade-offs between computational time and accuracy. Different numbers of elements and positions will be explored and their capacity to reproduce important dynamic effects will be benchmarked.

and construct a model that can capture such effects.

 

Project Training Value:

  

The student will learn the basics of accelerator physics and have the opportunity to apply it to a practical problem in the characterisation of beam slow extraction from a synchrotron. The student will become acquainted with beam optics codes and tools commonly used to simulate beam dynamics for accelerators. The student will get a feel for what is like to work at a large-scale accelerator laboratory in a truly international environment. The student will be able to work with experts in different fields including beam physics, accelerator operation and engineering. There is plenty of freedom for the student to take initiative and make a significant contribution to CERN.

# Split effective sextupole

We can sectorise the the machine into N different sectors and compute the effective sextupole strength in only that sector. Then we can repeat this process N times to get a feel for how it affects the relevant parameter. 

Another idea would be to study the impact of uniformly distributed multipole components. If one assumes the octupole kick is perfectly distributed then that's equivalent to solving the quartic potential in the entire machine:

$$H = \frac{x^2}{2} + \frac{p^2}{2} + k_3x^4$$

Assuming $k_3$ small we'll get a tune shift with amplitude that we can include in our rotation matrix and keep everything symplectic! Now we just have

$\nu_x = \nu_0 + Q' \delta + a_1 J$,

and the goal is to find the constant $a_1$.

So one can think of the two extremes: fully localised multiple and fully distributed multipole and see what happens.

# Put octupole contribution in rotation matrix

We could test the two extremes of symplifying the octupolar contribution of the SPS:
- Find a localised effective octupole.
- Find the uniformly distributed tune shift. From Wiedemann, volume 2, p. 277, the octupolar tune shift is given by: $$\Delta \nu = -\frac{\epsilon}{8\pi}\oint p_3 \beta^2 ds$$, where $\epsilon$ is the emittance.

# Lectures

#funny : a physicist is someone who converts problems into harmonic oscillators.


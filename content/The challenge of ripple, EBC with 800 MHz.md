
- [ ] Show the plot of different problems coming from intensity variations.

### Leading semi-analytical

-  [ ] Introducing the concept of EBC, use ripple model to explain its role in ripple suppression.
- [ ] Speed-up at different locations in the bucket

### Leading results

- [ ] Meas: Momentum speed-up using BGI position or fBCT as proxy
- [ ] Simulation: direct showcase of momentum speed-up

- [ ] Meas: ripple suppression in PS
- [ ] Ideal sim: reproduction of spectra with and without EBC

### Leading big result: 

Choose a date, then: We can do an average of several frequency spectra to get a 'cleaned-up' version of it. Dates:
- 23092022: 
- 13102022: We see the spike in the middle of the spill from not compensating enough for beam loading
- 19102022: I can probably take this one if the spikes are not too bad?
- 01092022: it's at reduced intensity but we seem to have clean data pre/post ebc.

I will use 2309:
- good shots with ebc: 1663947662, 1663947731, 1663947836, 1663947871, 1663947905, 1663947940, 1663948114, 1663948149, 1663948184, 1663948393, 1663948671, 1663948845

#### figures: 
![[Pasted image 20221215132704.png]]
![[Pasted image 20221215132716.png]]
![[Pasted image 20221215132733.png]]
![[Pasted image 20221215132750.png]]
![[Pasted image 20221215132813.png]]
![[Pasted image 20221215132840.png]]
![[Pasted image 20221215132900.png]]
![[Pasted image 20221215132910.png]]
![[Pasted image 20221215132929.png]]
![[Pasted image 20221215132949.png]]
![[Pasted image 20221215133036.png]]
![[Pasted image 20221215133051.png]]
- good shots without ebc: 1663960063, 1663960077,  1663960091, 1663960106, 1663960120, 1663960135, 1663960149, 1663960163, 1663960250, 1663960264

![[Pasted image 20221215133233.png]]
![[Pasted image 20221215133243.png]]
![[Pasted image 20221215133310.png]]
Careful with factor 2 in spectra vs. sinusoid!!

- [ ] Meas: Ripple suppression in operational conditions at CERN SPS. 
- [ ] Ideal sim: reproduction of spectra with and without EBC

### Stellar results

resources: 
- SPS/empty_bucket_channelling/0_thesis/MD27072022_simulation_to_data.ipynb
- SPS/empty_bucket_channelling/0_thesis/cleaned_input_low_freq_noise.ipynb

- [ ] Reduction during operational test
- [ ] Reduction of 50 Hz and 100 Hz for each setting in MD
	- Observation: add error bars by simulating $\pm 25 \%$ and $\pm 50 \%$ of input amplitude, which has been deduced from this:
	![[Pasted image 20221229120311.png]]
	Actual numbers:
	```on, 0: mean: 1.0, std_rel: 0.0, max_rel: 1.0, min_rel: 1.0
	on, 50: mean: 0.03931727428780625, std_rel: 0.09447997285918812, max_rel: 1.1393663453198, min_rel: 0.8252185407035432
	on, 100: mean: 0.030875893230087836, std_rel: 0.346280678681334, max_rel: 1.6258595068415114, min_rel: 0.44261688434101604
	off, 0: mean: 1.0, std_rel: 0.0, max_rel: 1.0, min_rel: 1.0
	off, 50: mean: 0.0505377834376133, std_rel: 0.24493324025959995, max_rel: 1.5661212258153099, min_rel: 0.6152438638815096
	off, 100: mean: 0.16830576991894813, std_rel: 0.20471161151236136, max_rel: 1.3653769111864331, min_rel: 0.713632475547578
	```

Using the transfer function computed from simulation, the normalised input ripples are given by:
~~~
50Hz: [0.32739579 0.40766081 0.5462613  0.66088397 0.76319272]
100Hz: [ 4.97341163  8.52593628 11.92504022 15.69103424 21.20588261]
~~~



	- 4 runs in total: one for each ripple freq. and each cavity freq. They are stored in the following format: ```{cav['name']}_ripple_{freq_Hz}_Hz_from_meas```


Cavity settings for operational tests: 

links: [[Sloex]]
tags: #project 

Next Ion Medical Machine Study
# Projects

## General understanding of the ring

- Total dpp is 2e-3 and 1 sigma stopband is 5e-4 ! Very hard to do chromatic extraction
- The total extraction takes approximately 40 million turns
- 

## RF phase displacement



# Resources

## Parameters of the ring

From Rebecca Taylor:

~~~python
'helics' : {'emit_nx': 3e-6,
              'dpp_0': 1.0e-3,

              'dpp_half': 1.0e-3,

         'particle': 'helium'}

'helics': {'length': 35.09,

       'energy': 4.6, # Total E = KE + M_He = 0.22*4 + 3.72

       'q1': 7/3,

        'dq1': -3.09, # natural chroma

       'gammatr': 3.36860659,

       'flattop': 10, # Typical extraction flattop in seconds

       'x_septum': -0.075, 

       'beta_septum': 17.2,

       'sext_str': 9.9, # virtual sextupole str

        'max_GV': 2.8e-6, # max RF voltage in GV

        'harmonic': 1}
~~~

# Meetings



## 20250508, Discussion with Elena Benedetto
- Vincenzo is a PhD student (expected completion: Winter 2027) working within NIMMS on slow extraction using RFKO, under the supervision of Elena Benedetto.
- He is interested in contributing to HEARTS R&D by gathering measurement data for his thesis.
- His focus will be on feed-forward gain control to regulate spill flux, intensity, and shape, tuning the algorithm for two use cases: a long rectangular spill (HEARTS requirement) and a short, intense burst (relevant for FLASH therapy).
- Starting from late June/July, Vincenzo will join MDs, learning PS RFKO operation by shadowing Cristopher, Kacper, and OP.
- Regular updates will be shared within the HEARTS context in the SLAWG, involving Ruben, Elena, Pablo, Cristopher, Vincenzo, Matt, and others.
- ABT and STI will provide guidance, but Elena Benedetto retains full responsibility for supervising and reviewing Vincenzo’s academic work. Elena and Vincenzo should draft a work plan of 2025 so that Vincenzo’s activities can be integrated into the collective HEARTS R&D effort and the MD schedule, as well as to ensure integration into Vincenzo's workload.
- Vincenzo’s contributions will be acknowledged, with opportunities to co-author HEARTS reports and other academic publications.
- The collaboration effort will extend until the end of 2025, with possible extension: the feed-forward regulation is highly relevant for the 2025 PS Pb run (~Oct). We aim to have a prototype ready by then, with further tuning during the run.

- Vincenzo may also apply his MD experience to explore other topics, such as resonance crossing using a fast kicker.

- Mostly limit discussions to the SLAWG
- Ensure that work plan is defined by Elena and student

Other topics:
- Elena moving ahead with Jan B.'s low consumption septum and how to integrate it in the He lattice.
- Elena applying for funding for a small medical facility using Carbon ions.

After discussion with Matt and Wolfgang:
- **Vincenzo is a PhD student (expected completion: Winter 2027)** working within NIMMS on slow extraction using RFKO, under the supervision of Elena Benedetto. He is **interested in contributing to HEARTS R&D** by gathering measurement data for his thesis.

- His **focus will be on feed-forward gain control to regulate spill flux**, intensity, and shape, tuning the algorithm for two use cases: a long rectangular spill (HEARTS requirement) and a short, intense burst (relevant for FLASH therapy).

- **Starting from late June/July, Vincenzo will join MDs**, learning PS RFKO operation by **shadowing Cristopher, Kacper, and OP.**

- **Regular updates will be shared within the HEARTS context in the SLAWG**, involving Ruben, Elena, Pablo, Cristopher, Vincenzo, Matt, and others.

- ABT and STI will provide guidance, but **Elena Benedetto retains full responsibility for supervising and reviewing Vincenzo’s academic work. Elena and Vincenzo should draft a work plan of 2025** so that Vincenzo’s activities can be integrated into the collective HEARTS R&D effort and the MD schedule, as well as to ensure integration into Vincenzo's workload.

- Vincenzo’s contributions will be acknowledged, with **opportunities to co-author HEARTS reports and other academic publications.**

- The **collaboration effort will extend until the end of 2025**, with possible extension: the feed-forward regulation is highly relevant for the 2025 PS Pb run (~Oct). We aim to have a prototype ready by then, with further tuning during the run.


## 20250407, Discussion with Vincenzo

- End of PhD Winter 2027
- Action: talk to Chiara
- Action: follow up with Elena
- Proposals
	- kicker-based third-integer extraction
	- RFKO with high gain
- [x] #task Check Vincenzo with Chiara 🔽 📅 2025-04-21 ✅ 2025-05-08

## 20240227, Presentation on RF techniques
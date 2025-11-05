links:
tags: #project 

Injectors Performance Panel

# Meetings

## 20250523

- [x] #task Prepare SOX and 50Hz presentations for IPP 🔼 📅 2025-05-26 ✅ 2025-05-23

SOX & 50Hz correction: [https://indico.cern.ch/event/1535269/](https://indico.cern.ch/event/1535269/ "https://indico.cern.ch/event/1535269/")

## 20240830, Spill quality ripple

- [x] #task Prepare slides for IPP on spill quality 📅 2024-08-30 ✅ 2024-09-02
	- Super-cycles with HiRadMat -> clock that keeps track of which cycle you are in?
	- EBC automation
	- Power converters off vs. on -> Can we have better DCCTs
	- Transfer function for all SPS magnets

## 20230811, Empty-bucket channelling
Event: [https://indico.cern.ch/event/1309521/](https://indico.cern.ch/event/1309521/)
- [x] #task Prepare slides for IPP (8 min presentation) ⏫ 📅 2023-08-10 ✅ 2023-08-10

- [ ] Have a look at macrostructure of spill for bucket scan. Can I see the problem with the global optimum from simulation?
- Update on MDs: agreement with sim, global v. local optimum, reduction on extracted intensity.
- Show histograms of ripple amplitudes, before and after EBC.
- EBC is operational, will be interesting to see when LHC is back. In principle the configuration should be quite robust as operators adjust the tune to start the spill always at the same time.
- Give example of the controllers freezing?
- Show histograms of controller gains
- The FFT of the controller phase will show the variations in the grid?
- Check expected emittance blow-up at this value

Reasons for reduced transmission:
- Change in supercycle
- Change in intensity at flattop. Good example
	- Spill at (UTC) 2023-08-08 18:30:57 vs 2023-08-08 18:45:07
- BSGs for beam size:
	- BSGH.210023 (length)
	- BSGH.210350 (width)

## MD days 2022


link: https://swan002.cern.ch/user/paarruti/notebooks/PS/rf/channelling_with_sloex_in_the_PS.ipynb

Indico: [https://indico.cern.ch/event/1107555](https://mmm.cern.ch/owa/redir.aspx?C=FX0rHI1F3uLHgtahyAFZ8D7xwM3VT1SZRs2pqTzuL6jXD3dNBy7aCA..&URL=https%3a%2f%2findico.cern.ch%2fevent%2f1107555)

Duty factor with channelling on and off at 1kHz with a 100 ms rolling window

![[Pasted image 20220207165312.png]]

Data from [[Channelling with Sloex in the PS]].
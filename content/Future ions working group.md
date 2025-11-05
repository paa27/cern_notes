links: [[RF Knockout (RFKO)]]
tags: #experiment #project 

# Resources

- How ion beam rigidity is different from proton: https://uspas.fnal.gov/materials/13Duke/SCL_Chap3.pdf
- Summary of the facility: https://accelconf.web.cern.ch/ipac2022/doi/JACoW-IPAC2022-WEPOST012.html 
- Indico: https://indico.cern.ch/category/16427/
- PBC report overleaf: https://www.overleaf.com/project/6220f4a41a300c60bea07e54

# Studies

## Extraction efficiency for ions

Presentation by Tirsi: https://indico.cern.ch/event/1424180/contributions/5989878/attachments/2886091/5058534/IoT_NA60+_Update2.pdf

![[image_20241120.png]]

dir: 1_Projects/SPS/optics/ions_na_transmission.ipynb

Proton extraction efficiency: ~95% without crystal (https://inspirehep.net/files/4f3843b4bf267065694eb7f694f6e23f)

- Synergy with study from Luke Dyks on lowest proton energy that we can extract from SPS
- Should look into sparking in the ZS when using heavy ions
- What is the extraction efficiency? Protons minus crystal is reasonable? 96 pct efficiency or so
- Is beam split? Losses at splitters around 4 pct for each
- How low do we want to go in energy as a lower bound? 
- How would we keep a constant spiral step as the emittance gets larger?

Energy range: ~100-400GeV proton equivalent (i.e. factor 2 in beam size)

directory: 1_Projects/SPS/optics/ions_na_transmission.ipynb

TODO:
- Values for normalised emittance?
- Lowest bound for required extraction energy?
- Will the beam be split?

Fast extraction at 100GeV: https://cds.cern.ch/record/1574606/files/CERN-ACC-2013-0079.pdf
- Transport issues in horizontal plane? Needed to rematch optics

The 1999 SPS ion run was done with 40 A GeV/c ?

### Estimate from historical data

Ion programme:https://s3.cern.ch/inspire-prod-files-3/39cb363a98b33af052a9ad45856f9c90

Pb physics program LHC 2018:
![[image_20240529.png]]

Pb program SPS:
![[image_20240529-1.png]]

Take the intensity in the ring vs. the intensity on the BSI or on the BLMs...
Assume that high energy ions have the same efficiency as the protons -> 95%

NXCALS variable for energy:
NXCALS variable for bsi:
NXCALS variable for extraction losses:
NXCALS variable for ring intensity: 

Can use two energies of Pb 2018 (36.78, 380.49)
![[image_20240529-6.png]]

![[image_20240529-5.png]]



![[image_20240529-2.png]
I take the integrated intensity over 15 min just before extraction and at the three targets: T2, T4, T6

![[image_20240529-3.png]]


### Vertical aperture at MSE, MST

TPST dimensions document: https://edms.cern.ch/ui/file/1491626/1.0/SPS-TPST-EC-0001-10-00.pdf

TPST is the protection device for the septa
TPST vertical aperture for circulating beam: 0.273 m, total aper
TPST vertical aperture for extracted beam: 20mm, total aper
Vertical beta at TPST: 38 m

Document for septum dimensions: [CERN-SPS/ABT/77-15](https://cds.cern.ch/record/1020508?ln=en)
MSE vertical aperture for extracted beam: 20 mm full aper
MST vertical aperture for extracted beam: 20 mm full aper
MSE vertical beta: 25 m
MST vertical beta: 40 m

Beam properties
Normalised emittance of 1 mm.mrad seems reasonable from [Theo](https://indico.cern.ch/event/1337597/contributions/5634060/)

## Apertures in TT20

- Horizontal beam size will remain unchanged, since spiral step is adjusted, although angular spread will be bigger...


### Horizontal bump becoming too small

Aperture restriction moves to different element


### Horizontal extraction with large emittance

Look at Linda's thesis

![[image_20240522.png]]

# Meetings


## 20241206, ABT request for ICU

indico: https://indico.cern.ch/event/1486881/
Reyes requests the study of a stripping foil in ETP, which would almost fully strip the ions before injecting them into the PS.

## 20240913

CodiMD for measurements of SFTION beam: [https://codimd.web.cern.ch/s/QV1H4jW2e](https://codimd.web.cern.ch/s/QV1H4jW2e)

## 20240710, 


## 20240221, PBC for ions

- [x] #task Look at a first estimate of the extraction efficiency for the PBC working group 🔼 📅 2024-04-24 ✅ 2024-05-29

MSE vertical aperture:
MST vertical aperture:
MSE vertical beta: 25 m
MST vertical beta: 40 m

- [x] #task Inform Matt about the output of the meeting 🔼 📅 2024-03-22 ✅ 2024-03-22
	- Can we take a look at the vertical aperture limitation at extraction to see how low we can go in extraction energy?
	- 

## 20240314, operational scenarios + LEIR Brho range

![[image_20240314-5.png]]

- We could possibly have lead back in 2027 for Cristopher. At the moment the schedule does not include it, since it prioritises Boron 
- Run 5/ Run 6 -> Can we run in LEIR?
- Can we stay in flattop in LEIR? For how long?
- EBIS source might not provide enough intensity to provide HEARTS. Run the numbers?
- Action: Reyes will provide the space-charge limit to Richard and he will run the numbers.
- What is the limit of the electron cooler? We miss 200 ms every injection?
- LEIR can give us around 60MeV/n with current ion charge states for Pb, Xe, Kr, Ar, O 

![[image_20240314-6.png]]

## 20240229, Ion brainstorm

- Ion separation for equivalent A/q (strip)


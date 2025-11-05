links: [[PS]] , [[LEIR]]
tags: #project 

# Resources

Chimera report

![[HEARTS_D7_2_report_3v2.pdf]]

Preparation for KT fund proposal

![[Preparation of KT Fund proposal for HEARTS@LEIR 0v1.docx]]

# Studies


## HEARTS beam size

Huge beam (variation pm 10 pct in 40x40):

array([0.1466531 , 0.00350502, 0.10400411, 0.05195566, 0.219329 , 0.21923036, 0.1042114 , 0.06348121])

![[image_20241022-1.png]]

Huge beam (variation pm 5 pct in 40x40):

array([5.38167137e-01, 2.21627274e-01, 1.03981090e-01, 2.10228378e-04, 1.54431525e-01, 2.18914977e-01, 1.04392000e-01, 0.00000000e+00])

![[image_20241022.png]]



![[image_20241018.png]]

## HEARTS/CHIMERA adjustable energy

- Did you already model the beam propagation with this energy loss effect?
- Probably only need to trim the bends.
- Resources from Eliott
	- https://indico.cern.ch/event/1337597/contributions/5634847/
	- https://indico.cern.ch/event/1360706/contributions/5728144/attachments/2791751/4876085/IPP_MD_days_2024_E_Johnson.pdf
	- PID controller: https://gitlab.cern.ch/eljohnso/chimera_scripts/-/blob/master/pid_rfko.py?ref_type=heads

# Meetings

## 20251030, SLAWG update on RFKO
Points to discuss
- What is the plan for this run in terms of RFKO settings? plan for next runs
- intensity to gain knob

Minutes:
- 13:12
- Matt suggests to do detailed time-dependent chroma/tune measurements
- Ruben asks if the spill time length can be chosen -> yes, it is a free parameter before starting the optimisation
- Only thing left is to take into account extracted intensity.

## 20250805, Transfer line studies for 2025


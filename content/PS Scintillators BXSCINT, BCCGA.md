links: [[PS Spill monitor]], [[PS]]
tags: #hardware #measurement 

# Notes

- Responsible: Inaki Ortega Ruiz, Joselyn Tan
- In the FESA navigator BXSCINT_1000, BXSCINT_1001
- They can acquire at 2.5 kHz, maybe even faster
- Currently acquiring at 50 Hz via the XSEC. WS -> Extraction-61 -> EA-Instrum
- The property we want is countsCoincidence
- The memory holds 1024 points

# Debugging

TO reset the device:

Hacer ssh a cs-ccr-abbi4: ssh cs-ccr-abbi4
Cuando estas en abbi4, hacer reset del FEC: rem_reset -p cfc-157-btdc

# Different electronics

## BXSCINT_1000, BXSCINT_1001 

2.5kHz and limited to 1024 samples

## BXSCAL_1100, BXSCAL_1101, BXSCAL_1102

Up to 5kHz works well, long buffer!

Potentially could be pushed to 10kHz

The third one is the coincidence of the 2 PMTs

The sampling rate can be changed via the eaConfig - > counterSampling

## BXTDC_1000, BXTDC_1001, BXTDC_1002

Very fast, up to 8ns, but 1MHz probably the limit due to the processing modules.

Not limited in buffer either.scal

Time-to-digital converter is a possible way of increasing the sampling rate.

![[cgtdc_manual.pdf]]


# Device schematic

![[scint.jpg]]



# Plots and data

- [[Data analysis Channelling 15102021 and 06102021]]

## Fast TDC Measurements

![[Pasted image 20211104143855.png]]
![[Pasted image 20211104143903.png]]
![[Pasted image 20211104143908.png]]

# Meetings

## Meeting 11/09/2024

- Inaki proposes to connect oscilloscope in the future
- Inaki will connect the TDC to the crate. 
- [x] #task Follow up with Inaki about TDC 🔽 📅 2024-09-25 ✅ 2024-10-24


## Meeting 27/10/2021

- A new device is available on FESA: BXSCAL_1100, 1101, 1102. The last is the coincidence.
- The sampling rate can be changed via the eaConfig - > counterSampling
- Ideas:
	- Reduce the gain of the voltage plates to decrease electron production to fight saturation.
	- Change the gas from N2 to Ar, to get a factor 1000 increase in events.
- They will install a TDC (Time to Digital Converter) connected to the BXSCAL with names BXTDC_1000, 1001, 1002.

- LTIMs:

	-   F61X.SSPILL-TDC-N & F61X.ESPILL-TDC-N for the TDC
	-   F61X.SSPILL-EA1-N-4 (700) & F61X.ESPILL-EA1-N-4 (1500) for the Scaler.
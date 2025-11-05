links: [[MDs 2022]]

logbook: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3622435

data (ebc on): /eos/experiment/na62/user/p/piandani/GTKRFtest_2022-09-01/23092022_012376

data (ebc off): /eos/experiment/na62/user/p/piandani/GTKRFtest_2022-09-01/23092022_012377

NA62 data: 

![[Pasted image 20221214163251.png]]

I will copy these data privately to:



- [x] Turn off the 800 MHz before phase jump
- [x] Run reference shots without effective voltage but with the dpOverpOffset at the correct momentum. In fact we have shots like this already! Let me fetch them.
- [x] After done, turn off OTR voltage!!

Image from Kevin

![[Pasted image 20221010114200.png]]


I try to understand the fluctuation in the suppression. Two theories:

- Beating between different frequencies (within or across power converters)
- Hysteresis breaking the alignment between bucket and resonance

Power converter device, fields and properties:



Indeed there is a drift in magnitude in both quadrupole circuits:

![[Pasted image 20221010170625.png]]

Phases look random:

![[Pasted image 20221010170724.png]]

Since the qd is never compensated for, we can extend the period to look at longer timescales:

![[Pasted image 20221010174905.png]]

![[Pasted image 20221010175637.png]]

#### TODOs

Inform about pcs, include also sextupole:

-**Charles-Mathieu GENTON** 
- **Olivier MICHELS**
- Verena
- Kevin

Send email addressed to barbara (she will talk to experiments, with the following in copy: sps coordinators group, nikos, johannes, kevin, verena, matt, francesco 

RF Drive - SPS main RF panel, Inspector



### Proposals:
- Decouple 800 from 200 frequency program?
- Create a voltage program that inherits from momentum
- Use optimiser to find good solution (maybe including losses)
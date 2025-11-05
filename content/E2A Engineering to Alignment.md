links: 
tags: #project

Chiara and I are in change of work-package 9: Establish a global beam trajectory from the Linac4 source to the LHC

# Resources

[Start and End definitions by ABT](https://edms.cern.ch/document/1926329/2)
[Layout and Mechanical Drawings for Accelerator Components](https://edms.cern.ch/document/1760014/0.6/approvalAndComments)

![[Pasted image 20230815155605.png|300]]

- [x] #task Provide comments on EDMS document ⏫ 📅 2023-08-30 ✅ 2023-08-15

# Studies

## Angles and tilts for TI2 TI8

- [x] #task Extract the angles and tilts of either TI2 or TI8 and send it to Pascal (possibly using xsuite) 🔼 📅 2025-03-04 ✅ 2025-02-20

## Simple comparison between layout and gitlab

dir: https://cernbox.cern.ch/jupyter/eos/user/p/paarruti/1_Projects/e_2_a/e2a_compare_layout_to_gitlab.ipynb

Pitfalls of MAD file generation:
- The mad files can have bends with zero length.
	- BI: BI_DVT___OP, SBEND with zero length
	- TT10: bend with zero length: tt10_mbiavhwp
- variables are asigned using := even when referencing a number. It should be =
- Negative drifts:
	- negative drift between elements  bi.dhz30:1 and bi.dvt30:1, length -1.475001e-01
- Missing ; at end of lines.
- Others:
	- TT40:  VVSA.400000  , at = -2.313  (vacuum valve)
	- TKICKER is assigned ANGLE attributes instead of KICK attributes in TI2 and TI8 -> Changed to RBEND
	- Non existent class CORRECTOR used in TI8 
	
I take BI line as example here: 

- [x] #task Rerun E2A script check resetting the madx process after each ring is loaded 🔼 📅 2025-01-04 ✅ 2025-01-07
	- [ ] Use twiss to get element centres, instead of survey, which only takes the end of the elements.
	- [ ] Ask Pascal to separate the MAD output from each BT line.
	- [ ] 

## Compilation of all work done so far

Lines connecting LINAC4 to LHC and responsibles:

### BI

### BT, BTP (matt)

(i) LDB: in the LDB and consistent, checked manually with Tom Birtwistle. This is done by hand and no documentation apart from an excel spreadsheet that was used to iterate and correct.

(i) SU: (a) position and angle of PSB in transfer plane of extraction point not consistent with chosen start of BT line in GEODE (not sure why, I couldn’t find anyone who understood). There was a document where the initial position of the lines were written down: it is documented but there was no justification for the chosen values. 

(b) vertical position is OK for ring 3 but there is uncertainty for the other rings in the recombination region and for the location of the BI devices. There was one error on the length of the recombination septa that was changed during LIU and offset the SU files. There was an effort to move this forward with OP and BI: to check with Piotr and Gian-Piero if this advanced.

### TT2 (francesco)

- there is a long-standing issue where a small dipole magnet was removed but a small angle was kept in the survey (Yann).
### TT10 (francesco?)
### TT40 
### TI2
- Files taken from the layout, but not automatically generated
### TI8
- Files taken from the layout, but not automatically generated
- big offset in GEODE between TT40 and T8 that is not properly understood last time I was involved (Matt).

# Meetings

## 20240911, presentation on WP9

~~~
system,"[ ! -e psb_repo ] && git clone https://gitlab.cern.ch/acc-models/acc-models-psb -b 2021 psb_repo";
system,"[ ! -e psb_repo ] && [ -d /afs/cern.ch/eng/acc-models/psb/2021 ] && ln -nfs /afs/cern.ch/eng/acc-models/psb/2021 psb_repo";
system,"[ ! -e linac_repo ] && [ -d ./../../../../acc-models-linac4 ] && ln -nfs ./../../../../acc-models-linac4 linac_repo";
system,"[ ! -e linac_repo ] && git clone https://gitlab.cern.ch/acc-models/acc-models-linac4.git -b 2021 linac_repo";
system,"[ ! -e linac_repo ] && [ -d /afs/cern.ch/eng/acc-models/linac4/2021 ] && ln -nfs /afs/cern.ch/eng/acc-models/linac4/2021 linac_repo";
system, "ln -nfs linac_repo/elements/bi bi_repo";
~~~

## 20240801, e2a madx pipeline

- [x] #task Follow up E2A discussion tasks 🔼 📅 2024-08-15 ✅ 2024-09-12
	- [x] Comparison of layout db mad files with optics repo mad files
	- [x] Ask Chiara about mad files for BI line for each ring

1. WP1 reports comparing Layout and Survey input data ?  
    [https://layout.cern.ch/reports/dynamic?domainId=57258472&reportId=57348317](https://layout.cern.ch/reports/dynamic?domainId=57258472&reportId=57348317)  
      
    
2. Or WP4 MAD pipeline ?   
    Presentation and example script from Alex in E2A meeting #14
    
    [https://indico.cern.ch/event/1326516/](https://indico.cern.ch/event/1326516/)

    [https://gitlab.cern.ch/layout/mad-file-versioning/-/tree/master/files/PR](https://gitlab.cern.ch/layout/mad-file-versioning/-/tree/master/files/PR)

## 20240911, update of WP9

- [x] #task Get summary of state of transfer lines for each BTP staff member to feed into E2A WP9 ⏫ 📅 2024-08-01 ✅ 2024-08-20

## 20231116

- ISOLDE low-energy survey
- ISOLDE low-energy layout

- Can we survey magnets? 
- [x] #task Put together all the relevant people for survey and alignment ⏫ 📅 2023-12-01 ✅ 2023-11-28
- Meet in December for survey 
- tests are available in the PS repo

## kick-off, 16022022

indico: https://indico.cern.ch/event/1233277/
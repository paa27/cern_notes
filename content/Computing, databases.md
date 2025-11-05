# Links

- [[Jupyter notebook]]
- [[Terminal]]
- [[HTCondor]]
- [[Git]]
- [[JAPC, pyjapc]]

- Mihaly's wiki: https://wikis.cern.ch/pages/viewpage.action?pageId=166888917#SetupforDebian/Ubuntubasedlinux(teleworkingandon-site)-EOS/CernboxontechnetVM-puppetservices

- Power converters: [https://sy-dep-epc-databases.web.cern.ch/](https://sy-dep-epc-databases.web.cern.ch/)

# Technical network

New vn machine:
- Hostname: cwe-513-vml191  
- IP address: 188.185.40.242

Old machine:
- cwe-513-vpl009

restart tn machine: https://acc-vm.cern.ch/

## SSH

To connect 
~~~
ssh cwe-513-vpl009

~~~

## RDP

Activate remote desktop here: https://remote-desktop.web.cern.ch/gateway

## VNC

To change the password do 
~~~
vncpasswd
~~~

To kill a node: 
~~~
vncserver -kill :<node number> 
~~~
To start a node
~~~
k5reauth -x -i 3600 -f -- vncserver
~~~

Connect from local machine:
~~~
remote2tn
localhost:5901 # on tigervnc
~~~

in ~/.bashrc:

~~~bash
alias remote2tn='ssh -L 5901:cwe-513-vpl009.cern.ch:5901 paarruti@lxplus.cern.ch'
~~~


For second monitor in the office

```
xrandr --newmode "2560x1440_60.00" 312.25 2560 2752 3024 3488 1440 1443 1448 1493 -hsync +vsync
xrandr --addmode VNC-0 "2560x1440_60.00"
xrandr --output VNC-0 --mode "2560x1440_60.00"
```

For macbook air screen

```
xrandr --newmode "2560x1600_60.00" 312.25 2560 2752 3024 3488 1440 1443 1448 1493 -hsync +vsync
xrandr --addmode VNC-0 "2560x1600_60.00"
xrandr --output VNC-0 --mode "2560x1600_60.00"
``` 

## Debug

Debugging black screen in Microsoft Remote Desktop:

~~~bash
**paarruti@cwe-513-vml191** ~ $ ps

    PID TTY          TIME CMD

1135787 pts/4    00:00:00 bash

1135842 pts/4    00:00:00 ps

**paarruti@cwe-513-vml191** ~ $ ps aux pipe grep screensaver

error: process ID list syntax error

  

Usage:

 ps [options]

  

 Try 'ps --help <simple|list|output|threads|misc|all>'

  or 'ps --help <s|l|o|t|m|a>'

 for additional help text.

  

For more details see ps(1).

**paarruti@cwe-513-vml191** ~ $ ps aux | grep screensaver

paarruti  117714  0.0  0.0 227772 29856 ?        Sl   Jun06   1:22 xfce4-**screensaver**

paarruti 1135855  0.0  0.0   6408  2296 pts/4    S+   10:39   0:00 grep --color=auto **screensaver**

**paarruti@cwe-513-vml191** ~ $ kill 117714

**paarruti@cwe-513-vml191** ~ $ xfce4-screensaver &

[1] 1135862

**paarruti@cwe-513-vml191** ~ $ 

** (xfce4-screensaver:1135862): **WARNING** **: 10:40:27.451: Cannot open display:
~~~
Rebooting virtual machine: [https://acc-vm.cern.ch/](https://acc-vm.cern.ch/)

# Swan

To use the user installation of a package as default you can use Yann's script at the start-up gui of swan: `/eos/user/y/ydutheil/public/python_ABT_3.9_path`

Otherwise, you can do it in the notebook itself:
~~~python
import site
import sys
sys.path.insert(0, site.USER_SITE)
import os
os.environ['PYTHONPATH'] = site.USER_SITE + ":" + os.environ['PYTHONPATH']
~~~

# lxplus

gpu with lxplus: https://cms-ml.github.io/documentation/Resources/GPU_Resources/CMS_Resources/lxplus_gpu.html
releases/versions of lcg: https://lcginfo.cern.ch/ 


# DFS

Mounting procedure available in Mihaly's wiki

My mount:
~~~
/home/sotal/Documents/CERN/dfs_mount/Departments/SY/Groups/ABT/Sections/BTP/LHC-Commissioning-Procedures
~~~

# LSA

Retrieve LSA trim example

~~~python
import pjlsa
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

lsa = pjlsa.LSAClient()

mycycle = 'SFT_PRO_MTE_L4780_2022_V2'
myparam = "SpsLowLevelRF/DpOverPOffset#value"
myparam_alias = 'DpOverPOffset'

t1='2022-07-27 9:00:00'
t2='2022-07-27 18:00:00'
trims = lsa.getTrims(parameter=myparam,
                     cycle=mycycle,
                     beamprocess=None,
                     start=t1, end=t2)

trim_times = trims[myparam].time
trim_vectors = trims[myparam].data

last_vals = []

for trim_vector in trim_vectors:
    trimarray = np.array(trim_vector[0].getValue().toScalarArray2D().getArray2D().getDoubleArray2D())
    plt.plot(trimarray[0], trimarray[1], marker='x')
    last_vals.append(trimarray[1][-1])

plt.figure()
plt.plot(trim_times, last_vals, marker='x', linestyle='none')

df_ = pd.DataFrame({'trim_time': trim_times, 'value': last_vals})
df_.to_csv(f'./ScanResults/2022-07-27/{myparam_alias}_trim.csv')
~~~

# Python errors

`RuntimeError: main thread is not in main loop` -> look at the backend being used by matplotlib. Probably you will need to install pyQt5


# NXCALS/Pyspark

~~~
zip_spspc = "zip -r spspc.zip spspc"
reset_nxcals = "rm /tmp/nxcals-*/nxcals-python3-env.tar.gz"
~~~

# Studies

## New TN machine

- [x] #task 📅 2024-03-21 Set up internet access to TN machine ✅ 2024-10-23

![[image_20240603-3.png]]

![[image_20240603-2.png]]


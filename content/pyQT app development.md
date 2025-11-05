links: [[Computing, databases]]
tags: 

The gui is designed via the designer app. To install it, use the terminal

~~~bash
(venv) [acc-py] [paarruti@cwe-513-vpl009 sps-app-py-collimator-scan]$ accwidgets-cli install-templates
Your Qt Designer settings have been updated. Please restart Qt Designer to see changes.
Your virtual environment has been modified for accwidgets. You can use 'accwidgets-cli uninstall-templates' to undo.
Please re-activate your virtual environment: deactivate && source /afs/cern.ch/work/p/paarruti/private/op/sps-app-py-collimator-scan/venv/bin/activate
(venv) [acc-py] [paarruti@cwe-513-vpl009 sps-app-py-collimator-scan]$ deactivate && source /afs/cern.ch/work/p/paarruti/private/op/sps-app-py-collimator-scan/venv/bin/activate
(venv) [acc-py] [paarruti@cwe-513-vpl009 sps-app-py-collimator-scan]$ designer&
[1] 28822
(venv) [acc-py] [paarruti@cwe-513-vpl009 sps-app-py-collimator-scan]$ cha
chacl           chainsaw        chardetect-3    charmap
chage           chardetect      chardetect-3.6  chattr
(venv) [acc-py] [paarruti@cwe-513-vpl009 sps-app-py-collimator-scan]$ pycharm .
OpenJDK 64-Bit Server VM warning: Option UseConcMarkSweepGC was deprecated in version 9.0 and will likely be removed in a future release.
Already running
~~~

When you make changes to the gui, you should run

~~~bash
pyuic5 sps_app_py_collimator_scan/gui/root_pane.ui -o sps_app_py_collimator_scan/gui/root_pane.py

~~~

in order to generate/compile a python file that captures the new added features.

To launch the app, install the python package and run it as a module:

~~~bash
python -m sps_app_py_collimator_scan
~~~
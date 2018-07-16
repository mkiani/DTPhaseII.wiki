**Data Taking New Electronics Setup**
Login to:

```
ssh dtdqm@dtsx5-02.cern.ch
passwd: **To***18
bash
```

source the following scripts:

```
source /from01/dtdqm/dtupy/test/env_Alvaro.sh
source /from01/dtdqm/dtupy/test/env_Andrea.sh 
```
run the following scripts:
```
python /from01/dtdqm/dtupy/test/scripts/2018_tdc.py
```
Open a new terminal, login to same machine and go to:
```
cd /home/runs/

python /opt/xdaq/bin/fedKit.py
```
When the run has started, press enter on the 2018_tdc.py terminal to start the triggers.

To monitor the run access http://dtsx5-02.cern.ch:33001/urn:xdaq-application:lid=12




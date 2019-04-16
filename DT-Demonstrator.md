**Configuring the new evaluation board**
---

Login to:

```
ssh dtdqm@dtsx5-02.cern.ch
passwd: **To***18
bash
cd /from01/dtdqm/dtupy/test/
```

source the following scripts:

```
source env_Alvaro.sh
source env_Andrea.sh 
source /from01/triossi/tm7_2_2_0_pre2/tests/env.sh
```
run the following scripts:
```
python scripts/2018_tm7_unmask2.py
```
Also you have to configure the ab7 board:

from the cms network:

```ssh dtdqm@vmepc-s2g16-11-01

source ~dtdqm/phase2/dtupy/env.sh
dtu.py ab7config --key=ab7_slice
dtu.py ab7start --key=ab7_slice '''

**OLD SETUP**
---

Open a new terminal, login to same machine and go to:
```
cd /home/runs/

python /opt/xdaq/bin/fedKit.py
```
When the run has started, press enter on the 2018_tdc.py terminal to start the triggers.

To monitor the run access http://dtsx5-02.cern.ch:33001/urn:xdaq-application:lid=12


The runs are located in this location:  dtdqm@dtsx5-02.cern.ch:/home/runs/run000XXX


Copy the runs using the CopyRuns.sh to the eos space: /eos/cms/store/group/dpg_dt/comm_dt/uROS/DemonstratorTests/RawData/


Rememeber: Change the alias inside the script of run e.g. run000, split, whatever is chosen:

```
./CopyRuns.sh RunNumber 

e.g. 

./CopyRuns.sh 240

will copy run: dtdqm@dtsx5-02.cern.ch:/home/runs/run000240 
to  /eos/cms/store/group/dpg_dt/comm_dt/uROS/DemonstratorTests/RawData/run000240
```

You have to put the password twice for dtdqm@lxplus and dtdqm@sx5-02 (Same \*\*to\*\*\*18)
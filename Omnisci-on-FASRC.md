- Please follow the set of instruction below to launch Omnisci on FASRC:

- Login to FASRC using the login: 
```
ssh user@login.rc.fas.harvard.edu
```
```
- Connect to you VDI portal on FASRC, instructions here: https://docs.rc.fas.harvard.edu/kb/virtual-desktop/

- Then go to https://vdi.rc.fas.harvard.edu/pun/sys/dashboard/batch_connect/sys/OmniSci/session_contexts/new and Launch the app from there using the variables below:
```
* Location to map omnisci-storage: /n/holyscratch01/$lab/$USER/$SLURM_JOB_ID
* Number of core: 2
* Number of GPUs: 1
* Memory allocated: 100 GB
* Time: 00:08:00 (7 days)
* Partition: gpu_test
```
 - You can launch the app, and upon successful start of the job, on the dashboard you will  get info on how to connect (see screenshots below)

![image](https://github.com/cga-harvard/GIS_Apps_on_HPC/blob/master/images/OmniSci_1.png)
![image](https://github.com/cga-harvard/GIS_Apps_on_HPC/blob/master/images/Omnisci_2.png)
![image](https://github.com/cga-harvard/GIS_Apps_on_HPC/blob/master/images/Omnisci_3.png)



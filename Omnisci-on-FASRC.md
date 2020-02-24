- Please follow the set of instruction below to launch Omnisci on FASRC:

- Login to FASRC using the login: 
```
ssh user@login.rc.fas.harvard.edu
```
- Copy folder fasrc from lab directory to your user directory:
```
cp -r /n/cga/dkakkar/partisan/fasrc /n/home09/$user/
```
- Connect to you VDI portal on FASRC, instructions here: https://docs.rc.fas.harvard.edu/kb/virtual-desktop/

- Then go to https://vdi.rc.fas.harvard.edu/pun/sys/dashboard/admin/dev/products and Launch the app from there using the variables below:
```
* Location to map omnisci-storage: /n/holyscratch01/cga/$USER/$SLURM_JOB_ID
* Number of core: 2
* Number of GPUs: 1
* Memory allocated: 16 GB
* Time: 168:00:00 (7 days)
* Partition: fas_gpu
```
 - You can launch the app, and upon successful start of the job, on the dashboard you will  get info on how to connect (see screenshots below)

![image](https://github.com/cga-harvard/GIS_Apps_on_HPC/blob/master/images/OmniSci_1.png)
![image](https://github.com/cga-harvard/GIS_Apps_on_HPC/blob/master/images/Omnisci_2.png)
![image](https://github.com/cga-harvard/GIS_Apps_on_HPC/blob/master/images/Omnisci_3.png)



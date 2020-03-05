* Copying files and script to FASRC

- Copy all Gdelt files to a folder
- Download Gdelt script from repo 

* Creating the Conda environment

- Login to the node where Omnisci is running and give the following command on command line:
```
module load Anaconda3/5.0.1-fasrc02
```
```
conda create -n omnisci python=3.6
```
```
pip install pymapd
```
```
source activate omnisci
```
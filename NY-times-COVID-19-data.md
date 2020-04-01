- Login to Omnisci compute node
```
ssh aagk80gpu40.rc.fas.harvard.edu (replace with your Omnisci node)
```
- Copy the script from: /n/holyscratch01/cga/dkakkar/scripts/nytimes.py
- Run the script as below:
```
module load Anaconda3/5.0.1-fasrc02
```
```
source activate gdelt
```
```
pip install wget
```
```
python3 nytimes.py
```
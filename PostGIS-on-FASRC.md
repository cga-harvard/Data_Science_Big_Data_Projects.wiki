Please follow the set of instruction below to launch PostGIS on FASRC:

- Login to FASRC using the login: 
```
ssh user@login.rc.fas.harvard.edu
```
- Copy folder fasrc from lab directory to your user directory:
```
cp -r /n/enos_lab/dkakkar/partisan/fasrc /n/home06/$user/
```
- The apps in the personal ~/fasrc/dev/ folder will show up in the "Develop" menu and under "My Interactive Sessions" once you login to vdi.rc.fas.harvard.edu
- You can launch the app, and upon successful start of the job, on the dashboard you will  get info on how to connect (see screenshots below)

- Points to note:
```
location of the database storage area: /n/holyscratch01/enos_lab/$USER/$SLURM_JOB_ID
```
- Check boxes for ```Create DB``` and  check box ```Initialize the Database store```
```
name for the database: usvotersdb
```
```
location of the database storage area: /n/holyscatch01/enos_lab/$USER/$SLURM_JOB_ID
```

![image](https://github.com/cga-harvard/GIS_Apps_on_HPC/blob/master/images/PostGIS_1.png)

![image](https://github.com/cga-harvard/GIS_Apps_on_HPC/blob/master/images/PostGIS_2.png)

![image](https://github.com/cga-harvard/GIS_Apps_on_HPC/blob/master/images/PostGIS_3.png)

![image](https://github.com/cga-harvard/GIS_Apps_on_HPC/blob/master/images/PostGIS_4.png)

Refer, for more info on VDI connections on FASRC: https://www.rc.fas.harvard.edu/resources/documentation/virtual-desktop/

- Once the app is launched login to the node where Postgis has started for e.g. $node is holy7c04503.rc.fas.haravard.edu in the screen shot above
```
ssh $node
```
```
screen
```
- Load Postgis module
```
module load postgis
```
- Copy the dumps to your user directory
```
cp -r /n/holyscratch01/enos_lab/dkakkar/partisan /n/holyscratch01/enos_lab/$USER/partisan
```
- Load the partisan database from the dumps
```
screen
```
```
time pg_restore -j 8 -h localhost -p $port -d usvotersdb /n/holyscratch01/enos_lab/$user/partisan/usvotersdbcompressed.pgsql
```
Takes about 64 min to restore the entire DB

- Connect to postgis using the command below where $p is the port where Postgis is running for e.g. 9755 in the the screen shot above
```
psql -h localhost -p $j partisandb
```
- You are now connected to the database
- Once inside the DB activate '\timing' in Postgis
- Enable Postgis extension
```
CREATE EXTENSION postgis;
```

Loading shapefile:

```
shp2pgsql -I US_place_2010.shp US_place_2010 | psql -d usvotersdb -h localhost -p 9303
```

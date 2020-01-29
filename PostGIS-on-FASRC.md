Please follow the set of instruction below to launch PostGIS on FASRC:

- Login to FASRC using the login: 
```
ssh user@login.rc.fas.harvard.edu
```
- Copy folder fasrc from lab directory to your user directory:
```
mv /n/enos_lab/dkakkar/partisan/fasrc /n/home06/$user/fasrc/
```
- The apps in the personal ~/fasrc/dev/ folder will show up in the "Develop" menu and under "My Interactive Sessions" once you login to vdi.rc.fas.harvard.edu
- You can launch the app, and upon successful start of the job, on the dashboard you will  get info on how to connect (see screenshots below)

- Points to note:
```
location of the database storage area: /n/scratchlfs02/enos_lab/$user/partisan
```
```
name for the database: partisandb
```
- Check boxes for ```Create DB``` and ```Initialize the Database store```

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
- Connect to Postgis using the command below where $j is the port where Postgis is running for e.g. 9755 in the the screen shot above
```
psql -h localhost -p $j partisandb
```
- You are now connected to the database
- Once inside the DB activate '\timing' in Postgis
- Enable Postgis extension
```
CREATE EXTENSION postgis;
```
```
CREATE EXTENSION postgis_topology;
```
- Load the voter dataset in the partisandb
```
Create table partisan(id varchar(255), lat double precision, lon double precision, pid varchar(255), state varchar(255), grp varchar(255));
```
```
\copy partisan from '$location' delimiter ',' CSV HEADER ;
```
Here $location is of the voter csv file
- Add geometry to the table
```
ALTER TABLE partisan ADD COLUMN geom geometry(Point, 4326);
```
```
UPDATE partisan SET geom = ST_SetSRID(ST_MakePoint(lon, lat), 4326);
```
- Add geohash
```
```
```
```
- Create indexes
```
Create index US_geom_gix on NY5 using gist(geom);
```
```
Create index US_geohash_gix on NY5 using gist(geohash);
```
- Create the result table for example for WY
```
Create table knn_1000_WY (source_id character varying(255), neighbor_id character varying(255), neighbor_pid character varying(255),dist float);
```
-

- Launch PostGIS on FASRC using: https://github.com/cga-harvard/GIS_Apps_on_HPC/wiki/PostGIS-on-FASRC
```
Partition: Shared
Memory:150 GB
Time:168:00:00
Number of cores:2
location of database storage area: /n/holyscratch01/cga/jblossom/
```
----------------Uploading BIL files---------------------------------
- Upload data to postgis for tmax for 1981-2019 using the below script:
```
screen
```
- Connect to Postgis DB
```
ssh $postgisnode e.g ssh holy7c06609.rc.fas.harvard.edu
```
```
psql -h localhost -p $port -d postgres
```
```
Create extension postgis;
```
```
\q
```
- Copy tmax.sh from /n/holyscratch01/cga/dkakkar/scripts/tmax.sh to your folder and run it from terminal using:
```
./tmax.sh
```
This will upload all tmax BIL as separate table for each year to PostGIS DB. It will take about 1.5 days to complete the upload. You can check the status using:
```
screen -r
```
- Union all BIL tables 
```
psql -h localhost -p 7779 -d postgres -f union.sql
```

-------------------------Address files-----------------------

- Upload the address CSV using command

```
ssh $postgisnode e.g. ssh holy7c06609.rc.fas.harvard.edu
```
```
module load postgis
```

- Copy the address CSV to table and edit the date fields

```
psql -h localhost -p 7779 -d postgres -f address.sql
```

-------------------- Querying-----------------

```
SELECT  a.id as id, b.filedate AS day, 
ST_VALUE(b.rast, ST_Transform(ST_SetSRID( ST_Point(a.longitude, a.latitude), 4326), 4269)) as tmax 
from addresses a 
inner join tmaxunion b 
ON
ST_Intersects(ST_Envelope(b.rast), ST_Transform(ST_SetSRID( ST_Point(a.longitude, a.latitude), 4326), 4269)) = 't'
AND startdate <= filedate AND enddate >= filedate;
```

Reference: https://subscription.packtpub.com/book/application_development/9781788299329/1/ch01lvl1sec19/importing-multiple-rasters-at-a-time
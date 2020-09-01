- Launch PostGIS on FASRC using: https://github.com/cga-harvard/GIS_Apps_on_HPC/wiki/PostGIS-on-FASRC
```
Partition: Shared
Memory:150 GB
Time:168:00:00
Number of cores:2
location of database storage area: /n/holyscratch01/cga/jblossom/
```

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

- Upload the address CSV using command

```
ssh $postgisnode e.g. ssh holy7c06609.rc.fas.harvard.edu
```
```
module load postgis
```
```
psql -h localhost -p $port -d postgres
```

- Copy the address CSV to table and edit the date fields
```
Create table addresses (Id character varying(255), longitude float, latitude float, start_date character varying(255), end_date character varying(255));
```
```
copy addresses from '/n/holyscratch01/cga/dkakkar/data/BIL/Input_addresses.csv' (FORMAT csv, HEADER, DELIMITER ',');
```
```
Alter table addresses add column startdate date;
```
```
Alter table addresses add column enddate date;
```
```
Update addresses set startdate=TO_DATE(start_date,'YYYYMMDD');
```
```
Update addresses set enddate=TO_DATE(end_date,'YYYYMMDD');
```

----------------------
```
SELECT REPLACE(REPLACE(filename, 'tmax', ''), '.bil', '') AS month,ST_VALUE(rast,ST_Transform(ST_SetSRID( ST_Point(-89.5244161525,34.5921262896), 4326), 4269)) as tmax from tmax1985 where rid IN (Select rid from tmax1985 where ST_Intersects(ST_Envelope(rast), ST_Transform(ST_SetSRID( ST_Point(-89.5244161525,34.5921262896), 4326), 4269)) = 't');
```
---------------------------------------------
```
Create table tmaxunion as (Select  * from tmax1981
UNION
Select * from tmax1982);
```
```
Alter table tmaxunion add column filedate date;
```
```
Update tmaxunion set filedate=TO_DATE(substring(filename,19,8),'YYYYMMDD');
```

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
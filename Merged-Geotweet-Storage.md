One of the objective of the work is store the merged geotweets from Harvard and University of Salzburg tweet collection on this High Performance Cluster. This will not only make it available for other datascience projects but also enable high performance computing on it.

Please follow the instruction here to upload merged geotweets to Harvard HPC:

- Login to FASRC using the login: 
```
ssh user@login.rc.fas.harvard.edu
```
- Go to CGA's storage space: 
```
cd  /n/cga
```
- Go to merged geotweets storage folder:
```
cd  /n/cga/geotweets_merged
```
- Store the data here according to most appropriate structure you seem fit

- Restore the database using

```
CREATE EXTENSION postgis;
CREATE DATABASE socialmedia
     WITH
     OWNER = postgres
     ENCODING = 'UTF8'
     LC_COLLATE = 'English_United States.1252'
     LC_CTYPE = 'English_United States.1252'
     TABLESPACE = pg_default
     CONNECTION LIMIT = -1;

ALTER DATABASE socialmedia
     SET search_path TO "$user", public, sde;

CREATE SCHEMA archive
     AUTHORIZATION postgres;
```
```
.\pg_restore.exe --host "localhost" --port "5432" --username "postgres" --no-acl --dbname "postgres" --verbose --schema "archive" "/n/cga/geotweets_merged/archive_backup_master"
.\pg_restore.exe -U postgres -d postgres --section=pre-data --section=data -1 /n/cga/geotweets_merged/archive_backup_2010_06
.\pg_restore.exe -U postgres -d postgres --section=pre-data --section=data -1 /n/cga/geotweets_merged/archive_backup_2010_07
```

-Query
```
SELECT * FROM archive.twitter WHERE ST_intersects(geom, ST_GeomFromText('POLYGON((5.96 49.57, 43.89 49.57, 43.89 29.25, 5.96 29.25, 5.96 49.57))', 4326)) and ST_GeometryType(geom)= 'ST_Point' and date between '2015-01-01'::timestamp and '2016-12-31'::timestamp and text ilike '%war%'
```
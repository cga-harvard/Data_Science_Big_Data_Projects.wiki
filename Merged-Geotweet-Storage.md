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
create user postgres superuser;
CREATE DATABASE socialmedia
     WITH
     OWNER = postgres;

ALTER DATABASE socialmedia
     SET search_path TO "$user", public, sde;

CREATE SCHEMA archive
     AUTHORIZATION postgres;
```
```
pg_restore --host localhost --port $port --username "postgres" --no-acl --dbname "postgres" --verbose --schema "archive" "/n/cga/geotweets_merged/archive_backup_master"
pg_restore  --host localhost --port $port -U postgres -d postgres --section=pre-data --section=data -1 /n/cga/geotweets_merged/archive_backup_2019_12

```

-Query

- Execute for both postgres and socialmedia:
```
SELECT * FROM pg_catalog.pg_tables WHERE schemaname != 'pg_catalog' AND schemaname != 'information_schema';
```
```
SELECT * FROM archive.twitter WHERE ST_intersects(geom, ST_GeomFromText('POLYGON((5.96 49.57, 43.89 49.57, 43.89 29.25, 5.96 29.25, 5.96 49.57))', 4326)) and ST_GeometryType(geom)= 'ST_Point' and date between '2015-01-01'::timestamp and '2016-12-31'::timestamp and text ilike '%war%'
```

### Processing Merged Geotweets

- Restore monthly dump to postgres
- Connect to PostGIS using:
```
psql -h localhost -p $port postgres
```
- Export to CSV. This changes Geometry to WKT format which is very slow to do in PostGIS
```
copy (Select message_id,date,text,tags,tweet_lang,source,place, ST_AsText(geom) as geom,retweets,tweet_favorites,photo_url,quoted_status_id,user_id,user_name,user_location,followers,friends,user_favorites,status,user_lang,latitude,longitude,data_source from archive.twitter_2010_10) to '/n/holyscratch01/cga/dkakkar/data/test.csv' DELIMITER '|' CSV HEADER;

```
### Running the script
- ssh to Postgis compute node
- Load Conda 
```
module load Anaconda3/5.0.1-fasrc02
```
- Create environment, activate env and install libraries
```
conda create -n geotweets python=3.6
```
```
source activate geotweets
```
```
pip install pandas
```
```
pip install geopandas
```
```
pip install numpy
```
```
pip install shapely
```
```
pip install pymapd
```
- Change the input file name to your CSV and run the code
```
python3 /n/holyscratch01/cga/dkakkar/scripts/geotweets.py
```

### Loading hourly CSVs to Omnisci
- Activate screen
```
screen
```
- ssh to Omnisci compute node
- Load Conda 
```
module load Anaconda3/5.0.1-fasrc02
```
```
source activate geotweets 
```
- Edit the script to include your file path and omnisci port just like gdelt script
- Run the script
```
python3 /n/holyscratch01/cga/dkakkar/scripts/geotweets_omnisci.py
```
### Filter geotweets on country:

```
Create table USA as (SELECT * from omnisci_countries where sovereignt='United States of America');
```
```
Create table US_geotweets AS (Select a.message_id, a.longitude,a.latitude from geotweets a, omnisci_countries b WHERE ST_Intersects(b.omnisci_geo,ST_SetSRID(ST_Point(a.longitude,a.latitude),4326)));
```
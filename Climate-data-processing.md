- Launch PostGIS on FASRC using: https://github.com/cga-harvard/GIS_Apps_on_HPC/wiki/PostGIS-on-FASRC

```
Create table addresses (Id character varying(255), longitude float, latitude float, start_date character varying(255), end_date character varying(255));
copy addresses from '/n/holyscratch01/cga/dkakkar/data/BIL/Input_addresses.csv' (FORMAT csv, HEADER, DELIMITER ',');
raster2pgsql -d -I -C -M -F -t 100x100 -s 4269 *.bil ppt1981 > ppt1981.sql
psql -h localhost -p 10626 -d postgres -f ppt1981.sql
SELECT REPLACE(REPLACE(filename, 'tmax', ''), '.bil', '') AS month,ST_VALUE(rast,ST_Transform(ST_SetSRID( ST_Point(-89.5244161525,34.5921262896), 4326), 4269)) as tmax from tmax1985 where rid IN (Select rid from tmax1985 where ST_Intersects(ST_Envelope(rast), ST_Transform(ST_SetSRID( ST_Point(-89.5244161525,34.5921262896), 4326), 4269)) = 't');
```

Reference: https://subscription.packtpub.com/book/application_development/9781788299329/1/ch01lvl1sec19/importing-multiple-rasters-at-a-time
* Launch PostGIS using instructions here: https://github.com/cga-harvard/GIS_Apps_on_HPC/wiki/PostGIS-on-FASRC
* Once the db is restored run the KNN script using:
```
psql -h localhost -p $port -d usvotersdb -f /n/holyscratch01/enos_lab/dkakkar/partisan/knn.sql
```
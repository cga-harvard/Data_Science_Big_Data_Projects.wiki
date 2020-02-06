* Launch PostGIS using instructions here: https://github.com/cga-harvard/GIS_Apps_on_HPC/wiki/PostGIS-on-FASRC
* Once the db is restored run the KNN script using:
- Change the state name using:
```
vi /n/holyscratch01/enos_lab/dkakkar/partisan/knn.sql
```
```
:%s/$current_state/$new_state/g
```
- Then run the knn script for the relevant state
```
screen
```
```
psql -h localhost -p $port -d usvotersdb -f /n/holyscratch01/enos_lab/dkakkar/partisan/knn.sql
```
- Launch parallel PostGIS instances using the instructions here: https://github.com/cga-harvard/GIS_Apps_on_HPC/wiki/Parallelizing-PostGIS-on-FASRC
- Repeat the process for running knn.sql for another state
- This way multiple PostGIS instances will run individual states parallelly

* Export the results to csv
```
COPY $resulttable TO '/n/holyscratch01/enos_lab/dkakkar/partisan/$$resulttable.csv' DELIMITER ',' CSV HEADER;
```
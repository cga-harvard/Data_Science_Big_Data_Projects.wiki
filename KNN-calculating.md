- Login to Postgis node
```
ssh $node
```
```
screen
```
- Run the knn script

```
time psql -h localhost -p $port -d $database -f /n/holyscratch01/enos_lab/dkakkar/partisan/knn.sql
```
- The above script will create the result table in the database
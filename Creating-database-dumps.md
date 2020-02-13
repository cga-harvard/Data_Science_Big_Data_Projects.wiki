- Launch the Postgis app and create the database 
- Replace $location in the script with the location of your .csv 
```
vi /n/holyscratch01/enos_lab/$user/partisan/import.sql
```
- Run the import script
```
time psql -h localhost -p $port -d $database -f /n/holyscratch01/enos_lab/$user/partisan/import.sql
```
- Export the database for future use
```
pg_dump -x -h localhost -p $port -Fc $databasename > /n/holyscratch01/enos_lab/$user/partisan/$databasename.pgsql  
```
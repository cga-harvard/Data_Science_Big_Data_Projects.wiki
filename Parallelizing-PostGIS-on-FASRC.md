* Launching multiple instances of PostGIS
  * Go to the app launch page
  * Change the location of the database storage area to a new folder: 
     ```
     /n/HOLYSCRATCH01/enos_lab/$USER/$SLURM_JOB_ID
     ```
  * Check box: Initialize the Database store
  * Check box: Create DB (as we will restore the database from dumps)
    name for the database:usvotersdb 

* Restore the database from dump file
```
pg_restore -j 9437 -d usvotersdb -h localhost /n/HOLYSCRATCH01/enos_lab/$USER/usvotersdbcompressed.pgsql
```

* You can create multiple postgis instances running in parallel in this way which are restored from the same db dump file
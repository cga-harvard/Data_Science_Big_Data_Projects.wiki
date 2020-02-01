* Launching multiple instances of PostGIS
  * Go to the app launch page
  * Change the location of the database storage area to a new folder: 
     ```
     /n/scratchlfs02/enos_lab/$USER/$SLURM_JOB_ID
     ```
  * Check box: Initialize the Database store
  * Uncheck box: Create DB (as we will restore the database from dumps)
* Restore the database from dump file
```
pg_restore -j 9437 -d usvotersdb -h  /n/scracthlfs02/enos_lab/$USER/usvotersdb.pgsql
```
  
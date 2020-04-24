- The dbname is "geotweet", and the credentials for accessing that are the
username "geotweet" and the password stored in Devika home folder in the file
~/.pgsql_passwd

- One should be able to connect to that db from all the compute nodes, from login
nodes and from your laptop while connected to the VPN

- Here an example:
```
[dkakkar@boslogin02 ~]$ module load postgresql/12.2-fasrc01
[dkakkar@boslogin02 ~]$ export PGPASSWORD=`cat .pgsql_passwd`
[dkakkar@boslogin02 ~]$ psql --host=rcdb-research.rc.fas.harvard.edu
--dbname=geotweet --username=geotweet
psql (12.2, server 9.5.15)
Type "help" for help.
geotweet=> \q
```
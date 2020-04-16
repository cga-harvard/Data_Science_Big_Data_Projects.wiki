- Load the geotweet table to Omnisci (without the geometry field) using scripts /n/holyscratch01/cga/dkakkar/scripts/geotweets.py
- Load NYT data to Omnsici using /n/holyscratch01/cga/dkakkar/scripts/nytimes.py
- Add FIPS to all the geotweets by running the following SQL query in Immerse:
```
Create table geotweets_fips AS (Select a.*,b.fips from geotweets a, omnisci_counties b WHERE ST_Intersects(b.omnisci_geo,ST_SetSRID(ST_Point(a.longitude,a.latitude),4326)));
```
This create a new table __geotweets_fips__ which has an additional FIPS codes for all geotweets
- 
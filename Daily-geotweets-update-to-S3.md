- Install AWS-CLI using instructions here: https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2-mac.html
- Configure AWS-CLI using credentials in

https://github.com/cga-harvard/GIS_Apps_on_HPC/blob/master/rootkey.csv
``` 
aws-configure
```
- Write a cron job which runs daily to execute the below command:
```
aws s3 cp myDir s3://merged-geotweets --recursive
```
where myDir is you data directory with daily files.
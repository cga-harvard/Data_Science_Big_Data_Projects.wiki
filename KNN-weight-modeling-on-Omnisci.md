- Launch Omnisci using:
https://github.com/cga-harvard/GIS_Apps_on_HPC/wiki/Omnisci-on-FASRC or https://www.youtube.com/watch?v=TvqqikT_V58
```
Location to map omnisci-storage: /n/holyscratch01/$lab/$USER/$SLURM_JOB_ID
Number of core: 2
Number of GPUs: 1
Memory allocated: 256 GB
Time: 168:00:00 (8 hours)
Partition: fas_gpu 
```

- 

```
SELECT source_id, AVG(dpost) as mean_d_post, AVG(rpost) as mean_r_post, SUM(dpost * 1/(1+dist))/SUM(1/(1+dist)) as wtd_d_post, SUM(rpost * 1/(1+dist))/SUM(1/(1+dist)) as wtd_r_post FROM knn_ri_new GROUP BY source_id;
```
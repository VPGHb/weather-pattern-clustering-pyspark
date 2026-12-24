# Input data

The saved experiment used a minute-level weather CSV with the following header.

```csv
rowID,hpwren_timestamp,air_pressure,air_temp,avg_wind_direction,avg_wind_speed,max_wind_direction,max_wind_speed,min_wind_direction,min_wind_speed,rain_accumulation,rain_duration,relative_humidity
```

The reader infers numeric types from the file. Keep the original row IDs because sampling depends on them. The timestamp and both rain columns are removed before complete-case filtering. The minimum wind measurements affect that filter but are excluded from the final feature vector.

Original file SHA-256: `b0e075e9655b505afe40b75b53dcc7eeab70677ead4c3e98c58cbd8b8be82177`

Only use a copy you are allowed to access. The original download location and redistribution rights have not been verified. To inspect the analysis without the CSV, see [centers](results/centers.tsv) and [sweep results](results/elbow.tsv).

# Finding weather patterns with PySpark and K-Means

I wanted to get a better understanding of how a machine learning model groups data when there’s no label telling it what to look for. I used a dataset of 1,587,257 weather observations, sampled every tenth row ID and trained K-Means on the 158,680 complete observations that remained after cleaning.

One of the first things I looked at was humidity. Two of the driest groups had very different wind speeds. That gave me a way to understand what the model had picked up from the seven measurements I gave it.

[Open the notebook](clustering.ipynb) · [Inspect all 12 centers](results/centers.tsv) · [Compare 29 scores](results/elbow.tsv) · [Data requirements](DATA.md)

## Dry weather can be windy or calm

![Profiles of the four clusters with low relative humidity](figures/dry-centers.png)

Each line represents a cluster center. Zero is the sample mean for that measurement. A value of +1 means one standard deviation above it. The numbers below are standardized values, so they do not represent percentages or physical wind speeds.

| Cluster in the saved run | Relative humidity | Average wind speed | Maximum wind speed |
|---|---:|---:|---:|
| 7 | −1.13 | +2.10 | +2.21 |
| 10 | −0.87 | −0.57 | −0.58 |
| 5 | +0.88 | +1.99 | +1.95 |

Clusters 7 and 10 were both dry. Their average wind speeds differed by about 2.67 standard deviations. Cluster 5 had wind speeds close to cluster 7 but much higher humidity. If I had grouped the readings by humidity alone, I would have missed the difference in wind speed.

## How the data became 12 profiles

| Processing step | Observations |
|---|---:|
| Read the minute-level sensor file | 1,587,257 |
| Keep row IDs divisible by 10 | 158,726 |
| Drop time and rain fields, then remove 46 incomplete rows | 158,680 |

I used air pressure, temperature, relative humidity, average and maximum wind direction, and average and maximum wind speed. Spark combined those seven measurements into a vector and standardized each feature. That matters because K-Means assigns observations by distance. A feature with a large numerical range can dominate the result even when its units are arbitrary.

## Why compare different values of k?

![Elbow curve showing within-cluster sum of squared errors for k from 2 through 30](figures/elbow.png)

I fit 29 models on a smaller subset of retained rows whose IDs were divisible by three. Within-cluster sum of squared errors (WSSE) measures the total squared distance from observations to their assigned centers.

| Centers | Sweep WSSE |
|---:|---:|
| 2 | 292,242 |
| 6 | 154,798 |
| 12 | 105,170 |
| 20 | 84,466 |
| 30 | 69,086 |

Going from 2 to 6 clusters cut the error nearly in half. After that the gains generally got smaller. I used 12 clusters to explore the different weather patterns, but the graph doesn’t give a single clear answer for how many groups there should be. The final fit used all 158,680 retained rows with k = 12 and seed 1. Its training cost is separate from the sweep scores.

## What else did the clusters pick up?

### Warmer clusters

![Centers with standardized air temperature above 0.5](figures/warm.png)

Cluster 10 had the highest temperature center at +1.06. Among these warmer profiles, cluster 6 stands out for its above-average wind speed.

### Cooler, humid conditions

![Higher humidity profiles with standardized air temperature below 0.5](figures/cool-humid.png)

Cluster 8 had the highest humidity center (+1.34), while cluster 5 had stronger winds. The plot includes centers with humidity above +0.5 and temperature below +0.5.

### Wind direction and a limitation of distance

![Comparison of clusters 1 and 3 across all seven features](figures/direction.png)

Clusters 1 and 3 have similar wind speeds but differ sharply on average wind direction. There’s a catch with the way I handled direction. Two readings of 359° and 1° point almost the same way, but the model sees a difference of 358° before scaling. I’d like to represent direction using sine and cosine, then check whether the same patterns show up when I change the starting centers.

## Run the analysis

1. See [DATA.md](DATA.md) for the input schema and file checksum. The 128.8 MB source CSV is excluded. If you do not have it, the linked center and score tables let you inspect the original results.
2. In a fresh [Google Colab](https://colab.research.google.com/) runtime, choose **File → Upload notebook** and open `clustering.ipynb`. Upload an authorized copy of `minute_weather.csv` to the Files sidebar under `/content/`.
3. Run the cells in order. The 29-model sweep is optional. To inspect the final model sooner, skip directly from scaling to the 12-cluster fit.

The notebook contains its own code for the sweep and plots. See [requirements.txt](requirements.txt) for the intended environment. The original run used PySpark 4.0.5. The charts and tables preserve that run. Cluster numbers may change when retraining, so compare centers by their measurements. Sampling every tenth ID may miss short events. These clusters describe recurring patterns and do not predict future weather.

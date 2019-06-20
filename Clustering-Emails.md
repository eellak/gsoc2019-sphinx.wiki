The ``` clustering.py ``` tool is used to cluster emails using the K-means algorithm. The number of clusters can be defined by the user or be computed automatically using one of the following methods:
- Elbow method
- Silhouette analysis

Usage:
```
$ python clustering.py -h
usage: clustering.py [-h] --input INPUT --output OUTPUT
                     [--vector_type {spacy,tf-idf}] [--n_clusters N_CLUSTERS]
                     [--plot PLOT] [--method {elbow,silhouette}]
                     [--min_cl MIN_CL] [--max_cl MAX_CL]

Tool for clustering email

optional arguments:
  -h, --help            show this help message and exit

required arguments:
  --input INPUT         Input directory
  --output OUTPUT       Ouput directory

optional arguments:
  --vector_type {spacy,tf-idf}
                        Vector representation to be used
  --n_clusters N_CLUSTERS
                        Number of clusters to be used (if not set,
                        automatically choose one)
  --plot PLOT           Plot sum of squared errors and silhouette scores (only
                        if n_clusters is not defined)
  --method {elbow,silhouette}
                        Method for choosing optimal number of clusters
  --min_cl MIN_CL       Minimum number of clusters (only if n_clusters is not
                        defined)
  --max_cl MAX_CL       Maximum number of clusters (only if n_clusters is not
                        defined)


```
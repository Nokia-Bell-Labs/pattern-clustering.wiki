# Basic usage

1. Load the text file (`/var/log/Xorg.0.log` in this example):

```python
FILENAME = "/var/log/Xorg.0.log" # Or any arbitrary log file
with open(FILENAME) as f:
    LINES = [line.strip() for line in f.readlines()]
```

2. Compute the pattern-based clustering. Note you could tune parameters to customize the patterns considered by the pattern-based distance and the threshold used by the clustering algorithm.

```python
from pattern_clustering import pattern_clustering

map_row_cluster = pattern_clustering(LINES)
pprint(map_row_cluster)
```
# Basic usage

1. Load the text file (`/var/log/Xorg.0.log` in this example):

```python
from pprint import pprint
from pattern_clustering import pattern_clustering

FILENAME = "/var/log/Xorg.0.log"
with open(FILENAME) as f:
    XORG_LINES = [line.strip() for line in f.readlines()]
pprint(XORG_LINES[:10])
```

2. Compute the pattern-based clustering. Note you could tune parameters to customize the patterns considered by the pattern-based distance and the threshold used by the clustering algorithm. The `async` specifies whether the clustering must be parallelized or not.

```python
map_row_cluster = pattern_clustering(XORG_LINES, async=True)
pprint(map_row_cluster)
```
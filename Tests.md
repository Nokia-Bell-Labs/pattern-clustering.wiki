# Sanity check

You should check whether you can import ``pattern_clustering`` module. In your python3 interpreter, run for instance:

```py
from pattern_clustering import pattern_clustering
```

# Test suite
## Requirements

Install pytest for Python 3:
* Debian:

```sh
apt update
apt install python3-pytest
```

## Run tests 

To run a single test, say `test_foo.py`:

```sh
cd tests
pytest-3 test_foo.py # Or directly ./test_foo.py
```

To run all tests:
```sh
cd tests
pytest-3
```
# Example

The following example is reported in [`notebooks/pattern_clustering.ipynb`](https://github.com/nokia/pattern-clustering/blob/main/notebooks/pattern_clustering.ipynb). It uses the input log [`notebooks/Xorg.0.log`](https://github.com/nokia/pattern-clustering/blob/main/notebooks/Xorg.0.log).

```python
from pattern_clustering.html import clustered_lines_to_html
from pybgl.html              import html

def pattern_clustering_to_html(lines, map_row_cluster):
    """
    Convert pattern_clustering results to HTML.
    Args:
        lines: A list of string (e.g., the lines of text stored in a log file).
        map_row_cluster: The result returned by `pattern_clustering.pattern_clustering`.
    Returns:
        The HTML rendering of the clustering.
    """
    return clustered_lines_to_html(
        lines,
        map_row_cluster = {
            i : cluster_id
            for (i, cluster_id) in enumerate(map_row_cluster)
        }
    )

def demo_pc_clustering_boost(lines :list, **kwargs):
    """
    Run the pattern clustering by processing input lines of text.
    Args:
        lines: A list of string (e.g., the lines of text stored in a log file).
        **kwargs: See `pattern_clustering.pattern_clustering` parameters.
    """
    map_row_cluster = pattern_clustering(lines, **kwargs)
    html(pattern_clustering_to_html(lines, map_row_cluster))

def demo_pc_clustering_boost_from_file(filename :str, max_line :int = None, **kwargs):
    """
    Run the pattern clustering by processing input lines of text.
    Args:
        filename: The path to an input text file (e.g., a log file).
        **kwargs: See `pattern_clustering.pattern_clustering` parameters.
    """
    with open(filename) as f:
        lines = [line.strip() for line in f.readlines()][:max_line]
        demo_pc_clustering_boost(lines, **kwargs)
        
demo_pc_clustering_boost_from_file(filename = "Xorg.0.log")
```
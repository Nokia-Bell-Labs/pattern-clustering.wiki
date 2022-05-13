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
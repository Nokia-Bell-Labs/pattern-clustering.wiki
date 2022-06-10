
# Installation

This section explains how to install the log clustering algorithms involved in [`experiments`](https://github.com/nokia/pattern-clustering/blob/main/notebooks/experiments)

## Pattern clustering

See the [Installation](Installation) steps.

## Drain

We use a slightly modified version of `Drain` as some important results are not return by the standard version.
```shell
cd ~/git/
git clone git@github.com:raynalm/Drain3.git
cd Drain3
sudo python3 setup.py install
```

## LogMine

We use a slightly modified version of `LogMine` as some important results are not return by the standard version.
```shell
cd ~/git/
git clone git@github.com:raynalm/logmine.git
cd logmine
sudo python3 setup.py install
```

# Test

To open the notebook, you require either Jupyter notebook or Jupyter lab. We recommend [Jupyter lab](https://jupyterlab.readthedocs.io/en/stable/getting_started/installation.html).


Once Jupyter is installed, run:
```shell
jupyter lab
```
From Jupyter, open [`minimal.ipynb`](https://github.com/nokia/pattern-clustering/blob/main/notebooks/experiments_icpr/minimal.ipynb) and run the whole notebook.

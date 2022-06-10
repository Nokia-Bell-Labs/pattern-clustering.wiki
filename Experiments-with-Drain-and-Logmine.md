This page explains how to install the log clustering algorithms involved in [`experiments_pattern_clustering.ipynb`](https://github.com/nokia/pattern-clustering/blob/main/notebooks/experiments_pattern_clustering.ipynb)

# Installation
## Pattern clustering

See the [Installation](Installation) steps.

## Drain

```shell
cd ~/git/
git clone git@github.com:raynalm/Drain3.git
cd Drain3
sudo python3 setup.py install
```

## LogMine: 

```shell
cd ~/git/
git clone git@github.com:raynalm/logmine.git
cd logmine
sudo python3 setup.py install
```

## Jupyter

You could use either Jupyter notebook or Jupyter lab. We recommend [Jupyter lab](https://jupyterlab.readthedocs.io/en/stable/getting_started/installation.html).

# Experiments

Run:
```shell
jupyter lab
```
Open `experiments_pattern_clustering.ipynb` and run the cells.

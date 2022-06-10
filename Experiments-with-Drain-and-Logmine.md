
# Installation

This section explains how to install the log clustering algorithms involved in [`experiments_pattern_clustering.ipynb`](https://github.com/nokia/pattern-clustering/blob/main/notebooks/experiments_pattern_clustering.ipynb)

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

# Experiments

To open the notebook, you require either Jupyter notebook or Jupyter lab. We recommend [Jupyter lab](https://jupyterlab.readthedocs.io/en/stable/getting_started/installation.html).


Once Jupyter is installed, run:
```shell
jupyter lab
```
Open `experiments_pattern_clustering.ipynb` and run the cells.

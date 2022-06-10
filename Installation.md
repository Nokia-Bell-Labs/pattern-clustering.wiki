# Git installation
## Debian, Ubuntu

Install build dependencies:
```shell
sudo apt update
sudo apt install git python3 python3-setuptools python3-pip g++ libboost-dev libboost-python-dev
```
Get the `pattern_clustering` module and install it:
```shell
mkdir ~/git
cd ~/git
git clone https://github.com/nokia/pattern-clustering
cd pattern-clustering
sudo python3 ./setup.py install
```
Install python dependencies:
```
sudo pip3 install -r requirements.txt
```
If you want to run the tests and build the documentation, also run:
```shell
sudo pip3 install -r requirements_dev.txt
```
# Notebooks

This repository provides some notebooks:
* [`pattern_clustering.ipynb`](https://github.com/nokia/pattern-clustering/blob/main/notebooks/tutorial/pattern_clustering.ipynb) presents a minimal example ;
* [`experiments_pattern_clustering.ipynb`](https://github.com/nokia/pattern-clustering/blob/main/notebooks/experiments_icpr/experiments_pattern_clustering.ipynb) contains the experiments realized in our ICPR'2022 paper.

To install Jupyter lab, we refer the reader to [this link](https://jupyterlab.readthedocs.io/en/stable/getting_started/installation.html).
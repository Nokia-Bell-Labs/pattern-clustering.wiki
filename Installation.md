# Git installation
## Debian, Ubuntu

Required dependencies:
```shell
sudo apt update
sudo apt install git python3 python3-setuptools python3-pip g++ libboost-all-dev
sudo pip3 install -r requirements.txt
```
For developpers, also run:
```shell
sudo pip3 install -r requirements_dev.txt
```
Installation:
```shell
mkdir ~/git
cd ~/git
git clone https://github.com/nokia/pattern-clustering
cd pattern-clustering
sudo python3 ./setup.py install
```

# PIP installation

TODO
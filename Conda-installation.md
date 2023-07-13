### Conda installation

Side note: this step may not be necessary if one uses "module" commands, but this has not been tested.

- install Miniconda:
```
wget https://repo.anaconda.com/miniconda/Miniconda3-py310_22.11.1-1-Linux-x86_64.sh
bash Miniconda3-py310_22.11.1-1-Linux-x86_64.sh
```
- add these two to `~/.bash_profile` (remember to `source ~/.bash_profile` afterwards):
```
CONDA_PATH=$HOME/miniconda3
eval "$($CONDA_PATH/bin/conda shell.bash hook)"
```

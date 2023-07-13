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

### Create an environment

We will create a separate conda environment including python 3.8 and a different than default ROOT version:
```
conda create -c conda-forge --name hexa root python=3.8
```

It may take a while to finish. Once ready, activate the new environment (has to be done each time you log in to the NAF machine):
```
conda activate hexa
```




### Prerequisites

- make sure you have access to NAF (lxplus should work too in principle, but it wasn't tested),
- [install conda](https://github.com/jniedzie/hexaquarks/wiki/Conda-installation),
- we want to use a newer version of the compiler than the default. For that, we need to add the following line to `~/.bash_profile`:
```
. /cvmfs/sft.cern.ch/lcg/contrib/gcc/8/x86_64-centos7/setup.sh
```
- keep in mind that in order for changes in `~/.bash_profile` to have an effect, you either need to source the file with `source ~/.bash_profile`, or log out and log in again.

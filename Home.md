### Welcome to the Hexaquarks wiki!

Below you will find instructions on how to:
1. Set [Pythia](https://pythia.org) up to work with [EvtGen](https://evtgen.hepforge.org) and produce [HEPMC](https://hepmc.web.cern.ch/hepmc/) output files.
2. Create a Pythia application that generates events, decays them with EvtGen, and stores the output in HEPMC format. It reads Pythia options, as well as EvtGen particles and decay list from config files.
3. Convert HEPMC to ROOT files.
4. Plot kinematic distributions of particles from the ROOT files.

---

### Prerequisites

- make sure you have access to NAF (lxplus should work too in principle, but it wasn't tested),
- we want to use a newer version of the compiler than the default. For that, we need to add the following line to `~/.bash_profile`:
```
. /cvmfs/sft.cern.ch/lcg/contrib/gcc/8/x86_64-centos7/setup.sh
```
- keep in mind that in order for changes in `~/.bash_profile` to have an effect, you either need to source the file with `source ~/.bash_profile`, or log out and log in again.


---


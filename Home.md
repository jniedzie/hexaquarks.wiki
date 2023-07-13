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

### Install HepMC2

* prepare directories & get the source:
```
mkdir -p hepmc2/build hepmc2/install
cd hepmc2
wget https://hepmc.web.cern.ch/hepmc/releases/hepmc2.06.11.tgz
tar xvf hepmc2.06.11.tgz
```
* configure, build:
```
cmake ../HepMC-2.06.11/ \
-DCMAKE_INSTALL_PREFIX=../install \
-Dmomentum:STRING=GEV \
-Dlength:STRING=MM
make -j install
```

---

### Install Pythia
* get source code, configure, and build
```
mkdir -p pythia/install
cd pythia

wget https://pythia.org/download/pythia83/pythia8309.tgz
tar xvf pythia8309.tgz

cd pythia8309
./configure --prefix=../install
make -j install
```

* add pythia paths to `~/.bash_profile`:
```
export PYTHIA8=/afs/desy.de/user/j/jniedzie/pythia/install
export PYTHIA8DATA=$PYTHIA8/share/Pythia8/xmldoc
export PATH=$PYTHIA8/bin:$PATH
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$PYTHIA8/lib
```

---

### Install EvtGen
* get source code & prepare directories:
```
wget https://evtgen.hepforge.org/downloads?f=EvtGen-02.02.00.tar.gz
tar xvf downloads\?f\=EvtGen-02.02.00.tar.gz

cd EvtGen/
mkdir build install
```
* configure, build, and install:
```
cd build

cmake ../R02-02-00/ \
-DCMAKE_INSTALL_PREFIX=../install/ \
-DHEPMC3_ROOT_DIR=/afs/desy.de/user/j/jniedzie/hepmc/install/ \
-DEVTGEN_PYTHIA=ON

make -j install
```

---

### Recompile Pythia with EvtGen support
* build Pythia again:
```
cd pythia/pythia8309
./configure \
--with-evtgen=/afs/desy.de/user/j/jniedzie/EvtGen/install \
--with-evtgen-lib=/afs/desy.de/user/j/jniedzie/EvtGen/install/lib64 \
--with-hepmc2=/afs/desy.de/user/j/jniedzie/hepmc2/install

make clean
make -j install
```
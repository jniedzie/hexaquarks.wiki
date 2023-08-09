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
cd build
cmake ../HepMC-2.06.11/ \
-DCMAKE_INSTALL_PREFIX=../install \
-Dmomentum:STRING=GEV \
-Dlength:STRING=MM
make -j install
```

---

### Install HepMC3
* prepare directories & get the source:
```
mkdir -p hepmc3/build hepmc3/install
cd hepmc3

wget http://hepmc.web.cern.ch/hepmc/releases/HepMC3-3.2.6.tar.gz
tar xvf HepMC3-3.2.6.tar.gz
```

* configure, build, and install:
```
cd build/

cmake -DCMAKE_INSTALL_PREFIX=../install \
-DHEPMC3_ENABLE_ROOTIO:BOOL=OFF \
-DHEPMC3_ENABLE_PROTOBUFIO:BOOL=OFF \
-DHEPMC3_ENABLE_TEST:BOOL=OFF \
-DHEPMC3_INSTALL_INTERFACES:BOOL=ON \
-DHEPMC3_BUILD_STATIC_LIBS:BOOL=OFF \
-DHEPMC3_BUILD_DOCS:BOOL=OFF \
-DHEPMC3_ENABLE_PYTHON:BOOL=ON \
-DHEPMC3_PYTHON_VERSIONS=3.10 \
-DHEPMC3_Python_SITEARCH310=~/miniconda3/lib/python3.10/site-packages \
../HepMC3-3.2.6

make -j
make install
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

* in case you get some errors in the previous step, try to compile on a single thread:
```
make
make install
```

* add pythia paths to `~/.bash_profile`:
```
export PYTHIA8=/afs/desy.de/user/j/jniedzie/pythia/install
export PYTHIA8DATA=$PYTHIA8/share/Pythia8/xmldoc
export PATH=$PYTHIA8/bin:$PATH
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$PYTHIA8/lib
```

* run `source ~/.bash_profile`
* Make sure to include those lines after conda activation, as conda redefines path to PYTHIA upon activation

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
-DHEPMC3_ROOT_DIR=/afs/desy.de/user/j/jniedzie/hepmc3/install/ \
-DEVTGEN_PYTHIA=ON \
-DPYTHIA8_INCLUDE_DIR=/afs/desy.de/user/j/jniedzie/pythia/install/include \
-DPYTHIA8_LIBRARIES=/afs/desy.de/user/j/jniedzie/pythia/install/lib/libpythia8.so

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

* in case you get some errors in the previous step, try to compile on a single thread:
```
make
make install
```

## Troubleshooting
### Undefined reference to HepMC3 during compilation
* It's possible that errors related to undefined references to HepMC3 libraries will occur during compilation. In that case it's possible to configure EvtGen to work with HepMC2. To do this build EvtGen with the following configuration:
```
cmake ../R02-02-00/ \
-DEVTGEN_HEPMC3=OFF \
-DCMAKE_INSTALL_PREFIX=../install/ \
-DHEPMC2_ROOT_DIR=/afs/desy.de/user/j/jniedzie/hepmc2/install/ \
-DEVTGEN_PYTHIA=ON \
-DPYTHIA8_INCLUDE_DIR=/afs/desy.de/user/j/jniedzie/pythia/install/include \
-DPYTHIA8_LIBRARIES=/afs/desy.de/user/j/jniedzie/pythia/install/lib/libpythia8.so
```
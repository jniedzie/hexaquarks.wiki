### Welcome to the Hexaquarks wiki!

Below you will find instructions on how to:
1. Set [Pythia](https://pythia.org) up to work with [EvtGen](https://evtgen.hepforge.org) and produce [HEPMC](https://hepmc.web.cern.ch/hepmc/) output files.
2. Create a Pythia application that generates events, decays them with EvtGen, and stores the output in HEPMC format. It reads Pythia options, as well as EvtGen particles and decay list from config files.
3. Convert HEPMC to ROOT files.
4. Plot kinematic distributions of particles from the ROOT files.

---

### Prerequisites

Make sure that all prerequisites described [here](https://github.com/jniedzie/hexaquarks/wiki/Prerequisites) are met.

---

### Software installation

Follow instructions [here](https://github.com/jniedzie/hexaquarks/wiki/Software-installation) to install HepMC2, Pythia, EvtGen.

---

### Compile the example

Now we will compile and run a Pythia application producing events, decaying them with EvtGen and storing in HEPMC format:
* go to `pythia/pythia8309/examples` directory,
* copy all files from [this location](https://github.com/jniedzie/hexaquarks/tree/main/pythia_files) to the current directory,
* build the example: `make hexaquarks_pythia_program`,
* run (make sure the last argument points to your installation of Pythia): `./hexaquarks_pythia_program hexaquarks.cmnd hexaquarks.hepmc hexaquarks.dec hexaquarks.pdl /afs/desy.de/user/j/jniedzie/pythia/install/share/Pythia8/xmldoc`,
* it should finish with a table "PYTHIA Event and Cross Section Statistics" and create a file `hexaquarks.hepmc`.

---

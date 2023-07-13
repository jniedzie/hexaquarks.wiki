### Compile the example

Now we will compile and run a Pythia application producing events, decaying them with EvtGen and storing in HEPMC format:
* go to `pythia/pythia8309/examples` directory,
* copy all files from [this location](https://github.com/jniedzie/hexaquarks/tree/main/pythia_files) to the current directory,
* build the example: `make hexaquarks_pythia_program`,
* run (make sure the last argument points to your installation of Pythia): 
```
./hexaquarks_pythia_program hexaquarks.cmnd hexaquarks.hepmc hexaquarks.dec hexaquarks.pdl /afs/desy.de/user/j/jniedzie/pythia/install/share/Pythia8/xmldoc
```
* it should finish with a table "PYTHIA Event and Cross Section Statistics" and create a file `hexaquarks.hepmc`.
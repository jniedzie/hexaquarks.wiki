### Compile HEPMC2ROOT converter

Go to `hepmc2root` directory in this repo and run (from within your conda environment) the following command:
```
g++ hepmc2root.cpp -o hepmc2root `root-config --libs` `root-config --cflags`
```

### Run the converter

The converter takes the input path as the only argument and produces output with the same name, but `.root` extension instead of `.hepmc`. Simply run:
```
./path_to_repo/hepmc2root/hepmc2root hexaquarks.hepmc
```
to produce your ROOT file.
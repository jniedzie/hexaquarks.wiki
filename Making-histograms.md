### Installation

First, we need to compile an application that will take the ROOT file containing events and produce another ROOT file with histograms:
* go to `analysis_tools` directory of this repo,
* configure with `cmake .`. Note you can always use `./clean.sh` to remove all CMake temporary files,
* build with `make -j`.

If everything went well, you should now have an executable called `prepare_histograms`.

### Running

The application takes two arguments: input path to a ROOT file containing HEPMC events and output path to a ROOT file that will contain histograms. Simply run:
```
./prepare_histograms path_to_input/file.root histograms.root
```

The output file can be viewed with TBrowser, for instance with `rootbrowse histograms.root`, or `root histograms.root` followed by executing `new TBrowser` inside of ROOT's prompt. The example should contain a few histograms with kinematic distributions for all particles, pions and kaons (including mass plots, which should have peaks for different particles).
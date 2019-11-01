# Euphonic
Euphonic is a Python package that can calculate phonon bandstructures and inelastic neutron scattering intensities from modelling code outputs (e.g. CASTEP). In addition, it can also do simple plotting, and can also plot dispersion and density of states from existing CASTEP .bands or .phonon files.

For existing .phonon or .bands files, Euphonic can be run via the dispersion.py and dos.py scripts to plot dispersion and densities of states, but to interpolate phonons or calculate structure factors the Python API must be used.

**Getting Started**
* [Installation](https://github.com/pace-neutrons/Euphonic/wiki/Installation)

**Python API** - ([API Docs](https://euphonic.readthedocs.io/en/master/py-modindex.html))
* [Reading Data](https://github.com/pace-neutrons/Euphonic/wiki/Reading-Data)
* [Phonon Interpolation](https://github.com/pace-neutrons/Euphonic/wiki/Phonon-Interpolation)
* [Dynamical Structure Factor](https://github.com/pace-neutrons/Euphonic/wiki/Dynamical-Structure-Factor)
* [Plotting: Dispersion](https://github.com/pace-neutrons/Euphonic/wiki/Plotting:-Dispersion)
* [Plotting: DOS](https://github.com/pace-neutrons/Euphonic/wiki/Plotting:-DOS)
* [Plotting: S(Q,w) Map](https://github.com/pace-neutrons/Euphonic/wiki/Plotting:-Dynamical-Structure-Factor-Intensities)

**Scripts**
* [dispersion.py and dos.py scripts](https://github.com/pace-neutrons/Euphonic/wiki/Scripts)
* [optimise_eta.py](https://github.com/pace-neutrons/Euphonic/wiki/Optimising-Eta)
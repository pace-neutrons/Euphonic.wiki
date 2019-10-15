`optimise_eta.py` is a script to suggest an optimum value for the `eta_scale` parameter to obtain the best performance when calculating the dipole correction to the dynamic matrix when interpolating phonons. For more information see [Phonon Interpolation](https://github.com/pace-neutrons/Euphonic/wiki/Phonon-Interpolation). Run with:
```
python optimise_eta.py <CASTEP seedname>
```

To see the available command line options:
```
python optimise_eta.py --help
```
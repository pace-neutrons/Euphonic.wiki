##### Reading Data
There are 3 different data classes, BandsData, PhononData and InterpolationData
for reading CASTEP .bands, .phonon and .castep_bin files respectively. This object
needs to be created with a seedname argument, and optionally a path argument.
Upon creation, the file will be read and the object will contain all the
required data.
```
#!python

from simphony.data.bands import BandsData
from simphony.data.phonon import PhononData
from simphony.data.interpolation import InterpolationData

seedname = 'graphite'
path = 'data'
bdata = BandsData(seedname, path)
pdata = PhononData(seedname, path)
idata = InterpolationData(seedname, path)
```
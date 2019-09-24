There are 3 different data classes, BandsData, PhononData and InterpolationData
for reading CASTEP .bands, .phonon and .castep_bin files respectively. This object
needs to be created with a seedname argument, and optionally a path argument.
Upon creation, the file will be read and the object will contain all the
required data.
```
#!python

from euphonic.data.bands import BandsData
from euphonic.data.phonon import PhononData
from euphonic.data.interpolation import InterpolationData

seedname = 'graphite'
path = 'data'
bdata = BandsData(seedname, path=path)
pdata = PhononData(seedname, path=path)
idata = InterpolationData(seedname, path=path)
```

For more information, see the [Data docs](https://euphonic.readthedocs.io/en/latest/euphonic.data.html#submodules)
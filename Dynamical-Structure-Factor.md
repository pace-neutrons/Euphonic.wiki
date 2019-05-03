You can perform a dynamical structure factor calculation on a PhononData object or an InterpolationData object that has the freqs and eigenvecs attributes set with the structure_factor function.

The structure_factor function also has several optional arguments:  
*   `T` - The temperature in Kelvin to use when calculating the Bose and Debye-Waller factors. Default: 5K  
*   `dw_grid` - A length 3 list describing the LxMxN grid on which to calculate the Debye-Waller factor. This can only be calculated for InterpolationData objects and by default is not calculated.

For more details see the example below and the docstring
```
#!python

from simphony.data.interpolation import InterpolationData
from simphony.calculate.scattering import structure_factor
import numpy as np

seedname = 'graphite'
scattering_lengths = {'C': 6.646}
n = 100
qpts = np.hstack((np.tile(0, (n, 1)),
                  np.linspace(0, 0.5, n)[:, np.newaxis],
                  np.tile(0, (n, 1))))

idata = InterpolationData(seedname)
idata.calculate_fine_phonons(qpts)
sf = structure_factor(idata, scattering_lengths, T=100, dw_grid=[4,4,4])
```
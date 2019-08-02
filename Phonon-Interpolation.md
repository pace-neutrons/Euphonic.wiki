If the .castep_bin file contains a force constants matrix, the phonon frequencies and eigenvectors can be calculated at any q-point via Fourier interpolation.

First, build a (n, 3) array of the q-points that you want to calculate for (where n = number of q-points), a recommended path can be generated with [SeeK-path](https://seekpath.readthedocs.io/en/latest/maindoc.html#), but can also be done manually. Then pass it as an argument to the **InterpolationData.calculate_fine_phonons** function. This function sets the
InterpolationData freqs and eigenvecs attributes, but also returns freqs and eigenvecs so they may be stored elsewhere.

The calculate_fine_phonons function also has several optional arguments:  
*   `asr` - `realspace` or `reciprocal`. Whether to enforce the acoustic sum rule  to correct the acoustic frequencies near the gamma point. By default no correction is applied.  
*   `dipole` - `True` or `False`. Whether to calculate the dipole tail correction to the dynamical matrix. By default this is True if Born charges and dielectric permitivitty tensor are present.

```
#!python

from euphonic.data.interpolation import InterpolationData
import seekpath as skp

seedname = 'graphite'
idata = InterpolationData(seedname)

numbers = [1, 1, 1, 1] # A list identifying unique ions in the unit cell
structure = (idata.cell_vec, idata.ion_r, numbers)
qpts = skp.get_explicit_k_path(structure)["explicit_kpoints_rel"]

freqs, eigenvecs = idata.calculate_fine_phonons(qpts, asr='realspace')
```

More detailed documentation for calculate_fine_phonons can be found [here](https://euphonic.readthedocs.io/en/latest/euphonic.data.interpolation.html#euphonic.data.interpolation.InterpolationData.calculate_fine_phonons)
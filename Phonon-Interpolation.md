[**API Docs**](https://euphonic.readthedocs.io/en/master/euphonic.data.interpolation.html#euphonic.data.interpolation.InterpolationData.calculate_fine_phonons)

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

## Increasing Performance

### Dielectric Materials
If your material is dielectric, a computationally expensive dipole correction needs to be added to the dynamical matrix (this is done automatically as `dipole=True` by default). This is done by using an Ewald sum, and performance can be improved by choosing a good balance between the real and reciprocal sums. This balance can be changed using the `eta_scale` parameter. There is a script in `scripts/optimise_eta.py` which will time the dipole correction calculation for various different values of eta and suggest an optimum value. For more details on how to use the script do: `python optimise_eta.py --help`

### Reducing Q-points

If you are doing a calculation over more than 1 Brillouin Zone, it may be beneficial to set `reduce_qpts=True`. This can increase performance as frequencies/eigenvectors will only be calculated for unique q-points within the 1st BZ. This will not change the results as q-points are then reindexed to the original input q-points. 

### Multiprocessing

Euphonic can use Python's multiprocessing module to take advantage of multiple cores when performing a phonon interpolation calculation, by using the `nprocs` keyword argument. E.g. to use 2 cores `idata.calculate_fine_phonons(qpts, nprocs=2)`.

**Caveats for Windows users:**
* If using the `nprocs` argument, enclose your script within a `if __name__ == '__main__'` block, otherwise too many processes may be spawned. See the 'Safe importing of main module' section in the [multiprocessing docs](https://docs.python.org/3.7/library/multiprocessing.html#the-spawn-and-forkserver-start-methods)
* If using Python 3, `calculate_fine_phonons` cannot be successfully interrupted with `Ctrl+C`. Either wait for the function to finish or kill the Python processes manually. 
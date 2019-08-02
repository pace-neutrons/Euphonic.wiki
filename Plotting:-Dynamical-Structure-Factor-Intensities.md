A PhononData or InterpolationData object which has the sqw_map attribute set by the sqw_map function can produce a Q-E intensity plot. The plot_sqw_map function returns a Matplotlib figure.Figure instance, which has many functions to alter the axis settings, plot title etc. For more details see the [Matplotlib docs](https://matplotlib.org/api/\_as_gen/matplotlib.figure.Figure.html#matplotlib.figure.Figure) and the sqw_map and plot_sqw_map docstrings

To plot the S(Q,w) map, sqw_map must first be called on the data object:
```
#!python

from euphonic.data.interpolation import InterpolationData
from euphonic.plot.dispersion import plot_sqw_map
import numpy as np

seedname = 'graphite'
scattering_lengths = {'C': 6.646}
n = 100
qpts = np.hstack((np.tile(0, (n, 1)),
                  np.linspace(0, 0.5, n)[:, np.newaxis],
                  np.tile(0, (n, 1))))

# Create an array of energy bin edges for sqw_map
ebins = np.arange(0, 250, 2.5)

idata = InterpolationData(seedname)
idata.calculate_fine_phonons(qpts)
idata.calculate_sqw_map(scattering_lengths, ebins, T=100, dw_grid=[4,4,4])
fig, ims = plot_sqw_map(idata, ratio=1.0, cmap='plasma')

# Example of adding a colorbar to the figure
fig.colorbar(ims[0])

# Show the figure
fig.show()
```

For more detailed information, see [calculate_sqw_map docs](https://euphonic.readthedocs.io/en/latest/euphonic.data.interpolation.html#euphonic.data.interpolation.InterpolationData.calculate_sqw_map) and [plot_sqw_map docs](https://euphonic.readthedocs.io/en/latest/euphonic.plot.dispersion.html#euphonic.plot.dispersion.plot_sqw_map)
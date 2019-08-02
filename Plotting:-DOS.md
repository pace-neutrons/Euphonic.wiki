Any object that has the dos and dos_bins attributes set (by the calculate_dos function) can produce a Density of States
plot. The plot_dos function returns a Matplotlib figure.Figure instance, which has many functions to alter the axis settings, plot title etc. For more details see the [Matplotlib docs](https://matplotlib.org/api/\_as_gen/matplotlib.figure.Figure.html#matplotlib.figure.Figure) and plot_dos docstring.

To plot DOS, the DOS must first be calculated with the calculate_dos function, which works on any data object:
```
#!python

from euphonic.data.bands import BandsData
from euphonic.plot.dos import plot_dos
import numpy as np

seedname = 'graphite'
bdata = BandsData(seedname)

# The calculate_dos function requires the energy bins be provided in the same
# units as the frequencies (in the case of .bands eV):
ebins = np.arange(0, 35, 0.1)
gauss_width = 0.25
bdata.calculate_dos(ebins, gauss_width)

fig = plot_dos(bdata)

# Now show the figure
fig.show()
```

More detailed documentation for calculate_dos can be found [here](https://euphonic.readthedocs.io/en/latest/euphonic.data.data.html#euphonic.data.data.Data.calculate_dos)
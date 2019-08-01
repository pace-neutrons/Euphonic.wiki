Any object that has the dos and dos_bins attributes set (by the calculate_dos function) can produce a Density of States
plot. The plot_dos function returns a Matplotlib figure.Figure instance, which has many functions to alter the axis settings, plot title etc. For more details see the [Matplotlib docs](https://matplotlib.org/api/\_as_gen/matplotlib.figure.Figure.html#matplotlib.figure.Figure) and plot_dos docstring.

To plot DOS, the DOS must first be calculated with the calculate_dos function, which works on any data object:
```
#!python

from euphonic.data.bands import BandsData
from euphonic.calculate.dos import calculate_dos
from euphonic.plot.dos import plot_dos

seedname = 'graphite'
bdata = BandsData(seedname)

# Widths in the same units as frequencies, in the case of .bands eV
bin_width = 0.05
gauss_width = 10.0
calculate_dos(bdata, bin_width, gauss_width)

fig = plot_dos(bdata)

# Now show the figure
fig.show()
```
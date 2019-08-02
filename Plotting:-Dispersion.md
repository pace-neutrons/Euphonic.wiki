Any object that has the freqs attribute set can produce a dispersion plot. The plot_dispersion function returns a Matplotlib figure.Figure instance, which has many functions to alter the axis settings, plot title etc. For more details see the [Matplotlib docs](https://matplotlib.org/api/\_as_gen/matplotlib.figure.Figure.html#matplotlib.figure.Figure) and plot_dispersion docstring.

Dispersion plotting is fairly straightforward. For phonons, the frequencies can also be reordered to correctly join branches using the reorder_freqs function:
```
#!python

from euphonic.data.phonon import PhononData
from euphonic.plot.dispersion import plot_dispersion

seedname = 'graphite'
pdata = PhononData(seedname)
pdata.reorder_freqs()
fig = plot_dispersion(pdata, title='graphite')

# Example of adding a title to the X-axis
fig.text(0.5, 0.02, 'X-axis Title')

# Now show the figure
fig.show()
```
More detailed documentation for plot_dispersion can be found [here](https://euphonic.readthedocs.io/en/latest/euphonic.plot.dispersion.html#euphonic.plot.dispersion.plot_dispersion)
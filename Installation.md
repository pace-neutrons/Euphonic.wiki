# Installation

## Pip
If you want to create plots, you will have to also install the optional Matplotlib dependency alongside Euphonic, with: 

```
pip install euphonic[matplotlib]
```

If you only need the core calculations (no plotting) just do
```
pip install euphonic
```

## Github

To get the latest unreleased version, clone this repository and cd into the top directory containing the `setup.py` script.

This package does all plotting with Matplotlib, to install Euphonic with the
optional Matplotlib dependency do:
```
pip install .[matplotlib]
```

If you only require the interpolation functionality, and don't need any of the
Matplotlib plotting routines just do:
```
pip install .
```
## Setting Up

Brain Networks In Python is written in python3 and depends on the following python modules:

* [numpy](https://pypi.python.org/pypi/numpy/1.13.0rc1)
* [pandas](https://pypi.python.org/pypi/pandas/0.20.1)
* [matplotlib](https://matplotlib.org/users/installing.html)
* [networkx version == 1.9](https://pypi.python.org/pypi/networkx/1.19)
  Brain Networks In Python does not (yet) suppoty networkx version 2
* [community/python-louvain](https://pypi.python.org/pypi/python-louvain/0.6) (pip install python-louvain if you use pip)
* [seaborn](https://pypi.python.org/pypi/seaborn/) 
* From the Python Standard Library
    * pickle
    * os
    * sys
    * \_\_future\_\_
    * argparse
    * textwrap

If you're using anaconda note that python-louvain is not available as a conda package but can be pip installed. See the [python software guide](https://packaging.python.org/installing/) for general information on installing python packages.

## Data

If you want to try Brain Networks In Python out but don't have data of your own to work on we encourage you to use the data in the EXAMPLE_DATA folder.
### Where does it come from? 
It comes from the lovely [NSPN_WhitakerVertes_PNAS2016](https://github.com/KirstieJane/NSPN_WhitakerVertes_PNAS2016/) repository, created to share the data and analysis code to reproduce 'Adolescence is associated with genomically patterned consolidation of the hubs of the human brain connectome' [doi: 10.1073/pnas.1601745113](http://dx.doi.org/10.1073/pnas.1601745113)
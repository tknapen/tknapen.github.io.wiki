## Conda

use `conda` to create separate environments for different projects. This way, you can have a single `environment.yml` file that describes the software you used for said project. 

## Installing 'standard' packages

When setting up your environment, it could help to install the `intelpython3_full` package, using `conda create -n myenv python=3.7 -c intel intelpython3_full` since this already installs most of the required machine learning etc software. After, always try to install standard packages using anaconda, i.e. `conda install [-c conda-forge] xxx`, since this will keep your conda environment consistent. If this is not possible, either because a package is not available on conda, or because you need a newer version, use `pip`, which has a larger collection of available software but doesn't check consistency of the environment. So, use this sparingly. 

## Installing packages you may want to change

### The problem
Many packages we use were written by collaborators or ourselves. These are usually installable python packages that we can clone from GitHub, and then install into our environment(s). One would naively do this by going to the relevant cloned repo folder that has a `setup.py` file in it, with `cd xxx; pip install .`. This latter part you could also do with `python setup.py install`. But this creates an immutable install by copying the package into your environment, and usually you'll want to change this code. This becomes very, very impractical to do after installing like this. 

### Here's what to do. 
1. Clone the packages from GitHub into a specific folder: I use `~/projects/`, which contains a whole bunch of packages: my own repos for different projects, but also packages such as `pycortex` and `prfpy` that I use intensively and want to sometimes change the code of to improve/tweak things. These you want to keep in the `~/projects/` folder, and create separate git branches whenever you edit these packages for some purpose. 
2. Activate your conda environment (`conda activate myenv`), and go to the repo folder (`cd ~/projects/prfpy`). Now, "install" the package into the environment by `pip install -e .`, or `python setup.py develop`, which installs the package into the env using symlinks instead of hard copies. 
3. Now, changing the code in the repo will change the code that's used in your environment. It helps to set your Jupyter notebook kernels to auto reload by prefacing your notebooks with a cell containing 
```
%load_ext autoreload
%autoreload 2
```
as this will re-load all packages imported in the notebook on execution of each cell. This means you can edit code in an editor and use the changes immediately. 
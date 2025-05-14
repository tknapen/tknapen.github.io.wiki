## Conda

use `conda` to create separate environments for different projects. This way, you can have a single `environment.yml` file that describes the software you used for said project, and store this in your project's repository.
Always try to use `conda` to install packages, since this will keep your environment consistent. If you need a package that is not available on conda, or you need a newer version, use `pip`, which has a larger collection of available software but doesn't check consistency of the environment. So, use this sparingly.

## Creating a new environment
1. Create a new environment with `conda create -n myenv python=3.X`, where `myenv` is the name of your environment, and `3.X` is the version of python you want to use.
2. Activate the environment with `conda activate myenv`.
3. Install the packages you need with `conda install [-c conda-forge] xxx`, where `xxx` is the name of the package you want to install. You can also use `pip install xxx` if the package is not available on conda, but this is not recommended unless necessary.
4. If you want to install a package from a specific channel, use `-c channel_name` to specify the channel. For example, `conda install -c conda-forge xxx` will install the package from the conda-forge channel.
5. If you want to install a package from a specific version, use `=version_number` to specify the version. For example, `conda install xxx=1.0.0` will install version 1.0.0 of the package.


## Here's a workflow to try.
1. Clone the packages from GitHub into a specific folder: I use `~/projects/`, which contains a whole bunch of packages: my own repos for different projects, but also packages such as `pycortex` and `prfpy` that I use intensively and want to sometimes change the code of to improve/tweak things. These you want to keep in the `~/projects/` folder, and create separate git branches whenever you edit these packages for some purpose.
2. Activate your conda environment (`conda activate myenv`), and go to the repo folder (`cd ~/projects/prfpy`). Now, "install" the package into the environment by `pip install -e .`, or `python setup.py develop`, which installs the package into the env using symlinks instead of hard copies.
3. Now, changing the code in the repo will change the code that's used in your environment. It helps to set your Jupyter notebook kernels to auto reload by prefacing your notebooks with a cell containing
```
%load_ext autoreload
%autoreload 2
```
as this will re-load all packages imported in the notebook on execution of each cell. This means you can edit code in an editor and use the changes immediately.

# Specific Software
## BrainCoder

When your project uses BrainCoder, you should follow the instructions in the BrainCoder doc website to set up your environment. This will usually involve creating a new conda environment and installing the required packages.

### BrainCoder Snellius

If your project uses BrainCoder on Snellius, you should follow the instructions in the BrainCoder doc website to set up your environment, but mesh it together with module commands.

1. Load the required modules, starting with `module load 2023`
2. now load cuda-related modules: `module load UCX-CUDA/1.14.1-GCCcore-12.3.0-CUDA-12.1.1`.
3. and: `module load gompi/2023a`
4. create a conda environment: ```mamba create --name tf2-gpu tensorflow-probability tensorflow[and-cuda] tf-keras -c conda-forge```
5. activate the environment: `conda activate tf2-gpu`
6. go to the folder where you want to clone the repo, e.g. `cd ~/projects/`
7. clone the repo: `git clone git+https://github.com/Gilles86/braincoder.git`
8. go to the repo folder: `cd braincoder`
9. install the BrainCoder package: `pip install -e .`

# How to set up a Jupyter notebook (lab) server on `node230.labs.vu.nl`

This tutorial requires you to have followed [the tutorial to create keyless access to our server](https://github.com/tknapen/tknapen.github.io/wiki/Connecting-to-our-server-behind-a-firewall) for all commands to work as described here.

1.  Connect to node230.labs.vu.nl

    - `ssh node230.labs.vu.nl`

2.  Choose the newest Anaconda version for a x86 Linux distribution from [https://repo.continuum.io/archive/](https://repo.continuum.io/archive/) and download it to node230.labs.vu.nl, preferably your `~/Downloads` folder. **A better option is to use Mamba instead of Anaconda.** See: [https://mamba.readthedocs.io/en/latest/mamba-installation.html](https://mamba.readthedocs.io/en/latest/mamba-installation.html) for more information, and download mamba-forge from [https://github.com/conda-forge/miniforge#mambaforge](https://github.com/conda-forge/miniforge#mambaforge) **If you go this route, replace `conda` with `mamba` throughout!**

3.  Install anaconda on `node230.labs.vu.nl` (replace file name with the
    name of the downloaded file)

    - `bash AnacondaVERSION-Linux-x86_64.sh`

4.  Set up an anaconda environment in which to run your analyses. The documentation for working with environments is [here](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html).
    We're using the full intel python stack here, to avoid having to install a lot of dependencies.

    - `conda create -n myanalysis python=3.X intelpython3_full`

    Depending on your project, you'll also have to install a bunch of dependencies such as `nilearn, nibabel, cifti` using `conda install`. For projects closer to home (the lab's projects or those of collaborators, for instance), download/clone and `pip install -e _package_`

    ***NOTE:*** it's easiest to store all of the github repos you clone and work with in a directory such as `~/projects/`. That way, you can install these packages into different environments using `pip install -e ` or `python setup.py develop` (which do almost the same thing), and edit them all in one fell swoop. 

    ***NOTE:*** it's also helpful to install all software you'll need (such as FSL, FreeSurfer, etc.) in a directory in your home folder (it's your responsibility to install these - no admin will do it for you). A descriptive path is `~/software` :) 

    ***NOTE:*** at some point it may make more sense to install these dependencies and software into a docker container, and work in that as a fully replicable environment. To make that work, however, things get complicated, fast. 

5.  Now you need to decide which port you will use to run the notebook on so that you can access it from your local browser. As ports can't be used by two programs/users at the same time its best to ask your admin which ports he already uses. A port number is made up of four numbers. A good range to choose from would be 8000-9000, because these are rarely used by vital programs running on the server. From now on replace XXXX with your chosen port number.

6.  Set-up alias on `node230.labs.vu.nl` that starts a notebook without browser window

    - `$EDITOR \~/.bash_profile`

    Enter the following, and save. It could be that you have zsh instead of bash, in which case you'll need to change `~/.zshrc` instead. Check using `which $SHELL`.

    `alias start_jupyter='jupyter notebook --ip=0.0.0.0 --port=XXXX --no-browser'`

    ***NOTE:*** if you run this alias in a normal ssh terminal, it will be killed when you log out or the connection is dropped. It's therefore easiest (or most robust) to run this inside a virtual terminal that continues to run when you log out. Use `tmux` for this. Briefly, you start a new virtual terminal by just saying `tmux`, after which you can run any command and exit while leaving this running by pressing `ctrl-b ctrl-d`. Regaining access by attaching back to some target session goes by saying `tmux -a -t 0`, where the target session's ID is 0 (a number which will increment with adding running virtual terminals). You can find more information on how to use `tmux` [here](https://tmuxcheatsheet.com). We continue with an explanation on how to use Jupyter lab, but I'd actually recommend to now connect to `node230` using vscode. Install the ssh server and jupyter utils in vscode and connect to the server over both ssh, and to the Jupyter python kernel. 

7.  Now, on your own machine, set-up an alias (shell function) that starts an ssh connection to node230.labs.vu.nl that has port forwarding enabled on the port your jupyter notebook runs. This allows your machine to pretend it's accessing itself, when in reality ssh is piping everything to our server that's even behind a firewall. If using zsh, edit `~/.zshrc`

    - `$EDITOR \~/.bash_profile`
    - In the following, the browser Safari is being called to open a website at localhost (feel free to use another browser). It's accessing Jupyter Lab as you can see from the `/lab?` path ending. If you want to access just the notebooks, use `/tree?`. It's the same underlying server if everything's installed okay. You can of course do these things separately, but this function is an easy shorthand. Add this to your settings file:

        ```
        function jlr {
                ssh -Y -fN -L localhost:${1}:localhost:${1} $USER@node230.labs.vu.nl;
                open -a Safari "https://localhost:${1}/lab?"
        }
        ```

8.   You should now see the jupyter notebook interface, and you can work to your heart's content in the browser. 

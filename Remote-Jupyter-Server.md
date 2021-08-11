# How to set-up jupyter notebooks on node230.labs.vu.nl
=====================================================

This tutorial requires you to have followed the keyless access to
node230 tutorial for all commands to work like described here.

1.  Connect to node230.labs.vu.nl

    `ssh node230.labs.vu.nl`

2.  Choose the newest Anaconda version for a x86 Linux distribution from
    `https://repo.continuum.io/archive/` and download it to node230.labs.vu.nl

3.  Install anaconda on `node230.labs.vu.nl` (replace file name with the
    name of the downloaded file)

    Command: `bash AnacondaVERSION-Linux-x86_64.sh`

4.  Set-up an anaconda environment in which to run your analyses. The
    documentation for working with environments is here:
    <https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html>.
    We're using the full intel python stack here, to avoid having to install a lot of dependencies.

    Command: `conda env create -n myanalysis python=3.8 intelpython3_full`

    Depending on your project, you'll also have to install a bunch of dependencies such as `nilearn, nibabel, cifti` using `conda install`. For projects closer to home (the lab's projects or those of collaborators, for instance), download/clone and `pip install -e _package_`

5.  Now you need to decide which port you will use to run the notebook
    on so that you can access it from your local browser. As ports can't
    be used by two programs/users at the same time its best to ask your
    admin which ports he already uses. A port number is made up of four
    numbers. A good range to choose from would be 8000-9000, because
    these are rarely used by vital programs running on the server. From
    now on replace XXXX with your chosen port number.

6.  Set-up alias on node230.labs.vu.nl that starts a notebook without
    browser window

    `$EDITOR \~/.bash_profile`

    Enter the following, and save. It could be that you have zsh instead of bash, in which case you'll need to change `~/.zshrc` instead.

```> alias \'insert preferred alias name\'=\'jupyter notebook \--ip=0.0.0.0
> \--port=XXXX \--no-browser\'```



9.  Set-up an alias that starts an ssh connection to node230.labs.vu.nl
    that has port forwarding enabled on the port your jupyter notebook
    runs.

    `$EDITOR \~/.bash_profile`

    2.  Move to the first free line of the file using the arrow keys and
        press \'I\' once you are there to enter the insert mode (it
        should say -- INSERT -- in the bottom left of the screen)

    3.  Enter the following:

> alias \'insert preferred alias name\'=\'ssh node230.labs.vu.nl -L
> XXXX:localhost:XXXX\'

4.  Press \'Esc\' and enter \':x!\' (It will appear in the bottom left
    of the screen). After pressing \'Enter\' this will save and exit the
    file.

5.  Restart your terminal

```{=html}
<!-- -->
```
10. Start your ssh connection to node230.labs.vu.nl with the alias
    set-up in step 9.3

11. Start the jupyter notebook on node230.labs.vu.nl with the alias
    set-up in 7.3

12. Open your preferred browser and enter \'localhost:XXXX\'

13. You should now see the jupyter notebook interface.

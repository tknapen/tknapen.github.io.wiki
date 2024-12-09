# How to connect to node230.labs.vu.nl from your local machine

To understand some of the background of what's going on here, please consult a few general-purpose tutorials, such as [this one](https://linuxize.com/post/how-to-setup-passwordless-ssh-login/), or [this one](https://linuxconfig.org/passwordless-ssh). Best to understand what you're doing :)

## Set-up keyless access to `ssh.data.vu.nl` or `pvsge142.labs.vu.nl`

Because the server `node230.labs.vu.nl` is protected against access from outside the university network you need first access `ssh.data.vu.nl` or `pvsge142.labs.vu.nl`, which are reachable from outside. An alternative is to use [EDUVPN](https://www.eduvpn.org), which will also let you get past the VU firewall. To activate [EDUVPN on your VU account](https://vu.eduvpn.nl/) you should go to the VU IT desk in person, where they will activate your access. 

The following is for access through ssh, using the vu's ssh entry servers as a stepping stone. 

1.  Request login credentials for both `pvsge142.labs.vu.nl` and `node230.labs.vu.nl` from admin (Tomas, probably). Alternatively, you should already have a VUnetID, with which you can log into `ssh.data.vu.nl`. 

    From now on replace any mentioning of $USER in commands
        with the username provided by your system admin without any
        apostrophes. (in the present writing the username is going to be
        $USER, which assumes the local and remote machines all have the same username)

2.  Open terminal and create authentication SSH-Keygen keys on your own machine

    - `ssh-keygen -t rsa`
    - Press \'Enter\' three times to create the .ssh
        directory and save the login to be without passphrase. If you
        want the access to be more secure just enter your desired
        passphrase, but you will need to re-enter this whenever you connect.

3.  Connect to `ssh.data.vu.nl` or `pvsge142.labs.vu.nl` and create a `~/.ssh` folder to store the
    keys later on

    - `ssh $USER@ssh.data.vu.nl mkdir -p .ssh`
    - When entering this command for the first time you will need to enter \'yes\' to add `ssh.data.vu.nl` to the list of known hosts
    - Enter the password you were given by your administrator

4.  Upload generate public keys to `ssh.data.vu.nl` or `pvsge142.labs.vu.nl`

    - `cat .ssh/id_rsa.pub | ssh $USER@ssh.data.vu.nl "cat >> .ssh/authorized_keys"`
    - Enter the password you were given by your administrator

5.  Set permissions on `ssh.data.vu.nl` or `pvsge142.labs.vu.nl`

    - `ssh $USER@ssh.data.vu.nl "chmod 700 .ssh; chmod 640 .ssh/authorized_keys"`

6.  You should now be able to connect to `ssh.data.vu.nl` or `pvsge142.labs.vu.nl` without needing to enter a password.

## Set-up keyless access to `node230.labs.vu.nl` with `ssh.data.vu.nl` or `pvsge142.labs.vu.nl` as an entry point server 

To be able to connect to `node230.labs.vu.nl` you need to first be able to
access `ssh.data.vu.nl` or `pvsge142.labs.vu.nl` and configure it as a jump server / proxy. By
using `ssh.data.vu.nl` or `pvsge142.labs.vu.nl` as a jump server `node230.labs.vu.nl` will see the
connection coming from inside the university network.

1.  Edit `.ssh/config` on your own machine to use `ssh.data.vu.nl` or `pvsge142.labs.vu.nl` as a jump server.

    `$EDITOR \~/.ssh/config`

    Insert the following at the top of the file:
```
Host *
  ForwardAgent yes
  ForwardX11 yes
  IdentityFile ~/.ssh/id_rsa
  ServerAliveInterval 30
  ServerAliveCountMax 5
Host node230.labs.vu.nl
  User $USER
  ProxyCommand ssh $USER@ssh.data.vu.nl -W %h:%p
```

4.  Save this file and exit.

5.  Try connecting to `node230.labs.vu.nl` to check if the steps above
    were followed correctly

    - `ssh node230.labs.vu.nl`

        - When entering this command for the first time you will need
            to enter _"yes"_ to add `ssh.data.vu.nl` or `pvsge142.labs.vu.nl` to the list of
            known hosts
        - Enter the password you were given by your administrator

3.  Exit the ssh connection with `node230.labs.vu.nl` by entering `exit`

4.  Connect to `node230.labs.vu.nl` and create the `~/.ssh` folder to store the keys later on - this is similar to what we did for the entry point server `pvsge142.labs.vu.nl`

    - `ssh node230.labs.vu.nl mkdir -p .ssh`
    - Enter the password you were given by your administrator

5.  Copy the keys you generated in the beginning from your local machine
    to the `~/.ssh` folder on `node230.labs.vu.nl`

    - `cat \~/.ssh/id_rsa.pub | ssh node230.labs.vu.nl "cat >> ~/.ssh/authorized_keys"`
    - Enter the password you were given by your administrator

6.  You should now be able to connect to `node230.labs.vu.nl` without needing to enter a password.

    - `ssh node230.labs.vu.nl`

# Setting up connection to node230 drives as pseudo local disks on your laptop

it can be easy to have a direct link to the server's drives in your finder. This is handy for working with text files, etc. If you need to transfer larger files, don't use the finder, but use `scp` or `rsync`!

- First, you need to create a bunch of folders, where you will mount the server's drives over sshfs. In the example below they are at `~/disks/rom_H`, etc. 
- Then, install sshfs from the [macfuse website](https://osxfuse.github.io/), or using [homebrew](https://brew.sh). 
- then, add something like the snippet below as an alias to your `~/.zshrc`, `~/.bash_profile`, or `~/.bashrc`:

```bash
alias romd="sshfs -o Ciphers=aes128-ctr -o Compression=no -o iosize=0 -p 22 $USER@$SERVER:$SERVER_HOME ~/disks/rom_H/ \
-o local,auto_cache,reconnect,defer_permissions,noappledouble,no_readahead,nolocalcaches,noapplexattr,volname=romulus_home &
sshfs -o Ciphers=aes128-ctr -o Compression=no -o iosize=0 -p 22 $USER@$SERVER:/tank/shared ~/disks/rom_Sh/ \
-o local,auto_cache,reconnect,defer_permissions,noappledouble,no_readahead,nolocalcaches,noapplexattr,volname=romulus_shared &
sshfs -o Ciphers=aes128-ctr -o Compression=no -o iosize=0 -p 22 $USER@$SERVER:/scratch ~/disks/rom_S/ \
-o local,auto_cache,reconnect,defer_permissions,noappledouble,no_readahead,nolocalcaches,noapplexattr,volname=romulus_scratch"
```

Note that if your work machine is a linux system, the options to `sshfs` will differ as some of the above ones are Mac-specific. 
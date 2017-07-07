Managing ACL can either be done from the command line (using `setfacl` and `getfacl`), see [this link](http://bencane.com/2012/05/27/acl-using-access-control-lists-on-linux/) for good information on that.

Or you can use the graphical tool [Eiciel](http://rofi.roger-ferrer.org/eiciel/) to manage access right to directories & files on Aeneas. 

### How to start Eiciel
Run the following command once before starting Eiciel (replace `USER` with your Aeneas username):    

     $ sudo su    
     # xauth add $(xauth -f ~USER/.Xauthority list|tail -1)    

You have to do this everything you login to Aeneas. Afterwards you can run this (as normal user) for the rest of the session:  
 
     $ sudo eiciel    

### How to install Eiciel
Currently Eiciel is not available in the CentOS repositories and is not easy to build from source (due to dependencies). However, we can use a workaround: get it from the Debian repository and convert that to RPM.

#### Preparation
First we need to install some tools (alien, rpmrebuild) 
 
     # yum install epel-release   
     # yum --enablerepo=epel-testing install rpmrebuild   
     # rpm --import http://li.nux.ro/download/nux/RPM-GPG-KEY-nux.ro   
     # rpm -Uvh http://li.nux.ro/download/nux/dextop/el7/x86_64/nux-dextop-release-0-5.el7.nux.noarch.rpm  
     # yum update && yum install alien  

#### Convert the package
Now you need to get the deb-package. The latest versions don't work because most packages in CentOS are horribly outdated, so we get the package from an older Debian release (Wheezy). In future times a later version (Jessie or later) might work so always try those first.

    $ wget http://ftp.nl.debian.org/debian/pool/main/e/eiciel/eiciel_0.9.8.1-3_amd64.deb

Next we convert the deb to rpm:

    $ alien --to-rpm --scripts eiciel_0.9.8.1-3_amd64.deb

The resulting rpm can't be installed yet because it tries to do things that aren't allowed. Let's fix that:

    # export EDITOR=nano
    # rpmrebuild -pe eiciel-0.9.8.1-4.x86_64.rpm

In the file that opens comment out the following lines (under %files):

    %dir %attr(0755, root, root) "/"
    %dir %attr(0755, root, root) "/usr/bin"
    %dir %attr(0755, root, root) "/usr/lib"

and save the file (`ctrl+x`, `y`). It will ask if you want to continue, press `y`. 

#### Install Eiciel
Now run this to install Eiciel:

    # rpm -Uvh /root/rpmbuild/RPMS/x86_64/eiciel-0.9.8.1-4.x86_64.rpm

Et voila!

_**Note:** `alien` bumps the minor version number of the package so it will be 1 higher than the deb. This is not a typo!_

_**Note 2:** the exact filenames used here will depend on the version of the deb-package you get!_
# OS X #
## Install gfortran using brew ##

To install brew, use the following command in the terminal window:

`ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

If brew is already installed, update it and the previously installed packages using

`brew update`

`brew upgrade`

Lastly, install gfortran which is part of the gcc package:

`brew install gcc`

## Install Python using MacPorts ##

If not already installed, install MacPorts which can be found here: http://www.macports.org/install.php.

Update MacPorts and the previously installed ports using:

`sudo port selfupdate`

`port upgrade outdated`

Next, install Python (version 2.7), and set it as the default version:

`sudo port install python27`

`sudo port select --set python python27`

Finally, install numpy, which is required for generating python wrappers, and matplotlib, which is useful for visualizing output:

`sudo port install py27-numpy`

`sudo port install py27-matplotlib`

Make sure that you are using the correct version of Python. The command

`which python`

should give

`/opt/local/bin/python`

If not, modify your system path, and then type `rehash` (tcsh) or `hash -r` (bash) for the modifications to take effect.







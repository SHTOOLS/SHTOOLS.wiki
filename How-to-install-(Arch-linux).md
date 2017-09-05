## Install SHTOOLS fortran package on Arch Linux
The fortran part of SHTOOLS can be installed using the package provided on the [Arch User Repository](https://aur.archlinux.org/packages/shtools-fortran/).

To install, open a terminal, download the AUR package, and execute [makepkg](https://wiki.archlinux.org/index.php/Makepkg):

****Get and extract the AUR package****

    wget https://aur.archlinux.org/cgit/aur.git/snapshot/shtools-fortran.tar.gz
    tar -zxvf shtools-fortran.tar.gz

****Build package****

    cd shtools-fortran
    makepkg -s

The '-s' automatically install the dependencies if needed (note: sudo access will be requested)

****Install package with the Arch linux package manager****

    sudo pacman -U shtools-fortran-4.0-1-any.pkg.tar.xz


## Install the theme-city on a fresh install
You are in a black shell, first install zsh and create your first user:

    # pacman -S zsh
    # useradd -m -G users,wheel,audio,video -s /bin/zsh ninja
    # chown -R ninja:ninja /home/ninja
    # passwd ninja

## Dependencies

    # pacman -S git i3-gaps stow kitty termite compton dina-font xorg-xinit xorg-server rofi feh

You have to install your graphic driver too.

    # pacman -S xf86-video-intel

On a virtualbox-guest:

    # pacman -S virtualbox-guest-utils 
      choose [2] virtualbox-guest-modules-arch

    # systemctl enable vboxservice

## AUR
You have to install `polybar` from AUR, you need `base-devel` to be able to compile package:

    # pacman -S --needed base-devel wget

Authorize your user to run `sudo`:

    # visudo
    User_Alias ADMINS = ninja
    ADMINS ALL=(ALL) ALL

Save, quit and switch on your user ( `ninja` here). We switch because it's dangerous to build packages as root: 

    # su ninja

Create a build directory:

    $ mkdir ~/build
    $ cd ~/build

Get the last polybar snapshot and compile:

    $ wget https://aur.archlinux.org/cgit/aur.git/snapshot/polybar.tar.gz
    $ tar xvf polybar.tar.gz
    $ cd polybar
    $ makepkg -si

All dependencies should be installed at this point and please, i'm not responsible if polybar fail to compile, look at [github](https://github.com/polybar/polybar) or at [AUR](https://aur.archlinux.org/packages/polybar/) for help.

## Clone my repo

    $ cd
    $ git clone https://github.com/szorfein/dotfiles
    $ cd dotfiles

## Use stow
We use `stow` to install the minimum config files to your homedir:

    $ stow theme-city
    $ stow config
    $ stow images

## Correct files
The `.xinit` to start on i3.  

    $ nano ~/.xinitrc
    session=${1:-i3}

Save, quit.  
The `.zshrc` too to run `kitty` rather than `xterm`:

    $ echo "export TERMINAL=/usr/bin/kitty" >> .zshrc

And reboot. A reboot is necessary to fix group error.   

## Xorg
Finally, launch Xorg with:

    $ startx

![](https://raw.githubusercontent.com/szorfein/dotfiles/master/screenshots/city.jpg)

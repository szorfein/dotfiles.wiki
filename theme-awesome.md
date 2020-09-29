## Install the last awesome theme on Archlinux
You are in a black shell, first install zsh and create your first user:

    # pacman -S zsh
    # useradd -m -G users,wheel,audio,video -s /bin/zsh ninja
    # chown -R ninja:ninja /home/ninja
    # passwd ninja

## Dependencies

    # pacman -S git awesome stow termite picom xorg-xinit xorg-server feh

You have to install your graphic driver too.

    # pacman -S xf86-video-intel

On a virtualbox-guest:

    # pacman -S virtualbox-guest-utils 
      choose [2] virtualbox-guest-modules-arch

    # systemctl enable vboxservice

## AUR
You need few dependencies from AUR and the package `base-devel` to be able to compile package:

    # pacman -S --needed base-devel wget

Authorize your user to run `sudo`:

    # visudo
    User_Alias ADMINS = ninja
    ADMINS ALL=(ALL) ALL

Save, quit and switch on your user (`ninja` here). We switch because it's dangerous to build packages as root: 

    # su ninja

Create a build directory:

    $ mkdir ~/build

Get the last `xst`, `nerd-fonts-iosevka` snapshots and compile:

    $ cd ~/build
    $ wget https://aur.archlinux.org/cgit/aur.git/snapshot/xst-git.tar.gz
    $ tar xvf xst-git.tar.gz
    $ cd xst-git
    $ makepkg -si
    
And `nerd-fonts-iosevka`:

    $ cd ~/build
    $ wget https://aur.archlinux.org/cgit/aur.git/snapshot/nerd-fonts-iosevka.tar.gz
    $ tar xvf nerd-fonts-iosevka.tar.gz
    $ cd nerd-fonts-iosevka
    $ makepkg -si

Next step with git.

## Clone my repo

    $ cd
    $ git clone https://github.com/szorfein/dotfiles
    $ cd dotfiles

## Wallpaper
To install all the wallpapers, use the script `install.sh`:

    $ install.sh --images

## Use stow
We use `stow` to install the minimum config files to your homedir:

    $ stow .x
    $ stow picom
    $ stow awesomewm

## Choose a theme
Themes can be found in the `themes` folder, you can install any theme for awesome easily, for example the last `lines`:

    $ cd themes
    $ stow lines -t ~

## Config for awesome
Config for awesome is located in `dotfiles/awesomewm/.config/awesome/config/env.lua.sample`, you hava to copy this file in your home.

    $ cp dotfiles/awesomewm/config/awesome/config/env.lua.sample ~/.config/awesome/config/env.lua

And edit the file with your preferences.

## Correct files
The `.zshrc` to run `xst` rather than the default `xterm`:

    $ echo "export TERMINAL=/usr/bin/xst" >> ~/.zshrc

You have to add the `bin` directory to your `PATH` variable too:

    $ echo "export PATH=$HOME/bin:$PATH" >> ~/.zshrc

And reboot. A reboot is necessary to fix group, permission error.   

## Xorg
Finally, launch Xorg with:

    $ startx

![](https://raw.githubusercontent.com/szorfein/unix-portfolio/master/sci/float.png)

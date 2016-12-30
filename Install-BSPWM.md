## 1 - Preliminary 
    
Install some dependencies:  

### 1 a - On Archlinux:  

From official repository:  

    $ sudo pacman -S bspwm sxhkd xdotool compton rxvt-unicode xorg-xinit \
    wmname xorg-xsetroot xorg-xrdb termite dina-font 

Additional packages from AUR manually or with [yaourt](http://archlinux.fr/yaourt-en):  
    
    lemonbar or lemonbar-git or lemonbar-xft-git will work
    siji-git
    
### 1 a - On gentoo:

    $ sudo emerge -av bspwm sxhkd xdo compton rxvt-unicode xinit \
    wmname xsetroot xrdb

Additional packages from my Gentoo Overlay [ninjatools](https://github.com/szorfein/ninjatools/blob/master/README.md)

    # sudo emerge -av lemonbar siji termite dina-font
    
## 2 - Clone my repository
    
    $ cd $HOME
    $ git clone https://github.com/szorfein/dotfiles.git

## 3 - Copie files requiert by bspwm

All files are alrealy in their place, just copy what you need in $HOME.  

    $ cd ~/dotfiles  
    $ cp -a .config/ $HOME/ 
    $ cp -a bin/ $HOME/  
    $ cp .xinitrc $HOME/  

### 3 a - If you use ZSH 

Say we are in $HOME and you're shell is ZSH.

    $ cd ~/dotfiles  
    $ cp .zshrc $HOME/
    $ cp .zprofile $HOME/

If don't need my .zshrc or .zprofile, add or change PATH variable like this:
    
    $ vim ~/.zshrc
    export PATH=$HOME/bin:$PATH

    $ vim ~/.zprofile
    export PANEL_FIFO="/tmp/panel-fifo"

### 3 a - If you use default Bash

If you have bash as shell and no zsh,  
edit .bash_profile, he must contain variable PANEL_FIFO for launch bspwm:   

    $ vim ~/.bash_profile
    export PANEL_FIFO="/tmp/panel-fifo";

Edit .bashrc too:
   
    $ vim ~/.bashrc
    export PATH=$HOME/bin:$PATH;

## 4 - Change permission on new file copied

    $ chmod +x ~/.config/bspwm/*
    $ chmod +x ~/bin/*

## 5 - Log out on actual session X or restart

Start X with XLaunch instead of xinit or startx.

    $ XLaunch

## 6 - Non Gentoo distrib:

One element in file ~/.config/bspwm/panel can be changed: \
It's not required because function package() is not enabled by default.

Edit this file, and replace:

    (For Gentoo)
    package() {
        local cmd=$(query list "*" | wc -l)
        echo $(pIcon ${RED2} ${CPACK})$SEP$(pText ${YELLOW2} "${cmd}")
    }

    (For Archlinux):
    package() {
        local cmd=$(pacman -Q | wc -l)
        echo $(pIcon ${RED2} ${CPACK})$SEP$(pText ${YELLOW2} "${cmd}")
    }

##1 - Preliminary 
    
    Install some dependencies:  

    On Archlinux:  

    From official repository:  
    $ sudo pacman -S bspwm sxhkd xdotool compton rxvt-unicode xorg-xinit \
    wmname xorg-xsetroot xorg-xrdb  

    From AUR manually or with [yaourt](http://archlinux.fr/yaourt-en):  
    lemonbar or lemonbar-git or lemonbar-xft-git will work
    siji-git
    
    On gentoo:
    $ sudo emerge -av bspwm sxhkd xdo compton rxvt-unicode xinit \
    wmname xsetroot xrdb

    From my Gentoo Overlay [ninjatools](https://github.com/szorfein/ninjatools/blob/master/README.md)
    # sudo emerge -av lemonbar siji
    
##2 - Clone my repository
    
    $ cd $HOME
    $ git clone https://github.com/szorfein/dotfiles.git

##3 - Copied file requiert for bspwm

The files are alrealy in their place, just copy what you need in you're HOME.  
###3 a - With ZSH 

Say we are in you're home and you're shell is ZSH !  

    $ cd ~/dotfiles  
    $ cp -a .config $HOME/  
    $ cp -a bin/ $HOME/  
    $ cp .xinitrc $HOME/  

    $ cp .zshrc $HOME/

If don't need my .zshrc, add or change PATH variable like this:
    
    $ vim ~/.zshrc
    export PATH=$HOME/bin:$PATH

    $ cp -a .zprofile $HOME/

###3 a - With Bash

If you have bash as shell and no zsh,  
edit .bash_profile, must contain PANEL_FIFO for launch bspwm:   

    $ vim .bash_profile
    PANEL_FIFO="/tmp/panel-fifo"; export PANEL_FIFO;

Edit .bashrc too ( make this only if you have bash ):
   
    $ vim .bashrc
    PATH=$HOME/bin:$PATH; export PATH;

##4 - Change permission on new file copied

    $ chmod +x ~/.config/bspwm/bspwmrc
    $ chmod +x ~/.config/bspwm/config
    $ chmod +x ~/.config/bspwm/panel
    $ chmod +x ~/.config/bspwm/panel_bar

    $ chmod +x ~/bin/bspwm-launch
    $ chmod +x ~/bin/XLaunch

##5 - Log out on actual session X or restart

    start X with XLaunch instead of xinit or startx
    $ XLaunch
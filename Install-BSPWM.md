## Preliminary 
    
    Install prerequies [here](https://github.com/szorfein/dotfiles/blob/master/README.md)

    On Archlinux:
    $ sudo pacman -S 
    
    On Gentoo: (you will need my [repository](https://github.com/szorfein/ninjatools/blob/master/README.md), follow instruction for sync it)  
    my repository contain lemonbar, siji who doesn't exist in gentoo.
    $ sudo emerge -av lemonbar xdo siji bspwm sxhkd rxvt-unicode 
    
## Clone my repository
    
    $ cd $HOME
    $ git clone https://github.com/szorfein/dotfiles.git

## Minimal requiert for bspwm

The files are alrealy in their place, just copy what you need in you're HOME.  
    Say we are in you're home and you're shell is ZSH !
    $ cd ~/dotfiles
    $ cp -a .config $HOME/
    $ cp -a bin $HOME/
    $ cp .xinitrc $HOME/

    $ cp -a .zshrc $HOME/
    If don't need my .zshrc, change PATH variable for add my $HOME/bin:
    export PATH=$HOME/bin:$PATH

    $ cp -a .zprofile $HOME/

    If you're are bash as shell and no zsh,
    edit .bash_profile, must contain PANEL_FIFO for launch bspwm:   
    $ vim .bash_profile
    PANEL_FIFO="/tmp/panel-fifo"; export PANEL_FIFO;

    Edit .bashrc too ( make this only if you're have bash ):
    PATH=$HOME/bin:$PATH; export PATH;

## Change permission on new file copied

    $ chmod +x ~/.config/bspwm/bspwmrc
    $ chmod +x ~/.config/bspwm/config
    $ chmod +x ~/.config/bspwm/panel
    $ chmod +x ~/.config/bspwm/panel_bar

    $ chmod +x ~/bin/bspwm-launch
    $ chmod +x ~/bin/XLaunch

## Log out on actual session X or restart

    start X with XLaunch instead of xinit or startx
    $ XLaunch
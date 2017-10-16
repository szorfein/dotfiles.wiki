### 1 - Install dependencies   
---

So, first, if you are lucky enough to use gentoo, you will find all packages from my [ninjatools overlay](https://github.com/szorfein/ninjatools),  
else for the others distribution, the name of each packages may differ. You will need theses dependencies for my desktop:  

+ i3-gaps
+ termite
+ rofi
+ lemonbar
+ iosevka
+ hsetroot
+ compton
+ xdo
+ wmname
+ xsetroot

And for lemonbar:

+ dina font
+ curl
+ siji font
+ mpd
+ mpd
+ iw

Somes other tools i use: (optional)

+ sxiv
+ mpv
+ gimp
+ zathura
+ cmatrix
+ vim
+ ranger
+ weechat
+ xorg-xinit

## 2 - Clone my [repository](https://github.com/szorfein)

    $ cd $HOME
    $ git clone https://github.com/szorfein/dotfiles.git

## 3 - Configure termite

if you use bash, edit ~/.bashrc and add:

    $ vim ~/.bashrc
    if [[ $TERM == xterm-termite ]]; then
        . /etc/profile.d/vte-2.91.sh
        __vte_prompt_command
    fi

for zsh, edit ~/.zshrc:

    $ vim ~/.zshrc
    if [[ $TERM == xterm-termite ]] ; then
        . /etc/profile.d/vte-2.91.sh
        __vte_osc7
    fi

Of course, check that the file /etc/profile.d/vte-2.91.sh exists.  
Now copy my configuration for termite:

    $ cd ~/dotfiles
    $ mkdir ~/.config
    $ cp -a .config/termite ~/.config/

## 4 - Colorscheme

Copy my colors directory:

    $ cp -a ~/dotfiles/.colors ~/
    
Add my colorscheme to .Xresources

    $ vim ~/.Xresources
    #include "/home/username/.colors/luna"

Refresh Xresources with `$ xrdb -merge .Xresources`

## 5 - Oh-my-zsh

If you have `zsh` as shell, install oh-my-zsh.

    $ git clone git://github.com/robbyrussell/oh-my-zsh.git ~/.oh-my-zsh

## 6 - Finally use my i3 config.

Backup your directory before.

    $ mv ~/.config/i3 ~/.config/i3_older

Copy my i3 dir and make it executable.

    $ cp -a ~/dotfiles/.config/i3 ~/.config
    $ chmod +x ~/.config/i3/*

Add i3 to xinitrc.

    $ vim ~/.xinitrc
      exec i3

## Log out and enjoy.
---

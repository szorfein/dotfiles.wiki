### #1 - Dependencies   
---
You will need install some packages, name depending of your system GNU/Linux.

##### 1a - Archlinux  

From official repository:  

```sh
$ sudo pacman -S bspwm sxhkd xdotool compton rxvt-unicode xorg-xinit \
   wmname xorg-xsetroot xorg-xrdb termite dina-font 
```

Additional packages from AUR manually or with [yaourt](http://archlinux.fr/yaourt-en):  

```sh    
lemonbar or lemonbar-git or lemonbar-xft-git will work
   siji-git
```

##### 1a - Gentoo

```sh
$ sudo emerge -av bspwm sxhkd xdo compton rxvt-unicode xinit \
   wmname xsetroot xrdb
```
Additional packages from my Gentoo Overlay [ninjatools](https://github.com/szorfein/ninjatools/blob/master/README.md)

```sh
$ sudo emerge -av lemonbar siji termite dina-font
```

### #2 - Clone my repository
---

```sh
$ cd $HOME
$ git clone https://github.com/szorfein/dotfiles.git
```

### #3 - Configuration required by bspwm
---

##### 3a - File required for my desktop.

All files are alrealy in their place, just copy it in your $HOME.  

```sh
$ mkdir ~/.config    
$ cd ~/dotfiles  
$ cp -a .config/bspwm $HOME/.config 
$ cp -a bin/ $HOME/  
$ cp .xinitrc $HOME/  
```

##### 3b - Edit your shell

You only need create / edit 2 files:

+ with ZSH -> ~/.zprofile and ~/.zshrc
+ with bash -> ~/.bash_profile and ~/bashrc

~/.zprofile OR ~/.bash_profile must contain this:

```sh
export PANEL_FIFO="/tmp/panel-fifo"
```
~.zshrc OR ~/.bashrc, this:

```sh    
export PATH=$HOME/bin:$PATH
```
look my files if you need examples.
### #4 - Set permission on new file copied in #3a
---
```sh
$ chmod +x ~/.config/bspwm/*
$ chmod +x ~/bin/*
```

### #5 - Log out on actual session X or restart
---
Start X with XLaunch instead of xinit or startx.

```sh
$ XLaunch
```

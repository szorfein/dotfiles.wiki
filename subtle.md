## Dependencies   
---

Install each packages bellow.   
Of course, you can delete some dependencies by remove `[module/xxx]` from polybar config like tor, i3lock, dnscrypt-proxy, mpd, mpc, etc.

Subtle:

+ suble - wm
+ termite - terminal
+ rofi - launch app
+ iosevka-term - font for termite and polybar
+ polybar - top bar
+ compton - transparency, shadow
+ xinit - start on subtle
+ xbacklight
+ weechat
+ ncmpcpp
+ mutt
+ cava
+ mpd

Polybar:

+ offlineimap - get mails, use IMAPS
+ systemd - service manager
+ mpd, mpc - to listen music
+ tor
+ dnscrypt-proxy
+ wget - get public ip 
+ sudo - to reload some daemon without password
+ i3lock - lock screen

## Download my [repository](https://github.com/szorfein/dotfiles)

    $ cd $HOME

And with git: 

    $ git clone https://github.com/szorfein/dotfiles.git

## Termite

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

Of course, check that the file `/etc/profile.d/vte-2.91.sh` exists.  
Now copy my configuration for termite:

    $ mkdir -p ~/.config/{termite,gtk-3.0}
    $ cp -a ~/dotfiles/.config/termite/* ~/.config/termite
    $ cp -a ~/dotfiles/.config/gtk-3.0/* ~/.config/gtk-3.0 

## Colorscheme

Copy my colors directory:

    $ cp -a ~/dotfiles/.colors ~/
    
Add my colorscheme to .Xresources

    $ vim ~/.Xresources
    #include "/home/username/.colors/empire"

Refresh `Xresources` with `$ xrdb -merge ~/.Xresources`

## Polybar

Copy directory:

    $ mkdir ~/.config/polybar
    $ cp -a ~/dotfiles/.config/polybar/* ~/.config/polybar

## Sudo

Edit `/etc/sudoers` to add your username and some commands we need execute without password:

    User_Alias ADMINS = izsha
    ADMINS ALL=(ALL) NOPASSWD: /bin/systemctl restart tor,\
    /bin/systemctl restart dnscrypt-proxy

## Mails 

I've configure polybar to check mails all every 10 minutes.
My configs need a program to check mails like offlineimap, isync, or your own script, just edit `~/.config/polybar/mails` to replace some variables:

    gmaildir=/home/izsha/.mails/Gmail/\[Gmail\].All\ Mail/new
    prog=/usr/bin/offlineimap

If need help for configuration, look [offlineimap](https://wiki.archlinux.org/index.php/OfflineIMAP) or [isync](https://wiki.archlinux.org/index.php/Isync).

## Subtle

Copy files:

    $ mkdir ~/.config/sublte
    $ cp -a ~/dotfiles/.config/subtle/* ~/.config/subtle

Add subtle to xinitrc:

    $ echo "exec subtle 2> /tmp/subtle.log" >> ~/.xinitrc

## Log out and enjoy.
---

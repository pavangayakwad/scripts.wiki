### Application switcher to show all windows
`gsettings set org.gnome.shell.window-switcher current-workspace-only false`

### Install Arch Linux with Gnome, following link worked for me!
https://www.fosslinux.com/7117/how-to-install-arch-linux-complete-guide.htm

### Clean up journal
> du -hs /var/log/journal

> sudo journalctl --vacuum-size=2G

### linux yaru theme build and dev
https://github.com/ubuntu/yaru/blob/master/CONTRIBUTING.md

### Want to set inter medium?
`gsettings set org.gnome.desktop.interface font-name 'Inter Medium, 11'`

### ALT + F2 is not working then!
`killall -3 gnome-shell`

### EOF in Windows vs Linux
Windows always uses `CRLF` as EOF in text files whereas Linux `LF`

So fix this in git

`git config --global core.autocrlf true`

### Windows and Linux Dual Boot: Time Problem

Solve it by running this: 

`timedatectl set-local-rtc 1`

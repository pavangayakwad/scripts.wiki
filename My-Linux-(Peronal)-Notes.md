### Rustdesk Setup on Linux
https://www.linkedin.com/pulse/building-your-own-remote-desktop-solution-rustdesk-cloud-montinaro-bv94f/

### Boot system in GUI/Console (Debian)
To switch from GUI to CLI: `systemctl set-default multi-user.target`

To switch from CLI to GUI: `systemctl set-default graphical.target`

# Never let Linux machine sleep
`sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target`

check status 

`sudo systemctl status sleep.target suspend.target hibernate.target hybrid-sleep.target`

Prevent Hard Drive Suspension: To ensure that the hard drive doesn't spin down, you might need to adjust the settings in the `/etc/hdparm.conf` file. If the file doesn't exist, you can create it.

Add the following line to `/etc/hdparm.conf`: Replace `/dev/sda` with the appropriate device for your hard drive if it's different.

```
/dev/sda {
    spindown_time = 0
}
```
Make Changes Permanent: After making these changes, you'll want to ensure they persist across reboots.

For systemd changes:
```
sudo systemctl daemon-reload
sudo systemctl restart systemd-logind.service
```

### Wifi disable power off on idle

You have to run below command **whenever you start the computer**, so ensure to run it on every startup.

`sudo iw dev wlp2s0 set power_save off`



#### When set to GUI to CLI and want to turn-off monitor when idle do the following with GRUB
1. Open `/etc/defaults/grub` 
2. Look for `GRUB_CMDLINE_LINUX=""` 
3. Add the following to turn-off monitor after x seconds `consoleblank=seconds`.
4. Commit the change `sudo update-grub`, if it is opneSUSE then `sudo grub2-mkconfig -o /boot/grub2/grub.cfg
`
5. Reboot

### CUPS allow all
`sudo usermod -a -G lpadmin <user_name>`

Edit CUPS config

`sudo nano /etc/cups/cupsd.conf`

List on All interfaces
Find: `Listen localhost:631` and change to `Port 631`
Change followings too
```
<Location />
  Order allow,deny
  Allow @LOCAL
</Location>

<Location /admin>
  Order allow,deny
  Allow @LOCAL
</Location>

<Location /admin/conf>
  AuthType Default
  Require user @SYSTEM
  Order allow,deny
  Allow @LOCAL
</Location>

```

and on Debian install this to get EPSON L210 printer driver

`apt install printer-driver-gutenprint`

`sudo systemctl restart cups`

`sudo systemctl enable cups`

This is important if you are on opneSUSE, because nobody talk about it. you need to update firewall to allow LAN access 

`firewall-cmd --permanent --add-port=631/tcp`

`firewall-cmd --reload`

If you encounter Forbidden for administrative activities, Do the following:

* Open the file `/etc/cups/cups-files.conf`.
* Find the group name at the line containing `SystemGroup`.
* Add yourself to that group (command above) and apply it (reboot for example).
* After all this `sudo systemctl restart cups`

### Nomachine RDP
`https://www.nomachine.com/` download freeware and use it.

To disable the nomachine service on linux

`sudo systemctl stop nxserver`

### Add NTFS to fstab for automount
Open `/etc/fstab` for edit, put following entry 

`UUID=<4E463ABxxxx> /mnt/movies  ntfs nls-utf8,umask-0222,uid-1000,gid-1000,rw 0 0` and save it.

Install 3rd generation ntfs driver `sudo apt-get install ntfs-3g`

Get changes to load in systemctl `sudo systemctl daemon-reload`

Try mounting the drive for test: `sudo mount -a`

finally `sudo reboot`

### Application switcher to show all windows
`gsettings set org.gnome.shell.window-switcher current-workspace-only false`

### Install Arch Linux with Gnome, following link worked for me!
https://www.fosslinux.com/7117/how-to-install-arch-linux-complete-guide.htm

### Clean up journal
`du -hs /var/log/journal`

`sudo journalctl --vacuum-size=2G`

### Clean up snapd cache
`sudo rm /var/lib/snapd/cache/*`

### linux yaru theme build and dev
https://github.com/ubuntu/yaru/blob/master/CONTRIBUTING.md

### Want to set inter medium?
`gsettings set org.gnome.desktop.interface font-name 'Inter Medium, 11'`

### ALT + F2 is not working then!
`killall -3 gnome-shell`

### Git EOF in Windows vs Linux
Windows always uses `CRLF` as EOF in text files whereas Linux `LF`

So fix this in git

`git config --global core.autocrlf true`

### Windows and Linux Dual Boot: Time Problem

Solve it by running this: 

`timedatectl set-local-rtc 1`

## Replace File with Dolphin, cmd with Konsole

1. First install `Konsole` and then `Dolphin`, because only then dolphin will be able to recognize konsole for its 'open in terminal' kind of commands.

2. To make dolphin as default file manager, open file `/usr/share/applications/defaults.list` and modify line

`inode/directory=org.gnome.nautilus.desktop`

to 

`inode/directory=org.kde.dolphin.desktop`

All .desktop icons should either be present in `/usr/share/applications` or `/home/<user_name>/.local/share/`

### Dolphin : user preference config file location

When UI don't work, tweak this file directly: `/home/pavan/.local/share/user-places.xbel`

### xfreerdp install

`sudo apt-get install freerdp2-x11`

### NTFS became read-only

1. Unmount the drive using "Disks" UI app.

2. `sudo ntfsfix /dev/sda1` here _sda1_ should be drive name from /dev folder.

3. Remount the drive using GUI app.

### Tilix in Context menu

`sudo apt install python3-nautilus` or on Fedora its `sudo dnf install tilix-nautilus`

### New File Context menu in File Explorer

![image](https://user-images.githubusercontent.com/1834890/160259900-049779be-47a1-4840-885a-8d06df4d7af3.png)

### KDE Touch pad tap to click is not working

Go to location `/usr/share/X11/xorg.conf.d/` look for file `40-libinput.conf` or create one if not found.

Paste below code in the code, save and restart the system.
```
Section "InputClass"

        Identifier "libinput touchpad catchall"
        MatchIsTouchpad "on"
        Option "Tapping" "True"
        MatchDevicePath "/dev/input/event*"
        Driver "libinput"
EndSection
```
### Advanced GNOME shell configurator
https://extensions.gnome.org/extension/4254/shell-configurator/

### Pop_OS wifi is connected but unable to browse the internet
* Open the file from `/run/resolvconf/resolv.conf` copy-and-paste the nameserver line to `/etc/resolv.conf`
* `sudo systemctl restart NetworkManager`

### Fedora speed-up dnf download speed.
Edit `sudo nano /etc/dnf/dnf.conf` and add following lines `fastestmirror=on` and `max_parallel_downloads=10` one below the other.

### Git store credentials
https://www.freecodecamp.org/news/how-to-fix-git-always-asking-for-user-credentials/

### Python venv setup
`sudo apt-get install python3.11-dev python3.11-venv`

## Create the virtual environment
`python3.11 -m venv <folder_name>`

## Activate venv
`source <folder_name>/bin/activate`

## upgrade pip as follows: 
`python3.11 -m pip install <package_name>`

### Add Linux user account with home folder and bash setting
`useradd -m -d /home/user -s /usr/bin/bash user`

`passwd user` then enter the password when prompted

### Remove Linux user with home folder
`userdel -r <user_name>`

### Let user get full control on a folder
`sudo chown -R <user_name> <folder_absolute_path>`

### tmux for CLI background jobs
`$ tmux`
 
then `run the command you want`, ideally, `CTRL+B and D` should unlink you, but sometimes this doesn't work so feel free to close the terminal, no worries

`tmux ls` - lists all running background jobs

`tmux attach-session -t <session_name>` - gets back the running job.

### Aliasing

`sudo nano ~/.bashrc`

and then add below items to the bottom of the file

```
alias python=/usr/bin/python3.11
alias ls='/usr/bin/ls -halp --color=auto'
```

### OpenSUSE performance power setting

`cpupower frequency-set -g performance` - set power mode from `powersave` to `performance`

`cpupower frequency-info` - to understand existing power settings and more.


### Installing Cockpit on linux machine

```
sudo zypper install cockpit
sudo systemctl enable --now cockpit

If needed, open the firewall to the cockpit service:

sudo firewall-cmd --permanent --zone=public --add-service=cockpit
sudo firewall-cmd --reload
```

### Analyze boot problems
Run the command to know the reason
`systemd-analyze blame`

##### Ubuntu server disable these two for faster boot
This is the most useless service to fetch news! disable it.
```
sudo systemctl disable --now motd-news.service motd-news.timer
sudo systemctl stop motd-news.service motd-news.timer

```
This waits for network to be available.. so not required, 
```
sudo systemctl disable systemd-networkd-wait-online.service
sudo systemctl mask systemd-networkd-wait-online.service

```
## Ubuntu
It is common to miss or corrupt NVIDIA driver on linux specially when you play-around with kernel installations. Here is the fix!

`sudo ubuntu-drivers autoinstall`

know which device and driver is available: `sudo ubuntu-drivers devices`

`sudo apt install nvidia-driver-465`

`sudo reboot`

## OpenSUSE 

https://en.opensuse.org/SDB:NVIDIA_the_hard_way

## Debian
https://wiki.debian.org/NvidiaGraphicsDrivers#Version_470.103.01-2

## Fedora
https://www.linuxcapable.com/how-to-install-nvidia-drivers-on-fedora-36-linux/

https://itsfoss.com/install-nvidia-drivers-fedora/

https://www.if-not-true-then-false.com/2015/fedora-nvidia-guide/


## NixOS
https://nixos.wiki/wiki/Nvidia
https://ask.fedoraproject.org/t/installing-nvidia-drivers-on-fedora-34/14071

## KDE Neon
`sudo apt update && sudo apt dist-upgrade`

`sudo add-apt-repository ppa:graphics-drivers/ppa`

`ubuntu-drivers devices`

`sudo ubuntu-drivers autoinstall`


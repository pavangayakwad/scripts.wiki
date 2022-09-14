## Ubuntu
It is common to miss or corrupt NVIDIA driver on linux specially when you play-around with kernel installations. Here is the fix!

`sudo ubuntu-drivers autoinstall`

know which device and driver is available: `sudo ubuntu-drivers devices`

`sudo apt install nvidia-driver-465`

`sudo reboot`

## OpenSUSE 

https://en.opensuse.org/SDB:NVIDIA_the_hard_way

https://www.if-not-true-then-false.com/2022/opensuse-nvidia-guide/

## Debian
https://wiki.debian.org/NvidiaGraphicsDrivers#Version_470.103.01-2

## Fedora
https://www.linuxcapable.com/how-to-install-nvidia-drivers-on-fedora-36-linux/

https://itsfoss.com/install-nvidia-drivers-fedora/

https://www.if-not-true-then-false.com/2015/fedora-nvidia-guide/

## Silverblue
1. Download and install Fusion repos from here: https://rpmfusion.org/Configuration, remember "systemctl reboot" after every package setup. This is must to take effect.

2. Run these commands,

`sudo rpm-ostree install akmod-nvidia xorg-x11-drv-nvidia`

`sudo rpm-ostree install akmod-nvidia xorg-x11-drv-nvidia-cuda` #optional if using nvidia-smi or cuda

`sudo rpm-ostree kargs --append=rd.driver.blacklist=nouveau --append=modprobe.blacklist=nouveau --append=nvidia-drm.modeset=1` # this might not be needed at some point when silverblue will support the standard way to specify this.


3. More info: 
* https://github.com/p1u3o/tidbits#nvidia
* https://nudesystems.com/how-to-install-nvidia-drivers-in-fedora-silverblue/ and 
* https://rpmfusion.org/Howto/NVIDIA?highlight=%28%5CbCategoryHowto%5Cb%29#Silverblue


## NixOS
https://nixos.wiki/wiki/Nvidia
https://ask.fedoraproject.org/t/installing-nvidia-drivers-on-fedora-34/14071

## KDE Neon
`sudo apt update && sudo apt dist-upgrade`

`sudo add-apt-repository ppa:graphics-drivers/ppa`

`ubuntu-drivers devices`

`sudo ubuntu-drivers autoinstall`


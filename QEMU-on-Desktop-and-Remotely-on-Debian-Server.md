### Server Side

Log on to Debian server and install qemu and utils.

`sudo apt-get install --no-install-recommends qemu-system libvirt-clients libvirt-daemon-system`

and for `qemu-img` to work, install the utils

`sudo apt-get install qemu-utils`

After the installation make sure to add user to libvirtd group

Change /etc/libvirt/qemu.conf to make user as root.

### Client Side
1. Client should connect to remote without asking credentials, to do so, setup a SSH public-private key authentication. 

Follow this guide: https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys-on-ubuntu-1604

2. Get more things to do with QEMU on server, virt-manager on client
https://fabianlee.org/2019/02/16/kvm-virt-manager-to-connect-to-a-remote-console-using-qemussh/

### Setup to run both client and server on a single Desktop machine
`sudo apt install qemu qemu-kvm bridge-utils  virt-manager libvirt-daemon-system libvirt-clients`

After the installation,  
Make normal `user` a root user by changing `/etc/libvirt/qemu.conf`. Just uncomment line where `user` and `group` assigned as `root`. Finally, **Restart** of computer is required.



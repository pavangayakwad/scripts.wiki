# The Best Virtual Machine Software - KVM-QEMU
**KVM - QEMU**

Run below command to install all required tools and utils for QEMU and UI Manager

`sudo apt install qemu qemu-kvm bridge-utils virt-manager libvirt-daemon-system libvirt-clients`

Open `/etc/libvirt/qemu.conf` and uncomment / change below lines from -> to

`#user = "root"` ==> `user = "root"`

`#group = "root"` ==> `group = "root"`

Fedora does additional shit thing and do the following to fix

`security_driver = "none"`

AND on Fedora (or if virt-manager is asking for auth everytime) run this command `sudo usermod -a -G libvirt $USER`

**_restart computer_**

To check status of qemu after restart

`sudo systemctl status libvirtd`

### How to fully remove QEMU 

`sudo apt-get purge --auto-remove qemu-kvm`

### Share clipboard with linux guest

`sudo apt install spice-vdagent`

### virt-io latest drivers

`https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/archive-virtio/`

### cockpit to manage VMs (THE BEST)
https://dausruddin.com/how-to-enable-clipboard-and-folder-sharing-in-qemu-kvm-on-windows-guest/

The file sharing has file transfer limits the fix is here: https://www.thewindowsclub.com/file-size-exceeds-limit-allowed-cannot-saved


#### Old QEMUs refuse to create file groups, here is the command to create disk pools

`virsh pool-create-as --name ISOs --type dir --target /mnt/Falcon/linux/qemu-linux/disks`

# QEMU on Desktop and Remotely on Debian Server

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

# MacOS on QEMU

### Video Tutorial
https://www.youtube.com/watch?v=SjNGPXEMkCM and the Github repo used in the tutorial https://github.com/kholia/OSX-KVM

Install mac on Legion Y540-i7 processor (exact my laptop config)
https://www.travelertechie.com/2020/04/installing-macos-catalina-on-legion.html

# QEMU on Windows

### This is the command to create an empty disk

qemu-img create -f qcow2 [name].qcow2 30G


### This is the command to boot the system
qemu-system-x86_64 -hda ubu-hdd.qcow2 -m 1G -net nic,model=virtio -net user -cdrom ubu-server.iso -vga std -boot strict=on

[[Source](https://dev.to/whaleshark271/using-qemu-on-windows-10-home-edition-4062)]


### Debian don't know about sudo ###

Run following commands to fix it.

1. Login as root `su -`

2. install sudo `apt install sudo -y`

3. assign yourself to sudo group / or become sudoer `usermod -aG sudo pavan(username)`

4. logout completely and login or restart the machine.

### Forward port from host to guest

[https://serverfault.com/questions/704294/qemu-multiple-port-forwarding](https://serverfault.com/questions/704294/qemu-multiple-port-forwarding)

[https://wiki.qemu.org/Documentation/Networking](https://wiki.qemu.org/Documentation/Networking)

### MySQL server refuse to connect from host, gives _gateway connect error ###

`mysql -u root -e "create user 'root'@'_gateway' identified by '';"`

`mysql -u root -e "grant all privileges on *.* to 'root'@'_gateway' with grant option;"`

`mysql -u root -e "flush privileges;"`

Then to to `/etc/mysql/mysql.conf.d/` and edit the `mysqld.cnf` file, change the `bind-address` from `127.0.0.1` to `0.0.0.0`

### MS SQL Server Cmd tools install problem fix ###

`wget http://archive.ubuntu.com/ubuntu/pool/main/g/glibc/multiarch-support_2.27-3ubuntu1.3_amd64.deb`

`sudo apt-get install ./multiarch-support_2.27-3ubuntu1.3_amd64.deb`

Follow this to install driver

https://docs.microsoft.com/en-us/sql/connect/odbc/linux-mac/installing-the-microsoft-odbc-driver-for-sql-server?view=sql-server-ver15

and then Follow the actual documentation to install SqlCmd

https://docs.microsoft.com/en-us/sql/linux/quickstart-install-connect-ubuntu?view=sql-server-ver15

### Virtiofs to access file system on Host by Windows Guest

(More info can be found here: https://libvirt.org/kbase/virtiofs.html)

Ensure Enable Shared memory is ticked
![image](https://github.com/pavangayakwad/scripts/assets/1834890/d28a13b8-bf26-4fee-a5c9-7d27c5ff6de8)

Add and Configure Filesystem setting as shown
![image](https://github.com/pavangayakwad/scripts/assets/1834890/307e67e7-fca7-492d-b4a3-4b2ebc45d678)

### On Window Guest, do the following:
Download latest WinFSP from there: https://github.com/winfsp/winfsp/releases and install Core module from it, after the successful installation VirtIO-FS windows service should appear in Windows services and change it to auto-start.

Once the windows is started, drives should start appearing.



### QEMU Windows guest accessing Linux host files (No bridge required)
- Make sure your hosts file looks like this.

```
127.0.0.1       localhost
::1             localhost
127.0.1.1       mars.local      mars
```
- Restart computer
- Add another NIC card in VM machine config and make it a "user" mode.
![image](https://user-images.githubusercontent.com/1834890/187652204-b481658b-45ae-4758-8513-bb7b8bb18a2f.png)

### Windows Guest tools
https://github.com/virtio-win/virtio-win-pkg-scripts/blob/master/README.md


### Windows 11 on QEMU
Step 1:
![image](https://user-images.githubusercontent.com/1834890/213880249-328cb222-3175-4fdd-88be-2c86dea76ac2.png)

If the above option did not appear do the following:

Ubuntu/Debian-based systems:
```
sudo apt update
sudo apt install ovmf
```

On Fedora/openSUSE:
```
sudo dnf install edk2-ovmf
# or for openSUSE
sudo zypper install ovmf
```

Step 2:
![image](https://user-images.githubusercontent.com/1834890/213880270-15c08bf6-786e-4480-8f6c-eebb1351419e.png)

# QEMU network card setting
Get list of all QEMU networks
`sudo virsh net-list --all`

Start the 'default' QEMU network 
`sudo virsh net-start default`

Enable network QEMU autostart
`sudo virsh net-autostart default`

# openSUSE asking for root password everytime

`sudo usermod -a -G libvirt $(whoami)`

`sudo usermod -a -G kvm $(whoami)`



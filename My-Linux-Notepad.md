# Linux RDP Clients
**FreeRDP** is the best RDP client tool on Linux to connect windows servers install it as show below

`sudo apt install xfreerdp-x11 -y`

`xfreerdp /u:username /v:<server_ip>: /w:1366 /h:740 +clipboard /gdi:sw`

**rdesktop** also another best alternarive but it doens't have advanced encryption logics (deprecated)

# KVM - QEMU

Run below command to install all required tools and utils for QEMU and UI Manager

`sudo apt install qemu qemu-kvm bridge-utils virt-manager libvirt-daemon-system libvirt-clients`

Open `/etc/libvirt/qemu.conf` and uncomment / change below lines from -> to

`#user = "root"` ==> `user = "root"`

`#group = "root"` ==> `group = "root"`

**_restart computer_**

To check status of qemu after restart

`sudo systemctl status libvirtd`

### How to fully remove QEMU 

`sudo apt-get purge --auto-remove qemu-kvm`


# If the network fail to work
https://blog.programster.org/kvm-missing-default-network


## Setting up tomcat9 with tomcat9-admin
https://github.com/RevatureGentry/DemoPipelineExample


## Super good stuff: Restore GRUB when Windows installation removes it!
https://askubuntu.com/questions/83771/recovering-grub-after-installing-windows-7
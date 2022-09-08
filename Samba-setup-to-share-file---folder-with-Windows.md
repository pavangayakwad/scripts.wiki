**Install Samba**

`sudo apt-get install samba`

**Set samba password**

`sudo smbpasswd -a $USER`

**mark a folder samba config file to share on network/LAN**

`sudo nano /etc/samba/smb.conf`


**Add as show in the bottom of the smb.conf file**


`[<share_name>]`

`path = /home/<user_name>/<folder_name>`

`available = yes`

`valid users = <user_name>`

`read only = no`

`browsable = yes`

`public = yes`

`writable = yes`


# QEMU (LINUX HOST & GUEST) File share

https://ostechnix.com/setup-a-shared-folder-between-kvm-host-and-guest/

### Fstab update: (ONLY THIS WORKED FOR ME)

`/target_directory_value_from_virt_manager   /folder_guest_os   9p  trans=virtio,rw,_netdev 0   0`
(https://superuser.com/questions/502205/libvirt-9p-kvm-mount-in-fstab-fails-to-mount-at-boot-time)
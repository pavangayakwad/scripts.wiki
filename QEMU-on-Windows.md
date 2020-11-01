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

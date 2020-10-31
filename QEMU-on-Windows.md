### This is the command to create an empty disk

qemu-img create -f qcow2 [name].qcow2 30G


### This is the command to boot the system
qemu-system-x86_64 -hda ubu-hdd.qcow2 -m 1G -net nic,model=virtio -net user -cdrom ubu-server.iso -vga std -boot strict=on

[[Source](https://dev.to/whaleshark271/using-qemu-on-windows-10-home-edition-4062)]

### Forward port from host to guest

[https://serverfault.com/questions/704294/qemu-multiple-port-forwarding](https://serverfault.com/questions/704294/qemu-multiple-port-forwarding)

[https://wiki.qemu.org/Documentation/Networking](https://wiki.qemu.org/Documentation/Networking)
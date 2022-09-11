1. Create a script `(.sh)` file make sure it starts with `#!/bin/sh`, lets say, we have script here: `/home/pavan/vpn-connect.sh`

2. make script executable `chmod +x /home/pavan/vpn-connect.sh`

3. Create a `.service` file as explained here: https://linuxconfig.org/how-to-run-script-on-startup-on-ubuntu-20-04-focal-fossa-server-desktop

Minimal basic structure:
```
[Unit]
After=network.target

[Service]
ExecStart=/usr/local/bin/disk-space-check.sh

[Install]
WantedBy=default.target

```

3.1. Save this file here: `/home/pavan/.config/systemd/user/`

3.2. If you want system-wide service the place the file in here: `/etc/systemd/system`

4. Register service: `systemctl --user enable vpn-connect.service`

5. Start the service: `systemctl --user start vpn-connect.service`


### Oneshot service
https://www.redhat.com/sysadmin/systemd-oneshot-service

### Chain services one-after-the other
https://unix.stackexchange.com/questions/126009/cause-a-script-to-execute-after-networking-has-started

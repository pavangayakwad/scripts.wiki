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

3. Register service: `systemctl --user enable vpn-connect.service`

4. Start the service: `systemctl --user start vpn-connect.service`
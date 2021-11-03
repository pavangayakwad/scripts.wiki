Default OpenSSH config file location: **C:\ProgramData\ssh**

File name: **ssh_config**

```
Match User <windows_login_user_name>
	ChrootDirectory C:/0-Websites/myapp.com
	X11Forwarding no
	PermitTTY no
	AllowTcpForwarding no
	ForceCommand sftp-server.exe -d C:/0-Websites/myapp.com
```

NOTE: 
1) All user name should be lower case.
2) Look at the path separators, they are important!
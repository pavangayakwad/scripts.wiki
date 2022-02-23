### Want to kill the windows defender on Windows 10 forever?

Rename following files to something else. 

**C:\Windows\System32\SecurityHealthHost.exe**

**C:\Windows\System32\SecurityHealthService.exe**

**C:\Windows\System32\SecurityHealthSystray.exe**

For disabling Windows notification about inactivity of Defender

**C:\ProgramData\Microsoft\Windows Defender\Platform\4.18.2007.8-0\MsMpEng.exe**

**C:\ProgramData\Microsoft\Windows Defender\Platform\4.18.2007.8-0\MpCmdRun.exe**

**C:\ProgramData\Microsoft\Windows Defender\Platform\4.18.2007.8-0\ConfigSecurityPolicy.exe**

That's it!


## Determine which port blocked by PID

`netstat -ano | find "8080"`
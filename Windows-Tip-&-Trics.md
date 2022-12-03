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

## Rest port blocking and get your work done

`net stop winnat`

`docker start <container_name>` or do your stuff

`net start winnat`

## Windows 11 on VMs

Bypass TPM and SecureBoot when installing Windows 11 on unsupported hardware:

* During installation press `Shift+F10`, 
* open registry and create key `LabConfig` under `HKEY_LOCAL_MACHINE\SYSTEM\Setup`
* There add:

`"BypassTPMCheck"=dword:00000001`

`"BypassSecureBootCheck"=dword:00000001`

## Hyper-v Guest - Host networking
https://www.brentozar.com/archive/2017/06/hyper-v-getting-host-guest-connected/

## Close VS Code side bar with esc

https://marketplace.visualstudio.com/items?itemName=DominicVonk.auto-toggle-sidebar

## Remove unusable EFI boot entries
* Open CMD as administrator
* Type command to get the list of boot entries and their UUIDs `bcdedit /enum firmware`
* Type this command with suitable UUID entry to delete the EFI entry from boot menu, `{uuid}` can be proper UUID of EFI boot option
`bcdedit /delete {fc7e5158-4aa4-11ec-84f1-b2e667da4c30}`


## When PopOS removes windows boot partition
The life-saver video work when, your windows boot EFI boot partition is in another drive and you need to restore it so that pop_os boot menu can pick it up.

https://www.youtube.com/watch?v=FBVxpPKGmkM
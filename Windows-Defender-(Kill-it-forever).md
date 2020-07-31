### Want to kill the windows defender on Windows 10 forever?

It is often observed that even after you disable Windows defender in `Windows settings` and in `gpedit.msc`, it never stops but restart as soon as you login next time. 

To stop it forever, just rename these files to something else. To do so, you need to restart a machine using any Linux live CD, access Windows C drive to do the file rename.

Rename these files to something else

**C:\Windows\System32\SecurityHealthHost.exe**

**C:\Windows\System32\SecurityHealthService.exe**

**C:\Windows\System32\SecurityHealthSystray.exe**


That's it!
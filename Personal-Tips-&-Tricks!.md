### Close VS Code side bar with esc

https://marketplace.visualstudio.com/items?itemName=DominicVonk.auto-toggle-sidebar

### Remove unusable EFI boot entries
* Open CMD as administrator
* Type command to get the list of boot entries and their UUIDs `bcdedit /enum firmware`
* Type this command with suitable UUID entry to delete the EFI entry from boot menu, `{uuid}` can be proper UUID of EFI boot option
`bcdedit /delete {fc7e5158-4aa4-11ec-84f1-b2e667da4c30}`
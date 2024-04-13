# Enable RDP on Windows Machine 

This is very straight forward - Do this on Jump AND mgmt02 

1. Go to settings
2. System
3. Remote Desktop
4. Enable Remote Desktop 

# Create a named local Admin 

On mgmt02 - Create new script add following lines

* `$Password = Read-Host -AsSecureString`
* `New-LocalUser "name" -Password $Password -FullName "name"`
* `Add-LocalGroupMember -Group "Administrators" -Member "name"`


# Enable RDP on Windows Machine 

This is very straight forward - Do this on Traveler AND mgmt02 

1. Go to settings
2. System
3. Remote Desktop
4. Enable Remote Desktop 

# Create a named local Admin 

On mgmt02 - Create new script add following lines

* `$Password = Read-Host -AsSecureString`
* `New-LocalUser "name" -Password $Password -FullName "name"`
* `Add-LocalGroupMember -Group "Administrators" -Member "name"`

# DMZ to LAN on Edge

We want to create the rule necassary for RDP to connect to mgmt02 

* `set firewall name DMZ-to-LAN rule 20 description 'Allow RDP'`
* `set firewall name DMZ-to-LAN rule 20 action accept`
* `set firewall name DMZ-to-LAN rule 20 destination address 172.16.200.11`
* `set firewall name DMZ-to-LAN rule 20 destination port 3389`
* `set firewall name DMZ-to-LAN rule 20 protocol tcp`
* `commit`
* `save`

# LAN to MGMT on fw-mgmt

Now we want to do SAME thing but on our firewall that controls on mgmt network 

* `set firewall name LAN-to-MGMT rule 50 action accept`
* `set firewall name LAN-to-MGMT rule 50 description 'Allow RDP'`
* `set firewall name LAN-to-MGMT rule 50 destination address 172.16.200.11`
* `set firewall name LAN-to-MGMT rule 50 destination port 3389`
* `set firewall name LAN-to-MGMT rule 50 protocol tcp `

# Open the RDP tunnel 

Now we want to invoke an SSH connection from traveler to jump such that RDP connections in that tunnel are redirected to mgmt02 

Use the follow command 

* `ssh -N -L 13389:172.16.200.11:3389 adie5-jump@10.0.17.137 -i .\adie5-jump -v`



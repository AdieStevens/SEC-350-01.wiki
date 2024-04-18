**For our VPN Solution we chose to do Wireguard. For more information on Wireguard go here -> [[ Wireguard Summary ]]. Here is how we configured Wireguard into our system**
# Firewall Rules 

**NOTE:** Some of these rules were created in the lab before for setting up RDP. However, I am just going to add everything you would need for firewall rules as if we did not do the last lab. 

**Edge01 Firewall Rules**

DMZ-to-LAN to Allow RDP 

* `set firewall name DMZ-to-LAN rule 20 action accept`
* `set firewall name DMZ-to-LAN rule 20 description "RDP"`
* `set firewall name DMZ-to-LAN rule 20 destination address 172.16.200.11`
* `set firewall name DMZ-to-LAN rule 20 destination port 3389`
* `set firewall name DMZ-to-LAN rule 20 protocol tcp`
* `set firewall name DMZ-to-LAN rule 20 source address 172.16.50.4`

WAN-to-DMZ to allow Wireguard

* `set firewall name WAN-to-DMZ rule 30 action accept`
* `set firewall name WAN-to-DMZ rule 30 description "Allow Wireguard"`
* `set firewall name WAN-to-DMZ rule 30 destination address 172.16.50.4`
* `set firewall name WAN-to-DMZ rule 30 destination port 51820`
* `set firewall name WAN-to-DMZ rule 30 protocol udp`

NAT Rule to allow port forwarding to jump boxes IP on Wireguard Port

* `set nat destination rule 30 description 'Port Forwarding to Jump IP on WG Port'`
* `set nat destination rule 30 destination port 51820`
* `set nat destination rule 30 inbound-interface eth0`
* `set nat destination rule 30 protocol udp`
* `set nat destination rule 30 translation address 172.16.50.4`
* `set nat destination rule 30 translation port 51820`

**fw-mgmt Firewall Rules**

LAN-to-MGMT to Allow RDP 

* `set firewall name LAN-to-MGMT rule 50 action accept`
* `set firewall name LAN-to-MGMT rule 50 description "RDP"`
* `set firewall name LAN-to-MGMT rule 50 destination address 172.16.200.11`
* `set firewall name LAN-to-MGMT rule 50 destination port 3389`
* `set firewall name LAN-to-MGMT rule 50 protocol tcp`
* `set firewall name LAN-to-MGMT rule 50 source address 172.16.50.4`

# MGMT02

**Create New Local Admin**

Put the following lines into powershell script
* `$Password = Read-Host -AsSecureString`
* `New-LocalUser "name" -Password $Password -FullName "name"`
* `Add-LocalGroupMember -Group "Administrators" -Member "name"`


**Enable RDP**

1. Settings
2. System
3. Remote Desktop
4. Enable Remote Desktop

That is it for mgmt02!
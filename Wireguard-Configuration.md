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

# Configuring Jump for Wireguard 

**Internet Connection**

Make sure your jump has internet connection. Test it by pinging `8.8.8.8` if it does not you will have to add the following rule

* `set firewall name DMZ-to-WAN rule 999 action accept`
* `set firewall name DMZ-to-WAN rule 999 source address 172.16.50.4`

This rule opens up jump to the internet, something we do not want but for installing wireguard we need to. Once wireguard is installed delete this rule!

Once you have internet connection run the following commands to install wireguard 

* `sudo apt install wireguard -y`
If this does not work then update first 
* `sudo apt update`

**Server & Client Key Generations** 

To Generate Client Keys run the following command

* `wg genkey | tee /etc/wireguard/client_private_key | wg pubkey > /etc/wireguard/client_public_key`

To Generate Server Keys run the following command 

*  `wg genkey | tee /etc/wireguard/server_private_key | wg pubkey > /etc/wireguard/server_public_key`

**Creating Server and Client Configuration Files**

Server - wg0.conf
* `sudo nano /etc/wireguard/wg0.conf`
* Then add the following below: 

![image](https://github.com/AdieStevens/SEC-350-01/assets/90576946/0a68fe1c-f32a-4a4d-9e4d-70ba2adf6e55)

**NOTE:** Copy and paste your `server_private_key` into the `PrivateKey` section and then copy and paste your `client_public_key` to the `PublicKey` section. 


Client - client.conf
* `sudo nano /etc/wireguard/client.conf`
* Then add the following below: 

![image](https://github.com/AdieStevens/SEC-350-01/assets/90576946/980fbfee-2a2e-4181-8b99-d0fb3b2d25ba)

**NOTE:** Copy and paste your `client_private_key` into `PrivateKey` section and your `server_public_key` into your PublicKey Section.

Now that we have configured our client and server we want to enable wireguard interface on the server 

* `sudo wg-quick up wg0`

# Configuring Traveler02 

**Installing Wireguard on Windows**

Just browse to here: [Wireguard Client Install](https://download.wireguard.com/windows-client/)

**Sending Over Client.conf**

We need the client.conf file we configured on jump to be on a Traveler02 so we can use it as a tunnel for Wireguard. To do this is very easy. 

1. SSH into jump `ssh adie@172.16.50.4`
2. sudo cat /etc/wireguard/client.conf
3. Copy
4. File Explore on Traveler 
5. New Text file
6. Paste

However, once you save this it will be saved as "client.conf.txt" which we do not want. So click right click the file and hit "rename" then change it to just "client.conf" it will ask you if you are sure you want to  do this and just click "yes" 

**Creating Tunnel and Connection**

Now we can do into Wireguard and click "Import Tunnels from file". Then we naviagate to our client.conf file and hit "open" then "activate". Once it says activate then you have a connection to your "Allowed IP Address". 

![image](https://github.com/AdieStevens/SEC-350-01/assets/90576946/f5c93fd9-6171-4bf3-9f66-ba1176fa6e44)

We want to them open up 'Remote Desktop Connection' and type in that Allowed IP adress to connect to mgmt02 with the port forwarding we have established. 

![image](https://github.com/AdieStevens/SEC-350-01/assets/90576946/b7a5f2da-e874-4295-aa6b-c6adba593db2)

Make sure to sign in with your new local admin credentials that you created on mgmt02 at the beginning. 

![image](https://github.com/AdieStevens/SEC-350-01/assets/90576946/d978d98b-5f41-4a21-a34f-705928b87682)


# Resources

* https://www.wireguard.com/quickstart/ 
* https://bootstrap-it.com/wireguard-vpn/ 
* https://www.freecodecamp.org/news/build-your-own-wireguard-vpn-in-five-minutes/ 
* https://superuser.com/questions/1770829/how-to-setup-a-vpn-tunnel-using-wireguard

# Demo Video 

* [Link to Demo Video](https://drive.google.com/file/d/1gYZaMghRh9VnKVZi8Y4Uv3tO_BdHddxt/view)

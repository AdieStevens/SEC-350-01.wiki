# Network Configuration on VYOS 

* Basic
 - Enter `configure` to go into editing mode 
 - Enter `commit` to apply changes
 - Enter `save` to make sure changes save after reloads
* Setting Hostname 
    - `configure`
    - `set system host-name your-hostname`
    - `commit`
    - `save `
    - `exit`
* Interfaces 
    - First we needed to check if any interfaces are configured with a dhcp, if so then we needed to run the delete command
    - `edit`
    - `delete interfaces ethernet eth0 address dhcp `
    - `commit`
    - `save `
* Set interface description 
    - `configure`
    - `set interfaces ethernet eth0 description SEC350-WAn`
    - `commit`
    - `save`
    - `exit`
* Setting IP address and subnetmask to interfaces 
  * `edit`
  * `set interfaces ethernet ethx address x.x.x.x/x`
  * `save`
  * `commit`
* Gateway and DNS 
  * Now these interfaces on our firewall on vyos need to be informed on how to get out to the internet. We will be setting both the deafult gateway and DNS server at 10.0.17.2 
  * `edit `
  * `set protocols static router 0.0.0.0/0 next-hop 10.0.17.2`
  * `set system name-server 10.0.17.2`
  * `commit`
  * `save `
* Configuring fw01 for NAT and DNS Forwarding on fw01 
  * `configure`
  * `set nat source rule 10 description "NAT FROM DMA to WAN ( whatever you want )"`
  * `set nat source rule 10 outbound - interface eth0 `
  * `set nat source rule 10 source address 172.16.50.0/29 (DMZ network) `
  * `set nat source rule 10 translation address masquerade`
  * `commit`
  * `save`

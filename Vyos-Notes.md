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
> dasf

# Jump Netplan Configuration

**Hostname**

* `sudo nano /etc/hostname`
* `jump-adie` or whatever you want to call it

**Netplan**

     /etc/netplan/00-installer-config.yaml

      network:
        renderer: networkd
        ethernets:
          ens160:
            dhcp4: no
            addresses: [ 172.16.50.4/29
            routes:
              - to: default
                via: 172.16.50.2
            nameservers:
              addresses: [172.16.50.2]
        version: 2
        
Make sure to do `sudo netplan apply` after

Then `reboot`

# Port Forwarding and Firewall Adjustments for Vyos

**Port Forwarding**
* `set nat destination rule 10 description 'HTTP->WEB01'`
* `set nat destination rule 10 inbound-interface eth0`
* `set nat destination rule 10 protocol tcp`
* `set nat destination rule 10 destination port 80`
* `set nat destination rule 10 translation address 172.16.50.3`
* `set nat destination rule 10 translation port 80`
* `commit`
* `save`

**Firewalls and SSH**

* `set service ssh listen-address 172.16.150.2`
* `del service ssh listen-address 0.0.0.0`
* `set firewall name LAN-to-DMZ rule 30 action accept`
* `set firewall name LAN-to-DMZ rule 30 protocol tcp`
* `set firewall name LAN-to-DMZ rule 30 destination port 22`
* `set firewall name LAN-to-DMZ rule 30 source address 172.16.150.0/24`
* `set firewall name LAN-to-DMZ rule 30 description "Allow SSH from LAN to DMZ"`
* `commit`
* `save`

**Port Forward TCP/22 -> Jump **

* `set firewall name WAN-to-DMZ rule 20 action 'accept'`
* `set firewall name WAN-to-DMZ rule 20 description 'Allow SSH from WAN to DMZ' `
* `set firewall name WAN-to-DMZ rule 20 destination address '172.16.50.4'`
* `set firewall name WAN-to-DMZ rule 20 destination port 22`
* `set firewall name WAN-to-DMZ rule 20 protocol 'tcp'`

# Key Based ssh to the jump box 

**NOTE:** This is for a passwordless ssh from my traveler (windows) to my jump (ubuntu)  

**Creating Jump User and Authorized Keys**

On Jump - Creating Jump User
* `sudo useradd -mk /etc/skel -s /bin/bash -d /home/adie5-jump adie5-jump`
* `sudo -i`
* `cd /home/adie5-jump`
* `mkdir -p ./ssh`
* `chmod 700 ./ssh`
* `touch /.ssh/authorized_keys`
* `chmod 600 /.ssh/authorized_keys`

On Traveler - Generate Keys 
* `ssh-keygen -f .\adie5-jump`
* `scp ./adie5-jump.pub adie@10.0.17.137:` (LAN address) 

On Jump - Copy Public Key over to Jump User
* `sudo -i`
* `cd /home/adie`
* `cat jump5-adie.pub >> home/adie5-jump/.ssh/authorized_keys`
* `nano /etc/ssh/sshd_config`
* uncomment `PubkeyAuthentication Yes`

On Traveler - Passwordless SSH 
* `ssh -i adie5-jump adie5-jump@10.0.17.137`

# Agent Installation on Jump

**Follow These Steps:**

* [[ Lab 3.2 - Wazuh ]]

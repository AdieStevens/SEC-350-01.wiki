# RIP configuration 

* Enable RIP routing on each routers interface 
   * `set portocols rip interface <interface>` ex interface <eth0>
* Say which network to share on each router
  *  `set protocols rip network x.x.x.x/x`

# Firewall Zone Creation
   * `set zone-policy zone LAN interface eth2` WAN is eth2
   * `set zone-policy zone WAN interface eth0` LAN is eth0
* Next you want to map them to their zones 
   * `set zone-policy zone LAN from WAN firewall name WAN-to-LAN`
   * `set zone-policy zone WAN from LAN firewall name LAN-to-WAN`

# Firewall Rule Creation 

* To create a fireewall with a default action 
   * `set firewall name WAN-to-LAN` (This is just an example) 
   * `set firewall name WAN-to-LAN default-action drop`
   * `set firewall name WAN-to-LAN enable-default-log`
* Allow these connections back
   * `set firewall name WAN-to-LAN rule 1 action accept`
   * `set firewall name WAN-to-LAN rule 1 state established enable `

# Exporting 

 * `show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"` 
 * I suggest doing this through ssh on a kali box so you can copy and paste

# Troubles

* Wazuh dashboard was not loading to fix it 
   * `sudo chmod 777 /etc/init.d/wazuh-indexer`
   * `sudo ls -la /etc/init.d/wazuh-indexer`
   * `systemctl daemon-reload`
   * `systemctl enable wazuh-indexer`
   * `systemctl start wazuh-indexer`
* Forgeting password 
   * `bash wazuh-passwords-tool.sh -u admin -p Secr3tP4ssw*rd`
* CHECK FIREWALL CONFIGURATIONS
* Make sure your rip protocols are correct